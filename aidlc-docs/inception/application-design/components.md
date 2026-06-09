# Komponenten -- Lernplattform fuer Vestibular

## Backend-Komponenten (Spring Boot -- Organisation nach Schicht)

### Controller (Praesentationsschicht)

| Komponente | Verantwortlichkeit |
|-----------|-------------------|
| AuthController | Endpunkte fuer Registrierung, Anmeldung, Abmeldung, Profil |
| ContentController | Endpunkte fuer Auflistung und Anzeige von Materialien |
| QuizController | Endpunkte fuer Auflistung, Ausfuehrung und Ergebnis von Quizzes |
| UploadController | Endpunkte fuer Material-Upload und Quiz-Generierung |
| FlashcardController | CRUD-Endpunkte fuer Karteikarten und Wiederholungssitzung |
| ProgressController | Endpunkte fuer Abfrage des woechentlichen Fortschritts |

### Services (Geschaeftsschicht)

| Komponente | Verantwortlichkeit |
|-----------|-------------------|
| AuthService | Authentifizierungslogik, Passwort-Hashing, Session-Validierung |
| ContentService | Logik fuer Suche und Aufzeichnung von Materialzugriffen |
| QuizService | Logik fuer Quiz-Ausfuehrung, Ergebnisberechnung, Verlaufsaufzeichnung |
| QuizGeneratorService | Logik fuer regelbasierte Fragengenerierung (Lueckentext, Wahr/Falsch) aus Text |
| FlashcardService | CRUD-Logik fuer Karteikarten und SM-2-Algorithmus fuer verteilte Wiederholung |
| ProgressService | Logik fuer Berechnung woechentlicher Metriken (Quizzes, Trefferquote, Zugriffe, Wiederholungen) |

### Repositories (Datenschicht)

| Komponente | Verantwortlichkeit |
|-----------|-------------------|
| UserRepository | CRUD fuer Benutzer |
| ContentRepository | Abfrage von Materialien nach Fachbereich |
| QuizRepository | Abfrage von Quizzes und Fragen nach Fachbereich |
| QuizResultRepository | Persistierung von Quiz-Ergebnissen |
| UploadedMaterialRepository | Persistierung von hochgeladenen Materialien des Studenten |
| GeneratedQuestionRepository | Persistierung von durch Upload generierten Fragen |
| FlashcardRepository | CRUD fuer Karteikarten mit Daten zur verteilten Wiederholung |
| ContentAccessRepository | Aufzeichnung von Materialzugriffen |

### Models (Domain-Schicht)

| Komponente | Verantwortlichkeit |
|-----------|-------------------|
| User | Benutzer-Entitaet (id, Name, E-Mail, passwordHash) |
| Content | Lernmaterial-Entitaet (id, Titel, Text, Fachbereich) |
| Quiz | Quiz-Entitaet (id, Titel, Fachbereich, Fragenliste) |
| Question | Fragen-Entitaet (id, Aufgabenstellung, Alternativen, Antwort, Erklaerung) |
| QuizResult | Quiz-Ergebnis (id, userId, quizId, Richtige, Gesamt, Datum) |
| UploadedMaterial | Hochgeladenes Material (id, userId, Text, Upload-Datum) |
| GeneratedQuestion | Generierte Frage (id, materialId, Typ, Aufgabenstellung, Antwort) |
| Flashcard | Karteikarte (id, userId, Vorderseite, Rueckseite, Fachbereich, SM-2-Daten) |
| ContentAccess | Zugriffsdatensatz (id, userId, contentId, Zugriffsdatum) |

---

## Frontend-Komponenten (React CRA -- Organisation nach Typ)

### Seiten

| Komponente | Verantwortlichkeit |
|-----------|-------------------|
| LoginPage | Anmeldebildschirm |
| RegisterPage | Registrierungsbildschirm |
| HomePage | Hauptseite mit Inhalten nach Fachbereich |
| ContentPage | Anzeige einzelner Materialien |
| QuizListPage | Liste von Quizzes nach Fachbereich |
| QuizPage | Quiz-Ausfuehrung (Frage fuer Frage) |
| QuizResultPage | Endergebnis des Quiz |
| FlashcardListPage | Liste der Karteikarten des Benutzers |
| FlashcardReviewPage | Wiederholungssitzung mit verteilter Wiederholung |
| UploadPage | Material-Upload und Anzeige generierter Quizzes |
| ProfilePage | Profil mit Fortschritts-Dashboard |

### Komponenten (Wiederverwendbar)

| Komponente | Verantwortlichkeit |
|-----------|-------------------|
| Sidebar | Seitennavigationsmenue |
| ContentCard | Material-Vorschaukarte |
| QuestionCard | Fragenkarte mit Alternativen |
| FlashcardCard | Flip-Karte (Vorderseite/Rueckseite) |
| ProgressCounter | Einzelner Metrik-Zaehler |
| DisciplineFilter | Filter nach Fachbereich (4 ENEM-Bereiche) |
| ProtectedRoute | Wrapper fuer authentifizierte Routen |
| LoadingSpinner | Ladeindikator |
| ErrorMessage | Anzeige von Fehlermeldungen |

### Hooks

| Komponente | Verantwortlichkeit |
|-----------|-------------------|
| useAuth | Authentifizierungsverwaltung (Anmeldung, Abmeldung, Benutzerstatus) |
| useApi | Wrapper fuer HTTP-Aufrufe mit Fehlerbehandlung |
| useQuiz | Status und Logik der Quiz-Ausfuehrung |
| useFlashcardReview | Status und Logik der SM-2-Wiederholungssitzung |
| useProgress | Abruf und Caching von Fortschrittsdaten |

### Services (API-Aufrufe)

| Komponente | Verantwortlichkeit |
|-----------|-------------------|
| authService | Aufrufe an /api/users (Registrierung, Anmeldung, Abmeldung, Profil) |
| contentService | Aufrufe an /api/contents |
| quizService | Aufrufe an /api/quizzes, /api/quiz-results |
| uploadService | Aufrufe an /api/uploads, /api/generated-questions |
| flashcardService | Aufrufe an /api/flashcards |
| progressService | Aufrufe an /api/progress |
