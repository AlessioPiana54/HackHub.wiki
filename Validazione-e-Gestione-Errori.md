# Validazione e gestione errori

La validazione è su due livelli:
1. **Sintattica** (Presentation): i `Validator` controllano presenza e formato dei campi e restituiscono una `List<String>` di errori.
2. **Di dominio** (Application): i servizi controllano stato, appartenenza, unicità e ruoli, e lanciano eccezioni di dominio.

## Validator (`Presentation/Validators`)

Tutti estendono `AbstractValidator`, che offre `validateRequestNotNull`, `validateRequired` (stringa non vuota), `validateNotNull` e `validateEmail` (regex `^[A-Za-z0-9+_.-]+@[A-Za-z0-9.-]+$`).

| Validator | Metodo | Regole |
| :--- | :--- | :--- |
| `AuthValidator` | `validateRegister` | nome, cognome, password obbligatori; email obbligatoria e nel formato corretto |
| | `validateLogin` | email e password obbligatorie |
| `HackathonValidator` | `validateCreation` | vedi sotto |
| `TeamValidator` | `validateCreation` | nomeTeam obbligatorio, 3–50 caratteri |
| `InvitoValidator` | `validateCreation` | teamId, emailDestinatario (formato) |
| | `validateRisposta` | `accettato` non null |
| `SottomissioneValidator` | `validateCreation` | idHackathon, idTeam, linkProgetto |
| | `validateModification` | linkProgetto |
| `ValutazioneValidator` | `validateCreation` | giudizio obbligatorio; `0 ≤ voto ≤ 10` |
| `RichiestaSupportoValidator` | `validateCreation` | hackathonId, teamId, descrizione |
| | `validateProponiCall` | linkCall obbligatorio; `dataCall` presente e futura (l'ID della richiesta è quello nel path) |
| `SegnalazioneValidator` | `validateCreation` | idHackathon, idTeam, descrizione |

**Regole di `HackathonValidator.validateCreation`**:
- nome, regolamento, luogo e idGiudice obbligatori;
- almeno un mentore;
- premio presente e ≥ 0;
- tutte e quattro le date presenti;
- `dataFine > dataInizio`;
- `scadenzaIscrizioni > inizioIscrizioni`;
- `scadenzaIscrizioni ≤ dataInizio`;
- `inizioIscrizioni ≤ dataInizio`;
- `inizioIscrizioni ≥ now`.

Se la lista non è vuota, `AbstractController.validateRequest` risponde **400** con `"Errore Validazione: e1, e2, ..."`.

Altri controlli:
- `PUT /teams/{id}` verifica a mano che il nome non sia vuoto, e il servizio applica la stessa regola 3–50 caratteri della creazione;
- `PUT /users/me` ignora i campi vuoti.

## Eccezioni di dominio (`Application/Exceptions`)

```mermaid
classDiagram
    RuntimeException <|-- DomainException
    DomainException <|-- BusinessRuleException
    DomainException <|-- EntityNotFoundException
    DomainException <|-- UnauthorizedOperationException
    DomainException <|-- AuthenticationFailedException
```

## Mappa eccezione → HTTP (`GlobalExceptionHandler`)

| Eccezione | Quando | HTTP |
| :--- | :--- | :--- |
| `AuthenticationFailedException` | credenziali errate al login | **401** |
| `ResponseStatusException` | lanciata dai controller: validazione (400), token non valido (401), ruolo errato (403) | **stato originale** con il suo messaggio |
| `EntityNotFoundException` | entità non trovata (`EntityFinder`) | **404** |
| `UnauthorizedOperationException` | ruolo sbagliato, non membro del team, non giudice/mentore/organizzatore dell'hackathon | **403** |
| `BusinessRuleException`, `DomainException` | stato dell'hackathon errato, duplicati, regole violate | **400** |
| `SecurityException` (JDK) | — | **403** |
| qualsiasi altra `Exception` | errori imprevisti | **500** `"Errore interno del server: <messaggio>"` |

A questi si aggiunge il **401** di Spring Security (`authenticationEntryPoint`) per le richieste senza token valido, che non raggiungono i controller.

Il corpo è sempre `MessageResponse { message }`.

## Gestione errori nel frontend
Due interceptor funzionali registrati in `AppModule` (`provideHttpClient(withInterceptors([authInterceptor, errorInterceptor]))`):

| Stato | `authInterceptor` | `errorInterceptor` (toast) |
| :--- | :--- | :--- |
| 401 | `clearAuth()` + redirect a `/auth/login` | "Sessione scaduta o non valida" |
| 403 | — | messaggio del backend, oppure "Non hai i permessi per eseguire questa azione" |
| 0 | — | "Impossibile connettersi al server" |
| altri | — | `error.error.message` oppure "Si è verificato un errore inaspettato" |

I componenti che hanno un form (sottomissione, supporto, creazione team) mostrano anche il messaggio del backend accanto al form.
