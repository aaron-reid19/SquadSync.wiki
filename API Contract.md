# API Contract

## Gateway policy

The API gateway is the intended browser-facing HTTP and WebSocket entry point. The Next.js UI uses same-origin `/api/*` paths; Next.js rewrites those paths to the gateway in development and the Compose network uses `API_INTERNAL_URL` in the UI container. The UI should not call domain services directly.

## Current route surface

| Service | Route surface | Current state |
|---|---|---|
| `api-gateway` | `/health` | Implemented health endpoint. |
| `auth-service` | `/health`, `/api/auth/csrf`, `/api/auth/login`, `/api/auth/google`, `/api/auth/me`, `/api/auth/logout`, `/api/auth/signup`, `/api/auth/username-available`, `/api/auth/forgot-password`, `/api/auth/reset-password` | Implemented backend foundation backed by PostgreSQL. |
| `identity-service` | `/health`, `/ready`, `/.well-known/jwks.json`, `/internal/tokens`, `/api/identity/me` | JWT/JWKS scaffold. `/internal/tokens` requires an internal token and is not a public login endpoint. |
| `squad-service` | `/health`, `/ready`, `/api/squads` | Protected routes verify identity but return `501` because persistence is not implemented. |
| `event-service` | `/health`, `/ready`, `/api/events` | Protected routes verify identity but return `501` because persistence is not implemented. |
| `chat-service` | `/health`, `/ready`, `/api/chat/rooms`, `/api/chat/messages`, `/api/chat/ws` | REST persistence returns `501`; authenticated WebSocket handshake exists but message persistence is not implemented. |
| `notification-worker` | `/health`, `/ready`, `/internal/notifications` | Service-token protection exists; delivery returns `501`. |

## Gateway routing table

| Browser path | Gateway target | Port |
|---|---|---:|
| `/api/auth/*` | `auth-service` | 4001 |
| `/api/identity/*` | `identity-service` | 4100 |
| `/api/squads/*` | `squad-service` | 4101 |
| `/api/events/*` | `event-service` | 4102 |
| `/api/chat/*` | `chat-service` | 4103 |
| `/api/chat/ws` | `chat-service` WebSocket | 4103 |

The gateway is the only service intended to be exposed to the UI. Internal targets are reached over private Docker networking today and should become private Kubernetes Services later.

## Gateway headers, cookies, and failures

For HTTP proxying, the gateway forwards relevant request headers while excluding `host` and `content-length`, and adds `x-forwarded-host` and `x-forwarded-proto`. It copies upstream response headers and explicitly forwards `Set-Cookie` headers so authentication cookies can reach the browser. If an upstream service cannot be reached, the gateway returns `502` with an `Upstream service unavailable` error.

The gateway uses an HTTP proxy configured for WebSocket support and forwards `/api/chat/ws` upgrades to the chat service. The future Cloudflare Tunnel and Kubernetes ingress must preserve this upgrade path.

## Authentication contract

The backend auth service currently uses:

- A CSRF token obtained from `/api/auth/csrf` and returned in the `X-CSRF-Token` header for POST requests.
- PostgreSQL-backed `sid` sessions with an HttpOnly cookie.
- Argon2 password hashes.
- Google ID-token verification at `/api/auth/google`.
- Signup/profile creation at `/api/auth/signup`.
- Password reset tokens stored as hashes with a 30-minute expiry.

The frontend contains real API helpers in `app/nextjs-ui/src/lib/auth.ts`, but the main login and signup hooks currently call the local browser `StoreProvider` instead. The forgot-password and reset-password screens use the API helper path. This split is not currently wired into one complete application authentication flow.

## Identity contract

Identity currently provides an RS256 signing key, JWKS publication, token inspection, and a protected internal token scaffold. Business services validate bearer tokens or the configured identity cookie against `IDENTITY_JWKS_URL`.

The intended contract is for Auth to authenticate a user, request a signed identity token from Identity, and return the token through an HttpOnly cookie. That Auth-to-Identity exchange is planned but not currently implemented. Development signing keys are ephemeral unless persistent PEM keys are configured.

## WebSocket contract

The gateway proxies `/api/chat/ws` to the chat service. The chat service verifies the identity cookie or bearer token during the handshake and sends a `ready` message on success. Incoming messages currently receive a `not_implemented` response; persistence, room membership, authorization rules, and broadcast behavior remain unfinished.

## Contract work still required

- Replace `501` domain routes with validated request/response schemas and PostgreSQL persistence.
- Define authorization rules for squads, events, RSVP, voting, and chat membership.
- Complete the Auth-to-Identity exchange and standardize the application session token.
- Connect the main UI login, signup, profile, squad, event, voting, and chat flows to these APIs.
- Add versioned API documentation and integration tests before calling the domain APIs production-ready.
