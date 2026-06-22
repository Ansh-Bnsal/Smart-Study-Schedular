# Smart Study Scheduler

A full-stack study application with spaced repetition (SRS), Pomodoro timer, topic management, and analytics.

## Architecture

The project is split into two independent packages:

| Package | Stack | Data |
|---------|-------|------|
| [`frontend/`](Smart-Study-Scheduler-main/frontend/) | React 19 + Vite | localStorage (standalone mode) |
| [`backend/`](Smart-Study-Scheduler-main/backend/) | Express 5 + MongoDB | REST API |

The frontend currently runs as a self-contained app using browser storage. The backend provides a separate REST API that can be integrated later or used independently.

## Quick Start

### Install all dependencies

```bash
npm run install:all
```

Or install each package separately:

```bash
cd Smart-Study-Scheduler-main/frontend && npm install
cd ../backend && npm install
```

### Run the frontend

```bash
npm run dev:frontend
```

Open [http://localhost:5173](http://localhost:5173)

### Run the backend

1. Copy `Smart-Study-Scheduler-main/backend/.env.example` to `.env` and set your MongoDB URI.
2. Start the server:

```bash
npm run dev:backend
```

API available at [http://localhost:8000](http://localhost:8000)

## Project Structure

```
Smart-Study-Scheduler-main/
├── Smart-Study-Scheduler-main/
│   ├── frontend/           # React SPA
│   │   └── src/
│   │       ├── components/
│   │       ├── context/
│   │       ├── hooks/
│   │       ├── pages/
│   │       └── utils/
│   └── backend/            # Express API
│       └── src/
│           ├── controllers/
│           ├── models/
│           ├── routes/
│           ├── db/
│           └── utils/
├── package.json            # Root workspace scripts
├── LICENSE
└── README.md
```

## Features

- Topic management with difficulty, priority, and tags
- Pomodoro study timer with customizable intervals
- Spaced repetition scheduling (SuperMemo-style)
- Study analytics and calendar schedule view
- Light/dark theme
- Export/import data as JSON

## Git Setup

This folder is intended to be its own repository (separate from the parent `projects` folder):

```bash
git init
git add .
git commit -m "Initial commit: Smart Study Scheduler"
git remote add origin <your-repo-url>
git push -u origin main
```

## License

MIT — see [LICENSE](LICENSE).
