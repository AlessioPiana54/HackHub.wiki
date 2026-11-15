# Overview and features

HackHub models the full lifecycle of a hackathon: an **organizer** creates the event and appoints a **judge** and one or more **mentors**; **users** form teams, register, and submit a project (GitHub link); the judge evaluates, the organizer announces the winner, and the cash prize is "paid" (simulated payment).

## Features by area

### Authentication and profile
- Registration with first name, last name, email, password → automatic login and JWT token returned.
- Login with email and password (BCrypt hash).
- Client-side logout (the backend is stateless; `POST /api/auth/logout` invalidates nothing).
- View and edit first/last name (`/api/users/me`). Email and role cannot be changed.

### Hackathons
- **Creation** (`ORGANIZZATORE` only): name, rules, registration window, event dates, location, logo (optional URL), cash prize, judge (one), mentors (at least one).
- **Public list** of all hackathons and **detail** view.
- **Automatic status** managed by a scheduler every minute (see [Lifecycle](Hackathon-Lifecycle)).
- **Personal views**: hackathons created (organizer), to judge (judge), to follow (mentor), of one's own team (participants), each with a dedicated dashboard.
- **Participants**: list of registered teams.

### Teams
- Creation (only by a `UTENTE_SENZA_TEAM`) → the user becomes `LEADER_TEAM`.
- Unique team name, 3–50 characters; the leader can rename the team.
- Transfer of leadership to another member.
- Leaving the team. The leader can do so only if they are the only member and not during an active hackathon: the team is deleted if it never participated, otherwise it is dissolved while keeping its history.

### Invitations
- A member (or the leader) invites a user by email; the recipient must be `UTENTE_SENZA_TEAM` and can have only one pending invitation per team.
- Accept → the recipient becomes `MEMBRO_TEAM`; decline → the invitation is deleted.
- The sender, or the leader, can withdraw the invitation while it is pending.
- You cannot join a team that is taking part in a hackathon that is in progress, under evaluation, or in the awarding phase.

### Registration and submission
- The leader registers the team for a hackathon in the `IN_ISCRIZIONE` state.
- During `IN_CORSO` a member submits **one** submission per team (link to a GitHub repository + description), editable while the hackathon is in progress. Once evaluated, the team sees the score and feedback.

### Evaluation and awarding
- In `IN_VALUTAZIONE` the assigned judge gives each submission a score from 0 to 10 and written feedback (one evaluation per submission).
- When all submissions have been evaluated, the judge closes the phase → `IN_PREMIAZIONE`.
- Leaderboard sorted by descending score.
- The organizer announces the winner from their dashboard → simulated payment to the leader → `CONCLUSO`, with the winner shown to everyone.

### Support and reports
- **Support requests**: a member of a registered team, during `IN_CORSO`, describes a problem; the hackathon's mentors see the requests and propose a call (**Google Meet** or **Webex** link + a future date); the team sees the scheduled calls.
- **Reports**: a **mentor** of the hackathon reports a team to the organizer. The organizer and mentors see all of them; team members see only those about their own team.

### PWA
- Installable app (manifest + service worker in production), custom install banner, API caching with a *freshness* strategy (network first, cache on a 3 s timeout).
