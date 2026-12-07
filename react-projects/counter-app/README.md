# Counter App

![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB) ![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)

A small React exercise covering state, props, and controlled forms. The home page is a counter, and a navigation bar switches between Login, Sign up, and Contact pages. Part of [React Projects](../README.md).

## Features

- Counter with Increment, Decrement, and Reset buttons. The count is kept in `App.jsx` and passed to the `Home` component as props.
- Page switching with a `page` state value instead of a router.
- Login form that checks the email format and requires a password. The submit button stays disabled until the form is valid.
- Sign up form that requires a name, a valid email, and a password of at least 8 characters.
- Contact form with name, email, and message fields.

## Project structure

```text
counter-app/
├── src/
│   ├── assets/
│   │   └── components/
│   │       ├── Home.jsx      # Counter display and buttons
│   │       ├── Login.jsx     # Login form with validation
│   │       ├── Signup.jsx    # Sign up form with validation
│   │       └── Contact.jsx   # Contact form
│   ├── App.jsx               # Counter state and page navigation
│   └── main.jsx
├── package.json
└── vite.config.js            # React plugin with the React Compiler enabled
```

## Getting started

```bash
cd react-projects/counter-app
npm install
npm run dev
```

Other scripts: `npm run build`, `npm run preview`, and `npm run lint`.

## Notes and limitations

- The forms are front-end only. Login and Sign up validate input but do not send it anywhere, and the Contact form has no submit handler.
