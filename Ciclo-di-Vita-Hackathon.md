# Ciclo di vita di un hackathon

## Stati

| Stato | Significato | Operazioni abilitate |
| :--- | :--- | :--- |
| `IN_ATTESA` | Creato, iscrizioni non ancora aperte (oppure chiuse e evento non ancora iniziato) | — |
| `IN_ISCRIZIONE` | Finestra di iscrizione aperta | Iscrizione dei team (`/join`) |
| `IN_CORSO` | Evento in svolgimento | Sottomissioni (invio/modifica), richieste di supporto |
| `IN_VALUTAZIONE` | Evento terminato, il giudice valuta | Valutazioni, chiusura della fase |
| `IN_PREMIAZIONE` | Valutazioni complete | Classifica (org/giudice), proclamazione del vincitore |
| `CONCLUSO` | Vincitore proclamato | Classifica pubblica |

## Diagramma degli stati

```mermaid
stateDiagram-v2
    direction LR
    [*] --> IN_ATTESA : creazione (inizioIscrizioni nel futuro)
    [*] --> IN_ISCRIZIONE : creazione (inizioIscrizioni ≤ now)
    IN_ATTESA --> IN_ISCRIZIONE : ⏱ inizioIscrizioni < now < scadenzaIscrizioni
    IN_ISCRIZIONE --> IN_ATTESA : ⏱ scadenzaIscrizioni < now < dataInizio
    IN_ATTESA --> IN_CORSO : ⏱ dataInizio < now < dataFine
    IN_ISCRIZIONE --> IN_CORSO : ⏱ dataInizio < now < dataFine
    IN_CORSO --> IN_VALUTAZIONE : ⏱ now > dataFine
    IN_VALUTAZIONE --> IN_PREMIAZIONE : 👤 giudice — PATCH /status (tutte le sottomissioni valutate)
    IN_PREMIAZIONE --> CONCLUSO : 👤 organizzatore — POST /winner (pagamento premio)
    CONCLUSO --> [*]
```

⏱ = transizione automatica dello scheduler · 👤 = transizione manuale.

### Stato iniziale
`HackathonService.creaHackathon` imposta `IN_ISCRIZIONE` se `inizioIscrizioni <= now`, altrimenti `IN_ATTESA`. In pratica però `HackathonValidator` **rifiuta un `inizioIscrizioni` nel passato**, quindi un hackathon nasce quasi sempre `IN_ATTESA` e passa a `IN_ISCRIZIONE` al primo giro dello scheduler (entro un minuto).

### Vincoli sulle date (validator)
```
now ≤ inizioIscrizioni < scadenzaIscrizioni ≤ dataInizio < dataFine
```
- `dataFine` dopo `dataInizio`
- `scadenzaIscrizioni` dopo `inizioIscrizioni`
- `scadenzaIscrizioni` non dopo `dataInizio`
- `inizioIscrizioni` non dopo `dataInizio`
- `inizioIscrizioni` non nel passato

## Lo scheduler

`Application/Scheduler/HackathonScheduler` (abilitato da `@EnableScheduling` in `HackHubApplication`):

```java
@Scheduled(cron = "0 * * * * *") // al secondo 0 di ogni minuto
@Transactional
public void updateHackathonStates()
```

1. Carica gli hackathon con stato **diverso** da `CONCLUSO`, `IN_VALUTAZIONE`, `IN_PREMIAZIONE` (`findByStatoNotIn`).
2. Per ognuno valuta la transizione in base a `LocalDateTime.now()`:
   - `IN_ATTESA` → `IN_ISCRIZIONE` se siamo nella finestra di iscrizione, altrimenti → `IN_CORSO` se siamo nella finestra dell'evento.
   - `IN_ISCRIZIONE` → `IN_ATTESA` se le iscrizioni sono scadute ma l'evento non è iniziato; → `IN_CORSO` se l'evento è in corso.
   - `IN_CORSO` → `IN_VALUTAZIONE` se `dataFine` è passata.
3. Salva solo gli hackathon cambiati.

Le transizioni avvengono **un passo per esecuzione**: un hackathon con tutte le date nel passato avanza di uno stato al minuto.

> Le date sono `LocalDateTime` senza fuso orario. Il container del backend gira con `TZ=Europe/Rome`, quindi lo scheduler le confronta con l'ora italiana, la stessa con cui l'organizzatore le inserisce.

## Transizioni manuali

### Chiusura della valutazione — `PATCH /api/hackathons/{id}/status`
`HackathonService.terminaFaseValutazione`:
1. stato == `IN_VALUTAZIONE`, altrimenti 400;
2. richiedente == giudice dell'hackathon, altrimenti 403;
3. ogni sottomissione dell'hackathon ha una valutazione, altrimenti 400 `"Non tutte le sottomissioni sono state valutate..."`;
4. stato → `IN_PREMIAZIONE`.

Un hackathon **senza sottomissioni** può essere chiuso subito. Nell'interfaccia del giudice c'è il pulsante "Chiudi valutazione".

### Proclamazione del vincitore — `POST /api/hackathons/{id}/winner?teamId=...`
`HackathonService.proclamaVincitore`:
1. richiedente == organizzatore (403), stato == `IN_PREMIAZIONE` (400);
2. il team deve avere una sottomissione per l'hackathon e un leader a cui versare il premio (400);
3. `IPaymentManager.processPayment(leaderId, premioInDenaro)` (implementazione `MockPaymentManager`: stampa soltanto); se fallisce → 400 `"Errore durante il pagamento: ..."`;
4. `vincitore = team`, stato → `CONCLUSO`.

Il vincitore viene **scelto dall'organizzatore** dalla tab *Classifica* della sua dashboard (pulsante "Proclama vincitore"): non viene preso in automatico il primo della classifica. Da quel momento `HackathonSummaryDTO.vincitoreNome` è valorizzato e l'interfaccia mostra il vincitore.

## Classifica
`GET /api/hackathons/{id}/classifica` → `List<ClassificaTeamDTO { teamId, nomeTeam, punteggio }>` ordinata per voto decrescente. Disponibile in `IN_PREMIAZIONE` (solo organizzatore e giudice) e `CONCLUSO` (tutti). Se manca una valutazione → 400.
