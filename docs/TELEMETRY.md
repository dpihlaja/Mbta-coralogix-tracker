# Telemetry contract

This is the agreement between the collector and Coralogix. Dashboards and alerts depend on these names, so change them here first.

> **Naming:** we define OTel instruments with dots (`mbta.vehicles.active`). In PromQL, Coralogix exposes them with underscores and unit suffixes, for example `mbta_vehicles_active`. We'll confirm the exact translated names in phase 1 and record them here.

## Resource attributes (on every signal)

| Attribute | Value |
|---|---|
| `service.name` | `mbta-collector` |
| `service.version` | git SHA |
| `deployment.environment` | `dev` / `prod` |
| `cx.application.name` | `mbta` (Coralogix Application) |
| `cx.subsystem.name` | `collector` (Coralogix Subsystem) |

## Common labels

| Label | Example | Notes |
|---|---|---|
| `route` | `Red`, `Green-B`, `CR-Worcester` | MBTA route id |
| `route_type` | `heavy_rail`, `light_rail`, `commuter_rail`, `bus` | human-readable |
| `line` | `Red`, `Green`, `Commuter Rail` | groups the Green branches |
| `direction` | `0` / `1` (plus `direction_name`: `Southbound`, `Inbound`…) | |
| `stop` | `place-pktrm` | parent station id |
| `stop_name` | `Park Street` | |
| `status` | `STOPPED_AT`, `IN_TRANSIT_TO`, `INCOMING_AT` | vehicle current_status |

🚫 **Never use as metric labels:** `vehicle_id`, `trip_id`, timestamps. They belong in logs.

## Metrics

### Service health (the "SLIs" of the T)

| Instrument | Type | Unit | Labels | Description |
|---|---|---|---|---|
| `mbta.vehicles.active` | Gauge | `{vehicle}` | route, line, route_type, direction, status | Vehicles currently reporting |
| `mbta.vehicles.stale` | Gauge | `{vehicle}` | route | Vehicles with `updated_at` > 120s old |
| `mbta.stop.wait` | Gauge | `s` | route, stop, stop_name, direction | Time until the next predicted arrival |
| `mbta.headway` | Histogram | `s` | route, stop, direction | Observed gap between consecutive arrivals |
| `mbta.trip.delay` | Histogram | `s` | route, direction | Predicted minus scheduled (where a schedule exists) |
| `mbta.bunching.events` | Counter | `{event}` | route, stop, direction | Headway < 25% of scheduled |
| `mbta.alerts.active` | Gauge | `{alert}` | route, effect, severity_bucket | Active service alerts |
| `mbta.vehicles.occupancy` | Gauge | `{vehicle}` | route, occupancy_status | Where reported (some subway lines, buses) |

### Pipeline self-observability (watching the watcher)

| Instrument | Type | Unit | Labels |
|---|---|---|---|
| `collector.poll.duration` | Histogram | `s` | endpoint |
| `collector.poll.count` | Counter | `{poll}` | endpoint, outcome (`ok`, `not_modified`, `error`, `rate_limited`) |
| `collector.mbta.ratelimit.remaining` | Gauge | `{request}` | — |
| `collector.records.received` | Counter | `{record}` | endpoint |
| `collector.heartbeat` | Gauge | `1` | — (always 1, used for absence alerts) |

## Logs (structured JSON via the OTel Logs SDK)

Every log has `event.name` and `severity`. Body fields:

### `vehicle.state_change` (INFO)
Emitted only when a vehicle's status or stop changes, not on every poll.
```json
{
  "event.name": "vehicle.state_change",
  "vehicle_id": "R-5478A1B2", "label": "1825",
  "route": "Red", "direction": 0, "direction_name": "South",
  "trip_id": "68123456", "stop": "place-pktrm", "stop_name": "Park Street",
  "from_status": "INCOMING_AT", "to_status": "STOPPED_AT",
  "lat": 42.3564, "lon": -71.0624, "bearing": 180, "occupancy_status": "MANY_SEATS_AVAILABLE",
  "vehicle_updated_at": "2026-12-07T14:03:11-05:00"
}
```

### `vehicle.appeared` / `vehicle.disappeared` (INFO)
A train enters or leaves service, or drops out of the feed.

### `mbta.alert` (WARN / ERROR depending on severity)
Emitted when an alert is opened, updated, or closed.
```json
{
  "event.name": "mbta.alert",
  "action": "opened",
  "alert_id": "612345",
  "effect": "SHUTTLE", "cause": "MAINTENANCE", "severity": 7, "lifecycle": "NEW",
  "header": "Shuttle buses replacing Red Line service between JFK/UMass and Ashmont",
  "routes": ["Red"], "stops": ["place-jfk", "place-shmnl"],
  "active_period_start": "...", "active_period_end": "..."
}
```
Severity mapping: 0–3 → INFO, 4–6 → WARN, 7+ → ERROR.

### `arrival.observed` (DEBUG, sent to a low-cost TCO tier)
One per vehicle arrival at a station. This is the raw material for headway analysis in DataPrime.

### Collector operational logs
Standard Python logging bridged to OTel: errors, retries, startup config (secrets redacted).

## Traces

### v1: pipeline traces
- Root span `poll_cycle` (attribute `endpoint`)
  - Child `HTTP GET` spans from `opentelemetry-instrumentation-httpx`
  - Child `transform` span with `records.in` and `events.out` attributes

This lets you look at the collector itself in Coralogix APM, the same way you would for a real service.

### Stretch: "a train trip is a trace" 🚇
Model each `trip_id` as a trace: root span = the whole trip, one child span per stop-to-stop segment (`Park Street → Downtown Crossing`), with dwell time as span events. The APM service map then shows the subway network, and span latency is travel time. It's an unusual use of tracing and a good demo. Spans finish when the trip completes, so the collector keeps open trips in state.

## Coralogix-side processing

| Feature | Use |
|---|---|
| **Parsing rules** | Probably unnecessary because we send structured JSON; kept as a learning exercise (for example, extracting `line` from `route`) |
| **Events2Metrics** | `mbta.alert` logs → `cx_mbta_alerts_opened_total{effect,route}` counter |
| **TCO policies** | `arrival.observed` → Monitoring or Compliance tier; `mbta.alert` → Frequent Search |
| **Recording rules** | Pre-compute `avg_over_time` headway per line for fast dashboards |
