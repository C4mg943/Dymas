# Dymas

> Real-time distributed infrastructure monitoring — open source alternative to Datadog/PRTG for your personal servers and homelab.

**Architecture:** Agents (C# .NET 8) → Redis Streams → Collector (Node/TS) → PostgreSQL + Dashboard (React/Vite) + Alerts → Discord/Telegram

## Overview

| Component | Technology | Purpose |
|-----------|-----------|---------|
| Agent | C# .NET 8 | Collects CPU/RAM/disk/network metrics every 30s |
| Redis Streams | Redis 7.x | Message broker + cache layer |
| Collector | Node.js + TypeScript | Ingests, validates, deduplicates, persists metrics |
| Alert Service | Node.js + TypeScript | Evaluates rules, triggers notifications |
| Notification Service | Node.js + TypeScript | Sends Discord/Telegram alerts |
| API Gateway | Node.js + Express | REST + WebSocket for dashboard |
| Dashboard | React + Vite + TypeScript | Real-time charts and alert management |
| Database | PostgreSQL 16 + TimescaleDB | Hosts, metrics (time-series), alerts, users |

## Quick start

```bash
# Clone & start
docker compose -f infra/docker-compose.yml up -d

# Dashboard at http://localhost:3000
# API health at http://localhost:3000/api/health
```

**Prerequisites:** Docker, Docker Compose v2. Node.js 20+ for local dev, .NET 8 SDK for agent development.

## Project structure

```
├── agent/                  # C# .NET 8 console app (system metrics collector)
├── collector/              # Node/TS stream consumer (Redis → PostgreSQL)
├── alert-service/          # Node/TS rule evaluator
├── notification-service/    # Node/TS Discord/Telegram notifier
├── api-gateway/            # Node/TS Express API + WebSocket hub
├── dashboard/              # React + Vite SPA
├── docs/                   # ADRs, architecture, sprint plans
│   └── adr/                # Architecture Decision Records
├── infra/                  # Docker Compose, Nginx config
└── scripts/                # Dev helpers
```

## Status

**Phase:** Documentation & architecture (pre-coding)
**Sprint 1 backlog:** [docs/sprint-1-backlog.md](docs/sprint-1-backlog.md)

## Architecture

See [ARCHITECTURE.md](ARCHITECTURE.md) for C4 diagrams, data flow, and component details.

Key decisions documented as ADRs in [`docs/adr/`](docs/adr/):

- [ADR-001: Redis Streams over RabbitMQ](docs/adr/001-redis-streams-over-rabbitmq.md)
- [ADR-002: Monorepo structure](docs/adr/002-monorepo-structure.md)
- [ADR-003: Tech stack selection](docs/adr/003-tech-stack.md)
- [ADR-004: Docker Compose + Nginx deployment](docs/adr/004-deployment-strategy.md)

## Development

```bash
# Install dependencies per service
cd collector && npm install
cd alert-service && npm install
cd api-gateway && npm install
cd dashboard && npm install
cd agent && dotnet restore

# Start infra (DB + Redis)
docker compose -f infra/docker-compose.yml up -d postgres redis

# Start services individually (dev mode)
cd collector && npm run dev
cd dashboard && npm run dev
```

## Roadmap

- **Sprint 1:** Agent basics + Redis Streams + Collector + DB schema + Dashboard skeleton
- **Sprint 2:** Alert Service + Notification Service (Discord)
- **Sprint 3:** Multi-user auth (JWT), host management
- **Sprint 4:** Security hardening, docs, deployment demo

## License

MIT
