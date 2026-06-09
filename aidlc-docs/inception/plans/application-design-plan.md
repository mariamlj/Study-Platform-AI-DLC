# Application Design Plan -- Lernplattform fuer Vestibular

## Ziel
Uebergeordnete Komponenten, Schnittstellen, Services und Abhaengigkeiten der Anwendung definieren.

---

## Klaerungsfragen

Bitte beantworten Sie die folgenden Fragen, indem Sie den Buchstaben der gewaehlten Option nach dem Tag [Answer] eintragen:

### Frage 1
Bezueglich der Organisation des Spring Boot Backends, welches Paketmuster?

A) Nach Schicht (controller/, service/, repository/, model/) -- klassisches Muster

B) Nach Feature/Domain (auth/, content/, quiz/, flashcard/, progress/) -- jedes Feature hat interne Schichten

C) Hybrid -- Schichten auf oberster Ebene, aber Unterpakete nach Domain innerhalb von service/ und repository/

X) Sonstiges (bitte nach dem Tag [Answer]: beschreiben)

[Answer]: A

### Frage 2
Bezueglich der Frontend-Backend-Kommunikation, welches API-Muster?

A) Reines REST mit Endpunkten pro Ressource (GET /api/quizzes, POST /api/flashcards, etc.)

B) REST mit Gruppierung nach Domain (/api/auth/*, /api/content/*, /api/quiz/*, etc.)

C) GraphQL (flexible Abfragen, ein einzelner Endpunkt)

X) Sonstiges (bitte nach dem Tag [Answer]: beschreiben)

[Answer]: A

### Frage 3
Bezueglich des State-Managements im React Frontend, welcher Ansatz?

A) Native useState/useContext von React (keine externe Bibliothek)

B) Redux (zentraler globaler Store)

C) Zustand (leichtgewichtig, einfach, ohne Boilerplate)

D) React Query/TanStack Query (Fokus auf Server-State + Cache)

X) Sonstiges (bitte nach dem Tag [Answer]: beschreiben)

[Answer]: A

### Frage 4
Bezueglich der React-Komponentenstruktur, welche Organisation?

A) Nach Typ (components/, pages/, hooks/, services/, utils/)

B) Nach Feature (auth/, content/, quiz/, flashcard/, progress/ -- jeweils mit eigenen Komponenten)

C) Atomic Design (atoms/, molecules/, organisms/, templates/, pages/)

X) Sonstiges (bitte nach dem Tag [Answer]: beschreiben)

[Answer]: A

### Frage 5
Bezueglich des Algorithmus fuer verteilte Wiederholung bei Karteikarten, welche Basis?

A) Vereinfachtes SM-2 (Anki-Algorithmus -- Intervalle basierend auf Antwortqualitaet 0-5)

B) Leitner-System (Kaesten 1-5, richtig steigt auf, falsch zurueck zu Kasten 1)

C) Festes progressives Intervall (1 Tag -> 3 Tage -> 7 Tage -> 14 Tage -> 30 Tage)

X) Sonstiges (bitte nach dem Tag [Answer]: beschreiben)

[Answer]: A

---

## Ausfuehrungsplan

### Phase 1: Komponentenidentifikation
- [x] Backend-Komponenten identifizieren (Controller, Services, Repositories)
- [x] Frontend-Komponenten identifizieren (Seiten, Komponenten, Hooks)
- [x] Verantwortlichkeiten jeder Komponente definieren
- [x] In components.md dokumentieren

### Phase 2: Komponentenmethoden
- [x] Methoden/Endpunkte jedes Controllers definieren
- [x] Schnittstellen jedes Service definieren
- [x] Abfragen jedes Repository definieren
- [x] Frontend-Hooks und Hilfsfunktionen definieren
- [x] In component-methods.md dokumentieren

### Phase 3: Service-Schicht
- [x] Orchestrierungs-Services definieren
- [x] Datenfluesse zwischen Services abbilden
- [x] Kommunikationsvertraege definieren (DTOs)
- [x] In services.md dokumentieren

### Phase 4: Abhaengigkeiten
- [x] Abhaengigkeiten zwischen Backend-Komponenten abbilden
- [x] Abhaengigkeiten zwischen Frontend-Komponenten abbilden
- [x] Frontend-Backend-Kommunikation abbilden (API-Vertraege)
- [x] In component-dependency.md dokumentieren

### Phase 5: Konsolidierung
- [x] application-design.md mit allen konsolidierten Artefakten erstellen
- [x] Vollstaendigkeit und Konsistenz validieren
