# Modello di dominio e database

Tutte le entità usano un **ID UUID come stringa** (`@GeneratedValue(strategy = GenerationType.UUID)`, colonna `VARCHAR(36)`).

## Diagramma ER

```mermaid
erDiagram
    USERS ||--o| TEAMS : "guida (leader_id)"
    USERS }o--o{ TEAMS : "team_membri"
    USERS ||--o{ HACKATHONS : "organizza"
    USERS ||--o{ HACKATHONS : "giudica"
    USERS }o--o{ HACKATHONS : "hackathon_mentori"
    TEAMS ||--o{ PARTECIPAZIONI : "si iscrive"
    HACKATHONS ||--o{ PARTECIPAZIONI : "riceve"
    TEAMS |o--o{ HACKATHONS : "vincitore_id"
    PARTECIPAZIONI ||--o| SOTTOMISSIONI : "consegna (max 1)"
    USERS ||--o{ SOTTOMISSIONI : "mittente"
    SOTTOMISSIONI ||--o| VALUTAZIONI : "valutata (max 1)"
    USERS ||--o{ VALUTAZIONI : "giudice"
    TEAMS ||--o{ INVITI : "per"
    USERS ||--o{ INVITI : "destinatario / mittente"
    PARTECIPAZIONI ||--o{ RICHIESTE_SUPPORTO : "apre"
    USERS ||--o{ RICHIESTE_SUPPORTO : "richiedente"
    PARTECIPAZIONI ||--o{ SEGNALAZIONI : "riguarda"
    USERS ||--o{ SEGNALAZIONI : "mentore"
```

`Partecipazione` è l'entità centrale: sottomissioni, richieste di supporto e segnalazioni non puntano direttamente a team e hackathon, ma alla **partecipazione** (coppia team–hackathon). Le entità espongono comunque `getTeam()` e `getHackathon()` derivati.

## Entità

### `User` → tabella `users`
| Campo | Tipo | Vincoli |
| :--- | :--- | :--- |
| `id` | String (UUID) | PK |
| `nome`, `cognome` | String | NOT NULL |
| `email` | String | NOT NULL, UNIQUE, indice `idx_users_email` |
| `password` | String | NOT NULL, hash BCrypt |
| `ruolo` | `Ruolo` (STRING) | vedi [Ruoli](Ruoli-e-Permessi) |

### `Team` → `teams` (+ join table `team_membri`)
| Campo | Tipo | Note |
| :--- | :--- | :--- |
| `id` | UUID | PK |
| `nomeTeam` | String | NOT NULL. L'unicità è controllata nel servizio (`existsByNomeTeam`), non c'è un vincolo nel DB |
| `leaderSquadra` | `@OneToOne User` | `leader_id` UNIQUE (un utente guida al massimo un team); `null` per un team sciolto |
| `membri` | `@ManyToMany List<User>` | tabella `team_membri(team_id, user_id)`; **il leader è anche nella lista membri** |
| `dataCreazione` | LocalDateTime | impostata nel costruttore |

### `Hackathon` → `hackathons` (+ `hackathon_mentori`)
| Campo | Tipo | Note |
| :--- | :--- | :--- |
| `nome` | String | NOT NULL |
| `regolamento` | TEXT | NOT NULL (usato anche come "descrizione" nel DTO) |
| `inizioIscrizioni`, `scadenzaIscrizioni` | LocalDateTime | NOT NULL |
| `dataInizio`, `dataFine` | LocalDateTime | NOT NULL |
| `luogo` | String | NOT NULL |
| `logoUrl` | String | opzionale |
| `premioInDenaro` | `NUMERIC(10,2)` | NOT NULL, `CHECK >= 0` (in Flyway) |
| `dataCreazione` | LocalDateTime | NOT NULL, impostata da `@PrePersist` al primo salvataggio |
| `stato` | `StatoHackathon` | indice `idx_hackathons_stato` |
| `organizzatore`, `giudice` | `@ManyToOne User` | `organizzatore_id` indicizzato |
| `vincitore` | `@ManyToOne Team` | valorizzato alla proclamazione |
| `mentori` | `@ManyToMany List<User>` | tabella `hackathon_mentori` |
| `version` | Long `@Version` | **optimistic locking**: evita che scheduler e utenti si sovrascrivano gli aggiornamenti |

### `Partecipazione` → `partecipazioni`
`team` (NOT NULL), `hackathon` (NOT NULL), `dataIscrizione`. Vincolo **UNIQUE(team_id, hackathon_id)**: un team si iscrive una sola volta per hackathon.

### `Sottomissione` → `sottomissioni`
`partecipazione` (NOT NULL, **UNIQUE** → una consegna per team per hackathon), `mittente` (User), `linkProgetto` (NOT NULL), `descrizione` (TEXT), `dataSottomissione`.

### `Valutazione` → `valutazioni`
`sottomissione` (`@OneToOne`, UNIQUE), `giudice`, `giudizio` (TEXT NOT NULL), `voto` `NUMERIC(4,2) CHECK (voto >= 0 AND voto <= 10)`.

### `Invito` → `inviti`
`team`, `destinatario`, `mittente`, `dataInvito`. **UNIQUE(team_id, destinatario_id)**: non si può invitare due volte la stessa persona nello stesso team finché l'invito esiste (il servizio lo segnala con un 400). Accettazione, rifiuto e ritiro cancellano l'invito.

### `RichiestaSupporto` → `richieste_supporto`
`partecipazione`, `richiedente`, `descrizione`, `dataRichiesta`, `linkCall` e `dataCall` (null finché un mentore non propone la call).

### `Segnalazione` → `segnalazioni`
`partecipazione`, `mentore` (autore), `descrizione`, `dataSegnalazione`.

## Enum

```java
enum Ruolo { ORGANIZZATORE, GIUDICE, MENTORE, UTENTE_SENZA_TEAM, MEMBRO_TEAM, LEADER_TEAM }
enum StatoHackathon { IN_ATTESA, IN_ISCRIZIONE, IN_CORSO, IN_VALUTAZIONE, IN_PREMIAZIONE, CONCLUSO }
```

## Gestione dello schema

| Profilo | Meccanismo | Proprietà |
| :--- | :--- | :--- |
| `dev` (default) | Hibernate genera e aggiorna lo schema | `spring.jpa.hibernate.ddl-auto=update`, `spring.flyway.enabled=false` |
| `prod` | **Flyway** applica `db/migration/V1__initial_schema.sql`, Hibernate valida soltanto | `ddl-auto=validate`, `spring.flyway.enabled=true`, `baseline-on-migrate=true` |

Con Spring Boot 4 l'autoconfigurazione di Flyway è nel modulo `spring-boot-flyway`, incluso con `spring-boot-starter-flyway` (più `flyway-database-postgresql` per il dialetto).

Lo script `V1__initial_schema.sql` crea tutte le tabelle con PK, FK, vincoli UNIQUE/CHECK e indici equivalenti alle annotazioni JPA. Le modifiche future vanno aggiunte come nuovi file `V2__...sql`, `V3__...sql`: non si modifica mai `V1`.

### Indici
`idx_users_email`, `idx_teams_leader`, `idx_hackathons_stato`, `idx_hackathons_organizzatore`, `idx_partecipazioni_hackathon`, `idx_partecipazioni_team`, `idx_sottomissioni_mittente`, `idx_valutazioni_giudice`, `idx_inviti_destinatario`, `idx_inviti_team`.

## Repository e query principali

| Repository | Metodi rilevanti |
| :--- | :--- |
| `IHackathonRepository` | `findByStatoNotIn` (scheduler), `findByIdString`, `findByGiudiceId`, `findByMentoriId`, `findByOrganizzatoreId` |
| `ITeamRepository` | `existsByNomeTeam`, `existsByLeaderId`, `deleteByLeaderId`, `findByMembriId`, `findByIdString`, `deleteById` |
| `IPartecipazioneRepository` | `findByTeamId`, `findByHackathonId`, `findByTeamIdAndHackathonId` |
| `ISottomissioneRepository` | `findByPartecipazioneHackathonId`, `findByPartecipazione_Team_Membri_Id`, `existsByPartecipazione_Hackathon_IdAndPartecipazione_Team_Id` |
| `IValutazioneRepository` | `existsBySottomissioneId`, `findAllBySottomissione_Partecipazione_Hackathon_Id` (caricamento in blocco per la classifica) |
| `IInvitoRepository` | `findByDestinatario`, `findByMittente` (inviti ricevuti/inviati), `findByTeam` (duplicati, pulizia allo scioglimento) |
| `IRichiestaSupportoRepository` | `findByPartecipazioneHackathonId`, `findByPartecipazioneHackathonIdAndPartecipazioneTeamId` |
| `ISegnalazioneRepository` | `findByPartecipazioneHackathonId` |
| `IUserRepository` | `findByEmail`, `findByRuolo`, `findAllById` |
