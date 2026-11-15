# Deployment

The application runs locally. Supported environments:

| Environment | File | Spring profile | URL |
| :--- | :--- | :--- | :--- |
| Docker Compose (development) | `docker-compose.yml` | `dev` (default) | `http://localhost:4200` |
| Docker Compose (production) | `docker-compose.prod.yml` | `prod` | `http://<host>` (port 80) |
| Kubernetes / Minikube | `k8s/*.yaml` | `dev` | `minikube service frontend -n hackhub` |

## Docker images

**Backend** (`Codice/app/Dockerfile`)
1. `eclipse-temurin:21-jdk-alpine`: `mvnw dependency:go-offline` (cache layer), then `mvnw clean package -DskipTests`.
2. `eclipse-temurin:21-jre-alpine` with `tzdata` and `TZ=Europe/Rome`: `java -XX:TieredStopAtLevel=1 -Duser.timezone=Europe/Rome -jar app.jar`, `EXPOSE 8080`.

**Frontend** (`Codice/frontend/Dockerfile`)
1. `node:22-alpine`: `npm ci` + production build.
2. `nginx:alpine`: copies `dist/frontend`, the `nginx.conf` template, `entrypoint.sh` (envsubst of `BACKEND_URL` and `PORT`, default 8080).

## Docker Compose — development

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
Details in [Installation](Installation-and-Local-Development).

## Docker Compose — production

```bash
cp .env.example.env .env    # fill in DB_NAME, DB_USERNAME, DB_PASSWORD, JWT_SECRET, ALLOWED_ORIGINS
docker compose -f docker-compose.prod.yml up -d --build
```

Differences from the development Compose:
- `SPRING_PROFILES_ACTIVE=prod` → Flyway + `ddl-auto=validate`;
- required variables with the `${VAR:?message}` syntax (compose stops if they are missing);
- **DB and backend ports not exposed to the host** (`expose`); only the frontend's `80 → 8080` is published;
- healthcheck on the backend (`wget /actuator/health`, `start_period: 60s`); the frontend starts when the backend is *healthy*;
- `restart: always`;
- resource limits: postgres 1 CPU / 512 MB, backend 2 CPU / 768 MB, frontend 0.5 CPU / 128 MB.

TLS is not handled by Compose: put a reverse proxy or load balancer with HTTPS termination in front of it, setting `X-Forwarded-Proto: https`. Nginx then also sends the HSTS header.

## Kubernetes (Minikube)

```mermaid
graph TD
    User((Browser)) -->|NodePort 30080| FE[Deployment frontend]
    subgraph Namespace hackhub
        FE -->|Service backend:8080| BE[Deployment backend]
        BE -->|Service postgres:5432| DB[(Deployment postgres + PVC 1Gi)]
    end
```

| Manifest | Contents |
| :--- | :--- |
| `01-namespace.yaml` | namespace `hackhub` |
| `02-secrets.yaml.example` | template of the `hackhub-secrets` Secret (`DB_PASSWORD`, `JWT_SECRET`); copy it to `02-secrets.yaml` (in `.gitignore`). It has the `.example` extension, so `kubectl apply -f k8s/` does not apply it |
| `03-configmap.yaml` | ConfigMap `hackhub-config`: `SPRING_PROFILES_ACTIVE=dev`, `DB_URL`, `DB_USERNAME`, `JWT_EXPIRATION`, `ALLOWED_ORIGINS=http://localhost`, `BACKEND_URL=http://backend:8080` |
| `04-postgres.yaml` | PVC 1Gi + **Deployment** `postgres:15-alpine` (readiness `pg_isready`) + ClusterIP Service |
| `05-backend.yaml` | Deployment `hackhub-backend:latest` (`imagePullPolicy: Never`), env from ConfigMap and Secret, readiness `GET /actuator/health` (30 s delay) + Service |
| `06-frontend.yaml` | Deployment `hackhub-frontend:latest` + **NodePort 30080** Service |

```powershell
minikube start --driver=docker
minikube docker-env | Invoke-Expression          # bash: eval $(minikube docker-env)
docker build -t hackhub-backend:latest ./Codice/app
docker build -t hackhub-frontend:latest ./Codice/frontend
cp k8s/02-secrets.yaml.example k8s/02-secrets.yaml  # and edit the values
kubectl apply -f k8s/
kubectl get pods -n hackhub
minikube service frontend -n hackhub
```

Cleanup: `kubectl delete namespace hackhub` · `minikube stop`.

Notes:
- The images are built **inside Minikube's Docker** (`imagePullPolicy: Never`). Alternatively you can use the ones published to GHCR by CI (`ghcr.io/<owner>/hackhub-{backend,frontend}:latest` or `:<commit sha>`), changing `image` and `imagePullPolicy`.
- Postgres is a **Deployment** with a `ReadWriteOnce` PVC and one replica, suitable for a local environment.
- The backend runs with one replica, consistent with the internal scheduler (see [Design decisions](Design-Decisions-and-Notes#single-instance-scheduler)).
