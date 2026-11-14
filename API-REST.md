# API REST

- **Base path**: `/api`
- **Formato**: JSON. Le date sono `LocalDateTime` ISO-8601 senza fuso orario (es. `"2026-12-01T09:00:00"`), interpretate come ora italiana (`Europe/Rome`).
- **Autenticazione**: header `Authorization: Bearer <jwt>` su tutti gli endpoint tranne quelli pubblici (vedi [Sicurezza](Sicurezza-e-Autenticazione)).
- **Documentazione interattiva**: Swagger UI su `/swagger-ui/index.html`, specifica OpenAPI su `/v3/api-docs` (springdoc).
- **Errori**: corpo `{ "message": "..." }` (`MessageResponse`). Codici: 400 regola o validazione violata, 401 non autenticato o credenziali errate, 403 operazione non consentita al ruolo, 404 risorsa inesistente (dettagli in [Validazione e gestione errori](Validazione-e-Gestione-Errori)).

Legenda auth: 🌐 pubblico · 🔒 token richiesto.

---

## Auth — `AuthController` (`/api/auth`)

### `POST /api/auth/register` 🌐
Request (`RegisterRequest`):
```json
{ "nome": "Anna", "cognome": "Neri", "email": "anna@example.com", "password": "Segreta1!" }
```
Validazione: tutti i campi obbligatori, email nel formato `^[A-Za-z0-9+_.-]+@[A-Za-z0-9.-]+$`.
Risposta 200 (`AuthResponse`): esegue anche il login.
```json
{ "token": "eyJ...", "user": { "id": "uuid", "nome": "Anna", "cognome": "Neri", "email": "anna@example.com", "ruolo": "UTENTE_SENZA_TEAM" } }
```
Errori: 400 email già registrata.

### `POST /api/auth/login` 🌐
Request (`LoginRequest`): `{ "email": "...", "password": "..." }` → 200 `AuthResponse`.
Errori: **401** `"Credenziali non valide."`, sia per un'email inesistente sia per una password errata. La risposta non rivela quali email sono registrate.

### `POST /api/auth/logout` 🔒
JWT stateless: il server non conserva sessioni, quindi risponde 200 `{ "message": "Logout effettuato con successo." }` e il client cancella il token.

---

## Utenti — `UserController` (`/api/users`)

| Metodo | Path | Descrizione | Body | Risposta |
| :--- | :--- | :--- | :--- | :--- |
| GET | `/users/me` 🔒 | Profilo dell'utente autenticato (ruolo aggiornato dal DB) | — | `UserDTO` |
| PUT | `/users/me` 🔒 | Aggiorna nome/cognome (i campi vuoti vengono ignorati) | `{ "nome", "cognome" }` | `UserDTO` |
| GET | `/users/by-role/{ruolo}` 🔒 ORG | Giudici o mentori tra cui scegliere per un nuovo hackathon | — | `UserDTO[]` |

`UserDTO`: `id, nome, cognome, email, ruolo`. Il campo `password` non viene mai serializzato.
`/by-role`: solo `ORGANIZZATORE` (altrimenti 403) e solo con `ruolo` = `GIUDICE` o `MENTORE` (altrimenti 400).

---

## Hackathon — `HackathonController` (`/api/hackathons`)

| Metodo | Path | Auth | Descrizione | Risposta |
| :--- | :--- | :--- | :--- | :--- |
| GET | `/hackathons` | 🔒 | Tutti gli hackathon | `HackathonSummaryDTO[]` |
| GET | `/hackathons/{hackathonId}` | 🔒 | Dettaglio | `HackathonSummaryDTO` |
| POST | `/hackathons` | 🔒 ORG | Crea un hackathon | `HackathonSummaryDTO` |
| GET | `/hackathons/my` | 🔒 | Hackathon a cui è iscritto il team dell'utente | `HackathonSummaryDTO[]` |
| GET | `/hackathons/judge/my` | 🔒 | Hackathon in cui l'utente è giudice | `HackathonSummaryDTO[]` |
| GET | `/hackathons/mentor/my` | 🔒 | Hackathon in cui l'utente è mentore | `HackathonSummaryDTO[]` |
| GET | `/hackathons/organizer/my` | 🔒 | Hackathon creati dall'utente | `HackathonSummaryDTO[]` |
| PATCH | `/hackathons/{hackathonId}/status` | 🔒 GIU | Chiude la valutazione → `IN_PREMIAZIONE` | testo semplice |
| GET | `/hackathons/{hackathonId}/classifica` | 🔒 | Classifica | `ClassificaTeamDTO[]` |
| GET | `/hackathons/{hackathonId}/participants` | 🔒 | Team iscritti | `TeamDTO[]` |
| POST | `/hackathons/{hackathonId}/join?teamId=` | 🔒 LEADER | Iscrive il team | `MessageResponse` |
| POST | `/hackathons/{hackathonId}/winner?teamId=` | 🔒 ORG | Proclama il vincitore → `CONCLUSO` | testo semplice |

**Request di creazione** (`CreaHackathonRequest`):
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
Regole:
- date secondo i [vincoli del ciclo di vita](Ciclo-di-Vita-Hackathon#vincoli-sulle-date-validator);
- premio ≥ 0 e almeno un mentore;
- chi crea deve essere `ORGANIZZATORE` (403);
- `idGiudice` deve avere ruolo `GIUDICE` (403);
- i mentori devono esistere (404) ed essere `MENTORE` (403).

`dataCreazione` è impostata automaticamente al salvataggio.

**`HackathonSummaryDTO`**:
- `id, nome, regolamento, descrizione` (= regolamento), `logoUrl`;
- `inizioIscrizioni, scadenzaIscrizioni, dataInizio, dataFine`;
- `luogo, premioInDenaro, stato`;
- `organizzatoreNome` (nome e cognome);
- `vincitoreId, vincitoreNome` (valorizzati solo a hackathon `CONCLUSO`).

**`ClassificaTeamDTO`**: `teamId, nomeTeam, punteggio`. Disponibile in `IN_PREMIAZIONE` (solo organizzatore e giudice, altrimenti 403) e in `CONCLUSO` (tutti); negli altri stati 400.

---

## Team — `TeamController` (`/api/teams`)

| Metodo | Path | Descrizione | Body | Risposta |
| :--- | :--- | :--- | :--- | :--- |
| POST | `/teams` | Crea un team (utente `UTENTE_SENZA_TEAM`) | `{ "nomeTeam": "..." }` (3–50 caratteri) | `TeamDTO` |
| PUT | `/teams/{teamId}` | Rinomina (solo leader, 3–50 caratteri, nome libero) | `{ "nomeTeam": "..." }` | `TeamDTO` |
| DELETE | `/teams/{teamId}/members/me` | Abbandona il team | — | `MessageResponse` |
| PATCH | `/teams/{teamId}/leader/{newLeaderId}` | Trasferisce la leadership | — | `TeamDTO` |
| GET | `/teams/my-teams` | Team dell'utente | — | `TeamDTO[]` |
| GET | `/teams/{teamId}` | Dettaglio team | — | `TeamDTO` |
| POST | `/teams/cleanup` | Pulizia dei team orfani (solo `ORGANIZZATORE`) | — | `MessageResponse` |

**`TeamDTO`**: `id, nome, leaderId, leaderNome, membriIds[], membriNomi[], dataCreazione`.

**Abbandono**:
- un membro esce e torna `UTENTE_SENZA_TEAM`;
- il leader può uscire solo se è l'unico membro (altrimenti 400);
  - se il team non ha mai partecipato a un hackathon → viene **eliminato**;
  - se ha partecipato → viene **sciolto** (senza leader né membri) e sottomissioni, classifiche e vincitori restano intatti;
  - non può farlo mentre il team è in un hackathon `IN_CORSO`, `IN_VALUTAZIONE` o `IN_PREMIAZIONE` (400).

---

## Inviti — `InvitoController` (`/api/invitations`)

| Metodo | Path | Descrizione | Body | Risposta |
| :--- | :--- | :--- | :--- | :--- |
| POST | `/invitations` | Invita un utente nel team | `{ "teamId", "emailDestinatario" }` | `InvitoDTO` |
| PATCH | `/invitations/{id}` | Accetta o rifiuta | `{ "accettato": true \| false }` | `MessageResponse` |
| DELETE | `/invitations/{id}` | Ritira un invito | — | `MessageResponse` |
| GET | `/invitations/received` | Inviti ricevuti | — | `InvitoDTO[]` |
| GET | `/invitations/sent` | Inviti inviati | — | `InvitoDTO[]` |

**`InvitoDTO`**: `id, mittenteId, mittenteNome, destinatarioId, destinatarioNome, teamId, teamNome, dataInvio`.

Regole:
- invita qualsiasi membro del team (403 se il mittente non ne fa parte);
- il destinatario deve esistere (404) ed essere `UTENTE_SENZA_TEAM` (403);
- un secondo invito allo stesso utente per lo stesso team, finché il primo è in sospeso → 400;
- l'accettazione fallisce (400) se il team è in un hackathon `IN_CORSO`, `IN_VALUTAZIONE` o `IN_PREMIAZIONE`;
- accettazione e rifiuto cancellano l'invito;
- il ritiro è consentito a chi l'ha inviato o al leader del team (403 per gli altri).

---

## Sottomissioni — `SottomissioneController` (`/api/submissions`)

| Metodo | Path | Descrizione | Body | Risposta |
| :--- | :--- | :--- | :--- | :--- |
| POST | `/submissions` | Consegna il progetto (`IN_CORSO`) | `{ "idHackathon", "idTeam", "linkProgetto", "descrizione" }` | `SottomissioneDTO` |
| PATCH | `/submissions/{id}` | Modifica (`IN_CORSO`) | `{ "linkProgetto", "descrizione" }` | `SottomissioneDTO` |
| PATCH | `/submissions/{id}/evaluation` | Valutazione del giudice (`IN_VALUTAZIONE`) | `{ "voto": 0..10, "giudizio": "..." }` | `ValutazioneDTO` |
| GET | `/submissions/my-submissions` | Sottomissioni dei team dell'utente, con l'eventuale voto | — | `SottomissioneDTO[]` |
| GET | `/submissions/hackathon/{idHackathon}` | Tutte le sottomissioni di un hackathon, con i voti | — | `SottomissioneDTO[]` |

**`SottomissioneDTO`**:
- `id, hackathonId, hackathonNome, teamId, teamNome`;
- `mittenteId, mittenteNome`;
- `linkProgetto, descrizione, dataSottomissione`;
- `voto, giudizio`: `null` finché il giudice non valuta.

**`ValutazioneDTO`**: `id, sottomissioneId, teamId, teamNome, giudiceId, giudiceNome, voto, giudizio`.

Regole:
- **link**: deve essere un URL `http(s)` con host `github.com` o un suo sottodominio, sia alla consegna sia alla modifica (400 altrimenti). URL come `https://evil.example/?github.com` vengono rifiutati;
- **consegna**: una per team per hackathon (400 alla seconda); solo membri del team (403); il team deve essere iscritto (404);
- **valutazione**: solo il giudice designato (403), una volta sola per sottomissione (400 alla seconda);
- **`/hackathon/{id}`**: solo organizzatore, giudice e mentori di quell'hackathon (403 per gli altri).

---

## Richieste di supporto — `RichiestaSupportoController` (`/api/support-requests`)

| Metodo | Path | Descrizione | Body / Query | Risposta |
| :--- | :--- | :--- | :--- | :--- |
| POST | `/support-requests` | Il team apre una richiesta (`IN_CORSO`) | `{ "hackathonId", "teamId", "descrizione" }` | `MessageResponse` |
| GET | `/support-requests?hackathonId=` | Richieste dell'hackathon (mentori dell'hackathon) | query | `RichiestaSupportoDTO[]` |
| PATCH | `/support-requests/{id}/call` | Il mentore propone o aggiorna la call | `{ "linkCall", "dataCall" }` | `RichiestaSupportoDTO` |
| GET | `/support-requests/proposte-call?hackathonId=&teamId=` | Call fissate per il team | query | `RichiestaSupportoDTO[]` |

Regole della call: `linkCall` deve avere come host `meet.google.com` oppure `webex.com` (o un sottodominio, es. `unicam.webex.com`); `dataCall` deve essere futura.

**`RichiestaSupportoDTO`**: `id, hackathonId, hackathonNome, teamId, teamNome, descrizione, dataRichiesta, linkCall, dataCall`.

---

## Segnalazioni — `SegnalazioneController` (`/api/segnalazioni`)

| Metodo | Path | Descrizione | Body / Query | Risposta |
| :--- | :--- | :--- | :--- | :--- |
| POST | `/segnalazioni` | Un mentore dell'hackathon segnala un team | `{ "idHackathon", "idTeam", "descrizione" }` | `SegnalazioneDTO` |
| GET | `/segnalazioni?hackathonId=` | Elenco filtrato per ruolo (vedi [Flussi](Flussi-Funzionali#8-segnalazioni)) | query | `SegnalazioneDTO[]` |

**`SegnalazioneDTO`**: `id, hackathonId, hackathonNome, teamId, teamNome, mentoreId, mentoreNome, descrizione, dataSegnalazione`.

---

## Endpoint di sistema

| Path | Auth | Note |
| :--- | :--- | :--- |
| `/actuator/health` | 🌐 | Health check (readinessProbe di k8s e healthcheck del Compose di prod). In dev sono esposti tutti gli endpoint Actuator, ma solo `health` è pubblico |
| `/swagger-ui/index.html`, `/swagger-ui.html` | 🌐 | Swagger UI |
| `/v3/api-docs` | 🌐 | Specifica OpenAPI |

## Esempio con curl

```bash
TOKEN=$(curl -s -X POST http://localhost:8080/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"mario@hackhub.it","password":"Test1234!"}' | jq -r .token)

curl -s http://localhost:8080/api/hackathons/organizer/my -H "Authorization: Bearer $TOKEN"
```
