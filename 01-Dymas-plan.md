# Dymas — Sistema Distribuido de Monitoreo de Infraestructura

## 1. Idea / Concepto

Dymas es una plataforma de monitoreo en tiempo real para servidores y equipos personales.
Un **agente** instalado en cada máquina recolecta métricas del sistema (CPU, RAM, disco, red, uptime)
y las envía a un **backend central** mediante mensajería asíncrona. El backend persiste los datos,
evalúa reglas de alerta, y expone un **dashboard web** en tiempo real. Cuando se dispara una alerta
(host caído, disco lleno, CPU saturada), se notifica automáticamente por Discord/Telegram.

**Caso de uso real:** monitorear tu propia VPS, tu PC, y/o equipos de terceros (familiares, pequeños
negocios) desde un solo panel, sin pagar licencias de herramientas comerciales (Datadog, PRTG, etc.).

---

## 2. Arquitectura

```
┌─────────────┐     ┌─────────────┐
│  Agent (Win)│     │ Agent (Linux)│   ... N agentes
└──────┬──────┘     └──────┬──────┘
       │   métricas cada 30s (AMQP)
       ▼
┌─────────────────────────────┐
│         RabbitMQ             │
│  exchange: metrics.exchange  │
└──────────────┬───────────────┘
                │
       ┌────────┴─────────┐
       ▼                   ▼
┌─────────────┐   ┌──────────────────┐
│  Collector   │   │   Alert Service   │
│ (Node/TS)    │   │   (Node/TS)       │
└──────┬───────┘   └──────┬────────────┘
       │                   │
       ▼                   ▼
┌─────────────────┐  ┌──────────────────────┐
│   PostgreSQL     │  │ Notification Service  │
│ hosts / metrics  │  │ (Discord / Telegram)  │
│ alerts / users   │  └──────────────────────┘
└────────┬─────────┘
         │ WebSocket / REST
         ▼
┌─────────────────────┐
│   Dashboard (React)  │
└──────────────────────┘
```

Todo corre detrás de **Nginx** como reverse proxy con TLS (Let's Encrypt) y se orquesta con
**Docker Compose**.

---

## 3. Stack tecnológico

| Componente            | Tecnología                                  |
|-----------------------|----------------------------------------------|
| Agent                  | C# .NET 8, `System.Diagnostics`, `RabbitMQ.Client` |
| Collector / Alert Svc  | Node.js + TypeScript, `amqplib`, Express     |
| Base de datos          | PostgreSQL (+ opcional TimescaleDB)          |
| Mensajería             | RabbitMQ                                     |
| Notificaciones         | Discord Webhooks / Telegram Bot API          |
| Dashboard              | React + TypeScript + Vite, WebSockets, Recharts |
| Infraestructura        | Docker, Docker Compose, Nginx                |
| Testing                | Vitest (Node), xUnit (C#)                    |

---

## 4. Flujo de funcionamiento

1. El **Agent** corre como servicio (Windows Service / systemd) en cada host monitoreado.
2. Cada 30s recolecta métricas y publica un mensaje JSON a RabbitMQ:
   ```json
   { "hostname": "PC-01", "cpu": 37, "ram": 68, "disk": 54, "timestamp": "2026-06-12T20:00:00Z" }
   ```
3. **Collector** consume el mensaje, valida el esquema, descarta duplicados (idempotencia por
   `hostname + timestamp`), y guarda en `metrics`.
4. **Alert Service** evalúa reglas (CPU > 90%, RAM > 95%, disco > 95%, host sin reportar > 5 min).
   Si se cumple, inserta en `alerts` y publica `MetricAlertCreated`.
5. **Notification Service** consume `MetricAlertCreated` y envía mensaje a Discord/Telegram.
6. **Dashboard** se conecta vía WebSocket al backend y muestra métricas en vivo, historial y alertas.

---

## 5. Modelo de datos (resumen)

- `users` — autenticación, multi-tenant (cada usuario ve solo sus hosts).
- `hosts` — id, nombre, api_key, owner_id, estado.
- `metrics` — host_id, cpu, ram, disk, net, timestamp (serie temporal).
- `alerts` — host_id, tipo, valor, estado (abierta/resuelta), timestamp.
- `notification_channels` — owner_id, tipo (discord/telegram), webhook/token.

---

## 6. Pasos a seguir (plan de trabajo formal)

### 6.1 Metodología de desarrollo

Para un proyecto solo, con fases incrementales y entregables demostrables, **XP (Extreme
Programming) adaptado** o un **Scrum personal con sprints de 1 semana** funciona mejor que RUP.
RUP está pensado para equipos grandes con fases formales muy pesadas (documentación extensa,
roles separados de analista/arquitecto/desarrollador) — sería sobre-ingeniería para un proyecto
individual y ralentizaría tu progreso sin aportar valor al portafolio.

**Recomendación:** Scrum-lite / Kanban personal.
- Backlog inicial con las 4 fases ya definidas (núcleo, alertas, multiusuario, seguridad).
- Tablero Kanban (GitHub Projects) con columnas: Backlog / En progreso / Revisión / Hecho.
- Sprints semanales con un objetivo claro y demostrable al final de cada uno.
- Prácticas de XP que sí aportan aquí: integración continua (CI con GitHub Actions),
  desarrollo guiado por pruebas en los servicios críticos (idempotencia, reglas de alerta),
  refactorización constante, diseño simple primero (YAGNI).

### 6.2 Selección de arquitectura

1. Define los **atributos de calidad** prioritarios: disponibilidad (el sistema debe seguir
   funcionando si un servicio se cae), escalabilidad (poder agregar hosts sin rediseñar),
   observabilidad (poder depurar fallos).
2. Justifica por escrito (documento `ARCHITECTURE.md`) por qué arquitectura de microservicios +
   eventos cumple esos atributos mejor que un monolito, citando los trade-offs (complejidad
   operativa vs. desacoplamiento).
3. Dibuja diagramas C4 (Contexto, Contenedores, Componentes) — herramienta sugerida: Mermaid o
   draw.io, exportados como imágenes dentro del repo.
4. Documenta **decisiones de arquitectura (ADRs)** — un archivo corto por decisión importante
   (ej. `docs/adr/001-uso-de-rabbitmq.md`), explicando contexto, alternativas consideradas, y
   decisión final. Esto es exactamente lo que se hace en empresas serias y demuestra criterio.

### 6.3 Selección de herramientas/instrumentos

1. Lista de candidatos por componente (ej. para mensajería: RabbitMQ vs Kafka vs Redis Streams).
2. Tabla comparativa con criterios: curva de aprendizaje, costo, comunidad, adecuación al caso
   de uso (volumen de mensajes esperado, garantías de entrega).
3. Justificación final por escrito en `ARCHITECTURE.md` o `docs/decisiones-tecnologicas.md`.
4. Validación con un *spike* (prueba de concepto pequeña, 1-2 días) antes de comprometerte —
   ej. levantar RabbitMQ en Docker y publicar/consumir un mensaje de prueba.

### 6.4 Aspectos legales y de licenciamiento

1. **Licencia del repositorio**: elige una licencia open source (MIT recomendada — permisiva,
   simple, ampliamente entendida por reclutadores). Agrega `LICENSE` en la raíz.
2. **Aviso de privacidad/uso de datos**: si vas a monitorear equipos de terceros (familiares,
   amigos), documenta en el README qué datos se recolectan (solo métricas de sistema, nunca
   contenido de archivos) y obtén consentimiento explícito antes de instalar el agente en
   equipos que no son tuyos.
3. **Manejo de credenciales**: nunca subir API keys, tokens de Discord/Telegram, ni cadenas de
   conexión a la base de datos al repositorio. Usar `.env` + `.gitignore`, y documentar un
   `.env.example`.
4. **Atribución de dependencias**: si usas librerías con licencias copyleft (GPL), documentarlo;
   para este stack (MIT/Apache en su mayoría) no debería haber conflicto.

### 6.5 Control de versiones — flujo formal

1. Repositorio en GitHub, estructura de monorepo (`/agent`, `/collector`, `/alert-service`,
   `/notification-service`, `/dashboard`, `/docs`, `/infra` para docker-compose).
2. **Convención de commits**: Conventional Commits (`feat:`, `fix:`, `docs:`, `refactor:`,
   `test:`, `chore:`) — facilita generar changelog automático y muestra disciplina.
3. **Estrategia de ramas (GitHub Flow simplificado)**:
   - `main` siempre desplegable.
   - Una rama por feature: `feature/agent-cpu-metrics`, `feature/alert-rules`, etc.
   - Pull Request hacia `main` aunque trabajes solo — esto te permite documentar el cambio,
     revisar el diff antes de mergear, y simula el flujo de equipo real.
4. **Tags y releases**: usar versionado semántico (`v0.1.0`, `v0.2.0`...) marcando cada fase
   completada como un release en GitHub, con notas de qué se agregó.
5. **CI básico**: GitHub Actions que corra linter + tests en cada PR — demuestra prácticas de
   integración continua sin necesidad de infraestructura adicional.

### 6.6 Roadmap de fases (referencia)

1. **Fase 1 (núcleo)**: Agent + RabbitMQ + Collector + PostgreSQL + Dashboard básico con datos en vivo.
2. **Fase 2 (alertas)**: Alert Service + Notification Service (Discord).
3. **Fase 3 (multiusuario)**: Auth JWT, multi-tenant, gestión de hosts por usuario.
4. **Fase 4 (pulido y seguridad)**: reglas de seguridad básicas, documentación final, demo.

---

## 7. Entregables finales para el portafolio

- Repositorio público en GitHub con README completo (arquitectura, instalación, demo).
- Diagramas C4 + ADRs en `/docs`.
- Sistema desplegado y operando en una VPS real (link al dashboard, aunque sea con acceso demo).
- Video corto (2-3 min) mostrando el flujo completo, incluyendo una alerta disparándose en vivo.
