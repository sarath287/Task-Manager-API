
# ✅ Task Management REST API

A RESTful API for managing tasks - built with **FastAPI**, **SQLModel**, and **SQLite**, developed and tested entirely in **Google Colab**.  
Supports full CRUD operations: Create, Read, Update, and Delete tasks with status tracking and filtering.

---

## 🚀 Tech Stack

| Tool | Purpose |
|---|---|
| Python 3 | Core language |
| FastAPI | Web framework for building REST APIs |
| SQLModel | ORM — defines DB models and handles queries |
| SQLite | Lightweight file-based database (`tasks.db`) |
| Uvicorn | ASGI server to run the FastAPI app |
| nest_asyncio | Fixes async event loop conflict in Colab |

---

## ⚙️ How the API Works

### Overall Architecture

```
Client (Postman / Browser / requests)
            │
            ▼
    FastAPI Application
            │
            ▼
    SQLModel ORM Layer
            │
            ▼
    SQLite Database (tasks.db)
```

The client sends an HTTP request → FastAPI receives and validates it → SQLModel translates it into a database query → SQLite stores or retrieves data → Response is sent back as JSON.

---

## 🔄 API Workflow

```
                        ┌─────────────────────────────────┐
                        │         FastAPI App Starts       │
                        │  @startup → create_db_and_tables │
                        │  tasks.db file created if absent │
                        └────────────────┬────────────────┘
                                         │
               ┌─────────────────────────▼──────────────────────────┐
               │                  Client Request                     │
               └──┬──────────┬──────────┬────────────┬──────────────┘
                  │          │          │            │
            POST /tasks  GET /tasks  PUT /tasks  DELETE /tasks
                  │          │        /{id}          /{id}
                  ▼          ▼          │            │
           Validate      Query DB   Find task    Find task
           input with    (filter    by ID  →     by ID  →
           SQLModel      by title/  update       remove
           schema        status)    fields       from DB
                  │          │          │            │
                  └──────────┴──────────┴────────────┘
                                    │
                             Return JSON Response
```

---

## 📋 Task Model

Every task stored in the database has the following fields:

| Field | Type | Required | Default | Description |
|---|---|---|---|---|
| `id` | Integer | Auto | Auto-increment | Unique task identifier |
| `title` | String | ✅ Yes | — | Name of the task |
| `description` | String | ❌ No | null | Detailed description |
| `status` | String | ❌ No | `pending` | Task status (pending / completed / etc.) |

---

## 🛣️ API Endpoints

### `POST /tasks/` — Create a Task
Accepts a JSON body and saves a new task to the database.

**Request body:**
```json
{
  "title": "Learn FastAPI",
  "description": "Build a REST API using FastAPI",
  "status": "pending"
}
```
**Response:**
```json
{
  "id": 1,
  "title": "Learn FastAPI",
  "description": "Build a REST API using FastAPI",
  "status": "pending"
}
```

---

### `GET /tasks/` — Get All Tasks
Returns a list of all tasks. Supports optional filters.

**Query parameters:**
| Param | Type | Description |
|---|---|---|
| `title` | string | Filter tasks containing this word in title |
| `status` | string | Filter by status (e.g. `pending`) |
| `offset` | int | Skip N tasks (for pagination) |
| `limit` | int | Max tasks to return (default 100) |

**Example:** `GET /tasks/?status=pending&limit=10`

---

### `GET /tasks/{task_id}` — Get Single Task
Fetch a specific task by its ID. Returns 404 if not found.

**Example:** `GET /tasks/1`

---

### `PUT /tasks/{task_id}` — Update a Task
Update any field of an existing task. Only provided fields are changed.

**Request body (partial update):**
```json
{
  "status": "completed"
}
```

---

### `DELETE /tasks/{task_id}` — Delete a Task
Permanently removes a task from the database.

**Response:**
```json
{
  "message": "Task deleted successfully"
}
```

---

## ▶️ How to Run in Google Colab

**Step 1 — Install dependencies:**
```python
%pip install fastapi uvicorn sqlmodel nest-asyncio
```

**Step 2 — Run all cells** in order. The server starts on port `8000`.

**Step 3 — Access Swagger UI** (interactive API docs):
```
http://127.0.0.1:8000/docs
```

**Step 4 — To get a public URL** (share outside Colab), add:
```python
from pyngrok import ngrok
public_url = ngrok.connect(8000)
print(public_url)
```
Then open `<your-ngrok-url>/docs` in any browser.

---

## 🧪 Sample Test (using Python requests)

```python
import requests

BASE = "http://127.0.0.1:8000"

# Create
requests.post(f"{BASE}/tasks/", json={"title": "Buy groceries", "status": "pending"})

# Read all
requests.get(f"{BASE}/tasks/")

# Filter by status
requests.get(f"{BASE}/tasks/?status=pending")

# Update
requests.put(f"{BASE}/tasks/1", json={"status": "completed"})

# Delete
requests.delete(f"{BASE}/tasks/1")
```
