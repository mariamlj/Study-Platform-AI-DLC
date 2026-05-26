# Component Dependencies — Plataforma de Estudo para Vestibular

## Backend Dependency Matrix

### Controller → Service Dependencies

| Controller | Depends On |
|-----------|-----------|
| AuthController | AuthService |
| ContentController | ContentService |
| QuizController | QuizService |
| UploadController | QuizGeneratorService |
| FlashcardController | FlashcardService |
| ProgressController | ProgressService |

### Service → Repository Dependencies

| Service | Depends On |
|---------|-----------|
| AuthService | UserRepository |
| ContentService | ContentRepository, ContentAccessRepository |
| QuizService | QuizRepository, QuizResultRepository |
| QuizGeneratorService | UploadedMaterialRepository, GeneratedQuestionRepository |
| FlashcardService | FlashcardRepository |
| ProgressService | QuizResultRepository, ContentAccessRepository, FlashcardRepository |

### Cross-Service Dependencies
- Nenhuma dependência direta entre services (cada service é independente)
- ProgressService consulta dados de múltiplos repositories mas não depende de outros services

---

## Frontend Dependency Matrix

### Page → Hook Dependencies

| Page | Hooks Used |
|------|-----------|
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

### Page → Component Dependencies

| Page | Components Used |
|------|---------------|
| HomePage | Sidebar, ContentCard, DisciplineFilter |
| ContentPage | Sidebar |
| QuizListPage | Sidebar, DisciplineFilter |
| QuizPage | Sidebar, QuestionCard |
| QuizResultPage | Sidebar |
| FlashcardListPage | Sidebar, FlashcardCard |
| FlashcardReviewPage | Sidebar, FlashcardCard |
| UploadPage | Sidebar |
| ProfilePage | Sidebar, ProgressCounter |
| All authenticated pages | ProtectedRoute |

### Hook → Service Dependencies

| Hook | API Service |
|------|------------|
| useAuth | authService |
| useQuiz | quizService |
| useFlashcardReview | flashcardService |
| useProgress | progressService |

---

## Frontend ↔ Backend Communication

### API Contract Summary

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

### Authentication Flow
```
1. Login: POST /api/users/login → recebe token (cookie HttpOnly)
2. Requests autenticados: cookie enviado automaticamente
3. Backend: interceptor valida sessão em cada request
4. Logout: POST /api/users/logout → invalida sessão server-side
```

### Data Flow — Quiz Execution
```
1. QuizListPage: GET /api/quizzes?discipline=X → lista de quizzes
2. QuizPage: GET /api/quizzes/:id → quiz com questões
3. Usuário responde questões (estado local no useQuiz hook)
4. QuizPage: POST /api/quiz-results → resultado calculado
5. QuizResultPage: exibe resultado retornado
```

### Data Flow — Flashcard Review (SM-2)
```
1. FlashcardReviewPage: GET /api/flashcards/review → cards pendentes
2. Usuário vê frente → flip → vê verso → avalia (0-5)
3. POST /api/flashcards/:id/review → SM-2 aplicado, card atualizado
4. Próximo card da fila (estado local no useFlashcardReview hook)
5. Quando fila vazia → sessão completa
```

---

## Database Entity Relationships

```
User (1) ──── (N) Flashcard
User (1) ──── (N) QuizResult
User (1) ──── (N) ContentAccess
User (1) ──── (N) UploadedMaterial

Content (1) ──── (N) ContentAccess
Quiz (1) ──── (N) Question
Quiz (1) ──── (N) QuizResult

UploadedMaterial (1) ──── (N) GeneratedQuestion

Discipline: enum (LINGUAGENS, MATEMATICA, CIENCIAS_HUMANAS, CIENCIAS_NATUREZA)
```
