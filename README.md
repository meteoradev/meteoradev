# Hi, I'm Vladislav 👋

**Backend Developer** working with **Go** and **Python**.  
I build services end-to-end: API, databases, cache, queues, tests, Docker.  
Language is a tool - I pick it for the task, not the other way around.

Based in Rostov-on-Don, Russia · open to remote  
**Email:** vlaseyar@gmail.com  
**Telegram:** [@meteora_backend](https://t.me/meteora_backend)  
**CV:** [docs](https://docs.google.com/document/d/127QkbLDNb3HN1hQafRTVwFuBybIX0e9uPZDnda75Hvo/edit?usp=sharing)

---

## What I do

- **Backend services** - REST API, gRPC, JWT auth, middleware, rate limiting, microservices
- **Data layer** - PostgreSQL (sqlx, indexes, migrations), Redis (Cache-Aside, sessions)
- **Async & messaging** - RabbitMQ, Kafka events, idempotency, retries with exponential backoff
- **Testing as part of delivery** - unit & integration tests, `httptest`, Testcontainers, mocks
- **Infrastructure** - Docker Compose with health checks, graceful shutdown, Linux, systemd

---

## Stack

![Go](https://img.shields.io/badge/Go-1.2x-00ADD8?logo=go&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?logo=python&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-✓-4169E1?logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-✓-DC382D?logo=redis&logoColor=white)
![Kafka](https://img.shields.io/badge/Kafka-✓-231F20?logo=apachekafka&logoColor=white)
![gRPC](https://img.shields.io/badge/gRPC-✓-244c5a?logo=grpc&logoColor=white)
![REST](https://img.shields.io/badge/REST_API-✓-6BA539?logo=openapiinitiative&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-✓-2496ED?logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-✓-FCC624?logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-✓-F05032?logo=git&logoColor=white)

**Also:** chi, sqlx, golang-migrate, zerolog · SQLAlchemy, Alembic, FastAPI · RabbitMQ · Testcontainers, httptest, Pytest · k6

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
