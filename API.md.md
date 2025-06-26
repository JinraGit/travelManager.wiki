# 📘 API-Spezifikation – BusinessTrip Backend

## 🔗 Übersicht aller Endpunkte

| Bereich    | Methode | Pfad                             | Beschreibung                                      | Details |
|-----------|---------|----------------------------------|--------------------------------------------------|---------|
| Account   | POST    | `/accounts/signup`              | Benutzerregistrierung                            | [🔗](#post-accountssignup) |
| Account   | POST    | `/accounts/signin`              | Benutzer-Login & Token                           | [🔗](#post-accountssignin) |
| Account   | GET     | `/accounts`                     | Alle Benutzer auflisten                          | [🔗](#get-accounts) |
| Account   | GET     | `/accounts/{id}`                | Einzelnes Benutzerkonto abrufen                  | [🔗](#get-accountsid) |
| Account   | POST    | `/accounts/admin/create`        | Account mit Rolle erstellen (Admin)              | [🔗](#post-accountsadmincreate) |
| Account   | PUT     | `/accounts/{id}/role`           | Benutzerrolle ändern                             | [🔗](#put-accountsidrole) |
| Account   | DELETE  | `/accounts/{id}`                | Benutzer löschen                                 | [🔗](#delete-accountsid) |
| Trip      | POST    | `/trips`                        | Neuen Trip erstellen                             | [🔗](#post-trips) |
| Trip      | GET     | `/trips`                        | Alle Trips des Accounts                          | [🔗](#get-trips) |
| Trip      | GET     | `/trips/{id}`                   | Einzelner Trip anhand ID                         | [🔗](#get-tripsid) |
| Trip      | PATCH   | `/trips/{id}`                   | Trip bearbeiten                                  | [🔗](#patch-tripsid) |
| Trip      | DELETE  | `/trips/{id}`                   | Trip löschen                                     | [🔗](#delete-tripsid) |
| Meeting   | GET     | `/meetings/list/{tripId}`       | Meetings eines Trips laden (via accountId)       | [🔗](#get-meetingslisttripid) |
| Meeting   | GET     | `/meetings/{meetingId}`         | Einzelnes Meeting abrufen                        | [🔗](#get-meetingsmeetingid) |
| Meeting   | POST    | `/meetings/create`              | Neues Meeting erstellen                          | [🔗](#post-meetingscreate) |
| Meeting   | PUT     | `/meetings/edit/{meetingId}`    | Meeting aktualisieren                            | [🔗](#put-meetingseditmeetingid) |
| Meeting   | DELETE  | `/meetings/delete/{meetingId}`  | Meeting löschen                                  | [🔗](#delete-meetingsdeletemeetingid) |

---

## 📂 Account-Endpunkte

### `POST /accounts/signup`
*Registriert ein neues Benutzerkonto.*

- **Input:** `AccountRequestDTO`
- **Antwort:** `201 Created`
- **Fehler:** `409 Conflict`, `400 Bad Request`

---

### `POST /accounts/signin`
*Authentifiziert Benutzer und liefert JWT zurück.*

- **Input:** `AccountSignInDTO`
- **Antwort:** `200 OK` mit Token
- **Fehler:** `401 Unauthorized`, `400 Bad Request`

---

### `GET /accounts`
*Gibt alle Benutzer zurück.*

- **Antwort:** `200 OK`

---

### `GET /accounts/{id}`
*Gibt Benutzer mit spezifischer ID zurück.*

- **Antwort:** `200 OK`
- **Fehler:** `404 Not Found`

---

### `POST /accounts/admin/create`
*Erstellt Benutzer mit definierter Rolle (nur Admin).*

- **Input:** `AccountRequestDTO`
- **Antwort:** `201 Created`
- **Fehler:** `409 Conflict`, `400 Bad Request`

---

### `PUT /accounts/{id}/role`
*Aktualisiert die Rolle eines Benutzers.*

- **Input:** `UpdateRoleDTO`
- **Antwort:** `200 OK`
- **Fehler:** `404 Not Found`, `400 Bad Request`

---

### `DELETE /accounts/{id}`
*Löscht einen Benutzer.*

- **Antwort:** `204 No Content`
- **Fehler:** `404 Not Found`

---

## 📂 Trip-Endpunkte

### `POST /trips`
*Erstellt einen neuen Trip für den angemeldeten Benutzer.*

- **Input:** `TripRequestDTO`
- **Antwort:** `201 Created`
- **Fehler:** `400 Bad Request`

---

### `GET /trips`
*Listet alle Trips des Benutzers auf.*

- **Antwort:** `200 OK`

---

### `GET /trips/{id}`
*Gibt einen bestimmten Trip zurück (nur eigene).*

- **Antwort:** `200 OK`
- **Fehler:** `404 Not Found`

---

### `PATCH /trips/{id}`
*Aktualisiert einen bestimmten Trip.*

- **Input:** `TripRequestDTO`
- **Antwort:** `200 OK`
- **Fehler:** `400 Bad Request`, `404 Not Found`

---

### `DELETE /trips/{id}`
*Löscht einen bestimmten Trip.*

- **Antwort:** `204 No Content`
- **Fehler:** `404 Not Found`

---

## 📂 Meeting-Endpunkte

### `GET /meetings/list/{tripId}`
*Listet Meetings eines Trips (via accountId).*

- **Query:** `accountId`
- **Antwort:** `200 OK`

---

### `GET /meetings/{meetingId}`
*Liefert Details eines Meetings.*

- **Query:** `accountId`
- **Antwort:** `200 OK`

---

### `POST /meetings/create`
*Erstellt ein Meeting für einen Trip.*

- **Input:** `MeetingRequestDTO`
- **Query:** `accountId`
- **Antwort:** `200 OK`

---

### `PUT /meetings/edit/{meetingId}`
*Bearbeitet ein Meeting.*

- **Input:** `MeetingRequestDTO`
- **Query:** `accountId`
- **Antwort:** `200 OK`

---

### `DELETE /meetings/delete/{meetingId}`
*Löscht ein Meeting.*

- **Antwort:** `204 No Content`
