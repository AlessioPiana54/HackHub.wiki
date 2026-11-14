# Frontend Angular

Percorso: `Codice/frontend` · Angular 17 con architettura a **NgModule** e moduli di funzionalità caricati in **lazy loading**.

## Struttura

```
src/
├── app/
│   ├── app.module.ts / app-routing.module.ts / app.component.*   # shell: sidebar, topbar, banner PWA
│   ├── core/
│   │   ├── guards/        auth.guard.ts, role.guard.ts
│   │   ├── interceptors/  auth.interceptor.ts, error.interceptor.ts
│   │   ├── models/        hackathon, team, invito, sottomissione, user (allineati ai DTO del backend)
│   │   └── services/      auth, hackathon, team, invitations, sottomissione,
│   │                      support-request, report, dashboard, toast, pwa, team-update
│   ├── features/
│   │   ├── auth/          login, register
│   │   ├── dashboard/     dashboard
│   │   ├── hackathons/    hackathons, hackathon-details, create-hackathon, my-hackathon,
│   │   │                  judge-, mentor-, organizer-hackathon-dashboard
│   │   ├── teams/         teams, my-teams, create-team, team-details, team-manage
│   │   ├── invitations/   invitations
│   │   ├── profile/       profile
│   │   ├── offline/       offline (standalone)
│   │   └── unauthorized/  unauthorized (standalone)
│   └── shared/            footer, toast, direttiva *appHasRole
├── styles/                _variables, _mixins, _typography, _buttons (SCSS)
├── environments/          environment.ts / environment.prod.ts
├── manifest.webmanifest
└── ngsw-config.json
```

## Rotte e guard

| Path | Componente | Accesso |
| :--- | :--- | :--- |
| `/` , `**` | redirect → `/auth/login` | — |
| `/auth/login`, `/auth/register` | `AuthModule` | pubblico |
| `/offline` | `OfflineComponent` | pubblico |
| `/unauthorized` | `UnauthorizedComponent` | autenticato |
| `/dashboard`, `/profile`, `/invitations` | moduli omonimi | autenticato |
| `/hackathons` | `HackathonsComponent` (elenco) | autenticato |
| `/hackathons/:id` | `HackathonDetailsComponent` | autenticato |
| `/hackathons/create` | `CreateHackathonComponent` | `ORGANIZZATORE` |
| `/hackathons/organizer/:id` | `OrganizerHackathonDashboardComponent` | `ORGANIZZATORE` |
| `/hackathons/judge/:id` | `JudgeHackathonDashboardComponent` | `GIUDICE` |
| `/hackathons/mentor/:id` | `MentorHackathonDashboardComponent` | `MENTORE` |
| `/hackathons/my/:id` | `MyHackathonComponent` | partecipanti |
| `/teams`, `/teams/my-teams` | `TeamsComponent`, `MyTeamsComponent` | partecipanti |
| `/teams/create` | `CreateTeamComponent` | `UTENTE_SENZA_TEAM` |
| `/teams/:teamId` | `TeamDetailsComponent` | autenticato |
| `/teams/:teamId/manage` | `TeamManageComponent` | `LEADER_TEAM` |

"Partecipanti" = `UTENTE_SENZA_TEAM`, `MEMBRO_TEAM`, `LEADER_TEAM`.

- `AuthGuard` (sui moduli) controlla la presenza del token.
- `roleGuard` (funzionale, legge `route.data.roles`) controlla il ruolo dell'utente corrente:
  - utente non autenticato → `/auth/login?returnUrl=...`;
  - ruolo non ammesso → `/unauthorized`.

I guard migliorano la navigazione: le regole vere restano nel backend.

## Shell dell'applicazione (`AppComponent`)
- **Sidebar** (nascosta sulle rotte `/auth`): Dashboard, Hackathon, Team (solo partecipanti), Profilo, più una sezione dinamica secondo il ruolo:

  | Ruolo | Sezione | Endpoint | Link |
  | :--- | :--- | :--- | :--- |
  | ORGANIZZATORE | *Hackathon Organizzati* | `GET /hackathons/organizer/my` | `/hackathons/organizer/:id` |
  | GIUDICE | *Hackathon da Giudicare* | `GET /hackathons/judge/my` | `/hackathons/judge/:id` |
  | MENTORE | *Hackathon da Mentore* | `GET /hackathons/mentor/my` | `/hackathons/mentor/:id` |
  | partecipanti | *Miei Hackathon* | `GET /hackathons/my` | `/hackathons/my/:id` |
- **Topbar** con l'utente corrente e il logout; menu mobile a scomparsa.
- **Banner di installazione PWA** gestito da `PwaService`.

## Schermate per ruolo

| Componente | Chi lo usa | Funzioni |
| :--- | :--- | :--- |
| `DashboardComponent` | tutti | statistiche (hackathon, team, inviti in attesa) con `forkJoin`; azioni rapide filtrate con `*appHasRole` |
| `HackathonsComponent` | tutti | elenco con filtri per stato; "Crea" (ORG); "Iscriviti" (leader) |
| `HackathonDetailsComponent` | tutti | dettaglio e iscrizione |
| `CreateHackathonComponent` | ORGANIZZATORE | form reattivo; giudici e mentori da `/users/by-role/{GIUDICE,MENTORE}` |
| `OrganizerHackathonDashboardComponent` | ORGANIZZATORE | tab *Team iscritti*, *Progetti* (con voti), *Segnalazioni*, *Classifica* con il pulsante **Proclama vincitore** (in `IN_PREMIAZIONE`) e il nome del vincitore a hackathon concluso |
| `JudgeHackathonDashboardComponent` | GIUDICE | tab *Progetti*: modale di valutazione (voto + giudizio obbligatorio), badge "Valutato: X/10" sui progetti già valutati; tab *Classifica* (disponibile in premiazione); pulsante **Chiudi valutazione** |
| `MentorHackathonDashboardComponent` | MENTORE | tab *Richieste supporto* (proponi o modifica la call), *Segnalazioni*; modale "Nuova segnalazione" con l'elenco dei team iscritti |
| `MyHackathonComponent` | partecipanti | tab *Dettagli*; *Segnalazioni* sul proprio team; *Sottomissione* (consegna, modifica finché in corso, voto e giudizio a valutazione avvenuta); *Supporto* (nuova richiesta in `IN_CORSO` ed elenco delle call proposte dai mentori) |
| `TeamsComponent` | partecipanti | team corrente e membri, oppure inviti ricevuti (accetta/rifiuta) e creazione del team |
| `TeamManageComponent` | leader | rinomina, invita via email, trasferisce la leadership, abbandona |
| `InvitationsComponent` | partecipanti | tab ricevuti (accetta/rifiuta) e inviati (ritira) |
| `ProfileComponent` | tutti | modifica di nome e cognome |

## Servizi core

| Servizio | Endpoint / ruolo |
| :--- | :--- |
| `AuthService` | `/auth/login`, `/auth/register`, `/auth/logout`, `/users/me`, `/users/by-role/{r}`. Mantiene `currentUser$` (`BehaviorSubject`). All'avvio mostra l'utente letto dal token e lo **riallinea** con `/users/me`; al logout svuota token e cache dati del service worker |
| `HackathonService` | `/hackathons/**`, compresi `getOrganizerHackathons`, `proclamaVincitore`, `terminaFaseValutazione` |
| `TeamService` | `/teams/**` |
| `InvitationsService` | `/invitations/**`, compreso `withdrawInvitation` (DELETE) |
| `SottomissioneService` | `/submissions/**` |
| `SupportRequestService` | `create`, `getRequestsByHackathon`, `getProposedCalls`, `proposeCall` |
| `ReportService` | `/segnalazioni` |
| `DashboardService` | aggregazione delle statistiche |
| `ToastService` | notifiche mostrate da `ToastComponent` |
| `TeamUpdateService` | `Subject` per notificare ai componenti le modifiche ai team |
| `PwaService` | intercetta `beforeinstallprompt`, espone `showInstallBanner$`, `installApp()` |

Le interfacce in `core/models` e nei service rispecchiano i DTO del backend: `SottomissioneDTO`, `ValutazioneDTO`, `RichiestaSupportoDTO`, `SegnalazioneDTO`, `TeamDTO`, `HackathonSummaryDTO`, `InvitoDTO`, `UserDTO` (vedi [API REST](API-REST)).

## Autenticazione nel client
1. Il login salva il token in `localStorage['hackhub_token']` e imposta `currentUser`.
2. `authInterceptor` aggiunge `Authorization: Bearer <token>` a ogni richiesta; su un 401 (tranne login e registrazione) pulisce la sessione e porta al login.
3. `errorInterceptor` mostra un toast per gli errori HTTP (vedi [Gestione errori](Validazione-e-Gestione-Errori#gestione-errori-nel-frontend)).
4. Dopo le azioni che cambiano il ruolo (creazione team, accettazione invito, abbandono, cessione della leadership) i componenti aggiornano subito l'utente in locale. Al riavvio dell'app il ruolo viene comunque riletto dal server.

## Direttiva `*appHasRole`
```html
<button *appHasRole="['ORGANIZZATORE']">Crea hackathon</button>
```
Si iscrive a `currentUser$` e crea o rimuove la vista quando cambia l'utente.

## PWA
- `ServiceWorkerModule.register('ngsw-worker.js', { enabled: environment.production, registrationStrategy: 'registerWhenStable:30000' })`: il service worker è attivo nella build di produzione.
- `ngsw-config.json`:
  - `assetGroups`: *app-shell* (prefetch di index, manifest, JS, CSS) e *assets* (lazy);
  - `dataGroups`: `hackathons-api` (`/api/hackathons`, freshness, maxAge 5 min, timeout 3 s) e `api-cache` (`/api/**`, freshness, maxAge 1 min, timeout 3 s).
- Al logout le cache `dataGroups` vengono svuotate.
- `manifest.webmanifest`: "HackHub - Gestione Hackathon", `display: standalone`, `theme_color #1E3A5F`, icone 96–512 px (192 e 512 *maskable*).
- Prova in locale: vedi [Installazione](Installazione-e-Sviluppo-Locale#testare-la-pwa).

## Sviluppo e build
- `npm start` → `ng serve --proxy-config proxy.conf.json` (proxy di `/api` verso `http://localhost:8080`).
- `npm run build -- --configuration production` → `dist/frontend`, con service worker e budget.
- `npm test` → Karma/Jasmine (vedi [Test](Test)).

## Dockerfile e Nginx
- Build multi-stage: `node:22-alpine` (`npm ci`, build di produzione) → `nginx:alpine`.
- `entrypoint.sh` imposta `PORT` (default 8080), esegue `envsubst '${BACKEND_URL} ${PORT}'` sul template `nginx.conf` e avvia nginx in ascolto su `${PORT}`.
- Il proxy `/api/` → `${BACKEND_URL}/api/` aggiunge gli header `X-Forwarded-*`.
- `.gitattributes` mantiene `entrypoint.sh` con fine riga LF, necessario dentro il container Linux.
