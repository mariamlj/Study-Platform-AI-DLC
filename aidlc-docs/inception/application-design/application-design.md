# Application Design — Plataforma de Estudo para Vestibular (Consolidado)

## Visão Geral da Arquitetura

```
+-------------------+          +-------------------+          +--------+
|   Frontend        |  HTTP    |   Backend         |  JDBC    | SQLite |
|   React (CRA)     | -------> |   Spring Boot     | -------> |  .db   |
|   JavaScript      |  REST    |   Java            |          |        |
+-------------------+          +-------------------+          +--------+
     Port 3000                      Port 8080                   File
```

### Decisões Arquiteturais

| Decisão | Escolha | Justificativa |
|---------|---------|---------------|
| Backend packages | Por camada (controller/service/repository/model) | Padrão clássico Spring Boot, simples para MVP |
| API style | REST por recurso | Simples, previsível, fácil de testar |
| Frontend state | useState/useContext nativos | Sem dependência extra, suficiente para MVP |
| Frontend structure | Por tipo (components/pages/hooks/services/utils) | Organização clara e familiar |
| Spaced repetition | SM-2 simplificado | Algoritmo comprovado (Anki), boa relação complexidade/resultado |

---

## Backend (Spring Boot)

### Estrutura de Pacotes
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
|   +-- Discipline.java (enum)
+-- dto/
|   +-- (DTOs por domínio)
+-- config/
|   +-- SecurityConfig.java
|   +-- CorsConfig.java
|   +-- WebConfig.java
+-- exception/
|   +-- GlobalExceptionHandler.java
```

### Camadas e Responsabilidades
- **Controller**: Validação de input, conversão DTO ↔ Model, HTTP status codes
- **Service**: Lógica de negócio, orquestração, regras de domínio
- **Repository**: Acesso a dados (Spring Data JPA / JDBC)
- **Model**: Entidades de domínio (JPA entities)
- **DTO**: Objetos de transferência (request/response)
- **Config**: Configurações de segurança, CORS, web
- **Exception**: Tratamento global de erros

---

## Frontend (React CRA)

### Estrutura de Diretórios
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

## API Endpoints (17 endpoints)

| # | Method | Endpoint | Auth | Descrição |
|---|--------|----------|------|-----------|
| 1 | POST | /api/users/register | No | Cadastro |
| 2 | POST | /api/users/login | No | Login |
| 3 | POST | /api/users/logout | Yes | Logout |
| 4 | GET | /api/users/me | Yes | Perfil |
| 5 | GET | /api/contents | Yes | Listar materiais |
| 6 | GET | /api/contents/:id | Yes | Ver material |
| 7 | GET | /api/quizzes | Yes | Listar quizzes |
| 8 | GET | /api/quizzes/:id | Yes | Ver quiz |
| 9 | POST | /api/quiz-results | Yes | Submeter resultado |
| 10 | POST | /api/uploads | Yes | Upload material |
| 11 | GET | /api/uploads | Yes | Listar meus uploads |
| 12 | GET | /api/uploads/:id/quiz | Yes | Quiz gerado |
| 13 | POST | /api/flashcards | Yes | Criar flashcard |
| 14 | GET | /api/flashcards | Yes | Listar flashcards |
| 15 | PUT | /api/flashcards/:id | Yes | Atualizar flashcard |
| 16 | DELETE | /api/flashcards/:id | Yes | Deletar flashcard |
| 17 | GET | /api/flashcards/review | Yes | Fila de revisão |
| 18 | POST | /api/flashcards/:id/review | Yes | Submeter revisão |
| 19 | GET | /api/progress/weekly | Yes | Progresso semanal |

---

## Algoritmo SM-2 (Repetição Espaçada)

### Parâmetros por Flashcard
- **interval**: dias até próxima revisão (inicial: 1)
- **easeFactor**: fator de facilidade (inicial: 2.5, mínimo: 1.3)
- **repetitions**: número de revisões consecutivas com quality >= 3
- **nextReviewDate**: data da próxima revisão

### Fórmula
```
Se quality >= 3 (resposta aceitável):
  Se repetitions == 0: interval = 1
  Se repetitions == 1: interval = 6
  Senão: interval = interval * easeFactor
  repetitions++

Se quality < 3 (resposta ruim):
  repetitions = 0
  interval = 1

easeFactor = easeFactor + (0.1 - (5 - quality) * (0.08 + (5 - quality) * 0.02))
easeFactor = max(1.3, easeFactor)

nextReviewDate = hoje + interval dias
```

---

## Referências
- Detalhes: [components.md](components.md)
- Métodos: [component-methods.md](component-methods.md)
- Serviços: [services.md](services.md)
- Dependências: [component-dependency.md](component-dependency.md)
