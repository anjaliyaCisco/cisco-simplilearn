# Employee CRUD with FastAPI and MongoDB

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white) ![pytest](https://img.shields.io/badge/pytest-0A9EDC?logo=pytest&logoColor=white)

A single-file FastAPI application that creates, reads, updates, and deletes employee records stored in MongoDB. Each employee is stored with its ID as the MongoDB `_id`, and the API also keeps working with existing records that have string or MongoDB-generated IDs.

## Features

- Create, list, retrieve, replace, and delete employees.
- Client-chosen positive integer IDs, with duplicate IDs rejected (409).
- Request validation through Pydantic (required fields, non-negative salary, strict integer ID).
- Compatibility with existing string IDs (for example `"101"` or `"EMP-101"`) and MongoDB ObjectIds.
- MongoDB connection and database configurable through environment variables.
- Interactive API docs at `/docs`.
- Tests that mock the MongoDB collection, so no running database is needed.

## Tech stack

| Layer | Technology |
| --- | --- |
| API | FastAPI, Pydantic |
| Server | Uvicorn |
| Database | MongoDB via PyMongo |
| Tests | pytest, FastAPI `TestClient` (requires httpx) |

## Project structure

```text
employee-crud-mongo/
├── main.py            # FastAPI app, models, MongoDB connection and routes
├── test_main.py       # pytest tests with a mocked MongoDB collection
└── requirements.txt   # fastapi, uvicorn, pymongo
```

## Getting started

### Prerequisites

- Python 3.10 or newer (the code uses `int | str` type syntax)
- A running MongoDB server (defaults to `mongodb://localhost:27017`)

### Installation

```bash
cd employee-crud-mongo
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

### Run

Start MongoDB, then run:

```bash
uvicorn main:app --reload
```

Open http://127.0.0.1:8000/docs to try the endpoints.

By default the app uses the `employee_db` database and the `employees` collection. These environment variables change the defaults:

| Variable | Default | Purpose |
| --- | --- | --- |
| `MONGO_URI` | `mongodb://localhost:27017` | MongoDB connection string |
| `MONGO_DB` | `employee_db` | Database name |

## API reference

| Method | Endpoint | Description |
| --- | --- | --- |
| POST | `/employees` | Create an employee (201) |
| GET | `/employees` | List all employees (200) |
| GET | `/employees/{id}` | Get one employee (200) |
| PUT | `/employees/{id}` | Replace an employee's fields; the ID does not change (200) |
| DELETE | `/employees/{id}` | Delete an employee (204, empty body) |

Error responses: 404 when the employee is not found, 409 when the ID already exists, and 422 when the request body fails validation.

Field rules:

- `id` (POST only): required, a JSON integer (not a string) of at least 1.
- `name`, `email`, `department`: required, non-empty strings.
- `salary`: required, a number of at least 0.
- `PUT` requires `name`, `email`, `department`, and `salary`, and does not change the ID.

### Request example

```bash
curl -X POST http://127.0.0.1:8000/employees \
  -H 'Content-Type: application/json' \
  -d '{"id":101,"name":"Alex","email":"alex@example.com","department":"IT","salary":50000}'
```

Response (201):

```json
{
  "id": 101,
  "name": "Alex",
  "email": "alex@example.com",
  "department": "IT",
  "salary": 50000.0
}
```

## Running tests

The tests need `pytest` and `httpx`, which are not listed in `requirements.txt`:

```bash
cd employee-crud-mongo
python -m pip install pytest httpx
pytest test_main.py
```

The tests replace the MongoDB collection with a mock, so MongoDB does not need to be running.

## How it works

```text
Client -> FastAPI route -> Pydantic validation -> PyMongo -> MongoDB "employees" collection
```

- On create, the employee `id` is stored as the document `_id`. Before inserting, the app also checks for an existing string `_id` with the same digits, so a new `101` cannot clash with a legacy `"101"`.
- For routes with `{id}` in the path, the ID arrives as a string. The app looks for a matching string `_id` first, then falls back to an integer ID. If the value is a valid ObjectId that exists, it uses that instead.
- Responses copy `_id` into an `id` field. ObjectIds are returned as strings.

## Notes and limitations

- `email` is only checked for being a non-empty string; its format is not validated.
- There is no authentication.
- Resolving an `{id}` path parameter can take an extra database lookup, because the app checks several ID types.
