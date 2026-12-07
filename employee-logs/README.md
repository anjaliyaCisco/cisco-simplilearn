# Employee Management API with Logging

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white) ![Pydantic](https://img.shields.io/badge/Pydantic_v2-E92063?logo=pydantic&logoColor=white)

A FastAPI employee CRUD API that logs application events to both the console and a log file. It is organized into API, service, and repository layers, and employee records are kept in memory.

## Features

- Create, list, retrieve, update, and delete employees.
- Unique email addresses, stored in lowercase; duplicates are rejected with 409.
- Partial updates: `PUT` changes only the fields included in the request body.
- Startup, shutdown, and every successful service operation are logged to the console and to `app.log`.
- Health check endpoint and interactive docs at `/docs`.

## Tech stack

| Layer | Technology |
| --- | --- |
| API | FastAPI, Pydantic v2 |
| Server | Uvicorn |
| Storage | In-memory Python dictionary |
| Logging | Python standard library `logging` |

## Project structure

```text
employee-logs/
├── main.py                      # Entry point; re-exports app from app.main
├── requirements.txt             # fastapi, uvicorn[standard]
├── app.log                      # Log file from previous runs (appended to on each run)
└── app/
    ├── main.py                  # FastAPI app, startup/shutdown logging, /health
    ├── logger.py                # Logger with console and file handlers
    ├── schemas.py               # Pydantic request and response models
    ├── models.py                # EmployeeNotFoundError, EmployeeAlreadyExistsError
    ├── api/
    │   └── employees.py         # /employees routes and HTTP error mapping
    ├── services/
    │   └── employee_service.py  # Business operations and log messages
    └── repositories/
        └── employee_repository.py  # In-memory storage, ID assignment, email uniqueness
```

## Getting started

### Prerequisites

- Python 3.10 or newer (the schemas use `str | None` type syntax)

### Installation

```bash
cd employee-logs
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

### Run

From the `employee-logs` folder:

```bash
uvicorn main:app --reload
```

Open http://127.0.0.1:8000/docs to try the endpoints.

## API reference

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/health` | Returns `{"status": "ok"}` |
| GET | `/employees` | List all employees |
| GET | `/employees/{employee_id}` | Get one employee (404 if not found) |
| POST | `/employees` | Create an employee (201; 409 if the email exists) |
| PUT | `/employees/{employee_id}` | Update the fields provided (404 if not found, 409 if the email exists) |
| DELETE | `/employees/{employee_id}` | Delete an employee (204; 404 if not found) |

Field rules (from `app/schemas.py`):

- `name` and `department`: 2 to 100 characters.
- `email`: 3 to 255 characters.
- `salary`: a number of at least 0.

All four fields are required on POST. On PUT, every field is optional. Invalid bodies return FastAPI's standard 422 error.

### Request example

```bash
curl -X POST http://127.0.0.1:8000/employees \
  -H 'Content-Type: application/json' \
  -d '{"name":"Maya","email":"Maya@Example.com","department":"Engineering","salary":75000}'
```

Response (201):

```json
{
  "id": 1,
  "name": "Maya",
  "email": "maya@example.com",
  "department": "Engineering",
  "salary": 75000.0
}
```

## How it works

```text
HTTP request
    |
app/api/employees.py          routes; maps domain errors to 404 / 409
    |
app/services/employee_service.py   calls the repository, writes a log line
    |
app/repositories/employee_repository.py   dict of employees, set of emails, next ID
```

`app/logger.py` returns a logger named `employee_app` at INFO level with two handlers: a console `StreamHandler` and a `FileHandler`. The log file path is resolved relative to the code, so it is always `employee-logs/app.log`, whatever directory the server is started from. The logger is only configured once, even though both `app/main.py` and the service request it.

Log format:

```text
%(asctime)s | %(levelname)s | %(name)s | %(message)s
```

Sample log output:

```text
2026-11-26 06:23:30,174 | INFO | employee_app | Employee Management API started
2026-11-26 06:24:53,223 | INFO | employee_app | Created employee id=1 email=maya@example.com
2026-11-26 06:24:53,232 | INFO | employee_app | Listed 1 employees
2026-11-26 06:29:08,499 | INFO | employee_app | Fetched employee id=1
2026-11-26 06:29:55,568 | INFO | employee_app | Updated employee id=1
2026-11-26 06:31:12,904 | INFO | employee_app | Deleted employee id=1
2026-11-26 06:35:40,117 | INFO | employee_app | Employee Management API stopped
```

## Notes and limitations

- Only successful operations are logged. Failed requests (404, 409, 422) do not produce a log line from the application logger.
- Data is kept in memory and is lost when the server restarts.
- `email` is only checked for length; its format is not validated.
- Startup and shutdown logging use `@app.on_event`, which newer FastAPI versions mark as deprecated in favor of lifespan handlers.
- There are no automated tests and no authentication.
