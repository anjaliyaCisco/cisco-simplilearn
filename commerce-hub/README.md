# CommerceHub Order Management API

![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white) ![Pydantic](https://img.shields.io/badge/Pydantic_v2-E92063?logo=pydantic&logoColor=white) ![pytest](https://img.shields.io/badge/pytest-0A9EDC?logo=pytest&logoColor=white)

A small FastAPI service for creating and listing customer orders. Orders are validated with Pydantic, totals are calculated by a service layer, and orders are stored in an in-memory repository behind a repository interface.

## Features

- Create an order with a customer name and one or more line items.
- Automatic order total calculation (quantity times unit price, rounded to two decimal places).
- List all orders created since the server started.
- Health check endpoint.
- Layered design (routes, service, repository) with the service injected through FastAPI dependencies.

## Tech stack

| Layer | Technology |
| --- | --- |
| API | FastAPI |
| Validation | Pydantic v2 |
| Server | Uvicorn |
| Storage | In-memory Python list |
| Tests | pytest |

## Project structure

```text
commerce-hub/
├── main.py         # FastAPI app and routes (/health, /orders)
├── models.py       # Pydantic models: OrderItem, OrderRequest, OrderResponse
├── service.py      # OrderService: total calculation, create and list
└── repository.py   # OrderRepository protocol and InMemoryOrderRepository
```

The tests for this project are outside the folder, in `tests/test_service.py` at the repository root. The dependencies are listed in the repository-root `requirements.txt` (`fastapi`, `uvicorn`, `pytest`).

## Getting started

### Prerequisites

- Python 3.9 or newer

### Installation

From the repository root:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

### Run

Every module imports the others through a package named `CommerceHub` (for example, `from CommerceHub.models import ...`). The intended command, run from the repository root, is:

```bash
uvicorn CommerceHub.main:app --reload
```

Note: this command does not work with the current folder name. See [Notes and limitations](#notes-and-limitations).

When the app is running, interactive docs are available at http://127.0.0.1:8000/docs.

## API reference

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/health` | Returns `{"status": "ok"}` |
| POST | `/orders` | Create an order and return it with its ID and total (201) |
| GET | `/orders` | List all orders |

Request rules:

- `customer_name`: required string.
- `items`: a list with at least one item.
- Each item has a `name` (string), a `quantity` (integer greater than 0), and a `unit_price` (number of at least 0).

Invalid requests return FastAPI's standard 422 validation error.

### Request example

```bash
curl -X POST http://127.0.0.1:8000/orders \
  -H 'Content-Type: application/json' \
  -d '{"customer_name":"Anu","items":[{"name":"Notebook","quantity":2,"unit_price":50},{"name":"Pen","quantity":1,"unit_price":20}]}'
```

Response (201):

```json
{
  "order_id": 1,
  "customer_name": "Anu",
  "items": [
    {"name": "Notebook", "quantity": 2, "unit_price": 50.0},
    {"name": "Pen", "quantity": 1, "unit_price": 20.0}
  ],
  "total": 120.0
}
```

## Running tests

`tests/test_service.py` checks that the total is calculated correctly and that a created order appears in the order list. The tests are intended to run from the repository root:

```bash
python -m pytest tests
```

Using `python -m pytest` rather than `pytest` puts the current directory on the import path, which the `CommerceHub` imports need. However, these tests currently fail at import time for the reason below.

## How it works

```text
HTTP request
    |
main.py          FastAPI routes; validates the body as OrderRequest
    |
service.py       OrderService.calculate_total() and create_order()
    |
repository.py    InMemoryOrderRepository.save() assigns order_id and stores the order
```

`main.py` creates a single `InMemoryOrderRepository` and `OrderService` when the app starts, and provides the service to each route through `Depends(get_order_service)`. The service depends only on the `OrderRepository` protocol, so a different storage backend could be added without changing the service. Order IDs are assigned sequentially, starting at 1.

## Notes and limitations

- **The app and its tests cannot currently be imported.** `main.py`, `service.py`, `repository.py`, and `tests/test_service.py` all import from `CommerceHub.*`, but the folder is now named `commerce-hub`. A hyphenated folder name cannot be imported in Python, so starting the app and running the tests both fail with `ModuleNotFoundError: No module named 'CommerceHub'`. The code itself works: when the same files were copied into a folder named `CommerceHub`, both tests passed. Fixing this requires either renaming the folder back or updating the imports.
- Orders are kept in memory only and are lost when the server restarts.
- There are no endpoints for retrieving a single order, or for updating or deleting orders.
- There is no authentication.
