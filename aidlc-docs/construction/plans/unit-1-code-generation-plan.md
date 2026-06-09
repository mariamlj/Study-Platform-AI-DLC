# Code-Generierungsplan -- Einheit 1: Lernkern

## Einheiten-Kontext
- **Stories**: US-01 (Registrierung), US-02 (Login/Logout), US-03 (Inhalte), US-04 (Quizzes), US-08 (Navigation)
- **Typ**: Greenfield-Monolith (backend/ + frontend/ Verzeichnisse)
- **Workspace-Stammverzeichnis**: /Users/mariamlj/AI-DLC_App
- **Code-Ablage**: `backend/` (Spring Boot) + `frontend/` (React CRA)

## Abhaengigkeiten
- Keine (Einheit 1 ist die erste, ohne externe Abhaengigkeiten)

## Tech-Stack-Zusammenfassung
- Java 21, Spring Boot 3.3.x, Maven, Spring Data JPA, SQLite, SLF4J+Logback
- React 18, CRA, React Router 6, react-i18next
- Tests: JUnit 5 + jqwik | Jest + fast-check

---

## Generierungsschritte

### Schritt 1: Backend-Projektsetup
- [x] Maven-Projektstruktur erstellen (pom.xml, src/main/java, src/main/resources, src/test/java)
- [x] pom.xml mit allen Abhaengigkeiten konfigurieren (Spring Boot, JPA, SQLite, Security, jqwik, etc.)
- [x] application.properties erstellen (SQLite-Konfiguration, Server-Port, Logging)
- [x] Haupt-Application-Klasse erstellen
- [x] data/ Verzeichnis fuer SQLite-Datei erstellen

### Schritt 2: Backend-Models und Enums
- [x] Discipline-Enum erstellen
- [x] User-Entity erstellen (JPA-Annotationen)
- [x] Content-Entity erstellen
- [x] Quiz-Entity erstellen
- [x] Question-Entity erstellen
- [x] QuizResult-Entity erstellen
- [x] ContentAccess-Entity erstellen

### Schritt 3: Backend-DTOs
- [x] Auth-DTOs erstellen (RegisterDTO, LoginDTO, UserDTO)
- [x] Inhalts-DTOs erstellen (ContentSummaryDTO, ContentDTO)
- [x] Quiz-DTOs erstellen (QuizSummaryDTO, QuizDTO, QuestionDTO, QuizSubmitDTO, AnswerCheckDTO, QuizResultResponseDTO)
- [x] Fehlerantwort-DTO erstellen (ErrorResponseDTO)

### Schritt 4: Backend-Repositories
- [x] UserRepository erstellen
- [x] ContentRepository erstellen
- [x] QuizRepository erstellen (mit benutzerdefinierter Query fuer Fragenanzahl)
- [x] QuestionRepository erstellen
- [x] QuizResultRepository erstellen
- [x] ContentAccessRepository erstellen

### Schritt 5: Backend-Sicherheitskomponenten
- [x] SessionManager erstellen (ConcurrentHashMap-basiert)
- [x] BruteForceProtection-Komponente erstellen
- [x] CorrelationIdFilter erstellen
- [x] SecurityHeadersFilter erstellen
- [x] AuthenticationFilter erstellen
- [x] SecurityConfig erstellen (Filterkette, oeffentliche Routen)
- [x] CorsConfig erstellen

### Schritt 6: Backend-Services
- [x] AuthService erstellen (register, login, logout, getCurrentUser)
- [x] ContentService erstellen (findByDiscipline, findById mit Zugriffsverfolgung)
- [x] QuizService erstellen (findByDiscipline, findById, checkAnswer, submitResult)

### Schritt 7: Backend-Controller
- [x] AuthController erstellen (register, login, logout, getProfile)
- [x] ContentController erstellen (list, getById)
- [x] QuizController erstellen (list, getById, checkAnswer, submitResult)
- [x] GlobalExceptionHandler erstellen

### Schritt 8: Backend-Seed-Daten
- [x] data.sql mit Seed-Inhalten erstellen (Materialien fuer 4 Fachbereiche)
- [x] Seed-Quizzes mit Fragen erstellen (2-3 pro Fachbereich, 10 Fragen je)
- [ ] DataSeeder erstellen (CommandLineRunner) fuer bedingtes Seeding

### Schritt 9: Backend-Unit-Tests
- [ ] AuthService-Tests (Registrierung, Login, Brute-Force, Session)
- [ ] ContentService-Tests (Auflisten, Anzeigen, Zugriffs-Dedup)
- [ ] QuizService-Tests (Bewertung, Antwortpruefung)
- [ ] PBT: Passwort-Hash Round-Trip (jqwik)
- [ ] PBT: Quiz-Bewertungsinvarianten (jqwik)
- [ ] PBT: Inhaltszugriff-Idempotenz (jqwik)

### Schritt 10: Frontend-Projektsetup
- [x] React App erstellen (CRA) im frontend/ Verzeichnis
- [x] Abhaengigkeiten installieren (react-router-dom, react-i18next, i18next, fast-check)
- [x] package.json mit exakten Versionen konfigurieren
- [x] i18n einrichten (index.js + pt-BR.json)
- [x] Proxy fuer API-Aufrufe einrichten (package.json proxy oder setupProxy.js)

### Schritt 11: Frontend-Auth-Schicht
- [x] AuthContext und AuthProvider erstellen
- [x] useAuth-Hook erstellen
- [x] useApi-Hook erstellen (zentralisierter Fetch mit Fehlerbehandlung)
- [x] authService erstellen (API-Aufrufe)
- [x] ProtectedRoute-Komponente erstellen
- [x] LoginPage erstellen
- [x] RegisterPage erstellen

### Schritt 12: Frontend-Inhaltsseiten
- [x] contentService erstellen (API-Aufrufe)
- [x] DisciplineFilter-Komponente erstellen
- [x] ContentCard-Komponente erstellen
- [x] HomePage erstellen (Inhaltsliste mit Fachbereichsfilter)
- [x] ContentPage erstellen (Materialansicht)

### Schritt 13: Frontend-Quiz-Seiten
- [x] quizService erstellen (API-Aufrufe)
- [x] useQuiz-Hook erstellen (Quiz-Ausfuehrungszustandsmaschine)
- [x] QuestionCard-Komponente erstellen (mit Feedback-Anzeige)
- [x] QuizListPage erstellen
- [x] QuizPage erstellen (eine Frage auf einmal, sofortiges Feedback)
- [x] QuizResultPage erstellen

### Schritt 14: Frontend-Layout und Navigation
- [x] Sidebar-Komponente erstellen (responsiv)
- [x] LoadingSpinner-Komponente erstellen
- [x] ErrorMessage-Komponente erstellen
- [x] App.js mit Routing erstellen (React Router 6)
- [x] index.css erstellen (grundlegendes Styling)

### Schritt 15: Frontend-Unit-Tests
- [ ] useAuth-Hook-Tests
- [ ] useQuiz-Hook-Tests
- [ ] QuestionCard-Komponententests
- [ ] PBT: Quiz-Zustandsuebergaenge (fast-check)
- [ ] PBT: Formularvalidierungseigenschaften (fast-check)

### Schritt 16: Dokumentation und README
- [x] README.md mit Setup-Anweisungen erstellen/aktualisieren
- [ ] aidlc-docs/construction/unit-1-core-de-estudo/code/code-summary.md erstellen

---

## Story-Rueckverfolgbarkeit

| Schritt | Implementierte Stories |
|---------|----------------------|
| Schritte 1-5 | Infrastruktur fuer US-01, US-02 |
| Schritt 6 (AuthService) | US-01, US-02 |
| Schritt 6 (ContentService) | US-03 |
| Schritt 6 (QuizService) | US-04 |
| Schritt 7 (AuthController) | US-01, US-02 |
| Schritt 7 (ContentController) | US-03 |
| Schritt 7 (QuizController) | US-04 |
| Schritt 8 | US-03, US-04 (Seed-Daten) |
| Schritt 11 | US-01, US-02 (Frontend) |
| Schritt 12 | US-03 (Frontend) |
| Schritt 13 | US-04 (Frontend) |
| Schritt 14 | US-08 (Navigation) |
