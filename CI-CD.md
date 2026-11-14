# CI/CD

Pipeline GitHub Actions: `.github/workflows/ci.yml` — **"CI/CD Pipeline"**.

**Trigger**: `push` e `pull_request` sul branch `main`.

```mermaid
graph LR
    P[push / PR su main] --> B[backend-ci<br/>JDK 21 · mvnw clean verify]
    P --> F[frontend-ci<br/>Node 22 · npm ci · test · build prod]
    B --> D{push su main?}
    F --> D
    D -->|sì| DP[docker-publish<br/>build & push su GHCR]
    D -->|no: PR| X[fine]
```

## Job

### `backend-ci` — Backend: build e test
- `working-directory: Codice/app`
- `actions/setup-java@v4` (Temurin 21, cache Maven)
- `chmod +x mvnw` → `./mvnw clean verify` (compilazione, test JUnit, report di coverage JaCoCo)

### `frontend-ci` — Frontend: build
- `working-directory: Codice/frontend`
- `actions/setup-node@v4` (Node **22**, cache npm su `package-lock.json`)
- `npm ci`
- `npm test -- --watch=false --browsers=ChromeHeadless`
- `npm run build -- --configuration production`

### `docker-publish` — immagini Docker
- `needs: [backend-ci, frontend-ci]`
- solo se `github.ref == 'refs/heads/main' && github.event_name == 'push'`
- permessi: `contents: read`, `packages: write`
- login su `ghcr.io` con `GITHUB_TOKEN`
- l'owner del repository viene convertito in minuscolo (richiesto da GHCR)
- `docker/build-push-action@v6`, due tag per immagine:
  - `ghcr.io/<owner>/hackhub-backend:latest` e `:<sha del commit>`
  - `ghcr.io/<owner>/hackhub-frontend:latest` e `:<sha del commit>`

## Note
- Il tag con lo SHA del commit permette di risalire all'immagine esatta di una versione e di tornare indietro; `latest` punta sempre all'ultimo push su `main`.
- La pipeline non esegue alcun deploy: pubblica solo le immagini, che si possono usare per esempio su Kubernetes al posto di quelle costruite in locale.
- Node 22 è usato sia in CI sia nel Dockerfile del frontend.
