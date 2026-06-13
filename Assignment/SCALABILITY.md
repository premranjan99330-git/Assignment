# TaskFlow — Scalability & Deployment Note

## Current Architecture

```
Client (React) → Nginx → Django (Gunicorn) → PostgreSQL
```

## Horizontal Scaling Path

### 1. Stateless API + Load Balancing
JWT authentication is stateless — any server can validate any token without shared session state. This means the API layer scales horizontally with zero changes.

```
          ┌─────────────┐
clients → │  Nginx LB   │ → Django instance 1
          │             │ → Django instance 2
          └─────────────┘ → Django instance N
                │
          PostgreSQL (single writer)
```

Tools: Nginx upstream, AWS ALB, or Kubernetes Ingress.

### 2. Database Scaling

**Read replicas** for heavy read workloads:
```python
DATABASES = {
    'default': { ... },  # writer
    'replica': { ... },  # reader
}
DATABASE_ROUTERS = ['taskflow_backend.routers.PrimaryReplicaRouter']
```

**Connection pooling** via PgBouncer reduces DB connection overhead significantly at scale.

### 3. Caching (Redis)

Two cache layers:
- **API response cache** — cache `/tasks/stats/` and list endpoints per-user with a short TTL
- **Token blacklist** — move from DB to Redis for O(1) lookups

```python
# settings.py
CACHES = {
    'default': {
        'BACKEND': 'django_redis.cache.RedisCache',
        'LOCATION': 'redis://localhost:6379/1',
    }
}
```

Estimated impact: stats endpoint goes from ~20ms (DB query) to ~2ms (cache hit).

### 4. Async Task Processing

Long operations (email notifications, bulk exports, report generation) should not block the API thread. Use Celery + Redis:

```bash
celery -A taskflow_backend worker -l info
celery -A taskflow_backend beat -l info  # for scheduled tasks
```

Use cases: daily digest emails, task overdue notifications, bulk CSV exports.

### 5. Microservices Evolution (if needed)

The project is structured for easy extraction:

| Current app | Future service |
|---|---|
| `accounts` | Auth Service (Python/Go) |
| `tasks` | Tasks Service |
| Notifications | Notification Service |

Communication via REST or message broker (RabbitMQ / Redis Streams).

API Gateway (Kong, Traefik, or AWS API Gateway) would handle routing, rate limiting, and JWT validation at the edge.

### 6. Docker Deployment

```dockerfile
# Dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt --no-cache-dir
COPY . .
CMD ["gunicorn", "taskflow_backend.wsgi:application", "--bind", "0.0.0.0:8000", "--workers", "4"]
```

```yaml
# docker-compose.yml
services:
  api:
    build: ./taskflow_backend
    ports: ["8000:8000"]
    environment:
      - DATABASE_URL=postgresql://user:pass@db:5432/taskflow
      - REDIS_URL=redis://redis:6379
    depends_on: [db, redis]

  frontend:
    build: ./taskflow_frontend
    ports: ["80:80"]

  db:
    image: postgres:16
    volumes: [pgdata:/var/lib/postgresql/data]

  redis:
    image: redis:7-alpine

volumes:
  pgdata:
```

### 7. Monitoring & Observability

- **Sentry** — error tracking
- **Prometheus + Grafana** — metrics (DRF has built-in stats exporters)
- **Structured logging** via Python `logging` + log aggregation (ELK/Loki)
- **Health check endpoint** — add `GET /api/v1/health/` returning DB + Redis status

## Cost Estimate at Scale

| Users | Infrastructure |
|---|---|
| 0–10K | 1 API server, 1 DB (managed), ~$50/mo |
| 10K–100K | 2–3 API servers + read replica + Redis + CDN, ~$300/mo |
| 100K+ | Auto-scaling group, RDS Multi-AZ, ElastiCache cluster, ~$1,000+/mo |
