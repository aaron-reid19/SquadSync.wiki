# Release Checklist

## Verified repository state

- [ ] Confirm the intended repository and branch.
- [x] Verify commit `aac95e2`.
- [x] Verify date `2026-10-27`.
- [x] Run `npm run typecheck` across the UI and all services.
- [x] Run `git diff --check` for the wiki update.
- [ ] Treat a passing type-check as validation only, not as evidence that unfinished functionality is production-ready.

## Current Docker Compose release path

- [ ] Copy `deploy/.env.example` to `deploy/.env` on the home server.
- [ ] Provide the external PostgreSQL `DATABASE_URL` and keep credentials outside Git.
- [ ] Provide Google OAuth, mail, Identity, and service-token configuration as appropriate.
- [ ] Configure persistent Identity signing keys before any production deployment.
- [ ] Apply the current auth migration with `npm --prefix app/microservices/auth-service run migrate`.
- [ ] Build or pull the eight application images: UI, gateway, auth, identity, squad, event, chat, and notification worker.
- [ ] Start the stack with `docker compose -f deploy/compose.yaml up -d`.
- [ ] Check the UI and gateway health endpoints.
- [ ] Check service health/readiness endpoints and inspect container logs.
- [ ] Confirm PostgreSQL is reachable only from the home-server network and authorized workloads.
- [ ] Confirm the public edge does not expose gateway, microservice, or PostgreSQL hostnames directly.

## Current limitations and release blockers

The following are known blockers for calling the full product production-ready:

- The main UI login and signup flows still use the local demo store.
- Event, squad, voting, and chat application state is largely seeded browser/localStorage data.
- Squad and event protected endpoints return `501` because persistence is not implemented.
- Chat REST persistence returns `501`; WebSocket message persistence is not implemented.
- Notification delivery returns `501`.
- Auth-to-Identity exchange is not wired; the auth service currently uses its own `sid` session cookie.
- Domain PostgreSQL schemas and migrations are not implemented.
- Kubernetes manifests and Argo CD configuration are absent.
- Cloudflare Tunnel and public domain routing are documented plans, not deployed infrastructure.

## Future Kubernetes/GitOps release gates

- [ ] Add and review `k8s/` base manifests and the home-server overlay.
- [ ] Add Argo CD Application definitions under `argocd/`.
- [ ] Store PostgreSQL, Identity, mail, application, and Cloudflare credentials in server-managed Secrets.
- [ ] Add a migration Job or explicit release step and make rollout depend on migration success.
- [ ] Configure readiness/liveness probes for every workload.
- [ ] Configure ingress routing for `/` and `/api/*`, including WebSocket upgrades.
- [ ] Deploy `cloudflared` and publish only the application hostname.
- [ ] Verify Argo CD sync status and Kubernetes resource health after deployment.
- [ ] Replace demo-backed UI paths with service-backed APIs and add integration tests.
