# Task Management API

A small REST API built with Node.js and Express 5 for a Web Technologies Lab assignment. It returns a list of five sample tasks.

## Run it

```bash
git clone https://github.com/Jyoti391/task-management-api.git
cd task-management-api
npm install
npm start
```

The server runs on http://localhost:3000.

## Endpoint

| Method | Path | Returns |
| :--- | :--- | :--- |
| GET | `/tasks` | Five sample tasks with title, status, priority and creation date |
