# Student Task Manager — Project Architecture

**Program:** SWYNEX Internship — Task 1: Project Architecture  
**Project type:** Small full-stack web application  
**Level:** Beginner-friendly, professional starter  
**Backend:** Python Django + Django REST Framework  
**Database:** SQLite locally; PostgreSQL for Render deployment (MySQL optional)

## 1. Product idea
Students often track assignments, exams, and study activities in different places. This can lead to missed deadlines and poor planning. Student Task Manager provides one place to create tasks, assign due dates, group tasks by subject/category, and monitor progress.

### Goals
- Make task creation and tracking simple.
- Keep each student's information private.
- Show pending and completed work clearly.
- Provide a foundation that can be extended during future development.

### Target users
College and university students who want to organize academic and personal study tasks.

### Scope for the starter version
Included in the backend starter: account registration, JWT login, category CRUD, task CRUD, and per-user data isolation. SQLite is used locally; the deployment configuration supports PostgreSQL, and MySQL is optional.

## 2. Functional requirements
1. A visitor can register an account.
2. A registered user can log in and receive authentication tokens.
3. An authenticated user can create, view, update, and delete their own tasks.
4. A task can have a title, description, due date, status, priority, and optional category.
5. An authenticated user can create and manage their own categories.
6. A user cannot read or change another user's tasks or categories.

## 3. Non-functional requirements
- **Usability:** clear, responsive screens and simple navigation.
- **Security:** hashed passwords, JWT authentication, user-scoped querysets, environment-based secrets.
- **Maintainability:** separate Django app, serializers, views, routes, and settings.
- **Reliability:** database migrations and input validation.
- **Performance:** indexed owner and due-date fields can be added as data grows.

## 4. Technology choices

| Layer | Technology | Reason |
|---|---|---|
| Frontend | HTML, CSS, JavaScript | Accessible beginner-friendly browser technologies |
| Backend | Python 3.11+, Django 5.2 LTS | Structured framework with ORM, admin, authentication |
| API | Django REST Framework | Serializers, viewsets, permissions, JSON APIs |
| Authentication | Simple JWT | Token-based API authentication |
| Database | SQLite / PostgreSQL | SQLite for local development; PostgreSQL for deployment |
| Tools | VS Code, Git, GitHub | Development and source control |

## 5. High-level architecture

```mermaid
flowchart TD
    STUDENT[Student / Browser]
    FRONT[Frontend UI<br/>HTML + CSS + JavaScript]
    API[Django REST Framework API]
    AUTH[JWT Authentication]
    APP[Tasks and Categories business logic]
    ORM[Django ORM]
    DB[(SQLite locally / PostgreSQL on Render)]
    STUDENT --> FRONT
    FRONT -->|JSON over HTTP / HTTPS| API
    API --> AUTH
    API --> APP
    APP --> ORM
    ORM --> DB
```

**Request flow:** The student interacts with the frontend. JavaScript sends a JSON request to the Django API. Django validates the token and request data, applies user-level permissions, and uses the Django ORM to read or update the configured database. The API returns a JSON response to the frontend.

## 6. Data model design

### User
Use Django's built-in `User` model rather than storing plain-text passwords.

| Field | Type | Notes |
|---|---|---|
| id | Auto integer | Primary key |
| username | varchar | Unique login name |
| email | varchar | Email address |
| password | hashed | Managed by Django |

### Category

| Field | Type | Notes |
|---|---|---|
| id | Auto integer | Primary key |
| name | varchar(80) | Category label |
| owner_id | Foreign key | User who owns the category |
| created_at | datetime | Automatically set |

### Task

| Field | Type | Notes |
|---|---|---|
| id | Auto integer | Primary key |
| owner_id | Foreign key | User who owns the task |
| category_id | Foreign key, nullable | Optional category |
| title | varchar(160) | Required task title |
| description | text | Optional details |
| due_date | date, nullable | Deadline |
| status | varchar | pending, in_progress, completed |
| priority | varchar | low, medium, high |
| created_at | datetime | Automatically set |
| updated_at | datetime | Automatically updated |

### Relationships
- User **1-to-many** Category.
- User **1-to-many** Task.
- Category **1-to-many** Task.
- A Task belongs to one User and may optionally belong to one Category.

```mermaid
erDiagram
    USER ||--o{ CATEGORY : owns
    USER ||--o{ TASK : creates
    CATEGORY o|--o{ TASK : groups
    USER {
      int id PK
      string username
      string email
      string password_hash
    }
    CATEGORY {
      int id PK
      string name
      int owner_id FK
      datetime created_at
    }
    TASK {
      int id PK
      int owner_id FK
      int category_id FK
      string title
      text description
      date due_date
      string status
      string priority
      datetime created_at
      datetime updated_at
    }
```

## 7. API design

Base URL: `/api/`

| Method | Endpoint | Auth? | Description |
|---|---|---|---|
| POST | `/auth/register/` | No | Register a student |
| POST | `/auth/token/` | No | Obtain access and refresh tokens |
| POST | `/auth/token/refresh/` | No | Refresh access token |
| GET | `/tasks/` | Yes | List own tasks |
| POST | `/tasks/` | Yes | Create a task |
| GET | `/tasks/{id}/` | Yes | View one own task |
| PUT/PATCH | `/tasks/{id}/` | Yes | Update a task |
| DELETE | `/tasks/{id}/` | Yes | Delete a task |
| GET/POST | `/categories/` | Yes | List/create own categories |
| GET/PUT/PATCH/DELETE | `/categories/{id}/` | Yes | Manage one own category |

### Example task request
```json
{
  "title": "Complete Python assignment",
  "description": "Finish functions and file handling questions",
  "due_date": "2026-12-10",
  "status": "pending",
  "priority": "high",
  "category": null
}
```

### Example success response
```json
{
  "id": 1,
  "title": "Complete Python assignment",
  "description": "Finish functions and file handling questions",
  "due_date": "2026-12-10",
  "status": "pending",
  "priority": "high",
  "category": null
}
```

## 8. Frontend screen plan

| Screen | Main elements | Main action |
|---|---|---|
| Register | Name/username, email, password | Create account |
| Login | Username, password | Sign in |
| Dashboard | Summary cards, upcoming deadlines, recent tasks | View progress |
| My Tasks | Task list, status/priority filters, add/edit form | Manage tasks |
| Categories | Category list and form | Organize tasks |
| Profile | Account details, logout | Manage session |

### Navigation
Login/Register → Dashboard → My Tasks / Categories / Profile.

## 9. Validation and security
- Use Django's `create_user()` so passwords are hashed.
- Require JWT authentication for task and category endpoints.
- Filter querysets by the current authenticated user.
- Validate status, priority, title length, and category ownership.
- Keep `SECRET_KEY`, database password, and other secrets in `.env`.
- Do not commit `.env`, database dumps, or access tokens.
- In production, use HTTPS, secure cookie/host settings, backups, and proper CORS/CSRF configuration.

## 10. Testing plan
- Register with valid and invalid data.
- Obtain a token with valid and invalid credentials.
- Create, list, update, and delete a task.
- Verify that a user cannot access another user's task.
- Create a category and attach it to a task.
- Reject a category owned by a different user.

## 11. Future enhancements
- Search and filter tasks by title, subject, status, and due date.
- Email or in-app deadline reminders.
- Calendar view and recurring tasks.
- Dashboard charts and study analytics.
- Mobile-friendly progressive web app.
- Export tasks to CSV or PDF.

## 12. Conclusion
Student Task Manager is a practical full-stack project that demonstrates product planning, relational data modelling, REST API design, authentication, and frontend screen planning. The starter repository provides the Django foundation for implementing and testing the application.
