# TaskFlow API

A scalable REST API with JWT authentication and role-based access control, built with Django REST Framework and React.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | Django 5 + Django REST Framework |
| Auth | JWT via `djangorestframework-simplejwt` |
| Database | SQLite (dev) / PostgreSQL (prod) |
| Frontend | React 18 + Vite |
| API Docs | Swagger (drf-yasg) + ReDoc |

---

## Quick Start

### Backend

```bash
cd taskflow_backend

# Install dependencies
pip install django djangorestframework djangorestframework-simplejwt \
    django-cors-headers drf-yasg psycopg2-binary python-decouple django-filter

# Run migrations
python manage.py makemigrations
python manage.py migrate

# Create superuser (admin role)
python manage.py createsuperuser

# Start server
python manage.py runserver
```

### Frontend

```bash
cd taskflow_frontend
npm install
npm run dev
```

App runs at: http://localhost:5173  
API runs at: http://localhost:8000

---

## API Endpoints (v1)

### Auth — `/api/v1/auth/`

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| POST | `/register/` | ❌ | Register new user |
| POST | `/login/` | ❌ | Login, get JWT tokens |
| POST | `/logout/` | ✅ | Blacklist refresh token |
| POST | `/token/refresh/` | ❌ | Refresh access token |
| GET/PATCH | `/profile/` | ✅ | View/update own profile |
| POST | `/change-password/` | ✅ | Change password |
| GET | `/users/` | 🛡️ Admin | List all users |
| GET/PATCH/DELETE | `/users/<id>/` | 🛡️ Admin | Manage specific user |

### Tasks — `/api/v1/tasks/`

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| GET | `/` | ✅ | List tasks (filtered, paginated) |
| POST | `/` | ✅ | Create new task |
| GET | `/<id>/` | ✅ | Get task detail |
| PUT/PATCH | `/<id>/` | ✅ Owner/Admin | Update task |
| DELETE | `/<id>/` | ✅ Owner/Admin | Delete task |
| GET | `/stats/` | ✅ | Task statistics |
| PATCH | `/bulk-update/` | ✅ | Bulk status update |
| GET | `/categories/` | ✅ | List categories |
| POST | `/categories/` | 🛡️ Admin | Create category |

### Query Parameters (GET /tasks/)

```
?status=todo|in_progress|done|cancelled
?priority=low|medium|high|urgent
?search=keyword
?category=<id>
?due_before=2025-12-31T00:00:00Z
?page=1
```

---

## Authentication Flow

```
POST /api/v1/auth/login/
→ { access: "eyJ...", refresh: "eyJ...", user: {...} }

# Use in all subsequent requests:
Authorization: Bearer <access_token>

# When access token expires (1 hour), refresh it:
POST /api/v1/auth/token/refresh/
{ "refresh": "<refresh_token>" }
```

---

## Database Schema

```
users
├── id (PK)
├── username (unique)
├── email (unique, used as USERNAME_FIELD)
├── password (hashed via PBKDF2)
├── role: 'user' | 'admin'
├── bio
├── is_active
└── created_at / updated_at

categories
├── id (PK)
├── name (unique)
└── color (hex)

tasks
├── id (PK)
├── user_id (FK → users)
├── category_id (FK → categories, nullable)
├── title
├── description
├── status: todo | in_progress | done | cancelled
├── priority: low | medium | high | urgent
├── due_date (nullable)
├── is_public
└── created_at / updated_at

Indexes: (user, status), (user, priority), (due_date)
```

---

## API Documentation

| Format | URL |
|---|---|
| Swagger UI | http://localhost:8000/swagger/ |
| ReDoc | http://localhost:8000/redoc/ |
| JSON schema | http://localhost:8000/swagger.json |

---

## Role-Based Access

| Action | user | admin |
|---|---|---|
| Register / Login | ✅ | ✅ |
| CRUD own tasks | ✅ | ✅ |
| View public tasks | ✅ | ✅ |
| Modify others' tasks | ❌ | ✅ |
| List all users | ❌ | ✅ |
| Change user roles | ❌ | ✅ |
| Create categories | ❌ | ✅ |

---

## Security

- Passwords hashed with Django's PBKDF2 + SHA256
- JWT access tokens expire in 1 hour; refresh tokens in 7 days
- Refresh token rotation + blacklisting on logout
- Token claims include `role` for fast authorization
- Input validation on all serializers
- CORS configured (restrict `CORS_ALLOWED_ORIGINS` in production)

---

## Production Checklist

- [ ] Set `DEBUG=False` and a strong `SECRET_KEY`
- [ ] Switch to PostgreSQL (`DATABASES` config in settings)
- [ ] Set `CORS_ALLOW_ALL_ORIGINS = False`, specify allowed origins
- [ ] Configure `ALLOWED_HOSTS`
- [ ] Run with Gunicorn behind Nginx
- [ ] Set up Redis for caching and Celery for async tasks

---

## Demo Credentials

| Role | Email | Password |
|---|---|---|
| Admin | admin@taskflow.dev | Admin@123 |
| User | prem@test.com | Test@1234 |
