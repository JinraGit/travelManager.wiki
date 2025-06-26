
# 📄 GET `/accounts`

## 🧩 Funktion  
Liefert eine Liste aller Benutzerkonten im System. Wird typischerweise für Übersichten, Admin-Panels oder zur Verwaltung von Benutzern verwendet.

## 🔐 Authentifizierung  
✅ **Erforderlich (z. B. Rolle: ADMIN)**

## 📥 Request  
Kein Request-Body erforderlich.

---

## 📤 Response: `200 OK`

```json
[
  {
    "id": 1,
    "username": "adminuser",
    "email": "admin@example.com",
    "role": "ADMIN"
  },
  {
    "id": 2,
    "username": "user",
    "email": "user@example.com",
    "role": "USER"
  }
]
```

---

## ⚠️ Fehlerfälle

| Status | Beschreibung |
|--------|--------------|
| 403    | Zugriff verweigert (fehlende Berechtigung) |

---

## 🧠 Logik (aus `AccountController#getAllAccounts`)

- Holt alle Accounts aus der Datenbank via `accountRepository.findAll()`.
- Wandelt alle `Account`-Entities in `AccountResponseDTO` mittels `AccountMapper.toDTO(...)`.
- Gibt die DTO-Liste als JSON zurück.

---

## 🧪 Hinweise

- Wird i. d. R. nur von Administratoren oder autorisierten Rollen verwendet.
- Kein Pagination- oder Filtermechanismus enthalten (kann ergänzt werden).
