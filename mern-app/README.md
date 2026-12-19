# MERN Task Manager

MongoDB + Express + React (Vite) + Node.

## Prerequisites
- Node.js 18+
- MongoDB running locally, or a MongoDB Atlas connection string

## Setup

### 1. Server
```bash
cd server
npm install
cp .env.example .env     # edit MONGO_URI if needed
npm run dev              # http://localhost:5000
```

### 2. Client (new terminal)
```bash
cd client
npm install
npm run dev              # http://localhost:3000
```

The Vite dev server proxies `/api` requests to the Express server.

## API
| Method | Route            | Description      |
|--------|------------------|------------------|
| GET    | /api/tasks       | List all tasks   |
| POST   | /api/tasks       | Create a task    |
| PUT    | /api/tasks/:id   | Update a task    |
| DELETE | /api/tasks/:id   | Delete a task    |
