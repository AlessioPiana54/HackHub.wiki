# HackHub — Wiki

**HackHub** è una piattaforma web per la gestione completa di hackathon: registrazione utenti, creazione di team, inviti, iscrizioni agli eventi, consegna dei progetti, valutazione da parte dei giudici, classifica, proclamazione del vincitore, richieste di supporto ai mentori e segnalazioni.

Questa wiki descrive il comportamento del codice del branch `main`: ruoli, flussi, API, architettura, deploy e test.

---

## Stack tecnologico

| Livello | Tecnologia |
| :--- | :--- |
| Backend | Java 21, Spring Boot 4.0.5 (Web MVC, Data JPA, Security, Actuator, Flyway), JJWT 0.12.3, springdoc-openapi 3.0.1 |
| Database | PostgreSQL 15 |
| Frontend | Angular 17 (NgModule + lazy loading), RxJS 7.8, Angular Service Worker (PWA) |
| Web server frontend | Nginx (alpine) con reverse proxy `/api/*` → backend |
| Container / Deploy | Docker multi-stage, Docker Compose (dev e prod), Railway, Kubernetes (Minikube) |
| CI/CD | GitHub Actions → GitHub Container Registry (GHCR) |
| Test | JUnit 5 + Mockito + JaCoCo (backend), Karma + Jasmine (frontend) |

## Struttura del repository

```
HackHub/
├── Codice/
│   ├── app/                 # Backend Spring Boot (Maven)
│   │   ├── src/main/java/hackhub/app/
│   │   │   ├── Core/            # Entità, enum, builder
│   │   │   ├── Application/     # Servizi, DTO, request, interfacce repository, UoW, strategie, scheduler
│   │   │   ├── Infrastructure/  # JPA repository, UnitOfWork, sicurezza, JWT, BCrypt, seeder
│   │   │   └── Presentation/    # Controller REST, validator, gestore eccezioni
│   │   ├── src/main/resources/  # application*.properties, migrazioni Flyway
│   │   └── src/test/            # Test unitari dei servizi
│   └── frontend/            # SPA Angular + Nginx
├── k8s/                     # Manifest Kubernetes
├── .github/workflows/ci.yml # Pipeline CI/CD
├── docker-compose.yml       # Stack di sviluppo
├── docker-compose.prod.yml  # Stack di produzione
├── .env.example.env         # Template variabili d'ambiente
└── Visual Paradigm/         # Modelli UML (HackHub.vpp)
```

## Indice della wiki

### Concetti
- [Panoramica e funzionalità](Panoramica-e-Funzionalità)
- [Ruoli e permessi](Ruoli-e-Permessi)
- [Ciclo di vita di un hackathon](Ciclo-di-Vita-Hackathon)
- [Flussi funzionali](Flussi-Funzionali)
- [Glossario](Glossario)

### Backend
- [Architettura](Architettura)
- [Modello di dominio e database](Modello-di-Dominio-e-Database)
- [API REST](API-REST)
- [Sicurezza e autenticazione](Sicurezza-e-Autenticazione)
- [Validazione e gestione errori](Validazione-e-Gestione-Errori)

### Frontend
- [Frontend Angular](Frontend-Angular)

### Operatività
- [Configurazione](Configurazione)
- [Installazione e sviluppo locale](Installazione-e-Sviluppo-Locale)
- [Deploy](Deploy)
- [CI/CD](CI-CD)
- [Test](Test)
- [Scelte di progetto e note](Scelte-di-Progetto-e-Note)

---

## Avvio rapido

```bash
cp .env.example.env .env
docker compose up --build -d
# Frontend:  http://localhost:4200
# Backend:   http://localhost:8080
# Swagger:   http://localhost:8080/swagger-ui/index.html
```

## Credenziali di test

All'avvio, se la tabella `users` è vuota, `DataSeeder` crea questi utenti. Password per tutti: **`Test1234!`**

| Nome | Email | Ruolo |
| :--- | :--- | :--- |
| Mario Rossi | `mario@hackhub.it` | ORGANIZZATORE |
| Luigi Verdi | `luigi@hackhub.it` | ORGANIZZATORE |
| Giovanni Bianchi | `giudice@hackhub.it` | GIUDICE |
| Paolo Gialli | `mentore@hackhub.it` | MENTORE |
| Francesca Viola | `utente1@hackhub.it` | UTENTE_SENZA_TEAM |
| Matteo Rosso | `utente2@hackhub.it` | UTENTE_SENZA_TEAM |

> Ogni nuovo utente registrato dall'interfaccia riceve il ruolo `UTENTE_SENZA_TEAM`. Organizzatori, giudici e mentori esistono solo tramite seeding o inserimento diretto nel DB.
