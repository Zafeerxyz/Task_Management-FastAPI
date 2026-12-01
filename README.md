# Task Management API

A task management application built using **FastAPI, SQLite, and Streamlit**. This project demonstrates REST API development, CRUD operations, data validation, database integration, automated testing, and frontend-to-backend communication.

The project is also intended to evolve into an ML-powered application for learning **MLOps concepts**, including model training, experiment tracking, deployment, and monitoring.

## Features

### Task Management
- Create new tasks.
- Retrieve all tasks.
- Retrieve individual tasks using their IDs.
- Update complete task details.
- Partially update task information.
- Delete tasks.
- Filter tasks by status and priority.

### Data Validation
- Validate task titles using Pydantic.
- Restrict task statuses to predefined values.
- Restrict priorities to predefined values.
- Validate request data before database operations.
- Handle nonexistent tasks with appropriate HTTP errors.

### Database
- SQLite database integration.
- Automatic table creation.
- Parameterized SQL queries.
- Separate database operations from API routes.

### Testing
- Automated API tests using Pytest.
- FastAPI TestClient for endpoint testing.
- Temporary SQLite databases for test isolation.
- Tests for CRUD operations, filtering, and validation.

### Frontend
- Simple Streamlit interface.
- Create and view tasks.
- Update task status.
- Delete tasks.
- Communicates with FastAPI through HTTP requests.

## Tech Stack

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| FastAPI | REST API development |
| SQLite | Database |
| Pydantic | Data validation |
| Streamlit | Frontend |
| Requests | HTTP communication |
| Pytest | Automated testing |
| Uvicorn | ASGI server |
| Git & GitHub | Version control |

## Project Structure

```text
Task_Management_API/
│
├── app/
│   ├── __init__.py
│   ├── main.py
│   ├── database.py
│   │
│   ├── routes/
│   │   ├── __init__.py
│   │   └── tasks.py
│   │
│   ├── schemas/
│   │   ├── __init__.py
│   │   └── task.py
│   │
│   └── services/
│       ├── __init__.py
│       └── task_service.py
│
├── tests/
│   └── test_tasks.py
│
├── streamlit_app.py
├── requirements.txt
├── .gitignore
└── task.db
```

*The database file is generated locally when the application runs and should generally be excluded from Git.*

## Installation and Setup

### 1. Clone the repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
```

```bash
cd Task_Management_API
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Activate it on Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

## Running the Application

The backend and frontend run separately.

### 1. Start the FastAPI backend

```bash
uvicorn app.main:app --reload
```

Backend URL:

```text
http://127.0.0.1:8000
```

Interactive API documentation:

```text
http://127.0.0.1:8000/docs
```

### 2. Start the Streamlit frontend

Open another terminal, activate the virtual environment, and run:

```bash
streamlit run streamlit_app.py
```

Streamlit will open in your browser, usually at:

```text
http://localhost:8501
```

## API Endpoints

Base URL: `http://127.0.0.1:8000`

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Welcome endpoint |
| POST | `/tasks` | Create a task |
| GET | `/tasks` | Retrieve all tasks |
| GET | `/tasks/{task_id}` | Retrieve a task by ID |
| PUT | `/tasks/{task_id}` | Fully update a task |
| PATCH | `/tasks/{task_id}` | Partially update a task |
| DELETE | `/tasks/{task_id}` | Delete a task |

### Filtering Tasks

Filter by status:

```text
GET /tasks?status=pending
```

Filter by priority:

```text
GET /tasks?priority=high
```

Combine filters:

```text
GET /tasks?status=pending&priority=high
```

### Example Request – Create Task

```json
{
    "title": "Learn FastAPI",
    "description": "Understand REST API development",
    "status": "pending",
    "priority": "high",
    "due_date": "2026-12-30"
}
```

### Example Response

```json
{
    "id": 1,
    "title": "Learn FastAPI",
    "description": "Understand REST API development",
    "status": "pending",
    "priority": "high",
    "due_date": "2026-12-30"
}
```

## Data Model

Each task contains the following fields:

| Field | Data Type | Description |
|---|---|---|
| id | Integer | Unique task identifier |
| title | String | Task title |
| description | String / Null | Task details |
| status | String | Current task status |
| priority | String | Task priority |
| due_date | Date / Null | Task deadline |

Supported statuses:
- `pending`
- `in_progress`
- `completed`

Supported priorities:
- `low`
- `medium`
- `high`

## Running Tests

Run the test suite from the project root:

```bash
python -m pytest -v
```

The tests cover:
- Welcome endpoint.
- Task creation.
- Task retrieval.
- Task updates using PUT and PATCH.
- Task deletion.
- Filtering by status and priority.
- Handling nonexistent tasks.
- Input validation.
- Invalid filter values.

**Current testing milestone:** 11 tests passed in the development environment.

## Architecture

The project follows a modular architecture:

```text
Streamlit Frontend
       |
       | HTTP Requests
       v
FastAPI Routes
       |
       v
Pydantic Schemas
       |
       v
Service Layer
       |
       v
SQLite Database
```

### Separation of Responsibilities

- **Routes:** Handle HTTP requests and responses.
- **Schemas:** Validate incoming data and define response structures.
- **Services:** Handle business logic and database operations.
- **Database:** Stores task records.
- **Streamlit:** Provides the user interface.

## Learning Objectives

This project was developed to gain practical experience with:

- Python backend development.
- REST API architecture.
- HTTP methods and status codes.
- Pydantic validation.
- SQLite database operations.
- Modular application design.
- Automated testing with Pytest.
- Frontend and backend integration.
- Git and GitHub workflows.

## Future Enhancements – MLOps

The next development phase will extend this application into an ML-powered Task Intelligence System.

Planned enhancements:

1. **Machine Learning**
   - Predict task priority using task information.
   - Build a classification model.
   - Evaluate model performance.

2. **Data Pipeline**
   - Collect and validate training data.
   - Build reusable preprocessing pipelines.
   - Implement feature engineering.

3. **Experiment Tracking**
   - Integrate MLflow.
   - Track experiments, parameters, and metrics.
   - Manage model versions.

4. **Model Deployment**
   - Integrate ML predictions with FastAPI.
   - Containerize the application using Docker.

5. **CI/CD**
   - Automate testing using GitHub Actions.
   - Automate build and deployment workflows.

6. **Model Monitoring**
   - Monitor prediction patterns.
   - Explore data drift and model performance.
   - Develop a model retraining workflow.

## Author

**Mohammed Zafeer**

- GitHub: [Zafeerxyz](https://github.com/Zafeerxyz)
- LinkedIn: [Mohammed Zafeer](https://www.linkedin.com/in/mohammed-zafeerk/)

---

*This is an evolving learning project focused on backend development and the practical implementation of MLOps concepts.*
