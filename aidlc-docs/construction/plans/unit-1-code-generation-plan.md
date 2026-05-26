# Code Generation Plan — Unit 1: Core de Estudo

## Unit Context
- **Stories**: US-01 (Cadastro), US-02 (Login/Logout), US-03 (Conteúdo), US-04 (Quizzes), US-08 (Navegação)
- **Type**: Greenfield monolith (backend/ + frontend/ directories)
- **Workspace Root**: /Users/mariamlj/AI-DLC_App
- **Code Location**: `backend/` (Spring Boot) + `frontend/` (React CRA)

## Dependencies
- Nenhuma (Unit 1 é a primeira, sem dependências externas)

## Tech Stack Summary
- Java 21, Spring Boot 3.3.x, Maven, Spring Data JPA, SQLite, SLF4J+Logback
- React 18, CRA, React Router 6, react-i18next
- Tests: JUnit 5 + jqwik | Jest + fast-check

---

## Generation Steps

### Step 1: Backend Project Setup
- [x] Create Maven project structure (pom.xml, src/main/java, src/main/resources, src/test/java)
- [x] Configure pom.xml with all dependencies (Spring Boot, JPA, SQLite, Security, jqwik, etc.)
- [x] Create application.properties (SQLite config, server port, logging)
- [x] Create main Application class
- [x] Create data/ directory for SQLite file

### Step 2: Backend Models and Enums
- [x] Create Discipline enum
- [x] Create User entity (JPA annotations)
- [x] Create Content entity
- [x] Create Quiz entity
- [x] Create Question entity
- [x] Create QuizResult entity
- [x] Create ContentAccess entity

### Step 3: Backend DTOs
- [x] Create auth DTOs (RegisterDTO, LoginDTO, UserDTO)
- [x] Create content DTOs (ContentSummaryDTO, ContentDTO)
- [x] Create quiz DTOs (QuizSummaryDTO, QuizDTO, QuestionDTO, QuizSubmitDTO, AnswerCheckDTO, QuizResultResponseDTO)
- [x] Create error response DTO (ErrorResponseDTO)

### Step 4: Backend Repositories
- [x] Create UserRepository
- [x] Create ContentRepository
- [x] Create QuizRepository (with custom query for question count)
- [x] Create QuestionRepository
- [x] Create QuizResultRepository
- [x] Create ContentAccessRepository

### Step 5: Backend Security Components
- [x] Create SessionManager (ConcurrentHashMap-based)
- [x] Create BruteForceProtection component
- [x] Create CorrelationIdFilter
- [x] Create SecurityHeadersFilter
- [x] Create AuthenticationFilter
- [x] Create SecurityConfig (filter chain, public routes)
- [x] Create CorsConfig

### Step 6: Backend Services
- [x] Create AuthService (register, login, logout, getCurrentUser)
- [x] Create ContentService (findByDiscipline, findById with access tracking)
- [x] Create QuizService (findByDiscipline, findById, checkAnswer, submitResult)

### Step 7: Backend Controllers
- [x] Create AuthController (register, login, logout, getProfile)
- [x] Create ContentController (list, getById)
- [x] Create QuizController (list, getById, checkAnswer, submitResult)
- [x] Create GlobalExceptionHandler

### Step 8: Backend Seed Data
- [x] Create data.sql with seed content (materials for 4 disciplines)
- [x] Create seed quizzes with questions (2-3 per discipline, 10 questions each)
- [ ] Create DataSeeder (CommandLineRunner) for conditional seeding

### Step 9: Backend Unit Tests
- [ ] AuthService tests (register, login, brute-force, session)
- [ ] ContentService tests (list, view, access dedup)
- [ ] QuizService tests (scoring, answer check)
- [ ] PBT: password hash round-trip (jqwik)
- [ ] PBT: quiz scoring invariants (jqwik)
- [ ] PBT: content access idempotence (jqwik)

### Step 10: Frontend Project Setup
- [x] Create React App (CRA) in frontend/ directory
- [x] Install dependencies (react-router-dom, react-i18next, i18next, fast-check)
- [x] Configure package.json with exact versions
- [x] Setup i18n (index.js + pt-BR.json)
- [x] Setup proxy for API calls (package.json proxy or setupProxy.js)

### Step 11: Frontend Auth Layer
- [x] Create AuthContext and AuthProvider
- [x] Create useAuth hook
- [x] Create useApi hook (centralized fetch with error handling)
- [x] Create authService (API calls)
- [x] Create ProtectedRoute component
- [x] Create LoginPage
- [x] Create RegisterPage

### Step 12: Frontend Content Pages
- [x] Create contentService (API calls)
- [x] Create DisciplineFilter component
- [x] Create ContentCard component
- [x] Create HomePage (content listing with discipline filter)
- [x] Create ContentPage (material view)

### Step 13: Frontend Quiz Pages
- [x] Create quizService (API calls)
- [x] Create useQuiz hook (quiz execution state machine)
- [x] Create QuestionCard component (with feedback display)
- [x] Create QuizListPage
- [x] Create QuizPage (one question at a time, immediate feedback)
- [x] Create QuizResultPage

### Step 14: Frontend Layout and Navigation
- [x] Create Sidebar component (responsive)
- [x] Create LoadingSpinner component
- [x] Create ErrorMessage component
- [x] Create App.js with routing (React Router 6)
- [x] Create index.css (basic styling)

### Step 15: Frontend Unit Tests
- [ ] useAuth hook tests
- [ ] useQuiz hook tests
- [ ] QuestionCard component tests
- [ ] PBT: quiz state transitions (fast-check)
- [ ] PBT: form validation properties (fast-check)

### Step 16: Documentation and README
- [x] Create/update README.md with setup instructions
- [ ] Create aidlc-docs/construction/unit-1-core-de-estudo/code/code-summary.md

---

## Story Traceability

| Step | Stories Implemented |
|------|-------------------|
| Steps 1-5 | Infrastructure for US-01, US-02 |
| Step 6 (AuthService) | US-01, US-02 |
| Step 6 (ContentService) | US-03 |
| Step 6 (QuizService) | US-04 |
| Step 7 (AuthController) | US-01, US-02 |
| Step 7 (ContentController) | US-03 |
| Step 7 (QuizController) | US-04 |
| Step 8 | US-03, US-04 (seed data) |
| Step 11 | US-01, US-02 (frontend) |
| Step 12 | US-03 (frontend) |
| Step 13 | US-04 (frontend) |
| Step 14 | US-08 (navigation) |
