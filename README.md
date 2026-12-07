# CISCO-Full-Stack

A collection of full-stack projects and exercises covering Python APIs, web interfaces, databases, logging, and AI-assisted applications. Each directory is an independent project with its own dependencies and configuration.

## Projects

| Project | Description |
| --- | --- |
| [Banking Application Logs](banking-application-logs/) | Console banking exercise with application logging. |
| [Cisco Exercises](cisco/) | Python basics, FastAPI exercises, and AI agent examples. |
| [Commerce Hub](commerce-hub/) | FastAPI order management API with an in-memory repository. |
| [Django Employee API](django-project/) | Django employee CRUD API and frontend with in-memory storage. |
| [Employee CRUD with MongoDB](employee-crud-mongo/) | FastAPI employee CRUD API backed by MongoDB. |
| [Employee Logs](employee-logs/) | Python employee application with console and file logging. |
| [Employee Management](employee-management/) | Employee management application with an Express/MongoDB backend and React frontend. |
| [Bowl & Bloom Food Assistant](food-ai-capstone-project/) | FastAPI food ordering and chat application with MySQL, Gemini, and document-grounded answers. |
| [Employee Microservices](microservices/) | FastAPI employee and department services behind an API gateway, with a React dashboard. |
| [NetPulse](net-pulse/) | Network-device monitoring API with SQLite and a React dashboard. |
| [NetPulse Django](net-pulse-django/) | Django implementation of NetPulse with the Django ORM, SQLite, and server-rendered templates. |
| [React Projects](react-projects/) | Counter and employee application exercises. |

## Getting Started

Clone the repository and choose a project:

```bash
git clone https://github.com/anjaliyaCisco/cisco-simplilearn.git
cd cisco-simplilearn
```

For Python projects, create a virtual environment and install the relevant project's dependencies. For example:

```bash
cd employee-crud-mongo
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

JavaScript projects require Node.js and npm; run `npm install` in the relevant frontend or backend directory. Some projects also require MongoDB, MySQL, API keys, or other configuration. Follow the project-specific instructions before starting an application, and keep credentials and `.env` files private.

## Project Guides

- [Django Employee API](django-project/README.md)
- [Employee CRUD with MongoDB](employee-crud-mongo/README.md)
- [Bowl & Bloom Food Assistant](food-ai-capstone-project/README.md)
- [Employee microservices frontend](microservices/Frontend/README.md)
- [NetPulse](net-pulse/README.md)
- [NetPulse Django](net-pulse-django/README.md)
- [React counter app](react-projects/counter-app/README.md)
- [React employee app](react-projects/employee-app/README.md)
- [Employee management API](react-projects/employee-management-api/README.md)

Run tests from the relevant project directory using the instructions in its guide. For example, the NetPulse and food assistant projects both document `pytest -q` in their respective READMEs.
