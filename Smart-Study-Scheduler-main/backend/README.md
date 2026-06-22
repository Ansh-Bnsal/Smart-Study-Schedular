# Smart Study Scheduler — Backend

Express + MongoDB REST API for topics, study sessions, and analytics.

## Setup

1. Install dependencies:

```bash
npm install
```

2. Copy environment variables:

```bash
cp .env.example .env
```

3. Update `.env` with your MongoDB URI and CORS origin.

4. Start the development server:

```bash
npm run dev
```

The API runs at `http://localhost:8000` by default.

## API Routes

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/topics` | List all topics |
| POST | `/api/v1/topics` | Create a topic |
| PUT | `/api/v1/topics/:id` | Update a topic |
| DELETE | `/api/v1/topics/:id` | Delete a topic |
| GET | `/api/v1/sessions` | List all sessions |
| POST | `/api/v1/sessions` | Create a session |
| PUT | `/api/v1/sessions/:id` | Update a session |
| DELETE | `/api/v1/sessions/:id` | Delete a session |
| GET | `/api/v1/analytics` | Get analytics summary |

## Project Structure

```
backend/
├── src/
│   ├── controllers/   # Route handlers
│   ├── models/        # Mongoose schemas
│   ├── routes/        # Express routers
│   ├── db/            # Database connection
│   ├── utils/         # Shared helpers
│   ├── app.js         # Express app setup
│   └── index.js       # Server entry point
├── .env.example
└── package.json
```
