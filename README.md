<div align="center">

# AREA
### Epitech — Full-Stack Development | Year 3

![Language](https://img.shields.io/badge/language-TypeScript-blue?style=for-the-badge)
![Year](https://img.shields.io/badge/year-2025-lightgrey?style=for-the-badge)
![Grade](https://img.shields.io/badge/grade-10%2F10_tests-brightgreen?style=for-the-badge)

</div>

Automation platform in the style of IFTTT or Zapier. Users connect external service accounts, define triggers and reactions, and the platform executes workflows automatically. The backend runs on NestJS with Temporal for durable workflow orchestration; clients are a React web app and a React Native mobile app.

## How it works

```
backend/
  src/
    api/              REST controllers (workflows, credentials, users)
    services/
      discord/        Discord trigger/action handlers
      github/         GitHub webhook triggers
      gmail/          Gmail polling triggers, send-mail actions
      google-calendar/ calendar event triggers and actions
      google-sheets/  read/write cell actions
      spotify/        track-change triggers, playback actions
      telegram/       send-message actions
      twitch/         stream-online triggers
      youtube/        new-video triggers
      webhook/        generic inbound webhook trigger
      oauth2/         OAuth2 token exchange and refresh
      scheduler/      cron-based polling loop
      temporal/       Temporal client wiring
    temporal/         Temporal worker, workflow and activity definitions
    websockets.gateway.ts  real-time execution status over WebSocket
    db/               Drizzle ORM schema + migrations (PostgreSQL)
client_web/           React + Vite SPA
client_mobile/        React Native app
docker-compose.yml    PostgreSQL + Redis + Temporal server + all services
```

When a user creates a workflow, it is persisted to PostgreSQL via Drizzle ORM and a Temporal workflow is started via the Temporal client. The Temporal worker picks it up and executes the trigger-polling activity on a schedule. If the trigger fires, the worker runs the reaction activity, which calls the relevant service API using the stored OAuth2 credentials. Redis backs the job queue for high-throughput polling services. Failed activities are retried automatically by Temporal according to configured retry policies, so transient API failures or server restarts do not lose workflow state.

OAuth2 flows for each service are handled centrally in `oauth2/` — the backend stores encrypted access and refresh tokens, refreshes them transparently before API calls, and scopes what each service can access.

## Build & Run

```bash
cp .env.example .env   # fill in API keys and OAuth credentials
docker-compose up --build
```

Services:
- Backend API: `http://localhost:3000`
- Web client: `http://localhost:8081`
- Temporal UI: `http://localhost:8080`

## A few things worth noting

Temporal provides durable execution: each workflow step is checkpointed. If the server crashes mid-workflow, Temporal replays history to resume exactly where it left off. This is the key reason polling-based triggers (Gmail, YouTube, etc.) are reliable without requiring persistent in-memory state.

The `scheduler` service drives trigger evaluation for APIs that do not support webhooks. It runs each registered polling activity on a configurable interval, compares the latest state to a stored cursor, and signals the Temporal workflow only when a change is detected.

Adding a new service follows the pattern documented in `ADDING_NEW_SERVICE.md`: implement a trigger class and/or action class, register them in the service module, and add OAuth2 configuration in the credentials registry. The workflow engine picks them up automatically.

---

Built as part of my Epitech curriculum (Promo 2028, Lyon).
Check the rest of my projects at [github.com/FLOWleplusbeau](https://github.com/FLOWleplusbeau).
