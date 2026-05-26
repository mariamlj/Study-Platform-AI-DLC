# Services — Plataforma de Estudo para Vestibular

## Service Layer Overview

A camada de serviços orquestra a lógica de negócio entre controllers e repositories. Cada service é responsável por um domínio funcional.

---

## Service Definitions

### AuthService
- **Responsabilidade**: Gerenciar autenticação, registro e sessões
- **Orquestração**: 
  - Register: valida dados → hash senha → persiste User → retorna token
  - Login: busca User por email → valida senha → cria sessão → retorna token
  - Logout: invalida sessão
- **Dependências**: UserRepository, PasswordEncoder, SessionManager

### ContentService
- **Responsabilidade**: Gerenciar acesso a materiais de estudo
- **Orquestração**:
  - List: busca materiais por disciplina no repository
  - Get: busca material por ID → registra acesso (ContentAccess) → retorna material
- **Dependências**: ContentRepository, ContentAccessRepository

### QuizService
- **Responsabilidade**: Gerenciar execução de quizzes e resultados
- **Orquestração**:
  - List: busca quizzes por disciplina
  - Get: busca quiz com questões
  - Submit: recebe respostas → compara com gabarito → calcula score → persiste resultado
- **Dependências**: QuizRepository, QuizResultRepository

### QuizGeneratorService
- **Responsabilidade**: Gerar questões automaticamente a partir de texto
- **Orquestração**:
  - Generate: recebe texto → extrai sentenças → para cada sentença gera cloze OU V/F → persiste questões
  - Validação: texto mínimo 50 palavras
- **Dependências**: UploadedMaterialRepository, GeneratedQuestionRepository
- **Algoritmos**:
  - Cloze: seleciona palavra-chave da sentença → substitui por lacuna → resposta = palavra removida
  - V/F: usa sentença original (verdadeiro) ou modifica um fato (falso)

### FlashcardService
- **Responsabilidade**: CRUD de flashcards e algoritmo de repetição espaçada SM-2
- **Orquestração**:
  - CRUD: operações padrão com validação de ownership (userId)
  - Review Queue: busca cards onde nextReviewDate <= hoje, ordenados por prioridade
  - Submit Review: recebe quality (0-5) → aplica SM-2 → atualiza interval, easeFactor, nextReviewDate
- **Dependências**: FlashcardRepository
- **Algoritmo SM-2**:
  - Se quality >= 3: interval = interval * easeFactor
  - Se quality < 3: interval = 1 (reset)
  - easeFactor = max(1.3, easeFactor + 0.1 - (5 - quality) * (0.08 + (5 - quality) * 0.02))
  - nextReviewDate = hoje + interval dias

### ProgressService
- **Responsabilidade**: Calcular métricas de progresso semanal
- **Orquestração**:
  - Get Weekly: consulta últimos 7 dias → conta quizzes completados → calcula taxa de acerto → conta acessos a conteúdo → conta flashcards revisados
- **Dependências**: QuizResultRepository, ContentAccessRepository, FlashcardRepository

---

## Service Interactions

```
Frontend (React)
    |
    | HTTP REST (JSON)
    v
Controllers (Spring Boot)
    |
    | Method calls
    v
Services (Business Logic)
    |
    | JPA/JDBC calls
    v
Repositories (Data Access)
    |
    | SQL
    v
SQLite Database
```

---

## DTOs (Data Transfer Objects)

### Auth DTOs
| DTO | Campos |
|-----|--------|
| RegisterDTO | name, email, password |
| LoginDTO | email, password |
| UserDTO | id, name, email |
| TokenDTO | token, expiresAt |

### Content DTOs
| DTO | Campos |
|-----|--------|
| ContentSummaryDTO | id, title, discipline, createdAt |
| ContentDTO | id, title, body, discipline, createdAt |

### Quiz DTOs
| DTO | Campos |
|-----|--------|
| QuizSummaryDTO | id, title, discipline, questionCount |
| QuizDTO | id, title, discipline, questions (list) |
| QuestionDTO | id, statement, options (A-E), correctAnswer, explanation |
| QuizResultDTO | quizId, answers (map questionId → selectedOption) |
| QuizResultResponseDTO | id, quizId, correctCount, totalCount, percentage, date |

### Upload DTOs
| DTO | Campos |
|-----|--------|
| UploadedMaterialDTO | id, originalFilename, textContent, uploadDate |
| GeneratedQuestionDTO | id, type (CLOZE/TRUE_FALSE), statement, correctAnswer |

### Flashcard DTOs
| DTO | Campos |
|-----|--------|
| FlashcardCreateDTO | front, back, discipline |
| FlashcardUpdateDTO | front, back, discipline |
| FlashcardDTO | id, front, back, discipline, nextReviewDate, interval, easeFactor |
| ReviewDTO | quality (0-5) |

### Progress DTOs
| DTO | Campos |
|-----|--------|
| WeeklyProgressDTO | quizzesCompleted, correctRate, contentsAccessed, flashcardsReviewed, periodStart, periodEnd |
