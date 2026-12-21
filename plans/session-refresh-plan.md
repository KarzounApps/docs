# Session refresh plan

## Goal

People who keep using the app stay signed in. A stolen token stops working within minutes, and logout or a password change ends the session everywhere.

## Today

- One token does everything. It is a 14-day JWT, valid only while its Redis key `auth:user-token:{userId}:{token}` exists (14-day TTL). The gateway checks both on every request (`gateway/src/auth/strategies/userToken.ts`).
- Nothing renews it, so everyone is logged out 14 days after sign-in, even mid-work.
- A leaked token is good for up to 14 days.
- Groundwork is done ([core#160](https://github.com/KarzounApps/core/pull/160)):
  - Every sign-in goes through `issueUserSession` (`core/src/auth/session.ts`).
  - The old `refreshTokens` and the unused 21-day refresh JWT are removed.
  - `auth/sessions.ts` can already revoke all of a user's access tokens.

## Design

**Access token.** Same JWT, Redis key and `auth-token` cookie as today. The lifetime becomes short (target 15 min). The gateway's request check does not change.

**Refresh token.** A random 256-bit opaque string, not a JWT.

- Stored hashed in Redis as `auth:refresh:{hash}` with `{ userId, subdomain, familyId, device, absoluteExpiry }`.
- A per-user set `auth:refresh-user:{userId}` lists the user's families, for revoke-all.
- 30-day idle TTL, renewed on every use. 90-day absolute cap, then a real sign-in is required.
- Web keeps it in an httpOnly cookie `refresh-token`: host-only, `Path=/auth/refresh`, `SameSite=Strict`. JavaScript never sees it.
- Mobile keeps it in SecureStore. `octobots_refresh_{accountId}` already exists and is unused.

**Rotation with reuse detection.** Each refresh consumes the token (GETDEL) and issues a new pair in the same family. If a token that was already used shows up again, someone copied it, so the whole family is revoked.

**Endpoint.** `POST /auth/refresh` is a core REST route, public at the gateway, rate-limited per IP.

- It is a REST route, not a public GraphQL mutation, so the refresh cookie can be scoped to `Path=/auth/refresh`. On `/graphql` it would be sent with every request.
- It reads the cookie (web) or the body (mobile), then rotates.
- It re-checks that the user `isActive`, then mints the new access token with `mintSessionToken`.
- It returns `{ token }`, plus `refreshToken` for mobile only.

**Issuing.** `issueUserSession` creates the family and sets or returns the refresh token. It stays the only place that starts a session.

**Revocation.**

| Event | Revokes |
|---|---|
| Logout | this family and the current access token |
| Password change or reset, 2FA enabled, user deactivated, "sign out other sessions" | every family and access token of the user |

Access tokens are short-lived, so anything missed still dies within 15 min.

**Open websockets.** A socket is authenticated once, when it connects, so today it outlives logout. On revocation, core publishes `session-revoked` (userId, plus the token hashes, or "all") on Redis. Every gateway pod closes the matching sockets with code 4403. The clients already treat 4403 as "session ended": they try one refresh, then go to login. A socket does not need to close when its 15-minute access token expires, because revocation is pushed.

## Clients

**Web** (`lib/graphql/client.ts`, `wsClient.ts`, `AuthContext`):

- On an auth error (HTTP 401, a GraphQL "login required" error, or websocket close code 4403), call `/auth/refresh` once, then retry.
- Concurrent failures share one in-flight refresh.
- If the refresh fails, clear the session and redirect to login (today's path).
- Also refresh proactively at about 80% of the access token's lifetime, so an open tab never hits the error.

**Mobile** (`api/graphql-client.ts` `GRAPHQL_AUTH_ERROR_HINTS`, `api/graphql-ws.ts` `markSessionExpired`): the same single-flight refresh before marking the session expired. The refresh token is stored per account.

**Chrome extension, Salla embedded, API keys:** unchanged. The extension and old app releases keep 14-day tokens (see rollout).

## Rollout

No forced logouts at any step.

1. **Server.** Ship the refresh endpoint, issuing and revocation. Access tokens stay at 14 days, so nothing changes for users.
2. **Clients.** Ship web (instant) and a mobile release with refresh. Clients signal support with an `x-session-refresh: 1` header. Only those clients get refresh tokens and short access tokens. Everyone else keeps 14-day tokens, so old app versions keep working.
3. **Tighten.** Lower the access TTL for refresh-capable clients to 1 h, watch refresh error rates in Sentry, then lower it to 15 min.
4. **Later.** Once old mobile versions are gone, drop 14-day tokens except for the legacy `login` mutation.

## Effort

About a week for one developer:

| Area | Estimate |
|---|---|
| Core (store, endpoint, revocation, tests) | 2–3 days |
| Web | 1 day |
| Mobile | 1–2 days plus the release |
| Gateway (close sockets on revocation) | half a day |

## Decisions (2026-12-21)

| Question | Decision |
|---|---|
| Access token lifetime | 15 min |
| Sign-in required after | 30 days without use |
| Absolute cap | 90 days, fixed for all workspaces (per-workspace policy later if enterprise asks) |
| Revocation cuts open websockets | yes, immediately |
| Refresh endpoint | REST `POST /auth/refresh` |
