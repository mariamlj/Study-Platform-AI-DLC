# Services -- Lernplattform fuer Vestibular

## Service-Schicht-Uebersicht

Die Service-Schicht orchestriert die Geschaeftslogik zwischen Controllern und Repositories. Jeder Service ist fuer eine funktionale Domaene verantwortlich.

---

## Service-Definitionen

### AuthService
- **Verantwortlichkeit**: Authentifizierung, Registrierung und Sessions verwalten
- **Orchestrierung**: 
  - Registrierung: Daten validieren -> Passwort hashen -> User speichern -> Token zurueckgeben
  - Anmeldung: User nach E-Mail suchen -> Passwort validieren -> Session erstellen -> Token zurueckgeben
  - Abmeldung: Session invalidieren
- **Abhaengigkeiten**: UserRepository, PasswordEncoder, SessionManager

### ContentService
- **Verantwortlichkeit**: Zugang zu Lernmaterialien verwalten
- **Orchestrierung**:
  - Auflisten: Materialien nach Fachbereich im Repository suchen
  - Abrufen: Material nach ID suchen -> Zugriff aufzeichnen (ContentAccess) -> Material zurueckgeben
- **Abhaengigkeiten**: ContentRepository, ContentAccessRepository

### QuizService
- **Verantwortlichkeit**: Quiz-Ausfuehrung und Ergebnisse verwalten
- **Orchestrierung**:
  - Auflisten: Quizzes nach Fachbereich suchen
  - Abrufen: Quiz mit Fragen suchen
  - Einreichen: Antworten empfangen -> mit Loesung vergleichen -> Punktzahl berechnen -> Ergebnis speichern
- **Abhaengigkeiten**: QuizRepository, QuizResultRepository

### QuizGeneratorService
- **Verantwortlichkeit**: Automatisch Fragen aus Text generieren
- **Orchestrierung**:
  - Generieren: Text empfangen -> Saetze extrahieren -> fuer jeden Satz Lueckentext ODER Wahr/Falsch generieren -> Fragen speichern
  - Validierung: Text mindestens 50 Woerter
- **Abhaengigkeiten**: UploadedMaterialRepository, GeneratedQuestionRepository
- **Algorithmen**:
  - Lueckentext: Schluesselwort aus Satz auswaehlen -> durch Luecke ersetzen -> Antwort = entferntes Wort
  - Wahr/Falsch: Originalsatz verwenden (wahr) oder einen Fakt veraendern (falsch)

### FlashcardService
- **Verantwortlichkeit**: CRUD fuer Karteikarten und SM-2-Algorithmus fuer verteilte Wiederholung
- **Orchestrierung**:
  - CRUD: Standardoperationen mit Eigentuemer-Validierung (userId)
  - Wiederholungswarteschlange: Karten suchen wo nextReviewDate <= heute, nach Prioritaet sortiert
  - Wiederholung einreichen: quality (0-5) empfangen -> SM-2 anwenden -> interval, easeFactor, nextReviewDate aktualisieren
- **Abhaengigkeiten**: FlashcardRepository
- **SM-2-Algorithmus**:
  - Falls quality >= 3: interval = interval * easeFactor
  - Falls quality < 3: interval = 1 (Zuruecksetzen)
  - easeFactor = max(1.3, easeFactor + 0.1 - (5 - quality) * (0.08 + (5 - quality) * 0.02))
  - nextReviewDate = heute + interval Tage

### ProgressService
- **Verantwortlichkeit**: Woechentliche Fortschrittsmetriken berechnen
- **Orchestrierung**:
  - Woechentlich abrufen: Letzte 7 Tage abfragen -> abgeschlossene Quizzes zaehlen -> Trefferquote berechnen -> Inhaltszugriffe zaehlen -> wiederholte Karteikarten zaehlen
- **Abhaengigkeiten**: QuizResultRepository, ContentAccessRepository, FlashcardRepository

---

## Service-Interaktionen

```
Frontend (React)
    |
    | HTTP REST (JSON)
    v
Controller (Spring Boot)
    |
    | Methodenaufrufe
    v
Services (Geschaeftslogik)
    |
    | JPA/JDBC-Aufrufe
    v
Repositories (Datenzugriff)
    |
    | SQL
    v
SQLite-Datenbank
```

---

## DTOs (Data Transfer Objects)

### Auth-DTOs
| DTO | Felder |
|-----|--------|
| RegisterDTO | name, email, password |
| LoginDTO | email, password |
| UserDTO | id, name, email |
| TokenDTO | token, expiresAt |

### Inhalts-DTOs
| DTO | Felder |
|-----|--------|
| ContentSummaryDTO | id, title, discipline, createdAt |
| ContentDTO | id, title, body, discipline, createdAt |

### Quiz-DTOs
| DTO | Felder |
|-----|--------|
| QuizSummaryDTO | id, title, discipline, questionCount |
| QuizDTO | id, title, discipline, questions (Liste) |
| QuestionDTO | id, statement, options (A-E), correctAnswer, explanation |
| QuizResultDTO | quizId, answers (Map questionId -> selectedOption) |
| QuizResultResponseDTO | id, quizId, correctCount, totalCount, percentage, date |

### Upload-DTOs
| DTO | Felder |
|-----|--------|
| UploadedMaterialDTO | id, originalFilename, textContent, uploadDate |
| GeneratedQuestionDTO | id, type (CLOZE/TRUE_FALSE), statement, correctAnswer |

### Karteikarten-DTOs
| DTO | Felder |
|-----|--------|
| FlashcardCreateDTO | front, back, discipline |
| FlashcardUpdateDTO | front, back, discipline |
| FlashcardDTO | id, front, back, discipline, nextReviewDate, interval, easeFactor |
| ReviewDTO | quality (0-5) |

### Fortschritts-DTOs
| DTO | Felder |
|-----|--------|
| WeeklyProgressDTO | quizzesCompleted, correctRate, contentsAccessed, flashcardsReviewed, periodStart, periodEnd |
