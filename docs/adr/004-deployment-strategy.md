# ADR-004: Docker Compose + Nginx Deployment

**Status:** Accepted  
**Date:** 2026-06-14  
**Deciders:** Project owner  

---

## Context

Dymas has multiple services that need to run on a single VPS. The deployment strategy must be simple enough for a solo developer to manage but demonstrate production-grade practices.

## Options considered

| Factor | Docker Compose (on VPS) | Kubernetes | Bare metal (systemd per service) |
|--------|------------------------|------------|----------------------------------|
| Setup effort | 1 hour | 1-2 days | 2-4 hours |
| Learning curve | Low | High | Medium |
| Portfolio signal | Shows containerised deployment | Shows K8s (strong signal) | Shows sysadmin skills |
| Resource overhead | Low (Docker engine only) | High (kubelet + etcd + control plane) | None |
| Scaling | Single node | Multi-node | Manual |

## Decision

**Docker Compose** for both local development and production (single VPS), fronted by **Nginx** as reverse proxy with Let's Encrypt TLS.

## Rationale

1. **Same config for dev and prod** — The same `docker-compose.yml` works locally and on the VPS. Only environment variables differ.
2. **Nginx as edge** — Handles TLS termination, static file serving (dashboard), rate limiting, and reverse proxy to the API Gateway. Standard, battle-tested.
3. **No orchestration overhead** — For a single-node deployment, K8s adds complexity without benefit. The project owner's time is better spent on the application itself.
4. **Portfolio-adequate** — Docker Compose + Nginx + CI/CD demonstrates containerisation, reverse proxy, and automated deployment. Enough for a senior dev interview.

## Deployment architecture

```
VPS (single node)
┌─────────────────────────────────────┐
│  Docker Compose                     │
│  ┌────────────┐  ┌───────────────┐  │
│  │ Nginx       │  │ API Gateway   │  │
│  │ :443 (TLS)  │──│ :3000         │  │
│  │ :80 → 443   │  └───────────────┘  │
│  └────────────┘  ┌───────────────┐  │
│                  │ Dashboard      │  │
│                  │ (static files) │  │
│                  └───────────────┘  │
│  ┌──────────┐  ┌───────────────┐   │
│  │ Redis     │  │ PostgreSQL    │   │
│  │ :6379     │  │ :5432         │   │
│  └──────────┘  └───────────────┘   │
│  ┌──────────┐  ┌────────────────┐  │
│  │ Collector │  │ Alert Service  │  │
│  └──────────┘  └────────────────┘  │
│  ┌──────────────────┐              │
│  │ Notification Svc │              │
│  └──────────────────┘              │
└─────────────────────────────────────┘
```

## Consequences

- Must monitor disk usage on the VPS — Docker logs + PostgreSQL + Redis persistence can fill a small disk.
- `docker-compose up -d` is the deploy command — for CI/CD, SSH into VPS and pull + restart.
- No zero-downtime deploys (single node, Docker Compose restarts services in sequence). Acceptable for a portfolio project.
- Secrets managed via `.env` file on the VPS, never committed to git.
