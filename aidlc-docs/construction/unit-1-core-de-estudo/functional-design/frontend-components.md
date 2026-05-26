# Frontend Components — Unit 1: Core de Estudo

## Page Hierarchy

```
App.js (Router)
+-- LoginPage
+-- RegisterPage
+-- ProtectedRoute
    +-- Layout (Sidebar + Content Area)
        +-- HomePage
        +-- ContentPage
        +-- QuizListPage
        +-- QuizPage
        +-- QuizResultPage
```

---

## Component: LoginPage

### Props
Nenhuma (page-level)

### State
| State | Tipo | Default | Descrição |
|-------|------|---------|-----------|
| email | string | "" | Email digitado |
| password | string | "" | Senha digitada |
| error | string | null | Mensagem de erro |
| loading | boolean | false | Indicador de carregamento |

### Interactions
- Submit form → chama useAuth.login(email, password)
- Se sucesso → redirect para HomePage
- Se erro → exibe mensagem de erro
- Link para RegisterPage

### Validação (client-side)
- Email: formato válido (regex simples)
- Senha: não vazia

---

## Component: RegisterPage

### State
| State | Tipo | Default | Descrição |
|-------|------|---------|-----------|
| name | string | "" | Nome digitado |
| email | string | "" | Email digitado |
| password | string | "" | Senha digitada |
| confirmPassword | string | "" | Confirmação de senha |
| error | string | null | Mensagem de erro |
| loading | boolean | false | Indicador de carregamento |

### Interactions
- Submit form → valida → chama useAuth.register(name, email, password)
- Se sucesso → redirect para HomePage
- Se erro → exibe mensagem
- Link para LoginPage

### Validação (client-side)
- Nome: não vazio, max 100 chars
- Email: formato válido
- Senha: min 8 chars
- Confirmação: deve ser igual à senha

---

## Component: HomePage

### State
| State | Tipo | Default | Descrição |
|-------|------|---------|-----------|
| contents | Content[] | [] | Lista de materiais |
| selectedDiscipline | string | null | Filtro ativo |
| loading | boolean | true | Carregamento inicial |

### Interactions
- On mount → GET /api/contents (todos)
- Clicar DisciplineFilter → filtra por disciplina (GET /api/contents?discipline=X)
- Clicar ContentCard → navega para ContentPage

### Sub-components
- DisciplineFilter (4 botões: Linguagens, Matemática, C. Humanas, C. Natureza + "Todos")
- ContentCard (title, discipline badge, createdAt) — lista de cards

---

## Component: ContentPage

### Props (via URL params)
| Prop | Tipo | Descrição |
|------|------|-----------|
| id | string (URL param) | ID do material |

### State
| State | Tipo | Default | Descrição |
|-------|------|---------|-----------|
| content | Content | null | Material completo |
| loading | boolean | true | Carregamento |
| error | string | null | Erro |

### Interactions
- On mount → GET /api/contents/:id (registra acesso automaticamente no backend)
- Renderiza body como markdown/texto
- Botão "Voltar" → navega para HomePage

---

## Component: QuizListPage

### State
| State | Tipo | Default | Descrição |
|-------|------|---------|-----------|
| quizzes | QuizSummary[] | [] | Lista de quizzes |
| selectedDiscipline | string | null | Filtro ativo |
| loading | boolean | true | Carregamento |

### Interactions
- On mount → GET /api/quizzes (todos)
- DisciplineFilter → filtra (GET /api/quizzes?discipline=X)
- Clicar quiz → navega para QuizPage

### Sub-components
- DisciplineFilter
- Quiz cards (title, discipline, questionCount)

---

## Component: QuizPage

### State (via useQuiz hook)
| State | Tipo | Default | Descrição |
|-------|------|---------|-----------|
| quiz | Quiz | null | Quiz com questões |
| currentIndex | number | 0 | Índice da questão atual |
| selectedAnswer | string | null | Resposta selecionada (A-E) |
| feedback | AnswerFeedback | null | Feedback da questão atual |
| answers | Map<id, answer> | {} | Todas as respostas dadas |
| showingFeedback | boolean | false | Se está mostrando feedback |
| loading | boolean | true | Carregamento |

### Interactions
1. On mount → GET /api/quizzes/:id → carrega quiz com questões
2. Estudante seleciona alternativa (A-E) → atualiza selectedAnswer
3. Clica "Confirmar" → POST answer check → recebe feedback (isCorrect, correctAnswer, explanation)
4. Exibe feedback (verde=acerto, vermelho=erro + explicação)
5. Clica "Próxima" → avança currentIndex, limpa feedback
6. Na última questão, clica "Finalizar" → POST /api/quiz-results → navega para QuizResultPage

### Sub-components
- QuestionCard: exibe enunciado + alternativas (radio buttons) + feedback
- Progress indicator: "Questão 3 de 10"

---

## Component: QuizResultPage

### Props (via URL params ou state)
| Prop | Tipo | Descrição |
|------|------|-----------|
| resultId | string | ID do resultado (ou dados via navigation state) |

### State
| State | Tipo | Default | Descrição |
|-------|------|---------|-----------|
| result | QuizResult | null | Resultado do quiz |

### Interactions
- Exibe: correctCount/totalCount, percentage
- Botão "Fazer outro quiz" → navega para QuizListPage
- Botão "Voltar ao início" → navega para HomePage

---

## Component: Sidebar

### Props
| Prop | Tipo | Descrição |
|------|------|-----------|
| activePath | string | Path atual para highlight |

### Menu Items
| Label | Path | Ícone |
|-------|------|-------|
| Início | / | home |
| Conteúdo | /contents | book |
| Quizzes | /quizzes | check-circle |
| Flashcards | /flashcards | layers (Unit 2) |
| Meus Materiais | /uploads | upload (Unit 2) |
| Perfil | /profile | user (Unit 3) |

### Behavior
- Desktop: sidebar fixa à esquerda (250px)
- Mobile: hamburger menu → sidebar overlay
- Item ativo: destaque visual (background color)

---

## Component: ProtectedRoute

### Props
| Prop | Tipo | Descrição |
|------|------|-----------|
| children | ReactNode | Conteúdo protegido |

### Logic
- Verifica useAuth.isAuthenticated
- Se não autenticado → redirect para /login
- Se autenticado → renderiza children

---

## Component: QuestionCard

### Props
| Prop | Tipo | Descrição |
|------|------|-----------|
| question | Question | Dados da questão |
| selectedAnswer | string | Resposta selecionada |
| feedback | AnswerFeedback | null | Feedback (se já respondeu) |
| onSelectAnswer | function | Callback ao selecionar |
| disabled | boolean | Se opções estão desabilitadas (após feedback) |

### Rendering
- Enunciado (texto)
- 4-5 radio buttons (A-E) com texto da alternativa
- Se feedback presente:
  - Alternativa correta: highlight verde
  - Alternativa errada selecionada: highlight vermelho
  - Explicação do gabarito abaixo

---

## Routing (React Router)

| Path | Component | Auth Required |
|------|-----------|--------------|
| /login | LoginPage | No |
| /register | RegisterPage | No |
| / | HomePage | Yes |
| /contents/:id | ContentPage | Yes |
| /quizzes | QuizListPage | Yes |
| /quizzes/:id | QuizPage | Yes |
| /quizzes/:id/result | QuizResultPage | Yes |
