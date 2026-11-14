# Sicurezza e autenticazione

## Panoramica

```mermaid
sequenceDiagram
    participant C as Client
    participant F as JwtAuthFilter
    participant SC as SecurityFilterChain
    participant CT as Controller (AbstractController)
    C->>F: Authorization: Bearer <jwt>
    alt token valido (firma + scadenza)
        F->>F: SecurityContext = (userId, ROLE_<ruolo>)
    else token assente o non valido
        F->>F: nessuna autenticazione
    end
    F->>SC: authorizeHttpRequests
    alt endpoint pubblico o utente autenticato
        SC->>CT: inoltra
        CT->>CT: getAuthenticatedUser(header) → User dal DB
    else non autenticato
        SC-->>C: 401 {"message":"Utente non autenticato."}
    end
```

## JWT
Implementazione: `Infrastructure/Utils/JwtService` (JJWT 0.12.3), configurato da `JwtProperties` (`jwt.secret`, `jwt.expiration`).

| Elemento | Valore |
| :--- | :--- |
| Algoritmo | HMAC-SHA (`Keys.hmacShaKeyFor(secret)`): HS256/384/512 a seconda della lunghezza del secret |
| Secret | obbligatorio, **almeno 32 byte**; consigliati 64 caratteri casuali (`openssl rand -base64 64`). All'avvio `JwtService` verifica il secret e, se manca o è troppo corto, si ferma con un messaggio esplicito (`JWT_SECRET non configurato...` / `JWT_SECRET troppo corto...`) |
| `sub` | ID utente (UUID) |
| Claim | `ruolo`, `nome`, `cognome`, `email` |
| `iat` / `exp` | emissione / scadenza (`JWT_EXPIRATION`, default `86400000` ms = 24 h) |
| Validità | `isTokenValid` verifica firma e `exp > now` |

Il frontend legge il payload per mostrare subito l'utente e poi chiama `/api/users/me` per riallinearsi al server. In questo modo il ruolo mostrato è sempre quello attuale, anche dopo una creazione di team, un invito accettato o una cessione di leadership (il claim `ruolo` nel token è quello del momento del login).

**Logout**: il token viene cancellato dal client; il backend è stateless e non tiene una lista di revoca (vedi [Scelte di progetto](Scelte-di-Progetto-e-Note)).

## `SecurityConfig`

```java
http.cors(...)
    .csrf(disable)                       // API stateless con Bearer token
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
  - 401 = token mancante o non valido, oppure credenziali errate al login;
  - 403 = utente autenticato ma operazione non consentita.

  Sul 401 il frontend pulisce la sessione e torna al login.
- **Autorizzazione**: i permessi sono controllati nei servizi, confrontando ID e ruolo letti dal DB (vedi [Ruoli e permessi](Ruoli-e-Permessi)). I controller rivalidano il token in `AbstractController.getAuthenticatedUser` e verificano che l'utente esista ancora.

## Protezione dei dati
- `User.password` è annotata `@JsonIgnore`: l'hash BCrypt non compare mai in una risposta JSON.
- Le API restituiscono solo DTO (anche la valutazione: `ValutazioneDTO`), mai entità JPA.
- Endpoint con dati riservati:
  - `/submissions/hackathon/{id}`: solo staff dell'hackathon;
  - `/users/by-role`: solo organizzatori e solo per giudici e mentori;
  - `/segnalazioni`: filtrate per ruolo;
  - `/support-requests`: solo mentori dell'hackathon o membri del team.
- Login: stesso codice (401) e stesso messaggio per email inesistente e password errata.

## Validazione dei link
`LinkStrategy.hostMatches(url, dominio)` analizza l'URL con `java.net.URI` e accetta solo:
- schema `http` o `https`;
- host uguale al dominio (`github.com`, `meet.google.com`, `webex.com`) o a un suo sottodominio.

Vengono quindi rifiutati domini che contengono il nome solo nel percorso o nella query (`https://evil.example/?github.com`), domini "simili" (`github.com.evil.example`, `notgithub.com`) e schemi come `javascript:`.

## CORS
`corsConfigurationSource()`:
- origini: `app.cors.allowed-origins` = `${ALLOWED_ORIGINS:http://localhost:4200}`, separate da virgola;
- metodi: `GET, POST, PUT, PATCH, DELETE, OPTIONS`;
- header consentiti: `Authorization, Content-Type, x-auth-token`; header esposto: `x-auth-token`;
- `allowCredentials = true`.

Se il frontend passa dal proxy Nginx (stessa origine) il CORS non entra in gioco. Serve quando il browser chiama direttamente il backend.

## Password
`Infrastructure/Utils/PasswordHasher` → `BCryptPasswordEncoder` (sale incluso, costo 10). Il form di registrazione Angular richiede la conferma della password (`passwordMatchValidator`).

## Header di sicurezza (Nginx)
`Codice/frontend/nginx.conf`:

| Header | Valore |
| :--- | :--- |
| `Content-Security-Policy` | `default-src 'self' 'unsafe-eval'; script-src 'self' 'unsafe-inline' 'unsafe-eval'; style-src 'self' 'unsafe-inline' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data: https:; connect-src 'self';` |
| `Strict-Transport-Security` | `max-age=31536000; includeSubDomains`, inviato **solo** quando il proxy davanti imposta `X-Forwarded-Proto: https` (Railway, load balancer); su HTTP semplice l'header non viene inviato |
| `X-Frame-Options` | `SAMEORIGIN` |
| `X-Content-Type-Options` | `nosniff` |
| `Referrer-Policy` | `strict-origin-when-cross-origin` |

`img-src` consente le immagini `https:`, così i loghi degli hackathon possono stare su domini esterni.

## PWA e dati sul dispositivo
Al logout (`AuthService.clearAuth`) vengono svuotate le cache "dati" del service worker (`ngsw:*:data:*`), cioè le risposte `/api` salvate per l'uso offline. Chi usa lo stesso dispositivo dopo non vede quindi i dati dell'utente precedente. Le cache dell'app shell (JS/CSS) restano, perché non contengono dati personali.

## Segreti
- Locale: `.env` (ignorato da git), template `.env.example.env`.
- Kubernetes: `k8s/02-secrets.yaml` (in `.gitignore`), template `k8s/02-secrets.yaml.example`, che `kubectl apply -f k8s/` non applica.
- Railway: variabili del servizio.
- Il secret di comodo per lo sviluppo esiste solo nel profilo `dev` (`application-dev.properties`) e in `docker-compose.yml`; il profilo `prod` non ha default.
