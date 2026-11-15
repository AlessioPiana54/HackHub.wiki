# Roles and permissions

Each user has **exactly one role** (`User.ruolo`, enum `Ruolo`).

| Role | How it is obtained | Description |
| :--- | :--- | :--- |
| `ORGANIZZATORE` (organizer) | seeding / DB | Creates hackathons, follows teams, projects, and reports, announces the winner |
| `GIUDICE` (judge) | seeding / DB | Evaluates the submissions of the hackathons they are appointed to and closes the evaluation phase |
| `MENTORE` (mentor) | seeding / DB | Handles support requests and creates reports in the hackathons they are assigned to |
| `UTENTE_SENZA_TEAM` (teamless user) | registration | Can create a team or accept invitations |
| `LEADER_TEAM` (team leader) | creating a team / receiving leadership | Manages the team and registers it for hackathons |
| `MEMBRO_TEAM` (team member) | accepting an invitation / handing over leadership | Takes part with the team |

## Automatic transitions of the "participant" roles

```mermaid
stateDiagram-v2
    [*] --> UTENTE_SENZA_TEAM : register
    UTENTE_SENZA_TEAM --> LEADER_TEAM : creaTeam
    UTENTE_SENZA_TEAM --> MEMBRO_TEAM : accepts invitation
    LEADER_TEAM --> MEMBRO_TEAM : transfers leadership
    MEMBRO_TEAM --> LEADER_TEAM : receives leadership
    MEMBRO_TEAM --> UTENTE_SENZA_TEAM : leaves the team
    LEADER_TEAM --> UTENTE_SENZA_TEAM : leaves (only if sole member)
```

Since there is only one role, a participant belongs to **only one team at a time**.

The role used for checks is always the one stored in the **database**. The JWT also contains the `ruolo` claim from login time, but the frontend reloads the profile from `/api/users/me` on every startup and updates it locally after every action that changes the role.

## Permission matrix

Legend: ✅ allowed · ❌ denied · 🔸 conditional (see notes)

| Action | Endpoint | ORG | JUD | MEN | LEADER | MEMBER | TEAMLESS |
| :--- | :--- | :-: | :-: | :-: | :-: | :-: | :-: |
| Create a hackathon | `POST /hackathons` | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| List judges/mentors | `GET /users/by-role/{GIUDICE\|MENTORE}` | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Hackathon list / detail | `GET /hackathons[/{id}]` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| One's own hackathons | `GET /hackathons/{organizer\|judge\|mentor}/my`, `/my` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Close the evaluation phase | `PATCH /hackathons/{id}/status` | ❌ | 🔸¹ | ❌ | ❌ | ❌ | ❌ |
| View the leaderboard | `GET /hackathons/{id}/classifica` | 🔸² | 🔸² | 🔸³ | 🔸³ | 🔸³ | 🔸³ |
| Announce the winner | `POST /hackathons/{id}/winner` | 🔸⁴ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Register the team | `POST /hackathons/{id}/join` | ❌ | ❌ | ❌ | 🔸⁵ | ❌ | ❌ |
| Create a team | `POST /teams` | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ |
| Rename the team | `PUT /teams/{id}` | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ |
| Transfer leadership | `PATCH /teams/{id}/leader/{uid}` | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ |
| Leave the team | `DELETE /teams/{id}/members/me` | ❌ | ❌ | ❌ | 🔸⁶ | ✅ | ❌ |
| Clean up orphan teams | `POST /teams/cleanup` | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Invite to the team | `POST /invitations` | ❌ | ❌ | ❌ | ✅ | ✅ | ❌ |
| Withdraw an invitation | `DELETE /invitations/{id}` | ❌ | ❌ | ❌ | ✅⁷ | 🔸⁷ | ❌ |
| Accept / decline an invitation | `PATCH /invitations/{id}` | ❌ | ❌ | ❌ | ❌ | ❌ | 🔸⁸ |
| Submit / edit the project | `POST/PATCH /submissions` | ❌ | ❌ | ❌ | ✅ | ✅ | ❌ |
| View all submissions | `GET /submissions/hackathon/{id}` | 🔸⁹ | 🔸⁹ | 🔸⁹ | ❌ | ❌ | ❌ |
| Evaluate a submission | `PATCH /submissions/{id}/evaluation` | ❌ | 🔸¹ | ❌ | ❌ | ❌ | ❌ |
| Open a support request | `POST /support-requests` | ❌ | ❌ | ❌ | ✅ | ✅ | ❌ |
| View support requests | `GET /support-requests` | ❌ | ❌ | 🔸⁹ | ❌ | ❌ | ❌ |
| Propose a call | `PATCH /support-requests/{id}/call` | ❌ | ❌ | 🔸⁹ | ❌ | ❌ | ❌ |
| View proposed calls | `GET /support-requests/proposte-call` | ❌ | ❌ | ❌ | ✅ | ✅ | ❌ |
| Create a report | `POST /segnalazioni` | ❌ | ❌ | 🔸⁹ | ❌ | ❌ | ❌ |
| Read reports | `GET /segnalazioni` | 🔸¹⁰ | 🔸¹¹ | 🔸⁹ | 🔸¹¹ | 🔸¹¹ | 🔸¹¹ |

**Notes**
1. Only the judge **appointed** to that hackathon, and only in `IN_VALUTAZIONE`.
2. In `IN_PREMIAZIONE` only the organizer or the judge of that hackathon; in `CONCLUSO` everyone.
3. Only when the hackathon is `CONCLUSO`.
4. Only the organizer of that hackathon, in `IN_PREMIAZIONE`; the chosen team must have submitted.
5. Only the leader of the given team, with the hackathon in `IN_ISCRIZIONE`.
6. The leader can leave only if they are the sole member and the team is not in an active hackathon: the team is deleted or, if it has a history, dissolved.
7. The leader can withdraw any invitation of their team; a member only the ones they sent.
8. Only the recipient of the invitation. Accepting fails if the team is taking part in a hackathon that is `IN_CORSO`, `IN_VALUTAZIONE`, or `IN_PREMIAZIONE`.
9. Only the staff of **that** hackathon: organizer, judge, assigned mentors (for support and reports, mentors only).
10. The organizer of that hackathon sees all reports.
11. Other users see only the reports about the teams they belong to.

The checks live in the **services**, which compare IDs and roles read from the DB; Spring Security only requires authentication. The few role checks in the controllers (`/teams/cleanup`, `/users/by-role`) use `AbstractController.validateUserRole`.

## Roles in the frontend
- **`roleGuard`** protects routes by role: organizer creation and dashboard, judge and mentor dashboards, participant views, team creation and management. Users without the role are sent to `/unauthorized`.
- **`*appHasRole`** shows or hides menu items and buttons.

Both are for navigation only; the real security is in the backend. See [Angular frontend](Angular-Frontend).
