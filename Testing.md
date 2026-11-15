# Testing

## Backend — JUnit 5 + Mockito

Path: `Codice/app/src/test/java/hackhub/app/Application`. These are **unit** tests: `IUnitOfWork`, the repositories, `EntityFinder`, and the utilities are mocks. Where checking the real permissions matters, the real `AuthorizationChecker` is used.

```bash
cd Codice/app
./mvnw test      # tests only
./mvnw verify    # tests + JaCoCo coverage report in target/site/jacoco/index.html
```

| Class | Tests | What it checks |
| :--- | :-: | :--- |
| `Services/AuthServiceTest` | 5 | duplicate email; password hashed before saving; login with a non-existent email and with a wrong password (same 401 error); token returned with correct credentials |
| `Services/HackathonServiceTest` | 3 | creation by a non-organizer; closing the evaluation out of phase; announcement by a non-organizer |
| `Services/InvitoServiceTest` | 13 | recipient non-existent or already in a team; sender not in the team; duplicate invitation; invitation non-existent or addressed to another user; declining; accepting with the team in an active hackathon; successful acceptance; withdrawal by the sender, by the leader, by an outsider, of a non-existent invitation |
| `Services/SottomissioneServiceTest` | 11 | submission outside `IN_CORSO`; team that already submitted; user not in the team; non-GitHub link; successful submission; per-hackathon list denied to non-staff and allowed to the judge; evaluation out of phase, by a non-appointed judge, duplicate, successful (with `ValutazioneDTO`) |
| `Services/TeamServiceTest` | 8 | creation by a user already in a team; leaving by a non-member; handover by a non-leader; sole leader with no history (team deleted); sole leader with history (team dissolved); sole leader during an active hackathon; leader with other members; a member leaving |
| `Services/RichiestaSupportoServiceTest` | 7 | request outside `IN_CORSO`; request by an outsider; request saved; call with a non-Meet/Webex link; call by an unassigned mentor; call saved; list denied to non-mentors |
| `Services/SegnalazioneServiceTest` | 4 | report by the mentor; report by a non-mentor; the organizer sees everything; an outsider sees nothing |
| `Services/UserServiceTest` | 7 | profile found/not found; update (both fields, empty name ignored, non-existent user); `getUsersByRuolo` |
| `Scheduler/HackathonSchedulerTest` | 7 | all automatic transitions: pending→registration, pending→in progress, registration→pending, registration→in progress, in progress→evaluation, and the cases where the state does not change |
| `Strategies/LinkStrategyContextTest` | 14 | valid GitHub links (www, uppercase, http/https) and invalid ones (domain in the query, look-alike domains, `ftp:`, no scheme, `javascript:`, empty, null); Meet/Webex links; platform not allowed |
| **Total** | **79** | |

## Frontend — Karma + Jasmine

```bash
cd Codice/frontend
npm test                                              # watch mode, Chrome
npm test -- --watch=false --browsers=ChromeHeadless   # as in CI
```

| Spec | Cases | Subject |
| :--- | :-: | :--- |
| `core/services/auth.service.spec.ts` | 22 | user from the token on startup and resync with `/users/me` (also with a changed role); fallback if the token is incomplete; 401 → `clearAuth`; login; `clearAuth` (empties only the service worker's data caches); `isAuthenticated`, `hasRole`, `hasAnyRole`, `getUserRole`; logout; `updateProfile`; token decoding |
| `core/interceptors/error.interceptor.spec.ts` | 8 | generic 403 and with the backend's reason; session 401; login 401 without toast; status 0; message from the body; generic message; no toast on success |
| `core/services/toast.service.spec.ts` | 7 | `success`/`error`/`info`/`warning`, duration, clearing |
| `core/interceptors/auth.interceptor.spec.ts` | 5 | Bearer header; 401 → logout and redirect; login 401 left to the form; other errors ignored |
| `shared/directives/has-role.directive.spec.ts` | 5 | shows and hides based on role, update on role change |
| `core/guards/role.guard.spec.ts` | 4 | allowed role, route without constraints, redirect to `/unauthorized` and to login |
| `core/guards/auth.guard.spec.ts` | 2 | access with and without a token |
| **Total** | **53** | |

Frontend coverage: `ng test --code-coverage` (karma-coverage) → `coverage/`.

## End-to-end verification
The full stack (`docker compose up --build`) was tested twice, on an empty database and through the Nginx proxy (`http://localhost:4200/api`).

**API test**: a full cycle with the real scheduler:
- hackathon creation;
- teams and invitations (including withdrawal);
- registration and submission;
- support with a proposed call, and a report;
- evaluation and closing the phase;
- leaderboard and winner announcement;
- team dissolution with history preserved.

It also checks HTTP statuses (400/401/403/404), the absence of `password` in responses, and the Nginx headers (CSP, HSTS).

**UI test** in Chrome for each role:
- team creation and accepting the invitation from the Team page;
- withdrawing an invitation;
- submitting and editing the project;
- support request and viewing the call;
- evaluation from the judge's modal;
- closing the evaluation;
- announcing the winner;
- guard redirects to `/unauthorized`;
- wrong-credentials message on login;
- no JavaScript errors in the console.

The **prod** profile was started on an empty PostgreSQL: Flyway applies `V1__initial_schema.sql`, Hibernate validates the schema, and `/actuator/health` answers 200. Without `JWT_SECRET` startup stops with an explicit message.

## In CI
Both suites run on every push and PR to `main` (see [CI/CD](CI-CD)). If one fails, the Docker images are not published.
