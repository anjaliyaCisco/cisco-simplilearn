# NetPulse

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white) ![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-2-D71F00?logo=sqlalchemy&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white) ![React](https://img.shields.io/badge/React-19-20232A?logo=react&logoColor=61DAFB) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white) ![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white) ![pytest](https://img.shields.io/badge/pytest-0A9EDC?logo=pytest&logoColor=white)

NetPulse is a small, modular network-device monitoring application. A FastAPI backend stores devices and offline-transition alerts in a local SQLite database, and a React dashboard shows the inventory, filters, and alert analytics. Data persists across server restarts; the device probe is simulated and never contacts real devices.

## Features

- **Device registration** with validation: unique `device_id`, nonempty `name`, `device_type` of `router`, `switch`, or `server`, and a valid IPv4 `ip_address`. `status` is optional and defaults to `online`.
- **Filtering, search, and pagination** on `GET /devices` by status, device type, and a free-text search across device ID, name, and IP address.
- **Automatic offline alerts**: an alert is recorded the first time an existing device changes from `online` to `offline`. The status change and its alert are saved atomically.
- **Analytics endpoint** built on SQLite aggregations and joins: totals, online/offline counts by type, alerts per device, devices with repeated alerts, and the ten latest alerts.
- **Simulated async probe** that demonstrates FastAPI's asynchronous request handling.
- **Structured JSON logging** with request-ID correlation, sensitive-field redaction, and log rotation.
- **React dashboard** with summary cards, device and alert analytics, an Add Device form, and inventory filters.
- **Repeatable seed scripts** for 15 demo devices and 4 demo alerts, with automatic SQLite backups before alert changes.
- **Isolated CRUD demo** that runs against a temporary SQLite database.

## Screenshots

The dashboard after seeding the 15 demo devices and 4 demo alerts. Summary cards show totals, and the analytics panels show online/offline counts per device type and devices with repeated alerts:

![NetPulse dashboard summary and analytics](result/Screenshot%202026-12-07%20092908.png)

The latest-alerts list, showing the seeded demo alerts with device names, IDs, and timestamps:

![NetPulse latest alerts](result/Screenshot%202026-12-07%20092940.png)

The device directory with search, status, and device-type filters:

![NetPulse device directory](result/Screenshot%202026-12-07%20093003.png)

## Tech stack

| Layer | Technology |
| --- | --- |
| API | FastAPI, Pydantic, Uvicorn (ASGI server) |
| Persistence | SQLAlchemy 2, SQLite (`netpulse.db`) |
| Logging | structlog (JSON lines with rotating file handler) |
| Frontend | React 19, TypeScript, Vite |
| Testing | pytest, httpx (FastAPI `TestClient`) |

## Project structure

```text
net-pulse/
├── app/
│   ├── main.py                    # App factory, request-ID middleware, error handlers, /health
│   ├── models.py                  # Pydantic request/response models and validation
│   ├── events.py                  # Creates the online-to-offline alert
│   ├── logging_config.py          # structlog JSON logging, redaction, rotation
│   ├── db/
│   │   ├── database.py            # Engine, session factory, request-scoped session
│   │   └── models.py              # SQLAlchemy tables: devices, alerts
│   ├── repositories/
│   │   ├── contracts.py           # DeviceRepository protocol
│   │   ├── sqlalchemy_device_repository.py  # SQLite-backed repository
│   │   ├── device_repository.py   # In-memory repository (used by unit tests)
│   │   └── analytics_repository.py          # Aggregation and join queries
│   ├── routes/
│   │   └── devices.py             # Device, alert, analytics, and probe routes
│   └── services/
│       ├── device_service.py      # Registration and status-transition rules
│       └── probe.py               # Simulated async device probe
├── examples/
│   ├── sqlite_crud_demo.py        # Create/Read/Update/Delete on a temporary database
│   └── async_probe_demo.py        # Sequential vs concurrent probe timing
├── scripts/
│   ├── seed_devices.py            # Inserts 15 demo devices
│   └── seed_alerts.py             # Seeds or removes 4 demo alerts, with backup
├── frontend/
│   ├── src/
│   │   ├── App.tsx                # Inventory, filters, Add Device form
│   │   ├── Analytics.tsx          # Device and alert analytics panels
│   │   ├── main.tsx
│   │   └── index.css
│   ├── index.html
│   ├── package.json
│   └── vite.config.ts             # Dev proxy for /devices and /analytics
├── tests/
│   ├── test_database_api.py       # API, persistence, analytics, logging tests
│   ├── test_device_service.py     # Service-layer unit tests
│   └── test_seed_devices.py       # Seed script and backup tests
├── result/                        # Screenshots
└── requirements.txt
```

Files created at runtime: `netpulse.db` (in the directory you start the server from), `logs/netpulse.jsonl`, and `backups/` (created by the alert seed script).

## Getting started

### Prerequisites

- Python 3.10 or newer
- Node.js 20.19+ or 22.12+ (required by Vite) and npm, for the dashboard

### Installation

Create a virtual environment inside the project folder and install the backend dependencies.

macOS / Linux:

```bash
cd net-pulse
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Windows PowerShell:

```powershell
cd net-pulse
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

Install the frontend dependencies:

```bash
cd frontend
npm install
```

### Run

Run all Python commands from the `net-pulse` folder with the virtual environment active. The database path is relative (`./netpulse.db`), so starting from another folder creates a separate database there.

1. Start the API:

   ```bash
   python -m uvicorn app.main:app --reload
   ```

   Open http://127.0.0.1:8000/docs for the interactive Swagger UI. The OpenAPI schema is at http://127.0.0.1:8000/openapi.json.

2. (Optional) Seed the 15 demo devices:

   ```bash
   python scripts/seed_devices.py
   ```

   The script skips any demo device whose name or IP address already exists, generates stable IDs from IP addresses (for example `DEMO-192-168-60-11`), and prints inserted and skipped totals. It never updates or deletes existing devices. On a fresh database it inserts 15 devices: 11 online and 4 offline.

3. (Optional) Seed the 4 demo alerts. The database file must already exist and contain at least one device:

   ```bash
   python scripts/seed_alerts.py            # seed missing demo alerts
   python scripts/seed_alerts.py            # run again: nothing new is inserted
   python scripts/seed_alerts.py --cleanup  # remove only the demo alerts
   ```

   Demo alerts are identified by their marked messages (`[NetPulse Hands-on 7 DEMO n/4] ...`). Each run first writes a consistent SQLite backup to `backups/netpulse-before-alert-demo-<timestamp>.db`. Existing devices and unmarked alerts are never modified. Keep backups private and out of source archives.

4. Start the dashboard in a second terminal:

   ```bash
   cd frontend
   npm run dev
   ```

   Open the URL Vite prints (by default http://localhost:5173). The Vite dev server proxies `/devices` and `/analytics` to `http://127.0.0.1:8000`, so keep the API running. `npm run build` type-checks the code and produces a production build.

5. (Optional) Run the standalone examples:

   ```bash
   python -m examples.sqlite_crud_demo   # CRUD on a temporary database
   python -m examples.async_probe_demo   # sequential vs concurrent probes
   ```

   The CRUD demo creates a temporary SQLite database, performs Create, Read, Update, and Delete, and removes the database when it exits. It does not touch `netpulse.db` and does not add a public DELETE endpoint.

## API reference

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/health` | Health check; returns `{"status": "ok"}` |
| POST | `/devices` | Register a device. Returns 201; 409 if the ID exists; 422 on invalid input |
| GET | `/devices` | List devices, with optional filters and pagination |
| GET | `/devices/summary` | Total, online, and offline counts plus the sorted list of device types present |
| GET | `/devices/{device_id}` | Get one device; 404 if not found |
| PATCH | `/devices/{device_id}/status` | Set status to `online` or `offline`; 404 if not found |
| GET | `/devices/{device_id}/probe` | Simulated probe; returns `device_id`, `reachable: true`, `simulated: true` |
| GET | `/alerts` | List all alerts in insertion order |
| GET | `/analytics/devices` | Aggregated device and alert analytics |

### Query parameters for `GET /devices`

| Parameter | Description |
| --- | --- |
| `status` | `online` or `offline` |
| `device_type` | `router`, `switch`, or `server` |
| `search` | Case-insensitive substring match on device ID, name, or IP address |
| `limit` | Page size, 1 to 100 |
| `offset` | Number of rows to skip, 0 or more. If given without `limit`, the page size defaults to 20 |

Results are always ordered by `device_id`. Without `limit` or `offset`, all matches are returned. For example, `/devices?search=Cisco&status=online&device_type=router` returns matching online routers.

### Request examples

Register a device:

```bash
curl -X POST http://127.0.0.1:8000/devices \
  -H "Content-Type: application/json" \
  -d '{"device_id": "RTR-101", "name": "Branch Router", "device_type": "router", "ip_address": "192.168.10.1", "status": "online"}'
```

Take it offline (this creates one alert):

```bash
curl -X PATCH http://127.0.0.1:8000/devices/RTR-101/status \
  -H "Content-Type: application/json" \
  -d '{"status": "offline"}'
```

### Analytics response

`GET /analytics/devices` returns:

| Field | Meaning |
| --- | --- |
| `total_devices`, `online_devices`, `offline_devices` | Device counts |
| `by_type` | Online and offline counts per device type |
| `total_alerts` | Count of all alert rows |
| `alerts_per_device` | Alert count for every device, including devices with zero alerts |
| `repeated_alert_devices` | Devices with more than one alert, most alerts first |
| `latest_alerts` | The ten most recent alerts, with the device name |

`total_alerts` counts every alert row. The per-device lists and `latest_alerts` join to existing devices, so alerts whose `device_id` does not match a device are excluded from those lists. Results are ordered deterministically by device ID, or by timestamp and alert ID.

### Request IDs

Every response includes an `X-Request-ID` header. Clients may send their own `X-Request-ID` of 1 to 64 characters using letters, numbers, `_`, or `-`; any other value is replaced with a generated ID.

## Running tests

From the `net-pulse` folder with the virtual environment active:

```bash
python -m pytest -q
```

Use `python -m pytest` rather than bare `pytest` so the project folder is on the import path. The suite covers:

- Service rules with the in-memory repository (registration, duplicates, alerts, summary, probe).
- API behaviour against a temporary SQLite database: validation, filters, pagination bounds, persistence across restarts, analytics, and atomic rollback of a status change and its alert.
- Logging: request-ID correlation, warning events for 404 and 409, safe error logging without exception messages, and redaction.
- Seed scripts: idempotence, preservation of unrelated data, and backups.

## How it works

```text
Browser (React, Vite dev server :5173)
        │  /devices, /analytics  (proxied)
        ▼
FastAPI routes  (app/routes/devices.py)
        │  HTTP handling, maps domain errors to 404 / 409
        ▼
DeviceService   (app/services/device_service.py)
        │  registration and status-transition rules
        ├──► create_offline_alert (app/events.py) on online -> offline
        ▼
Repository      (SQLAlchemyDeviceRepository / AnalyticsRepository)
        │  all database reads and writes
        ▼
SQLite          (netpulse.db: devices, alerts)
```

- **Layers.** Routes handle HTTP requests and translate service errors into HTTP responses. The service applies the business rules. The repository owns all database access. The event function records an alert when an existing device first changes from online to offline; registering a device as offline or repeating an offline update does not create another alert.
- **Transactions.** Each request gets its own SQLAlchemy session. The session commits once after a successful request and rolls back if an exception occurs, so a status change and its alert are saved together or not at all.
- **ASGI and threading.** Uvicorn is the ASGI server that runs the FastAPI application. ASGI supports asynchronous endpoints such as the simulated probe. The database routes use synchronous SQLAlchemy sessions and synchronous handlers, so FastAPI runs them in its thread pool instead of blocking the event loop. This differs from the older synchronous WSGI interface, which has no native async request model.
- **API documentation.** FastAPI generates `/openapi.json` from the declared routes, request and response models, status codes, and metadata. Swagger UI at `/docs` reads that schema to render the interactive reference.
- **Dashboard.** The summary cards always count the full inventory. The search, status, and device-type filters are sent to `GET /devices` as query parameters, and Clear filters restores the full table. Analytics are fetched independently of the filters and refresh after a device is added or when Refresh is selected.
- **Schema and query plan.** `alerts.device_id` refers to `devices.device_id` without a declared foreign key. SQLite uses the device primary-key index and an automatic index for the outer join; the small alerts table is scanned, and temporary B-trees are used for grouping and ordering. No permanent index is added for this demo-sized dataset.

### Logging

- Application events are written as one JSON object per line to `logs/netpulse.jsonl`. Uvicorn startup and access messages stay as plain text in the terminal.
- The request ID correlates all events from one HTTP request, and the device ID identifies the affected device.
- INFO records successful workflow events, WARNING records handled 404 and 409 domain errors, and ERROR records unexpected failures with a stack trace (file, line, function) that omits exception messages.
- The log file rotates at 5 MB and keeps three backups.
- Do not log request bodies, credentials, personal data, or whole exception messages. As a safety net, a final processor masks top-level fields named `password`, `token`, `api_key`, `authorization`, or `secret` (case-insensitive). It does not inspect nested objects.

## Course milestones

- **Hands-on 5:** Filtering, search, and pagination on `GET /devices`; the device seed script; the React dashboard.
- **Hands-on 6:** The Add Device form and dashboard filters wired to the API.
- **Hands-on 7:** The analytics endpoint and panels, the alert seed script with backups, the isolated CRUD demo, and structured logging.

## Notes and limitations

- The probe is simulated: it waits 0.2 seconds and always reports the device as reachable.
- There is no authentication, and there are no endpoints to delete devices or alerts.
- The database location depends on the current working directory, while the log file is always written to `net-pulse/logs/`.
- `scripts/seed_alerts.py` requires an existing `netpulse.db` with at least one device; run the API once or seed devices first.
- The Vite proxy only forwards `/devices` and `/analytics`. `/alerts` and `/health` are available directly on port 8000.
