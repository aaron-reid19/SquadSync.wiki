# Service Catalog

This page documents the services in the repository as they exist at verified commit `aac95e2`. “Internal” means the service should be reachable only over the private Docker/Kubernetes network. It does not mean the code is complete or production-ready.

## API Gateway

- **Purpose:** Single browser-facing HTTP and WebSocket entry point; routes requests to internal services.
- **Runtime/framework:** Express with `http-proxy`.
- **Port:** 4000.
- **Exposure:** Public application entry point in the current Compose topology; only intended API entry point exposed to the UI. Domain services remain internal.
- **Routes:** `/health`; proxies `/api/auth/*`, `/api/identity/*`, `/api/squads/*`, `/api/events/*`, `/api/chat/*`; proxies `/api/chat/ws` WebSocket upgrades.
- **Environment:** `PORT`, `AUTH_SERVICE_URL`, `IDENTITY_SERVICE_URL`, `SQUAD_SERVICE_URL`, `EVENT_SERVICE_URL`, `CHAT_SERVICE_URL`.
- **Health/readiness:** `/health`; no separate `/ready` route currently exists.
- **Database responsibility:** None.
- **Current state:** Implemented routing foundation. It copies relevant request/response headers and cookies and returns `502` when an upstream cannot be reached.
- **Dependencies:** Auth, Identity, Squad, Event, and Chat services.
- **Docker/deployment:** `app/microservices/api-gateway/Dockerfile`; Compose service `api-gateway`; host port `4000` is published by `deploy/compose.yaml`.

## Auth Service

- **Purpose:** PostgreSQL-backed credential authentication, signup, session lookup, Google sign-in, logout, username availability, and password reset.
- **Runtime/framework:** Express.
- **Port:** 4001 in Compose and `.env.example`.
- **Exposure:** Internal behind the API gateway; it should not receive direct Cloudflare traffic.
- **Routes:** `GET /health`; `GET /api/auth/csrf`; `POST /api/auth/login`; `POST /api/auth/google`; `GET /api/auth/me`; `POST /api/auth/logout`; `GET /api/auth/username-available`; `POST /api/auth/signup`; `POST /api/auth/forgot-password`; `POST /api/auth/reset-password`.
- **Environment:** `PORT`, `DATABASE_URL`, `DATABASE_SSL`, `DB_POOL_MAX`, `GOOGLE_CLIENT_ID`, `APP_URL`, `MAIL_FROM`, optional `SMTP_URL`.
- **Health/readiness:** `/health`; no separate `/ready` route currently exists.
- **Database responsibility:** Owns the current `users`, `profiles`, `sessions`, and `password_resets` tables through PostgreSQL.
- **Current state:** Implemented backend foundation. Password login, Google sign-in endpoint, signup, username availability, password reset, logout, CSRF protection, rate limiting, Argon2 password hashing, and session lookup exist.
- **Session behavior:** The current backend session cookie is named `sid`. It is HttpOnly, Secure in production, and `SameSite=Lax`. Sessions are stored as hashed tokens in PostgreSQL.
- **Dependencies:** External PostgreSQL; Google verification for Google sign-in; SMTP when configured for reset email. Without `SMTP_URL` in development, reset links are printed to the server log.
- **Docker/deployment:** `app/microservices/auth-service/Dockerfile`; Compose service `auth-service`; port `4001` is internal to the Compose network and the gateway.
- **Important limitation:** The backend auth exists, but the current Next.js login form still uses the local demo store and is not fully connected to these endpoints.

## Identity Service

- **Purpose:** JWT issuer, JWKS publisher, and identity-token verification boundary.
- **Runtime/framework:** Fastify with `jose`.
- **Port:** 4100.
- **Exposure:** Internal only; `/internal/tokens` must remain private.
- **Routes:** `GET /health`; `GET /ready`; `GET /.well-known/jwks.json`; `POST /internal/tokens`; `GET /api/identity/me`.
- **Environment:** `PORT`, `NODE_ENV`, `IDENTITY_ISSUER`, `IDENTITY_AUDIENCE`, `IDENTITY_KEY_ID`, `IDENTITY_PRIVATE_KEY_PEM`, `IDENTITY_PUBLIC_KEY_PEM`, `IDENTITY_INTERNAL_TOKEN`, `ACCESS_TOKEN_TTL_SECONDS`, `IDENTITY_COOKIE_NAME`.
- **Health/readiness:** `/health` and `/ready`.
- **Database responsibility:** None in the current design.
- **Current state:** Scaffolded JWT/JWKS functionality exists. RS256 signing, configurable issuer/audience, cookie or bearer-token verification, JWKS publication, and a protected internal token issuance endpoint are present.
- **Key handling:** Persistent signing keys are required in production. Development mode may generate ephemeral keys. The production access-cookie target is `__Host-squadsync-access` over HTTPS.
- **Dependencies:** Domain services fetch the JWKS document for token verification. Auth-to-Identity exchange is planned but not currently wired end to end.
- **Docker/deployment:** `app/microservices/identity-service/Dockerfile`; Compose service `identity-service`; port `4100` is internal.
- **Important limitation:** `POST /internal/tokens` requires `IDENTITY_INTERNAL_TOKEN` and is not a public login endpoint.

## Squad Service

- **Purpose:** Authenticated squad and squad-membership boundary.
- **Runtime/framework:** Fastify with `jose` and `@fastify/cookie`.
- **Port:** 4101.
- **Exposure:** Internal only; routed through the gateway.
- **Routes:** `GET /health`; `GET /ready`; `GET /api/squads`; `POST /api/squads`.
- **Environment:** `PORT`, `IDENTITY_JWKS_URL`, `IDENTITY_ISSUER`, `IDENTITY_AUDIENCE`, `IDENTITY_COOKIE_NAME`, `DATABASE_URL`.
- **Health/readiness:** `/health` and `/ready`; readiness currently reports whether `DATABASE_URL` is configured, not whether domain persistence works.
- **Database responsibility:** Planned ownership of `squad_db`, squads, and squad membership. No database persistence is currently implemented.
- **Current state:** Scaffolded. Protected endpoints verify identity and return `501` for persistence-not-implemented.
- **Dependencies:** Identity JWKS endpoint and planned PostgreSQL persistence.
- **Docker/deployment:** `app/microservices/squad-service/Dockerfile`; Compose service `squad-service`; port `4101` is internal.

## Event Service

- **Purpose:** Authenticated event planning, availability, RSVP, voting, and final-plan boundary.
- **Runtime/framework:** Fastify with `jose` and `@fastify/cookie`.
- **Port:** 4102.
- **Exposure:** Internal only; routed through the gateway.
- **Routes:** `GET /health`; `GET /ready`; `GET /api/events`; `POST /api/events`.
- **Environment:** `PORT`, `IDENTITY_JWKS_URL`, `IDENTITY_ISSUER`, `IDENTITY_AUDIENCE`, `IDENTITY_COOKIE_NAME`, `DATABASE_URL`.
- **Health/readiness:** `/health` and `/ready`; readiness currently reports whether `DATABASE_URL` is configured, not whether domain persistence works.
- **Database responsibility:** Planned ownership of `event_db`, events, slots, suggestions, votes, attendees, and final plans. No database persistence is currently implemented.
- **Current state:** Scaffolded. Protected endpoints verify identity and return `501` for persistence-not-implemented.
- **Dependencies:** Identity JWKS endpoint and planned PostgreSQL persistence.
- **Docker/deployment:** `app/microservices/event-service/Dockerfile`; Compose service `event-service`; port `4102` is internal.

## Chat Service

- **Purpose:** Authenticated event-chat REST and WebSocket boundary.
- **Runtime/framework:** Fastify with `jose`, `@fastify/cookie`, and `@fastify/websocket`.
- **Port:** 4103.
- **Exposure:** Internal only; REST and WebSocket traffic is routed through the gateway.
- **Routes:** `GET /health`; `GET /ready`; `GET /api/chat/rooms`; `GET /api/chat/messages`; `WS /api/chat/ws`.
- **Environment:** `PORT`, `IDENTITY_JWKS_URL`, `IDENTITY_ISSUER`, `IDENTITY_AUDIENCE`, `IDENTITY_COOKIE_NAME`, `DATABASE_URL`.
- **Health/readiness:** `/health` and `/ready`; readiness currently reports whether `DATABASE_URL` is configured, not whether chat persistence works.
- **Database responsibility:** Planned ownership of `chat_db`, rooms, room membership, and messages. No database persistence is currently implemented.
- **Current state:** Scaffolded. REST persistence endpoints return `501`. The WebSocket verifies a cookie or bearer token, sends a `ready` message, and returns `not_implemented` for incoming messages.
- **Dependencies:** Identity JWKS endpoint and planned PostgreSQL persistence.
- **Docker/deployment:** `app/microservices/chat-service/Dockerfile`; Compose service `chat-service`; port `4103` is internal. Future ingress and gateway configuration must support WebSocket upgrades.

## Notification Worker

- **Purpose:** Internal notification delivery boundary, currently focused on planned SMTP delivery.
- **Runtime/framework:** Fastify.
- **Port:** 4104.
- **Exposure:** Internal-only; no browser route and no Cloudflare exposure.
- **Routes:** `GET /health`; `GET /ready`; `POST /internal/notifications`.
- **Environment:** `PORT`, `SERVICE_TOKEN`, `SMTP_URL`, `MAIL_FROM`.
- **Health/readiness:** `/health` and `/ready`; readiness reports whether `SMTP_URL` is configured.
- **Database responsibility:** None; the worker owns no primary business data.
- **Current state:** Scaffolded. Service-token protection exists, but the notification endpoint returns `501` and delivery is not implemented.
- **Dependencies:** Planned SMTP provider and internal service callers.
- **Docker/deployment:** `app/microservices/notification-worker/Dockerfile`; Compose service `notification-worker`; port `4104` is internal.

## Next.js UI

- **Purpose:** Browser application for login, signup, profile, availability, squads, events, voting, chat, and navigation.
- **Runtime/framework:** Next.js with React and TypeScript; standalone output.
- **Port:** 3000.
- **Exposure:** Application UI; future public edge should route `/` to this service and `/api/*` to the gateway.
- **Routes/features:** `/login`, `/signup`, `/forgot-password`, `/reset-password`, `/`, `/explore`, `/events/new`, `/events/[id]`, `/events/[id]/chat`, `/profile`, `/privacy`, and `/terms`.
- **Environment:** `API_INTERNAL_URL`, plus `NODE_ENV` and `PORT` in the container runtime.
- **Health/readiness:** The current Compose healthcheck requests `/`; no separate application readiness endpoint exists.
- **Database responsibility:** None. The UI must never connect directly to PostgreSQL.
- **Current state:** Implemented UI, partially demo-backed. The local `StoreProvider` persists seeded data in browser `localStorage`; real auth helper functions exist but are not fully wired into the login UI.
- **Dependencies:** API gateway for API-backed paths; current demo features depend on browser storage instead.
- **Docker/deployment:** `app/nextjs-ui/Dockerfile` uses Next.js standalone output; Compose service `nextjs-ui`; port `3000` is published for the application UI.

