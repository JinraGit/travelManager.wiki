# 📘 Business Trip App – Projektdokumentation

Willkommen im offiziellen Wiki zur Business Trip App. Dieses Projekt wird im Rahmen des Moduls 293 realisiert und basiert auf einem Fullstack-Ansatz mit **React (Frontend)** und **Spring Boot (Backend)**.

---

## 👥 Projektteam

| Name             | Rolle                | Funktion       |
|------------------|----------------------|----------------|
| Lars Hostettler  | Fullstack Entwickler | Frontend & Backend |
| Rasim Arzic      | Fullstack Entwickler | Frontend & Backend |

---

## 🚀 Ziel der Applikation

Die App soll es Benutzer:innen ermöglichen:
- ein Nutzerprofil auszuwählen
- Reisen als „**privat**“ oder „**geschäftlich**“ zu deklarieren
- **Flüge, Zugreisen, Mietwagen** mit Datum & Preis zu erfassen
- **Hotels und Meetings** mit Details zu verwalten
- CRUD-Operationen auf allen Ebenen durchzuführen

---

## 📌 IPERKA – Vorgehensmodell

### 1. **Informieren**
- Verständnis für Business Trips & Reiseverwaltung
- Analyse der Anforderungen aus dem PDF „BusinessTrips Frontend React-JSON BBW“
- Technologien: React, Spring Boot, REST API, JWT, CSS/Bootstrap

### 2. **Planen**
- **Projektstruktur definieren** (Frontend/Backend)
- Datenmodell/ER-Diagramm
- Use-Cases festlegen
- Git Repository vorbereiten
- Wiki-Struktur aufbauen

### 3. **Entscheiden**
- Authentifizierungsstrategie: JWT
- Datenpersistenz mit H2 (Dev), MySQL (Prod)
- REST API Struktur
- Komponentenstruktur (React)
- Arbeitsteilung im Team

### 4. **Realisieren**
- Entwicklung Backend: Entities → Repositories → Controller
- Entwicklung Frontend: Login → Dashboard → Trip-Verwaltung
- Testdaten einfügen
- Lokale Tests mit Postman und im Browser

### 5. **Kontrollieren**
- CRUD-Funktionalität prüfen
- Benutzeroberfläche testen (Responsiveness, Validierung)
- Datenübertragung analysieren
- Tokenbasierte Sicherheit testen

### 6. **Auswerten**
- Feedback einholen
- Code & Struktur reflektieren
- Wiki-Doku abschliessen
- Präsentation vorbereiten

---

## 📅 Zeitplan (Aktualisierbar)

| Datum       | Aufgabe                            | Status        |
|-------------|-------------------------------------|---------------|
| 30.05.2025  | IPERKA Planung & Setup              | ✅ Abgeschlossen |
| 31.05.2025  | Datenmodell / ER-Diagramm           | ⬜ Offen        |
| 01.06.2025  | Backend Grundstruktur (Spring Boot) | ✅ Abgeschlossen |
| 02.06.2025  | Frontend Grundstruktur (React)      | ✅ Abgeschlossen |
| 03.06.2025  | Erste API-Calls (Trips)             | ⬜ Offen        |
| 04.06.2025  | Authentifizierung (JWT)             | ✅ Abgeschlossen |
| 05.06.2025  | Validierung + Testen (Postman, UI)  | ⬜ Offen        |
| **06.06.2025** | **Zwischenabgabe / Review**         | ⬜ Offen        |

*(Weitere Einträge einfach in der Tabelle ergänzen.)*

---

## 📚 Dokumentation & Ressourcen

- [ER-Modell](./ER-Modell.md)
- [API-Spezifikation](./API.md)
- [Wireframes & Mockups](./Design.md)
- [Frontend Komponenten](./Frontend.md)
- [Backend Struktur](./Backend.md)
- [Testprotokolle](./Tests.md)

---

> Dieses Wiki wird fortlaufend aktualisiert.
