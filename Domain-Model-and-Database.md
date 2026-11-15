# Domain model and database

All entities use a **UUID string ID** (`@GeneratedValue(strategy = GenerationType.UUID)`, `VARCHAR(36)` column).

## ER diagram

```mermaid
erDiagram
    USERS ||--o| TEAMS : "leads (leader_id)"
    USERS }o--o{ TEAMS : "team_membri"
    USERS ||--o{ HACKATHONS : "organizes"
    USERS ||--o{ HACKATHONS : "judges"
    USERS }o--o{ HACKATHONS : "hackathon_mentori"
    TEAMS ||--o{ PARTECIPAZIONI : "registers"
    HACKATHONS ||--o{ PARTECIPAZIONI : "receives"
    TEAMS |o--o{ HACKATHONS : "vincitore_id"
    PARTECIPAZIONI ||--o| SOTTOMISSIONI : "submits (max 1)"
    USERS ||--o{ SOTTOMISSIONI : "sender"
    SOTTOMISSIONI ||--o| VALUTAZIONI : "evaluated (max 1)"
    USERS ||--o{ VALUTAZIONI : "judge"
    TEAMS ||--o{ INVITI : "for"
    USERS ||--o{ INVITI : "recipient / sender"
    PARTECIPAZIONI ||--o{ RICHIESTE_SUPPORTO : "opens"
    USERS ||--o{ RICHIESTE_SUPPORTO : "requester"
    PARTECIPAZIONI ||--o{ SEGNALAZIONI : "concerns"
    USERS ||--o{ SEGNALAZIONI : "mentor"
```

`Partecipazione` (participation) is the central entity: submissions, support requests, and reports do not point directly to the team and hackathon, but to the **participation** (the team–hackathon pair). The entities still expose derived `getTeam()` and `getHackathon()` methods.

## Entities

### `User` → table `users`
| Field | Type | Constraints |
| :--- | :--- | :--- |
| `id` | String (UUID) | PK |
| `nome`, `cognome` (first/last name) | String | NOT NULL |
| `email` | String | NOT NULL, UNIQUE, index `idx_users_email` |
| `password` | String | NOT NULL, BCrypt hash |
| `ruolo` (role) | `Ruolo` (STRING) | see [Roles](Roles-and-Permissions) |

### `Team` → `teams` (+ join table `team_membri`)
| Field | Type | Notes |
| :--- | :--- | :--- |
| `id` | UUID | PK |
| `nomeTeam` | String | NOT NULL. Uniqueness is checked in the service (`existsByNomeTeam`); there is no DB constraint |
| `leaderSquadra` | `@OneToOne User` | `leader_id` UNIQUE (a user leads at most one team); `null` for a dissolved team |
| `membri` | `@ManyToMany List<User>` | table `team_membri(team_id, user_id)`; **the leader is also in the members list** |
| `dataCreazione` | LocalDateTime | set in the constructor |

### `Hackathon` → `hackathons` (+ `hackathon_mentori`)
| Field | Type | Notes |
| :--- | :--- | :--- |
| `nome` | String | NOT NULL |
| `regolamento` | TEXT | NOT NULL (also used as "description" in the DTO) |
| `inizioIscrizioni`, `scadenzaIscrizioni` | LocalDateTime | NOT NULL |
| `dataInizio`, `dataFine` | LocalDateTime | NOT NULL |
| `luogo` (location) | String | NOT NULL |
| `logoUrl` | String | optional |
| `premioInDenaro` | `NUMERIC(10,2)` | NOT NULL, `CHECK >= 0` (in Flyway) |
| `dataCreazione` | LocalDateTime | NOT NULL, set by `@PrePersist` on first save |
| `stato` | `StatoHackathon` | index `idx_hackathons_stato` |
| `organizzatore`, `giudice` | `@ManyToOne User` | `organizzatore_id` indexed |
| `vincitore` | `@ManyToOne Team` | set when the winner is announced |
| `mentori` | `@ManyToMany List<User>` | table `hackathon_mentori` |
| `version` | Long `@Version` | **optimistic locking**: prevents the scheduler and users from overwriting each other's updates |

### `Partecipazione` → `partecipazioni`
`team` (NOT NULL), `hackathon` (NOT NULL), `dataIscrizione`. Constraint **UNIQUE(team_id, hackathon_id)**: a team registers only once per hackathon.

### `Sottomissione` → `sottomissioni`
`partecipazione` (NOT NULL, **UNIQUE** → one submission per team per hackathon), `mittente` (User), `linkProgetto` (NOT NULL), `descrizione` (TEXT), `dataSottomissione`.

### `Valutazione` → `valutazioni`
`sottomissione` (`@OneToOne`, UNIQUE), `giudice`, `giudizio` (TEXT NOT NULL), `voto` `NUMERIC(4,2) CHECK (voto >= 0 AND voto <= 10)`.

### `Invito` → `inviti`
`team`, `destinatario`, `mittente`, `dataInvito`. **UNIQUE(team_id, destinatario_id)**: the same person cannot be invited twice to the same team while the invitation exists (the service reports it with a 400). Accepting, declining, and withdrawing delete the invitation.

### `RichiestaSupporto` → `richieste_supporto`
`partecipazione`, `richiedente`, `descrizione`, `dataRichiesta`, `linkCall` and `dataCall` (null until a mentor proposes the call).

### `Segnalazione` → `segnalazioni`
`partecipazione`, `mentore` (author), `descrizione`, `dataSegnalazione`.

## Enums

```java
enum Ruolo { ORGANIZZATORE, GIUDICE, MENTORE, UTENTE_SENZA_TEAM, MEMBRO_TEAM, LEADER_TEAM }
enum StatoHackathon { IN_ATTESA, IN_ISCRIZIONE, IN_CORSO, IN_VALUTAZIONE, IN_PREMIAZIONE, CONCLUSO }
```

## Schema management

| Profile | Mechanism | Properties |
| :--- | :--- | :--- |
| `dev` (default) | Hibernate generates and updates the schema | `spring.jpa.hibernate.ddl-auto=update`, `spring.flyway.enabled=false` |
| `prod` | **Flyway** applies `db/migration/V1__initial_schema.sql`, Hibernate only validates | `ddl-auto=validate`, `spring.flyway.enabled=true`, `baseline-on-migrate=true` |

With Spring Boot 4, Flyway auto-configuration lives in the `spring-boot-flyway` module, included via `spring-boot-starter-flyway` (plus `flyway-database-postgresql` for the dialect).

The `V1__initial_schema.sql` script creates all tables with PKs, FKs, UNIQUE/CHECK constraints, and indexes equivalent to the JPA annotations. Future changes must be added as new `V2__...sql`, `V3__...sql` files: `V1` is never modified.

### Indexes
`idx_users_email`, `idx_teams_leader`, `idx_hackathons_stato`, `idx_hackathons_organizzatore`, `idx_partecipazioni_hackathon`, `idx_partecipazioni_team`, `idx_sottomissioni_mittente`, `idx_valutazioni_giudice`, `idx_inviti_destinatario`, `idx_inviti_team`.

## Repositories and main queries

| Repository | Relevant methods |
| :--- | :--- |
| `IHackathonRepository` | `findByStatoNotIn` (scheduler), `findByIdString`, `findByGiudiceId`, `findByMentoriId`, `findByOrganizzatoreId` |
| `ITeamRepository` | `existsByNomeTeam`, `existsByLeaderId`, `deleteByLeaderId`, `findByMembriId`, `findByIdString`, `deleteById` |
| `IPartecipazioneRepository` | `findByTeamId`, `findByHackathonId`, `findByTeamIdAndHackathonId` |
| `ISottomissioneRepository` | `findByPartecipazioneHackathonId`, `findByPartecipazione_Team_Membri_Id`, `existsByPartecipazione_Hackathon_IdAndPartecipazione_Team_Id` |
| `IValutazioneRepository` | `existsBySottomissioneId`, `findAllBySottomissione_Partecipazione_Hackathon_Id` (bulk loading for the leaderboard) |
| `IInvitoRepository` | `findByDestinatario`, `findByMittente` (received/sent invitations), `findByTeam` (duplicates, cleanup on dissolution) |
| `IRichiestaSupportoRepository` | `findByPartecipazioneHackathonId`, `findByPartecipazioneHackathonIdAndPartecipazioneTeamId` |
| `ISegnalazioneRepository` | `findByPartecipazioneHackathonId` |
| `IUserRepository` | `findByEmail`, `findByRuolo`, `findAllById` |
