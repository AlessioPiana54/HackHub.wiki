# Security and authentication

## Overview

```mermaid
sequenceDiagram
    participant C as Client
    participant F as JwtAuthFilter
    participant SC as SecurityFilterChain
    participant CT as Controller (AbstractController)
    C->>F: Authorization: Bearer <jwt>
    alt valid token (signature + expiry)
        F->>F: SecurityContext = (userId, ROLE_<ruolo>)
    else token missing or invalid
        F->>F: no authentication
    end
    F->>SC: authorizeHttpRequests
    alt public endpoint or authenticated user
        SC->>CT: forward
        CT->>CT: getAuthenticatedUser(header) → User from DB
    else not authenticated
        SC-->>C: 401 {"message":"Utente non autenticato."}
    end
```

## JWT
Implementation: `Infrastructure/Utils/JwtService` (JJWT 0.12.3), configured by `JwtProperties` (`jwt.secret`, `jwt.expiration`).

| Item | Value |
| :--- | :--- |
| Algorithm | HMAC-SHA (`Keys.hmacShaKeyFor(secret)`): HS256/384/512 depending on the secret length |
| Secret | required, **at least 32 bytes**; 64 random characters recommended (`openssl rand -base64 64`). On startup `JwtService` checks the secret and, if it is missing or too short, stops with an explicit message (`JWT_SECRET non configurato...` / `JWT_SECRET troppo corto...` — not configured / too short) |
| `sub` | User ID (UUID) |
| Claims | `ruolo`, `nome`, `cognome`, `email` |
| `iat` / `exp` | issued at / expiry (`JWT_EXPIRATION`, default `86400000` ms = 24 h) |
| Validity | `isTokenValid` checks the signature and `exp > now` |

The frontend reads the payload to show the user right away, then calls `/api/users/me` to resync with the server. This way the displayed role is always the current one, even after creating a team, accepting an invitation, or handing over leadership (the `ruolo` claim in the token is the one from login time).

**Logout**: the token is deleted by the client; the backend is stateless and keeps no revocation list (see [Design decisions](Design-Decisions-and-Notes)).

## `SecurityConfig`

```java
http.cors(...)
    .csrf(disable)                       // stateless API with Bearer token
    .sessionManagement(STATELESS)
    .authorizeHttpRequests(
        "/api/auth/login", "/api/auth/register",
        "/swagger-ui/**", "/swagger-ui.html", "/v3/api-docs/**",
        "/actuator/health" → permitAll;
        anyRequest → authenticated)
    .exceptionHandling(authenticationEntryPoint → 401 JSON)
    .addFilterBefore(jwtAuthFilter, UsernamePasswordAuthenticationFilter.class)
    .formLogin(disable).httpBasic(disable);
```

- **401 vs 403**:
  - 401 = token missing or invalid, or wrong credentials at login;
  - 403 = authenticated user, but the operation is not allowed.

  On a 401 the frontend clears the session and goes back to the login page.
- **Authorization**: permissions are checked in the services, comparing IDs and roles read from the DB (see [Roles and permissions](Roles-and-Permissions)). Controllers revalidate the token in `AbstractController.getAuthenticatedUser` and check that the user still exists.

## Data protection
- `User.password` is annotated `@JsonIgnore`: the BCrypt hash never appears in a JSON response.
- The APIs return only DTOs (the evaluation too: `ValutazioneDTO`), never JPA entities.
- Endpoints with restricted data:
  - `/submissions/hackathon/{id}`: hackathon staff only;
  - `/users/by-role`: organizers only, and only for judges and mentors;
  - `/segnalazioni`: filtered by role;
  - `/support-requests`: only the hackathon's mentors or team members.
- Login: same code (401) and same message for a non-existent email and a wrong password.

## Link validation
`LinkStrategy.hostMatches(url, domain)` parses the URL with `java.net.URI` and accepts only:
- the `http` or `https` scheme;
- a host equal to the domain (`github.com`, `meet.google.com`, `webex.com`) or one of its subdomains.

This rejects domains that contain the name only in the path or query (`https://evil.example/?github.com`), look-alike domains (`github.com.evil.example`, `notgithub.com`), and schemes such as `javascript:`.

## CORS
`corsConfigurationSource()`:
- origins: `app.cors.allowed-origins` = `${ALLOWED_ORIGINS:http://localhost:4200}`, comma-separated;
- methods: `GET, POST, PUT, PATCH, DELETE, OPTIONS`;
- allowed headers: `Authorization, Content-Type, x-auth-token`; exposed header: `x-auth-token`;
- `allowCredentials = true`.

If the frontend goes through the Nginx proxy (same origin), CORS does not come into play. It is needed when the browser calls the backend directly.

## Passwords
`Infrastructure/Utils/PasswordHasher` → `BCryptPasswordEncoder` (salt included, cost 10). The Angular registration form requires password confirmation (`passwordMatchValidator`).

## Security headers (Nginx)
`Codice/frontend/nginx.conf`:

| Header | Value |
| :--- | :--- |
| `Content-Security-Policy` | `default-src 'self' 'unsafe-eval'; script-src 'self' 'unsafe-inline' 'unsafe-eval'; style-src 'self' 'unsafe-inline' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data: https:; connect-src 'self';` |
| `Strict-Transport-Security` | `max-age=31536000; includeSubDomains`, sent **only** when the proxy in front sets `X-Forwarded-Proto: https` (reverse proxy or load balancer with TLS); over plain HTTP the header is not sent |
| `X-Frame-Options` | `SAMEORIGIN` |
| `X-Content-Type-Options` | `nosniff` |
| `Referrer-Policy` | `strict-origin-when-cross-origin` |

`img-src` allows `https:` images, so hackathon logos can be hosted on external domains.

## PWA and data on the device
On logout (`AuthService.clearAuth`) the service worker's "data" caches (`ngsw:*:data:*`) are emptied, i.e. the `/api` responses saved for offline use. Whoever uses the same device afterwards therefore does not see the previous user's data. The app shell caches (JS/CSS) remain, because they contain no personal data.

## Secrets
- Local: `.env` (ignored by git), template `.env.example.env`.
- Kubernetes: `k8s/02-secrets.yaml` (in `.gitignore`), template `k8s/02-secrets.yaml.example`, which `kubectl apply -f k8s/` does not apply.
- The convenience secret for development exists only in the `dev` profile (`application-dev.properties`) and in `docker-compose.yml`; the `prod` profile has no default.
