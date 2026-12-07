# Architecture

## TL;DR

A small Python **collector** polls the MBTA V3 API, turns what it sees into OpenTelemetry **metrics, logs, and traces**, and exports them over **OTLP/HTTP** to Coralogix. Everything in Coralogix (dashboards, alerts, parsing rules, Events2Metrics, TCO policies) is defined as code with the **Coralogix Terraform provider**, so the whole setup can be rebuilt from this repo.

## System diagram

```mermaid
flowchart LR
    subgraph MBTA["MBTA (public)"]
        V3["V3 JSON:API<br/>api-v3.mbta.com<br/>/vehicles /predictions /alerts<br/>/routes /stops /schedules"]
        GTFS["GTFS-realtime<br/>cdn.mbta.com/realtime/*.pb"]
    end

    subgraph Collector["mbta-collector (Docker container)"]
        direction TB
        SCHED["Scheduler<br/>poll loop, 15–60s per endpoint"]
        CLIENT["MBTA client<br/>rate-limit aware, ETag / If-Modified-Since"]
        STATE["In-memory state<br/>last vehicle positions, alert IDs,<br/>arrival history for headways"]
        XFORM["Transformers<br/>raw JSON → domain events + aggregates"]
        OTEL["OpenTelemetry SDK<br/>MeterProvider / LoggerProvider / TracerProvider"]
        SCHED --> CLIENT --> XFORM
        XFORM <--> STATE
        XFORM --> OTEL
    end

    subgraph CX["Coralogix (your org)"]
        ING["OTLP ingress<br/>ingress.&lt;domain&gt;"]
        PIPE["Parsing rules /<br/>Events2Metrics / TCO policy"]
        LOGS[("Logs<br/>DataPrime")]
        METRICS[("Metrics<br/>PromQL")]
        TRACES[("Traces<br/>APM")]
        DASH["Custom dashboards"]
        ALERTS["Alerts"]
        ING --> PIPE --> LOGS & METRICS & TRACES
        LOGS & METRICS & TRACES --> DASH
        LOGS & METRICS --> ALERTS
    end

    TF["Terraform<br/>(infra/terraform)"] -. manages .-> PIPE & DASH & ALERTS
    MCP["Coralogix MCP server"] -. queries .-> LOGS & METRICS
    CC["Claude Code<br/>(phone / web)"] --> MCP
    CC -. writes code .-> Collector

    V3 -->|HTTPS poll| CLIENT
    GTFS -.->|optional, phase 4| CLIENT
    OTEL -->|OTLP/HTTP + Bearer key| ING
    ALERTS --> NOTIF["Notifications<br/>email / Slack / webhook"]
```

## Data flow, one poll cycle

```mermaid
sequenceDiagram
    autonumber
    participant S as Scheduler
    participant M as MBTA V3 API
    participant T as Transformer + State
    participant O as OTel SDK
    participant C as Coralogix

    S->>M: GET /vehicles?filter[route_type]=0,1,2
    M-->>S: 200 JSON:API (vehicles + x-ratelimit-remaining)
    S->>T: vehicles[]
    T->>T: diff against last snapshot<br/>(new / gone / changed stop / status)
    T->>O: gauges: vehicles active per route/direction/status
    T->>O: log: vehicle.state_change events
    S->>M: GET /predictions?filter[stop]=place-pktrm,...
    M-->>S: 200 predictions
    T->>T: compute next-arrival wait, detect arrivals → headways
    T->>O: gauges: wait_seconds, histogram: headway_seconds
    S->>M: GET /alerts?filter[activity]=BOARD,EXIT,RIDE
    M-->>S: 200 alerts
    T->>T: new / updated / closed alert IDs
    T->>O: log: mbta.alert lifecycle events, gauge: alerts active
    Note over S,O: The whole cycle is one trace: a root span "poll_cycle"<br/>with a child span per HTTP call (pipeline self-observability)
    O-)C: batch export every 10–30s (OTLP/HTTP)
```

## Components

### 1. `mbta-collector` (Python 3.12)

| Module | Responsibility |
|---|---|
| `config` | Reads env vars (`MBTA_API_KEY`, `CX_DOMAIN`, `CX_API_KEY` via the OTLP headers, poll intervals, tracked stops/routes) |
| `mbta/client.py` | `httpx` client: retries with backoff, honors `x-ratelimit-*` headers, conditional GETs |
| `mbta/models.py` | Typed models (pydantic) for Vehicle, Prediction, Alert, Route, Stop |
| `pollers/` | One poller per resource, each with its own interval |
| `state.py` | Rolling in-memory state: previous snapshot, open alerts, recent arrivals per (route, stop, direction) |
| `telemetry/` | OTel provider setup, instruments, and the log/event emitters |
| `main.py` | asyncio loop, graceful shutdown that flushes exporters, `/healthz` endpoint |

**Why Python:** it's the most readable choice if you're getting into coding, the OTel Python SDK is mature, and it's easy to change from a phone with Claude.

**Why OTel and not a Coralogix-specific SDK:** it's vendor-neutral, which looks good on a résumé, and it's the path Coralogix recommends. We could later send the same data to Datadog for a side-by-side comparison.

**Why OTLP/HTTP and not gRPC:** it works through HTTP proxies, including this Claude Code cloud sandbox's proxy, which can inject the API key header, and it's easier to debug with `curl`.

### 2. Optional OpenTelemetry Collector (phase 3+)

Skip it in v1 and have the app export directly. Add `otel/opentelemetry-collector-contrib` as a sidecar later if we want batching/retry outside the app, the `coralogix` exporter, tail sampling, or to try out processors. It's a good learning exercise but not required.

### 3. Coralogix configuration as code (`infra/terraform/`)

Uses the [`coralogix/coralogix`](https://registry.terraform.io/providers/coralogix/coralogix/latest) Terraform provider:

- `coralogix_dashboard`: dashboards (JSON or HCL)
- `coralogix_alert`: alerts
- `coralogix_events2metric`: derive metrics from log events (for example, alert counts by effect)
- `coralogix_rules_group`: parsing and extraction rules
- `coralogix_tco_policies_logs`: route chatty logs to cheaper tiers
- `coralogix_webhook`: notification destinations

### 4. Claude Code + Coralogix MCP

Claude queries live data through the MCP server ("what's the Red Line headway right now?", "show me error logs from the collector") to debug and to check that dashboards are correct.

## Hosting options for the always-on collector

The collector is a single small container: about 50 MB RAM and well under 1% CPU.

| Option | Cost | Pros | Cons |
|---|---|---|---|
| **Raspberry Pi / home box** | $0 | Free, always on, fun | Depends on home internet; harder to manage from a phone |
| **Fly.io / Railway / Render** (small VM) | ~$0–5/mo | Deploy with `git push`, logs in a web UI, easy secrets | Another account to create |
| **AWS Lambda + EventBridge** (like Datadog's) | ~$0 | Serverless, matches the 2019 design | Only 1-minute resolution, cold starts, state has to live in DynamoDB or S3 |
| **GitHub Actions cron** | $0 | No extra accounts | Runs at most every 5 minutes and often late; not suitable for real-time data |

**Recommendation:** build it as a Docker image, run it in the Claude Code sandbox during development, then deploy to **Fly.io** or a **Raspberry Pi** for 24/7 operation. You choose (see HUMAN_TODO).

## Key design decisions (ADR-lite)

| # | Decision | Rationale |
|---|---|---|
| 1 | Poll the V3 API rather than stream (SSE) in v1 | Simpler and stateless per request; SSE (`Accept: text/event-stream`) is a phase-4 upgrade |
| 2 | Use the V3 JSON API instead of raw GTFS-RT protobuf | Richer relationships (route/stop names in one call), easier to read; GTFS-RT stays an option |
| 3 | Scope v1 to rapid transit + Commuter Rail; buses later | Keeps cardinality and log volume small while learning; buses roughly 5× the vehicle count |
| 4 | Pre-aggregate in the collector; emit raw events as logs only on state changes | Controls cost; shows the "metrics for trends, logs for events" pattern |
| 5 | Everything in Coralogix lives in Terraform | Reproducible, reviewable in PRs, good for a portfolio |
| 6 | No secrets in the repo, ever | `.env` is gitignored; production secrets live in the host's secret store |

## Cardinality and volume budget (rough)

| Signal | Estimate (v1 scope) |
|---|---|
| Active vehicles (subway + CR + Silver Line) | ~150–250 at peak |
| Metric series | about 8 routes × 2 directions × ~5 statuses + ~120 stations × routes for waits ≈ **< 2,000 series** |
| Log events (state changes + alerts) | ~200k–500k/day, about 100–250 MB/day before TCO |
| Traces | 1 per poll cycle ≈ 3–6k/day, tiny |

That fits comfortably in a free or trial Coralogix org. Adding buses later (~800+ vehicles) is where TCO policies start to matter, which makes it a good experiment.
