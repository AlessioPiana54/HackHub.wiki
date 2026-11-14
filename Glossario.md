# Glossario

Il dominio è modellato in italiano. Corrispondenza tra i termini del codice e il loro significato:

| Termine nel codice | Inglese | Significato |
| :--- | :--- | :--- |
| `Hackathon` | Hackathon | L'evento |
| `Regolamento` | Rules | Testo delle regole (nel DTO è anche la "descrizione") |
| `Iscrizioni` (`inizioIscrizioni`, `scadenzaIscrizioni`) | Registration window | Periodo in cui i team possono iscriversi |
| `Partecipazione` | Registration / Participation | Iscrizione di un team a un hackathon |
| `Team`, `leaderSquadra`, `membri` | Team, leader, members | Gruppo di partecipanti |
| `Invito` (`mittente`, `destinatario`) | Invitation (sender, recipient) | Invito a entrare in un team |
| `Sottomissione` (`linkProgetto`) | Submission (project link) | Progetto consegnato dal team |
| `Valutazione` (`voto`, `giudizio`) | Evaluation (score, feedback) | Voto 0–10 e commento del giudice |
| `Classifica` (`punteggio`) | Leaderboard (score) | Team ordinati per voto |
| `Vincitore` | Winner | Team proclamato dall'organizzatore |
| `Premio in denaro` | Cash prize | Importo pagato (simulato) al leader del vincitore |
| `RichiestaSupporto` (`richiedente`, `linkCall`, `dataCall`) | Support request | Richiesta di aiuto a un mentore, con call proposta |
| `Segnalazione` | Report | Segnalazione di un mentore su un team, destinata all'organizzatore |
| `Organizzatore` | Organizer | Crea e gestisce l'hackathon |
| `Giudice` | Judge | Valuta le sottomissioni |
| `Mentore` | Mentor | Supporta i team e crea segnalazioni |
| `UTENTE_SENZA_TEAM` | Teamless user | Utente registrato senza team |
| Team sciolto | Dissolved team | Team rimasto senza membri dopo l'uscita dell'ultimo leader: resta nel DB per conservare sottomissioni, classifiche e vincitori |

## Stati dell'hackathon
| Stato | Inglese |
| :--- | :--- |
| `IN_ATTESA` | Pending |
| `IN_ISCRIZIONE` | Registration open |
| `IN_CORSO` | In progress |
| `IN_VALUTAZIONE` | Evaluation |
| `IN_PREMIAZIONE` | Awarding |
| `CONCLUSO` | Concluded |

## Termini tecnici
| Termine | Significato nel progetto |
| :--- | :--- |
| Unit of Work | `IUnitOfWork`: punto di accesso unico ai repository nella stessa transazione |
| Strategy | `LinkStrategy`: validazione dei link per piattaforma |
| Builder | `HackathonBuilder` |
| Seeder | `DataSeeder`: crea gli utenti di test se il DB è vuoto |
| Scheduler | `HackathonScheduler`: aggiorna gli stati ogni minuto |
| PWA | Progressive Web App: app installabile con service worker |
