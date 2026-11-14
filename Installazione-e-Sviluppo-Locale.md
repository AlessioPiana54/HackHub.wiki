# Installazione e sviluppo locale

## Prerequisiti

| Modalità | Serve |
| :--- | :--- |
| Docker Compose | Docker Desktop |
| Senza Docker | Java 21 (JDK), Node.js 22, npm, PostgreSQL 15 |

## Opzione A — Docker Compose (consigliata)

```bash
git clone https://github.com/AlessioPiana54/HackHub.git
cd HackHub
cp .env.example.env .env
docker compose up --build -d
docker compose ps
```

| Servizio | Container | Porta host → container |
| :--- | :--- | :--- |
| PostgreSQL | `hackhub-postgres` | `5432 → 5432` (volume `postgres_data`, healthcheck `pg_isready`) |
| Backend | `hackhub-backend` | `8080 → 8080` (parte quando postgres è *healthy*) |
| Frontend | `hackhub-frontend` | `4200 → 8080` |

Apri **http://localhost:4200** e accedi con le [credenziali di test](Home#credenziali-di-test).

```bash
docker compose logs -f backend    # log
docker compose down               # stop
docker compose down -v            # stop + cancella il DB (al riavvio il seeder ricrea gli utenti)
```

## Opzione B — Servizi separati

### 1. Database
```bash
docker compose up postgres -d
# oppure un PostgreSQL locale con db/utente/password = hackhub
```

### 2. Backend
```bash
cd Codice/app
./mvnw spring-boot:run          # Windows: mvnw.cmd spring-boot:run
```
- Gira con il profilo `dev`: Hibernate crea o aggiorna le tabelle.
- `DataSeeder` (`ApplicationRunner`) inserisce i 6 utenti di test **solo se** la tabella `users` è vuota.
- API su `http://localhost:8080`, Swagger su `http://localhost:8080/swagger-ui/index.html`.

### 3. Frontend
```bash
cd Codice/frontend
npm install
npm start                       # ng serve + proxy /api → localhost:8080
```
App su `http://localhost:4200`.

## Provare un ciclo completo in pochi minuti

Le date devono rispettare `now ≤ inizioIscrizioni < scadenzaIscrizioni ≤ dataInizio < dataFine`, e lo scheduler avanza **di uno stato al minuto**:

1. Login come `mario@hackhub.it` → crea un hackathon con:
   - `inizioIscrizioni` = ora + 1 minuto
   - `scadenzaIscrizioni` = ora + 5 minuti
   - `dataInizio` = ora + 5 minuti
   - `dataFine` = ora + 15 minuti
   - giudice Giovanni Bianchi, mentore Paolo Gialli
2. Login come `utente1@hackhub.it` → crea un team, invita `utente2@hackhub.it`.
3. Quando l'hackathon è `IN_ISCRIZIONE` → il leader iscrive il team.
4. Quando è `IN_CORSO` → un membro consegna un link `https://github.com/...` dalla tab *Sottomissione* e può chiedere supporto dalla tab *Supporto*; il mentore propone la call.
5. Dopo `dataFine` → `IN_VALUTAZIONE`: login come `giudice@hackhub.it` → *Valuta progetto* e *Chiudi valutazione*.
6. Login come organizzatore → *Hackathon Organizzati* nella sidebar → tab *Classifica* → **Proclama vincitore**.

> Il container del backend usa l'ora italiana (`TZ=Europe/Rome`). Avviando il backend senza Docker conta il fuso della macchina.

## Testare la PWA
Con `ng serve` il service worker è disattivato. Per provarlo:
```bash
cd Codice/frontend
npm run build -- --configuration production
npx http-server dist/frontend -p 4200
```
Poi Chrome → DevTools → *Application* → *Service Workers* / *Manifest*.
Nota: `http-server` non fa da proxy per `/api`. Per provare la PWA con le API, usa il container frontend (`docker compose up`), che serve la build di produzione tramite Nginx.

## Struttura per chi sviluppa

| Voglio… | Dove intervenire |
| :--- | :--- |
| Aggiungere un endpoint | `Presentation/Controllers` (estendi `AbstractController`) + validator + metodo nell'interfaccia del servizio in `Application/Services/Interfaces` + implementazione |
| Aggiungere una regola di business | il servizio in `Application/Services`; lancia `BusinessRuleException` / `UnauthorizedOperationException` / `EntityNotFoundException` |
| Aggiungere una piattaforma di link | nuovo `@Component implements LinkStrategy` in `Application/Strategies` |
| Modificare lo schema DB | entità in `Core/POJO_Entities` **e** nuova migrazione `db/migration/V<n>__descrizione.sql` (in prod Hibernate valida soltanto) |
| Nuova pagina frontend | componente nel modulo di `features/` corrispondente + rotta nel `*-routing.module.ts` |
