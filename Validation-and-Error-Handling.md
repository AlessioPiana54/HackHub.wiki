# Validation and error handling

Validation happens on two levels:
1. **Syntactic** (Presentation): the `Validator`s check the presence and format of fields and return a `List<String>` of errors.
2. **Domain** (Application): the services check state, membership, uniqueness, and roles, and throw domain exceptions.

## Validators (`Presentation/Validators`)

All of them extend `AbstractValidator`, which offers `validateRequestNotNull`, `validateRequired` (non-empty string), `validateNotNull`, and `validateEmail` (regex `^[A-Za-z0-9+_.-]+@[A-Za-z0-9.-]+$`).

| Validator | Method | Rules |
| :--- | :--- | :--- |
| `AuthValidator` | `validateRegister` | first name, last name, password required; email required and well-formed |
| | `validateLogin` | email and password required |
| `HackathonValidator` | `validateCreation` | see below |
| `TeamValidator` | `validateCreation` | nomeTeam required, 3–50 characters |
| `InvitoValidator` | `validateCreation` | teamId, emailDestinatario (format) |
| | `validateRisposta` | `accettato` not null |
| `SottomissioneValidator` | `validateCreation` | idHackathon, idTeam, linkProgetto |
| | `validateModification` | linkProgetto |
| `ValutazioneValidator` | `validateCreation` | giudizio required; `0 ≤ voto ≤ 10` |
| `RichiestaSupportoValidator` | `validateCreation` | hackathonId, teamId, descrizione |
| | `validateProponiCall` | linkCall required; `dataCall` present and in the future (the request ID is the one in the path) |
| `SegnalazioneValidator` | `validateCreation` | idHackathon, idTeam, descrizione |

**`HackathonValidator.validateCreation` rules**:
- name, rules, location, and idGiudice required;
- at least one mentor;
- prize present and ≥ 0;
- all four dates present;
- `dataFine > dataInizio`;
- `scadenzaIscrizioni > inizioIscrizioni`;
- `scadenzaIscrizioni ≤ dataInizio`;
- `inizioIscrizioni ≤ dataInizio`;
- `inizioIscrizioni ≥ now`.

If the list is not empty, `AbstractController.validateRequest` answers **400** with `"Errore Validazione: e1, e2, ..."` ("Validation error: ...").

Other checks:
- `PUT /teams/{id}` manually checks that the name is not empty, and the service applies the same 3–50 character rule as creation;
- `PUT /users/me` ignores empty fields.

## Domain exceptions (`Application/Exceptions`)

```mermaid
classDiagram
    RuntimeException <|-- DomainException
    DomainException <|-- BusinessRuleException
    DomainException <|-- EntityNotFoundException
    DomainException <|-- UnauthorizedOperationException
    DomainException <|-- AuthenticationFailedException
```

## Exception → HTTP map (`GlobalExceptionHandler`)

| Exception | When | HTTP |
| :--- | :--- | :--- |
| `AuthenticationFailedException` | wrong credentials at login | **401** |
| `ResponseStatusException` | thrown by controllers: validation (400), invalid token (401), wrong role (403) | **original status** with its message |
| `EntityNotFoundException` | entity not found (`EntityFinder`) | **404** |
| `UnauthorizedOperationException` | wrong role, not a team member, not judge/mentor/organizer of the hackathon | **403** |
| `BusinessRuleException`, `DomainException` | wrong hackathon state, duplicates, violated rules | **400** |
| `SecurityException` (JDK) | — | **403** |
| any other `Exception` | unexpected errors | **500** `"Errore interno del server: <message>"` (Internal server error) |

On top of these there is Spring Security's **401** (`authenticationEntryPoint`) for requests without a valid token, which never reach the controllers.

The body is always `MessageResponse { message }`.

## Error handling in the frontend
Two functional interceptors registered in `AppModule` (`provideHttpClient(withInterceptors([authInterceptor, errorInterceptor]))`):

| Status | `authInterceptor` | `errorInterceptor` (toast) |
| :--- | :--- | :--- |
| 401 | `clearAuth()` + redirect to `/auth/login` | "Sessione scaduta o non valida" (Session expired or invalid) |
| 403 | — | the backend message, or "Non hai i permessi per eseguire questa azione" (You don't have permission to perform this action) |
| 0 | — | "Impossibile connettersi al server" (Unable to connect to the server) |
| others | — | `error.error.message` or "Si è verificato un errore inaspettato" (An unexpected error occurred) |

Components that have a form (submission, support, team creation) also show the backend message next to the form.
