# Task API

This is a simple backend API built with Express.js for managing tasks. It lets you add new tasks and fetch all existing tasks.

## What's Inside

- **server.js** - The main entry point that sets up the Express app and runs the server on port 3000.
- **routes/taskRoutes.js** - Defines two endpoints: one for adding tasks and one for retrieving them.
- **controller/taskController.js** - Contains the logic for handling task operations.
- **data/task.js** - A simple in-memory array that stores tasks while the server is running.

## How to Run It

Make sure you have Node.js installed, then:

```bash
npm install
npm start
```

The server will start on http://localhost:3000.

## Endpoints

| Method | Endpoint            | Description    |
| ------ | ------------------- | -------------- |
| POST   | /api/tasks/newTask  | Add a new task |
| GET    | /api/tasks/allTasks | Get all tasks  |

### Adding a Task

Send a POST request with a JSON body like this:

```json
{
  "title": "Buy groceries"
}
```

### Getting Tasks

Just hit the GET endpoint and you'll get back a list of all tasks.

## Notes

The data is stored in memory, so it'll reset whenever you restart the server. If you need persistence, you'd want to swap the in-memory array for a database.
