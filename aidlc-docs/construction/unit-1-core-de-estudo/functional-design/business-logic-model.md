# Business Logic Model — Unit 1: Core de Estudo

## Flow 1: User Registration

```
Input: name, email, password
  |
  v
[Validate input]
  - name: not empty, max 100 chars
  - email: valid format, max 255 chars
  - password: min 8 chars
  |
  v
[Check email uniqueness]
  - Query UserRepository.findByEmail(email.toLowerCase())
  - If exists → 409 Conflict "Email já cadastrado"
  |
  v
[Hash password]
  - bcrypt(password, cost=10) → passwordHash
  |
  v
[Persist user]
  - UserRepository.save(User{name, email, passwordHash, createdAt=now})
  |
  v
[Create session]
  - sessionId = UUID.randomUUID()
  - Store in memory: sessionId → {userId, expiresAt=now+24h}
  - Set cookie: SESSION_ID=sessionId; HttpOnly; Secure; SameSite=Strict; Path=/; Max-Age=86400
  |
  v
Output: UserDTO{id, name, email} + session cookie
```

## Flow 2: User Login

```
Input: email, password
  |
  v
[Check brute-force lock]
  - Lookup failedAttempts map by email.toLowerCase()
  - If locked (lockUntil > now) → 429 Too Many Requests "Tente novamente em X minutos"
  |
  v
[Find user]
  - UserRepository.findByEmail(email.toLowerCase())
  - If not found → increment fail counter, return 401 "Email ou senha incorretos"
  |
  v
[Verify password]
  - bcrypt.verify(password, user.passwordHash)
  - If mismatch → increment fail counter (if >= 5: lock 15min), return 401 "Email ou senha incorretos"
  |
  v
[Reset fail counter]
  - Remove email from failedAttempts map
  |
  v
[Create session]
  - Same as registration flow
  |
  v
Output: UserDTO{id, name, email} + session cookie
```

## Flow 3: Session Validation (Interceptor/Filter)

```
Input: HTTP Request with SESSION_ID cookie
  |
  v
[Extract session ID from cookie]
  - If no cookie → 401 Unauthorized
  |
  v
[Lookup session]
  - sessionMap.get(sessionId)
  - If not found → 401 Unauthorized
  |
  v
[Check expiration]
  - If session.expiresAt < now → remove from map, 401 Unauthorized
  |
  v
[Set user context]
  - Attach userId to request context (ThreadLocal or request attribute)
  |
  v
Output: Request proceeds with authenticated userId
```

## Flow 4: Content Listing

```
Input: discipline (query param, optional)
  |
  v
[Validate discipline]
  - If provided: must be valid Discipline enum value
  - If not provided: return all disciplines
  |
  v
[Query contents]
  - ContentRepository.findByDiscipline(discipline) ordered by createdAt DESC
  - Or ContentRepository.findAll() ordered by createdAt DESC
  |
  v
Output: List<ContentSummaryDTO{id, title, discipline, createdAt}>
```

## Flow 5: Content View (with access tracking)

```
Input: contentId (path param), userId (from session)
  |
  v
[Find content]
  - ContentRepository.findById(contentId)
  - If not found → 404 Not Found
  |
  v
[Record access (deduplicated)]
  - Check: ContentAccessRepository.existsByUserIdAndContentIdAndDate(userId, contentId, today)
  - If not exists: save ContentAccess{userId, contentId, accessedAt=now}
  - If exists: skip (no duplicate for same day)
  |
  v
Output: ContentDTO{id, title, body, discipline, createdAt}
```

## Flow 6: Quiz Listing

```
Input: discipline (query param, optional)
  |
  v
[Query quizzes]
  - QuizRepository.findByDiscipline(discipline) with question count
  |
  v
Output: List<QuizSummaryDTO{id, title, discipline, questionCount}>
```

## Flow 7: Quiz Execution (One Question at a Time)

```
[Start Quiz]
Input: quizId (path param)
  |
  v
[Find quiz with questions]
  - QuizRepository.findByIdWithQuestions(quizId)
  - If not found → 404
  |
  v
Output: QuizDTO{id, title, discipline, questions: List<QuestionDTO{id, statement, optionA-E}>}
  (WITHOUT correctAnswer and explanation)

---

[Answer Question - Feedback Imediato]
Input: quizId, questionId, selectedAnswer (A-E)
  |
  v
[Validate]
  - Question must belong to quiz
  - selectedAnswer must be valid (A-E)
  |
  v
[Check answer]
  - Load question from DB
  - isCorrect = (selectedAnswer == question.correctAnswer)
  |
  v
Output: AnswerFeedbackDTO{questionId, selectedAnswer, correctAnswer, isCorrect, explanation}

---

[Finish Quiz]
Input: quizId, answers: Map<questionId, selectedAnswer>
  |
  v
[Validate completeness]
  - All questions in quiz must have an answer
  |
  v
[Calculate result]
  - correctCount = count where answer == correctAnswer
  - totalCount = questions.size()
  - percentage = round((correctCount / totalCount) * 100, 1)
  |
  v
[Persist result]
  - QuizResultRepository.save(QuizResult{userId, quizId, correctCount, totalCount, percentage, completedAt=now})
  |
  v
Output: QuizResultResponseDTO{id, quizId, correctCount, totalCount, percentage, completedAt}
```

---

## Testable Properties (PBT-01)

### Property Category: Round-trip (PBT-02)
| Component | Property | Description |
|-----------|----------|-------------|
| Password hashing | bcrypt hash → verify = true | hash(password) then verify(password, hash) always returns true |
| Session serialization | create → lookup = same data | Session stored then retrieved yields same userId and expiration |

### Property Category: Invariant (PBT-03)
| Component | Property | Description |
|-----------|----------|-------------|
| Quiz scoring | correctCount + incorrectCount = totalCount | Sum of correct and incorrect always equals total questions |
| Quiz scoring | 0 <= percentage <= 100 | Percentage is always within valid range |
| Quiz scoring | percentage = (correctCount/totalCount)*100 | Percentage calculation is consistent |
| Content listing | result.size() <= total contents for discipline | Filtered results never exceed total |
| Content access dedup | max 1 access per user/content/day | Multiple views same day = 1 access record |

### Property Category: Idempotence (PBT-04)
| Component | Property | Description |
|-----------|----------|-------------|
| Content access recording | record(same user, same content, same day) twice = 1 record | Deduplication is idempotent |
| Logout | logout(sessionId) twice = same result | Second logout is no-op (no error) |

### Property Category: Easy Verification (PBT-03 variant)
| Component | Property | Description |
|-----------|----------|-------------|
| Quiz answer check | For any question, exactly one of A-E is correct | correctAnswer is always one valid option |
| Brute-force lock | After 5 failures, login is blocked | Lock activates deterministically at threshold |

---

## Seed Data Specification

### Volume (Moderado)
- **Por disciplina**: 5-8 materiais + 2-3 quizzes (10 questões cada)
- **Total**: ~24 materiais + ~10 quizzes + ~100 questões
- **Disciplinas**: LINGUAGENS, MATEMATICA, CIENCIAS_HUMANAS, CIENCIAS_NATUREZA

### Seed Data Format
- Materiais: conteúdo educacional real e relevante para vestibular
- Questões: estilo ENEM (enunciado + 5 alternativas + gabarito + explicação)
- Carregado via SQL script (data.sql) ou CommandLineRunner no Spring Boot
