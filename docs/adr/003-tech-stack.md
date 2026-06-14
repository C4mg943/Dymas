# ADR-003: Tech Stack Selection

**Status:** Accepted  
**Date:** 2026-06-14  
**Deciders:** Project owner  

---

## Context

Each component of Dymas needs a technology choice that balances developer productivity, runtime performance, ecosystem maturity, and portfolio relevance.

## Decisions

### Agent: C# .NET 8

**Why:**
- First-class OS metric collection: `System.Diagnostics` counters (Windows) and `/proc` parsing (Linux)
- Can run as Windows Service and Linux systemd daemon without extra tooling
- Native AOT compilation for small binary size (~10 MB self-contained)
- Strong portfolio signal in Latin American job market where .NET/C# is widely used in enterprise

**Alternatives rejected:**
- **Node.js/TypeScript** — Weaker OS-level metric access; `os` module is higher-level and misses per-core CPU metrics
- **Rust** — Excellent but steeper learning curve; project owner chose C# for portfolio alignment
- **Python** — Higher memory footprint per agent; harder to deploy as a system service

### Backend services: Node.js + TypeScript

**Why:**
- Excellent for I/O-bound workloads (stream consumers, web servers)
- TypeScript adds type safety without compilation complexity
- Rich ecosystem: `ioredis`, `zod`, `pino`, `express`, `ws`
- Fast iteration for a solo developer

**Alternatives rejected:**
- **C#** — Would work but means all backend is .NET; less diverse portfolio
- **Go** — Good fit but fewer devs in LatAm market compared to Node/TS

### Dashboard: React + Vite + TypeScript

**Why:**
- Most widely-used frontend framework in Latin American job market
- Vite for fast dev server and optimized builds
- Recharts for real-time charting (lightweight, React-native)
- Zustand for client state (simpler than Redux for this scale)
- React Query for server state (pairs naturally with REST + WebSocket)

**Alternatives rejected:**
- **Vue** — Also strong, but React has wider adoption for portfolio appeal
- **Svelte** — Less common in job market
- **Next.js** — Overkill for a dashboard SPA; no SSR benefit

### Database: PostgreSQL 16

**Why:**
- Time-series metrics fit perfectly with TimescaleDB hypertables extension
- JSONB support for flexible metric metadata
- Mature, reliable, well-understood by the project owner
- Standard in the industry

**Alternatives rejected:**
- **MySQL** — Weaker time-series support, less attractive for portfolio
- **SQLite** — Cannot handle concurrent writes from collector + dashboard
- **InfluxDB** — Specialised TSDB but one more service to maintain; TimescaleDB gives the same within PostgreSQL

### Message broker: Redis Streams

See [ADR-001](./001-redis-streams-over-rabbitmq.md).

### Infrastructure: Docker Compose + Nginx

See [ADR-004](./004-deployment-strategy.md).

## Summary

| Component | Technology | Key libraries |
|-----------|-----------|--------------|
| Agent | C# .NET 8 | `StackExchange.Redis`, `System.Diagnostics` |
| Collector | Node/TS | `ioredis`, `zod`, `pg` |
| Alert Service | Node/TS | `pg`, `ioredis` |
| Notification Service | Node/TS | `ioredis`, `undici` |
| API Gateway | Node/TS | `express`, `ws`, `jsonwebtoken` |
| Dashboard | React/TS/Vite | `recharts`, `zustand`, `@tanstack/react-query` |
| Database | PostgreSQL 16 + TimescaleDB | — |
| Message broker | Redis Streams | `StackExchange.Redis`, `ioredis` |
| Reverse proxy | Nginx | — |
| Container orchestration | Docker Compose | — |
| CI/CD | GitHub Actions | — |

## Consequences

- The project spans three language ecosystems (C#, Node/TS, React) — maintainer must context-switch.
- Docker images must be built for both .NET (multi-stage) and Node (alpine-based).
- Shared TypeScript types between Node services should be extracted into a workspace package after the first consumer is built.
