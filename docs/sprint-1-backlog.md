# Sprint 1 — Núcleo del sistema

**Objetivo:** Infraestructura base funcionando: Agent → Redis Streams → Collector → PostgreSQL → Dashboard con datos en vivo.

**Duración:** 1 semana  
**Milestone:** `v0.1.0`  

---

## Issues

### S1-01: Scaffold Docker Compose + PostgreSQL + Redis

- `infra/docker-compose.yml` con servicios: `postgres`, `redis`, `collector`, `alert-service`, `notification-service`, `api-gateway`, `dashboard`, `nginx`
- `infra/nginx/nginx.conf` con reverse proxy y static files
- Script `scripts/dev.sh` que levanta solo `postgres` + `redis` para desarrollo local
- `.env.example` con todas las variables de entorno documentadas
- Healthchecks en cada servicio

**Archivos:**
- `infra/docker-compose.yml`
- `infra/nginx/nginx.conf`
- `infra/.env.example`
- `scripts/dev.sh`

### S1-02: DB schema — migración inicial PostgreSQL

- Migración SQL con tablas: `hosts`, `metrics`, `alerts`, `notification_channels`, `users`
- Índices: `(host_id, timestamp)` unique constraint en `metrics`, índice por `host_id` + `status` en `alerts`
- TimescaleDB hypertable en `metrics` (opcional, se puede agregar post-Sprint 1)
- `scripts/init-db.sql` que corre al primer arranque

**Archivos:**
- `scripts/init-db.sql`

### S1-03: Agent — recolector de métricas (C# .NET 8)

- Proyecto .NET 8 console app en `agent/`
- Recolecta: CPU (overall %), RAM (used/total %), disk (used/total %), network I/O (bytes sent/recv), uptime
- Soporte Linux (/proc/stat, /proc/meminfo, /proc/diskstats, /proc/net/dev, /proc/uptime)
- Soporte Windows (PerformanceCounter) — stub para build, implementación real post-MVP
- Envía métricas a Redis Stream `metrics:stream` vía `StackExchange.Redis` cada 30s
- Config vía `appsettings.json` + env vars: `REDIS_CONNECTION`, `HOSTNAME`, `INTERVAL`
- Resiliencia: exponential backoff si Redis no responde, buffer en memoria (máx 10)

**Archivos:**
- `agent/Dymas.Agent/Dymas.Agent.csproj`
- `agent/Dymas.Agent/Program.cs`
- `agent/Dymas.Agent/MetricCollector.cs`
- `agent/Dymas.Agent/MetricPublisher.cs`
- `agent/Dymas.Agent/appsettings.json`
- `agent/Dymas.Agent.sln`

### S1-04: Collector — servicio Node/TS

- Proyecto TypeScript con `ioredis`, `zod`, `pg`, `pino`
- `XREADGROUP` loop en `metrics:stream` (grupo `collector`, consumer autogenerado)
- Validación con zod: `cpu`, `ram`, `disk`, `net_in`, `net_out` como floats, `hostname` string, `timestamp` ISO
- Deduplicación: `INSERT ... ON CONFLICT (host_id, timestamp) DO NOTHING`
- Batching: flush cada 50ms o 100 messages
- Healthcheck endpoint: `GET /health` → `{ "status": "ok", "streamLag": 0, "db": "connected" }`
- Tests con Vitest: validación, deduplicación, healthcheck

**Archivos:**
- `collector/package.json`
- `collector/tsconfig.json`
- `collector/src/index.ts`
- `collector/src/consumer.ts`
- `collector/src/validator.ts`
- `collector/src/writer.ts`
- `collector/src/health.ts`
- `collector/src/config.ts`
- `collector/test/validator.test.ts`
- `collector/test/writer.test.ts`
- `collector/Dockerfile`

### S1-05: API Gateway — Express + WebSocket

- Proyecto TypeScript con Express, `ws`, `pino`
- Endpoints REST:
  - `GET /api/health`
  - `GET /api/hosts` — lista hosts (mock data para Sprint 1)
  - `GET /api/hosts/:id/metrics?latest=N` — últimas N métricas
  - `GET /api/hosts/:id/alerts` — alertas del host
- WebSocket: transmite nuevas métricas a dashboards conectados
- CORS configurado para `localhost:5173` (Vite dev server)

**Archivos:**
- `api-gateway/package.json`
- `api-gateway/tsconfig.json`
- `api-gateway/src/index.ts`
- `api-gateway/src/routes/health.ts`
- `api-gateway/src/routes/hosts.ts`
- `api-gateway/src/routes/metrics.ts`
- `api-gateway/src/ws/hub.ts`
- `api-gateway/src/config.ts`
- `api-gateway/Dockerfile`

### S1-06: Dashboard — React + Vite skeleton

- Vite + React + TypeScript
- Páginas: Login (placeholder), Overview grid de hosts, Host detail (gráficos)
- Componentes: HostCard (mini-resumen), MetricChart (Recharts time-series), AlertBadge
- WebSocket connection al API Gateway para datos en vivo
- React Query para datos REST (host list, metric history)
- Zustand para estado local (selected host, theme)
- Diseño responsive (mobile-first)
- Estado vacío: "No hosts registered yet. Install the agent on a machine to get started."

**Archivos:**
- `dashboard/package.json`
- `dashboard/tsconfig.json`
- `dashboard/vite.config.ts`
- `dashboard/index.html`
- `dashboard/src/main.tsx`
- `dashboard/src/App.tsx`
- `dashboard/src/pages/Overview.tsx`
- `dashboard/src/pages/HostDetail.tsx`
- `dashboard/src/pages/Login.tsx`
- `dashboard/src/components/HostCard.tsx`
- `dashboard/src/components/MetricChart.tsx`
- `dashboard/src/components/AlertBadge.tsx`
- `dashboard/src/hooks/useMetrics.ts`
- `dashboard/src/hooks/useWebSocket.ts`
- `dashboard/src/store/app.ts`
- `dashboard/Dockerfile`

### S1-07: CI básico — GitHub Actions

- Workflow lint + type-check + test en PR
- Jobs: `collector`, `dashboard`, `api-gateway`
- Usa `actions/setup-node` + `npm ci` + `npm run check` (type-check) + `npm test`
- Agent build check (dotnet build)

**Archivos:**
- `.github/workflows/ci.yml`

---

## Definition of Done

- [ ] Todos los tests pasan (Vitest / xUnit)
- [ ] TypeScript strict mode — sin errores de tipo
- [ ] Docker compose build sin errores
- [ ] `docker compose up` → dashboard accesible en http://localhost
- [ ] Agent publica métricas a Redis → Collector las persiste en PostgreSQL
- [ ] Dashboard muestra gráficos con datos reales
- [ ] README actualizado con instrucciones de desarrollo
- [ ] ADRs creados y referenciados desde ARCHITECTURE.md

---

## Notas

- Sprint 1 no incluye alertas, notificaciones, ni autenticación — eso es Sprint 2+
- El Agent para Windows se implementa post-MVP (stub compatible con build desde día 1)
- Redis Streams consumer group se crea automáticamente en el primer `XREADGROUP`
