# Authentication and Identity

## Current authentication flow

```text
Browser
  → API Gateway
  → Auth Service
  → PostgreSQL
  → Auth Service creates session
  → Gateway forwards Set-Cookie
  → Browser stores HttpOnly sid cookie
```

The current backend authentication flow is PostgreSQL-backed. The current Next.js login and signup UI is still backed by the local demo store, so this backend flow is not yet the complete application login path.

## Password login

1. The browser requests a CSRF token from `GET /api/auth/csrf`.
2. The browser submits email and password to `POST /api/auth/login` with the CSRF token in `X-CSRF-Token`.
3. Auth validates the request, applies rate limiting, checks lockout state, and verifies the Argon2 password hash.
4. Auth creates a database-backed session and stores a hash of the session token in PostgreSQL.
5. Auth returns an HttpOnly `sid` session cookie.
6. The API gateway forwards the upstream `Set-Cookie` response header to the browser.

The current `sid` cookie is Secure in production and uses `SameSite=Lax`. The browser stores it; JavaScript does not need to read the session value.

## Google login

1. The browser obtains a Google credential from Google.
2. The browser sends it to `POST /api/auth/google` through the API gateway.
3. Auth verifies the credential with Google and requires a verified email.
4. Auth links the Google subject to an existing user or creates a user.
5. Auth creates a PostgreSQL-backed session.
6. The gateway forwards the `Set-Cookie` response and the browser stores the session cookie.

## Password reset

The browser requests a reset through `POST /api/auth/forgot-password`. Auth stores a hashed, expiring reset token and sends a link through SMTP when configured. In development without `SMTP_URL`, the reset link is printed to the auth-service log. The browser submits the token and new password to `POST /api/auth/reset-password`; successful reset invalidates the reset token and existing sessions.

## Target identity flow

```text
Auth Service
  → private internal request to Identity Service
  → Identity Service signs RS256 JWT
  → Identity Service sets HttpOnly identity cookie
  → Gateway forwards Set-Cookie
  → Browser sends cookie on future requests
  → Domain services validate JWT using Identity JWKS
```

The Auth-to-Identity exchange is planned/scaffolded but not currently wired end to end. Identity has the signing, JWKS, and internal token issuance pieces, but Auth currently uses its own `sid` session flow and does not call `POST /internal/tokens`.

`POST /internal/tokens` must remain private and protected by `IDENTITY_INTERNAL_TOKEN`. It is not a public login endpoint.

## Cookie and token rules

- Target production access-cookie name: `__Host-squadsync-access`.
- Production cookies should be HttpOnly and Secure, with `SameSite` selected for the deployment topology.
- The current auth session cookie is `sid`; the identity access-cookie name is configurable through `IDENTITY_COOKIE_NAME` and should use the `__Host-` form in production over HTTPS.
- Domain services accept bearer tokens or the configured identity cookie in their authentication scaffold.
- Identity verification validates issuer, audience, and the RS256 algorithm.
- Domain services use Identity's JWKS endpoint to validate signatures.
- No service should trust a user ID supplied by the browser unless it came from a verified identity token or a server-side session.
- JWTs are not intended to be injected into JavaScript-accessible browser headers. HttpOnly cookies are the intended browser mechanism for the target flow.

## Current UI wiring limitation

`app/nextjs-ui/src/lib/auth.ts` contains real API helpers for password login, Google login, signup, and password recovery. The main `useLoginForm` and `useSignupForm` hooks still call the local `StoreProvider` demo methods. The forgot-password and reset-password screens use the API helper path. Replacing this split with one service-backed flow is required before the authentication system can be considered complete.

