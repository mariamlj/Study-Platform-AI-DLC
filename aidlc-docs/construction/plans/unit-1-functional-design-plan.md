# Functional Design Plan -- Einheit 1: Lernkern

## Einheiten-Kontext
- **Stories**: US-01 (Registrierung), US-02 (Login/Logout), US-03 (Inhalte), US-04 (Quizzes), US-08 (Navigation)
- **Komponenten**: AuthController/Service, ContentController/Service, QuizController/Service
- **Umfang**: Authentifizierung, Inhaltskatalog, Quizzes mit Feedback, Navigation

---

## Klaerungsfragen

Bitte beantworten Sie die folgenden Fragen, indem Sie den Buchstaben der gewaehlten Option nach dem Tag [Answer] eintragen:

### Frage 1
Bezueglich der Authentifizierungssitzung, welcher Token-Mechanismus?

A) Session-basiert (HttpOnly-Cookie mit Session-ID, Zustand auf dem Server im Arbeitsspeicher)

B) JWT stateless (Token im HttpOnly-Cookie, kein Zustand auf dem Server)

C) JWT mit Refresh-Token (kurzer Access-Token + langer Refresh-Token)

X) Sonstiges (bitte nach dem Tag [Answer]: beschreiben)

[Answer]: A

### Frage 2
Bezueglich des Quiz-Formats, wie werden die Fragen dem Studenten praesentiert?

A) Alle Fragen auf einmal (Scroll-Seite) -- Student beantwortet alle und sendet am Ende ab

B) Eine Frage auf einmal (Wizard/Stepper) -- sofortiges Feedback nach jeder Frage

C) Eine Frage auf einmal -- Feedback erst am Ende (nachdem alle beantwortet sind)

X) Sonstiges (bitte nach dem Tag [Answer]: beschreiben)

[Answer]: B

### Frage 3
Bezueglich der initialen Seed-Daten, welches ungefaehre Volumen fuer das MVP?

A) Minimal -- 2-3 Materialien und 1 Quiz (5 Fragen) pro Fachbereich (Gesamt: ~8-12 Materialien, 4 Quizzes)

B) Moderat -- 5-8 Materialien und 2-3 Quizzes (10 Fragen je) pro Fachbereich (Gesamt: ~20-32 Materialien, 8-12 Quizzes)

C) Umfangreich -- 10+ Materialien und 5+ Quizzes pro Fachbereich (Gesamt: 40+ Materialien, 20+ Quizzes)

X) Sonstiges (bitte nach dem Tag [Answer]: beschreiben)

[Answer]: B

---

## Ausfuehrungsplan

### Phase 1: Domain-Entitaeten
- [x] Detaillierte Entitaeten definieren (User, Content, Quiz, Question, QuizResult, ContentAccess)
- [x] Attribute, Typen, Constraints und Validierungen definieren
- [x] Beziehungen und Kardinalitaeten definieren
- [x] In domain-entities.md dokumentieren

### Phase 2: Geschaeftsregeln
- [x] Authentifizierungsregeln (Registrierung, Login, Session, Validierungen)
- [x] Inhaltsregeln (Zugriff, Aufzeichnung von Aufrufen)
- [x] Quiz-Regeln (Ausfuehrung, Ergebnisberechnung, Feedback)
- [x] Eingabevalidierungsregeln
- [x] In business-rules.md dokumentieren

### Phase 3: Geschaeftslogik-Modell
- [x] Authentifizierungsablaeufe (Registrierung, Login, Logout, Session-Validierung)
- [x] Inhaltsablaeufe (Auflisten, Anzeigen, Zugriff aufzeichnen)
- [x] Quiz-Ablaeufe (Auflisten, Starten, Antworten, Absenden, Ergebnis)
- [x] Testbare Eigenschaften identifizieren (PBT-01)
- [x] In business-logic-model.md dokumentieren

### Phase 4: Frontend-Komponenten
- [x] Komponentenhierarchie pro Seite definieren
- [x] Props, State und Interaktionen definieren
- [x] Formularablaeufe und Validierung definieren
- [x] In frontend-components.md dokumentieren
