# Angular frontend

Path: `Codice/frontend` · Angular 17 with an **NgModule** architecture and **lazy-loaded** feature modules.

## Structure

```
src/
├── app/
│   ├── app.module.ts / app-routing.module.ts / app.component.*   # shell: sidebar, topbar, PWA banner
│   ├── core/
│   │   ├── guards/        auth.guard.ts, role.guard.ts
│   │   ├── interceptors/  auth.interceptor.ts, error.interceptor.ts
│   │   ├── models/        hackathon, team, invito, sottomissione, user (aligned with the backend DTOs)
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
│   └── shared/            footer, toast, *appHasRole directive
├── styles/                _variables, _mixins, _typography, _buttons (SCSS)
├── environments/          environment.ts / environment.prod.ts
├── manifest.webmanifest
└── ngsw-config.json
```

## Routes and guards

| Path | Component | Access |
| :--- | :--- | :--- |
| `/` , `**` | redirect → `/auth/login` | — |
| `/auth/login`, `/auth/register` | `AuthModule` | public |
| `/offline` | `OfflineComponent` | public |
| `/unauthorized` | `UnauthorizedComponent` | authenticated |
| `/dashboard`, `/profile`, `/invitations` | modules of the same name | authenticated |
| `/hackathons` | `HackathonsComponent` (list) | authenticated |
| `/hackathons/:id` | `HackathonDetailsComponent` | authenticated |
| `/hackathons/create` | `CreateHackathonComponent` | `ORGANIZZATORE` |
| `/hackathons/organizer/:id` | `OrganizerHackathonDashboardComponent` | `ORGANIZZATORE` |
| `/hackathons/judge/:id` | `JudgeHackathonDashboardComponent` | `GIUDICE` |
| `/hackathons/mentor/:id` | `MentorHackathonDashboardComponent` | `MENTORE` |
| `/hackathons/my/:id` | `MyHackathonComponent` | participants |
| `/teams`, `/teams/my-teams` | `TeamsComponent`, `MyTeamsComponent` | participants |
| `/teams/create` | `CreateTeamComponent` | `UTENTE_SENZA_TEAM` |
| `/teams/:teamId` | `TeamDetailsComponent` | authenticated |
| `/teams/:teamId/manage` | `TeamManageComponent` | `LEADER_TEAM` |

"Participants" = `UTENTE_SENZA_TEAM`, `MEMBRO_TEAM`, `LEADER_TEAM`.

- `AuthGuard` (on the modules) checks that a token is present.
- `roleGuard` (functional, reads `route.data.roles`) checks the current user's role:
  - unauthenticated user → `/auth/login?returnUrl=...`;
  - role not allowed → `/unauthorized`.

The guards improve navigation: the real rules remain in the backend.

## Application shell (`AppComponent`)
- **Sidebar** (hidden on the `/auth` routes): Dashboard, Hackathon, Team (participants only), Profile, plus a dynamic section depending on the role:

  | Role | Section | Endpoint | Link |
  | :--- | :--- | :--- | :--- |
  | ORGANIZZATORE | *Hackathon Organizzati* (Organized hackathons) | `GET /hackathons/organizer/my` | `/hackathons/organizer/:id` |
  | GIUDICE | *Hackathon da Giudicare* (Hackathons to judge) | `GET /hackathons/judge/my` | `/hackathons/judge/:id` |
  | MENTORE | *Hackathon da Mentore* (Hackathons as mentor) | `GET /hackathons/mentor/my` | `/hackathons/mentor/:id` |
  | participants | *Miei Hackathon* (My hackathons) | `GET /hackathons/my` | `/hackathons/my/:id` |
- **Topbar** with the current user and logout; collapsible mobile menu.
- **PWA install banner** managed by `PwaService`.

## Screens by role

| Component | Used by | Features |
| :--- | :--- | :--- |
| `DashboardComponent` | everyone | statistics (hackathons, teams, pending invitations) with `forkJoin`; quick actions filtered with `*appHasRole` |
| `HackathonsComponent` | everyone | list with status filters; "Crea" (Create, ORG); "Iscriviti" (Register, leader) |
| `HackathonDetailsComponent` | everyone | detail and registration |
| `CreateHackathonComponent` | ORGANIZZATORE | reactive form; judges and mentors from `/users/by-role/{GIUDICE,MENTORE}` |
| `OrganizerHackathonDashboardComponent` | ORGANIZZATORE | tabs *Team iscritti* (Registered teams), *Progetti* (Projects, with scores), *Segnalazioni* (Reports), *Classifica* (Leaderboard) with the **Proclama vincitore** (Announce winner) button (in `IN_PREMIAZIONE`) and the winner's name once the hackathon is concluded |
| `JudgeHackathonDashboardComponent` | GIUDICE | *Progetti* tab: evaluation modal (score + required feedback), "Valutato: X/10" (Evaluated) badge on projects already evaluated; *Classifica* tab (available during awarding); **Chiudi valutazione** (Close evaluation) button |
| `MentorHackathonDashboardComponent` | MENTORE | tabs *Richieste supporto* (Support requests: propose or edit the call), *Segnalazioni*; "Nuova segnalazione" (New report) modal with the list of registered teams |
| `MyHackathonComponent` | participants | *Dettagli* (Details) tab; *Segnalazioni* about one's own team; *Sottomissione* (Submission: submit, edit while in progress, score and feedback once evaluated); *Supporto* (Support: new request in `IN_CORSO` and list of calls proposed by mentors) |
| `TeamsComponent` | participants | current team and members, or received invitations (accept/decline) and team creation |
| `TeamManageComponent` | leader | rename, invite by email, transfer leadership, leave |
| `InvitationsComponent` | participants | received (accept/decline) and sent (withdraw) tabs |
| `ProfileComponent` | everyone | edit first and last name |

## Core services

| Service | Endpoint / role |
| :--- | :--- |
| `AuthService` | `/auth/login`, `/auth/register`, `/auth/logout`, `/users/me`, `/users/by-role/{r}`. Holds `currentUser$` (`BehaviorSubject`). On startup it shows the user read from the token and **resyncs** it with `/users/me`; on logout it clears the token and the service worker's data cache |
| `HackathonService` | `/hackathons/**`, including `getOrganizerHackathons`, `proclamaVincitore`, `terminaFaseValutazione` |
| `TeamService` | `/teams/**` |
| `InvitationsService` | `/invitations/**`, including `withdrawInvitation` (DELETE) |
| `SottomissioneService` | `/submissions/**` |
| `SupportRequestService` | `create`, `getRequestsByHackathon`, `getProposedCalls`, `proposeCall` |
| `ReportService` | `/segnalazioni` |
| `DashboardService` | statistics aggregation |
| `ToastService` | notifications shown by `ToastComponent` |
| `TeamUpdateService` | `Subject` that notifies components of team changes |
| `PwaService` | intercepts `beforeinstallprompt`, exposes `showInstallBanner$`, `installApp()` |

The interfaces in `core/models` and in the services mirror the backend DTOs: `SottomissioneDTO`, `ValutazioneDTO`, `RichiestaSupportoDTO`, `SegnalazioneDTO`, `TeamDTO`, `HackathonSummaryDTO`, `InvitoDTO`, `UserDTO` (see [REST API](REST-API)).

## Authentication in the client
1. Login saves the token in `localStorage['hackhub_token']` and sets `currentUser`.
2. `authInterceptor` adds `Authorization: Bearer <token>` to every request; on a 401 (except login and registration) it clears the session and goes to the login page.
3. `errorInterceptor` shows a toast for HTTP errors (see [Error handling](Validation-and-Error-Handling#error-handling-in-the-frontend)).
4. After actions that change the role (team creation, accepting an invitation, leaving, handing over leadership) the components update the user locally right away. When the app restarts, the role is read again from the server anyway.

## `*appHasRole` directive
```html
<button *appHasRole="['ORGANIZZATORE']">Crea hackathon</button>
```
It subscribes to `currentUser$` and creates or removes the view when the user changes.

## PWA
- `ServiceWorkerModule.register('ngsw-worker.js', { enabled: environment.production, registrationStrategy: 'registerWhenStable:30000' })`: the service worker is active in the production build.
- `ngsw-config.json`:
  - `assetGroups`: *app-shell* (prefetch of index, manifest, JS, CSS) and *assets* (lazy);
  - `dataGroups`: `hackathons-api` (`/api/hackathons`, freshness, maxAge 5 min, timeout 3 s) and `api-cache` (`/api/**`, freshness, maxAge 1 min, timeout 3 s).
- On logout the `dataGroups` caches are emptied.
- `manifest.webmanifest`: "HackHub - Gestione Hackathon", `display: standalone`, `theme_color #1E3A5F`, icons 96–512 px (192 and 512 *maskable*).
- Testing locally: see [Installation](Installation-and-Local-Development#testing-the-pwa).

## Development and build
- `npm start` → `ng serve --proxy-config proxy.conf.json` (proxies `/api` to `http://localhost:8080`).
- `npm run build -- --configuration production` → `dist/frontend`, with service worker and budgets.
- `npm test` → Karma/Jasmine (see [Testing](Testing)).

## Dockerfile and Nginx
- Multi-stage build: `node:22-alpine` (`npm ci`, production build) → `nginx:alpine`.
- `entrypoint.sh` sets `PORT` (default 8080), runs `envsubst '${BACKEND_URL} ${PORT}'` on the `nginx.conf` template, and starts nginx listening on `${PORT}`.
- The `/api/` → `${BACKEND_URL}/api/` proxy adds the `X-Forwarded-*` headers.
- `.gitattributes` keeps `entrypoint.sh` with LF line endings, required inside the Linux container.
