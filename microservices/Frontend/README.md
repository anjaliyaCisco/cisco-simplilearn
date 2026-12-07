# Employee Microservices Frontend

![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB) ![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)

A React dashboard for the Employee Microservices project. It lists employees, shows a detail panel for the selected employee, supports search, and adds new employees through the API Gateway. See the [project README](../README.md) for how to start the backend services.

## Run

Start the API Gateway on port `8000` and the services behind it first, then:

```bash
cd microservices/Frontend
npm install
npm run dev
```

Open http://127.0.0.1:5173.

Other scripts: `npm run build` builds into `dist/`, and `npm run preview` serves that build.

## How it talks to the backend

The Vite dev server proxies every request under `/api` to the API Gateway at `http://127.0.0.1:8000` and removes the `/api` prefix. The app uses three gateway endpoints:

| Method | Frontend URL | Gateway endpoint |
| --- | --- | --- |
| `GET` | `/api/health` | `/health` |
| `GET` | `/api/department/employees` | `/department/employees` |
| `POST` | `/api/department/employees` | `/department/employees` |

`dist/` is committed build output.
