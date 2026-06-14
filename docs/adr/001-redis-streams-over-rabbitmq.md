# ADR-001: Redis Streams over RabbitMQ

**Status:** Accepted  
**Date:** 2026-06-14  
**Deciders:** Project owner  

---

## Context

Dymas needs a message broker to decouple metric producers (Agents) from consumers (Collector, Alert Service, Notification Service). The original plan specified RabbitMQ, but the project owner chose to re-evaluate before writing code.

**Requirements:**
- At-least-once delivery with idempotent consumers
- Consumer groups for horizontal scaling
- Message retention (if consumer is down, messages aren't lost)
- Low operational complexity for a single-developer project
- Good client library support for both C# (.NET agent) and Node.js (backend services)

## Options considered

| Factor | Redis Streams | RabbitMQ | Kafka |
|--------|--------------|----------|-------|
| Operational complexity | Single process | Requires Erlang VM + RabbitMQ server + management plugin | Requires Zookeeper or KRaft + multiple brokers |
| Resource usage | ~50 MB RAM idle | ~150 MB RAM idle | ~500 MB+ RAM idle |
| Client libraries | StackExchange.Redis (C#), ioredis (Node) — mature | RabbitMQ.Client (C#), amqplib (Node) — mature | Confluent.Kafka (C#), kafkajs (Node) — mature |
| Stream retention | Configurable (time or length) | Message TTL + queues | Configurable (time or size) |
| Consumer groups | Native `XREADGROUP` | Native consumer groups via AMQP | Native consumer groups |
| Cache reuse | Redis already useful for session cache, rate limiting | Not needed for anything else | Not needed for anything else |
| Portfolio relevance | Shows Redis Streams (less common but growing) | Shows RabbitMQ (ubiquitous) | Shows Kafka (enterprise standard) |

## Decision

**Use Redis Streams** instead of RabbitMQ.

## Rationale

1. **One fewer service** — Redis will serve double duty: message broker + session cache / rate limiter for the dashboard. RabbitMQ would be a single-purpose service.
2. **Lower resource footprint** — ~50 MB vs ~150 MB for RabbitMQ matters on a small VPS running 6+ containers.
3. **Adequate for volume** — At 1 agent per host sending every 30s, even 100 hosts produce only ~3.3 msg/s. Redis Streams handles this trivially.
4. **Good DX** — `ioredis` API for `XADD`/`XREADGROUP` is clean and well-documented. `StackExchange.Redis` supports streams since v2.6.
5. **Portfolio signal** — Demonstrates Redis Streams and consumer group patterns, which is a relevant distributed-systems concept.

## Consequences

- No AMQP dead-letter exchange — implement failure handling manually (re-queue after N retries or archive to a dead-letter stream).
- Stream-based consumption instead of push-based — requires polling loop (`XREADGROUP BLOCK`).
- Redis persistence must be configured (AOF + RDB) to avoid data loss on restart.
- Cannot use RabbitMQ management UI for monitoring — use `XLEN`, `XPENDING`, and `XINFO` commands instead.

## Alternatives revisited

Kafka was rejected for the same reasons as in ARCHITECTURE.md: it's overkill for < 1K msg/s and adds significant operational weight.
