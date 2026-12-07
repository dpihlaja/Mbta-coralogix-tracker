# MBTA data sources

> Check these against the live docs when we start phase 1. MBTA changes things occasionally.
> - V3 API docs (Swagger): https://api-v3.mbta.com/docs/swagger/index.html
> - Developer portal: https://www.mbta.com/developers
> - GTFS-realtime: https://www.mbta.com/developers/gtfs-realtime

## MBTA V3 API (primary)

- **Base URL:** `https://api-v3.mbta.com`
- **Format:** JSON:API (`data`, `included`, `relationships`). Use `include=` to pull related objects in the same call.
- **Auth:** optional `x-api-key` header (or `?api_key=`).
  - Without a key: **20 requests/min**, which is too low for us.
  - With a free key: **1,000 requests/min**. 👉 Register for one (see HUMAN_TODO).
- **Rate-limit headers:** `x-ratelimit-limit`, `x-ratelimit-remaining`, `x-ratelimit-reset`. We'll emit these as pipeline metrics.
- **Caching:** supports `If-Modified-Since` / `Last-Modified`. A 304 is cheap, so we'll use it.
- **Streaming:** most endpoints support `Accept: text/event-stream` (SSE) with `reset`/`add`/`update`/`remove` events. Planned for phase 4.

### Endpoints we use

| Endpoint | Purpose | Poll interval | Filters |
|---|---|---|---|
| `GET /routes` | Route metadata (name, color, type, direction names) | Startup + daily | `filter[type]=0,1,2` (light rail, heavy rail, commuter rail) |
| `GET /stops` | Station metadata (name, lat/lon, parent station) | Startup + daily | `filter[route_type]=0,1` |
| `GET /vehicles` | Live positions, `current_status`, `current_stop_sequence`, `occupancy_status`, `bearing`, `speed`, `updated_at` | **15s** | `filter[route_type]=0,1,2`, `include=trip,stop` |
| `GET /predictions` | Predicted arrival/departure per stop | **30s** | `filter[stop]=<watched stations>` or `filter[route]=…`, `include=schedule,trip` |
| `GET /alerts` | Service alerts: `effect` (DELAY, SUSPENSION, SHUTTLE, STATION_CLOSURE…), `severity` 0–10, `lifecycle`, `informed_entity` | **60s** | `filter[route_type]=0,1,2`, `filter[datetime]=NOW` |
| `GET /schedules` | Scheduled times, to compare against predictions and compute delay | Every 5–15 min (cached) | by route/stop/date |
| `GET /facilities` + `/live_facilities` | Elevator/escalator status (stretch) | 5 min | `filter[type]=ELEVATOR` |

### Route type codes

| `route_type` | Meaning | Examples |
|---|---|---|
| 0 | Light rail | Green Line B/C/D/E, Mattapan |
| 1 | Heavy rail | Red, Orange, Blue |
| 2 | Commuter Rail | CR-Fitchburg, CR-Worcester, … |
| 3 | Bus | 1, 39, SL1–SL5 (Silver Line is bus) |
| 4 | Ferry | Boat-F1, … |

### Derived values (computed by us, not given by the API)

| Value | How |
|---|---|
| **Wait time** at a stop | `min(prediction.arrival_time) - now` for each (stop, route, direction) |
| **Headway** | time between consecutive vehicles reaching `STOPPED_AT` the same stop in the same direction (kept in state) |
| **Delay** | `prediction.arrival_time - schedule.arrival_time` where a schedule is linked (more reliable for CR; subway runs on headways) |
| **Bunching** | headway < 25% of the scheduled headway |
| **Stale vehicle** | `now - vehicle.updated_at > 120s` |
| **Gap / no service** | 0 vehicles on a route during service hours |

## GTFS-realtime feeds (secondary or alternative)

- `https://cdn.mbta.com/realtime/VehiclePositions.pb`
- `https://cdn.mbta.com/realtime/TripUpdates.pb`
- `https://cdn.mbta.com/realtime/Alerts.pb`
- `_enhanced.json` variants are also published (MBTA-specific JSON)

No key and no rate limit (CDN), but you need the static GTFS zip to resolve names. This is what Datadog used. We'll keep it as a fallback, or for a phase-4 "compare the two feeds" experiment.

## Historical / performance data (stretch)

MBTA publishes historical performance data (travel times, headways, dwell times) through its open data portal and the **LAMP** project. We could use it to backfill baselines for anomaly alerts. The old "MBTA Performance API" that Datadog linked may be deprecated, so we need to check before relying on it.

## Terms of use

MBTA data is free to use under the [MBTA Developer license](https://www.mbta.com/developers). Credit MBTA on public dashboards.
