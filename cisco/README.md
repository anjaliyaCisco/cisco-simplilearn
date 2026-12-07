# Cisco Course Exercises

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white) ![Google Gemini](https://img.shields.io/badge/Google%20Gemini-8E75B2?logo=googlegemini&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white) ![Flask](https://img.shields.io/badge/Flask-000000?logo=flask&logoColor=white)

This folder collects the earlier exercises from the Cisco and Simplilearn full-stack program. It was originally a separate repository and was merged in here as-is. It covers Python basics, a series of first FastAPI applications, and AI exercises that use Google Gemini, MySQL, and SQLite.

Each exercise is small and self-contained. Most FastAPI files define their own `app`, so you run them one at a time.

## Contents

| Path | What it is |
| --- | --- |
| [`PYTHON/`](PYTHON/) | Interactive console scripts: a bank account and an employee manager. |
| [`MyfirstAPI/`](MyfirstAPI/) | First FastAPI exercises: employees, products, exception handling, validation, a MySQL-backed API, and a static dashboard. |
| [`P3-AI/`](P3-AI/) | AI exercises: a Gemini chat app, an employee API with a Gemini assistant, a calculator with tests, and a college management app. |
| [`P3-AI/~/`](P3-AI/%7E/) | A folder literally named `~`. It holds copies of the `P3-AI` files plus four standalone projects with their own READMEs. |
| [`Agile Methodology – Terms.txt`](Agile%20Methodology%20%E2%80%93%20Terms.txt) | Notes defining Agile and Scrum terms such as Sprint, User Story, Epic, Story Point, and Acceptance Criteria. |
| [`DevOps tools.txt`](DevOps%20tools.txt) | Notes mapping DevOps stages (plan, code, build, test, release, deploy, and so on) to common tools. |

## Prerequisites

- Python 3.10 or later.
- A virtual environment per exercise folder is recommended.
- A running MySQL server for the MySQL-backed exercises.
- A Google AI Studio API key for the Gemini exercises.

All commands below assume you start from this `cisco/` folder.

## PYTHON

Three interactive console scripts. They have no dependencies.

| File | What it does |
| --- | --- |
| `demo1.py` | Creates a `BankAccount`, shows the balance, asks for a deposit amount, and shows the new balance. |
| `demo2.py` | A menu-driven version of the bank account with show balance, deposit, and withdraw options. |
| `demo3.py` | A menu-driven employee manager that adds, views, searches, updates salary, and deletes employees, with input validation and exception handling. |

```bash
cd PYTHON
python3 demo1.py
```

## MyfirstAPI

A progression of FastAPI exercises. Apart from `EmployeeUsingDb.py`, every app keeps its data in an in-memory list, so data is lost when the server restarts.

| File | What it is |
| --- | --- |
| `main.py` | The first API: `/hello`, `/greet`, and basic employee endpoints such as `/addEmployees`, `/getEmployees`, `/findByDesignation/{des}`, and `/totalSalary`. |
| `product.py` | Product CRUD plus `/productsByCategory/{category}`, `/productsBelowPrice/{price}`, and `/productCount`. |
| `productException.py` | Product CRUD that returns errors with `HTTPException`. |
| `productsGlobalExcep.py` | Product CRUD with a custom `ProductException` and a global exception handler. |
| `productsValidation.py` | Product CRUD with Pydantic `Field` validation and a global validation error handler. |
| `Employe.py` | Employee CRUD with validation and global exception handling. |
| `EmployeeWithFrontend.py` | The same employee API with the `static/` dashboard served at `/ui`. |
| `EmployeeUsingDb.py` | Employee API backed by MySQL, with the `static/` dashboard served at `/`. Adds `/searchEmployees/{name}` and `/employeeCount`. |
| `static/` | The Employee Management Dashboard (`index.html`, `script.js`, `style.css`). |

### Install

```bash
cd MyfirstAPI
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### Run

Pass the file name (without `.py`) to Uvicorn, then open http://127.0.0.1:8000/docs to try the endpoints:

```bash
uvicorn main:app --reload
uvicorn productsValidation:app --reload
uvicorn EmployeeWithFrontend:app --reload   # dashboard at http://127.0.0.1:8000/ui
```

Run these from inside `MyfirstAPI/`, because the dashboard apps load `static/` with a relative path.

### MySQL version

`EmployeeUsingDb.py` reads its connection settings from a `.env` file in `MyfirstAPI/`:

| Variable | Description |
| --- | --- |
| `DB_HOST` | MySQL host. |
| `DB_USER` | MySQL user. |
| `DB_PASSWORD` | MySQL password. |
| `DB_NAME` | Database name. |

The code does not create the database or table. You need an existing `Employee` table with the columns `id`, `name`, `age`, `salary`, and `desig`. Then run:

```bash
uvicorn EmployeeUsingDb:app --reload        # dashboard at http://127.0.0.1:8000/
```

## P3-AI

AI exercises built with FastAPI and the `google-genai` SDK.

| Path | What it is |
| --- | --- |
| `chatbotEx.py` | A minimal Gemini chat app. Serves `frontend/chat.html` at `/` and answers at `POST /chat`. |
| `employee.py` | Employee CRUD API on MySQL. Creates the `employees` table on startup and serves `frontend/index.html` at `/ui`. |
| `EmployeeChatBot.py` | The employee API plus a Gemini assistant at `POST /chat`. The assistant uses read-only database tools to search employees and summarize salaries, and cannot add, update, or delete records. The page at `/ui` includes a chat widget. |
| `calculator.py` | Console calculator for add, subtract, multiply, and divide. |
| `test_calculator.py` | `unittest` tests for the calculator. |
| `frontend/` | `index.html` (People employee directory) and `chat.html` (Gemini chat page). |
| `college management/` | College Registry app: sign-up and login with session cookies, departments and students CRUD, and a chat assistant that can answer from uploaded PDF, DOCX, TXT, or MD documents. Uses MySQL and Gemini. |
| `requirements.txt` | Dependencies for this folder. |

### Install

```bash
cd P3-AI
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### Configuration

The apps in this folder, including `college management/college.py`, load a `.env` file from `P3-AI/`. There is no `.env.example`, so create `.env` yourself with the variables you need:

| Variable | Used by | Description |
| --- | --- | --- |
| `GEMINI_API_KEY` | `chatbotEx.py`, `EmployeeChatBot.py`, `college.py` | Google AI Studio API key. |
| `GEMINI_MODEL` | `EmployeeChatBot.py`, `college.py` | Optional Gemini model name override. |
| `MYSQL_HOST` | `employee.py`, `EmployeeChatBot.py`, `college.py` | MySQL host. Defaults to `127.0.0.1`. |
| `MYSQL_PORT` | same | MySQL port. Defaults to `3306`. |
| `MYSQL_USER` | same | MySQL user. Defaults to `employee_app`. |
| `MYSQL_PASSWORD` | same | MySQL password. |
| `MYSQL_DATABASE` | same | Database name. Defaults to `employee_management` for the employee apps and `college_management` for the college app. |
| `COLLEGE_SESSION_SECRET` | `college.py` | Secret for signing session cookies. If unset, a random one is generated and sessions end when the app restarts. |
| `COLLEGE_COOKIE_SECURE` | `college.py` | Set to `true` to mark the session cookie as secure (HTTPS only). Defaults to `false`. |

### Run

From `P3-AI/`:

```bash
uvicorn chatbotEx:app --reload           # chat page at http://127.0.0.1:8000/
uvicorn employee:app --reload            # directory at http://127.0.0.1:8000/ui
uvicorn EmployeeChatBot:app --reload     # directory and chat at http://127.0.0.1:8000/ui
python3 calculator.py
```

`employee.py` and `EmployeeChatBot.py` create the `employees` table on startup, but the database itself must already exist.

The college app creates its own database and tables on startup. Start it from its folder (note the quotes, because the folder name contains a space):

```bash
cd "college management"
python3 college.py                       # http://127.0.0.1:8000/
```

### Tests

```bash
python3 -m unittest test_calculator      # from P3-AI/

cd "college management"
python3 -m unittest test_college_chat    # from P3-AI/college management/
```

## The `~` folder

`P3-AI/~/` contains identical copies of the top-level `P3-AI` files (`chatbotEx.py`, `employee.py`, `EmployeeChatBot.py`, `calculator.py`, `test_calculator.py`, `frontend/`, `college management/`, and `requirements.txt`). It also contains four standalone projects, each with its own README and setup steps:

| Project | What it is | README |
| --- | --- | --- |
| `College_Management2/` | FastAPI service for departments and students, stored in SQLite. Includes a nested `alert_explainer_api/` that stores monitoring alerts and explains them without calling an AI model. | [College_Management2](P3-AI/%7E/College_Management2/README.md), [alert_explainer_api](P3-AI/%7E/College_Management2/alert_explainer_api/README.md) |
| `MultiAgentExample/` | People Desk Multi-Agent: an employee app on SQLite with a read-only Gemini agent and a separate write agent that requires delete confirmation. | [MultiAgentExample](P3-AI/%7E/MultiAgentExample/README.md) |
| `SingleAgentExample/` | People Desk: an employee app on SQLite with a directory, CSV export, and one read-only Gemini assistant. | [SingleAgentExample](P3-AI/%7E/SingleAgentExample/README.md) |
| `ToDoList/` | Worklist: a Flask to-do list with priority, category, and due date, stored in memory. | [ToDoList](P3-AI/%7E/ToDoList/README.md) |

`MultiAgentExample/` and `SingleAgentExample/` each include a `.env.example`.

## Notes

- The folder named `~` is easy to confuse with your home directory in a shell. An unquoted `cd ~` takes you home instead. Always quote it, for example `cd './~'` from inside `P3-AI/`.
- The `college management` folder name contains a space, so quote it in shell commands.
- Never commit `.env` files. The `.gitignore` files in `MyfirstAPI/` and `P3-AI/` already exclude them.
- Several FastAPI files share the same default port (8000). Run one at a time, or pass `--port` to Uvicorn.
- The sub-READMEs inside `~` were written for an earlier folder layout, so some of their paths (for example, references to a workspace root) may need adjusting to this repository.
