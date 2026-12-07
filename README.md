# MBTA × Coralogix Tracker

Watch Boston's MBTA transit system as if it were a production service, with **Coralogix** as the observability backend.

Datadog did something similar in 2019 ([blog post](https://www.datadoghq.com/blog/monitor-mbta-status/), [source](https://github.com/DataDog/dd-mbta-lambda)): a Lambda polled MBTA's GTFS-realtime feeds, sent wait times as metrics, and turned service alerts into events. This project does the same job on Coralogix with OpenTelemetry, and covers more of the platform: metrics, logs, traces, alerts, and dashboards.

## Goals

1. **Learn Coralogix end to end:** OTLP ingestion, DataPrime, PromQL metrics, Events2Metrics, TCO tiers, alerts, custom dashboards, Terraform, and the MCP server.
2. **Learn Claude Code:** build the project mostly from a phone, with Claude doing the hands-on-keyboard work.
3. **Build a portfolio piece:** a public repo and a dashboard you can show in interviews.

## Status

📐 **Phase 0: Planning.** No code yet. See [the roadmap](docs/ROADMAP.md).

## Docs

| Doc | What's in it |
|---|---|
| [docs/HUMAN_TODO.md](docs/HUMAN_TODO.md) | **Start here.** Steps only a human can do (accounts, keys, MCP). |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | System diagram, components, data flow, hosting options, decisions |
| [docs/DATA_SOURCES.md](docs/DATA_SOURCES.md) | MBTA V3 API and GTFS-realtime feeds, rate limits, which endpoints we use |
| [docs/TELEMETRY.md](docs/TELEMETRY.md) | The signal contract: metric names, labels, log schemas, traces |
| [docs/DASHBOARDS_AND_ALERTS.md](docs/DASHBOARDS_AND_ALERTS.md) | Dashboard layouts and the alert catalogue |
| [docs/ROADMAP.md](docs/ROADMAP.md) | Phased plan with acceptance criteria |
| [CLAUDE.md](CLAUDE.md) | Conventions for Claude Code sessions working in this repo |
