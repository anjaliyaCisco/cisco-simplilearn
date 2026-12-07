# NetPulse Django

![Python](https://img.shields.io/badge/Python-3.12%2B-3776AB?logo=python&logoColor=white) ![Django](https://img.shields.io/badge/Django-6.1-092E20?logo=django&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)

NetPulse Django is an independent Django implementation of the NetPulse network-monitoring scenario. It uses the Django ORM, SQLite, Django Admin, and server-rendered templates to show a device overview and a searchable inventory. It does not use React, FastAPI, Django REST Framework, or any database from the other NetPulse project.

## Features

- **Dashboard** with total, online, and offline device counts and the number of distinct locations.
- **Inventory page** with a search box (device name, ID, IP address, or location) and device-type and status filters.
- **Django Admin** for adding and editing devices, with list columns, search, and filters by type and status.
- **Idempotent seed command** that inserts 15 predefined devices across 5 cities without overwriting existing records.
- **Test suite** covering the model, admin registration, dashboard counts, inventory filters, and the seed command.

## Screenshots

The inventory page at `/devices/` after seeding, with the search box, device-type and status filters, and the device table:

![NetPulse Django inventory page](Screenshot%202026-12-03%20122210.png)

The Django Admin site at `/admin/`, where the Devices model is registered alongside Users and Groups:

![NetPulse Django admin site](Screenshot%202026-12-03%20122316.png)

## Tech stack

| Layer | Technology |
| --- | --- |
| Web framework | Django 6.1 (MTV: models, templates, views) |
| Database | SQLite (`db.sqlite3`) through the Django ORM |
| Admin | Django Admin |
| Frontend | Django templates and plain CSS |
| Testing | Django test runner (`django.test.TestCase`) |

## Project structure

```text
net-pulse-django/
├── manage.py
├── requirements.txt
├── netpulse_django/
│   ├── settings.py              # Installed apps, SQLite database, static files
│   ├── urls.py                  # Routes for dashboard, inventory, and admin
│   ├── asgi.py
│   └── wsgi.py
├── devices/
│   ├── models.py                # Device model
│   ├── views.py                 # dashboard and device_list views
│   ├── admin.py                 # DeviceAdmin configuration
│   ├── tests.py                 # Model, view, and seed tests
│   ├── migrations/
│   │   └── 0001_initial.py      # Creates the Device table
│   ├── management/commands/
│   │   └── seed_devices.py      # python manage.py seed_devices
│   └── templates/
│       ├── base.html            # Shared layout and navigation
│       └── devices/
│           ├── dashboard.html   # Overview totals
│           └── device_list.html # Inventory table and filters
└── static/
    └── css/netpulse.css         # Site styles
```

## Getting started

### Prerequisites

- Python 3.12 or newer (required by Django 6.1)

### Installation

macOS / Linux:

```bash
cd net-pulse-django
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
```

Windows PowerShell:

```powershell
cd net-pulse-django
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
```

`createsuperuser` creates the account you use to sign in to Django Admin. Do not commit credentials or share passwords.

### Run

```bash
python manage.py runserver 127.0.0.1:8085
```

Then open:

| Page | URL |
| --- | --- |
| Dashboard | http://127.0.0.1:8085/ |
| Inventory | http://127.0.0.1:8085/devices/ |
| Admin | http://127.0.0.1:8085/admin/ |

`ALLOWED_HOSTS` is limited to `127.0.0.1` and `localhost`.

### Seed data

The inventory is empty until you add devices. To load the demo data, run:

```bash
python manage.py seed_devices
```

The command inserts 15 predefined devices (5 routers, 5 switches, and 5 servers in Chennai, Bengaluru, Hyderabad, Coimbatore, and Mumbai) using `get_or_create(device_id=..., defaults=...)`. It never overwrites or deletes existing records, and it prints the number of devices created, already existing, and the current total. On a fresh database the totals are 15 devices, 11 online, 4 offline, and 5 locations. Running it a second time inserts 0 records.

## URL reference

This project serves HTML pages rather than a JSON API.

| Method | URL | View | Description |
| --- | --- | --- | --- |
| GET | `/` | `dashboard` | Device totals and location count |
| GET | `/devices/` | `device_list` | Inventory table with optional filters |
| GET, POST | `/admin/` | Django Admin | Add, edit, and delete devices (sign-in required) |

### Query parameters for `/devices/`

| Parameter | Description |
| --- | --- |
| `search` | Case-insensitive match on device name, device ID, IP address, or location |
| `device_type` | `Router`, `Switch`, or `Server` |
| `status` | `Online` or `Offline` |

For example, `/devices/?device_type=Server&status=Offline` lists offline servers. Values are case-sensitive and match the model choices.

## Data model

`devices.Device`:

| Field | Type | Notes |
| --- | --- | --- |
| `device_id` | `CharField(20)` | Unique |
| `device_name` | `CharField(100)` | |
| `device_type` | `CharField(10)` | `Router`, `Switch`, or `Server` |
| `ip_address` | `GenericIPAddressField` | IPv4 or IPv6 |
| `status` | `CharField(10)` | `Online` or `Offline`; defaults to `Online` |
| `location` | `CharField(100)` | |
| `created_at` | `DateTimeField` | Set automatically on creation |

Devices are ordered by `device_id`, and each one displays as `<device_id> - <device_name>`.

### Django ORM examples

Try these in `python manage.py shell`:

```python
from devices.models import Device

Device.objects.all()
Device.objects.count()
Device.objects.filter(status='Online')
Device.objects.filter(device_type='Router')
Device.objects.filter(location='Chennai')
Device.objects.filter(device_name__icontains='server')
```

Each query is translated into an SQL `SELECT` statement against `db.sqlite3`.

## Running tests

From the `net-pulse-django` folder with the virtual environment active:

```bash
python manage.py test
```

Additional checks:

```bash
python manage.py check
python manage.py makemigrations --check --dry-run
python manage.py showmigrations devices
```

The tests verify the default status, the unique `device_id` constraint, the readable string form, admin registration, dashboard counts, inventory search, type and status filters, the empty-results message, and that running `seed_devices` twice preserves an existing record.

## How it works

The project follows Django's Model-Template-View (MTV) pattern:

```text
Browser
   │  GET /devices/?search=router
   ▼
URL route        (netpulse_django/urls.py)
   ▼
View             (devices/views.py: device_list)
   │  builds a filtered QuerySet
   ▼
Model / ORM      (devices/models.py: Device)
   ▼
SQLite           (db.sqlite3)
   ▼
Template         (devices/templates/devices/device_list.html)
   ▼
Browser          (rendered HTML)
```

- The `dashboard` view counts all devices, online devices, offline devices, and distinct locations, then renders `dashboard.html`.
- The `device_list` view reads `search`, `device_type`, and `status` from the query string, narrows the QuerySet with `filter()` and `Q` objects, and renders the table. When nothing matches, the template shows "No devices match the current inventory filters."
- The Add Device button on both pages links to the Django Admin add form, so adding devices requires a superuser or staff account.

## Course milestones

Suggested evidence to capture for the course submission:

- The Django Admin Devices list with its Add and Change controls
- Dashboard totals
- The inventory with search and type/status filters
- The empty inventory state before seeding
- Output from running the seed command twice
- Passing test output

## Notes and limitations

- This is a development setup: `DEBUG` is on and `SECRET_KEY` is hard-coded in `settings.py`. Do not deploy it as is.
- There is no public form for adding or editing devices; all changes go through Django Admin.
- The admin search covers device ID, name, and IP address, while the inventory page search also includes location.
- `db.sqlite3` and `.venv/` are excluded from Git by the project's `.gitignore`.
