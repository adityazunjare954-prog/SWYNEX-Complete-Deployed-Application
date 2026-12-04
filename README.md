# SWYNEX Student Task Manager

A beginner-friendly, professional full-stack starter project for planning student assignments and study tasks.

## 1. Project overview
Student Task Manager helps a student create, organize, update, and track tasks with due dates, categories, and completion status.

## 2. Technology stack
- Backend: Python 3.11+, Django 5.2 LTS, Django REST Framework
- Authentication: JWT using `djangorestframework-simplejwt`
- Database: SQLite locally; PostgreSQL on Render (MySQL is optional)
- Frontend starter: HTML, CSS, vanilla JavaScript
- Version control: Git and GitHub

## 3. Architecture
```mermaid
flowchart TD
    U[Student] --> UI[Frontend: HTML, CSS, JavaScript]
    UI -->|HTTPS / JSON REST API| API[Django + Django REST Framework]
    API --> AUTH[JWT Authentication]
    API --> LOGIC[Task and Category Logic]
    LOGIC --> ORM[Django ORM]
    ORM --> DB[(SQLite locally / PostgreSQL on Render)]
```

The browser sends JSON requests to Django REST Framework. Protected task endpoints require a valid JWT access token. Django ORM reads and writes records in the configured database: SQLite locally, PostgreSQL on Render, or optional MySQL.

## 4. Main data models
- **User**: Django's built-in user model stores account identity and a securely hashed password.
- **Category**: `id`, `name`, `owner`, `created_at`. Each category belongs to a user.
- **Task**: `id`, `owner`, `category`, `title`, `description`, `due_date`, `status`, `priority`, `created_at`, `updated_at`.

Relationship: one user can own many categories and many tasks. One category can contain many tasks. A task may have no category.

## 5. API routes

| Method | Route | Authentication | Purpose |
|---|---|---|---|
| POST | `/api/auth/register/` | No | Create an account |
| POST | `/api/auth/token/` | No | Obtain JWT access and refresh tokens |
| POST | `/api/auth/token/refresh/` | No | Refresh an access token |
| GET, POST | `/api/categories/` | Yes | List or create own categories |
| GET, PUT, PATCH, DELETE | `/api/categories/{id}/` | Yes | Retrieve or manage one own category |
| GET, POST | `/api/tasks/` | Yes | List or create own tasks |
| GET, PUT, PATCH, DELETE | `/api/tasks/{id}/` | Yes | Retrieve or manage one own task |

All API routes return JSON. Task and category querysets are restricted to the authenticated user.

## 6. Frontend screens
1. **Register** – name, email/username, password.
2. **Login** – username and password; receives JWT tokens.
3. **Dashboard** – task totals, completed tasks, pending tasks, and upcoming deadlines.
4. **My Tasks** – list, filter, create, edit, complete, and delete tasks.
5. **Categories** – organize tasks by subject or activity.
6. **Profile** – basic account details and logout.

## 7. Security and validation
- Passwords are handled by Django's built-in password hashing.
- JWT protects task and category endpoints.
- Users can access only their own tasks and categories.
- Django serializers validate incoming data.
- Keep secrets in `.env`; never commit real credentials.
- Use HTTPS in deployment and configure allowed hosts/CORS for the real domain.

## 8. Local setup

### Prerequisites
Python 3.11+, Git, and a code editor such as VS Code. SQLite is used for the simplest local setup. MySQL 8+ is optional.

### Install and configure
```bash
cd docs/backend
python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS/Linux:
source .venv/bin/activate

pip install -r requirements.txt
```
Copy `.env.example` to `.env`:

```powershell
cd docs/backend
Copy-Item .env.example .env
notepad .env
```

For the easiest local setup, set `DB_ENGINE=sqlite` in `.env`. SQLite requires no database server or database creation; Django creates `db.sqlite3` when you run migrations.

To use MySQL locally instead, install its optional driver with `pip install mysqlclient`, set `DB_ENGINE=mysql`, and provide valid `DB_USER` and `DB_PASSWORD` values. Create the database if needed:

```sql
CREATE DATABASE student_task_manager CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

For example:

```text
DB_ENGINE=mysql
DB_USER=root
DB_PASSWORD=MyLocalPassword
```

Do not upload `.env` to GitHub.

If you prefer a dedicated MySQL account, create it after connecting as a MySQL administrator:

```sql
CREATE USER 'student_app'@'localhost' IDENTIFIED BY 'MyLocalPassword';
GRANT ALL PRIVILEGES ON student_task_manager.* TO 'student_app'@'localhost';
FLUSH PRIVILEGES;
```

Then set `DB_USER=student_app` and `DB_PASSWORD=MyLocalPassword` in `.env`.

### Run migrations and start
```bash
python manage.py makemigrations tasks
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```
API base URL: `http://127.0.0.1:8000/api/`

### Quick API test
1. POST `/api/auth/register/` with `{"username":"student1","email":"student1@example.com","password":"StrongPass123!"}`.
2. POST `/api/auth/token/` with `{"username":"student1","password":"StrongPass123!"}`.
3. Copy `access` from the response.
4. Send `Authorization: Bearer YOUR_ACCESS_TOKEN` when calling `/api/tasks/`.

## 9. Render deployment

The backend supports a hosted PostgreSQL database through `DATABASE_URL`. Render supplies this URL when you connect a Render PostgreSQL database to the web service. Do not put production credentials in a committed file.

1. Push the project to GitHub.
2. In Render, create a PostgreSQL database and a Python web service connected to this repository.
3. Set the web service root directory to `docs/backend`.
4. Set the build command to:

   ```text
   pip install -r requirements.txt && python manage.py collectstatic --noinput && python manage.py migrate
   ```

5. Set the start command to:

   ```text
   gunicorn config.wsgi:application --bind 0.0.0.0:$PORT
   ```

6. Add these web-service environment variables:

   | Key | Value |
   |---|---|
   | `DATABASE_URL` | Render PostgreSQL connection string |
   | `DJANGO_SECRET_KEY` | A generated secret value |
   | `DJANGO_DEBUG` | `False` |
   | `CORS_ALLOWED_ORIGINS` | The deployed frontend's exact HTTPS origin |

   Render's `RENDER_EXTERNAL_HOSTNAME` is used as the backend host when `DJANGO_ALLOWED_HOSTS` is not set.

7. Deploy the backend, then set `API_BASE_URL` in `frontend/app.js` to `https://YOUR-BACKEND.onrender.com/api`.
8. Deploy the `frontend` folder on Netlify. Add its exact HTTPS site origin to the backend's `CORS_ALLOWED_ORIGINS` and redeploy the backend.

### Live Deployment & Repository Links
- **Live API Root:** https://swynex-app.onrender.com/api/
- **Django Admin:** https://swynex-app.onrender.com/admin/
- **GitHub Repository:** https://github.com/adityazunjare954-prog/SWYNEX-Complete-Deployed-Application

## 10. Suggested next steps
- Add pagination, search, and due-date filters.
- Add unit tests for permissions and task CRUD.
- Add email reminders and dashboard charts.

The frontend login, registration, task loading, and task creation flow is in `frontend/README.md`.

## 11. Repository structure
```text
SWYNEX-Project-Architecture/
├── README.md
├── docs/
│   ├── architecture.md
│   └── backend/
│       ├── .env.example
│       ├── requirements.txt
│       ├── manage.py
│       ├── config/
│       └── tasks/
└── frontend/
    ├── README.md
    ├── index.html
    ├── app.js
    └── style.css
```
