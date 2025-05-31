# 🧩 Backend – Struktur & Komponenten

## Technologien
- Java Spring Boot
- Spring Web
- Spring Security (JWT)
- H2-Datenbank (dev), MySQL (prod)
- JPA / Hibernate
- Docker

## Verzeichnisstruktur (Ausschnitt)

---

📁 src/main/java/...
├── controller/ – REST-Endpunkte
├── service/ – Business-Logik
├── repository/ – JPA-Repositories
├── model/ – Entitäten (Trip, User, Hotel etc.)
├── security/ – JWT-Auth-Logik
└── dto/ – Datenübertragungsobjekte

---


## Entitäten

- `Account`: ID, Benutzername, Passwort, Rolle
- `Trip`: ID, User, Typ (privat / geschäftlich), Start-/Enddatum
- `Transport`: ID, Trip, Art, Preis, Datum
- `Hotel`: ID, Trip, Name, Adresse, Preis
- `Meeting`: ID, Trip, Beschreibung, Datum, Ort

## Sicherheitskonzept

- JWT-Authentifizierung mit Login/Registrierung
- `AuthController`: `/auth/login`, `/auth/register`
- Zugang nur mit gültigem Token

## REST-API

- `GET /api/trips` → Alle Trips des Nutzers
- `POST /api/trips` → Neuen Trip erstellen
- `PUT /api/trips/{id}` → Trip bearbeiten
- `DELETE /api/trips/{id}` → Trip löschen
- Ähnliche Endpunkte für `transport`, `hotels`, `meetings`

## Tests

- Unit-Tests mit JUnit
- Testdatenbank: H2
- Integrationstests für Auth & Trip-API
