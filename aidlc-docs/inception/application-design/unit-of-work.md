# Units of Work — Plataforma de Estudo para Vestibular

## Decomposition Strategy
- **Abordagem**: Feature vertical (full-stack) — cada unit implementa backend + frontend + testes
- **Ordem**: Valor primeiro — features que entregam mais valor ao estudante são implementadas antes
- **Quantidade**: 3 unidades de trabalho

---

## Unit 1: Core de Estudo (Conteúdo + Quizzes)

### Escopo
Implementa o fluxo principal de valor: estudante acessa conteúdo organizado por disciplina e pratica com quizzes recebendo feedback imediato. Inclui autenticação (pré-requisito técnico) e navegação (shell da aplicação).

### Componentes Backend
| Camada | Componentes |
|--------|------------|
| Controllers | AuthController, ContentController, QuizController |
| Services | AuthService, ContentService, QuizService |
| Repositories | UserRepository, ContentRepository, QuizRepository, QuizResultRepository, ContentAccessRepository |
| Models | User, Content, Quiz, Question, QuizResult, ContentAccess, Discipline (enum) |
| Config | SecurityConfig, CorsConfig, WebConfig, GlobalExceptionHandler |

### Componentes Frontend
| Tipo | Componentes |
|------|------------|
| Pages | LoginPage, RegisterPage, HomePage, ContentPage, QuizListPage, QuizPage, QuizResultPage |
| Components | Sidebar, ContentCard, QuestionCard, DisciplineFilter, ProtectedRoute, LoadingSpinner, ErrorMessage |
| Hooks | useAuth, useApi, useQuiz |
| Services | authService, contentService, quizService |

### Entregáveis
- Cadastro e login funcional
- Catálogo de conteúdo por disciplina (seed data)
- Quizzes com feedback imediato (seed data)
- Navegação com menu lateral responsivo
- Registro de acessos e resultados
- Seed data: materiais e quizzes para as 4 áreas ENEM

---

## Unit 2: Prática Personalizada (Upload + Flashcards)

### Escopo
Implementa as funcionalidades de personalização: estudante faz upload de material para gerar quizzes automaticamente e cria/revisa flashcards com repetição espaçada SM-2.

### Componentes Backend
| Camada | Componentes |
|--------|------------|
| Controllers | UploadController, FlashcardController |
| Services | QuizGeneratorService, FlashcardService |
| Repositories | UploadedMaterialRepository, GeneratedQuestionRepository, FlashcardRepository |
| Models | UploadedMaterial, GeneratedQuestion, Flashcard |

### Componentes Frontend
| Tipo | Componentes |
|------|------------|
| Pages | UploadPage, FlashcardListPage, FlashcardReviewPage |
| Components | FlashcardCard |
| Hooks | useFlashcardReview |
| Services | uploadService, flashcardService |

### Entregáveis
- Upload de texto com geração de questões (cloze + V/F)
- Execução de quiz gerado com feedback imediato
- CRUD completo de flashcards
- Sessão de revisão com algoritmo SM-2
- Fila de revisão diária (cards pendentes)

---

## Unit 3: Progresso e Polimento

### Escopo
Implementa o painel de progresso semanal e realiza polimento geral (i18n, acessibilidade, refinamentos de UX).

### Componentes Backend
| Camada | Componentes |
|--------|------------|
| Controllers | ProgressController |
| Services | ProgressService |
| Repositories | (usa repositories existentes: QuizResultRepository, ContentAccessRepository, FlashcardRepository) |

### Componentes Frontend
| Tipo | Componentes |
|------|------------|
| Pages | ProfilePage |
| Components | ProgressCounter |
| Hooks | useProgress |
| Services | progressService |
| i18n | Configuração react-i18next + pt-BR.json |

### Entregáveis
- Painel de progresso semanal (quizzes, acertos, acessos, revisões)
- Configuração i18n (pt-BR com estrutura para futuras línguas)
- Refinamentos de acessibilidade (contraste, alt text, navegação por teclado)
- Polimento de UX (loading states, error handling, responsividade)

---

## Code Organization (Greenfield)

### Estrutura de Diretórios do Projeto
```
/Users/mariamlj/AI-DLC_App/
+-- backend/                          # Spring Boot application
|   +-- pom.xml
|   +-- src/main/java/com/vestibular/app/
|   +-- src/main/resources/
|   +-- src/test/java/com/vestibular/app/
+-- frontend/                         # React CRA application
|   +-- package.json
|   +-- src/
|   +-- public/
+-- aidlc-docs/                       # Documentation only
+-- vision.md
+-- README.md
```

### Convenções
- Backend: Maven project, Java 17+, Spring Boot 3.x
- Frontend: CRA, JavaScript, npm
- Banco: SQLite file em `backend/data/vestibular.db`
- Testes: colocados junto ao código (src/test/ no backend, __tests__/ ou .test.js no frontend)
