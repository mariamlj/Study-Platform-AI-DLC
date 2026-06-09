# Application Design -- Lernplattform fuer Vestibular (Konsolidiert)

## Architektur-Uebersicht

```
+-------------------+          +-------------------+          +--------+
|   Frontend        |  HTTP    |   Backend         |  JDBC    | SQLite |
|   React (CRA)     | -------> |   Spring Boot     | -------> |  .db   |
|   JavaScript      |  REST    |   Java            |          |        |
+-------------------+          +-------------------+          +--------+
     Port 3000                      Port 8080                   File
```

### Architekturentscheidungen

| Entscheidung | Wahl | Begruendung |
|-------------|------|-------------|
| Backend-Pakete | Nach Schicht (controller/service/repository/model) | Klassisches Spring Boot-Muster, einfach fuer MVP |
| API-Stil | REST nach Ressource | Einfach, vorhersagbar, leicht testbar |
| Frontend-State | Native useState/useContext | Keine zusaetzliche Abhaengigkeit, ausreichend fuer MVP |
| Frontend-Struktur | Nach Typ (components/pages/hooks/services/utils) | Klare und vertraute Organisation |
| Verteilte Wiederholung | Vereinfachtes SM-2 | Bewaehrter Algorithmus (Anki), gutes Verhaeltnis Komplexitaet/Ergebnis |

---

## Backend (Spring Boot)

### Paketstruktur
```
com.vestibular.app/
+-- controller/
|   +-- AuthController.java
|   +-- ContentController.java
|   +-- QuizController.java
|   +-- UploadController.java
|   +-- FlashcardController.java
|   +-- ProgressController.java
+-- service/
|   +-- AuthService.java
|   +-- ContentService.java
|   +-- QuizService.java
|   +-- QuizGeneratorService.java
|   +-- FlashcardService.java
|   +-- ProgressService.java
+-- repository/
|   +-- UserRepository.java
|   +-- ContentRepository.java
|   +-- QuizRepository.java
|   +-- QuizResultRepository.java
|   +-- UploadedMaterialRepository.java
|   +-- GeneratedQuestionRepository.java
|   +-- FlashcardRepository.java
|   +-- ContentAccessRepository.java
+-- model/
|   +-- User.java
|   +-- Content.java
|   +-- Quiz.java
|   +-- Question.java
|   +-- QuizResult.java
|   +-- UploadedMaterial.java
|   +-- GeneratedQuestion.java
|   +-- Flashcard.java
|   +-- ContentAccess.java
|   +-- Discipline.java (Enum)
+-- dto/
|   +-- (DTOs nach Domain)
+-- config/
|   +-- SecurityConfig.java
|   +-- CorsConfig.java
|   +-- WebConfig.java
+-- exception/
|   +-- GlobalExceptionHandler.java
```

### Schichten und Verantwortlichkeiten
- **Controller**: Eingabevalidierung, DTO-Model-Konvertierung, HTTP-Statuscodes
- **Service**: Geschaeftslogik, Orchestrierung, Domain-Regeln
- **Repository**: Datenzugriff (Spring Data JPA / JDBC)
- **Model**: Domain-Entitaeten (JPA Entities)
- **DTO**: Transferobjekte (Request/Response)
- **Config**: Sicherheits-, CORS-, Web-Konfigurationen
- **Exception**: Globale Fehlerbehandlung

---

## Frontend (React CRA)

### Verzeichnisstruktur
```
src/
+-- pages/
|   +-- LoginPage.js
|   +-- RegisterPage.js
|   +-- HomePage.js
|   +-- ContentPage.js
|   +-- QuizListPage.js
|   +-- QuizPage.js
|   +-- QuizResultPage.js
|   +-- FlashcardListPage.js
|   +-- FlashcardReviewPage.js
|   +-- UploadPage.js
|   +-- ProfilePage.js
+-- components/
|   +-- Sidebar.js
|   +-- ContentCard.js
|   +-- QuestionCard.js
|   +-- FlashcardCard.js
|   +-- ProgressCounter.js
|   +-- DisciplineFilter.js
|   +-- ProtectedRoute.js
|   +-- LoadingSpinner.js
|   +-- ErrorMessage.js
+-- hooks/
|   +-- useAuth.js
|   +-- useApi.js
|   +-- useQuiz.js
|   +-- useFlashcardReview.js
|   +-- useProgress.js
+-- services/
|   +-- authService.js
|   +-- contentService.js
|   +-- quizService.js
|   +-- uploadService.js
|   +-- flashcardService.js
|   +-- progressService.js
+-- utils/
|   +-- constants.js
|   +-- validators.js
+-- i18n/
|   +-- index.js
|   +-- pt-BR.json
+-- App.js
+-- index.js
```

---

## API-Endpunkte (17 Endpunkte)

| # | Methode | Endpunkt | Auth | Beschreibung |
|---|---------|----------|------|--------------|
| 1 | POST | /api/users/register | Nein | Registrierung |
| 2 | POST | /api/users/login | Nein | Anmeldung |
| 3 | POST | /api/users/logout | Ja | Abmeldung |
| 4 | GET | /api/users/me | Ja | Profil |
| 5 | GET | /api/contents | Ja | Materialien auflisten |
| 6 | GET | /api/contents/:id | Ja | Material anzeigen |
| 7 | GET | /api/quizzes | Ja | Quizzes auflisten |
| 8 | GET | /api/quizzes/:id | Ja | Quiz anzeigen |
| 9 | POST | /api/quiz-results | Ja | Ergebnis einreichen |
| 10 | POST | /api/uploads | Ja | Material hochladen |
| 11 | GET | /api/uploads | Ja | Meine Uploads auflisten |
| 12 | GET | /api/uploads/:id/quiz | Ja | Generiertes Quiz |
| 13 | POST | /api/flashcards | Ja | Karteikarte erstellen |
| 14 | GET | /api/flashcards | Ja | Karteikarten auflisten |
| 15 | PUT | /api/flashcards/:id | Ja | Karteikarte aktualisieren |
| 16 | DELETE | /api/flashcards/:id | Ja | Karteikarte loeschen |
| 17 | GET | /api/flashcards/review | Ja | Wiederholungswarteschlange |
| 18 | POST | /api/flashcards/:id/review | Ja | Wiederholung einreichen |
| 19 | GET | /api/progress/weekly | Ja | Woechentlicher Fortschritt |

---

## SM-2-Algorithmus (Verteilte Wiederholung)

### Parameter pro Karteikarte
- **interval**: Tage bis zur naechsten Wiederholung (Anfangswert: 1)
- **easeFactor**: Leichtigkeitsfaktor (Anfangswert: 2.5, Minimum: 1.3)
- **repetitions**: Anzahl aufeinanderfolgender Wiederholungen mit quality >= 3
- **nextReviewDate**: Datum der naechsten Wiederholung

### Formel
```
Falls quality >= 3 (akzeptable Antwort):
  Falls repetitions == 0: interval = 1
  Falls repetitions == 1: interval = 6
  Sonst: interval = interval * easeFactor
  repetitions++

Falls quality < 3 (schlechte Antwort):
  repetitions = 0
  interval = 1

easeFactor = easeFactor + (0.1 - (5 - quality) * (0.08 + (5 - quality) * 0.02))
easeFactor = max(1.3, easeFactor)

nextReviewDate = heute + interval Tage
```

---

## Referenzen
- Details: [components.md](components.md)
- Methoden: [component-methods.md](component-methods.md)
- Services: [services.md](services.md)
- Abhaengigkeiten: [component-dependency.md](component-dependency.md)
