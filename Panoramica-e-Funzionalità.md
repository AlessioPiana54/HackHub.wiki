# Panoramica e funzionalità

HackHub modella il ciclo completo di un hackathon: un **organizzatore** crea l'evento e designa un **giudice** e uno o più **mentori**; gli **utenti** formano team, si iscrivono, consegnano un progetto (link GitHub); il giudice valuta, l'organizzatore proclama il vincitore e il premio in denaro viene "pagato" (pagamento simulato).

## Funzionalità per area

### Autenticazione e profilo
- Registrazione con nome, cognome, email, password → login automatico e restituzione del token JWT.
- Login con email e password (hash BCrypt).
- Logout lato client (il backend è stateless; `POST /api/auth/logout` non invalida nulla).
- Visualizzazione e modifica di nome/cognome (`/api/users/me`). Email e ruolo non sono modificabili.

### Hackathon
- **Creazione** (solo `ORGANIZZATORE`): nome, regolamento, finestra iscrizioni, date dell'evento, luogo, logo (URL opzionale), premio in denaro, giudice (uno), mentori (almeno uno).
- **Elenco pubblico** di tutti gli hackathon e **dettaglio**.
- **Stato automatico** gestito da uno scheduler ogni minuto (vedi [Ciclo di vita](Ciclo-di-Vita-Hackathon)).
- **Viste personali**: hackathon creati (organizzatore), da giudicare (giudice), da seguire (mentore), del proprio team (partecipanti), ognuno con una dashboard dedicata.
- **Partecipanti**: elenco dei team iscritti.

### Team
- Creazione (solo chi è `UTENTE_SENZA_TEAM`) → l'utente diventa `LEADER_TEAM`.
- Nome team univoco, 3–50 caratteri; modifica del nome da parte del leader.
- Trasferimento della leadership a un altro membro.
- Abbandono del team. Il leader può farlo solo se è l'unico membro e non durante un hackathon attivo: il team viene eliminato se non ha mai partecipato, altrimenti viene sciolto conservando lo storico.

### Inviti
- Un membro (o il leader) invita un utente tramite email; il destinatario deve essere `UTENTE_SENZA_TEAM` e può avere un solo invito in sospeso per team.
- Accettazione → il destinatario diventa `MEMBRO_TEAM`; rifiuto → l'invito viene cancellato.
- Chi ha inviato l'invito, o il leader, può ritirarlo finché è in sospeso.
- Non si può entrare in un team che partecipa a un hackathon in corso, in valutazione o in premiazione.

### Iscrizione e consegna
- Il leader iscrive il team a un hackathon in stato `IN_ISCRIZIONE`.
- Durante `IN_CORSO` un membro consegna **una** sottomissione per team (link a un repository GitHub + descrizione), modificabile finché l'hackathon è in corso. A valutazione avvenuta il team vede voto e giudizio.

### Valutazione e premiazione
- In `IN_VALUTAZIONE` il giudice assegnato dà a ogni sottomissione un voto da 0 a 10 e un giudizio scritto (una sola valutazione per sottomissione).
- Quando tutte le sottomissioni sono valutate, il giudice chiude la fase → `IN_PREMIAZIONE`.
- Classifica ordinata per voto decrescente.
- L'organizzatore proclama il vincitore dalla sua dashboard → pagamento simulato al leader → `CONCLUSO`, con il vincitore mostrato a tutti.

### Supporto e segnalazioni
- **Richieste di supporto**: un membro di un team iscritto, durante `IN_CORSO`, descrive un problema; i mentori dell'hackathon vedono le richieste e propongono una call (link **Google Meet** o **Webex** + data futura); il team vede le call fissate.
- **Segnalazioni**: un **mentore** dell'hackathon segnala un team all'organizzatore. Organizzatore e mentori le vedono tutte; i membri di un team vedono solo quelle relative al proprio team.

### PWA
- App installabile (manifest + service worker in produzione), banner di installazione personalizzato, cache delle API con strategia *freshness* (rete prima, cache in caso di timeout di 3 s).
