# Configurazione

La configurazione segue il fattore III del 12-Factor: **tutto ciò che cambia tra ambienti arriva da variabili d'ambiente** con un default adatto allo sviluppo locale.

## File di proprietà (`Codice/app/src/main/resources`)

### `application.properties` (comune)
```properties
spring.application.name=hackhub
spring.profiles.active=${SPRING_PROFILES_ACTIVE:dev}
server.port=${PORT:8080}
spring.datasource.url=${DB_URL:jdbc:postgresql://localhost:5432/hackhub}
spring.datasource.username=${DB_USERNAME:hackhub}
spring.datasource.password=${DB_PASSWORD:hackhub}
spring.jpa.database-platform=org.hibernate.dialect.PostgreSQLDialect
jwt.secret=${JWT_SECRET}          # nessun default: obbligatorio fuori da dev
jwt.expiration=${JWT_EXPIRATION:86400000}
app.cors.allowed-origins=${ALLOWED_ORIGINS:http://localhost:4200}
```

### Profili

| Impostazione | `dev` (`application-dev.properties`) | `prod` (`application-prod.properties`) |
| :--- | :--- | :--- |
| JWT secret | default di comodo (`JWT_SECRET` lo sovrascrive) | nessun default: `JWT_SECRET` obbligatorio |
| Schema DB | `ddl-auto=update` | `ddl-auto=validate` |
| Flyway | disabilitato | abilitato (`spring-boot-starter-flyway`), `classpath:db/migration`, `baseline-on-migrate=true` |
| SQL nei log | `show-sql=true`, `format_sql=true` | disabilitato |
| Actuator | tutti gli endpoint, `health.show-details=always` | solo `health`, `show-details=never` |
| Log | `hackhub=DEBUG`, `org.hibernate.SQL=DEBUG` | `root=WARN`, `hackhub=INFO`, pattern su una riga |
| HikariCP | default | `max 10`, `min-idle 2`, timeout 30 s, idle 10 min, max-lifetime 30 min, pool `HackHubPool` |

> Su **Railway** e **Kubernetes** il profilo configurato è `dev` (ConfigMap e variabili Railway): lo schema è gestito da Hibernate. `docker-compose.prod.yml` usa `prod`: su un database vuoto Flyway applica `V1__initial_schema.sql` e Hibernate valida lo schema.

`META-INF/additional-spring-configuration-metadata.json` documenta le proprietà personalizzate (`jwt.*`, `app.cors.*`) per l'autocompletamento nell'IDE.

## Variabili d'ambiente

### Backend
| Variabile | Default | Descrizione |
| :--- | :--- | :--- |
| `SPRING_PROFILES_ACTIVE` | `dev` | `dev` oppure `prod` |
| `PORT` | `8080` | Porta HTTP (Railway la inietta) |
| `DB_URL` | `jdbc:postgresql://localhost:5432/hackhub` | URL JDBC |
| `DB_USERNAME` | `hackhub` | Utente DB |
| `DB_PASSWORD` | `hackhub` | Password DB |
| `JWT_SECRET` | solo in `dev`: `hackhub-dev-secret-key-min-32-chars!!` | Chiave HMAC, almeno 32 byte (consigliati 64 caratteri casuali: `openssl rand -base64 64`). Se manca o è più corta, l'avvio si ferma con un messaggio esplicito |
| `JWT_EXPIRATION` | `86400000` | Durata del token in ms (24 h) |
| `ALLOWED_ORIGINS` | `http://localhost:4200` | Origini CORS separate da virgola, senza `/` finale |

### Frontend (container Nginx)
| Variabile | Esempio | Descrizione |
| :--- | :--- | :--- |
| `BACKEND_URL` | `http://backend:8080` | Destinazione di `proxy_pass` per `/api/`, sostituita da `envsubst` all'avvio |
| `PORT` | `8080` | Porta di ascolto di Nginx (Railway la inietta) |

### Fuso orario
L'immagine del backend imposta `TZ=Europe/Rome` e `-Duser.timezone=Europe/Rome`: le date degli hackathon (senza fuso) sono confrontate con l'ora italiana.

### Solo `docker-compose.prod.yml`
| Variabile | Obbligatoria | Note |
| :--- | :-: | :--- |
| `DB_NAME` | ✅ | Nome del database (usato anche in `DB_URL`) |
| `DB_USERNAME`, `DB_PASSWORD` | ✅ | |
| `JWT_SECRET` | ✅ | nessun default |
| `ALLOWED_ORIGINS` | ✅ | |
| `JWT_EXPIRATION` | ❌ | default 86400000 |
| `BACKEND_URL` | ❌ | default `http://backend:8080` |

## Template `.env`
```bash
cp .env.example.env .env
```
`.env`, `.env.local`, `.env.*.local` sono in `.gitignore`.

> Il `docker-compose.yml` di sviluppo legge da `.env` solo `JWT_SECRET` e `JWT_EXPIRATION` (con default). Le credenziali del DB sono scritte direttamente nel file (`hackhub/hackhub`).
