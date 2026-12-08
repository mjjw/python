# Aircraft Maintenance Diagnostics - DDS Service

A mock aircraft maintenance diagnostics service built on [Eclipse Cyclone DDS](https://cyclonedds.io/) (Python) with a FastAPI web layer. It runs in a single Docker container and listens on **port 8035**.

A built-in simulator publishes engine telemetry and faults over DDS, an analyzer subscribes to them and publishes maintenance alerts, and the web layer exposes everything through a REST API, a live event stream and a dashboard.

## Quick start

```bash
docker compose up --build
```

Or without Compose:

```bash
docker build -t aircraft-maint-dds .
docker run --rm -p 8035:8035 aircraft-maint-dds
```

Then open:

| URL | What |
|---|---|
| http://localhost:8035/ | Live dashboard |
| http://localhost:8035/docs | Interactive API docs (Swagger UI) |
| http://localhost:8035/health | Health check |

## Architecture

```
 Simulator ──publish──▶ Maint_EngineTelemetry ──┐
     │                                          ├──▶ Analyzer ──publish──▶ Maint_MaintenanceAlert
     └──────publish──▶ Maint_FaultReport ───────┘
                              │                                   │
 REST POST /api/telemetry,    ▼                                   ▼
 /api/faults ──publish──▶   Web layer (subscribes to all topics) ──▶ REST history + SSE stream + dashboard
```

All three topics use one DDS domain (default `0`) with Reliable reliability and KeepLast(50) history.

### Topics

| Topic | IDL type | Key | Fields |
|---|---|---|---|
| `Maint_EngineTelemetry` | `Maint.EngineTelemetry` | `source_id` | tail_number, engine_id, timestamp, egt_c, n1_pct, n2_pct, oil_pressure_psi, oil_temp_c, vibration_ips, fuel_flow_kgh |
| `Maint_FaultReport` | `Maint.FaultReport` | `fault_id` | tail_number, ata_chapter, code, system, severity (MINOR/MAJOR/CRITICAL), description, timestamp |
| `Maint_MaintenanceAlert` | `Maint.MaintenanceAlert` | `alert_id` | tail_number, source_id, severity (ADVISORY/WARNING/CRITICAL), parameter, message, recommended_action, timestamp |

`source_id` is `<tail>-E<engine>`, for example `N101AC-E1`.

### Alert rules

| Parameter | Warning | Critical |
|---|---|---|
| EGT (`egt_c`) | >= 950 C | >= 1000 C |
| Oil pressure (`oil_pressure_psi`) | <= 30 psi | <= 20 psi |
| Oil temperature (`oil_temp_c`) | >= 150 C | >= 170 C |
| Vibration (`vibration_ips`) | >= 0.8 ips | >= 1.2 ips |

MAJOR faults raise a WARNING alert and CRITICAL faults raise a CRITICAL alert. The same alert (same source, parameter and severity) is suppressed for 30 seconds after it fires.

### Simulator

The mock fleet is three aircraft (`N101AC`, `N202AC`, `N303AC`) with two engines each, publishing telemetry at `SIM_RATE_HZ`. Random faults from a small ATA-coded catalog are published occasionally. Failure scenarios can be injected on a single engine and ramp up gradually:

- `oil_leak`: oil pressure falls while oil temperature rises
- `egt_overtemp`: EGT climbs
- `bearing_wear`: vibration and oil temperature climb

## API

| Method | Path | Description |
|---|---|---|
| GET | `/health` | Service status, DDS domain, simulator flag |
| GET | `/api/fleet` | Latest telemetry per engine, plus alert thresholds |
| GET | `/api/telemetry` | Recent telemetry (`?tail=N101AC&limit=100`) |
| GET | `/api/faults` | Recent faults (`?tail=&limit=50`) |
| GET | `/api/alerts` | Recent alerts (`?tail=&limit=50`) |
| POST | `/api/telemetry` | Publish a telemetry sample onto DDS (returns 202) |
| POST | `/api/faults` | Publish a fault report onto DDS (returns 202) |
| POST | `/api/simulator/inject` | Start or clear a failure scenario on an engine |
| GET | `/api/stats` | Per-topic written/received counts, valid scenarios and engine IDs |
| GET | `/api/stream` | Server-Sent Events: every DDS sample as `{"topic": ..., "data": ...}` |

### Examples

Inject an oil leak, then watch alerts appear:

```bash
curl -X POST localhost:8035/api/simulator/inject \
  -H 'Content-Type: application/json' \
  -d '{"source_id":"N101AC-E1","scenario":"oil_leak"}'

curl localhost:8035/api/alerts?limit=5
```

Clear the scenario:

```bash
curl -X POST localhost:8035/api/simulator/inject \
  -H 'Content-Type: application/json' \
  -d '{"source_id":"N101AC-E1","scenario":null}'
```

Publish a fault:

```bash
curl -X POST localhost:8035/api/faults -H 'Content-Type: application/json' -d '{
  "tail_number": "N202AC",
  "ata_chapter": "29",
  "code": "29-10-05",
  "system": "Hydraulics",
  "severity": "MAJOR",
  "description": "Hydraulic system B low quantity"
}'
```

Publish a custom telemetry sample (unspecified fields default to nominal values):

```bash
curl -X POST localhost:8035/api/telemetry -H 'Content-Type: application/json' \
  -d '{"tail_number":"N202AC","engine_id":1,"egt_c":1010}'
```

Stream live events:

```bash
curl -N localhost:8035/api/stream
```

## Configuration

Set these as environment variables (see `docker-compose.yml`).

| Variable | Default | Description |
|---|---|---|
| `DDS_DOMAIN_ID` | `0` | DDS domain the participant joins |
| `SIM_ENABLED` | `1` | Set to `0` to disable the mock fleet (the service then only listens and relays what is published on the bus) |
| `SIM_RATE_HZ` | `1` | Simulator telemetry rate per engine |
| `CYCLONEDDS_URI` | unset | Path or XML for custom Cyclone DDS configuration (discovery, interfaces) |

## Talking to other DDS participants

Everything works out of the box inside the container. DDS discovery uses multicast, which Docker's default bridge network does not forward between hosts. To exchange data with external DDS participants, either:

- run the container with host networking (`network_mode: host` in `docker-compose.yml`, or `docker run --network host`), or
- supply a Cyclone DDS configuration with unicast peers through `CYCLONEDDS_URI`.

Other participants must use the same domain ID, topic names and type definitions (including key fields) listed above.

## Project layout

```
.
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
└── app/
    ├── dds_bus.py        # IDL types, DDS participant, simulator, analyzer
    ├── main.py           # FastAPI routes and SSE stream
    └── static/index.html # Dashboard
```

## Notes

- History is kept in memory only (up to 3000 telemetry samples, 300 faults, 300 alerts) and is lost when the container restarts.
- This is mock data for demos and development. It is not for use in real maintenance or airworthiness decisions.
- The container runs as a non-root user and includes a Docker `HEALTHCHECK` against `/health`.
