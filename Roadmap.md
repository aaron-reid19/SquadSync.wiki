# Roadmap

## Current Status and Scope

The status below describes the repository at verified commit `aac95e2` on `2026-10-27`. “Implemented” means the code path exists and is runnable; it does not imply that every product workflow is complete or production-ready.

| Component | Current status | Notes |
|---|---|---|
| Next.js UI | Implemented, partially demo-backed | Real auth helpers exist, but UI login still uses the local demo store. Event, squad, voting, profile, availability, chat, and much of the UI state use seeded browser/localStorage data. |
| API Gateway | Implemented | Express gateway and WebSocket proxy. Routes `/api/auth`, `/api/identity`, `/api/squads`, `/api/events`, and `/api/chat` to internal services. |
| Auth service | Implemented backend foundation | PostgreSQL users, profiles, sessions, and password-reset records; password login, Google endpoint, signup, username availability, logout, and password reset. The current backend session cookie is `sid`; the planned Identity exchange is not wired. |
| Identity service | Scaffolded | RS256 JWT issuance, JWKS publication, token inspection, and an internal token endpoint exist. Auth-to-Identity exchange is not wired, and development keys are ephemeral unless persistent PEM keys are configured. |
| Squad service | Scaffolded | Fastify service with identity verification and health/readiness endpoints; protected squad endpoints return `501` because persistence is not implemented. |
| Event service | Scaffolded | Fastify service with identity verification and health/readiness endpoints; protected event endpoints return `501` because persistence is not implemented. |
| Chat service | Scaffolded | REST persistence returns `501`; an authenticated WebSocket handshake exists and returns a not-implemented response for messages. |
| Notification worker | Scaffolded | Internal service-token endpoint and SMTP readiness signal exist; notification delivery returns `501`. |
| PostgreSQL | Partially implemented | Auth schema exists in `001_initial_schema.sql`; squad, event, chat, and notification schemas are planned in the PlantUML diagrams and are not currently migrated. |
| Docker Compose | Implemented | Runs eight application containers: Next.js UI, API gateway, auth, identity, squad, event, chat, and notification worker. PostgreSQL remains external. |
| Kubernetes manifests | Planned | `k8s/` does not currently contain the final deployment manifests, base, or home-server overlay. |
| Argo CD | Planned | GitOps reconciliation is not yet configured; `argocd/` is not currently present. |
| Cloudflare | Planned | Tunnel and domain routing are documented but not deployed. The public hostname and ingress controller are still to be selected. |

## Implemented now

- The Next.js UI builds as a standalone Node container.
- The gateway exposes `/health`, proxies browser API requests, and proxies `/api/chat/ws` WebSocket upgrades.
- Auth has PostgreSQL-backed sessions, Argon2 password verification, signup/profile creation, Google ID-token verification, CSRF protection, rate limiting, account lockout behavior, and password-reset token handling.
- Identity exposes health/readiness, a JWKS endpoint, an internal token scaffold, and token inspection.
- All service containers have Dockerfiles. The service scaffolds expose health/readiness endpoints for future orchestration; the gateway and auth service currently expose `/health` while the other services also expose `/ready`.
- GitHub Actions installs each package, type-checks the monorepo, builds the UI, builds all eight images, and publishes images to GHCR on pushes to `main`.

## Scaffolded or not currently wired

- Domain persistence and business workflows for squads, events, and chat are not implemented.
- The notification worker does not deliver notifications.
- Auth currently creates and validates its own PostgreSQL session cookie. The Identity service's JWT cookie and internal token endpoint are separate scaffold pieces; Auth does not currently call `/internal/tokens`.
- The UI's `lib/auth.ts` contains real API calls for authentication and password recovery, but the main login and signup hooks still call the local `StoreProvider` demo methods.
- The browser demo store persists data under `squadsync:db`, `squadsync:session`, and `squadsync:credentials` in localStorage. This data is not shared between browsers or backed by PostgreSQL.

## Planned and future Kubernetes/GitOps work

1. Add Kubernetes base manifests and a `home-server` overlay for the UI, gateway, services, configuration, probes, and image versions.
2. Configure server-managed Kubernetes Secrets for PostgreSQL credentials, Identity signing keys, session/application secrets, mail credentials, and the Cloudflare Tunnel token.
3. Add an explicit migration release step or Kubernetes Job before application workloads are considered ready.
4. Add the Auth-to-Identity exchange and replace the demo UI store with service-backed domain APIs.
5. Configure an ingress that supports the chat WebSocket upgrade while keeping the gateway and microservices private.
6. Add Argo CD Application definitions so Git changes reconcile to the home-server cluster and report sync/resource health.
7. Deploy `cloudflared` and publish only the application hostname through Cloudflare Tunnel. PostgreSQL must remain private to the home-server network.
