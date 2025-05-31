# 🎨 Frontend – Struktur & Komponenten

## Technologien
- React (Vite)
- JavaScript
- Bootstrap für Styling
- Axios für API-Requests

## Verzeichnisstruktur (Ausschnitt)

--- 

📁 src
├── App.jsx
├── main.jsx
├── components/ – Wiederverwendbare UI-Komponenten
├── pages/ – Seiten wie Login, Dashboard, TripDetail
├── services/ – API-Kommunikation mit Axios
├── context/ – Authentifizierungszustand
└── assets/ – Bilder, Styles

--- 
## Haupt-Komponenten

### `LoginPage.jsx`
- Login-Formular
- Übergibt Login-Daten an API
- Speichert Token im AuthContext

### `DashboardPage.jsx`
- Zeigt alle Trips des eingeloggten Nutzers
- Button zum Erstellen eines neuen Trips

### `TripForm.jsx`
- Formular zur Erstellung oder Bearbeitung eines Trips
- Felder: Reisetyp, Datum, Preis, Transportmittel, Hotel, Meetings

### `TripDetail.jsx`
- Detaillierte Ansicht eines einzelnen Trips mit allen Teilkomponenten

## Zustandsverwaltung

- `AuthContext.jsx`: Speichert Login-Zustand und JWT
- Globale Nutzung über `useContext()`

## API-Verbindung

- In `services/api.js`
- Alle HTTP-Methoden (`GET`, `POST`, `PUT`, `DELETE`) implementiert

## Besonderheiten

- Reiseroutenfilterung (privat / geschäftlich)
- Validierung der Formulare mit eigenem State

