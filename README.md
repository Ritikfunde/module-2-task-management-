# Module 2 – Task Management Application

A responsive full-stack task manager built with **React + Vite**, **Node.js + Express**, **MongoDB**, **JWT authentication**, and optional **Socket.IO** real-time updates.

## Features
- Register and log in with JWT-based authentication
- Protected task APIs and user-specific tasks
- Create, view, edit, complete, and delete tasks (CRUD)
- Task title, description, priority, status, due date
- Search and filter tasks
- Responsive dashboard for desktop and mobile
- Optional real-time task notifications using Socket.IO

## Project structure
```text
module-2-task-management/
├── client/                 # React frontend
│   ├── src/
│   │   ├── components/
│   │   ├── context/
│   │   ├── pages/
│   │   ├── api.js
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── styles.css
│   ├── .env.example
│   └── package.json
├── server/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── .env.example
│   ├── package.json
│   └── server.js
└── README.md
```

## Requirements
- Node.js 18+
- MongoDB local installation or MongoDB Atlas account

## Setup

### 1. Configure the backend
```bash
cd server
npm install
```
Copy `.env.example` to `.env` and set:
```env
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/task_manager
JWT_SECRET=replace_this_with_a_long_random_secret
CLIENT_URL=http://localhost:5173
```
Start the API:
```bash
npm run dev
```

### 2. Configure the frontend
Open a second terminal:
```bash
cd client
npm install
```
Copy `client/.env.example` to `client/.env`:
```env
VITE_API_URL=http://localhost:5000/api
```
Start React:
```bash
npm run dev
```
Open http://localhost:5173

## API endpoints

| Method | Endpoint | Auth | Purpose |
|---|---|---:|---|
| POST | `/api/auth/register` | No | Create account |
| POST | `/api/auth/login` | No | Sign in |
| GET | `/api/tasks` | Yes | List current user's tasks |
| POST | `/api/tasks` | Yes | Create a task |
| GET | `/api/tasks/:id` | Yes | Get one task |
| PUT | `/api/tasks/:id` | Yes | Update a task |
| DELETE | `/api/tasks/:id` | Yes | Delete a task |

### Example task payload
```json
{
  "title": "Complete Module 2",
  "description": "Build and test the task manager",
  "priority": "High",
  "status": "In Progress",
  "dueDate": "2026-12-20"
}
```

## Notes
- Passwords are hashed with bcrypt before storage.
- JWT tokens are sent as Bearer tokens.
- Every task query is scoped to the authenticated user.
- Socket.IO is included as an optional event channel; CRUD remains functional without it.
- This is a learning project. Before production deployment, add rate limiting, stronger validation, refresh-token strategy, logging, tests, and deployment secrets management.
