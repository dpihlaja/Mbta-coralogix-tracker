# CLAUDE.md

Project: monitor the Boston MBTA with Coralogix via OpenTelemetry. Read `docs/ARCHITECTURE.md` and `docs/TELEMETRY.md` before writing code.

## About the owner
- An observability/incident-management lead who works at Coralogix, is learning to code, and often drives sessions from a phone.
- Keep explanations short and teach as you go: briefly say *why* when introducing a new tool or pattern.
- Keep PRs small, one roadmap item at a time.

## Conventions
- Python 3.12, `uv` for dependencies, `ruff` for lint/format, `pytest` for tests.
- Telemetry names and labels must match `docs/TELEMETRY.md`. Update that doc in the same PR if they change.
- Never use high-cardinality IDs (vehicle_id, trip_id) as metric labels.
- Tests use recorded MBTA JSON fixtures in `tests/fixtures/`; no live network calls in tests.
- No secrets in the repo. Config comes from env vars; keep `.env.example` up to date.
- Coralogix config (dashboards, alerts, rules) lives in `infra/terraform/`, not click-ops.
- Use OTLP/HTTP to `https://ingress.<CX_DOMAIN>` (works through the sandbox proxy).
