# Dashboards and alerts

## Dashboard 1: "The T at a Glance" (the public-style showpiece)

```
┌──────────────────────────────────────────────────────────────────────────┐
│ 🔴 Red   🟠 Orange   🔵 Blue   🟢 Green   🟣 CR    ← status tiles          │
│ (vehicles active · avg wait · active alerts, colored by health)          │
├───────────────────────────────────┬──────────────────────────────────────┤
│ Vehicles in service by line       │ Active service alerts (table)        │
│ (stacked area, 24h)               │ effect · route · header · since      │
├───────────────────────────────────┼──────────────────────────────────────┤
│ Avg headway by line vs scheduled  │ Next train at watched stations       │
│ (line chart)                      │ Park St · DTX · South Sta · North    │
│                                   │ Sta · State · Downtown (table)       │
├───────────────────────────────────┴──────────────────────────────────────┤
│ Live vehicle map (Geo widget, lat/lon from vehicle.state_change logs)    │
├───────────────────────────────────┬──────────────────────────────────────┤
│ Bunching events / hour by line    │ Commuter Rail delay p50/p90 by line  │
└───────────────────────────────────┴──────────────────────────────────────┘
```

Widgets use a mix of PromQL (metrics) and DataPrime (logs) queries, which is deliberate so you learn both.

Example queries (draft; to be checked in phase 2):

```promql
# vehicles in service per line
sum by (line) (mbta_vehicles_active)

# p90 headway at Park Street, Red Line, last 30m
histogram_quantile(0.9, sum by (le) (rate(mbta_headway_seconds_bucket{route="Red",stop="place-pktrm"}[30m])))
```

```dataprime
source logs
| filter $d.event.name == 'mbta.alert' && $d.action == 'opened'
| groupby $d.effect aggregate count() as alerts
| orderby alerts desc
```

## Dashboard 2: "Collector Health" (the SRE view)

- Poll success rate by endpoint, poll latency p50/p99
- MBTA rate-limit remaining
- Records received per endpoint
- Exporter errors / dropped spans
- Heartbeat
- Coralogix data usage for the `mbta` application (units/day by pillar)

## Dashboard 3: "Line deep-dive" (variable: `$line`)

Per-station wait times (heat map of stations × time), headway distribution, alert timeline, and occupancy.

---

## Alert catalogue

The alerts are written the way you'd write them for a real service: symptom-based, with an owner and a runbook line.

| # | Name | Type | Condition | Severity | Why |
|---|---|---|---|---|---|
| A1 | **Line has no trains** | Metric threshold | `sum by (line)(mbta_vehicles_active) == 0` for 10m, during service hours (05:30–00:30 ET) | P1 | Total outage, or our feed is broken |
| A2 | **Major service disruption** | Logs immediate | `mbta.alert` with `action=opened` and `effect in (SUSPENSION, SHUTTLE, STATION_CLOSURE)` and `severity >= 7` | P2 | MBTA said so |
| A3 | **Headway blow-out** | Metric threshold | p90 headway > 2× scheduled for 15m on a heavy-rail line | P3 | Slow service with no official alert |
| A4 | **Bunching spike** | Metric threshold | bunching events > N/hour | P4 | Informational, good for trend analysis |
| A5 | **Commuter Rail running late** | Metric threshold | p50 delay > 10 min for 20m on a CR line | P3 | |
| A6 | **Collector heartbeat missing** | Metric absence ("no data") | `collector_heartbeat` absent for 5m | P1 | Meta-monitoring: nothing else works if this is down |
| A7 | **MBTA API errors** | Metric ratio | error polls / total polls > 20% for 5m | P2 | Upstream or key problem |
| A8 | **Rate limit nearly exhausted** | Metric threshold | `ratelimit_remaining` < 50 | P3 | Tune poll intervals |
| A9 | **Anomalous alert volume** | Logs ratio / anomaly | alerts opened today vs 7-day baseline | P4 | Try Coralogix's anomaly-detection alert types |
| A10 | **Collector error logs** | Logs threshold | > 10 ERROR logs from `subsystem=collector` in 5m | P3 | |

**Routing:** v1 sends to email or a personal Slack webhook. P1/P2 could later go to an incident tool to rehearse incident-management workflows. Flapping control: each alert has a 30-minute re-notify window and auto-resolves.

**Service hours:** use Coralogix alert scheduling ("active when") so A1/A3/A5 don't fire overnight.

## Public sharing

Datadog has public screenboard links. **Open question for the human:** does Coralogix support public or anonymous dashboard links in your org/plan? If not, options are:
1. Screenshots or GIFs in the README (simplest)
2. A tiny static status page (GitHub Pages) that reads a JSON snapshot the collector writes. This doesn't depend on Coralogix sharing.
3. A read-only viewer user
