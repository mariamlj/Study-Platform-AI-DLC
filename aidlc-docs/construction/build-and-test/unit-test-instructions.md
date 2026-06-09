# Unit-Test-Ausfuehrung -- Lernplattform fuer Vestibular

## Backend Unit-Tests

### Alle Tests ausfuehren

```bash
cd backend
./mvnw test
```

### Erwartete Tests

| Service | Tests | Typ |
|---------|-------|-----|
| AuthService | register, login, brute-force lock, session management | Example-based |
| AuthService | password hash round-trip | PBT (jqwik) |
| ContentService | findByDiscipline, findById, access dedup | Example-based |
| ContentService | access dedup idempotence | PBT (jqwik) |
| QuizService | findById, checkAnswer, submitResult, scoring | Example-based |
| QuizService | scoring invariants (correctCount + incorrectCount = total, 0 <= % <= 100) | PBT (jqwik) |
| FlashcardService | CRUD, review queue, SM-2 algorithm | Example-based |
| FlashcardService | SM-2 easeFactor >= 1.3, interval >= 1 | PBT (jqwik) |
| QuizGeneratorService | sentence extraction, cloze generation, V/F generation | Example-based |
| QuizGeneratorService | cloze round-trip (insert word back = original) | PBT (jqwik) |

### Erwartete Abdeckung
- **Ziel**: 70% in Services (Geschaeftslogik)
- **Bericht**: `backend/target/site/jacoco/index.html` (falls JaCoCo konfiguriert)

### PBT-Konfiguration (jqwik)
- Shrinking: aktiviert (Standard)
- Versuche: 100 pro Property (Standard)
- Seed: wird bei Fehler fuer Reproduzierbarkeit protokolliert
- Benutzerdefinierte Generatoren in `src/test/java/com/vestibular/app/generators/`

---

## Frontend Unit-Tests

### Alle Tests ausfuehren

```bash
cd frontend
npm test -- --watchAll=false --coverage
```

### Erwartete Tests

| Komponente/Hook | Tests | Typ |
|-----------------|-------|-----|
| useAuth | login, register, logout, session restore | Example-based |
| useQuiz | loadQuiz, selectAnswer, confirmAnswer, nextQuestion, finishQuiz | Example-based |
| useQuiz | state transitions (immer gueltiger Zustand nach beliebiger Aktionsfolge) | PBT (fast-check) |
| useFlashcardReview | loadQueue, flip, submitQuality, completion | Example-based |
| QuestionCard | render options, select answer, show feedback | Example-based |
| LoginPage | form validation, submit, error display | Example-based |
| Form validation | email format, password length properties | PBT (fast-check) |

### Erwartete Abdeckung
- **Ziel**: 70% in Hooks und Services
- **Bericht**: Konsolenausgabe + `frontend/coverage/lcov-report/index.html`

### PBT-Konfiguration (fast-check)
- numRuns: 100 (Standard)
- Seed: wird bei Fehler protokolliert
- Benutzerdefinierte Arbitraries in `src/__tests__/arbitraries/`

---

## Vollstaendige Tests ausfuehren (Backend + Frontend)

```bash
# Terminal 1: Backend-Tests
cd backend && ./mvnw test

# Terminal 2: Frontend-Tests
cd frontend && npm test -- --watchAll=false
```

## Akzeptanzkriterien

- [ ] Alle Backend-Tests bestehen (`BUILD SUCCESS`)
- [ ] Alle Frontend-Tests bestehen (0 Fehler)
- [ ] PBT findet keine Gegenbeispiele
- [ ] Abdeckung >= 70% in Geschaeftslogik
- [ ] Kein flaky Test (3x ausfuehren ohne intermittierenden Fehler)
