# CLAUDE.md

## Project: gitlab-ci-resources-bot

A Go service that receives GitLab **Pipeline events** webhooks, queries **Prometheus** (cadvisor metrics) for the resource usage of the Kubernetes runner pods that executed the pipeline's jobs, and posts a **merge request comment** summarizing CPU, memory, throttling, and network usage — with actionable advice.

## What the bot does

1. GitLab fires a Pipeline event webhook when a pipeline reaches a terminal state (`success`, `failed`).
2. The bot validates the webhook, ignores non-terminal statuses and pipelines with no associated MR.
3. For each job in the pipeline, it resolves the runner pod (by pod-name labels the runner injects, see "Pod ↔ job correlation") and queries Prometheus over the job's time window.
4. It aggregates per-job and pipeline-total metrics, then creates or **updates** a single MR note (idempotent — never spam one comment per pipeline run).

### Report content

- Pipeline totals: wall-clock duration (max finish − min start across jobs), total memory (sum of job peaks), peak memory (max working set), CPU time consumed, network RX/TX, disk read/write.
- Per-job table: job name | CPU time | peak memory | memory request/limit | CPU request/limit | throttled % | network | disk read/write.
- Per-container rows (`↳ build`, `↳ helper`, `↳ db`) nested under each job while the pipeline has at most `report.container_detail_max_jobs` jobs (default 10; 0 disables). A job row is always the pod total; the `details <job>` command serves the same table on demand, so large pipelines lose nothing.
- ⚠️ CPU throttling warning when `throttled_periods / periods > threshold` (default 25%), raised **once per throttled container**, each carrying the variables that govern that container: `KUBERNETES_CPU_*` (build), `KUBERNETES_HELPER_CPU_*` (helper), `KUBERNETES_SERVICE_CPU_*` (all services at once) — plus the memory equivalents. With no container breakdown available the rule falls back to the pod-level ratio and the build variables, byte-identical to its pre-breakdown output.
- Advice when usage ≪ requests (over-provisioned) or peak memory near limit (OOM risk).

## Architecture

```txt
.dev/                    # all dev stuff to work locally
  scripts                # dev scripts (bash) , tooling to develop
  charts                 # helm charts to develop (gitlab omnibus ....)
  helmfile.yaml.gotmpl.  # the helmfile to orchestrate dev applications (prometheus, gitlab, cigar ....)
cmd/
  bot/                   # cobra CLI: main.go (root cmd), serve.go (`bot serve`), run.go (`bot run`), deps.go (shared wiring)
internal/
  webhook/               # Fiber app: token check, payload parse, event filter, body limit
  reporter/              # orchestration shared by serve worker + run CLI: jobs -> pods -> usage -> report.Data
  gitlab/                # GitLab API client: jobs list, MR lookup, notes create/update
  metrics/               # Prometheus client + PromQL queries, per-job aggregation
  telemetry/             # bot's own ops metrics (cigar_*) on a private registry, /metrics on :8081
  correlate/             # map GitLab job -> k8s pod/containers (labels/annotations)
  report/                # markdown rendering (templates), advice engine, thresholds
  config/                # env-based config, validation
  e2e/                   # end-to-end test: real components against mock GitLab + Prometheus HTTP servers
```

- CLI via `spf13/cobra`: `bot serve` runs the service (container CMD); `bot run --project <id> <pipeline-id>` builds the same report once and prints it to stdout (JSON logs also go to stdout; `--log-level error` keeps the output to just the report). New entry points are subcommands, not flags on root.
- Both paths go through `reporter.Reporter.Build` → `report.Render` — never fork the report logic per entry point. Per-job failures (no pod, metrics error) leave that job's `Usage` nil; only the GitLab jobs listing failing aborts a report.
- HTTP via `gofiber/fiber/v3`: `webhook.NewApp` builds the webhook Fiber app (routes, body limit); a second Fiber app serves ops endpoints on `:8081`.
- Keep packages under `internal/`; no public API surface.
- `webhook` must not know about Prometheus or GitLab clients — it enqueues work; a worker processes it. Webhook handler returns `200` fast (GitLab timeout is 10s; metric queries can be slow).
- Use interfaces at package boundaries (`metrics.Source`, `gitlab.Client`) so tests can stub them.

## Documentation

All project documentation lives under `docs/` — never add stray Markdown docs at
the repo root. The only permitted root-level docs are `README.md` (repo landing
page) and this `CLAUDE.md`; everything else (usage guides, design specs,
implementation plans, runbooks, ADRs) goes in `docs/` (e.g. `docs/usage.md`,
`docs/superpowers/specs/`, `docs/superpowers/plans/`). When adding a new doc,
create it in `docs/` and link it from `README.md` if it's user-facing.

## Key implementation notes

### Webhook security (non-negotiable)

- Authenticate via `WEBHOOK_AUTH_METHOD`, a single method (`secret` or `signing_token`; default `secret`). `secret`: constant-time compare of `X-Gitlab-Token` against `WEBHOOK_SECRET` (an empty configured secret never authenticates). `signing_token`: GitLab signing token — verify the `webhook-signature` HMAC-SHA256 over `{webhook-id}.{webhook-timestamp}.{body}` using `WEBHOOK_SIGNING_TOKEN`, which must be `whsec_<standard base64 of a 32-byte key>` (`echo "whsec_$(openssl rand -base64 32)"`) and identical to the `signing_token` on each project hook; rejecting timestamps outside a 5m window (replay protection). `webhook.NewApp` takes one `Authenticator`; an unauthenticated request → `401`, no body detail.
- Only accept `X-Gitlab-Event: Pipeline Hook`; ignore everything else with `200` (so GitLab doesn't disable the hook).
- Enforce a max request body size (1 MiB via Fiber `BodyLimit` → `413`) and read/write timeouts.
- Serve HTTPS via ingress/TLS termination; the pod listens plain HTTP on `:8080`, metrics/health on `:8081` (`/healthz`, `/readyz`, `/metrics`).
- GitLab API token: use a project/group access token with `api` scope, least privilege, injected via Secret. Never log tokens or full payloads at info level.
- Rate-limit per project ID; dedupe retried webhook deliveries by `pipeline.id` + `status`.

### Pod ↔ job correlation

The pod-correlation strategy is selected by `POD_RESOLVER` (default `trace`):

- `trace` (default): fetch the job's GitLab trace and parse the runner's `Running on <pod> via <manager>` line (first match wins, ANSI-tolerant). For the Kubernetes executor `<pod>` is the build pod's hostname, matching the cadvisor `pod` label. No pod-label scraping required. See `internal/correlate/trace.go`.
- `prometheus`: join `kube_pod_labels{label_job_id="<id>"}` to find the pod name, then filter cadvisor series by `pod`. Requires the runner to inject a `job_id` pod label that kube-state-metrics exposes. See `internal/correlate/prom.go`.

Either way, always exclude the `POD`/pause container (`container!="", container!="POD"`), and pod name follows the pattern `runner-<token>-project-<id>-concurrent-<n>`.

### PromQL queries (per job, over `[started_at, finished_at]`)

Every container-level query is `sum by (container) (...)`: `PodUsage` builds a
`[]metrics.ContainerUsage` (build / helper / svc-N) and **derives** every
pod-level total on `JobUsage` from it via `sumContainers`. A total is therefore
always the sum of its rows — never a second query, which would drift when a
container enters or leaves the window.

- Peak memory: `sum by (container) (max_over_time(container_memory_working_set_bytes{pod="..."}[<window>]))`.
- CPU time: `sum by (container) (increase(container_cpu_usage_seconds_total{...}[<window>]))` → render as millicore-seconds or "232m avg".
- Throttling: `sum by (container) (increase(container_cpu_cfs_throttled_periods_total[...]))` and the periods equivalent, stored as **raw counters** per container. The job ratio stays `Σthrottled / Σperiods`; a mean of per-container ratios would not reproduce it. No periods series ⇒ ratio unset, rendered `—`, never `0%`.
- Network: `sum(increase(container_network_receive_bytes_total{...}[<window>]))` and transmit equivalent — pod-level only, no `container` label, so container rows show `—`.
- Disk: `sum by (container) (increase(container_fs_reads_bytes_total{...}[<window>]))` and writes equivalent (excludes POD).
- Requests/limits: `sum by (container) (max_over_time(kube_pod_container_resource_requests{...}))` / `_limits` (kube-state-metrics), container-filtered like the rest — the sum matches the old pod-wide query.
- Account for Prometheus scrape interval (`SCRAPE_INTERVAL`, default `30s`): pad windows by one scrape interval; short jobs (<2 scrapes) get a "low confidence" marker, not fabricated numbers.
- Absent series ≠ zero: a query matching nothing leaves the field unset, it is never written as `0` measured.

### GitLab API

- Use `gitlab.com/gitlab-org/api/client-go`.
- Find MR via pipeline payload (`merge_request` field) or `GET /projects/:id/merge_requests?pipeline_id=`; if none → skip silently.
- Idempotent comment: search existing MR notes for the HTML marker `<!-- ci-resources-bot -->`; update that note instead of creating a new one.

### Config (config.yaml + env + flags)

Configuration is a grouped `config.yaml` loaded via `spf13/viper`, with env vars
and CLI flags overriding it (precedence: **flag > env > file > default**). Every
non-secret setting derives its three forms from one yaml path:
`group.key` → `GROUP_KEY` env → `--group-key` flag (see `internal/config`'s
`settings` table — the single source of truth). File discovery: `--config` /
`$CIGAR_CONFIG`, else `./config.yaml`, else `/etc/cigar/config.yaml`; missing →
env + defaults. Secrets are **environment-only**, never in the file:
`WEBHOOK_SECRET`, `WEBHOOK_SIGNING_TOKEN`, `GITLAB_TOKEN`, `COMMANDS_SIGNING_KEY`.
`WEBHOOK_SECRET`/`WEBHOOK_SIGNING_TOKEN` are required by `serve` only, whichever
one `webhook.auth_method` selects; `bot run` needs neither.

## Go conventions

- Go ≥ 1.26, modules; `go.mod` module path `gitlab.com/<group>/gitlab-ci-resources-bot`.
- Standard library first; approved deps: `gofiber/fiber/v3` (HTTP server), `spf13/cobra` (CLI), `spf13/viper` (config), `client-go` (GitLab), `prometheus/client_golang` (API + own metrics), `go.uber.org/zap` for logging (structured JSON to stdout).
- Logging: `go.uber.org/zap`, JSON encoding, written to **stdout**. The level is a persistent root flag `--log-level` (`debug`/`info`/`warn`/`error`), defaulting to `$LOG_LEVEL` then `info`; the root command builds the logger in `PersistentPreRunE` (`cmd/bot/deps.go:newLogger`) and installs it via `zap.ReplaceGlobals`. Pass `*zap.Logger` down through constructors; use typed fields (`zap.String`, `zap.Int64`, `zap.Error`), never loose key/value pairs. Tests use `zap.NewNop()`.
  Name the logger per subsystem when wiring it (`log.Named("webhook")`, `"queue"`, `"worker"`, `"gitlab"`, `"metrics"`, `"correlate"`, `"reporter"`, `"command"`) — the name is the `name` label of `cigar_log_total`, so a new subsystem that reuses the parent logger silently lands in `root`. `serve` wraps the root logger with `telemetry.Metrics.LogOption()` (a `zapcore.Core` proxy in `internal/telemetry/logcore.go`) which counts every warn-or-worse entry *before* the level filter — never bypass it by building a second logger.
- Errors: wrap with `fmt.Errorf("...: %w", err)`; no `panic` outside `main`.
- Context everywhere: every outbound call takes `context.Context` with timeout.
- Report rendering via `text/template` with golden-file tests (`testdata/*.md`).
- Table-driven tests; webhook handler tested via Fiber's `app.Test` (body-limit `413` needs a real listener — fasthttp rejects below `app.Test`'s reach); fake Prometheus/GitLab via interfaces. Target: `internal/report` and `internal/webhook` fully covered.
- `internal/e2e` runs the whole chain (webhook app → queue → worker → GitLab/Prometheus clients) against `httptest` mock servers: mock GitLab serves jobs/notes REST endpoints and records note upserts; mock Prometheus serves `/api/v1/query` and records PromQL. Extend it when adding pipeline behavior — it is the proof that note idempotency and pod-filtered queries survive refactors.

## Commands

Use mise:

```sh
mise r build          # go build ./cmd/bot
mise r test           # go test -race ./... (includes e2e)
mise r test:e2e       # only internal/e2e, verbose, cache-busted
mise r lint           # golangci-lint run
mise r docker         # multi-stage build, distroless/static final image, nonroot
mise r release:snapshot  # local goreleaser snapshot (no publish), artifacts in dist/
mise r changelog      # regenerate CHANGELOG.md from Conventional Commits (git-cliff, see cliff.toml)
mise r release:tag    # compute next version from commits (feat=minor, fix/perf=patch, breaking=major), tag locally (no push)
mise r helm:test      # helm lint + helm-unittest suites in deploy/chart/cigar/tests
```

CI is GitHub Actions (`.github/workflows/`), running the mise tasks via `jdx/mise-action` so CI and local use the same pinned toolchain:

- `ci.yml` — on push to main and PRs. Two parallel jobs: `ci` (lint → test with race, incl. e2e → build) and `helm` (`mise r helm:test`: `helm lint` + the helm-unittest suites).
- `release.yml` — on `v*` tags: `goreleaser release` publishes binaries (linux/darwin × amd64/arm64), archives, checksums and changelog as a GitHub release, and pushes a multi-arch (linux/amd64+arm64) image to `ghcr.io/ebuildy/cigar:<version>` (also tagged `latest`) — the image the Helm chart's `image.repository` default expects. Config in `.goreleaser.yaml`; `dockers_v2` packages the already-cross-compiled `bot` binary via `Dockerfile.goreleaser` (no in-image build step, unlike `Dockerfile`). The version is stamped into `main.version` (`bot --version`).

## Deployment

Helm chart in `deploy/chart/cigar`: Deployment (2 replicas, PDB), Service (http 8080 + ops 8081), Ingress (TLS), NetworkPolicy (ingress limited to the two ports; egress only DNS + GitLab + Prometheus), resources set (practice what we preach), `runAsNonRoot` uid 65532, read-only rootfs, seccomp `RuntimeDefault`, no SA token automount. Env vars map to `config.*` values. Secrets are configured per env var under `secrets.<ENV_VAR>` (`GITLAB_TOKEN`, `WEBHOOK_SECRET`, `WEBHOOK_SIGNING_TOKEN`, `COMMANDS_SIGNING_KEY`), each with exactly one source: a literal `value` (collected into one chart-owned Secret), an `existingSecret` you manage (optional `key:`, defaults to the env var name), or an `externalSecret` naming an entry in the top-level `externalSecrets` map. That map holds **raw ExternalSecret specs**, rendered verbatim as `<fullname>-<key>` (ESO defaults the managed Secret to the same name, which is what the Deployment reads) — the chart models no ESO internals, so stores/generators/dataFrom/templates/rewrites all work without chart support. `externalSecretsGenerator` likewise creates generators: an entry is the `passwordSpec` of a Password `ClusterGenerator` (names verbatim, since specs reference them by `sourceRef.generatorRef.name`; `allowRepeat`/`noUpper` defaulted as the CRD requires), or a raw `spec` for any other kind. `externalSecretApiVersion` switches v1/v1beta1. `_helpers.tpl` owns the rest: `cigar.requiredSecretNames` (config-driven — only those are injected or rendered), `cigar.secretRefName`/`cigar.secretRefKey`, `cigar.externalSecretName`, and `cigar.validateSecrets` (included by deployment/secret/externalsecret), which rejects an unknown `secrets.*` key, a required secret with none or several sources, an `externalSecret` naming no declared entry, and a literal `WEBHOOK_SIGNING_TOKEN` that isn't `whsec_<base64 of 32 bytes>`. There is **no default source**, so bare `helm lint`/`helm template` need placeholder `--set secrets.GITLAB_TOKEN.value=x` (the mise tasks do). Image: `ghcr.io/ebuildy/cigar`, tag defaults to `appVersion`. Validate chart changes with `mise r helm:test` (`helm lint` + the helm-unittest suites in `deploy/chart/cigar/tests/`, excluded from the package via `.helmignore`); IDE YAML errors on Go template syntax are noise. The dev stack installs the External Secrets Operator plus `ClusterGenerator`s from `.dev/charts/external-secrets-config` (`cigar-password`, `cigar-fake`), and the dev cigar release declares a `cigar-keys` Password generator (`secretKeys`: `WEBHOOK_SIGNING_TOKEN`, `COMMANDS_SIGNING_KEY`) plus a `keys` ExternalSecret pulling both with `dataFrom` at `refreshInterval: "0s"` (fetch-once, so they never rotate out from under GitLab; ESO persists the result in a `GeneratorState`), with the `whsec_` template + `mergePolicy: Merge`. Only `GITLAB_TOKEN` stays in the script-written `cigar-secrets`, since gitlab-rails is the only thing that can issue a PAT. `deploy-cigar.sh` therefore *reads* the generated signing token back out of the `cigar-keys` Secret after deploying and registers that on every project hook — it no longer mints one. Chart reference doc: `docs/deploy.md`.

## Definition of done for changes

- `mise r lint test` clean, race detector on.
- Chart changes: `mise r helm:test` clean, with a helm-unittest case covering the new behavior (CI runs it as its own job).
- New PromQL queries are verified against a real Prometheus snapshot in `testdata/` — never merge queries verified only "by eye".
- Webhook handler changes require a test proving invalid/missing token → 401 and oversized body → 413.
- Any change to the comment format updates the golden files and the README screenshot.