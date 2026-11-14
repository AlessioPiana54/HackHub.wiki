# Deploy

Ambienti supportati:

| Ambiente | File | Profilo Spring | URL |
| :--- | :--- | :--- | :--- |
| Docker Compose (sviluppo) | `docker-compose.yml` | `dev` (default) | `http://localhost:4200` |
| Docker Compose (produzione) | `docker-compose.prod.yml` | `prod` | `http://<host>` (porta 80) |
| Railway (cloud) | Dockerfile dei due servizi | `dev` | `https://hackhub-frontend-production.up.railway.app` |
| Kubernetes / Minikube | `k8s/*.yaml` | `dev` | `minikube service frontend -n hackhub` |

## Immagini Docker

**Backend** (`Codice/app/Dockerfile`)
1. `eclipse-temurin:21-jdk-alpine`: `mvnw dependency:go-offline` (layer di cache), poi `mvnw clean package -DskipTests`.
2. `eclipse-temurin:21-jre-alpine` con `tzdata` e `TZ=Europe/Rome`: `java -XX:TieredStopAtLevel=1 -Duser.timezone=Europe/Rome -jar app.jar`, `EXPOSE 8080`.

**Frontend** (`Codice/frontend/Dockerfile`)
1. `node:22-alpine`: `npm ci` + build di produzione.
2. `nginx:alpine`: copia `dist/frontend`, template `nginx.conf`, `entrypoint.sh` (envsubst di `BACKEND_URL` e `PORT`, default 8080).

## Docker Compose — sviluppo

```mermaid
graph TD
    User((Browser)) -->|localhost:4200| FE
    subgraph hackhub-network
        FE[frontend · Nginx :8080]
        BE[backend · Spring :8080]
        DB[(postgres:15-alpine :5432)]
    end
    FE -->|/api/* → http://backend:8080| BE
    BE -->|JDBC| DB
```
Dettagli in [Installazione](Installazione-e-Sviluppo-Locale).

## Docker Compose — produzione

```bash
cp .env.example.env .env    # compila DB_NAME, DB_USERNAME, DB_PASSWORD, JWT_SECRET, ALLOWED_ORIGINS
docker compose -f docker-compose.prod.yml up -d --build
```

Differenze rispetto al Compose di sviluppo:
- `SPRING_PROFILES_ACTIVE=prod` → Flyway + `ddl-auto=validate`;
- variabili obbligatorie con sintassi `${VAR:?messaggio}` (il compose si ferma se mancano);
- **porte del DB e del backend non esposte all'host** (`expose`), viene pubblicata solo la `80 → 8080` del frontend;
- healthcheck sul backend (`wget /actuator/health`, `start_period: 60s`); il frontend parte quando il backend è *healthy*;
- `restart: always`;
- limiti di risorse: postgres 1 CPU / 512 MB, backend 2 CPU / 768 MB, frontend 0.5 CPU / 128 MB.

TLS non è gestito dal Compose: va messo davanti un reverse proxy o un load balancer con terminazione HTTPS, che imposti `X-Forwarded-Proto: https`. A quel punto Nginx invia anche l'header HSTS.

## Railway

```mermaid
graph TD
    User((Browser)) -->|HTTPS| Edge[Railway Edge]
    Edge --> FE[HackHub-Frontend · Nginx :8080]
    FE -->|rete privata *.railway.internal| BE[HackHub-Backend · Spring :8080]
    BE -->|JDBC| DB[(PostgreSQL Railway)]
```

Tre servizi: **PostgreSQL**, **Backend** (Root Directory `Codice/app`), **Frontend** (Root Directory `Codice/frontend`).

**Variabili del backend**

| Variabile | Valore |
| :--- | :--- |
| `SPRING_PROFILES_ACTIVE` | `dev` |
| `DB_URL` | `jdbc:postgresql://${{Postgres.PGHOST}}:5432/${{Postgres.PGDATABASE}}` |
| `DB_USERNAME` | `${{Postgres.PGUSER}}` |
| `DB_PASSWORD` | `${{Postgres.PGPASSWORD}}` |
| `JWT_SECRET` | stringa casuale ≥ 64 caratteri |
| `JWT_EXPIRATION` | `86400000` |
| `ALLOWED_ORIGINS` | URL pubblico del frontend (con `https://`, senza `/` finale) |

**Variabili del frontend**: `BACKEND_URL=http://<nome-backend>.railway.internal:8080` (Settings → Networking → Private Networking del backend).

Note:
- Railway inietta `PORT`: sia il backend (`server.port=${PORT:8080}`) sia Nginx (`listen ${PORT}`) la rispettano.
- Railway termina TLS e imposta `X-Forwarded-Proto: https`, quindi Nginx invia l'header HSTS.
- Il frontend raggiunge il backend sulla rete privata; il backend ha anche un URL pubblico (`hackhub-backend-production.up.railway.app`), che serve solo se si chiamano le API direttamente.

## Kubernetes (Minikube)

```mermaid
graph TD
    User((Browser)) -->|NodePort 30080| FE[Deployment frontend]
    subgraph Namespace hackhub
        FE -->|Service backend:8080| BE[Deployment backend]
        BE -->|Service postgres:5432| DB[(Deployment postgres + PVC 1Gi)]
    end
```

| Manifest | Contenuto |
| :--- | :--- |
| `01-namespace.yaml` | namespace `hackhub` |
| `02-secrets.yaml.example` | template del Secret `hackhub-secrets` (`DB_PASSWORD`, `JWT_SECRET`); da copiare in `02-secrets.yaml` (in `.gitignore`). Ha estensione `.example`, quindi `kubectl apply -f k8s/` non lo applica |
| `03-configmap.yaml` | ConfigMap `hackhub-config`: `SPRING_PROFILES_ACTIVE=dev`, `DB_URL`, `DB_USERNAME`, `JWT_EXPIRATION`, `ALLOWED_ORIGINS=http://localhost`, `BACKEND_URL=http://backend:8080` |
| `04-postgres.yaml` | PVC 1Gi + **Deployment** `postgres:15-alpine` (readiness `pg_isready`) + Service ClusterIP |
| `05-backend.yaml` | Deployment `hackhub-backend:latest` (`imagePullPolicy: Never`), env da ConfigMap e Secret, readiness `GET /actuator/health` (delay 30 s) + Service |
| `06-frontend.yaml` | Deployment `hackhub-frontend:latest` + Service **NodePort 30080** |

```powershell
minikube start --driver=docker
minikube docker-env | Invoke-Expression          # bash: eval $(minikube docker-env)
docker build -t hackhub-backend:latest ./Codice/app
docker build -t hackhub-frontend:latest ./Codice/frontend
cp k8s/02-secrets.yaml.example k8s/02-secrets.yaml  # e modifica i valori
kubectl apply -f k8s/
kubectl get pods -n hackhub
minikube service frontend -n hackhub
```

Pulizia: `kubectl delete namespace hackhub` · `minikube stop`.

Note:
- Le immagini sono costruite **dentro il Docker di Minikube** (`imagePullPolicy: Never`). In alternativa si possono usare quelle pubblicate su GHCR dalla CI (`ghcr.io/<owner>/hackhub-{backend,frontend}:latest` oppure `:<sha del commit>`), cambiando `image` e `imagePullPolicy`.
- Postgres è un **Deployment** con un PVC `ReadWriteOnce` e una replica, adatto a un ambiente locale.
- Il backend gira con una replica, coerente con lo scheduler interno (vedi [Scelte di progetto](Scelte-di-Progetto-e-Note#scheduler-a-istanza-singola)).
