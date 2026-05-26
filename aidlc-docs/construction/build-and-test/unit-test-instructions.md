# Unit Test Execution — Plataforma de Estudo para Vestibular

## Backend Unit Tests

### Executar Todos os Testes

```bash
cd backend
./mvnw test
```

### Testes Esperados

| Service | Testes | Tipo |
|---------|--------|------|
| AuthService | register, login, brute-force lock, session management | Example-based |
| AuthService | password hash round-trip | PBT (jqwik) |
| ContentService | findByDiscipline, findById, access dedup | Example-based |
| ContentService | access dedup idempotence | PBT (jqwik) |
| QuizService | findById, checkAnswer, submitResult, scoring | Example-based |
| QuizService | scoring invariants (correctCount + incorrectCount = total, 0 ≤ % ≤ 100) | PBT (jqwik) |
| FlashcardService | CRUD, review queue, SM-2 algorithm | Example-based |
| FlashcardService | SM-2 easeFactor >= 1.3, interval >= 1 | PBT (jqwik) |
| QuizGeneratorService | sentence extraction, cloze generation, V/F generation | Example-based |
| QuizGeneratorService | cloze round-trip (insert word back = original) | PBT (jqwik) |

### Cobertura Esperada
- **Target**: 70% em services (lógica de negócio)
- **Report**: `backend/target/site/jacoco/index.html` (se JaCoCo configurado)

### PBT Configuration (jqwik)
- Shrinking: habilitado (default)
- Tries: 100 por property (default)
- Seed: logado em caso de falha para reprodutibilidade
- Custom generators em `src/test/java/com/vestibular/app/generators/`

---

## Frontend Unit Tests

### Executar Todos os Testes

```bash
cd frontend
npm test -- --watchAll=false --coverage
```

### Testes Esperados

| Component/Hook | Testes | Tipo |
|---------------|--------|------|
| useAuth | login, register, logout, session restore | Example-based |
| useQuiz | loadQuiz, selectAnswer, confirmAnswer, nextQuestion, finishQuiz | Example-based |
| useQuiz | state transitions (always valid state after any action sequence) | PBT (fast-check) |
| useFlashcardReview | loadQueue, flip, submitQuality, completion | Example-based |
| QuestionCard | render options, select answer, show feedback | Example-based |
| LoginPage | form validation, submit, error display | Example-based |
| Form validation | email format, password length properties | PBT (fast-check) |

### Cobertura Esperada
- **Target**: 70% em hooks e services
- **Report**: Console output + `frontend/coverage/lcov-report/index.html`

### PBT Configuration (fast-check)
- numRuns: 100 (default)
- Seed: logado em caso de falha
- Custom arbitraries em `src/__tests__/arbitraries/`

---

## Executar Testes Completos (Backend + Frontend)

```bash
# Terminal 1: Backend tests
cd backend && ./mvnw test

# Terminal 2: Frontend tests
cd frontend && npm test -- --watchAll=false
```

## Critérios de Aceitação

- [ ] Todos os testes backend passam (`BUILD SUCCESS`)
- [ ] Todos os testes frontend passam (0 failures)
- [ ] PBT não encontra counterexamples
- [ ] Cobertura >= 70% em lógica de negócio
- [ ] Nenhum teste flaky (rodar 3x sem falha intermitente)
