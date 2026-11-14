# Flussi funzionali

Diagrammi di sequenza dei casi d'uso principali, con la schermata corrispondente nell'interfaccia.

## 1. Registrazione e login

```mermaid
sequenceDiagram
    actor U as Utente
    participant FE as Angular (RegisterComponent)
    participant AC as AuthController
    participant AS as AuthService
    participant DB as DB
    U->>FE: nome, cognome, email, password (+ conferma)
    FE->>AC: POST /api/auth/register
    AC->>AC: AuthValidator.validateRegister
    AC->>AS: register(request)
    AS->>DB: findByEmail → se esiste: 400 "Email già registrata."
    AS->>DB: save(User, BCrypt(password), UTENTE_SENZA_TEAM)
    AC->>AS: login(email, password)
    AS-->>AC: JWT
    AC-->>FE: { token, user: UserDTO }
    FE->>FE: localStorage['hackhub_token'] = token, va su /dashboard
```

Login: `POST /api/auth/login` → l'utente viene cercato per email e la password verificata con BCrypt; se uno dei due controlli fallisce → **401** "Credenziali non valide.", mostrato nel form di login.

## 2. Creazione di un team e inviti

```mermaid
sequenceDiagram
    actor L as Utente (SENZA_TEAM)
    actor D as Destinatario (SENZA_TEAM)
    participant TS as TeamService
    participant IS as InvitoService
    L->>TS: POST /teams { nomeTeam }
    TS->>TS: nome univoco? ruolo == UTENTE_SENZA_TEAM?
    TS->>TS: ruolo L → LEADER_TEAM; Team(nome, L) con L tra i membri
    L->>IS: POST /invitations { teamId, emailDestinatario }
    IS->>IS: destinatario esiste? L è nel team? D è UTENTE_SENZA_TEAM? invito non già in sospeso?
    IS->>IS: save Invito
    D->>IS: GET /invitations/received
    D->>IS: PATCH /invitations/{id} { accettato: true }
    IS->>IS: team in un hackathon IN_CORSO/IN_VALUTAZIONE/IN_PREMIAZIONE? → 400
    IS->>IS: ruolo D → MEMBRO_TEAM, aggiunto ai membri, invito cancellato
```

- Con `accettato: false` l'invito viene cancellato.
- Finché è in sospeso, l'invito può essere **ritirato** (`DELETE /invitations/{id}`) da chi l'ha inviato o dal leader.
- Interfaccia:
  - il leader invita da *Gestisci team*;
  - il destinatario accetta o rifiuta dalla pagina *Team* o da *Inviti*;
  - il mittente ritira dalla tab *Sent* di *Inviti*.

## 3. Gestione del team
- **Rinomina** (`PUT /teams/{id}`): solo il leader; nome di 3–50 caratteri non già usato.
- **Trasferimento della leadership** (`PATCH /teams/{id}/leader/{newLeaderId}`): solo il leader attuale, verso un membro. Il vecchio leader diventa `MEMBRO_TEAM`, il nuovo `LEADER_TEAM`.
- **Abbandono** (`DELETE /teams/{id}/members/me`):

```mermaid
flowchart TD
    A[Utente abbandona il team] --> B{È il leader?}
    B -- no --> C[Rimosso dai membri<br/>ruolo → UTENTE_SENZA_TEAM]
    B -- sì --> D{Altri membri?}
    D -- sì --> E[400: cedere prima la leadership]
    D -- no --> F{Team in un hackathon<br/>IN_CORSO / VALUTAZIONE / PREMIAZIONE?}
    F -- sì --> G[400: impossibile ora]
    F -- no --> H{Ha mai partecipato?}
    H -- no --> I[Inviti eliminati, team eliminato]
    H -- sì --> J[Inviti eliminati, team sciolto:<br/>niente leader né membri,<br/>storico conservato]
    I --> K[ruolo → UTENTE_SENZA_TEAM]
    J --> K
```

## 4. Iscrizione a un hackathon

```mermaid
sequenceDiagram
    actor L as Leader
    participant FE as HackathonsComponent / HackathonDetailsComponent
    participant HS as HackathonService
    L->>FE: "Iscriviti"
    FE->>FE: GET /teams/my-teams → team corrente
    FE->>HS: POST /hackathons/{id}/join?teamId=...
    HS->>HS: stato == IN_ISCRIZIONE? (400)
    HS->>HS: richiedente == leader del team? (403)
    HS->>HS: già iscritto? (400)
    HS->>HS: save Partecipazione(team, hackathon)
```

## 5. Consegna del progetto

```mermaid
sequenceDiagram
    actor M as Membro / Leader
    participant SS as SottomissioneService
    M->>SS: POST /submissions { idHackathon, idTeam, linkProgetto, descrizione }
    SS->>SS: utente nel team? (403)
    SS->>SS: stato == IN_CORSO? (400)
    SS->>SS: partecipazione esistente? (404)
    SS->>SS: il team ha già consegnato? (400)
    SS->>SS: host del link = github.com? (400)
    SS-->>M: SottomissioneDTO (voto null)
    M->>SS: PATCH /submissions/{id} { linkProgetto, descrizione }
    SS->>SS: link GitHub? · IN_CORSO? · nel team?
```

Interfaccia: tab *Sottomissione* di `/hackathons/my/:id`. Si consegna, si modifica finché l'hackathon è in corso e, dopo la valutazione, si vedono voto e giudizio.

## 6. Valutazione e premiazione

```mermaid
sequenceDiagram
    actor G as Giudice
    actor O as Organizzatore
    participant SS as SottomissioneService
    participant HS as HackathonService
    participant PM as IPaymentManager
    Note over HS: lo scheduler porta l'hackathon a IN_VALUTAZIONE dopo dataFine
    G->>SS: GET /submissions/hackathon/{id}
    loop per ogni sottomissione
        G->>SS: PATCH /submissions/{sid}/evaluation { voto 0..10, giudizio }
        SS->>SS: IN_VALUTAZIONE? giudice designato? non ancora valutata?
        SS-->>G: ValutazioneDTO
    end
    G->>HS: PATCH /hackathons/{id}/status
    HS->>HS: tutte valutate → IN_PREMIAZIONE
    O->>HS: GET /hackathons/{id}/classifica
    O->>HS: POST /hackathons/{id}/winner?teamId=...
    HS->>PM: processPayment(leaderId, premio)
    HS->>HS: vincitore = team, CONCLUSO
```

Interfaccia:
- **giudice** (`/hackathons/judge/:id`): pulsante "Valuta progetto" (modale), badge "Valutato: X/10", pulsante "Chiudi valutazione";
- **organizzatore** (`/hackathons/organizer/:id`): tab *Classifica* con "Proclama vincitore"; a hackathon concluso compare il nome del vincitore.

## 7. Richiesta di supporto a un mentore

```mermaid
sequenceDiagram
    actor M as Membro del team
    actor ME as Mentore dell'hackathon
    participant RS as RichiestaSupportoService
    M->>RS: POST /support-requests { hackathonId, teamId, descrizione }
    RS->>RS: nel team? (403) · IN_CORSO? (400) · iscritto? (404)
    ME->>RS: GET /support-requests?hackathonId=...
    RS->>RS: ME è mentore dell'hackathon? (403)
    ME->>RS: PATCH /support-requests/{id}/call { linkCall, dataCall }
    RS->>RS: host Google Meet o Webex? (400) · dataCall futura? (400) · mentore? (403)
    M->>RS: GET /support-requests/proposte-call?hackathonId=&teamId=
    RS-->>M: richieste con linkCall e dataCall valorizzati
```

Interfaccia:
- **team**: tab *Supporto* di `/hackathons/my/:id` (form + elenco delle call proposte);
- **mentore**: tab *Richieste supporto* di `/hackathons/mentor/:id` ("Proponi call" / "Modifica call").

## 8. Segnalazioni
1. Un **mentore** dell'hackathon crea `POST /segnalazioni { idHackathon, idTeam, descrizione }`: il team deve essere iscritto (404) e l'autore deve essere mentore di quell'hackathon (403).
2. `GET /segnalazioni?hackathonId=...`:
   - organizzatore e mentori dell'hackathon → tutte le segnalazioni;
   - chiunque altro → solo quelle sui propri team.

Interfaccia:
- **mentore**: modale "Nuova segnalazione";
- **organizzatore**: tab *Segnalazioni* della sua dashboard;
- **team**: tab *Segnalazioni* di `/hackathons/my/:id`.

## 9. Pulizia dei team orfani
`POST /teams/cleanup` (solo `ORGANIZZATORE`): cerca gli utenti `UTENTE_SENZA_TEAM` che risultano ancora leader di un team (stato incoerente) e ne elimina il team con `deleteByLeaderId`. `creaTeam` fa la stessa pulizia se chi crea il team risulta già leader.
