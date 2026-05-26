# Functional Design Plan — Unit 1: Core de Estudo

## Unit Context
- **Stories**: US-01 (Cadastro), US-02 (Login/Logout), US-03 (Conteúdo), US-04 (Quizzes), US-08 (Navegação)
- **Componentes**: AuthController/Service, ContentController/Service, QuizController/Service
- **Escopo**: Autenticação, catálogo de conteúdo, quizzes com feedback, navegação

---

## Clarifying Questions

Por favor, responda as perguntas abaixo preenchendo a letra da opção escolhida após a tag [Answer]:

### Question 1
Sobre a sessão de autenticação, qual mecanismo de token?

A) Session-based (cookie HttpOnly com session ID, estado no servidor em memória)

B) JWT stateless (token no cookie HttpOnly, sem estado no servidor)

C) JWT com refresh token (access token curto + refresh token longo)

X) Other (please describe after [Answer]: tag below)

[Answer]: A

### Question 2
Sobre o formato dos quizzes, como as questões são apresentadas ao estudante?

A) Todas as questões de uma vez (scroll page) — estudante responde todas e submete no final

B) Uma questão por vez (wizard/stepper) — feedback imediato após cada questão

C) Uma questão por vez — feedback apenas no final (após responder todas)

X) Other (please describe after [Answer]: tag below)

[Answer]: B

### Question 3
Sobre o seed data inicial, qual volume aproximado para o MVP?

A) Mínimo viável — 2-3 materiais e 1 quiz (5 questões) por disciplina (total: ~8-12 materiais, 4 quizzes)

B) Moderado — 5-8 materiais e 2-3 quizzes (10 questões cada) por disciplina (total: ~20-32 materiais, 8-12 quizzes)

C) Robusto — 10+ materiais e 5+ quizzes por disciplina (total: 40+ materiais, 20+ quizzes)

X) Other (please describe after [Answer]: tag below)

[Answer]: B

---

## Execution Plan

### Phase 1: Domain Entities
- [x] Definir entidades detalhadas (User, Content, Quiz, Question, QuizResult, ContentAccess)
- [x] Definir atributos, tipos, constraints e validações
- [x] Definir relacionamentos e cardinalidades
- [x] Documentar em domain-entities.md

### Phase 2: Business Rules
- [x] Regras de autenticação (registro, login, sessão, validações)
- [x] Regras de conteúdo (acesso, registro de visualização)
- [x] Regras de quiz (execução, cálculo de resultado, feedback)
- [x] Regras de validação de input
- [x] Documentar em business-rules.md

### Phase 3: Business Logic Model
- [x] Fluxos de autenticação (register, login, logout, session validation)
- [x] Fluxos de conteúdo (list, view, record access)
- [x] Fluxos de quiz (list, start, answer, submit, result)
- [x] Identificar propriedades testáveis (PBT-01)
- [x] Documentar em business-logic-model.md

### Phase 4: Frontend Components
- [x] Definir hierarquia de componentes por page
- [x] Definir props, state e interações
- [x] Definir fluxos de formulário e validação
- [x] Documentar em frontend-components.md
