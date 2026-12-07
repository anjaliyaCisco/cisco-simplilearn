# Employee Management API

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white)

A FastAPI and MongoDB CRUD API for employee records. Input is validated with Pydantic, and the tests mock the database so they run without a MongoDB server. Part of [React Projects](../README.md).

## Features

- Create, read, update, and delete employees, plus a delete-all endpoint.
- Validation: `emp_id` is a positive integer, `name` and `designation` must not be blank (they are trimmed), `salary` is non-negative, and `age` is between 0 and 130.
- Duplicate IDs return `409`, unknown IDs return `404`, and invalid input returns `422`.
- If MongoDB cannot be reached, requests return `503` with a clear message instead of hanging.
- Interactive Swagger documentation at `/docs`.

## Tech stack

| Layer | Technology |
| --- | --- |
| API | FastAPI, Pydantic, Uvicorn |
| Database | MongoDB through PyMongo |
| Tests | pytest, FastAPI `TestClient` (httpx) |

## Project structure

```text
employee-management-api/
├── main.py            # FastAPI app, models, MongoDB connection, and routes
├── test_main.py       # Tests with a mocked MongoDB collection
└── requirements.txt
```

## Getting started

### Prerequisites

- Python 3
- A running MongoDB server (not needed for the tests)

### Installation

```bash
cd react-projects/employee-management-api
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

The connection can be configured with environment variables:

| Variable | Default | Description |
| --- | --- | --- |
| `MONGO_URI` | `mongodb://localhost:27017` | MongoDB connection string |
| `MONGO_DB` | `employee_management` | Database name. Records are stored in the `employees` collection. |

### Run

```bash
uvicorn main:app --reload
```

The API runs at http://127.0.0.1:8000, and the Swagger UI is at http://127.0.0.1:8000/docs.

## API reference

| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/addemp` | Add an employee (returns `201`) |
| `GET` | `/getallemp` | Get all employees |
| `GET` | `/getempbyid/{emp_id}` | Get one employee |
| `PUT` | `/updateemp/{emp_id}` | Replace `name`, `salary`, `age`, and `designation`. `emp_id` is not changed. |
| `DELETE` | `/deleteall` | Delete all employees and return `deleted_count` |
| `DELETE` | `/deletebyid/{emp_id}` | Delete one employee (returns `204`) |

Example request body for `POST /addemp`:

```json
{
  "emp_id": 101,
  "name": "Alex Morgan",
  "salary": 65000,
  "age": 32,
  "designation": "Software Engineer"
}
```

## Running tests

```bash
pytest
```

The tests replace the MongoDB collection with a mock, so no database is required.

## How it works

The employee's `emp_id` is stored as the MongoDB document `_id`, which makes MongoDB enforce unique IDs. A `DuplicateKeyError` on insert is turned into a `409` response. Responses map `_id` back to `emp_id`.

## Notes and limitations

- Despite its location in `react-projects/`, this is a Python API with no React frontend.
- `DELETE /deleteall` removes every record without confirmation, and there is no authentication.
