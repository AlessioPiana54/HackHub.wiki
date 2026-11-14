# Test

## Backend — JUnit 5 + Mockito

Percorso: `Codice/app/src/test/java/hackhub/app/Application`. Sono test **unitari**: `IUnitOfWork`, i repository, `EntityFinder` e le utility sono mock. Dove conta verificare i permessi reali si usa l'`AuthorizationChecker` vero.

```bash
cd Codice/app
./mvnw test      # solo test
./mvnw verify    # test + report di coverage JaCoCo in target/site/jacoco/index.html
```

| Classe | Test | Cosa verifica |
| :--- | :-: | :--- |
| `Services/AuthServiceTest` | 5 | email duplicata; hash della password prima del salvataggio; login con email inesistente e con password errata (stesso errore 401); token restituito con credenziali corrette |
| `Services/HackathonServiceTest` | 3 | creazione da non organizzatore; chiusura valutazione fuori fase; proclamazione da non organizzatore |
| `Services/InvitoServiceTest` | 13 | destinatario inesistente o già in un team; mittente fuori dal team; invito duplicato; invito inesistente o destinato a un altro utente; rifiuto; accettazione con team in un hackathon attivo; accettazione riuscita; ritiro da mittente, da leader, da estraneo, di un invito inesistente |
| `Services/SottomissioneServiceTest` | 11 | invio fuori da `IN_CORSO`; team che ha già consegnato; utente fuori dal team; link non GitHub; invio riuscito; elenco per hackathon negato ai non-staff e consentito al giudice; valutazione fuori fase, da giudice non designato, doppia, riuscita (con `ValutazioneDTO`) |
| `Services/TeamServiceTest` | 8 | creazione con utente già in un team; abbandono da non membro; cessione da non leader; leader unico senza storico (team eliminato); leader unico con storico (team sciolto); leader unico durante un hackathon attivo; leader con altri membri; uscita di un membro |
| `Services/RichiestaSupportoServiceTest` | 7 | richiesta fuori da `IN_CORSO`; richiesta da estraneo; richiesta salvata; call con link non Meet/Webex; call da mentore non assegnato; call salvata; elenco negato ai non mentori |
| `Services/SegnalazioneServiceTest` | 4 | segnalazione del mentore; segnalazione di un non mentore; l'organizzatore vede tutto; un estraneo non vede nulla |
| `Services/UserServiceTest` | 7 | profilo trovato/non trovato; aggiornamento (entrambi i campi, nome vuoto ignorato, utente inesistente); `getUsersByRuolo` |
| `Scheduler/HackathonSchedulerTest` | 7 | tutte le transizioni automatiche: attesa→iscrizione, attesa→in corso, iscrizione→attesa, iscrizione→in corso, in corso→valutazione, e i casi in cui lo stato non cambia |
| `Strategies/LinkStrategyContextTest` | 14 | link GitHub validi (www, maiuscole, http/https) e non validi (dominio nella query, domini simili, `ftp:`, senza schema, `javascript:`, vuoti, null); link Meet/Webex; piattaforma non ammessa |
| **Totale** | **79** | |

## Frontend — Karma + Jasmine

```bash
cd Codice/frontend
npm test                                              # watch mode, Chrome
npm test -- --watch=false --browsers=ChromeHeadless   # come in CI
```

| Spec | Casi | Oggetto |
| :--- | :-: | :--- |
| `core/services/auth.service.spec.ts` | 22 | utente dal token all'avvio e riallineamento con `/users/me` (anche con ruolo cambiato); fallback se il token è incompleto; 401 → `clearAuth`; login; `clearAuth` (svuota solo le cache dati del service worker); `isAuthenticated`, `hasRole`, `hasAnyRole`, `getUserRole`; logout; `updateProfile`; decodifica del token |
| `core/interceptors/error.interceptor.spec.ts` | 8 | 403 generico e con il motivo del backend; 401 di sessione; 401 del login senza toast; status 0; messaggio dal body; messaggio generico; nessun toast sul successo |
| `core/services/toast.service.spec.ts` | 7 | `success`/`error`/`info`/`warning`, durata, azzeramento |
| `core/interceptors/auth.interceptor.spec.ts` | 5 | header Bearer; 401 → logout e redirect; 401 del login lasciato al form; altri errori ignorati |
| `shared/directives/has-role.directive.spec.ts` | 5 | mostra e nasconde in base al ruolo, aggiornamento al cambio di ruolo |
| `core/guards/role.guard.spec.ts` | 4 | ruolo ammesso, rotta senza vincoli, redirect a `/unauthorized` e al login |
| `core/guards/auth.guard.spec.ts` | 2 | accesso con e senza token |
| **Totale** | **53** | |

Coverage frontend: `ng test --code-coverage` (karma-coverage) → `coverage/`.

## Verifica end-to-end
Lo stack completo (`docker compose up --build`) è stato provato due volte, su un database vuoto e passando dal proxy Nginx (`http://localhost:4200/api`).

**Prova delle API**: un ciclo completo con lo scheduler reale:
- creazione dell'hackathon;
- team e inviti (anche il ritiro);
- iscrizione e sottomissione;
- supporto con call proposta e segnalazione;
- valutazione e chiusura della fase;
- classifica e proclamazione del vincitore;
- scioglimento del team con lo storico conservato.

In più vengono controllati gli stati HTTP (400/401/403/404), l'assenza di `password` nelle risposte e gli header Nginx (CSP, HSTS).

**Prova dell'interfaccia** in Chrome per ogni ruolo:
- creazione del team e accettazione dell'invito dalla pagina Team;
- ritiro di un invito;
- consegna e modifica del progetto;
- richiesta di supporto e visualizzazione della call;
- valutazione dal modale del giudice;
- chiusura della valutazione;
- proclamazione del vincitore;
- redirect dei guard verso `/unauthorized`;
- messaggio di credenziali errate sul login;
- nessun errore JavaScript in console.

Il profilo **prod** è stato avviato su un PostgreSQL vuoto: Flyway applica `V1__initial_schema.sql`, Hibernate valida lo schema e `/actuator/health` risponde 200. Senza `JWT_SECRET` l'avvio si ferma con un messaggio esplicito.

## In CI
Entrambe le suite girano a ogni push e PR su `main` (vedi [CI/CD](CI-CD)). Se una fallisce, le immagini Docker non vengono pubblicate.
