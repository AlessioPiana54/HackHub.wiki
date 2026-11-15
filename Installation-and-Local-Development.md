# Installation and local development

## Prerequisites

| Mode | Requires |
| :--- | :--- |
| Docker Compose | Docker Desktop |
| Without Docker | Java 21 (JDK), Node.js 22, npm, PostgreSQL 15 |

## Option A — Docker Compose (recommended)

```bash
git clone https://github.com/AlessioPiana54/HackHub.git
cd HackHub
cp .env.example.env .env
docker compose up --build -d
docker compose ps
```

| Service | Container | Host port → container |
| :--- | :--- | :--- |
| PostgreSQL | `hackhub-postgres` | `5432 → 5432` (volume `postgres_data`, healthcheck `pg_isready`) |
| Backend | `hackhub-backend` | `8080 → 8080` (starts when postgres is *healthy*) |
| Frontend | `hackhub-frontend` | `4200 → 8080` |

Open **http://localhost:4200** and log in with the [test credentials](Home#test-credentials).

```bash
docker compose logs -f backend    # logs
docker compose down               # stop
docker compose down -v            # stop + delete the DB (on restart the seeder recreates the users)
```

## Option B — Separate services

### 1. Database
```bash
docker compose up postgres -d
# or a local PostgreSQL with db/user/password = hackhub
```

### 2. Backend
```bash
cd Codice/app
./mvnw spring-boot:run          # Windows: mvnw.cmd spring-boot:run
```
- Runs with the `dev` profile: Hibernate creates or updates the tables.
- `DataSeeder` (`ApplicationRunner`) inserts the 6 test users **only if** the `users` table is empty.
- API at `http://localhost:8080`, Swagger at `http://localhost:8080/swagger-ui/index.html`.

### 3. Frontend
```bash
cd Codice/frontend
npm install
npm start                       # ng serve + proxy /api → localhost:8080
```
App at `http://localhost:4200`.

## Trying a full cycle in a few minutes

Dates must satisfy `now ≤ inizioIscrizioni < scadenzaIscrizioni ≤ dataInizio < dataFine`, and the scheduler advances **one state per minute**:

1. Log in as `mario@hackhub.it` → create a hackathon with:
   - `inizioIscrizioni` = now + 1 minute
   - `scadenzaIscrizioni` = now + 5 minutes
   - `dataInizio` = now + 5 minutes
   - `dataFine` = now + 15 minutes
   - judge Giovanni Bianchi, mentor Paolo Gialli
2. Log in as `utente1@hackhub.it` → create a team, invite `utente2@hackhub.it`.
3. When the hackathon is `IN_ISCRIZIONE` → the leader registers the team.
4. When it is `IN_CORSO` → a member submits an `https://github.com/...` link from the *Sottomissione* (Submission) tab and can ask for support from the *Supporto* (Support) tab; the mentor proposes the call.
5. After `dataFine` → `IN_VALUTAZIONE`: log in as `giudice@hackhub.it` → *Valuta progetto* (Evaluate project) and *Chiudi valutazione* (Close evaluation).
6. Log in as the organizer → *Hackathon Organizzati* (Organized hackathons) in the sidebar → *Classifica* (Leaderboard) tab → **Proclama vincitore** (Announce winner).

> The backend container uses Italian time (`TZ=Europe/Rome`). If you run the backend without Docker, the machine's time zone applies.

## Testing the PWA
With `ng serve` the service worker is disabled. To try it:
```bash
cd Codice/frontend
npm run build -- --configuration production
npx http-server dist/frontend -p 4200
```
Then Chrome → DevTools → *Application* → *Service Workers* / *Manifest*.
Note: `http-server` does not proxy `/api`. To try the PWA with the APIs, use the frontend container (`docker compose up`), which serves the production build through Nginx.

## Structure for developers

| I want to… | Where to work |
| :--- | :--- |
| Add an endpoint | `Presentation/Controllers` (extend `AbstractController`) + validator + method in the service interface in `Application/Services/Interfaces` + implementation |
| Add a business rule | the service in `Application/Services`; throw `BusinessRuleException` / `UnauthorizedOperationException` / `EntityNotFoundException` |
| Add a link platform | new `@Component implements LinkStrategy` in `Application/Strategies` |
| Change the DB schema | entity in `Core/POJO_Entities` **and** a new migration `db/migration/V<n>__description.sql` (in prod Hibernate only validates) |
| New frontend page | component in the matching `features/` module + route in the `*-routing.module.ts` |
