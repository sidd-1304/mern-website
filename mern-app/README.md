# MERN Task Manager

MERN Task Manager is a full-stack task management application built with MongoDB, Express, React, and Node.js. It allows users to create, complete, filter, and delete tasks through a responsive web interface, with task data persisted in MongoDB.

## Features and functionality

- Create tasks with a title.
- Mark tasks as active or completed.
- Filter tasks by **All**, **Active**, or **Completed**.
- View total, active, and completed task counts.
- Delete tasks when they are no longer needed.
- Display clear empty states and loading/error feedback.
- Use accessible controls, including keyboard focus styles and `aria-pressed` filter states.
- Support light and dark display modes.

## Technologies used

- **Frontend:** React 18, Vite
- **Backend:** Node.js, Express
- **Database:** MongoDB, Mongoose
- **Development tools:** Nodemon
- **Supporting libraries:** CORS, dotenv

## Application architecture

The application uses a client-server architecture:

- **React/Vite client:** Provides the task interface and communicates with the backend through `/api` requests.
- **Express API:** Handles task CRUD operations and application configuration.
- **MongoDB/Mongoose:** Stores task titles and completion status.

### API endpoints

| Method | Route | Description |
| --- | --- | --- |
| `GET` | `/api/tasks` | Returns all tasks, newest first |
| `POST` | `/api/tasks` | Creates a task |
| `PUT` | `/api/tasks/:id` | Updates a task |
| `DELETE` | `/api/tasks/:id` | Deletes a task |

## Setup and installation instructions

### Prerequisites

- Node.js 18 or later
- npm
- MongoDB running locally or a MongoDB Atlas connection string

### 1. Clone the repository

```bash
git clone https://github.com/sidd-1304/mern-website.git
cd mern-website/mern-app
```

### 2. Configure and install the server

```bash
cd server
npm install
cp .env.example .env
```

Update `MONGO_URI` in `server/.env` if you are not using the local MongoDB database:

```env
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/mern-tasks
```

### 3. Install the client

Open a second terminal:

```bash
cd mern-website/mern-app/client
npm install
```

## Instructions to run the application

Start MongoDB, then run the backend:

```bash
cd server
npm run dev
```

The API will be available at `http://localhost:5000`.

In another terminal, start the frontend:

```bash
cd client
npm run dev
```

Open `http://localhost:3000` in your browser. The Vite development server proxies `/api` requests to the Express server on port `5000`.

To create a production client build:

```bash
cd client
npm run build
```

## Screenshots or short demonstration

Add screenshots or a short demo here after running the application. Suggested captures:
<img width="2556" height="1430" alt="image" src="https://github.com/user-attachments/assets/50719070-35cb-4e59-a3de-9216820e8182" />


- The task dashboard with the add-task form and task counts.
- The All, Active, and Completed filters.
- A task marked as completed.
- The mobile or dark-mode layout.

## AI development experience

I used Code0 as an AI development assistant throughout the project to implement features, resolve implementation details, and improve the user interface. Code0 helped accelerate development while I reviewed, tested, and adjusted the generated changes.

### Specific tasks completed with Code0

1. Added task-filter controls for All, Active, and Completed views.
2. Added total, active, and completed task counts.
3. Implemented filter-specific empty states and selected-filter styling.
4. Improved accessibility by adding `aria-pressed` attributes and visible keyboard focus styles.
5. Added filter badges and responsive styling while preserving light and dark mode support.
