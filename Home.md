# SquadSync

SquadSync is a social-event discovery and planning application. Users discover nearby activities, coordinate with a Squad, compare time and activity options, and finalize a plan.

## Documentation map

| Page | Scope |
|---|---|
| [Technical Architecture](Technical%20Architecture.md) | Current runtime, target architecture, technology stack, and repository structure |
| [Roadmap](Roadmap.md) | Current status matrix, implementation scope, and future Kubernetes/GitOps work |
| [Service Catalog](Service%20Catalog.md) | Purpose, runtime, ports, routes, environment, dependencies, and implementation state for every service |
| [Authentication and Identity](Authentication%20and%20Identity.md) | Current login/session flow and planned JWT/JWKS integration |
| [API Contract](API%20Contract.md) | Gateway routes, service boundaries, authentication paths, and not-yet-wired APIs |
| [Data Model](Data%20Model.md) | Implemented PostgreSQL schema and planned domain-owned persistence |
| [Product Requirements](Product%20Requirements.md) | User journey, MVP scope, event lifecycle, product rules, and open decisions |
| [Release Checklist](Release%20Checklist.md) | Verified repository state, current Compose checks, and future release gates |

## Current state at a glance

- **Repository:** `/Users/aaronreid/Documents/SquadSync`
- **Verified commit:** `aac95e2`
- **Last verified date:** `2026-10-27`
- **Current deployment path:** Docker Compose with PostgreSQL hosted externally on the home server.
- **Target deployment model:** Kubernetes on the home server with Argo CD GitOps reconciliation.
- **Planned public access:** Cloudflare Tunnel to a Kubernetes ingress.
- **Frontend:** Next.js application. Browser API requests are intended to pass through the API gateway.
- **Implementation boundary:** Auth has a PostgreSQL-backed backend foundation; domain services are scaffolds; the UI still uses seeded browser/localStorage demo data for much of its functionality.

The repository-wide TypeScript type-check passes at the verified commit. That does not mean that the scaffolded services or demo-backed UI are production-ready.
