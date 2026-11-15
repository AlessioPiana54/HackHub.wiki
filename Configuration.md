# Configuration

Configuration follows factor III of the 12-Factor App: **everything that changes between environments comes from environment variables**, with a default suited to local development.

## Property files (`Codice/app/src/main/resources`)

### `application.properties` (shared)
```properties
spring.application.name=hackhub
spring.profiles.active=${SPRING_PROFILES_ACTIVE:dev}
server.port=${PORT:8080}
spring.datasource.url=${DB_URL:jdbc:postgresql://localhost:5432/hackhub}
spring.datasource.username=${DB_USERNAME:hackhub}
spring.datasource.password=${DB_PASSWORD:hackhub}
spring.jpa.database-platform=org.hibernate.dialect.PostgreSQLDialect
jwt.secret=${JWT_SECRET}          # no default: required outside dev
jwt.expiration=${JWT_EXPIRATION:86400000}
app.cors.allowed-origins=${ALLOWED_ORIGINS:http://localhost:4200}
```

### Profiles

| Setting | `dev` (`application-dev.properties`) | `prod` (`application-prod.properties`) |
| :--- | :--- | :--- |
| JWT secret | convenience default (`JWT_SECRET` overrides it) | no default: `JWT_SECRET` required |
| DB schema | `ddl-auto=update` | `ddl-auto=validate` |
| Flyway | disabled | enabled (`spring-boot-starter-flyway`), `classpath:db/migration`, `baseline-on-migrate=true` |
| SQL in logs | `show-sql=true`, `format_sql=true` | disabled |
| Actuator | all endpoints, `health.show-details=always` | `health` only, `show-details=never` |
| Logging | `hackhub=DEBUG`, `org.hibernate.SQL=DEBUG` | `root=WARN`, `hackhub=INFO`, single-line pattern |
| HikariCP | default | `max 10`, `min-idle 2`, timeout 30 s, idle 10 min, max-lifetime 30 min, pool `HackHubPool` |

> On **Kubernetes** the configured profile is `dev` (ConfigMap): the schema is managed by Hibernate. `docker-compose.prod.yml` uses `prod`: on an empty database Flyway applies `V1__initial_schema.sql` and Hibernate validates the schema.

`META-INF/additional-spring-configuration-metadata.json` documents the custom properties (`jwt.*`, `app.cors.*`) for IDE autocompletion.

## Environment variables

### Backend
| Variable | Default | Description |
| :--- | :--- | :--- |
| `SPRING_PROFILES_ACTIVE` | `dev` | `dev` or `prod` |
| `PORT` | `8080` | Backend HTTP port |
| `DB_URL` | `jdbc:postgresql://localhost:5432/hackhub` | JDBC URL |
| `DB_USERNAME` | `hackhub` | DB user |
| `DB_PASSWORD` | `hackhub` | DB password |
| `JWT_SECRET` | `dev` only: `hackhub-dev-secret-key-min-32-chars!!` | HMAC key, at least 32 bytes (64 random characters recommended: `openssl rand -base64 64`). If it is missing or shorter, startup stops with an explicit message |
| `JWT_EXPIRATION` | `86400000` | Token lifetime in ms (24 h) |
| `ALLOWED_ORIGINS` | `http://localhost:4200` | Comma-separated CORS origins, without a trailing `/` |

### Frontend (Nginx container)
| Variable | Example | Description |
| :--- | :--- | :--- |
| `BACKEND_URL` | `http://backend:8080` | `proxy_pass` target for `/api/`, substituted by `envsubst` at startup |
| `PORT` | `8080` | Nginx listening port |

### Time zone
The backend image sets `TZ=Europe/Rome` and `-Duser.timezone=Europe/Rome`: hackathon dates (without a time zone) are compared with Italian time.

### `docker-compose.prod.yml` only
| Variable | Required | Notes |
| :--- | :-: | :--- |
| `DB_NAME` | ✅ | Database name (also used in `DB_URL`) |
| `DB_USERNAME`, `DB_PASSWORD` | ✅ | |
| `JWT_SECRET` | ✅ | no default |
| `ALLOWED_ORIGINS` | ✅ | |
| `JWT_EXPIRATION` | ❌ | default 86400000 |
| `BACKEND_URL` | ❌ | default `http://backend:8080` |

## `.env` template
```bash
cp .env.example.env .env
```
`.env`, `.env.local`, `.env.*.local` are in `.gitignore`.

> The development `docker-compose.yml` reads only `JWT_SECRET` and `JWT_EXPIRATION` (with defaults) from `.env`. The DB credentials are written directly in the file (`hackhub/hackhub`).
