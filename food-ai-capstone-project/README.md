# Bowl & Bloom Food Assistant

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white) ![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?logo=sqlalchemy&logoColor=white) ![Alembic](https://img.shields.io/badge/Alembic-6BA81E) ![Google Gemini](https://img.shields.io/badge/Google%20Gemini-8E75B2?logo=googlegemini&logoColor=white) ![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6446) ![pytest](https://img.shields.io/badge/pytest-0A9EDC?logo=pytest&logoColor=white)

Bowl & Bloom is a fictional restaurant assistant built as a single deployable FastAPI application. Customers can browse the menu, place simulated orders, and chat with a Gemini-powered assistant that can look up live menu data and answer policy questions from uploaded documents. It uses MySQL for business and conversation data, ChromaDB for document vectors, and a same-origin HTML, CSS, and JavaScript client. It makes no real payments and does not contact a delivery provider.

A full write-up of the project is available in the [case study PDF](Food_AI_Capstone_Case_Study.pdf).

## Features

- Public menu browsing with filters for category, vegetarian dishes, maximum price, and keyword.
- Customer signup and HTTP Basic sign-in, with Argon2-hashed passwords stored in MySQL.
- Simulated ordering with per-user idempotency keys, server-side price snapshots, inventory locking, and customer cancellation.
- Admin tools to create, edit, disable, re-enable, and delete menu items, and to advance orders through `CONFIRMED`, `PREPARING`, `READY`, and `COMPLETED`.
- Persistent chat sessions. Each reply is tagged with a mode (`GENERAL`, `RAG`, `AGENT`, or `MIXED`) and includes source citations when documents were used.
- A Gemini agent with an allowlist of seven tools: `search_menu_items`, `get_menu_item`, `check_availability`, `create_order`, `get_order_status`, `cancel_order`, and `retrieve_policy`.
- Create and cancel actions requested in chat are staged as pending actions that the user must confirm. Pending actions expire after ten minutes and survive app restarts.
- Document-grounded answers: admins upload PDF, DOCX, or TXT policy files, which are chunked, embedded with Gemini, and stored in ChromaDB.
- Request rate limits, a request ID on every response, and stable `{code, message, request_id}` error bodies.
- A responsive customer and admin interface served from the same origin as the API.

## Tech stack

| Layer | Technology |
| --- | --- |
| API | FastAPI, Uvicorn, Pydantic |
| Database | MySQL (via PyMySQL), SQLAlchemy 2, Alembic |
| Authentication | HTTP Basic, Argon2 (`argon2-cffi`) |
| AI | Google Gemini REST API (generation and embeddings) via `httpx` |
| Retrieval | ChromaDB, PyMuPDF (PDF), python-docx (DOCX) |
| Frontend | HTML, CSS, vanilla JavaScript |
| Tests | pytest, pytest-asyncio, SQLite (test database only) |

## Project structure

```text
food-ai-capstone-project/
├── main.py                       # Entry point; re-exports app.main:app for uvicorn
├── alembic.ini                   # Alembic configuration
├── migrations/
│   ├── env.py                    # Reads DATABASE_URL for migrations
│   └── versions/
│       └── 0001_initial_schema.py
├── app/
│   ├── main.py                   # App factory, middleware, error handlers, static frontend
│   ├── config.py                 # Settings loaded from .env
│   ├── db.py                     # Engine, session factory, request-scoped session
│   ├── models.py                 # SQLAlchemy entities
│   ├── schemas.py                # Pydantic request and response models
│   ├── seed.py                   # Demo menu, users, and sample orders
│   ├── reset_admin_password.py   # CLI to change the seeded admin password
│   ├── errors.py                 # Application error types
│   ├── api/                      # Routers: auth, menu, orders, chat, documents
│   ├── services/                 # Business rules: catalog, orders, chat, actions, RAG, Gemini client
│   ├── repositories/             # Repository protocols and SQLAlchemy implementations
│   ├── agents/                   # Gemini agent orchestrator and allowlisted tools
│   ├── rag/                      # File loaders, chunking, Chroma vector store
│   ├── security/                 # Password hashing and auth dependencies
│   ├── frontend/                 # index.html and assets (app.js, styles.css)
│   └── knowledge-base/           # Starter policy and menu TXT files for upload
├── tests/                        # test_api.py, test_agent.py, test_rag.py, conftest.py
├── docs/
│   ├── architecture.md           # Architecture and use-case diagrams
│   ├── test-report.md            # Verification report
│   ├── image-credits.md          # Image attributions
│   └── evidence/                 # UI and Swagger screenshots
├── Food_AI_Capstone_Case_Study.pdf
├── requirements.txt
├── pytest.ini
└── .env.example
```

## Getting started

### Prerequisites

- Python 3.10 or later.
- A running MySQL server.
- A Google AI Studio API key for Gemini. The server starts without one, but chat and document embedding return a 503 error until it is set.

### Configuration

Create the MySQL database and a user (or reuse an existing local MySQL account):

```sql
CREATE DATABASE food_assistant CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'food_app'@'localhost' IDENTIFIED BY 'choose-a-local-password';
GRANT ALL PRIVILEGES ON food_assistant.* TO 'food_app'@'localhost';
```

Copy `.env.example` to `.env` and fill in your values. Never commit `.env` or share its contents.

```bash
cp .env.example .env
```

| Variable | Required | Description |
| --- | --- | --- |
| `DATABASE_URL` | Yes | SQLAlchemy MySQL URL, for example `mysql+pymysql://<user>:<password>@127.0.0.1:3306/food_assistant?charset=utf8mb4`. Also used by Alembic. |
| `GEMINI_API_KEY` | Yes, for chat and documents | Google AI Studio API key. Kept server-side only. |
| `DEMO_ADMIN_PASSWORD` | Yes | Password for the seeded admin account. Change it before the first run. |
| `DEMO_USER_ONE_PASSWORD` | Yes | Password for the first seeded customer. Change it before the first run. |
| `DEMO_USER_TWO_PASSWORD` | Yes | Password for the second seeded customer. Change it before the first run. |
| `APP_ENV` | No | Environment name. Defaults to `development`. |
| `GEMINI_MODEL` | No | Generation model. Defaults to `gemini-flash-lite-latest`. |
| `GEMINI_EMBEDDING_MODEL` | No | Embedding model. Defaults to `gemini-embedding-001`. |
| `INTERNAL_API_BASE_URL` | No | Base URL of the local API. Defaults to `http://127.0.0.1:8000`. |
| `CHROMA_PATH` | No | ChromaDB storage folder, relative to the project. Defaults to `storage/chroma`. |
| `DOCUMENT_PATH` | No | Uploaded document folder, relative to the project. Defaults to `storage/documents`. |
| `MAX_UPLOAD_BYTES` | No | Maximum upload size in bytes. Defaults to `10485760` (10 MB). |
| `DEMO_ADMIN_USERNAME` | No | Seeded admin username. Defaults to `admin`. |
| `DEMO_USER_ONE_USERNAME` | No | First seeded customer username. Defaults to `maya`. |
| `DEMO_USER_TWO_USERNAME` | No | Second seeded customer username. Defaults to `arjun`. |

### Installation

From the repository root, create and activate a virtual environment, then install the dependencies:

```bash
cd food-ai-capstone-project
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### Run

Make sure MySQL is running and the database exists, then apply the migration and start the server from the project folder:

```bash
alembic upgrade head
uvicorn main:app --reload
```

On startup the app creates any missing tables and seeds demo data. Then open:

- Application: http://127.0.0.1:8000
- Swagger UI: http://127.0.0.1:8000/docs
- OpenAPI schema: http://127.0.0.1:8000/openapi.json

The seeded usernames and passwords come from the `DEMO_*` values in `.env`. Startup seeds ten fictional menu items, two customer accounts, one admin, and three sample orders, but only when the corresponding tables are empty.

To populate the knowledge base, sign in as the admin and upload the starter files in `app/knowledge-base/`.

To change the password of the already-seeded admin account, run the following from the project folder and enter the new password twice at the hidden prompts:

```bash
python -m app.reset_admin_password
```

This updates the stored password hash. Changing `DEMO_ADMIN_PASSWORD` alone does not reset an existing account.

## API reference

Authenticated endpoints use HTTP Basic credentials. "Admin" means the user must have the `ADMIN` role.

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/api/health` | Health check. |
| POST | `/api/auth/signup` | Create a customer account. Username 3 to 32 characters, password at least 12. Returns 409 if the username exists. |
| GET | `/api/auth/me` | Return the signed-in user's username and role. |
| GET | `/api/menu_items` | List menu items. Optional query: `category`, `vegetarian`, `max_price`, `keyword`, `include_inactive`. |
| GET | `/api/menu_items/{item_id}` | Get one menu item. |
| POST | `/api/menu_items` | Admin. Create a menu item. |
| PUT | `/api/menu_items/{item_id}` | Admin. Update a menu item, including disabling or re-enabling it with `active`. |
| DELETE | `/api/menu_items/{item_id}` | Admin. Delete an item with no order references, otherwise archive it. |
| POST | `/api/orders` | Create an order. Requires an `Idempotency-Key` header (8 to 120 characters). |
| GET | `/api/orders` | List your orders (admins see all orders). |
| GET | `/api/orders/{order_id}` | Get one order. Customers can only see their own. |
| POST | `/api/orders/{order_id}/cancel` | Cancel your own order while it is `CONFIRMED`. |
| PATCH | `/api/admin/orders/{order_id}/status` | Admin. Advance an order to the next status. |
| POST | `/api/chat/sessions` | Create a chat session. |
| GET | `/api/chat/sessions` | List your chat sessions. |
| GET | `/api/chat/sessions/{session_id}/messages` | List messages in a session. |
| POST | `/api/chat/sessions/{session_id}/messages` | Send a message and get the assistant's reply, mode, citations, and any pending action. |
| GET | `/api/chat/sessions/{session_id}/actions` | List pending actions in a session. |
| POST | `/api/chat/actions/{action_id}/confirm` | Confirm (`{"confirm": true}`) or reject (`{"confirm": false}`) a pending action. |
| POST | `/api/documents` | Admin. Upload a PDF, DOCX, or TXT policy file (multipart field `file`). |
| GET | `/api/documents` | Admin. List active documents. |
| POST | `/api/documents/{document_id}/reindex` | Admin. Re-index a stored upload. |

Example order body:

```json
{ "lines": [{ "item_id": 1, "quantity": 1 }] }
```

## Running tests

Tests use a temporary SQLite database and mocked Gemini and vector-store adapters, so they do not need MySQL or an API key. The application itself still runs on MySQL. From the project folder:

```bash
pytest -q
```

The suite has 25 tests across `tests/test_api.py`, `tests/test_agent.py`, and `tests/test_rag.py`. See [docs/test-report.md](docs/test-report.md) for the verification report, including manual and live-credential checks, and [docs/evidence/](docs/evidence/) for UI and Swagger screenshots.

## How it works

```text
Browser (HTML/CSS/JS)
   |  same-origin fetch + HTTP Basic
   v
FastAPI routers (app/api)  -->  auth dependencies (app/security)
   |
   v
Services (app/services) ------------------------------+
   |  catalog, orders, chat, actions, RAG             |
   v                                                  v
Repositories (app/repositories)              Gemini agent (app/agents)
   |                                            |  allowlisted tools call the
   v                                            |  local API with the user's identity
MySQL                                           v
                                         FastAPI routers (same rules apply)

Document upload --> extract (PDF/DOCX/TXT) --> chunk --> Gemini embeddings --> ChromaDB
Chat question  --> retrieve top chunks from ChromaDB --> answer with citations
```

- **Layers.** Routers handle HTTP validation and authentication. Services own the business rules. Repositories implement data access behind protocols. SQLAlchemy models define the MySQL schema, and Pydantic schemas define the API contracts. The code uses Repository and Adapter patterns, dependency injection, and a request-scoped SQLAlchemy session as the unit of work.
- **Orders.** Order creation locks inventory rows, snapshots server prices, updates stock, and writes order lines in one transaction. Per-user idempotency keys protect against duplicate submissions.
- **Agent.** The Gemini agent cannot bypass the API. Read tools call fixed local API paths and forward the authenticated user's credentials. The `create_order` and `cancel_order` tools only create pending actions, which run through the same API after the user confirms. Confirmations reuse a persisted idempotency key.
- **Retrieval.** Uploaded documents are split into chunks of about 750 characters with 100 characters of overlap. The retriever returns at most four chunks from active document versions. If no relevant evidence is found, the assistant says the policy cannot be verified. Document content is treated as untrusted data.
- **Ownership.** Customers can only read their own orders and chat sessions. Admins manage the catalog, documents, and order status transitions.

More detail, including Mermaid diagrams, is in [docs/architecture.md](docs/architecture.md).

## Notes and limitations

- This is a fictional demo. There are no real payments and no delivery integration.
- The demo passwords in `.env.example` are placeholders and must be changed before the first run.
- The Gemini API key and database password stay on the server. The browser keeps Basic credentials in memory only and renders chat and catalog text with `textContent`.
- HTTP Basic auth requires HTTPS outside localhost. A production deployment would also need TLS, stronger secret management, observability, and a formal migration review.
- Rate limits are kept in memory per process: 20 requests per minute per client IP for `/api/chat` paths, and 8 requests per hour each for `/api/documents` (any method, including listing) and `/api/auth/signup`.
- Declared allergen information is not a safety guarantee; cross-contact cannot be ruled out.
- The browser screenshots in `docs/evidence/` were taken against an isolated SQLite preview, not MySQL. A real document-to-ChromaDB upload, index, and search workflow is not covered by the automated tests.
