# Employee Management

![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB) ![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white) ![Express](https://img.shields.io/badge/Express-000000?logo=express&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white)

A full-stack employee management app. An Express REST API stores employee records in MongoDB through Mongoose, and a React single-page app lets you add, list, search, edit, and delete employees.

## Features

- Add an employee with an ID, name, age, department, and salary, with validation in both the form and the API.
- List all employees in a table, then edit or delete a row in place.
- Search for a single employee by employee ID.
- Duplicate employee IDs are rejected with a `409 Conflict` response.
- Interactive Swagger UI documentation for the API at `/api-docs`.

## Tech stack

| Layer | Technology |
| --- | --- |
| Frontend | React 19, React Router, Axios, Vite |
| Backend | Node.js, Express 5, Mongoose, swagger-ui-express |
| Database | MongoDB |
| Tests | Node.js built-in test runner (`node:test`) |

## Project structure

```text
employee-management/
├── backend/
│   ├── config/
│   │   └── db.js                     # Connects to MongoDB using MONGO_URI
│   ├── models/
│   │   └── Employee.js               # Mongoose schema for an employee
│   ├── routes/
│   │   ├── employeeRoutes.js         # CRUD routes under /api/employees
│   │   └── employeeRoutes.test.js    # Route tests with a mocked model
│   ├── .env                          # PORT and MONGO_URI
│   ├── package.json
│   └── server.js                     # Express app, Swagger UI, and server start
└── frontend/
    ├── src/
    │   ├── components/
    │   │   ├── Home.jsx              # Landing page with navigation buttons
    │   │   ├── AddEmployee.jsx       # Add-employee form with validation
    │   │   ├── DisplayComponent.jsx  # Employee list plus search by ID
    │   │   └── EmployeeManager.jsx   # Table with inline edit and delete
    │   ├── App.jsx                   # Routes: /, /add, /display
    │   └── main.jsx
    ├── package.json
    └── vite.config.js
```

## Getting started

### Prerequisites

- Node.js and npm
- A running MongoDB server

### Installation

Install the backend and frontend dependencies:

```bash
cd employee-management/backend
npm install

cd ../frontend
npm install
```

Create or edit `backend/.env` with these variables:

| Variable | Description |
| --- | --- |
| `PORT` | Port for the API. Defaults to `5000` if not set. |
| `MONGO_URI` | MongoDB connection string, for example `mongodb://127.0.0.1:27017/<database>`. |

### Run

Start the backend in one terminal:

```bash
cd employee-management/backend
npm run dev     # with nodemon, restarts on changes
# or
npm start
```

Start the frontend in a second terminal:

```bash
cd employee-management/frontend
npm run dev
```

Open the URL printed by Vite (by default http://localhost:5173). The Swagger UI is available at http://localhost:5000/api-docs.

## API reference

All endpoints use the numeric `employeeId` field, not the MongoDB `_id`.

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/api/employees` | Get all employees |
| `POST` | `/api/employees` | Add an employee. `employeeId` (positive integer) and `name` are required. |
| `GET` | `/api/employees/:id` | Get one employee by `employeeId` |
| `PUT` | `/api/employees/:id` | Update an employee's `name`, `age`, `department`, and `salary`. `name` is required. |
| `DELETE` | `/api/employees/:id` | Delete an employee by `employeeId` |

Example request body for `POST /api/employees`:

```json
{
  "employeeId": 1,
  "name": "Alex",
  "age": 30,
  "department": "IT",
  "salary": 50000
}
```

Invalid input returns `400`, an unknown employee ID returns `404`, and a duplicate employee ID returns `409`.

## Running tests

The backend tests replace the Mongoose model methods with stubs, so they do not need a running MongoDB server. There is no `test` script in `package.json`; run them with the Node.js test runner:

```bash
cd employee-management/backend
node --test
```

## How it works

- `server.js` loads `.env`, enables CORS and JSON parsing, connects to MongoDB, mounts the employee routes at `/api/employees`, and serves an inline OpenAPI document through Swagger UI at `/api-docs`. If the MongoDB connection fails, the process exits.
- The routes validate the request body before touching the database. Names and departments are trimmed. On update, `age`, `department`, and `salary` can be set to `null` to clear them.
- The frontend uses React Router with three pages: Home (`/`), Add Employee (`/add`), and Display Employees (`/display`). The display page shows the full employee table with inline editing and deletion, and a separate search-by-ID box.

## Notes and limitations

- The frontend calls the API at the hard-coded URL `http://localhost:5000`. If you change `PORT` in `backend/.env`, you must also update the URLs in `AddEmployee.jsx`, `DisplayComponent.jsx`, and `EmployeeManager.jsx`.
- There is no authentication; anyone who can reach the API can modify records.
- `backend/node_modules/` and `backend/.env` are committed to the repository. Run `npm install` anyway to get dependencies built for your machine.
