# 📔 Wochenjournal – Projektverlauf & Zusammenarbeit

## 📅 Woche 1: 23. Mai bis 06. Juni 2025

In der ersten Phase der Umsetzung wurden sowohl technische als auch organisatorische Grundpfeiler des Projekts gelegt. Das Projektteam bestand aus **Lars Hostettler (L.H.)** und **Rasim Arzic (R.A.)**, die gemeinsam an der Fullstack-Applikation für Business Trips arbeiten.

### 🔧 Technischer Start & Aufgabenteilung

Aufgrund des kurzfristigen Ausfalls von R.A. zu Projektbeginn wurde die Kommunikation digital organisiert. In dieser Zeit:

- setzte **L.H.** das **Wiki** auf,
- begann mit der **Erstellung des Backends** (Spring Boot, Entity-Struktur, REST-API, Datenbankzugriff),
- strukturierte das Projekt nach dem **IPERKA-Modell**.

Parallel dazu übernahm **R.A.** die Verantwortung für das **Frontend**:
- Strukturierung mit React & Vite,
- Aufbau der Hauptseiten (Login, Dashboard, Trip-Form),
- Anbindung an die geplante REST-API mit Axios.

---

### 🔄 Gemeinsame Session am 06.06.2025

Heute wurde das Projekt auch erfolgreich bei **R.A. lokal lauffähig** gemacht.  
Wir haben gemeinsam:

- das Projektsetup (Docker, Skripte, IDE-Konfiguration) auf R.A.s Umgebung angepasst,
- bestehende technische Unterschiede bei der Ordnerstruktur überbrückt und behoben,
- das **Issue-Board überarbeitet und erweitert** (Backend & Frontend klar getrennt),
- **Prioritäten und Aufgabenteilung bis zur Endabgabe am 26.06.2025 festgelegt**.

Diese gemeinsame Planung war wichtig, um die verbleibenden Wochen strukturiert und effizient zu nutzen.

---

### 🔨 Fortschritt am 13.06.2025

Wir haben den Tag mit einer kurzen Besprechung begonnen und die Tagesaufgaben aufgeteilt.

- **L.H.** hat im **Backend**:
  - das **Erstellen, Bearbeiten und Löschen von Trips inkl. Hotelinformationen** umgesetzt,
  - eine Logik integriert, die das **Verhindern von Duplikaten** beim Anlegen eines Hotels sicherstellt,
  - mit der **Implementierung der Meetings-Funktionalität** begonnen (Erstellen, Lesen, Bearbeiten, Löschen).
    Aktuell ist jedoch nur ein Meeting speicherbar – bei weiteren Einträgen wird ein SQL-Duplikatsfehler ausgelöst, welcher noch nicht behoben werden konnte.

- **R.A.** hat im **Frontend**:
  - das **Trip-Formular aufgebaut und gestaltet**,
  - die zugehörigen **JavaScript-Dateien erstellt**, um Daten aus dem Backend per Fetch/Axios abzurufen.
  - das Formular um interaktive Elemente ergänzt, die abhängig von der Nutzerauswahl dynamisch eingeblendet werden.

Am Ende des Tages haben wir uns erneut abgesprochen, die **Ziele für die kommende Woche festgelegt** und das **Issue-Board aktualisiert** sowie priorisiert.

---

### 🔨 Fortschritt am 20.06.2025

Wir haben den heutigen Tag erneut mit einer kurzen Besprechung begonnen und die Aufgaben für den Tag und die kommende Woche aufgeteilt.

- **R.A.** hat im **Frontend**:
  - das **Formular für das Erstellen von Trips** weiter aufgebaut.
  - die zuvor bestehenden Autorisierungsprobleme im Zusammenspiel mit dem Backend erfolgreich behoben.

- **L.H.** hat im **Frontend**:
  - die **Sidebar angepasst**, und bereits Platzhalter für Meetings und weitere Ansichten vorzubereiten.  
  - die Meeting-Funktion im Backend so weit entwickelt, dass **Meetings erstellt, bearbeitet und gelöscht** werden können.  
  - die zugehörige **Fetch-Datei für Meetings im Frontend** erstellt – aktuell fehlt jedoch noch das Formular zur Anzeige und Interaktion mit Meetings im UI.

---

### 💎 Feinschliff am 26.06.2025 (Projektabgabe)

- **R.A.** und **L.H.** haben:
  - die gesamte Anwendung nochmals durchgetestet, um Funktionalität und Stabilität sicherzustellen.
  - den Code ausgelagert und bereinigt, um die Struktur klarer und wartungsfreundlicher zu gestalten.
  - das Wiki und die Dokumentation sorgfältig überprüft und ergänzt.

---

### 🧠 SCRUM-Ansatz in Kombination mit IPERKA

Obwohl das Projekt nur im Zweierteam realisiert wird, wurde ergänzend zum IPERKA-Vorgehen ein **SCRUM-ähnliches Issue-Board** eingeführt.  
In diesem Board werden alle Features als **User Stories** geführt und laufend in die Phasen *Geplant*, *In Progress*, *Testing*, *Review* und *Done* überführt.

Diese Struktur hilft uns, trotz der Teamgrösse eine **agile und nachvollziehbare Arbeitsweise** beizubehalten.

### 🐳 Docker & Entwicklungsumgebung

Die Datenbank wird lokal über **Docker-Container** betrieben, um eine reproduzierbare Umgebung sicherzustellen.

Das **Backend (Spring Boot)** sowie das **Frontend (React)** werden während der Entwicklung direkt über die jeweilige IDE gestartet, um effizient debuggen und entwickeln zu können.

---

> Die Zusammenarbeit basiert auf klarer Kommunikation, gegenseitiger Kontrolle der Arbeit und dem Streben nach sauberem Code auf beiden Seiten.
