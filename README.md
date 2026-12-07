# Cisco Full-Stack Projects

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?logo=django&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)

A collection of full-stack projects built during the Cisco and Simplilearn full-stack program. The projects cover Python REST APIs, Django, React frontends, Node.js services, microservices, databases, structured logging, and AI-assisted applications.

Each folder is an independent project with its own dependencies, setup steps, and README.

## Projects

| Project | What it is | Stack |
| --- | --- | --- |
| [NetPulse](net-pulse/) | Network-device monitoring API with alerts, analytics, structured logging, and a React dashboard | FastAPI, SQLAlchemy, SQLite, React |
| [NetPulse Django](net-pulse-django/) | The NetPulse scenario rebuilt with the Django ORM, Django Admin, and server-rendered templates | Django, SQLite |
| [Bowl & Bloom Food Assistant](food-ai-capstone-project/) | Capstone: food ordering and chat assistant with document-grounded AI answers | FastAPI, MySQL, Gemini |
| [Employee Microservices](microservices/) | Employee and department services behind an API gateway, with a React dashboard | FastAPI, React |
| [Employee Management](employee-management/) | Employee management app with a REST backend and React frontend | Express, MongoDB, React |
| [Django Employee API](django-project/) | Layered Django employee CRUD API with Swagger docs and a vanilla JS frontend | Django REST Framework |
| [Employee CRUD with MongoDB](employee-crud-mongo/) | Employee CRUD API backed by MongoDB | FastAPI, MongoDB |
| [Commerce Hub](commerce-hub/) | Order management API with an in-memory repository and service layer | FastAPI |
| [React Projects](react-projects/) | Counter app and employee app exercises, plus a small employee management API | React, Vite, FastAPI |
| [Employee Logs](employee-logs/) | Employee REST API with console and file logging | FastAPI |
| [Banking Application Logs](banking-application-logs/) | Console banking exercise with application logging | Python |
| [Cisco Exercises](cisco/) | Earlier exercises: Python basics, first FastAPI apps, and AI agent examples | Python, FastAPI |

## Repository layout

```text
cisco-simplilearn/
├── net-pulse/                  # FastAPI + React network monitoring
├── net-pulse-django/           # Django version of NetPulse
├── food-ai-capstone-project/   # Capstone AI food assistant
├── microservices/              # API gateway + employee/department services
├── employee-management/        # Express/MongoDB backend + React frontend
├── django-project/             # Django employee API
├── employee-crud-mongo/        # FastAPI + MongoDB CRUD
├── commerce-hub/               # FastAPI order management
├── react-projects/             # React exercises
├── employee-logs/              # FastAPI logging exercise
├── banking-application-logs/   # Python logging exercise
├── cisco/                      # Earlier course exercises
└── tests/                      # Tests for Commerce Hub
```

## Getting started

Clone the repository and move into the project you want to run:

```bash
git clone https://github.com/anjaliyaCisco/cisco-simplilearn.git
cd cisco-simplilearn/<project-folder>
```

**Python projects.** Create a virtual environment inside the project folder and install its dependencies:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

**JavaScript projects.** Install Node.js, then run `npm install` in the relevant frontend or backend folder.

Some projects also need MongoDB, MySQL, or an API key. Each project's README lists exactly what it needs, how to configure it, and how to run its tests.

## Prerequisites at a glance

| Tool | Needed for |
| --- | --- |
| Python 3.10 or newer | All Python projects |
| Node.js and npm | React frontends, Employee Management backend |
| MongoDB | Employee CRUD with MongoDB, Employee Management |
| MySQL | Bowl & Bloom Food Assistant |
| Google Gemini API key | Bowl & Bloom Food Assistant |

## Notes

- Keep `.env` files, API keys, and database credentials out of version control. Projects that need configuration include a `.env.example` or document the variables in their README.
- These are learning projects. Most run locally without authentication and are not hardened for production use.
