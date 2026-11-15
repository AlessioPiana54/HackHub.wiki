# Functional flows

Sequence diagrams of the main use cases, with the corresponding screen in the UI.

## 1. Registration and login

```mermaid
sequenceDiagram
    actor U as User
    participant FE as Angular (RegisterComponent)
    participant AC as AuthController
    participant AS as AuthService
    participant DB as DB
    U->>FE: first name, last name, email, password (+ confirmation)
    FE->>AC: POST /api/auth/register
    AC->>AC: AuthValidator.validateRegister
    AC->>AS: register(request)
    AS->>DB: findByEmail → if it exists: 400 "Email già registrata."
    AS->>DB: save(User, BCrypt(password), UTENTE_SENZA_TEAM)
    AC->>AS: login(email, password)
    AS-->>AC: JWT
    AC-->>FE: { token, user: UserDTO }
    FE->>FE: localStorage['hackhub_token'] = token, go to /dashboard
```

Login: `POST /api/auth/login` → the user is looked up by email and the password is checked with BCrypt; if either check fails → **401** "Credenziali non valide." (Invalid credentials), shown in the login form.

## 2. Creating a team and invitations

```mermaid
sequenceDiagram
    actor L as User (TEAMLESS)
    actor D as Recipient (TEAMLESS)
    participant TS as TeamService
    participant IS as InvitoService
    L->>TS: POST /teams { nomeTeam }
    TS->>TS: unique name? role == UTENTE_SENZA_TEAM?
    TS->>TS: L's role → LEADER_TEAM; Team(name, L) with L among the members
    L->>IS: POST /invitations { teamId, emailDestinatario }
    IS->>IS: recipient exists? L in the team? D is UTENTE_SENZA_TEAM? no invitation already pending?
    IS->>IS: save Invito
    D->>IS: GET /invitations/received
    D->>IS: PATCH /invitations/{id} { accettato: true }
    IS->>IS: team in an IN_CORSO/IN_VALUTAZIONE/IN_PREMIAZIONE hackathon? → 400
    IS->>IS: D's role → MEMBRO_TEAM, added to the members, invitation deleted
```

- With `accettato: false` the invitation is deleted.
- While pending, the invitation can be **withdrawn** (`DELETE /invitations/{id}`) by its sender or by the leader.
- UI:
  - the leader invites from *Gestisci team* (Manage team);
  - the recipient accepts or declines from the *Team* page or from *Inviti* (Invitations);
  - the sender withdraws from the *Sent* tab of *Inviti*.

## 3. Team management
- **Rename** (`PUT /teams/{id}`): leader only; name of 3–50 characters not already in use.
- **Leadership transfer** (`PATCH /teams/{id}/leader/{newLeaderId}`): only the current leader, to a member. The old leader becomes `MEMBRO_TEAM`, the new one `LEADER_TEAM`.
- **Leaving** (`DELETE /teams/{id}/members/me`):

```mermaid
flowchart TD
    A[User leaves the team] --> B{Is the leader?}
    B -- no --> C[Removed from members<br/>role → UTENTE_SENZA_TEAM]
    B -- yes --> D{Other members?}
    D -- yes --> E[400: hand over leadership first]
    D -- no --> F{Team in a hackathon<br/>IN_CORSO / VALUTAZIONE / PREMIAZIONE?}
    F -- yes --> G[400: not possible now]
    F -- no --> H{Ever participated?}
    H -- no --> I[Invitations deleted, team deleted]
    H -- yes --> J[Invitations deleted, team dissolved:<br/>no leader or members,<br/>history kept]
    I --> K[role → UTENTE_SENZA_TEAM]
    J --> K
```

## 4. Registering for a hackathon

```mermaid
sequenceDiagram
    actor L as Leader
    participant FE as HackathonsComponent / HackathonDetailsComponent
    participant HS as HackathonService
    L->>FE: "Iscriviti" (Register)
    FE->>FE: GET /teams/my-teams → current team
    FE->>HS: POST /hackathons/{id}/join?teamId=...
    HS->>HS: state == IN_ISCRIZIONE? (400)
    HS->>HS: requester == team leader? (403)
    HS->>HS: already registered? (400)
    HS->>HS: save Partecipazione(team, hackathon)
```

## 5. Project submission

```mermaid
sequenceDiagram
    actor M as Member / Leader
    participant SS as SottomissioneService
    M->>SS: POST /submissions { idHackathon, idTeam, linkProgetto, descrizione }
    SS->>SS: user in the team? (403)
    SS->>SS: state == IN_CORSO? (400)
    SS->>SS: registration exists? (404)
    SS->>SS: team already submitted? (400)
    SS->>SS: link host = github.com? (400)
    SS-->>M: SottomissioneDTO (voto null)
    M->>SS: PATCH /submissions/{id} { linkProgetto, descrizione }
    SS->>SS: GitHub link? · IN_CORSO? · in the team?
```

UI: *Sottomissione* (Submission) tab of `/hackathons/my/:id`. You submit, edit while the hackathon is in progress and, after evaluation, see the score and feedback.

## 6. Evaluation and awarding

```mermaid
sequenceDiagram
    actor G as Judge
    actor O as Organizer
    participant SS as SottomissioneService
    participant HS as HackathonService
    participant PM as IPaymentManager
    Note over HS: the scheduler moves the hackathon to IN_VALUTAZIONE after dataFine
    G->>SS: GET /submissions/hackathon/{id}
    loop for each submission
        G->>SS: PATCH /submissions/{sid}/evaluation { voto 0..10, giudizio }
        SS->>SS: IN_VALUTAZIONE? appointed judge? not evaluated yet?
        SS-->>G: ValutazioneDTO
    end
    G->>HS: PATCH /hackathons/{id}/status
    HS->>HS: all evaluated → IN_PREMIAZIONE
    O->>HS: GET /hackathons/{id}/classifica
    O->>HS: POST /hackathons/{id}/winner?teamId=...
    HS->>PM: processPayment(leaderId, premio)
    HS->>HS: vincitore = team, CONCLUSO
```

UI:
- **judge** (`/hackathons/judge/:id`): "Valuta progetto" (Evaluate project) button (modal), "Valutato: X/10" (Evaluated) badge, "Chiudi valutazione" (Close evaluation) button;
- **organizer** (`/hackathons/organizer/:id`): *Classifica* (Leaderboard) tab with "Proclama vincitore" (Announce winner); once the hackathon is concluded, the winner's name appears.

## 7. Support request to a mentor

```mermaid
sequenceDiagram
    actor M as Team member
    actor ME as Hackathon mentor
    participant RS as RichiestaSupportoService
    M->>RS: POST /support-requests { hackathonId, teamId, descrizione }
    RS->>RS: in the team? (403) · IN_CORSO? (400) · registered? (404)
    ME->>RS: GET /support-requests?hackathonId=...
    RS->>RS: is ME a mentor of the hackathon? (403)
    ME->>RS: PATCH /support-requests/{id}/call { linkCall, dataCall }
    RS->>RS: Google Meet or Webex host? (400) · future dataCall? (400) · mentor? (403)
    M->>RS: GET /support-requests/proposte-call?hackathonId=&teamId=
    RS-->>M: requests with linkCall and dataCall set
```

UI:
- **team**: *Supporto* (Support) tab of `/hackathons/my/:id` (form + list of proposed calls);
- **mentor**: *Richieste supporto* (Support requests) tab of `/hackathons/mentor/:id` ("Proponi call" / "Modifica call" — Propose call / Edit call).

## 8. Reports
1. A **mentor** of the hackathon creates `POST /segnalazioni { idHackathon, idTeam, descrizione }`: the team must be registered (404) and the author must be a mentor of that hackathon (403).
2. `GET /segnalazioni?hackathonId=...`:
   - organizer and mentors of the hackathon → all reports;
   - anyone else → only those about their own teams.

UI:
- **mentor**: "Nuova segnalazione" (New report) modal;
- **organizer**: *Segnalazioni* (Reports) tab of their dashboard;
- **team**: *Segnalazioni* tab of `/hackathons/my/:id`.

## 9. Orphan team cleanup
`POST /teams/cleanup` (`ORGANIZZATORE` only): finds `UTENTE_SENZA_TEAM` users who are still recorded as leader of a team (inconsistent state) and deletes their team with `deleteByLeaderId`. `creaTeam` performs the same cleanup if the user creating the team is already recorded as a leader.
