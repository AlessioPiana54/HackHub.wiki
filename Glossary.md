# Glossary

The domain is modeled in Italian. Mapping between the terms used in the code and their meaning:

| Term in the code | English | Meaning |
| :--- | :--- | :--- |
| `Hackathon` | Hackathon | The event |
| `Regolamento` | Rules | Text of the rules (in the DTO it is also the "description") |
| `Iscrizioni` (`inizioIscrizioni`, `scadenzaIscrizioni`) | Registration window | Period during which teams can register |
| `Partecipazione` | Registration / Participation | A team's registration for a hackathon |
| `Team`, `leaderSquadra`, `membri` | Team, leader, members | Group of participants |
| `Invito` (`mittente`, `destinatario`) | Invitation (sender, recipient) | Invitation to join a team |
| `Sottomissione` (`linkProgetto`) | Submission (project link) | Project submitted by the team |
| `Valutazione` (`voto`, `giudizio`) | Evaluation (score, feedback) | The judge's 0–10 score and comment |
| `Classifica` (`punteggio`) | Leaderboard (score) | Teams sorted by score |
| `Vincitore` | Winner | Team announced by the organizer |
| `Premio in denaro` | Cash prize | Amount paid (simulated) to the winner's leader |
| `RichiestaSupporto` (`richiedente`, `linkCall`, `dataCall`) | Support request | Request for help from a mentor, with a proposed call |
| `Segnalazione` | Report | A mentor's report about a team, addressed to the organizer |
| `Organizzatore` | Organizer | Creates and manages the hackathon |
| `Giudice` | Judge | Evaluates submissions |
| `Mentore` | Mentor | Supports teams and creates reports |
| `UTENTE_SENZA_TEAM` | Teamless user | Registered user without a team |
| Team sciolto | Dissolved team | Team left with no members after the last leader leaves: it stays in the DB to preserve submissions, leaderboards, and winners |

## Hackathon states
| State | English |
| :--- | :--- |
| `IN_ATTESA` | Pending |
| `IN_ISCRIZIONE` | Registration open |
| `IN_CORSO` | In progress |
| `IN_VALUTAZIONE` | Evaluation |
| `IN_PREMIAZIONE` | Awarding |
| `CONCLUSO` | Concluded |

## Technical terms
| Term | Meaning in the project |
| :--- | :--- |
| Unit of Work | `IUnitOfWork`: single access point to the repositories within the same transaction |
| Strategy | `LinkStrategy`: link validation per platform |
| Builder | `HackathonBuilder` |
| Seeder | `DataSeeder`: creates the test users if the DB is empty |
| Scheduler | `HackathonScheduler`: updates states every minute |
| PWA | Progressive Web App: installable app with a service worker |
