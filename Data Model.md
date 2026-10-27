# Data Model

## Persistence status

PostgreSQL is hosted directly on the home server. It is not created or persisted by the application containers or current Kubernetes plan. Services receive database access through `DATABASE_URL`; database credentials and data stay outside Git.

At verified commit `aac95e2`, the only checked-in migration is `database/postgres/migrations/001_initial_schema.sql`. It creates the auth-owned schema. Domain schemas shown in the planning diagrams are planned and are not currently migrated.

## Implemented auth-owned tables

| Table | Purpose | Key fields |
|---|---|---|
| `users` | Login identity and credential state | `id`, unique `email`, optional `password_hash`, optional unique `google_sub`, failed-attempt and lockout fields |
| `profiles` | Signup and public profile data | `user_id`, name, unique `username`, date of birth, phone, city, travel range, pronouns, bio, interests, transport, onboarding and terms fields |
| `sessions` | Server-side browser sessions | Hashed session token, `user_id`, expiry |
| `password_resets` | One-time password reset tokens | Hashed token, `user_id`, expiry, creation time |

The auth service uses PostgreSQL transactions for signup and password reset updates. Passwords are hashed with Argon2. Sessions and reset tokens are stored as hashes rather than raw values.

### Important relationships

- `profiles.user_id` references `users.id` and is deleted with its user.
- `sessions.user_id` references `users.id` and is deleted with its user.
- `password_resets.user_id` references `users.id` and is deleted with its user.
- `users.email` and `profiles.username` are unique.
- `users.google_sub` is nullable and unique for accounts linked to Google.
- `sessions.token_hash` and `password_resets.token_hash` are primary keys.

## Planned domain ownership

| Service | Planned data | Current state |
|---|---|---|
| Squad service | Squads, join codes, membership, roles | Conceptual model only; no migration or persistence implementation. |
| Event service | Events, time slots, activity suggestions, votes, attendees/RSVP, final plans | Conceptual model only; protected routes return `501`. |
| Chat service | Rooms, room membership, persistent messages | Conceptual model only; REST routes return `501` and WebSocket messages are not persisted. |
| Identity service | No planned application tables in the current design | Keys and token state are service configuration/runtime state. |
| Notification worker | No current database | SMTP delivery is scaffolded but not implemented. |

## Ownership and cross-service references

The planning ERD models service-owned data boundaries. User IDs, squad IDs, and event IDs may be referenced across services, but those relationships are conceptual identifiers rather than PostgreSQL foreign keys across service-owned schemas. Each service is intended to use its own database role, connection pool, and `DATABASE_URL` configuration.

## PostgreSQL connection model

The target service model is:

- Each service that owns persistence has its own `pg.Pool`.
- Each service uses its own `DATABASE_URL` or database role. The current Compose examples may point several services at the same external PostgreSQL instance, but ownership boundaries remain separate.
- Transactions check out a `PoolClient`, commit or roll back the unit of work, and always release the client in a `finally` path.
- Services do not read another service's tables directly.
- Cross-service references use external IDs rather than cross-database foreign keys.
- Cross-service workflows should use APIs or future events rather than direct table joins.

The current auth service implements the pool and transaction pattern. Squad, event, and chat `.env.example` files declare database configuration for the planned persistence, but their source code does not yet create domain pools or write domain data.

## Migration and deployment requirements

- Apply the current migration with `npm --prefix app/microservices/auth-service run migrate`.
- Run migrations from a machine that can reach the external PostgreSQL instance.
- In the future Kubernetes deployment, run migrations as an explicit release step or Kubernetes Job before application workloads are marked ready.
- Add domain migrations only when the corresponding service contracts and persistence workflows are implemented.
- Do not commit PostgreSQL credentials or data files.
