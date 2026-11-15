# Design decisions and notes

Deliberate decisions in the current architecture, with their reasons and the direction to take if the project grows.

## Authentication

### JWT token in `localStorage`
The token is saved in `localStorage` and sent in the `Authorization` header. It is the simplest solution for an SPA talking to a stateless API: no cookies or CSRF protection are needed, and the same API can also be used from Swagger, curl, or a mobile app.
**Possible evolution**: `HttpOnly` + `SameSite` cookie with a CSRF token, which makes the token inaccessible to JavaScript.

### No revocation or refresh token
Logout deletes the token on the client; the stateless server keeps no revocation list. The token lifetime (`JWT_EXPIRATION`, 24 h by default) limits the validity window.
The role used for permissions is always read from the database, and the frontend reloads the profile from `/api/users/me` on every startup: a role change therefore takes effect immediately, even with a token issued earlier.
**Possible evolution**: short-lived access tokens + refresh tokens, or a denylist (e.g. Redis) for immediate logout.

### No rate limiting on login
Passwords are protected by BCrypt and the login response does not reveal whether the email exists. There is no limit on attempts.
**Possible evolution**: a filter with per-IP/email buckets (e.g. Bucket4j) or a limit in the reverse proxy.

## Single-instance scheduler
`HackathonScheduler` runs inside the backend every minute. All planned environments (Compose and Kubernetes) have **one replica** of the backend, so the job runs only once. `@Version` on `Hackathon` still protects against concurrent updates.
**With multiple replicas**: a distributed lock (e.g. ShedLock on PostgreSQL) or a separate job (Kubernetes CronJob).

## Dates without a time zone
Dates are `LocalDateTime`, as the organizer enters them in the form. The backend runs with `TZ=Europe/Rome` (`Dockerfile`), so the scheduler compares them with Italian time. Events spanning several time zones would need `OffsetDateTime`/`Instant` and conversion in the frontend.

## One team per participant
The role is unique per user (`UTENTE_SENZA_TEAM`, `MEMBRO_TEAM`, `LEADER_TEAM`), so a participant belongs to only one team at a time. This is why registration and the "My hackathons" view use the user's current team.

## Dissolved teams
When the last member (the leader) leaves a team that has taken part in at least one hackathon, the team is not deleted but **dissolved**: it is left with no leader and no members. Submissions, evaluations, leaderboards, and past winners thus remain viewable. The name of a dissolved team stays taken. A team with no history, instead, is deleted.

## Simulated prize payment
`IPaymentManager` is implemented by `MockPaymentManager`, which records the operation in the log. A real payment only needs another implementation of the interface (e.g. Stripe), without touching `HackathonService`.

## `dev` profile on Kubernetes
Kubernetes uses the `dev` profile: the schema is managed by Hibernate (`ddl-auto=update`), convenient while the model evolves. The `prod` profile (Flyway + `validate`) is ready and used by `docker-compose.prod.yml`. Switching to production only takes `SPRING_PROFILES_ACTIVE=prod`; every schema change must then come with a `V<n>__*.sql` migration.
