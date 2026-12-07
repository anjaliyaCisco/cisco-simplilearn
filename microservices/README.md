# Employee Microservices

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB) ![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)

An employee directory split into three FastAPI services: an API Gateway, a Department Service, and an Employee Service that stores data in MongoDB. A React dashboard talks only to the gateway, and each request is forwarded service to service over HTTP.

## Features

- List employees, look one up by ID, and add new employees through a single gateway.
- Health checks: the gateway reports whether the downstream services are reachable, and the Employee Service checks its MongoDB connection.
- Errors are passed back up the chain: duplicate IDs return `409`, unknown IDs return `404`, and unreachable services or databases return `503`.
- React dashboard with a gateway status indicator, search by name, department, email, or ID, an employee detail panel, and an Add Employee dialog.
- A seed script that inserts three sample employees.

## Tech stack

| Layer | Technology |
| --- | --- |
| Frontend | React 19, Vite |
| Services | Python, FastAPI, Uvicorn, Pydantic |
| Service-to-service calls | httpx (async) |
| Database | MongoDB through PyMongo |

## Project structure

```text
microservices/
├── APIGateway/
│   └── main.py              # Public entry point; forwards to the Department Service
├── DepartmentService/
│   └── main.py              # Forwards employee requests to the Employee Service
├── EmployeeService/
│   ├── main.py              # Employee CRUD endpoints backed by MongoDB
│   ├── database.py          # MongoDB client (database "company", collection "employees")
│   └── seed_data.py         # Inserts or updates three sample employees
├── Frontend/
│   ├── src/
│   │   ├── App.jsx          # Employee directory dashboard
│   │   ├── main.jsx
│   │   └── styles.css
│   ├── package.json
│   └── vite.config.js       # Proxies /api to the API Gateway
└── requirements.txt         # Python dependencies shared by all three services
```

## Services and ports

The ports below are the ones the code expects: the service URL defaults point to `8001` and `8002`, and the frontend proxy points to `8000`. Uvicorn does not read these from the code, so pass `--port` when you start each service.

| Service | Port | Calls | Environment variables |
| --- | --- | --- | --- |
| API Gateway | `8000` | Department Service, and the Employee Service for its health check | `DEPARTMENT_SERVICE_URL` (default `http://127.0.0.1:8002`), `EMPLOYEE_SERVICE_URL` (default `http://127.0.0.1:8001`) |
| Department Service | `8002` | Employee Service | `EMPLOYEE_SERVICE_URL` (default `http://127.0.0.1:8001`) |
| Employee Service | `8001` | MongoDB | `MONGO_URL` (default `mongodb://127.0.0.1:27017`) |
| Frontend (Vite) | `5173` | API Gateway, through the `/api` proxy | None |

## Architecture

```text
Browser
   |
   v
Frontend (Vite dev server, 127.0.0.1:5173)
   |  /api/*  is proxied, with the /api prefix removed
   v
API Gateway (:8000)
   |  /department/employees...
   v
Department Service (:8002)
   |  /employees...
   v
Employee Service (:8001)
   |
   v
MongoDB (:27017, database "company", collection "employees")
```

The gateway's `/health` endpoint also calls the Employee Service's `/health` directly.

## Getting started

### Prerequisites

- Python 3
- Node.js and npm
- A running MongoDB server on `127.0.0.1:27017`, or set `MONGO_URL`

### Installation

Install the Python dependencies once for all three services:

```bash
cd microservices
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Install the frontend dependencies:

```bash
cd microservices/Frontend
npm install
```

Optionally, load sample data. Run the script from inside `EmployeeService/`, because it imports `database.py` from the current directory:

```bash
cd microservices/EmployeeService
python seed_data.py
```

### Run

Start each part in its own terminal, with the virtual environment activated in each Python terminal. Each service must be started from inside its own folder, because every service has its own `main.py`.

Terminal 1, Employee Service:

```bash
cd microservices/EmployeeService
uvicorn main:app --port 8001 --reload
```

Terminal 2, Department Service:

```bash
cd microservices/DepartmentService
uvicorn main:app --port 8002 --reload
```

Terminal 3, API Gateway:

```bash
cd microservices/APIGateway
uvicorn main:app --port 8000 --reload
```

Terminal 4, Frontend:

```bash
cd microservices/Frontend
npm run dev
```

Open http://127.0.0.1:5173. Each service also serves Swagger documentation at `/docs`, for example http://127.0.0.1:8000/docs for the gateway.

## API reference

### API Gateway (port 8000)

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/` | Returns a "running" message |
| `GET` | `/health` | Checks the Department and Employee services. Returns `200` with `status: ok`, or `503` with `status: degraded`. |
| `GET` | `/department/employees` | Get all employees |
| `POST` | `/department/employees` | Add an employee (returns `201`) |
| `GET` | `/department/employees/{emp_id}` | Get one employee |

### Department Service (port 8002)

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/` | Returns a "running" message |
| `GET` | `/department/employee-service/health` | Returns the Employee Service's health response |
| `GET` | `/department/employees` | Get all employees from the Employee Service |
| `POST` | `/department/employees` | Add an employee through the Employee Service |
| `GET` | `/department/employees/{emp_id}` | Get one employee from the Employee Service |

### Employee Service (port 8001)

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/` | Returns a "running" message |
| `GET` | `/health` | Pings MongoDB. Returns `503` if the database is unavailable. |
| `GET` | `/employees` | Get all employees, sorted by `emp_id` |
| `POST` | `/employees` | Add an employee. Returns `409` if the ID already exists. |
| `GET` | `/employees/{emp_id}` | Get one employee, or `404` if not found |

All three services accept the same employee body:

```json
{
  "emp_id": 1,
  "name": "Alice",
  "department": "Engineering",
  "email": "alice@example.com"
}
```

`emp_id` must be greater than 0. `name` and `department` must be 1 to 100 characters, and `email` 3 to 200 characters.

## How it works

- The frontend calls relative URLs such as `/api/department/employees`. The Vite dev server proxies anything under `/api` to `http://127.0.0.1:8000` and strips the `/api` prefix, so the browser never calls the services directly.
- The gateway and the Department Service validate the request body with the same Pydantic model, then forward it with an async httpx client using a 5-second timeout.
- Each hop translates downstream errors. A `404` or `409` from the service below is re-raised with the same status code, other HTTP errors keep their status code with a generic message, and connection failures become `503`.
- The Employee Service checks for an existing `emp_id` before inserting, and hides MongoDB's `_id` field from responses.

## Notes and limitations

- There are no update or delete endpoints; the services support list, get by ID, and create only.
- The `/api` proxy only exists in the Vite dev server. A production build served on its own will not reach the gateway without a separate proxy.
- `Frontend/dist/` is committed build output. Run `npm run build` to regenerate it after changing `src/`.
- There are no automated tests and no authentication.
