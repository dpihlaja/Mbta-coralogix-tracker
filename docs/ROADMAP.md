# Roadmap

Each phase is small enough to drive from a phone in one or two Claude Code sessions.

## Phase 0: Plan ✅ (this PR)
- [x] Architecture, data sources, telemetry contract, dashboards and alerts, human TODO

## Phase 1: Hello, T (first data in Coralogix)
**Goal:** vehicle counts show up as a metric in Coralogix.
- [ ] Python project skeleton (`uv`, `ruff`, `pytest`, Dockerfile)
- [ ] MBTA client + `/vehicles` poller
- [ ] OTel metrics export over OTLP/HTTP to Coralogix
- [ ] `mbta.vehicles.active` + `collector.heartbeat`
- [ ] Unit tests with recorded MBTA fixtures (no network in CI)
- [ ] GitHub Actions: lint + test
- **Done when:** `sum by (line)(mbta_vehicles_active)` returns data in the Coralogix Metrics explorer, and Claude can query it through MCP.

## Phase 2: Full signal set
- [ ] Predictions → `mbta.stop.wait`; arrival detection → `mbta.headway`, bunching
- [ ] Alerts poller → `mbta.alert` logs + `mbta.alerts.active`
- [ ] `vehicle.state_change` logs with lat/lon
- [ ] Pipeline traces (`poll_cycle` spans)
- [ ] Record the real PromQL metric names back into TELEMETRY.md
- **Done when:** every signal in TELEMETRY.md v1 appears in Coralogix.

## Phase 3: Coralogix as code
- [ ] `infra/terraform/` with the provider, state handling, `make plan/apply`
- [ ] Dashboards 1–3
- [ ] Alerts A1–A10 + notification webhook
- [ ] Events2Metrics + TCO policies
- [ ] Optional: OTel Collector sidecar
- **Done when:** `terraform destroy && terraform apply` rebuilds everything.

## Phase 4: Deploy 24/7
- [ ] Deploy the container to the chosen host
- [ ] CI/CD: build image on merge, deploy
- [ ] Runbook in `docs/RUNBOOK.md` (it's an SRE project, so it should have one)
- **Done when:** the collector has run for 7 days without anyone touching it and A6 has never fired (or fired correctly when we tested it).

## Phase 5: Stretch / show-off
- [ ] SSE streaming instead of polling
- [ ] "Trip as a trace" APM model
- [ ] Add buses and use TCO to keep cost flat
- [ ] Elevator/escalator outages
- [ ] Weather correlation (NWS API) — "does snow slow the Green Line?"
- [ ] Anomaly-detection alerts with a historical baseline
- [ ] Public status page + blog post / LinkedIn write-up
- [ ] Side-by-side: the same OTel data sent to Datadog, compared
