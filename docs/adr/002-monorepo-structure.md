# ADR-002: Monorepo with Docker Compose

**Status:** Accepted  
**Date:** 2026-06-14  
**Deciders:** Project owner  

---

## Context

Dymas has 6 deployable components (Agent, Collector, Alert Service, Notification Service, API Gateway, Dashboard) plus infrastructure config. The project owner needs an organisational structure that supports local development, CI, and production deployment.

## Options considered

| Factor | Monorepo | Polyrepo |
|--------|----------|----------|
| Cross-service changes | Single PR for coordinated changes across collector + alert service | Multi-repo coordination, multiple PRs |
| Shared config (TS types, ESLint) | One version, no cross-repo sync | Duplicated or published as npm packages |
| CI complexity | One pipeline, all services built together | N pipelines, must orchestrate |
| Learning value | Shows monorepo discipline (common in larger orgs) | Shows polyrepo discipline (also common) |
| Operational overhead | Single `docker-compose.yml` for everything | Must compose across repos |

## Decision

**Monorepo** with the following structure:

```
/
├── agent/                  # C# .NET 8
├── collector/              # Node.js + TypeScript
├── alert-service/          # Node.js + TypeScript
├── notification-service/   # Node.js + TypeScript
├── api-gateway/            # Node.js + TypeScript
├── dashboard/              # React + Vite
├── docs/                   # ADRs, diagrams, sprint plans
├── infra/                  # Docker Compose, Nginx config
├── scripts/                # Dev helper scripts
└── .github/workflows/      # CI configuration
```

## Rationale

1. **Faster iteration** — Coordinated changes across services land in one commit. No "update collector to handle new metric field → update dashboard → update API types across repos" dance.
2. **Single source of truth** — One `docker-compose.yml`, one CI pipeline, one `package.json` root for shared dev tooling.
3. **Portfolio presentation** — A single repo is easier to showcase and evaluate than a GitHub org with 6 repos.

## Consequences

- Root `.dockerignore` and build context need care to avoid sending all services to every Docker build.
- Agent (C#) has separate build tooling (dotnet CLI) from the rest (npm) — CI must handle both.
- Shared TypeScript types between Node services published via internal workspace packages.
