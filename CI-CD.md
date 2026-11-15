# CI/CD

GitHub Actions pipeline: `.github/workflows/ci.yml` — **"CI/CD Pipeline"**.

**Triggers**: `push` and `pull_request` on the `main` branch.

```mermaid
graph LR
    P[push / PR on main] --> B[backend-ci<br/>JDK 21 · mvnw clean verify]
    P --> F[frontend-ci<br/>Node 22 · npm ci · test · build prod]
    B --> D{push on main?}
    F --> D
    D -->|yes| DP[docker-publish<br/>build & push to GHCR]
    D -->|no: PR| X[end]
```

## Jobs

### `backend-ci` — Backend: build and test
- `working-directory: Codice/app`
- `actions/setup-java@v4` (Temurin 21, Maven cache)
- `chmod +x mvnw` → `./mvnw clean verify` (compilation, JUnit tests, JaCoCo coverage report)

### `frontend-ci` — Frontend: build
- `working-directory: Codice/frontend`
- `actions/setup-node@v4` (Node **22**, npm cache on `package-lock.json`)
- `npm ci`
- `npm test -- --watch=false --browsers=ChromeHeadless`
- `npm run build -- --configuration production`

### `docker-publish` — Docker images
- `needs: [backend-ci, frontend-ci]`
- only if `github.ref == 'refs/heads/main' && github.event_name == 'push'`
- permissions: `contents: read`, `packages: write`
- login to `ghcr.io` with `GITHUB_TOKEN`
- the repository owner is converted to lowercase (required by GHCR)
- `docker/build-push-action@v6`, two tags per image:
  - `ghcr.io/<owner>/hackhub-backend:latest` and `:<commit sha>`
  - `ghcr.io/<owner>/hackhub-frontend:latest` and `:<commit sha>`

## Notes
- The commit-SHA tag lets you trace the exact image of a version and roll back; `latest` always points to the last push on `main`.
- The pipeline does not deploy anything: it only publishes the images, which can be used for example on Kubernetes instead of locally built ones.
- Node 22 is used both in CI and in the frontend Dockerfile.
