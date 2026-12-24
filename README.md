# Hi, I'm Vladislav 👋

**Backend / Platform Engineer**. Go, Python, Linux, Docker.
I build services end-to-end: API, databases, cache, queues, tests, Docker.  
Language is a tool - I pick it for the task, not the other way around.

Based in Rostov-on-Don, Russia · open to remote  
**Email:** vlaseyar@gmail.com  
**Telegram:** [@meteora_backend](https://t.me/meteora_backend)  

---

## Stack

**Go:** goroutines, channels, context, graceful shutdown, chi, sqlx, gRPC, zerolog, golang-migrate  
**Python:** FastAPI, SQLAlchemy, Alembic, Pydantic v2, asyncio, Pytest, Dependency Injection  
**Databases:** PostgreSQL (indexes, migrations), Redis (Cache-Aside, sessions)  
**Messaging:** Kafka, RabbitMQ — events, idempotency, retries with exponential backoff  
**API:** REST, gRPC, JWT, middleware, rate limiting  
**DevOps:** Docker, Docker Compose (health checks, graceful shutdown), Linux, systemd, Git, CI/CD, Bash/Shell  
**Testing:** unit & integration tests, httptest, Testcontainers, mocks, Pytest, k6  
**Also:** SQL, OOP, microservices, monolith → microservices migration  
**English:** B2  

---

## Featured projects

**[fantastic-telegram](https://github.com/meteoradev/fantastic-telegram)** - Go microservice with REST API, JWT auth, rate limiting and Kafka events.  
Moved from [monolith](https://github.com/meteoradev/blog-api) to microservices: gRPC for sync calls, Kafka for async. Redis Cache-Aside cut read latency 3x; SQL indexes - 2.2x. Critical logic covered by unit & integration tests (Testcontainers, `httptest`) - **80%+ coverage**, load-tested with k6. Wrapped in Docker Compose with health checks and graceful shutdown.

**[link-flow](https://github.com/meteoradev/link-flow)** - FastAPI + PostgreSQL + Redis service.  
Pytest suite at **85% coverage**, Docker Compose for isolated test runs, OpenAPI/Swagger docs, manual checks via Postman.

**Telegram moderation bot** *(commercial project, Python)* - full cycle: requirements → development → deploy → support.  
Filters messages by user activity, publish time, blacklists and per-chat settings - **90% of ads removed automatically**. Redis sessions and cache cut response time 1.6x; SQL optimization - 2.5x. Auto-posting with exponential backoff on errors.

---

## How I work

- Read the task, ask questions, then code
- Cover critical paths with tests before they break in production
- Keep services observable: structured logs, health checks, graceful shutdown
- Prefer boring, readable solutions over clever ones

---

## 🤝 Open to

- **Junior / Intern Backend Developer** roles (Go or Python)
- Paid internships, mentorship-friendly teams, code review culture
- Open-source projects where Go/Python backend help is welcome

If you have a vacancy or a challenge - message me on [Telegram](https://t.me/meteora_backend) or email. I reply fast and take ownership of tasks.
