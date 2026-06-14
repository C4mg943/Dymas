# Dymas — Architecture

> Distributed infrastructure monitoring system.
> Agents stream metrics → Redis Streams → Collector → PostgreSQL → Dashboard (real-time WebSocket).

---

## Table of Contents

1. [Quality Attributes & Trade-offs](#1-quality-attributes--trade-offs)
2. [C4 Model](#2-c4-model)
3. [Data Flow](#3-data-flow)
4. [Redis Streams Topology](#4-redis-streams-topology)
5. [Component Breakdown](#5-component-breakdown)
6. [Data Model](#6-data-model)
7. [Deployment Architecture](#7-deployment-architecture)

---

## 1. Quality Attributes & Trade-offs

### Prioritised

| Attribute | Why | How achieved |
|-----------|-----|-------------|
| **Availability** | If collector dies, agents must keep sending and data must not be lost. | Redis Streams persist messages; agents buffer on failure; consumer groups rebalance. |
| **Scalability** | Adding 100 hosts must not require redesign. | Stateless consumers; Redis Streams partition by design; each service scales horizontally behind Docker Compose. |
| **Observability** | Need to debug why an alert didn't fire or a metric was dropped. | Structured logging (pino), healthcheck endpoints per service, Redis Streams `INFO` monitoring. |
| **Operational simplicity** | Single developer maintaining the whole system. | One message broker (Redis, reused for cache); one monorepo; Docker Compose for local dev. |

### De-prioritised

| Attribute | Why not |
|-----------|---------|
| **Low latency (< 1s)** | 30s polling interval means sub-second delivery is irrelevant. |
| **Multi-region HA** | Over-engineering for a personal/portfolio project. PostgreSQL single-node is fine. |
| **Exactly-once delivery** | Idempotency key (`hostname + timestamp`) makes at-least-once equivalent to exactly-once for our use case. |

### Architecture style: Event-driven microservices

Why not a monolith?

| Concern | Microservices (current) | Monolith alternative |
|---------|------------------------|---------------------|
| Failure isolation | Collector crash doesn't block alerts | One crash kills all |
| Independent scaling | Scale collector separately from notifier | Must scale entire app |
| Tech diversity | C# agent for low-level OS access; Node/TS for IO-heavy services | Single language constraint |

**Trade-off accepted:** Higher operational complexity (N services to run, monitor, connect). Mitigated by Docker Compose and monorepo tooling.

---

## 2. C4 Model

### Level 1 — System Context

```mermaid
C4Context
  title System Context diagram — Dymas

  Person(admin, "System Administrator", "Monitors infra, configures alerts, manages hosts")
  Person(dev, "Developer", "Deploys agents, maintains the platform")
  
  System_Boundary(dymas, "Dymas") {
    System(dashboard, "Dashboard", "React SPA — real-time metrics & alerts")
    System(backend, "Backend Services", "Collector, Alert Service, Notification Service")
    System(agent, "Dymas Agent", "C# .NET 8 — collects system metrics every 30s")
  }

  System_Ext(discord, "Discord", "Webhook notifications")
  System_Ext(telegram, "Telegram", "Bot API notifications")
  System_Ext(os, "Operating System", "CPU, RAM, Disk, Network stats")

  Rel(agent, os, "Reads metrics from")
  Rel(admin, dashboard, "Views dashboards & alerts in")
  Rel(dev, dashboard, "Manages hosts & configures via")
  Rel(backend, discord, "Sends alert notifications to")
  Rel(backend, telegram, "Sends alert notifications to")
  UpdateLayout()
```

### Level 2 — Containers

```mermaid
C4Container
  title Container diagram — Dymas

  Person(admin, "Admin")

  Container(spa, "Dashboard", "React + Vite + Recharts", "Real-time charts, host list, alert management")
  Container(api, "API Gateway", "Node.js + Express + TypeScript", "REST endpoints + WebSocket for live updates")
  
  Container(collector, "Collector", "Node.js + TypeScript", "Consumes metrics from Redis Streams, validates, persists to PostgreSQL")
  Container(alert_svc, "Alert Service", "Node.js + TypeScript", "Evaluates alert rules, publishes alert events")
  Container(notif_svc, "Notification Service", "Node.js + TypeScript", "Consumes alert events, sends Discord/Telegram messages")
  
  ContainerDb(redis, "Redis", "Redis Stack 7.x", "Streams: metrics & alerts. Cache: dashboard sessions.")
  ContainerDb(postgres, "PostgreSQL", "PostgreSQL 16 + TimescaleDB extension", "Hosts, metrics (time-series), alerts, users, channels")
  
  Container(agent_win, "Agent (Windows)", "C# .NET 8 Console App", "Windows Service — collects perf counters")
  Container(agent_linux, "Agent (Linux)", "C# .NET 8 Console App", "systemd service — reads /proc & /sys")
  
  System_Ext(discord, "Discord")
  System_Ext(telegram, "Telegram")

  Rel(admin, spa, "Uses", "HTTPS")
  Rel(spa, api, "REST + WebSocket", "HTTP / WSS")
  
  Rel(agent_win, redis, "XADD metrics:stream", "Redis RESP")
  Rel(agent_linux, redis, "XADD metrics:stream", "Redis RESP")
  
  Rel(redis, collector, "XREADGROUP metrics:stream", "Consumer group")
  Rel(collector, postgres, "INSERT metrics", "SQL/TCP")
  
  Rel(alert_svc, postgres, "SELECT metrics, INSERT alerts", "SQL/TCP")
  Rel(alert_svc, redis, "XADD alerts:stream", "Redis RESP")
  
  Rel(redis, notif_svc, "XREADGROUP alerts:stream", "Consumer group")
  Rel(notif_svc, discord, "POST webhook", "HTTPS")
  Rel(notif_svc, telegram, "sendMessage", "HTTPS")

  UpdateLayout()
```

### Level 3 — Component (Collector internals)

```mermaid
C4Component
  title Component diagram — Collector Service

  ContainerDb(redis, "Redis Streams")
  ContainerDb(postgres, "PostgreSQL")
  
  System_Boundary(collector_b, "Collector") {
    Component(consumer, "Stream Consumer", "ioredis", "XREADGROUP loop, ack messages")
    Component(validator, "Schema Validator", "zod", "Validate & sanitise incoming metric payloads")
    Component(deduper, "Deduplication", "SQL", "Idempotency check on hostname + timestamp")
    Component(writer, "Metric Writer", "node-postgres", "Batch INSERT to metrics table")
    Component(health, "Healthcheck", "Express", "GET /health for Docker orchestration")
  }

  Rel(redis, consumer, "Poll stream")
  Rel(consumer, validator, "Raw message")
  Rel(validator, deduper, "Validated payload")
  Rel(deduper, writer, "Deduplicated batch")
  Rel(writer, postgres, "INSERT metrics")
```

---

## 3. Data Flow

```
┌──────────┐   XADD (every 30s)   ┌──────────────┐
│  Agent    │ ──────────────────▶  │              │
│ (C# .NET) │                     │   Redis       │
└──────────┘                     │   Streams     │
                                  │              │
┌──────────┐   XADD (every 30s)   │ metrics:stream│
│  Agent N   │ ──────────────────▶ │ alerts:stream │
└──────────┘                     └──────┬───────┘
                                        │
                           XREADGROUP (consumer group)
                                        │
                                        ▼
                               ┌────────────────┐
                               │   Collector     │
                               │  (Node/TS)      │
                               └───────┬────────┘
                                       │ INSERT
                                       ▼
                               ┌────────────────┐
                               │  PostgreSQL     │
                               │  (TimescaleDB)  │
                               └───────┬────────┘
                                       │
                          ┌────────────┼────────────┐
                          ▼            ▼            ▼
                  ┌────────────┐ ┌──────────┐ ┌──────────────┐
                  │  Alert      │ │ Dashboard│ │  API Gateway  │
                  │  Service    │ │ (React)  │ │  (Express)    │
                  └─────┬──────┘ └──────────┘ └──────┬───────┘
                        │ XADD alerts:stream          │ WebSocket
                        ▼                             │
                  ┌──────────────┐                    │
                  │ Notification │ ◄──────────────────┘
                  │ Service      │
                  └──────┬───────┘
                         │
               ┌─────────┴─────────┐
               ▼                   ▼
          ┌─────────┐       ┌──────────┐
          │ Discord  │       │ Telegram │
          └──────────┘       └──────────┘
```

### Stream lifecycle

1. **Agent** calls `XADD metrics:stream * cpu 45 ram 70 disk 54 hostname pc-01`
2. **Collector** calls `XREADGROUP GROUP collector consumer-1 COUNT 10 BLOCK 5000 STREAMS metrics:stream >`
3. Collector validates with **zod**, deduplicates via `ON CONFLICT DO NOTHING`, writes to PostgreSQL
4. Collector calls `XACK metrics:stream collector-group msg-id`
5. **Alert Service** queries recent metrics, evaluates rules, on match → `XADD alerts:stream * ...`
6. **Notification Service** reads `alerts:stream` → sends webhook

---

## 4. Redis Streams Topology

### Streams

| Stream key | Source | Consumers | Retention | Purpose |
|------------|--------|-----------|-----------|---------|
| `metrics:stream` | Agents | Collector | 24h or 1M messages | Raw metric ingestion |
| `alerts:stream` | Alert Service | Notification Service | 7 days or 100K messages | Alert event propagation |

### Consumer groups

| Stream | Group | Consumers | Delivery |
|--------|-------|-----------|----------|
| `metrics:stream` | `collector` | 1+ (round-robin) | At-least-once + idempotency |
| `alerts:stream` | `notifier` | 1+ (round-robin) | At-least-once + idempotency |

### Why Redis Streams over RabbitMQ

See [ADR-001](docs/adr/001-redis-streams-over-rabbitmq.md).

### Why not Kafka

| Factor | Redis Streams | Kafka |
|--------|--------------|-------|
| Operational complexity | Single Redis process | Needs Zookeeper/KRaft, multiple brokers |
| Message volume | ~30s per host, < 1K msg/s | Designed for 100K+ msg/s |
| Dev environment | Already needed for sessions/cache | Adds significant weight |
| Portfolio relevance | Shows practical event-driven pattern | Enterprise-only scale |

---

## 5. Component Breakdown

### 5.1 Agent (C# .NET 8)

- **OS support:** Windows (Performance Counters) + Linux (/proc, /sys)
- **Collection interval:** 30 seconds (configurable)
- **Metrics:** CPU %, RAM %, disk %, network I/O, uptime
- **Transport:** `StackExchange.Redis` — `XADD` to `metrics:stream`
- **Resilience:** Exponential backoff on Redis connection loss; buffer up to 10 failed writes in memory
- **Deployment:** Windows Service / systemd unit

### 5.2 Collector (Node.js + TypeScript)

- **Stream consumer:** `ioredis` `XREADGROUP` loop
- **Validation:** `zod` schemas — reject malformed messages
- **Deduplication:** `INSERT ... ON CONFLICT (hostname, timestamp) DO NOTHING`
- **Batching:** Flush every 50ms or 100 messages, whichever comes first
- **Health:** `GET /health` — returns stream lag + DB connectivity

### 5.3 Alert Service (Node.js + TypeScript)

- **Rule evaluation:** Every 60s (configurable), query metrics from PostgreSQL
- **Built-in rules:** CPU > 90%, RAM > 95%, disk > 95%, host silent > 5 min
- **Alert lifecycle:** `open` → `acknowledged` → `resolved`. Auto-resolve when metric returns to normal.
- **Debounce:** Same alert type within 30 min for same host → skip duplicate
- **Output:** Writes to `alerts` table + `XADD` to `alerts:stream`

### 5.4 Notification Service (Node.js + TypeScript)

- **Stream consumer:** `ioredis` `XREADGROUP` on `alerts:stream`
- **Channels:** Discord (webhook), Telegram (bot API)
- **Template:** Markdown-formatted alert messages
- **Rate limit:** Max 5 notifications per channel per minute

### 5.5 Dashboard (React + Vite + TypeScript)

- **Real-time:** WebSocket connection to API Gateway
- **Charts:** Recharts for CPU/RAM/disk time-series
- **Pages:** Login, Overview grid, Host detail, Alert history, Settings
- **State:** React Query for server state, Zustand for client state
- **Responsive:** Mobile-friendly layout (admins check on phone)

### 5.6 API Gateway (Node.js + Express + TypeScript)

- **REST endpoints:** CRUD for hosts, alerts, users, notification channels
- **WebSocket:** `ws` library — broadcasts new metrics and alerts to connected dashboards
- **Auth:** JWT (Phase 3). For Phase 1, static API key.
- **Rate limiting:** express-rate-limit

---

## 6. Data Model

```mermaid
erDiagram
    users ||--o{ hosts : owns
    users ||--o{ notification_channels : configures
    hosts ||--o{ metrics : produces
    hosts ||--o{ alerts : triggers

    users {
        uuid id PK
        varchar email UK
        varchar password_hash
        varchar display_name
        timestamptz created_at
    }

    hosts {
        uuid id PK
        uuid owner_id FK
        varchar hostname UK
        varchar api_key
        varchar os
        varchar status "online | offline | unknown"
        timestamptz last_seen
        timestamptz created_at
    }

    metrics {
        uuid id PK
        uuid host_id FK
        float cpu
        float ram
        float disk
        float net_in
        float net_out
        timestamptz timestamp "UK with host_id"
    }

    alerts {
        uuid id PK
        uuid host_id FK
        varchar type "cpu | ram | disk | host_down"
        float threshold
        float current_value
        varchar status "open | acknowledged | resolved"
        timestamptz triggered_at
        timestamptz resolved_at
    }

    notification_channels {
        uuid id PK
        uuid owner_id FK
        varchar channel_type "discord | telegram"
        varchar config "webhook URL or bot token + chat ID"
        boolean enabled
        timestamptz created_at
    }
```

### Idempotency key

`metrics` uses a unique constraint on `(host_id, timestamp)` so that duplicate stream deliveries are safe:

```sql
INSERT INTO metrics (host_id, cpu, ram, disk, net_in, net_out, timestamp)
VALUES ($1, $2, $3, $4, $5, $6, $7)
ON CONFLICT (host_id, timestamp) DO NOTHING;
```

---

## 7. Deployment Architecture

### Local development

```yaml
# docker-compose.yml services
services:
  postgres:
  redis:
  collector:
  alert-service:
  notification-service:
  api-gateway:
  dashboard:
  nginx:   # reverse proxy + dev TLS
```

### Production (VPS)

```
Internet → Nginx (TLS) → API Gateway (REST+WS)
                      → Dashboard (static files)

Backend services communicate via Docker internal network.
Redis and PostgreSQL are not exposed externally.
```

### CI/CD (GitHub Actions)

| Trigger | Workflow |
|---------|----------|
| PR to `main` | Lint + type-check + test all services |
| Push to `main` | Same + build Docker images |
| Tag `v*.*.*` | Build + push to GHCR + deploy to VPS (via SSH) |

---

## Architecture decisions

All significant decisions are recorded in [docs/adr/](docs/adr/):

| ADR | Title |
|-----|-------|
| 001 | [Redis Streams over RabbitMQ](docs/adr/001-redis-streams-over-rabbitmq.md) |
| 002 | [Monorepo with Docker Compose](docs/adr/002-monorepo-structure.md) |
| 003 | [Tech stack selection](docs/adr/003-tech-stack.md) |
| 004 | [Docker Compose + Nginx deployment](docs/adr/004-deployment-strategy.md) |

---

> **Next:** [Sprint 1 backlog](docs/sprint-1-backlog.md) — Agent basics, Redis integration, Collector MVP, Database schema, Dashboard skeleton.
