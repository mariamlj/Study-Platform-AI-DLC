# Components — Plataforma de Estudo para Vestibular

## Backend Components (Spring Boot — organização por camada)

### Controllers (Camada de Apresentação)

| Componente | Responsabilidade |
|-----------|-----------------|
| AuthController | Endpoints de cadastro, login, logout, perfil |
| ContentController | Endpoints de listagem e visualização de materiais |
| QuizController | Endpoints de listagem, execução e resultado de quizzes |
| UploadController | Endpoints de upload de material e geração de quiz |
| FlashcardController | Endpoints CRUD de flashcards e sessão de revisão |
| ProgressController | Endpoints de consulta de progresso semanal |

### Services (Camada de Negócio)

| Componente | Responsabilidade |
|-----------|-----------------|
| AuthService | Lógica de autenticação, hashing de senha, validação de sessão |
| ContentService | Lógica de busca e registro de acesso a materiais |
| QuizService | Lógica de execução de quiz, cálculo de resultado, registro de histórico |
| QuizGeneratorService | Lógica de geração de questões por regras (cloze, V/F) a partir de texto |
| FlashcardService | Lógica CRUD de flashcards e algoritmo SM-2 de repetição espaçada |
| ProgressService | Lógica de cálculo de métricas semanais (quizzes, acertos, acessos, revisões) |

### Repositories (Camada de Dados)

| Componente | Responsabilidade |
|-----------|-----------------|
| UserRepository | CRUD de usuários |
| ContentRepository | Consulta de materiais por disciplina |
| QuizRepository | Consulta de quizzes e questões por disciplina |
| QuizResultRepository | Persistência de resultados de quizzes |
| UploadedMaterialRepository | Persistência de materiais enviados pelo estudante |
| GeneratedQuestionRepository | Persistência de questões geradas por upload |
| FlashcardRepository | CRUD de flashcards com dados de repetição espaçada |
| ContentAccessRepository | Registro de acessos a materiais |

### Models (Camada de Domínio)

| Componente | Responsabilidade |
|-----------|-----------------|
| User | Entidade de usuário (id, nome, email, passwordHash) |
| Content | Entidade de material de estudo (id, título, texto, disciplina) |
| Quiz | Entidade de quiz (id, título, disciplina, lista de questões) |
| Question | Entidade de questão (id, enunciado, alternativas, resposta, explicação) |
| QuizResult | Resultado de quiz (id, userId, quizId, acertos, total, data) |
| UploadedMaterial | Material enviado (id, userId, texto, dataUpload) |
| GeneratedQuestion | Questão gerada (id, materialId, tipo, enunciado, resposta) |
| Flashcard | Flashcard (id, userId, frente, verso, disciplina, dados SM-2) |
| ContentAccess | Registro de acesso (id, userId, contentId, dataAcesso) |

---

## Frontend Components (React CRA — organização por tipo)

### Pages

| Componente | Responsabilidade |
|-----------|-----------------|
| LoginPage | Tela de login |
| RegisterPage | Tela de cadastro |
| HomePage | Página principal com conteúdo por disciplina |
| ContentPage | Visualização de material individual |
| QuizListPage | Lista de quizzes por disciplina |
| QuizPage | Execução de quiz (questão a questão) |
| QuizResultPage | Resultado final do quiz |
| FlashcardListPage | Lista de flashcards do usuário |
| FlashcardReviewPage | Sessão de revisão com repetição espaçada |
| UploadPage | Upload de material e visualização de quizzes gerados |
| ProfilePage | Perfil com painel de progresso |

### Components (Reutilizáveis)

| Componente | Responsabilidade |
|-----------|-----------------|
| Sidebar | Menu lateral de navegação |
| ContentCard | Card de preview de material |
| QuestionCard | Card de questão com alternativas |
| FlashcardCard | Card flip (frente/verso) |
| ProgressCounter | Contador individual de métrica |
| DisciplineFilter | Filtro por disciplina (4 áreas ENEM) |
| ProtectedRoute | Wrapper de rota autenticada |
| LoadingSpinner | Indicador de carregamento |
| ErrorMessage | Exibição de mensagens de erro |

### Hooks

| Componente | Responsabilidade |
|-----------|-----------------|
| useAuth | Gerenciamento de autenticação (login, logout, user state) |
| useApi | Wrapper para chamadas HTTP com tratamento de erro |
| useQuiz | Estado e lógica de execução de quiz |
| useFlashcardReview | Estado e lógica de sessão de revisão SM-2 |
| useProgress | Busca e cache de dados de progresso |

### Services (API calls)

| Componente | Responsabilidade |
|-----------|-----------------|
| authService | Chamadas para /api/users (register, login, logout, profile) |
| contentService | Chamadas para /api/contents |
| quizService | Chamadas para /api/quizzes, /api/quiz-results |
| uploadService | Chamadas para /api/uploads, /api/generated-questions |
| flashcardService | Chamadas para /api/flashcards |
| progressService | Chamadas para /api/progress |
