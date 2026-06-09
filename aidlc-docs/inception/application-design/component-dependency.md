# Komponentenabhaengigkeiten -- Lernplattform fuer Vestibular

## Backend-Abhaengigkeitsmatrix

### Controller -> Service-Abhaengigkeiten

| Controller | Abhaengig von |
|-----------|--------------|
| AuthController | AuthService |
| ContentController | ContentService |
| QuizController | QuizService |
| UploadController | QuizGeneratorService |
| FlashcardController | FlashcardService |
| ProgressController | ProgressService |

### Service -> Repository-Abhaengigkeiten

| Service | Abhaengig von |
|---------|--------------|
| AuthService | UserRepository |
| ContentService | ContentRepository, ContentAccessRepository |
| QuizService | QuizRepository, QuizResultRepository |
| QuizGeneratorService | UploadedMaterialRepository, GeneratedQuestionRepository |
| FlashcardService | FlashcardRepository |
| ProgressService | QuizResultRepository, ContentAccessRepository, FlashcardRepository |

### Service-uebergreifende Abhaengigkeiten
- Keine direkte Abhaengigkeit zwischen Services (jeder Service ist unabhaengig)
- ProgressService fragt Daten aus mehreren Repositories ab, haengt aber nicht von anderen Services ab

---

## Frontend-Abhaengigkeitsmatrix

### Seite -> Hook-Abhaengigkeiten

| Seite | Verwendete Hooks |
|-------|-----------------|
| LoginPage | useAuth |
| RegisterPage | useAuth |
| HomePage | useApi |
| ContentPage | useApi |
| QuizListPage | useApi |
| QuizPage | useQuiz, useApi |
| QuizResultPage | useApi |
| FlashcardListPage | useApi |
| FlashcardReviewPage | useFlashcardReview, useApi |
| UploadPage | useApi |
| ProfilePage | useProgress, useAuth |

### Seite -> Komponenten-Abhaengigkeiten

| Seite | Verwendete Komponenten |
|-------|----------------------|
| HomePage | Sidebar, ContentCard, DisciplineFilter |
| ContentPage | Sidebar |
| QuizListPage | Sidebar, DisciplineFilter |
| QuizPage | Sidebar, QuestionCard |
| QuizResultPage | Sidebar |
| FlashcardListPage | Sidebar, FlashcardCard |
| FlashcardReviewPage | Sidebar, FlashcardCard |
| UploadPage | Sidebar |
| ProfilePage | Sidebar, ProgressCounter |
| Alle authentifizierten Seiten | ProtectedRoute |

### Hook -> Service-Abhaengigkeiten

| Hook | API-Service |
|------|------------|
| useAuth | authService |
| useQuiz | quizService |
| useFlashcardReview | flashcardService |
| useProgress | progressService |

---

## Frontend <-> Backend-Kommunikation

### API-Vertragszusammenfassung

```
Frontend (React)          Backend (Spring Boot)
─────────────────         ─────────────────────
authService        ──→    AuthController
  POST /api/users/register
  POST /api/users/login
  POST /api/users/logout
  GET  /api/users/me

contentService     ──→    ContentController
  GET  /api/contents?discipline=X
  GET  /api/contents/:id

quizService        ──→    QuizController
  GET  /api/quizzes?discipline=X
  GET  /api/quizzes/:id
  POST /api/quiz-results

uploadService      ──→    UploadController
  POST /api/uploads
  GET  /api/uploads
  GET  /api/uploads/:id/quiz

flashcardService   ──→    FlashcardController
  POST /api/flashcards
  GET  /api/flashcards
  PUT  /api/flashcards/:id
  DELETE /api/flashcards/:id
  GET  /api/flashcards/review
  POST /api/flashcards/:id/review

progressService    ──→    ProgressController
  GET  /api/progress/weekly
```

### Authentifizierungsablauf
```
1. Anmeldung: POST /api/users/login -> Token empfangen (HttpOnly-Cookie)
2. Authentifizierte Requests: Cookie automatisch gesendet
3. Backend: Interceptor validiert Session bei jedem Request
4. Abmeldung: POST /api/users/logout -> Session serverseitig invalidieren
```

### Datenfluss -- Quiz-Ausfuehrung
```
1. QuizListPage: GET /api/quizzes?discipline=X -> Liste von Quizzes
2. QuizPage: GET /api/quizzes/:id -> Quiz mit Fragen
3. Benutzer beantwortet Fragen (lokaler Zustand im useQuiz-Hook)
4. QuizPage: POST /api/quiz-results -> berechnetes Ergebnis
5. QuizResultPage: zeigt zurueckgegebenes Ergebnis an
```

### Datenfluss -- Karteikarten-Wiederholung (SM-2)
```
1. FlashcardReviewPage: GET /api/flashcards/review -> ausstehende Karten
2. Benutzer sieht Vorderseite -> umdrehen -> sieht Rueckseite -> bewertet (0-5)
3. POST /api/flashcards/:id/review -> SM-2 angewandt, Karte aktualisiert
4. Naechste Karte aus der Warteschlange (lokaler Zustand im useFlashcardReview-Hook)
5. Wenn Warteschlange leer -> Sitzung abgeschlossen
```

---

## Datenbank-Entitaetsbeziehungen

```
User (1) ──── (N) Flashcard
User (1) ──── (N) QuizResult
User (1) ──── (N) ContentAccess
User (1) ──── (N) UploadedMaterial

Content (1) ──── (N) ContentAccess
Quiz (1) ──── (N) Question
Quiz (1) ──── (N) QuizResult

UploadedMaterial (1) ──── (N) GeneratedQuestion

Discipline: Enum (LINGUAGENS, MATEMATICA, CIENCIAS_HUMANAS, CIENCIAS_NATUREZA)
```
