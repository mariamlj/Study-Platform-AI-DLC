# Component Methods — Plataforma de Estudo para Vestibular

> **Nota**: Regras de negócio detalhadas serão definidas em Functional Design (CONSTRUCTION phase). Aqui estão as assinaturas de alto nível.

## Backend — Controllers

### AuthController
| Método | HTTP | Endpoint | Input | Output |
|--------|------|----------|-------|--------|
| register | POST | /api/users/register | RegisterDTO (nome, email, senha) | UserDTO |
| login | POST | /api/users/login | LoginDTO (email, senha) | TokenDTO |
| logout | POST | /api/users/logout | - (session cookie) | void |
| getProfile | GET | /api/users/me | - (auth header) | UserDTO |

### ContentController
| Método | HTTP | Endpoint | Input | Output |
|--------|------|----------|-------|--------|
| listByDiscipline | GET | /api/contents?discipline={d} | discipline (query param) | List of ContentSummaryDTO |
| getById | GET | /api/contents/{id} | id (path param) | ContentDTO |

### QuizController
| Método | HTTP | Endpoint | Input | Output |
|--------|------|----------|-------|--------|
| listByDiscipline | GET | /api/quizzes?discipline={d} | discipline (query param) | List of QuizSummaryDTO |
| getById | GET | /api/quizzes/{id} | id (path param) | QuizDTO (com questões) |
| submitResult | POST | /api/quiz-results | QuizResultDTO (quizId, respostas) | QuizResultResponseDTO |

### UploadController
| Método | HTTP | Endpoint | Input | Output |
|--------|------|----------|-------|--------|
| uploadMaterial | POST | /api/uploads | file (multipart) | UploadedMaterialDTO |
| listMyMaterials | GET | /api/uploads | - (auth) | List of UploadedMaterialDTO |
| getGeneratedQuiz | GET | /api/uploads/{id}/quiz | materialId (path) | List of GeneratedQuestionDTO |

### FlashcardController
| Método | HTTP | Endpoint | Input | Output |
|--------|------|----------|-------|--------|
| create | POST | /api/flashcards | FlashcardCreateDTO (frente, verso, disciplina) | FlashcardDTO |
| list | GET | /api/flashcards | - (auth) | List of FlashcardDTO |
| update | PUT | /api/flashcards/{id} | FlashcardUpdateDTO | FlashcardDTO |
| delete | DELETE | /api/flashcards/{id} | id (path) | void |
| getReviewQueue | GET | /api/flashcards/review | - (auth) | List of FlashcardDTO (pendentes) |
| submitReview | POST | /api/flashcards/{id}/review | ReviewDTO (quality: 0-5) | FlashcardDTO (atualizado) |

### ProgressController
| Método | HTTP | Endpoint | Input | Output |
|--------|------|----------|-------|--------|
| getWeeklyProgress | GET | /api/progress/weekly | - (auth) | WeeklyProgressDTO |

---

## Backend — Services

### AuthService
| Método | Input | Output | Propósito |
|--------|-------|--------|-----------|
| register(dto) | RegisterDTO | User | Criar usuário com senha hasheada |
| authenticate(dto) | LoginDTO | Token | Validar credenciais, gerar token/sessão |
| invalidateSession(token) | String | void | Encerrar sessão |
| getCurrentUser(token) | String | User | Buscar usuário pela sessão |

### ContentService
| Método | Input | Output | Propósito |
|--------|-------|--------|-----------|
| findByDiscipline(discipline) | String | List of Content | Listar materiais por disciplina |
| findById(id, userId) | Long, Long | Content | Buscar material e registrar acesso |

### QuizService
| Método | Input | Output | Propósito |
|--------|-------|--------|-----------|
| findByDiscipline(discipline) | String | List of Quiz | Listar quizzes por disciplina |
| findById(id) | Long | Quiz | Buscar quiz com questões |
| submitResult(userId, dto) | Long, QuizResultDTO | QuizResult | Calcular e salvar resultado |

### QuizGeneratorService
| Método | Input | Output | Propósito |
|--------|-------|--------|-----------|
| generateFromText(text, materialId) | String, Long | List of GeneratedQuestion | Gerar questões cloze e V/F |
| extractSentences(text) | String | List of String | Extrair sentenças do texto |
| generateCloze(sentence) | String | GeneratedQuestion | Gerar questão de lacuna |
| generateTrueFalse(sentence) | String | GeneratedQuestion | Gerar questão V/F |

### FlashcardService
| Método | Input | Output | Propósito |
|--------|-------|--------|-----------|
| create(userId, dto) | Long, FlashcardCreateDTO | Flashcard | Criar flashcard |
| findByUser(userId) | Long | List of Flashcard | Listar flashcards do usuário |
| update(id, userId, dto) | Long, Long, FlashcardUpdateDTO | Flashcard | Atualizar flashcard |
| delete(id, userId) | Long, Long | void | Deletar flashcard |
| getReviewQueue(userId) | Long | List of Flashcard | Cards com nextReview <= hoje |
| submitReview(id, userId, quality) | Long, Long, int | Flashcard | Aplicar SM-2 e atualizar |

### ProgressService
| Método | Input | Output | Propósito |
|--------|-------|--------|-----------|
| getWeeklyProgress(userId) | Long | WeeklyProgress | Calcular métricas dos últimos 7 dias |

---

## Frontend — Hooks

### useAuth
| Método/Estado | Tipo | Propósito |
|--------------|------|-----------|
| user | User or null | Usuário logado atual |
| isAuthenticated | boolean | Se está autenticado |
| login(email, password) | async function | Fazer login |
| register(name, email, password) | async function | Cadastrar |
| logout() | async function | Fazer logout |

### useApi
| Método | Tipo | Propósito |
|--------|------|-----------|
| get(url) | async function | GET com auth header |
| post(url, data) | async function | POST com auth header |
| put(url, data) | async function | PUT com auth header |
| del(url) | async function | DELETE com auth header |
| loading | boolean | Estado de carregamento |
| error | string or null | Mensagem de erro |

### useQuiz
| Método/Estado | Tipo | Propósito |
|--------------|------|-----------|
| currentQuestion | number | Índice da questão atual |
| answers | Map | Respostas selecionadas |
| selectAnswer(questionId, answer) | function | Registrar resposta |
| nextQuestion() | function | Avançar para próxima |
| submitQuiz() | async function | Enviar respostas |
| result | QuizResult or null | Resultado após submit |

### useFlashcardReview
| Método/Estado | Tipo | Propósito |
|--------------|------|-----------|
| currentCard | Flashcard or null | Card atual da revisão |
| isFlipped | boolean | Se está mostrando verso |
| flip() | function | Virar card |
| submitQuality(quality) | async function | Enviar avaliação (0-5) |
| remaining | number | Cards restantes na sessão |
| completed | boolean | Se sessão terminou |
