# Task Manager

A task management app with a landing page, sign-in screens and a task dashboard. It is a demo: it runs on sample data, with no database and no real authentication.

## Features

- **Task dashboard:** create tasks, mark them complete or incomplete, and delete them
- **Task details:** title, description, due date, priority, category and status
- **Search and filter:** by title or description, and by status or category (work, personal)
- **REST API routes:** list, create, read, update and delete tasks, plus login and registration, using mock data

## Tech stack

Next.js 15 (App Router and API routes), React 19, TypeScript, Tailwind CSS and Radix UI components.

## Run it locally

You need Node.js and npm.

```bash
git clone https://github.com/Amineafilal/task-manager.git
cd task-manager
npm install --legacy-peer-deps
npm run dev
```

Then open http://localhost:3000. The dashboard is at http://localhost:3000/dashboard.

`--legacy-peer-deps` is needed because two packages expect different versions of `date-fns`.

## API routes

| Method | Route | Purpose |
|---|---|---|
| GET | `/api/tasks` | List tasks |
| POST | `/api/tasks` | Create a task |
| GET, PUT, DELETE | `/api/tasks/[id]` | Read, update or delete a task |
| POST | `/api/auth/login` | Mock login |
| POST | `/api/auth/register` | Mock registration |

## Current limits

- The dashboard keeps tasks in memory and does not call the API yet, so changes are lost on reload.
- The sign-in form is simulated: it does not check credentials, and the dashboard is not protected.
- Editing a task and the profile, settings and notification controls are not implemented.
- There are no automated tests.

## Possible next steps

- Connect the dashboard to the API and store tasks in a database
- Add real authentication with hashed passwords and sessions
- Finish task editing

## License

MIT
