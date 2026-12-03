# Docker Compose Health Checks and Service Dependencies

## 1. Overview

This practical exercise demonstrates how Docker Compose health checks monitor service readiness and how service dependencies control startup order.

A container being in the `running` state does not necessarily mean its application is ready to handle requests.

## 2. Learning Objectives

- Understand the difference between `running`, `healthy`, and `unhealthy`.
- Configure Docker Compose health checks.
- Understand the purpose of `pg_isready`.
- Configure service dependencies using `depends_on`.
- Use `condition: service_healthy` to control startup.
- Inspect container health status.
- Verify that a web service responds to HTTP requests.

## 3. Project Structure

```text
docker-compose-healthchecks-practice/
└── compose.yaml
```

## 4. Services Used

| Service | Image | Purpose |
|---|---|---|
| database | postgres:16-alpine | PostgreSQL database with a health check |
| web | nginx:alpine | Web server that depends on database readiness |

## 5. Health Check Configuration

The PostgreSQL service uses:

```yaml
healthcheck:
  test: ["CMD-SHELL", "pg_isready -U appuser -d appdb"]
  interval: 5s
  timeout: 5s
  retries: 5
  start_period: 10s
```

Explanation:

- `test`: Command used to check PostgreSQL readiness.
- `interval`: Time between health checks.
- `timeout`: Maximum time allowed for a health check.
- `retries`: Number of consecutive failures before reporting unhealthy.
- `start_period`: Initial grace period for application startup.

## 6. Service Dependencies

The web service uses:

```yaml
depends_on:
  database:
    condition: service_healthy
```

This instructs Docker Compose to wait until the database health check passes before starting the web service.

### Short-form versus health-based dependencies

Short form:

```yaml
depends_on:
  - database
```

This controls startup order but does not wait for the database to become healthy.

Health-based form:

```yaml
depends_on:
  database:
    condition: service_healthy
```

This waits for the database health check to pass before starting the dependent service.

## 7. Practical Verification

The configuration was validated using:

```bash
docker compose config
```

Both services were started using:

```bash
docker compose up -d
```

Service status was checked using:

```bash
docker compose ps
```

The database reported `Up (healthy)`, while Nginx reported `Up`.

The database health status was inspected using:

```bash
docker inspect --format='Status: {{.State.Status}} | Health: {{.State.Health.Status}}' docker-compose-healthchecks-practice-database-1
```

The Nginx website was tested using:

```bash
curl http://localhost:8086
```

The Nginx welcome page was returned successfully.

## 8. Important Lessons

- `running` means the container's main process is executing.
- `healthy` means the configured health check is passing.
- `unhealthy` means the configured health check has repeatedly failed.
- Health checks must test something meaningful about application readiness.
- `depends_on` alone does not guarantee application readiness.
- `condition: service_healthy` provides health-based startup coordination.
- Applications should still implement connection retries and error handling because a dependency can become unavailable after startup.

**Important:** This exercise demonstrates startup coordination. The Nginx service does not establish an actual database connection to PostgreSQL.

## 9. Cleanup

The lab was cleaned up using:

```bash
docker compose down
```

Both containers and the default Compose network were removed.

## 10. Evidence

Screenshots are stored in `screenshots/docker/compose/`.

1. `10-compose-healthchecks-dependencies.png` — service status and database health.
2. `11-compose-nginx-response.png` — successful Nginx HTTP response.
3. `12-compose-database-health-status.png` — detailed database health status.