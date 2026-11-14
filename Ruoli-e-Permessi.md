# Ruoli e permessi

Ogni utente ha **un solo ruolo** (`User.ruolo`, enum `Ruolo`).

| Ruolo | Come si ottiene | Descrizione |
| :--- | :--- | :--- |
| `ORGANIZZATORE` | seeding / DB | Crea hackathon, segue team, progetti e segnalazioni, proclama il vincitore |
| `GIUDICE` | seeding / DB | Valuta le sottomissioni degli hackathon in cui è designato e chiude la fase di valutazione |
| `MENTORE` | seeding / DB | Gestisce le richieste di supporto e crea segnalazioni negli hackathon a cui è assegnato |
| `UTENTE_SENZA_TEAM` | registrazione | Può creare un team o accettare inviti |
| `LEADER_TEAM` | creazione del team / ricezione della leadership | Gestisce il team e lo iscrive agli hackathon |
| `MEMBRO_TEAM` | accettazione di un invito / cessione della leadership | Partecipa con il team |

## Transizioni automatiche dei ruoli "partecipante"

```mermaid
stateDiagram-v2
    [*] --> UTENTE_SENZA_TEAM : register
    UTENTE_SENZA_TEAM --> LEADER_TEAM : creaTeam
    UTENTE_SENZA_TEAM --> MEMBRO_TEAM : accetta invito
    LEADER_TEAM --> MEMBRO_TEAM : trasferisce la leadership
    MEMBRO_TEAM --> LEADER_TEAM : riceve la leadership
    MEMBRO_TEAM --> UTENTE_SENZA_TEAM : abbandona il team
    LEADER_TEAM --> UTENTE_SENZA_TEAM : abbandona (solo se unico membro)
```

Dato che il ruolo è uno solo, un partecipante appartiene a **un solo team per volta**.

Il ruolo usato per i controlli è sempre quello salvato nel **database**. Il JWT contiene anche il claim `ruolo` del momento del login, ma il frontend rilegge il profilo da `/api/users/me` a ogni avvio e lo aggiorna in locale dopo ogni azione che cambia ruolo.

## Matrice dei permessi

Legenda: ✅ consentito · ❌ negato · 🔸 condizionato (vedi note)

| Azione | Endpoint | ORG | GIU | MEN | LEADER | MEMBRO | SENZA_TEAM |
| :--- | :--- | :-: | :-: | :-: | :-: | :-: | :-: |
| Creare un hackathon | `POST /hackathons` | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Elenco giudici/mentori | `GET /users/by-role/{GIUDICE\|MENTORE}` | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Elenco / dettaglio hackathon | `GET /hackathons[/{id}]` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| I propri hackathon | `GET /hackathons/{organizer\|judge\|mentor}/my`, `/my` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Chiudere la fase di valutazione | `PATCH /hackathons/{id}/status` | ❌ | 🔸¹ | ❌ | ❌ | ❌ | ❌ |
| Vedere la classifica | `GET /hackathons/{id}/classifica` | 🔸² | 🔸² | 🔸³ | 🔸³ | 🔸³ | 🔸³ |
| Proclamare il vincitore | `POST /hackathons/{id}/winner` | 🔸⁴ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Iscrivere il team | `POST /hackathons/{id}/join` | ❌ | ❌ | ❌ | 🔸⁵ | ❌ | ❌ |
| Creare un team | `POST /teams` | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ |
| Rinominare il team | `PUT /teams/{id}` | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ |
| Trasferire la leadership | `PATCH /teams/{id}/leader/{uid}` | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ |
| Abbandonare il team | `DELETE /teams/{id}/members/me` | ❌ | ❌ | ❌ | 🔸⁶ | ✅ | ❌ |
| Pulizia dei team orfani | `POST /teams/cleanup` | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Invitare nel team | `POST /invitations` | ❌ | ❌ | ❌ | ✅ | ✅ | ❌ |
| Ritirare un invito | `DELETE /invitations/{id}` | ❌ | ❌ | ❌ | ✅⁷ | 🔸⁷ | ❌ |
| Accettare / rifiutare un invito | `PATCH /invitations/{id}` | ❌ | ❌ | ❌ | ❌ | ❌ | 🔸⁸ |
| Consegnare / modificare il progetto | `POST/PATCH /submissions` | ❌ | ❌ | ❌ | ✅ | ✅ | ❌ |
| Vedere tutte le sottomissioni | `GET /submissions/hackathon/{id}` | 🔸⁹ | 🔸⁹ | 🔸⁹ | ❌ | ❌ | ❌ |
| Valutare una sottomissione | `PATCH /submissions/{id}/evaluation` | ❌ | 🔸¹ | ❌ | ❌ | ❌ | ❌ |
| Aprire una richiesta di supporto | `POST /support-requests` | ❌ | ❌ | ❌ | ✅ | ✅ | ❌ |
| Vedere le richieste di supporto | `GET /support-requests` | ❌ | ❌ | 🔸⁹ | ❌ | ❌ | ❌ |
| Proporre una call | `PATCH /support-requests/{id}/call` | ❌ | ❌ | 🔸⁹ | ❌ | ❌ | ❌ |
| Vedere le call proposte | `GET /support-requests/proposte-call` | ❌ | ❌ | ❌ | ✅ | ✅ | ❌ |
| Creare una segnalazione | `POST /segnalazioni` | ❌ | ❌ | 🔸⁹ | ❌ | ❌ | ❌ |
| Leggere le segnalazioni | `GET /segnalazioni` | 🔸¹⁰ | 🔸¹¹ | 🔸⁹ | 🔸¹¹ | 🔸¹¹ | 🔸¹¹ |

**Note**
1. Solo il giudice **designato** per quell'hackathon e solo in `IN_VALUTAZIONE`.
2. In `IN_PREMIAZIONE` solo l'organizzatore o il giudice di quell'hackathon; in `CONCLUSO` tutti.
3. Solo quando l'hackathon è `CONCLUSO`.
4. Solo l'organizzatore di quell'hackathon, in `IN_PREMIAZIONE`; il team scelto deve aver consegnato.
5. Solo il leader del team indicato, con l'hackathon in `IN_ISCRIZIONE`.
6. Il leader può uscire solo se è l'unico membro e il team non è in un hackathon attivo: il team viene eliminato o, se ha uno storico, sciolto.
7. Il leader può ritirare qualsiasi invito del suo team; un membro solo quelli che ha inviato lui.
8. Solo il destinatario dell'invito. L'accettazione fallisce se il team partecipa a un hackathon `IN_CORSO`, `IN_VALUTAZIONE` o `IN_PREMIAZIONE`.
9. Solo lo staff di **quell'**hackathon: organizzatore, giudice, mentori assegnati (per supporto e segnalazioni solo i mentori).
10. L'organizzatore di quell'hackathon vede tutte le segnalazioni.
11. Gli altri utenti vedono solo le segnalazioni sui team di cui fanno parte.

I controlli sono nei **servizi**, che confrontano ID e ruolo letti dal DB; Spring Security richiede solo l'autenticazione. I pochi controlli di ruolo nei controller (`/teams/cleanup`, `/users/by-role`) usano `AbstractController.validateUserRole`.

## Ruoli nel frontend
- **`roleGuard`** protegge le rotte per ruolo: creazione e dashboard dell'organizzatore, dashboard di giudice e mentore, viste del partecipante, creazione e gestione del team. Chi non ha il ruolo viene portato su `/unauthorized`.
- **`*appHasRole`** mostra o nasconde voci di menu e pulsanti.

Entrambi servono alla navigazione; la sicurezza vera è nel backend. Vedi [Frontend Angular](Frontend-Angular).
