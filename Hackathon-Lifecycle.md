# Hackathon lifecycle

## States

| State | Meaning | Enabled operations |
| :--- | :--- | :--- |
| `IN_ATTESA` | Created, registration not open yet (or closed with the event not started yet) | — |
| `IN_ISCRIZIONE` | Registration window open | Team registration (`/join`) |
| `IN_CORSO` | Event in progress | Submissions (send/edit), support requests |
| `IN_VALUTAZIONE` | Event over, the judge is evaluating | Evaluations, closing the phase |
| `IN_PREMIAZIONE` | Evaluations complete | Leaderboard (organizer/judge), winner announcement |
| `CONCLUSO` | Winner announced | Public leaderboard |

## State diagram

```mermaid
stateDiagram-v2
    direction LR
    [*] --> IN_ATTESA : creation (inizioIscrizioni in the future)
    [*] --> IN_ISCRIZIONE : creation (inizioIscrizioni ≤ now)
    IN_ATTESA --> IN_ISCRIZIONE : ⏱ inizioIscrizioni < now < scadenzaIscrizioni
    IN_ISCRIZIONE --> IN_ATTESA : ⏱ scadenzaIscrizioni < now < dataInizio
    IN_ATTESA --> IN_CORSO : ⏱ dataInizio < now < dataFine
    IN_ISCRIZIONE --> IN_CORSO : ⏱ dataInizio < now < dataFine
    IN_CORSO --> IN_VALUTAZIONE : ⏱ now > dataFine
    IN_VALUTAZIONE --> IN_PREMIAZIONE : 👤 judge — PATCH /status (all submissions evaluated)
    IN_PREMIAZIONE --> CONCLUSO : 👤 organizer — POST /winner (prize payment)
    CONCLUSO --> [*]
```

⏱ = automatic scheduler transition · 👤 = manual transition.

### Initial state
`HackathonService.creaHackathon` sets `IN_ISCRIZIONE` if `inizioIscrizioni <= now`, otherwise `IN_ATTESA`. In practice, however, `HackathonValidator` **rejects an `inizioIscrizioni` in the past**, so a hackathon is almost always created as `IN_ATTESA` and moves to `IN_ISCRIZIONE` on the scheduler's first run (within one minute).

### Date constraints (validator)
```
now ≤ inizioIscrizioni < scadenzaIscrizioni ≤ dataInizio < dataFine
```
- `dataFine` (end date) after `dataInizio` (start date)
- `scadenzaIscrizioni` (registration deadline) after `inizioIscrizioni` (registration start)
- `scadenzaIscrizioni` not after `dataInizio`
- `inizioIscrizioni` not after `dataInizio`
- `inizioIscrizioni` not in the past

## The scheduler

`Application/Scheduler/HackathonScheduler` (enabled by `@EnableScheduling` in `HackHubApplication`):

```java
@Scheduled(cron = "0 * * * * *") // at second 0 of every minute
@Transactional
public void updateHackathonStates()
```

1. Loads the hackathons whose state is **not** `CONCLUSO`, `IN_VALUTAZIONE`, or `IN_PREMIAZIONE` (`findByStatoNotIn`).
2. For each one it evaluates the transition based on `LocalDateTime.now()`:
   - `IN_ATTESA` → `IN_ISCRIZIONE` if we are inside the registration window, otherwise → `IN_CORSO` if we are inside the event window.
   - `IN_ISCRIZIONE` → `IN_ATTESA` if registration has closed but the event has not started; → `IN_CORSO` if the event is in progress.
   - `IN_CORSO` → `IN_VALUTAZIONE` if `dataFine` has passed.
3. Saves only the hackathons that changed.

Transitions happen **one step per run**: a hackathon with all dates in the past advances by one state per minute.

> Dates are `LocalDateTime` without a time zone. The backend container runs with `TZ=Europe/Rome`, so the scheduler compares them with Italian time, the same time zone the organizer enters them in.

## Manual transitions

### Closing the evaluation — `PATCH /api/hackathons/{id}/status`
`HackathonService.terminaFaseValutazione`:
1. state == `IN_VALUTAZIONE`, otherwise 400;
2. requester == the hackathon's judge, otherwise 403;
3. every submission of the hackathon has an evaluation, otherwise 400 `"Non tutte le sottomissioni sono state valutate..."` ("Not all submissions have been evaluated...");
4. state → `IN_PREMIAZIONE`.

A hackathon **with no submissions** can be closed right away. The judge's UI has a "Chiudi valutazione" (Close evaluation) button.

### Announcing the winner — `POST /api/hackathons/{id}/winner?teamId=...`
`HackathonService.proclamaVincitore`:
1. requester == organizer (403), state == `IN_PREMIAZIONE` (400);
2. the team must have a submission for the hackathon and a leader to pay the prize to (400);
3. `IPaymentManager.processPayment(leaderId, premioInDenaro)` (implementation `MockPaymentManager`: it only prints); if it fails → 400 `"Errore durante il pagamento: ..."` ("Error during payment: ...");
4. `vincitore = team`, state → `CONCLUSO`.

The winner is **chosen by the organizer** from the *Classifica* (Leaderboard) tab of their dashboard ("Proclama vincitore" / Announce winner button): the top of the leaderboard is not picked automatically. From then on `HackathonSummaryDTO.vincitoreNome` is set and the UI shows the winner.

## Leaderboard
`GET /api/hackathons/{id}/classifica` → `List<ClassificaTeamDTO { teamId, nomeTeam, punteggio }>` sorted by descending score. Available in `IN_PREMIAZIONE` (organizer and judge only) and `CONCLUSO` (everyone). If an evaluation is missing → 400.
