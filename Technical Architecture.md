# Technical Architecture

## Verification context

- **Repository:** `/Users/aaronreid/Documents/SquadSync`
- **Verified commit:** `aac95e2`
- **Last verified date:** `2026-10-27`
- **Current deployment path:** Docker Compose.
- **External dependency:** PostgreSQL hosted directly on the home server.
- **Target deployment:** Kubernetes on the home server, reconciled by Argo CD.

## Request path

The intended public request path is:

```text
Browser
  ↓
Cloudflare / planned public edge
  ↓
Cloudflare Tunnel / planned
  ↓
Kubernetes ingress / planned
  ↓
Next.js UI
  ↓ same-origin /api/* requests
API Gateway
  ├── /api/auth/*       → auth-service
  ├── /api/identity/*   → identity-service
  ├── /api/squads/*     → squad-service
  ├── /api/events/*     → event-service
  └── /api/chat/*       → chat-service
```

Cloudflare Tunnel, Kubernetes ingress, and the public edge are planned. The current local and home-server path runs through Docker Compose: the browser reaches the Next.js UI and its `/api/*` rewrite reaches the API gateway. The API gateway is the only service intended to be exposed to the UI. Domain services should remain on private Docker/Kubernetes networking and should not be exposed directly through Cloudflare.

The UI must not connect directly to PostgreSQL. PostgreSQL remains private on the home server. Chat WebSocket upgrades use `/api/chat/ws` and are proxied through the gateway to the chat service; the future ingress must preserve WebSocket upgrades.

## Current runtime architecture

```text
Browser
  │ same-origin /api/* requests
  ▼
Next.js UI
  │ Next.js rewrite in development / internal Compose URL in Docker
  ▼
API Gateway
  ├── /api/auth/*      → Auth service → PostgreSQL on the home server
  ├── /api/identity/*  → Identity service
  ├── /api/squads/*    → Squad service scaffold
  ├── /api/events/*    → Event service scaffold
  └── /api/chat/*      → Chat service scaffold and WebSocket proxy

Notification worker → planned/internal notification delivery → SMTP provider
```

The frontend is a Next.js application. All browser API requests are intended to pass through the API gateway; the UI does not connect directly to PostgreSQL or to domain services. The current UI still uses seeded browser/localStorage demo data for much of its functionality, including squads, events, voting, profiles, availability, and chat.

The gateway is an Express service using `http-proxy` for HTTP routing and WebSocket proxying. It exposes `/health` and is the only API entry point intended to be exposed to the UI. Internal services are addressed over the Compose network today and should be addressed through internal Kubernetes Services later.

## Authentication and identity architecture

The implemented auth backend uses Express, PostgreSQL, Argon2, CSRF tokens, rate limiting, Google ID-token verification, and password-reset mail. It currently creates and validates a PostgreSQL-backed `sid` session cookie.

The Identity service is a separate Fastify and `jose` boundary with RS256 JWT issuance, JWKS publication, token inspection, and a protected internal token scaffold. The Auth-to-Identity token exchange shown in the target diagrams is not currently wired. The domain-service scaffolds can validate bearer tokens or the configured identity cookie against the JWKS URL, but no complete production login-to-domain flow exists yet.

## Target home-server architecture

```text
Browser
  ▼
Cloudflare public hostname
  ▼
Cloudflare Tunnel
  ▼
Kubernetes ingress
  ├── /       → Next.js UI Service
  └── /api/* → API Gateway Service
                   ├── Auth
                   ├── Identity
                   ├── Squad
                   ├── Event
                   └── Chat

Kubernetes application workloads ──► PostgreSQL hosted directly on the home server
Git repository ──► Argo CD ──► Kubernetes reconciliation
GitHub Actions ──► GHCR immutable container images
```

The target design includes:

- Kubernetes workloads for the UI, gateway, and each service.
- Readiness and liveness probes using service health endpoints.
- Server-managed Secrets for PostgreSQL credentials, Identity signing keys, mail credentials, and Cloudflare Tunnel credentials.
- A migration release step or Kubernetes Job before application workloads are considered ready.
- An ingress route that supports chat WebSocket upgrades.
- An Auth-to-Identity token exchange and service-side JWT verification through Identity's JWKS endpoint.
- Argo CD Application definitions that reconcile Git-managed manifests.
- Cloudflare Tunnel as the only public application edge; gateway, microservices, and PostgreSQL remain private.

These are target-state designs, not claims about the current deployment.

## Technology stack

- **Frontend:** Next.js `16.4.3`, React `19.3.1`, TypeScript, React Leaflet, browser `localStorage` demo store.
- **API gateway:** Express with `http-proxy`.
- **Authentication:** Express, `pg`, Argon2, `google-auth-library`, `nodemailer`, CSRF protection, and rate limiting.
- **Identity and service authentication:** Fastify and `jose` for RS256 JWTs and JWKS.
- **Chat transport:** Fastify WebSocket support through `@fastify/websocket`.
- **Packaging:** Node.js 22 containers and Docker Compose.
- **CI/CD:** GitHub Actions builds and type-checks the repository; image publishing targets GitHub Container Registry.
- **Future platform:** Kubernetes, Argo CD, and Cloudflare Tunnel.

## Repository and module structure

```text
SquadSync/
├── app/
│   ├── nextjs-ui/
│   └── microservices/
│       ├── api-gateway/
│       ├── auth-service/
│       ├── identity-service/
│       ├── squad-service/
│       ├── event-service/
│       ├── chat-service/
│       └── notification-worker/
├── database/
│   └── postgres/
│       ├── migrations/
│       └── README.md
├── deploy/
│   ├── compose.yaml
│   └── .env.example
├── docs/
│   ├── architecture.md
│   ├── deployment.md
│   └── cloudflare.md
├── planning/
│   ├── architecture.puml
│   ├── classDiagram.puml
│   ├── erd.puml
│   ├── sequence.puml
│   └── useCase.puml
└── .github/
    └── workflows/
        ├── ci.yml
        └── publish-images.yml
```

Each microservice has its own `package.json`, lockfile, `.env.example`, `Dockerfile`, TypeScript configuration, and `src/` directory. `k8s/` and `argocd/` are described in repository documentation but are not currently present.

## Repository diagrams

The implementation repository contains the source diagrams for the architecture and planned service boundaries:

- [`planning/architecture.puml`](https://github.com/aaron-reid19/SquadSync/blob/aac95e2/planning/architecture.puml) — deployment and runtime architecture.
- [`planning/classDiagram.puml`](https://github.com/aaron-reid19/SquadSync/blob/aac95e2/planning/classDiagram.puml) — service and application classes.
- [`planning/erd.puml`](https://github.com/aaron-reid19/SquadSync/blob/aac95e2/planning/erd.puml) — current auth schema and planned service-owned entities.
- [`planning/sequence.puml`](https://github.com/aaron-reid19/SquadSync/blob/aac95e2/planning/sequence.puml) — current login path and planned Auth-to-Identity exchange.
- [`planning/useCase.puml`](https://github.com/aaron-reid19/SquadSync/blob/aac95e2/planning/useCase.puml) — product and service use cases.

These diagrams describe both current and target state; labels such as `planned`, `scaffold`, and `implemented` are authoritative when they appear in the diagrams.
