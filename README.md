# Gorilla Dev Task Manager API

A simple REST API for managing tasks built with Node.js and Express.

## Installation

1. Clone the repository.
2. Run `npm install` to install dependencies.

## Usage

Run `npm start` to start the server on port 3000.

### Endpoints

- GET /tasks - Get all tasks
- POST /tasks - Create a new task (body: { "title": "Task title", "description": "Optional description" })
- PUT /tasks/:id - Update a task (body: { "title", "description", "status" })
- DELETE /tasks/:id - Delete a task