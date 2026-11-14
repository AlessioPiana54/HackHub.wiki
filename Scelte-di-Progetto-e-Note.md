# Scelte di progetto e note

Decisioni consapevoli dell'architettura attuale, con le motivazioni e la direzione da seguire se il progetto cresce.

## Autenticazione

### Token JWT in `localStorage`
Il token viene salvato in `localStorage` e inviato nell'header `Authorization`. È la soluzione più semplice per una SPA che parla con un'API stateless: non servono cookie né protezione CSRF, e la stessa API si usa anche da Swagger, curl o un'app mobile.
**Evoluzione possibile**: cookie `HttpOnly` + `SameSite` con token CSRF, che rende il token inaccessibile a JavaScript.

### Nessuna revoca né refresh token
Il logout cancella il token sul client; il server, stateless, non tiene una lista di revoca. La durata del token (`JWT_EXPIRATION`, 24 h di default) limita la finestra di validità.
Il ruolo usato per i permessi è sempre letto dal database, e il frontend rilegge il profilo da `/api/users/me` a ogni avvio: un cambio di ruolo ha quindi effetto subito, anche con un token emesso prima.
**Evoluzione possibile**: access token brevi + refresh token, oppure una denylist (es. Redis) per il logout immediato.

### Nessun rate limiting sul login
Le password sono protette da BCrypt e la risposta al login non rivela se l'email esiste. Non c'è un limite ai tentativi.
**Evoluzione possibile**: un filtro con bucket per IP/email (es. Bucket4j) oppure un limite nel reverse proxy.

## Scheduler a istanza singola
`HackathonScheduler` gira dentro il backend ogni minuto. Tutti gli ambienti previsti (Compose, Railway, Kubernetes) hanno **una replica** del backend, quindi il job viene eseguito una sola volta. `@Version` su `Hackathon` protegge comunque dagli aggiornamenti concorrenti.
**Con più repliche**: un lock distribuito (es. ShedLock su PostgreSQL) oppure un job separato (CronJob Kubernetes).

## Date senza fuso orario
Le date sono `LocalDateTime`, come le inserisce l'organizzatore nel form. Il backend gira con `TZ=Europe/Rome` (`Dockerfile`), quindi lo scheduler le confronta con l'ora italiana. Per eventi in più fusi orari servirebbero `OffsetDateTime`/`Instant` e la conversione nel frontend.

## Un team per partecipante
Il ruolo è unico per utente (`UTENTE_SENZA_TEAM`, `MEMBRO_TEAM`, `LEADER_TEAM`), quindi un partecipante appartiene a un solo team per volta. Per questo l'iscrizione e la vista "I miei hackathon" usano il team corrente dell'utente.

## Team sciolti
Quando l'ultimo membro (il leader) lascia un team che ha partecipato ad almeno un hackathon, il team non viene cancellato ma **sciolto**: resta senza leader e senza membri. Sottomissioni, valutazioni, classifiche e vincitori storici restano così consultabili. Il nome di un team sciolto resta occupato. Un team senza storico viene invece eliminato.

## Pagamento del premio simulato
`IPaymentManager` è implementato da `MockPaymentManager`, che registra l'operazione nel log. Per un pagamento reale basta un'altra implementazione dell'interfaccia (es. Stripe), senza toccare `HackathonService`.

## Profilo `dev` sugli ambienti condivisi
Railway e Kubernetes usano il profilo `dev`: lo schema è gestito da Hibernate (`ddl-auto=update`), comodo mentre il modello evolve. Il profilo `prod` (Flyway + `validate`) è pronto e usato da `docker-compose.prod.yml`. Per passare in produzione basta `SPRING_PROFILES_ACTIVE=prod`; ogni modifica dello schema va poi accompagnata da una migrazione `V<n>__*.sql`.
