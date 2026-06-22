# Smart Study Scheduler

A study app with spaced repetition, a Pomodoro timer, topic management, and progress analytics.

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Node](https://img.shields.io/badge/node-%3E%3D18-green.svg)

## Features

- **Topic management** — organize subjects with difficulty, priority, tags, and notes
- **Pomodoro timer** — focused study sessions with customizable break intervals
- **Spaced repetition** — review scheduling based on the SuperMemo algorithm
- **Analytics** — track study time, streaks, and session history
- **Schedule view** — calendar of upcoming and overdue reviews
- **Themes** — light and dark mode
- **Data backup** — export and import study data as JSON

## Tech Stack

| Layer | Technologies |
|-------|--------------|
| Frontend | React 19, Vite, React Router, Context API |
| Backend | Express 5, MongoDB, Mongoose |
| Storage | localStorage (frontend) · REST API (backend) |

The frontend runs as a standalone app in the browser. The backend is a separate REST API for topics, sessions, and analytics.

## Getting Started

### Prerequisites

- Node.js 18+
- MongoDB (required only for the backend)

### Installation

Clone the repository and install dependencies:

```bash
git clone https://github.com/Ansh-Bnsal/Smart-Study-Schedular.git
cd Smart-Study-Schedular
npm run install:all
```

### Run the frontend

```bash
npm run dev:frontend
```

Open [http://localhost:5173](http://localhost:5173)

### Run the backend

```bash
cd backend
cp .env.example .env
# Edit .env with your MongoDB URI
npm run dev
```

API available at [http://localhost:8000](http://localhost:8000)

## Project Structure

```
├── frontend/          # React SPA
│   └── src/
│       ├── components/
│       ├── context/
│       ├── hooks/
│       ├── pages/
│       └── utils/
├── backend/           # Express REST API
│   └── src/
│       ├── controllers/
│       ├── models/
│       ├── routes/
│       └── db/
├── package.json       # Root scripts
└── LICENSE
```

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/topics` | List topics |
| POST | `/api/v1/topics` | Create a topic |
| PUT | `/api/v1/topics/:id` | Update a topic |
| DELETE | `/api/v1/topics/:id` | Delete a topic |
| GET | `/api/v1/sessions` | List sessions |
| POST | `/api/v1/sessions` | Create a session |
| PUT | `/api/v1/sessions/:id` | Update a session |
| DELETE | `/api/v1/sessions/:id` | Delete a session |
| GET | `/api/v1/analytics` | Get analytics summary |

## Scripts

| Command | Description |
|---------|-------------|
| `npm run install:all` | Install frontend and backend dependencies |
| `npm run dev:frontend` | Start the React dev server |
| `npm run dev:backend` | Start the Express dev server |
| `npm run build:frontend` | Build the frontend for production |

## License

MIT — see [LICENSE](LICENSE).
