# Architettura

## Vista d'insieme

```mermaid
graph TD
    B((Browser / PWA)) -->|HTTP| N[Nginx<br/>SPA Angular statica]
    N -->|/api/* proxy_pass verso BACKEND_URL| S[Spring Boot :8080<br/>REST API]
    S -->|JDBC / HikariCP| P[(PostgreSQL 15<br/>db: hackhub)]
    S -.->|cron ogni minuto| SCH[HackathonScheduler]
```

- Il browser parla **solo con Nginx**: serve i file statici di Angular (fallback SPA su `index.html`) e inoltra `/api/*` al backend. Così frontend e API hanno la stessa origine e in produzione non serve il CORS.
- Il backend è **stateless** (JWT). Lo scheduler degli stati gira dentro il backend, che è previsto a replica singola (vedi [Scelte di progetto](Scelte-di-Progetto-e-Note#scheduler-a-istanza-singola)).

## Backend: Clean Architecture a 4 livelli

Package radice: `hackhub.app` (`Codice/app/src/main/java/hackhub/app`).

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
    Infrastructure -->|implementa| Application
    Infrastructure --> Core
```

| Livello | Package | Responsabilità |
| :--- | :--- | :--- |
| **Core** | `Core.POJO_Entities`, `Core.Enums`, `Core.Builders` | Entità JPA del dominio (`User`, `Team`, `Hackathon`, `Partecipazione`, `Sottomissione`, `Valutazione`, `Invito`, `RichiestaSupporto`, `Segnalazione`), enum `Ruolo` e `StatoHackathon`, `HackathonBuilder`. |
| **Application** | `Application.Services`, `.Services.Interfaces`, `.DTOs`, `.Requests`, `.IRepositories`, `.IUnitOfWork`, `.Strategies`, `.Scheduler`, `.Utils`, `.Exceptions` | Logica di business e regole di dominio. Dipende solo da astrazioni (interfacce di repository e utility). |
| **Infrastructure** | `Infrastructure.Repositories`, `.UnitOfWork`, `.Config`, `.Utils` | Implementazioni tecniche: Spring Data JPA, configurazione di Spring Security, filtro JWT, BCrypt, pagamento mock, seed dei dati. |
| **Presentation** | `Presentation.Controllers`, `.Validators`, `.Handlers` | Esposizione REST, estrazione dell'utente dal token, validazione sintattica delle richieste, mappatura eccezioni → HTTP. |

> Nota: le entità del Core sono annotate JPA (`@Entity`, `@Table`…). Il Core quindi non è del tutto indipendente dal framework: è una scelta pragmatica comune.

## Pattern di progettazione

### Repository + Dependency Inversion
Le interfacce dei repository stanno in `Application/IRepositories` (`IUserRepository`, `ITeamRepository`, …) e dichiarano solo i metodi che servono ai servizi. In `Infrastructure/Repositories` ogni interfaccia JPA **estende sia `JpaRepository<T, String>` sia l'interfaccia applicativa**:

```java
public interface HackathonRepository
  extends JpaRepository<Hackathon, String>, IHackathonRepository { ... }
```

Spring Data genera l'implementazione, i servizi vedono solo l'astrazione. Le query personalizzate usano `@Query` JPQL (es. `findByStatoNotIn`, `findByMentoriId` con `JOIN h.mentori m`).

### Unit of Work con Interface Segregation
`IUnitOfWork` è un punto di accesso unico a tutti i repository e **estende cinque sotto-interfacce tematiche**:

| Interfaccia | Repository esposti |
| :--- | :--- |
| `IUserUnitOfWork` | `userRepository()` |
| `ITeamUnitOfWork` | `teamRepository()`, `invitoRepository()`, `partecipazioneRepository()` |
| `IHackathonUnitOfWork` | `hackathonRepository()`, `partecipazioneRepository()` |
| `ISubmissionUnitOfWork` | `sottomissioneRepository()`, `valutazioneRepository()`, `partecipazioneRepository()` |
| `ISupportUnitOfWork` | `richiestaSupportoRepository()`, `segnalazioneRepository()` |

L'implementazione `Infrastructure/UnitOfWork/UnitOfWork` riceve i 9 repository per costruttore. L'atomicità delle operazioni è garantita da `@Transactional` sui servizi: tutte le scritture di un metodo avvengono nella stessa transazione.

### Template di servizio: `AbstractService`, `EntityFinder`, `AuthorizationChecker`
Tutti i servizi tranne `UserService` estendono `AbstractService`, che fornisce:
- `findUserOrThrow`, `findHackathonOrThrow`, `findTeamOrThrow`, `findPartecipazioneOrThrow`, `findSottomissioneOrThrow` → delegano a **`EntityFinder`** e lanciano `EntityNotFoundException` (HTTP 404);
- `validateUserRole`, `validateUserInTeam`, `validateUserIsMentorInHackathon` → delegano ad **`AuthorizationChecker`** e lanciano `UnauthorizedOperationException` (HTTP 403).

### Mapper
`HackathonMapper` e `TeamMapper` (`@Component` in `Application/Services`) convertono le entità in `HackathonSummaryDTO` e `TeamDTO`. Sono iniettati nei servizi, così la mappatura sta in un solo punto. `TeamMapper` gestisce anche i team sciolti (senza leader).

### Builder
`Core/Builders/HackathonBuilder` costruisce `Hackathon` in modo fluente, data la quantità di campi obbligatori:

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

### Strategy (validazione dei link)
`LinkStrategy` (`isValid(url)`, `getPlatformName()`) ha tre implementazioni `@Component`:

| Strategia | Piattaforma | Regola |
| :--- | :--- | :--- |
| `GitHubLinkStrategy` | `"GitHub"` | l'URL contiene `github.com` |
| `GoogleMeetLinkStrategy` | `"Google Meet"` | l'URL contiene `meet.google.com` |
| `WebexLinkStrategy` | `"Webex"` | l'URL contiene `webex.com` |

`LinkStrategyContext` riceve da Spring **tutte** le strategie (`List<LinkStrategy>`) e `validate(url, allowedPlatforms)` restituisce `true` se almeno una strategia consentita accetta l'URL. Per aggiungere una piattaforma basta un nuovo `@Component`: il codice esistente non cambia (Open/Closed).

Le strategie condividono `LinkStrategy.hostMatches(url, dominio)`, che analizza l'URL con `java.net.URI` e accetta solo `http(s)` con host uguale al dominio o a un suo sottodominio.

Uso: sottomissioni → `["GitHub"]`; call di supporto → `["Google Meet", "Webex"]`.

### Adapter per i servizi esterni
`Application/Utils` definisce `IJwtService`, `IPasswordHasher`, `IPaymentManager`. Le implementazioni (`JwtService`, `PasswordHasher` BCrypt, `MockPaymentManager` che stampa su stdout) stanno in Infrastructure e sono sostituibili, per esempio con un vero gateway di pagamento.

## Struttura dei controller
Tutti i controller estendono `AbstractController`, che offre:
- `getAuthenticatedUser(token)`: toglie il prefisso `Bearer `, valida il JWT, carica l'utente dal DB (altrimenti 401);
- `validateRequest(errors)`: se il validator ha prodotto errori → 400 `"Errore Validazione: ..."`;
- `validateIds(...)`: controlla che gli ID non siano vuoti;
- `validateUserRole(...)`: controllo di ruolo a livello di controller (usato da `/teams/cleanup` e `/users/by-role`).

Flusso tipico di una richiesta:

```mermaid
sequenceDiagram
    participant FE as Angular
    participant F as JwtAuthFilter
    participant C as Controller
    participant V as Validator
    participant S as Service
    participant U as UnitOfWork/Repo
    FE->>F: HTTP + Authorization: Bearer <jwt>
    F->>F: valida token, imposta SecurityContext (ROLE_<ruolo>)
    F->>C: richiesta autenticata
    C->>C: getAuthenticatedUser(token)
    C->>V: validateXxx(request) → List<String> errori
    C->>S: chiamata di business (userId)
    S->>U: find / save (@Transactional)
    S-->>C: DTO
    C-->>FE: 200 JSON
```

## Frontend
SPA Angular 17 organizzata in `core/` (servizi singleton, guard, interceptor, modelli), `features/` (moduli lazy per area) e `shared/` (componenti e direttive riusabili). Vedi [Frontend Angular](Frontend-Angular).
