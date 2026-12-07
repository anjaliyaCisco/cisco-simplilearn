# React Projects

![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB) ![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white)

Three small exercises from the course: two React apps built with Vite, and a FastAPI and MongoDB employee API. Each folder is independent, with its own dependencies and README.

## Projects

| Project | Description | Stack |
| --- | --- | --- |
| [counter-app](counter-app/) | A counter with increment, decrement, and reset, plus Login, Sign up, and Contact pages with client-side form validation | React, Vite |
| [employee-app](employee-app/) | A single page that displays one hard-coded employee record | React, Vite |
| [employee-management-api](employee-management-api/) | A CRUD REST API for employee records, with tests that run without MongoDB | Python, FastAPI, MongoDB |

## Project structure

```text
react-projects/
├── counter-app/               # React counter and form-validation exercise
├── employee-app/              # React static employee details page
└── employee-management-api/   # FastAPI + MongoDB employee CRUD API
```

## Getting started

For either React app:

```bash
cd react-projects/counter-app    # or react-projects/employee-app
npm install
npm run dev
```

For the API, see the [employee-management-api README](employee-management-api/README.md).
