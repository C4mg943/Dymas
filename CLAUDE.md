# CLAUDE.md — Dymas

## Project
Dymas — distributed infrastructure monitoring system.

## Architecture
Event-driven microservices. Agents → Redis Streams → Collector → PostgreSQL → API Gateway (WebSocket) → Dashboard (React).

## Stack
- **Agent**: C# .NET 8 (StackExchange.Redis, System.Diagnostics)
- **Backend services**: Node.js + TypeScript (ioredis, zod, express, pg, pino, ws)
- **Dashboard**: React + Vite + TypeScript (recharts, zustand, @tanstack/react-query)
- **Database**: PostgreSQL 16 + TimescaleDB
- **Messaging**: Redis Streams (metrics:stream, alerts:stream)
- **Infra**: Docker Compose, Nginx

## Code conventions
- TypeScript strict mode in all Node services
- Zod schemas for all runtime validation
- Pino for structured logging (JSON)
- Conventional commits (`feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `chore:`)
- Tests with Vitest (Node) / xUnit (C#)
- One component per PR, PR to `main` with review

## Key files
- `ARCHITECTURE.md` — C4 diagrams, data flow, component specs
- `docs/adr/*.md` — Architecture Decision Records
- `docs/sprint-1-backlog.md` — Current sprint tasks

## Project structure
```
agent/           C# .NET 8
collector/       Node/TS
alert-service/   Node/TS
notification-service/ Node/TS
api-gateway/     Node/TS Express
dashboard/       React/Vite/TS
docs/            ADRs + documentation
infra/           Docker Compose + Nginx
scripts/         Dev helpers
```

## Development workflow
1. `docs/sprint-1-backlog.md` has current sprint tasks
2. Work on `feature/*` branches
3. PR to `main`
4. CI runs on PR (lint + type-check + tests)
5. Tagged releases follow semver

## Commands
- `npm run dev` — start a service in dev mode (hot reload)
- `npm run build` — compile TypeScript
- `npm test` — run tests (Vitest)
- `dotnet build` — build agent
- `dotnet test` — run agent tests
- `docker compose -f infra/docker-compose.yml up -d` — start infra
