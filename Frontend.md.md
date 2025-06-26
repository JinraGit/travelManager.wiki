# 🎨 Frontend – Struktur & Komponenten

## ⚙️ Technologien

- React mit Vite
- JavaScript (ES6+)
- Bootstrap für Styling
- Axios für HTTP-Kommunikation

---

## 📁 Projektstruktur

**Pfad:** `frontend/src/`

| Ordner / Datei         | Beschreibung |
|------------------------|--------------|
| `components/`          | Wiederverwendbare UI-Komponenten |
| ├── `auth/`            | Login- und Registrierungsformulare |
| ├── `trips/`           | TripForm, ConfirmationModal, Messages |
| `context/`             | Zustandsverwaltung (Message, Theme) |
| `layouts/`             | Layout-Komponenten wie Sidebar, AuthLayout |
| `lib/`                 | Hilfsfunktionen und API-Logik |
| ├── `auth/`            | Validierung und Login-Funktionen |
| ├── `constants/`       | Defaultwerte für Hotel/Transport |
| ├── `meetings/`        | Meeting-Funktionen |
| ├── `trips/`           | Trip-API-Funktionen |
| ├── `users/`           | Account-, Admin- und User-Verwaltung |
| ├── `utils/`           | Utilities für Datum, Session, Formate |
| `routes/`              | Alle React Router Seiten |
| ├── `admin/`           | Admin-Funktionen (z. B. Accounts verwalten) |
| ├── `auth/`            | SignIn/SignUp-Seiten, ProtectedRoute |
| ├── `dashboard/`       | Willkommensseite |
| ├── `meeting/`         | CRUD-Routen für Meetings |
| ├── `trip/`            | CRUD-Routen für Trips |
| `index.css` / `theme.css` | Globale Styles |
| `main.jsx`             | React Root-Initialisierung |
| `router.jsx`           | Definiert Client-seitige Routen |
| `setupTests.js`        | Testkonfiguration (nicht verwendet) |

---

## 🧠 Zustand & Authentifizierung

- `AuthContext.jsx` (nicht sichtbar): verwaltet Token und Login-Zustand global
- Verwendung von `useContext()` zum Zugriff auf Auth-Status

## 🌐 API-Kommunikation

- Via Axios in `lib/` (z. B. `trips.js`, `meetings.js`, `accounts.js`)
- Endpunkte werden dynamisch mit Token versorgt

## 🎯 Besonderheiten

- Formulare mit Validierung & Kontext-Feedback
- JWT-Token in LocalStorage gespeichert
- Logische Trennung von Admin- und User-Funktionen