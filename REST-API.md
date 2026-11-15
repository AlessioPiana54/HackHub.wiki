# REST API

- **Base path**: `/api`
- **Format**: JSON. Dates are ISO-8601 `LocalDateTime` values without a time zone (e.g. `"2026-12-01T09:00:00"`), interpreted as Italian time (`Europe/Rome`).
- **Authentication**: `Authorization: Bearer <jwt>` header on all endpoints except the public ones (see [Security](Security-and-Authentication)).
- **Interactive documentation**: Swagger UI at `/swagger-ui/index.html`, OpenAPI spec at `/v3/api-docs` (springdoc).
- **Errors**: body `{ "message": "..." }` (`MessageResponse`). Codes: 400 rule or validation violated, 401 not authenticated or wrong credentials, 403 operation not allowed for the role, 404 resource does not exist (details in [Validation and error handling](Validation-and-Error-Handling)).

Auth legend: 🌐 public · 🔒 token required.

---

## Auth — `AuthController` (`/api/auth`)

### `POST /api/auth/register` 🌐
Request (`RegisterRequest`):
```json
{ "nome": "Anna", "cognome": "Neri", "email": "anna@example.com", "password": "Segreta1!" }
```
Validation: all fields required, email matching `^[A-Za-z0-9+_.-]+@[A-Za-z0-9.-]+$`.
Response 200 (`AuthResponse`): it also logs the user in.
```json
{ "token": "eyJ...", "user": { "id": "uuid", "nome": "Anna", "cognome": "Neri", "email": "anna@example.com", "ruolo": "UTENTE_SENZA_TEAM" } }
```
Errors: 400 email already registered.

### `POST /api/auth/login` 🌐
Request (`LoginRequest`): `{ "email": "...", "password": "..." }` → 200 `AuthResponse`.
Errors: **401** `"Credenziali non valide."` (Invalid credentials), both for a non-existent email and for a wrong password. The response does not reveal which emails are registered.

### `POST /api/auth/logout` 🔒
Stateless JWT: the server keeps no sessions, so it answers 200 `{ "message": "Logout effettuato con successo." }` (Logout successful) and the client deletes the token.

---

## Users — `UserController` (`/api/users`)

| Method | Path | Description | Body | Response |
| :--- | :--- | :--- | :--- | :--- |
| GET | `/users/me` 🔒 | Profile of the authenticated user (role refreshed from the DB) | — | `UserDTO` |
| PUT | `/users/me` 🔒 | Updates first/last name (empty fields are ignored) | `{ "nome", "cognome" }` | `UserDTO` |
| GET | `/users/by-role/{ruolo}` 🔒 ORG | Judges or mentors to choose from for a new hackathon | — | `UserDTO[]` |

`UserDTO`: `id, nome, cognome, email, ruolo`. The `password` field is never serialized.
`/by-role`: `ORGANIZZATORE` only (otherwise 403) and only with `ruolo` = `GIUDICE` or `MENTORE` (otherwise 400).

---

## Hackathons — `HackathonController` (`/api/hackathons`)

| Method | Path | Auth | Description | Response |
| :--- | :--- | :--- | :--- | :--- |
| GET | `/hackathons` | 🔒 | All hackathons | `HackathonSummaryDTO[]` |
| GET | `/hackathons/{hackathonId}` | 🔒 | Detail | `HackathonSummaryDTO` |
| POST | `/hackathons` | 🔒 ORG | Creates a hackathon | `HackathonSummaryDTO` |
| GET | `/hackathons/my` | 🔒 | Hackathons the user's team is registered for | `HackathonSummaryDTO[]` |
| GET | `/hackathons/judge/my` | 🔒 | Hackathons where the user is the judge | `HackathonSummaryDTO[]` |
| GET | `/hackathons/mentor/my` | 🔒 | Hackathons where the user is a mentor | `HackathonSummaryDTO[]` |
| GET | `/hackathons/organizer/my` | 🔒 | Hackathons created by the user | `HackathonSummaryDTO[]` |
| PATCH | `/hackathons/{hackathonId}/status` | 🔒 JUD | Closes the evaluation → `IN_PREMIAZIONE` | plain text |
| GET | `/hackathons/{hackathonId}/classifica` | 🔒 | Leaderboard | `ClassificaTeamDTO[]` |
| GET | `/hackathons/{hackathonId}/participants` | 🔒 | Registered teams | `TeamDTO[]` |
| POST | `/hackathons/{hackathonId}/join?teamId=` | 🔒 LEADER | Registers the team | `MessageResponse` |
| POST | `/hackathons/{hackathonId}/winner?teamId=` | 🔒 ORG | Announces the winner → `CONCLUSO` | plain text |

**Creation request** (`CreaHackathonRequest`):
```json
{
  "nome": "HackHub Winter 2026",
  "regolamento": "Team da 1 a 5 persone...",
  "inizioIscrizioni": "2026-12-01T09:00:00",
  "scadenzaIscrizioni": "2026-12-10T23:59:00",
  "dataInizio": "2026-12-12T09:00:00",
  "dataFine": "2026-12-13T18:00:00",
  "luogo": "Camerino",
  "logoUrl": "https://example.com/logo.png",
  "premioInDenaro": 1000.00,
  "idGiudice": "uuid-giudice",
  "idMentori": ["uuid-mentore-1"]
}
```
Rules:
- dates must follow the [lifecycle constraints](Hackathon-Lifecycle#date-constraints-validator);
- prize ≥ 0 and at least one mentor;
- the creator must be `ORGANIZZATORE` (403);
- `idGiudice` must have the `GIUDICE` role (403);
- mentors must exist (404) and be `MENTORE` (403).

`dataCreazione` is set automatically on save.

**`HackathonSummaryDTO`**:
- `id, nome, regolamento, descrizione` (= regolamento), `logoUrl`;
- `inizioIscrizioni, scadenzaIscrizioni, dataInizio, dataFine`;
- `luogo, premioInDenaro, stato`;
- `organizzatoreNome` (first and last name);
- `vincitoreId, vincitoreNome` (set only when the hackathon is `CONCLUSO`).

**`ClassificaTeamDTO`**: `teamId, nomeTeam, punteggio`. Available in `IN_PREMIAZIONE` (organizer and judge only, otherwise 403) and in `CONCLUSO` (everyone); 400 in the other states.

---

## Teams — `TeamController` (`/api/teams`)

| Method | Path | Description | Body | Response |
| :--- | :--- | :--- | :--- | :--- |
| POST | `/teams` | Creates a team (`UTENTE_SENZA_TEAM` user) | `{ "nomeTeam": "..." }` (3–50 characters) | `TeamDTO` |
| PUT | `/teams/{teamId}` | Renames (leader only, 3–50 characters, name not taken) | `{ "nomeTeam": "..." }` | `TeamDTO` |
| DELETE | `/teams/{teamId}/members/me` | Leaves the team | — | `MessageResponse` |
| PATCH | `/teams/{teamId}/leader/{newLeaderId}` | Transfers leadership | — | `TeamDTO` |
| GET | `/teams/my-teams` | The user's teams | — | `TeamDTO[]` |
| GET | `/teams/{teamId}` | Team detail | — | `TeamDTO` |
| POST | `/teams/cleanup` | Orphan team cleanup (`ORGANIZZATORE` only) | — | `MessageResponse` |

**`TeamDTO`**: `id, nome, leaderId, leaderNome, membriIds[], membriNomi[], dataCreazione`.

**Leaving**:
- a member leaves and goes back to `UTENTE_SENZA_TEAM`;
- the leader can leave only if they are the sole member (otherwise 400);
  - if the team never took part in a hackathon → it is **deleted**;
  - if it did → it is **dissolved** (no leader or members) and submissions, leaderboards, and winners stay intact;
  - this is not possible while the team is in a hackathon that is `IN_CORSO`, `IN_VALUTAZIONE`, or `IN_PREMIAZIONE` (400).

---

## Invitations — `InvitoController` (`/api/invitations`)

| Method | Path | Description | Body | Response |
| :--- | :--- | :--- | :--- | :--- |
| POST | `/invitations` | Invites a user to the team | `{ "teamId", "emailDestinatario" }` | `InvitoDTO` |
| PATCH | `/invitations/{id}` | Accepts or declines | `{ "accettato": true \| false }` | `MessageResponse` |
| DELETE | `/invitations/{id}` | Withdraws an invitation | — | `MessageResponse` |
| GET | `/invitations/received` | Received invitations | — | `InvitoDTO[]` |
| GET | `/invitations/sent` | Sent invitations | — | `InvitoDTO[]` |

**`InvitoDTO`**: `id, mittenteId, mittenteNome, destinatarioId, destinatarioNome, teamId, teamNome, dataInvio`.

Rules:
- any team member can invite (403 if the sender is not part of it);
- the recipient must exist (404) and be `UTENTE_SENZA_TEAM` (403);
- a second invitation to the same user for the same team while the first is pending → 400;
- accepting fails (400) if the team is in a hackathon that is `IN_CORSO`, `IN_VALUTAZIONE`, or `IN_PREMIAZIONE`;
- accepting and declining delete the invitation;
- withdrawing is allowed for the sender or the team leader (403 for anyone else).

---

## Submissions — `SottomissioneController` (`/api/submissions`)

| Method | Path | Description | Body | Response |
| :--- | :--- | :--- | :--- | :--- |
| POST | `/submissions` | Submits the project (`IN_CORSO`) | `{ "idHackathon", "idTeam", "linkProgetto", "descrizione" }` | `SottomissioneDTO` |
| PATCH | `/submissions/{id}` | Edits (`IN_CORSO`) | `{ "linkProgetto", "descrizione" }` | `SottomissioneDTO` |
| PATCH | `/submissions/{id}/evaluation` | Judge's evaluation (`IN_VALUTAZIONE`) | `{ "voto": 0..10, "giudizio": "..." }` | `ValutazioneDTO` |
| GET | `/submissions/my-submissions` | Submissions of the user's teams, with the score if any | — | `SottomissioneDTO[]` |
| GET | `/submissions/hackathon/{idHackathon}` | All submissions of a hackathon, with scores | — | `SottomissioneDTO[]` |

**`SottomissioneDTO`**:
- `id, hackathonId, hackathonNome, teamId, teamNome`;
- `mittenteId, mittenteNome`;
- `linkProgetto, descrizione, dataSottomissione`;
- `voto, giudizio`: `null` until the judge evaluates.

**`ValutazioneDTO`**: `id, sottomissioneId, teamId, teamNome, giudiceId, giudiceNome, voto, giudizio`.

Rules:
- **link**: must be an `http(s)` URL whose host is `github.com` or one of its subdomains, both on submission and on edit (400 otherwise). URLs like `https://evil.example/?github.com` are rejected;
- **submission**: one per team per hackathon (400 on the second); team members only (403); the team must be registered (404);
- **evaluation**: only the appointed judge (403), only once per submission (400 on the second);
- **`/hackathon/{id}`**: only the organizer, judge, and mentors of that hackathon (403 for anyone else).

---

## Support requests — `RichiestaSupportoController` (`/api/support-requests`)

| Method | Path | Description | Body / Query | Response |
| :--- | :--- | :--- | :--- | :--- |
| POST | `/support-requests` | The team opens a request (`IN_CORSO`) | `{ "hackathonId", "teamId", "descrizione" }` | `MessageResponse` |
| GET | `/support-requests?hackathonId=` | Requests of the hackathon (the hackathon's mentors) | query | `RichiestaSupportoDTO[]` |
| PATCH | `/support-requests/{id}/call` | The mentor proposes or updates the call | `{ "linkCall", "dataCall" }` | `RichiestaSupportoDTO` |
| GET | `/support-requests/proposte-call?hackathonId=&teamId=` | Calls scheduled for the team | query | `RichiestaSupportoDTO[]` |

Call rules: `linkCall` must have `meet.google.com` or `webex.com` as host (or a subdomain, e.g. `unicam.webex.com`); `dataCall` must be in the future.

**`RichiestaSupportoDTO`**: `id, hackathonId, hackathonNome, teamId, teamNome, descrizione, dataRichiesta, linkCall, dataCall`.

---

## Reports — `SegnalazioneController` (`/api/segnalazioni`)

| Method | Path | Description | Body / Query | Response |
| :--- | :--- | :--- | :--- | :--- |
| POST | `/segnalazioni` | A mentor of the hackathon reports a team | `{ "idHackathon", "idTeam", "descrizione" }` | `SegnalazioneDTO` |
| GET | `/segnalazioni?hackathonId=` | List filtered by role (see [Flows](Functional-Flows#8-reports)) | query | `SegnalazioneDTO[]` |

**`SegnalazioneDTO`**: `id, hackathonId, hackathonNome, teamId, teamNome, mentoreId, mentoreNome, descrizione, dataSegnalazione`.

---

## System endpoints

| Path | Auth | Notes |
| :--- | :--- | :--- |
| `/actuator/health` | 🌐 | Health check (k8s readinessProbe and prod Compose healthcheck). In dev all Actuator endpoints are exposed, but only `health` is public |
| `/swagger-ui/index.html`, `/swagger-ui.html` | 🌐 | Swagger UI |
| `/v3/api-docs` | 🌐 | OpenAPI spec |

## curl example

```bash
TOKEN=$(curl -s -X POST http://localhost:8080/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"mario@hackhub.it","password":"Test1234!"}' | jq -r .token)

curl -s http://localhost:8080/api/hackathons/organizer/my -H "Authorization: Bearer $TOKEN"
```
