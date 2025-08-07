# TaskWhiz API

The TaskWhiz API provides a clean, RESTful interface for creating, managing, and tracking to-do tasks. It is designed to demonstrate typical CRUD (Create, Read, Update, Delete) operations using structured JSON payloads.

All string fields must be enclosed in double quotes. Dates must follow the ISO 8601 format (`YYYY-MM-DD`). Boolean values must be lowercase (`true`, `false`).

---

## Endpoints

- [List Tasks](#list-tasks)
- [Create Task](#create-task)
- [Retrieve Task](#retrieve-task)
- [Update Task](#update-task)
- [Delete Task](#delete-task)

---

## List Tasks

Retrieve a list of all existing tasks.

**Endpoint:**
```
GET https://api.taskwhiz.io/v1/tasks
```

**Sample Response:**
```json
[
  {
    "id": "task_001",
    "title": "Write blog post",
    "description": "Finish the product launch announcement",
    "due_date": "2025-09-15",
    "completed": false
  },
  {
    "id": "task_002",
    "title": "Team sync meeting",
    "description": "",
    "due_date": "2025-09-16",
    "completed": true
  }
]
```

---

## Create Task

Create a new task.

**Endpoint:**
```
POST https://api.taskwhiz.io/v1/tasks
```

**Request Fields:**

| Field         | Type     | Required | Description                              |
|---------------|----------|----------|------------------------------------------|
| `title`       | String   | Yes      | Short name of the task                   |
| `description` | String   | No       | Additional context or instructions       |
| `due_date`    | String   | Yes      | Task due date in `YYYY-MM-DD` format     |
| `completed`   | Boolean  | No       | Defaults to `false`                      |

**Sample Request:**
```json
{
  "title": "Submit expense report",
  "description": "Upload scanned receipts",
  "due_date": "2025-09-10"
}
```

**Sample Response:**
```json
{
  "id": "task_003",
  "status": "created"
}
```

---

## Retrieve Task

Get the details of a single task.

**Endpoint:**
```
GET https://api.taskwhiz.io/v1/tasks/{id}
```

**Example:**
```
GET /v1/tasks/task_003
```

**Sample Response:**
```json
{
  "id": "task_003",
  "title": "Submit expense report",
  "description": "Upload scanned receipts",
  "due_date": "2025-09-10",
  "completed": false
}
```

---

## Update Task

Modify the contents of an existing task.

**Endpoint:**
```
PUT https://api.taskwhiz.io/v1/tasks/{id}
```

**Request Fields:** Same as "Create Task". All fields are optional in the update.

**Sample Request:**
```json
{
  "completed": true
}
```

**Sample Response:**
```json
{
  "id": "task_003",
  "status": "updated"
}
```

---

## Delete Task

Delete a task from the system.

**Endpoint:**
```
DELETE https://api.taskwhiz.io/v1/tasks/{id}
```

**Sample Response:**
```json
{
  "id": "task_003",
  "status": "deleted"
}
```
