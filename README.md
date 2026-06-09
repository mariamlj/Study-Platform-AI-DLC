# Lernplattform fuer Vestibular

Webplattform fuer Vestibular-Studenten mit kuratierten Inhalten, Quizzes mit sofortigem Feedback, Karteikarten mit verteilter Wiederholung und Fortschritts-Dashboard.

Projekt entwickelt mit Unterstuetzung des **AI-DLC** (AI-assisted Development Life Cycle).

## Tech Stack

- **Backend**: Java 21 + Spring Boot 3.3 + Spring Data JPA + SQLite
- **Frontend**: React 18 + CRA + React Router 6 + react-i18next
- **Sicherheit**: Session-basierte Authentifizierung, BCrypt, Brute-Force-Schutz
- **Tests**: JUnit 5 + jqwik (PBT) · Jest + fast-check (PBT)

## Funktionen

- Registrierung und Anmeldung mit E-Mail/Passwort
- Inhaltskatalog nach Fachbereich (4 ENEM-Bereiche)
- Quizzes mit sofortigem Feedback (eine Frage auf einmal)
- Text-Upload mit automatischer Fragengenerierung
- Karteikarten mit verteilter Wiederholung (SM-2)
- Woechentliches Fortschritts-Dashboard
- Responsives Seitenmenue
- Internationalisierung (pt-BR)

## Ausfuehrung

Der Quellcode befindet sich in der beigefuegten ZIP-Datei. Nach dem Entpacken:

```bash
# Backend
cd backend
mvn spring-boot:run
# → http://localhost:8080

# Frontend
cd frontend
npm install
npm start
# → http://localhost:3000
```

**Voraussetzungen**: Java 21+, Maven 3.9+, Node.js 18+

**Demo-Benutzer**: demo@vestibular.com / 12345678

## Codestruktur (innerhalb der ZIP-Datei)

```
backend/
├── src/main/java/com/vestibular/app/
│   ├── controller/   # 6 REST-Controller
│   ├── service/      # 6 Services (Auth, Inhalt, Quiz, Generator, Karteikarten, Fortschritt)
│   ├── repository/   # 8 Repositories
│   ├── model/        # 9 JPA-Entitaeten
│   ├── dto/          # DTOs
│   └── config/       # Sicherheit, CORS, Session, Seed-Daten

frontend/
├── src/
│   ├── pages/        # 11 Seiten
│   ├── components/   # 8 wiederverwendbare Komponenten
│   ├── hooks/        # 4 Custom Hooks
│   ├── services/     # 6 API-Services
│   └── i18n/         # pt-BR
```

## Ueber AI-DLC

Der AI-DLC-Workflow hat die gesamte Entwicklung in 3 Phasen geleitet:

1. **Inception** -- Anforderungen, User Stories, Application Design, Zerlegung in 3 Einheiten
2. **Construction** -- Functional Design, NFR, Codegenerierung pro Einheit
3. **Build & Test** -- Build- und Testanweisungen

Vollstaendige Prozessdokumentation verfuegbar in `aidlc-docs/` innerhalb der ZIP-Datei.
