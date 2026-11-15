# HackHub — Wiki

**HackHub** is a web platform for end-to-end hackathon management: user registration, team creation, invitations, event registration, project submission, evaluation by judges, leaderboard, winner announcement, support requests to mentors, and reports.

This wiki describes the behavior of the code on the `main` branch: roles, flows, APIs, architecture, deployment, and testing.

---

## Tech stack

| Layer | Technology |
| :--- | :--- |
| Backend | Java 21, Spring Boot 4.0.5 (Web MVC, Data JPA, Security, Actuator, Flyway), JJWT 0.12.3, springdoc-openapi 3.0.1 |
| Database | PostgreSQL 15 |
| Frontend | Angular 17 (NgModule + lazy loading), RxJS 7.8, Angular Service Worker (PWA) |
| Frontend web server | Nginx (alpine) with reverse proxy `/api/*` → backend |
| Containers / Deployment | Multi-stage Docker, Docker Compose (dev and prod), Kubernetes (Minikube) |
| CI/CD | GitHub Actions → GitHub Container Registry (GHCR) |
| Testing | JUnit 5 + Mockito + JaCoCo (backend), Karma + Jasmine (frontend) |

## Repository structure

```
HackHub/
├── Codice/
│   ├── app/                 # Spring Boot backend (Maven)
│   │   ├── src/main/java/hackhub/app/
│   │   │   ├── Core/            # Entities, enums, builders
│   │   │   ├── Application/     # Services, DTOs, requests, repository interfaces, UoW, strategies, scheduler
│   │   │   ├── Infrastructure/  # JPA repositories, UnitOfWork, security, JWT, BCrypt, seeder
│   │   │   └── Presentation/    # REST controllers, validators, exception handler
│   │   ├── src/main/resources/  # application*.properties, Flyway migrations
│   │   └── src/test/            # Service unit tests
│   └── frontend/            # Angular SPA + Nginx
├── k8s/                     # Kubernetes manifests
├── .github/workflows/ci.yml # CI/CD pipeline
├── docker-compose.yml       # Development stack
├── docker-compose.prod.yml  # Production stack
├── .env.example.env         # Environment variable template
└── Visual Paradigm/         # UML models (HackHub.vpp)
```

## Wiki index

### Concepts
- [Overview and features](Overview-and-Features)
- [Roles and permissions](Roles-and-Permissions)
- [Hackathon lifecycle](Hackathon-Lifecycle)
- [Functional flows](Functional-Flows)
- [Glossary](Glossary)

### Backend
- [Architecture](Architecture)
- [Domain model and database](Domain-Model-and-Database)
- [REST API](REST-API)
- [Security and authentication](Security-and-Authentication)
- [Validation and error handling](Validation-and-Error-Handling)

### Frontend
- [Angular frontend](Angular-Frontend)

### Operations
- [Configuration](Configuration)
- [Installation and local development](Installation-and-Local-Development)
- [Deployment](Deployment)
- [CI/CD](CI-CD)
- [Testing](Testing)
- [Design decisions and notes](Design-Decisions-and-Notes)

---

## Quick start

```bash
cp .env.example.env .env
docker compose up --build -d
# Frontend:  http://localhost:4200
# Backend:   http://localhost:8080
# Swagger:   http://localhost:8080/swagger-ui/index.html
```

## Test credentials

On startup, if the `users` table is empty, `DataSeeder` creates these users. Password for all of them: **`Test1234!`**

| Name | Email | Role |
| :--- | :--- | :--- |
| Mario Rossi | `mario@hackhub.it` | ORGANIZZATORE |
| Luigi Verdi | `luigi@hackhub.it` | ORGANIZZATORE |
| Giovanni Bianchi | `giudice@hackhub.it` | GIUDICE |
| Paolo Gialli | `mentore@hackhub.it` | MENTORE |
| Francesca Viola | `utente1@hackhub.it` | UTENTE_SENZA_TEAM |
| Matteo Rosso | `utente2@hackhub.it` | UTENTE_SENZA_TEAM |

> Every new user registered through the UI gets the `UTENTE_SENZA_TEAM` role. Organizers, judges, and mentors exist only through seeding or direct insertion into the DB.
