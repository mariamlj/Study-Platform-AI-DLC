# Arbeitseinheiten -- Lernplattform fuer Vestibular

## Zerlegungsstrategie
- **Ansatz**: Feature-vertikaler Full-Stack -- jede Einheit implementiert Backend + Frontend + Tests
- **Reihenfolge**: Wert zuerst -- Features, die dem Studenten den meisten Wert liefern, werden zuerst implementiert
- **Anzahl**: 3 Arbeitseinheiten

---

## Einheit 1: Lernkern (Inhalte + Quizzes)

### Umfang
Implementiert den Hauptwertfluss: Student greift auf nach Fachbereich organisierte Inhalte zu und uebt mit Quizzes mit sofortigem Feedback. Beinhaltet Authentifizierung (technische Voraussetzung) und Navigation (Anwendungs-Shell).

### Backend-Komponenten
| Schicht | Komponenten |
|---------|------------|
| Controller | AuthController, ContentController, QuizController |
| Services | AuthService, ContentService, QuizService |
| Repositories | UserRepository, ContentRepository, QuizRepository, QuizResultRepository, ContentAccessRepository |
| Models | User, Content, Quiz, Question, QuizResult, ContentAccess, Discipline (Enum) |
| Config | SecurityConfig, CorsConfig, WebConfig, GlobalExceptionHandler |

### Frontend-Komponenten
| Typ | Komponenten |
|-----|------------|
| Seiten | LoginPage, RegisterPage, HomePage, ContentPage, QuizListPage, QuizPage, QuizResultPage |
| Komponenten | Sidebar, ContentCard, QuestionCard, DisciplineFilter, ProtectedRoute, LoadingSpinner, ErrorMessage |
| Hooks | useAuth, useApi, useQuiz |
| Services | authService, contentService, quizService |

### Lieferergebnisse
- Funktionierende Registrierung und Anmeldung
- Inhaltskatalog nach Fachbereich (Seed-Daten)
- Quizzes mit sofortigem Feedback (Seed-Daten)
- Navigation mit responsivem Seitenmenue
- Aufzeichnung von Zugriffen und Ergebnissen
- Seed-Daten: Materialien und Quizzes fuer die 4 ENEM-Bereiche

---

## Einheit 2: Personalisierte Uebung (Upload + Karteikarten)

### Umfang
Implementiert die Personalisierungsfunktionen: Student laedt Material hoch um automatisch Quizzes zu generieren und erstellt/wiederholt Karteikarten mit verteilter Wiederholung SM-2.

### Backend-Komponenten
| Schicht | Komponenten |
|---------|------------|
| Controller | UploadController, FlashcardController |
| Services | QuizGeneratorService, FlashcardService |
| Repositories | UploadedMaterialRepository, GeneratedQuestionRepository, FlashcardRepository |
| Models | UploadedMaterial, GeneratedQuestion, Flashcard |

### Frontend-Komponenten
| Typ | Komponenten |
|-----|------------|
| Seiten | UploadPage, FlashcardListPage, FlashcardReviewPage |
| Komponenten | FlashcardCard |
| Hooks | useFlashcardReview |
| Services | uploadService, flashcardService |

### Lieferergebnisse
- Text-Upload mit Fragengenerierung (Lueckentext + Wahr/Falsch)
- Ausfuehrung generierter Quizzes mit sofortigem Feedback
- Vollstaendiges CRUD fuer Karteikarten
- Wiederholungssitzung mit SM-2-Algorithmus
- Taegliche Wiederholungswarteschlange (ausstehende Karten)

---

## Einheit 3: Fortschritt und Feinschliff

### Umfang
Implementiert das woechentliche Fortschritts-Dashboard und fuehrt allgemeinen Feinschliff durch (i18n, Barrierefreiheit, UX-Verfeinerungen).

### Backend-Komponenten
| Schicht | Komponenten |
|---------|------------|
| Controller | ProgressController |
| Services | ProgressService |
| Repositories | (verwendet vorhandene Repositories: QuizResultRepository, ContentAccessRepository, FlashcardRepository) |

### Frontend-Komponenten
| Typ | Komponenten |
|-----|------------|
| Seiten | ProfilePage |
| Komponenten | ProgressCounter |
| Hooks | useProgress |
| Services | progressService |
| i18n | Konfiguration react-i18next + pt-BR.json |

### Lieferergebnisse
- Woechentliches Fortschritts-Dashboard (Quizzes, Trefferquote, Zugriffe, Wiederholungen)
- i18n-Konfiguration (pt-BR mit Struktur fuer zukuenftige Sprachen)
- Barrierefreiheits-Verfeinerungen (Kontrast, Alt-Text, Tastaturnavigation)
- UX-Feinschliff (Ladezustaende, Fehlerbehandlung, Responsivitaet)

---

## Code-Organisation (Greenfield)

### Projektverzeichnisstruktur
```
/Users/mariamlj/AI-DLC_App/
+-- backend/                          # Spring Boot-Anwendung
|   +-- pom.xml
|   +-- src/main/java/com/vestibular/app/
|   +-- src/main/resources/
|   +-- src/test/java/com/vestibular/app/
+-- frontend/                         # React CRA-Anwendung
|   +-- package.json
|   +-- src/
|   +-- public/
+-- aidlc-docs/                       # Nur Dokumentation
+-- vision.md
+-- README.md
```

### Konventionen
- Backend: Maven-Projekt, Java 17+, Spring Boot 3.x
- Frontend: CRA, JavaScript, npm
- Datenbank: SQLite-Datei in `backend/data/vestibular.db`
- Tests: neben dem Code platziert (src/test/ im Backend, __tests__/ oder .test.js im Frontend)
