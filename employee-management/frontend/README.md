# Employee Management Frontend

![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB) ![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)

The React single-page app for the Employee Management project. It lets you add employees, view them in a table with inline edit and delete, and search for an employee by ID. See the [project README](../README.md) for the full setup, including the backend.

## Run

The backend must be running at `http://localhost:5000`, because the API URL is hard-coded in the components.

```bash
cd employee-management/frontend
npm install
npm run dev
```

Other scripts:

| Script | Description |
| --- | --- |
| `npm run build` | Build the app for production into `dist/` |
| `npm run preview` | Serve the production build locally |
| `npm run lint` | Run ESLint |

## Pages

| Route | Component | Description |
| --- | --- | --- |
| `/` | `Home.jsx` | Buttons to go to the add and display pages |
| `/add` | `AddEmployee.jsx` | Form to add an employee, with field validation |
| `/display` | `DisplayComponent.jsx` | Employee table (`EmployeeManager.jsx`) and search by ID |
