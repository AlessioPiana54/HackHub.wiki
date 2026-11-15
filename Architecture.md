# Architecture

## Overview

```mermaid
graph TD
    B((Browser / PWA)) -->|HTTP| N[Nginx<br/>static Angular SPA]
    N -->|/api/* proxy_pass to BACKEND_URL| S[Spring Boot :8080<br/>REST API]
    S -->|JDBC / HikariCP| P[(PostgreSQL 15<br/>db: hackhub)]
    S -.->|cron every minute| SCH[HackathonScheduler]
```

- The browser talks **only to Nginx**: it serves Angular's static files (SPA fallback to `index.html`) and forwards `/api/*` to the backend. This way the frontend and the API share the same origin and CORS is not needed in production.
- The backend is **stateless** (JWT). The state scheduler runs inside the backend, which is meant to run as a single replica (see [Design decisions](Design-Decisions-and-Notes#single-instance-scheduler)).

## Backend: 4-layer Clean Architecture

Root package: `hackhub.app` (`Codice/app/src/main/java/hackhub/app`).

```mermaid
graph LR
    subgraph Presentation
        C[Controllers]
        V[Validators]
        H[GlobalExceptionHandler]
    end
    subgraph Application
        S[Services + Interfaces]
        DTO[DTOs / Requests]
        IR[IRepositories]
        IU[IUnitOfWork]
        ST[Strategies]
        SC[Scheduler]
        UT[Utils: IJwtService, IPasswordHasher, IPaymentManager]
    end
    subgraph Core
        E[POJO_Entities]
        EN[Enums]
        BU[Builders]
    end
    subgraph Infrastructure
        R[JPA Repositories]
        UW[UnitOfWork]
        CFG[Config: Security, JWT filter, DataSeeder]
        IMPL[JwtService, PasswordHasher, MockPaymentManager]
    end

    Presentation --> Application
    Application --> Core
    Infrastructure -->|implements| Application
    Infrastructure --> Core
```

| Layer | Package | Responsibility |
| :--- | :--- | :--- |
| **Core** | `Core.POJO_Entities`, `Core.Enums`, `Core.Builders` | Domain JPA entities (`User`, `Team`, `Hackathon`, `Partecipazione`, `Sottomissione`, `Valutazione`, `Invito`, `RichiestaSupporto`, `Segnalazione`), the `Ruolo` and `StatoHackathon` enums, `HackathonBuilder`. |
| **Application** | `Application.Services`, `.Services.Interfaces`, `.DTOs`, `.Requests`, `.IRepositories`, `.IUnitOfWork`, `.Strategies`, `.Scheduler`, `.Utils`, `.Exceptions` | Business logic and domain rules. Depends only on abstractions (repository and utility interfaces). |
| **Infrastructure** | `Infrastructure.Repositories`, `.UnitOfWork`, `.Config`, `.Utils` | Technical implementations: Spring Data JPA, Spring Security configuration, JWT filter, BCrypt, mock payment, data seeding. |
| **Presentation** | `Presentation.Controllers`, `.Validators`, `.Handlers` | REST exposure, extracting the user from the token, syntactic request validation, exception → HTTP mapping. |

> Note: the Core entities carry JPA annotations (`@Entity`, `@Table`…). So the Core is not completely framework-independent: this is a common pragmatic choice.

## Design patterns

### Repository + Dependency Inversion
The repository interfaces live in `Application/IRepositories` (`IUserRepository`, `ITeamRepository`, …) and declare only the methods the services need. In `Infrastructure/Repositories` each JPA interface **extends both `JpaRepository<T, String>` and the application interface**:

```java
public interface HackathonRepository
  extends JpaRepository<Hackathon, String>, IHackathonRepository { ... }
```

Spring Data generates the implementation; the services see only the abstraction. Custom queries use JPQL `@Query` (e.g. `findByStatoNotIn`, `findByMentoriId` with `JOIN h.mentori m`).

### Unit of Work with Interface Segregation
`IUnitOfWork` is a single access point to all repositories and **extends five topic-specific sub-interfaces**:

| Interface | Exposed repositories |
| :--- | :--- |
| `IUserUnitOfWork` | `userRepository()` |
| `ITeamUnitOfWork` | `teamRepository()`, `invitoRepository()`, `partecipazioneRepository()` |
| `IHackathonUnitOfWork` | `hackathonRepository()`, `partecipazioneRepository()` |
| `ISubmissionUnitOfWork` | `sottomissioneRepository()`, `valutazioneRepository()`, `partecipazioneRepository()` |
| `ISupportUnitOfWork` | `richiestaSupportoRepository()`, `segnalazioneRepository()` |

The `Infrastructure/UnitOfWork/UnitOfWork` implementation receives the 9 repositories through its constructor. Atomicity is guaranteed by `@Transactional` on the services: all writes of a method happen in the same transaction.

### Service template: `AbstractService`, `EntityFinder`, `AuthorizationChecker`
All services except `UserService` extend `AbstractService`, which provides:
- `findUserOrThrow`, `findHackathonOrThrow`, `findTeamOrThrow`, `findPartecipazioneOrThrow`, `findSottomissioneOrThrow` → delegate to **`EntityFinder`** and throw `EntityNotFoundException` (HTTP 404);
- `validateUserRole`, `validateUserInTeam`, `validateUserIsMentorInHackathon` → delegate to **`AuthorizationChecker`** and throw `UnauthorizedOperationException` (HTTP 403).

### Mappers
`HackathonMapper` and `TeamMapper` (`@Component` in `Application/Services`) convert entities into `HackathonSummaryDTO` and `TeamDTO`. They are injected into the services, so the mapping lives in one place. `TeamMapper` also handles dissolved teams (with no leader).

### Builder
`Core/Builders/HackathonBuilder` builds a `Hackathon` fluently, given the number of required fields:

```java
new HackathonBuilder()
  .setNome(...).setRegolamento(...)
  .setPeriodoIscrizione(inizio, scadenza)
  .setDurata(dataInizio, dataFine)
  .setLuogo(...).setLogoUrl(...).setPremioInDenaro(...)
  .setOrganizzatore(org).setGiudice(giudice).setMentori(mentori)
  .setStato(statoIniziale)
  .build();
```

### Strategy (link validation)
`LinkStrategy` (`isValid(url)`, `getPlatformName()`) has three `@Component` implementations:

| Strategy | Platform | Rule |
| :--- | :--- | :--- |
| `GitHubLinkStrategy` | `"GitHub"` | the URL contains `github.com` |
| `GoogleMeetLinkStrategy` | `"Google Meet"` | the URL contains `meet.google.com` |
| `WebexLinkStrategy` | `"Webex"` | the URL contains `webex.com` |

`LinkStrategyContext` receives **all** strategies from Spring (`List<LinkStrategy>`), and `validate(url, allowedPlatforms)` returns `true` if at least one allowed strategy accepts the URL. Adding a platform only takes a new `@Component`: existing code does not change (Open/Closed).

The strategies share `LinkStrategy.hostMatches(url, domain)`, which parses the URL with `java.net.URI` and accepts only `http(s)` with a host equal to the domain or one of its subdomains.

Usage: submissions → `["GitHub"]`; support calls → `["Google Meet", "Webex"]`.

### Adapters for external services
`Application/Utils` defines `IJwtService`, `IPasswordHasher`, `IPaymentManager`. The implementations (`JwtService`, BCrypt `PasswordHasher`, `MockPaymentManager` which prints to stdout) live in Infrastructure and can be replaced, for example with a real payment gateway.

## Controller structure
All controllers extend `AbstractController`, which offers:
- `getAuthenticatedUser(token)`: strips the `Bearer ` prefix, validates the JWT, loads the user from the DB (otherwise 401);
- `validateRequest(errors)`: if the validator produced errors → 400 `"Errore Validazione: ..."` ("Validation error: ...");
- `validateIds(...)`: checks that IDs are not empty;
- `validateUserRole(...)`: role check at controller level (used by `/teams/cleanup` and `/users/by-role`).

Typical request flow:

```mermaid
sequenceDiagram
    participant FE as Angular
    participant F as JwtAuthFilter
    participant C as Controller
    participant V as Validator
    participant S as Service
    participant U as UnitOfWork/Repo
    FE->>F: HTTP + Authorization: Bearer <jwt>
    F->>F: validates token, sets SecurityContext (ROLE_<ruolo>)
    F->>C: authenticated request
    C->>C: getAuthenticatedUser(token)
    C->>V: validateXxx(request) → List<String> errors
    C->>S: business call (userId)
    S->>U: find / save (@Transactional)
    S-->>C: DTO
    C-->>FE: 200 JSON
```

## Frontend
Angular 17 SPA organized into `core/` (singleton services, guards, interceptors, models), `features/` (lazy modules per area), and `shared/` (reusable components and directives). See [Angular frontend](Angular-Frontend).
