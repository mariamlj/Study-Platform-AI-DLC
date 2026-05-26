# Logical Components — Unit 1: Core de Estudo

## Backend Logical Components

### Security Layer

| Component | Type | Responsibility |
|-----------|------|---------------|
| CorsFilter | Filter (Order 1) | Validate origin, set CORS headers |
| SecurityHeadersFilter | Filter (Order 2) | Add security response headers (CSP, HSTS, etc.) |
| CorrelationIdFilter | Filter (Order 3) | Generate correlation ID, set MDC |
| AuthenticationFilter | Filter (Order 4) | Validate session cookie, set user context |
| RateLimitFilter | Filter (Order 5) | Check brute-force lock on login endpoint |
| SessionManager | Component | In-memory session store (ConcurrentHashMap) |
| BruteForceProtection | Component | Track failed login attempts, manage locks |

### Validation Layer

| Component | Type | Responsibility |
|-----------|------|---------------|
| RegisterDTO | DTO + Validation | @NotBlank name, @Email email, @Size(min=8) password |
| LoginDTO | DTO + Validation | @NotBlank @Email email, @NotBlank password |
| QuizSubmitDTO | DTO + Validation | @NotNull quizId, @NotEmpty answers map |
| GlobalExceptionHandler | @ControllerAdvice | Map exceptions to HTTP error responses |

### Data Access Layer

| Component | Type | Responsibility |
|-----------|------|---------------|
| UserRepository | JpaRepository | findByEmailIgnoreCase, existsByEmailIgnoreCase |
| ContentRepository | JpaRepository | findByDisciplineOrderByCreatedAtDesc |
| QuizRepository | JpaRepository | findByDisciplineWithQuestionCount |
| QuestionRepository | JpaRepository | findByQuizId |
| QuizResultRepository | JpaRepository | save, findByUserIdAndCompletedAtAfter |
| ContentAccessRepository | JpaRepository | existsByUserIdAndContentIdAndAccessedAtBetween, save |

### Configuration Components

| Component | Type | Responsibility |
|-----------|------|---------------|
| SecurityConfig | @Configuration | Configure filter chain, public/protected routes |
| CorsConfig | @Configuration | CORS policy (localhost:3000) |
| WebConfig | @Configuration | Request body size limit, static resources |
| JpaConfig | @Configuration | SQLite dialect, connection pool |

---

## Frontend Logical Components

### Auth Layer

| Component | Type | Responsibility |
|-----------|------|---------------|
| AuthContext | React Context | Store user state, provide auth methods |
| useAuth | Custom Hook | login, register, logout, isAuthenticated, user |
| ProtectedRoute | HOC/Wrapper | Redirect to /login if not authenticated |
| authService | API Service | HTTP calls to /api/users/* |

### API Layer

| Component | Type | Responsibility |
|-----------|------|---------------|
| useApi | Custom Hook | Centralized fetch with auth cookie, error handling |
| API_BASE_URL | Constant | http://localhost:8080/api |
| Error interceptor | Logic in useApi | Handle 401 (logout), 429 (rate limit), network errors |

### UI Layer

| Component | Type | Responsibility |
|-----------|------|---------------|
| Sidebar | Layout Component | Navigation menu, responsive (desktop fixed / mobile overlay) |
| DisciplineFilter | Filter Component | 4 discipline buttons + "Todos" |
| LoadingSpinner | Feedback Component | Visual loading indicator |
| ErrorMessage | Feedback Component | Error display with retry option |
| ContentCard | Display Component | Material preview card |
| QuestionCard | Interactive Component | Question with options + feedback display |

### Routing Layer

| Component | Type | Responsibility |
|-----------|------|---------------|
| App.js | Router Root | BrowserRouter + Route definitions |
| PublicRoutes | Route Group | /login, /register (redirect if authenticated) |
| ProtectedRoutes | Route Group | All other routes (require auth) |

---

## Component Interaction Diagram

```
+------------------------------------------------------------------+
|                        FRONTEND (React)                            |
|                                                                    |
|  [AuthContext] ←── [useAuth] ←── [ProtectedRoute]                |
|       |                                                            |
|       v                                                            |
|  [useApi] ──→ fetch() ──→ HTTP ──→ Backend                       |
|       |                                                            |
|  [Pages] ──→ [Components] ──→ [Hooks]                            |
+------------------------------------------------------------------+
                              |
                         HTTP REST
                              |
+------------------------------------------------------------------+
|                     BACKEND (Spring Boot)                          |
|                                                                    |
|  [Filters: CORS → Headers → CorrelationId → Auth → RateLimit]   |
|       |                                                            |
|       v                                                            |
|  [Controllers] ──→ [@Valid DTOs] ──→ [Services]                  |
|                                           |                        |
|                                           v                        |
|                                    [Repositories] ──→ [SQLite]    |
|                                                                    |
|  [GlobalExceptionHandler] ←── catches all exceptions              |
|  [SessionManager] ←── ConcurrentHashMap (in-memory)              |
|  [BruteForceProtection] ←── ConcurrentHashMap (in-memory)        |
+------------------------------------------------------------------+
```

---

## In-Memory Stores (Unit 1)

| Store | Data Structure | Key | Value | Eviction |
|-------|---------------|-----|-------|----------|
| Sessions | ConcurrentHashMap | sessionId (UUID) | {userId, expiresAt} | On expiration check or logout |
| Failed Logins | ConcurrentHashMap | email (lowercase) | {failCount, lockUntil} | On successful login (reset) |

> **Nota**: Stores em memória são aceitáveis para MVP local. Dados perdem-se ao reiniciar o servidor. Para produção, migrar para Redis ou banco.

---

## Security Compliance Summary

| SECURITY Rule | Pattern Applied | Component |
|--------------|----------------|-----------|
| SECURITY-03 | Pattern 9: Structured Logging | CorrelationIdFilter + Logback config |
| SECURITY-04 | Pattern 1: Filter Chain | SecurityHeadersFilter |
| SECURITY-05 | Pattern 2: Input Validation | DTOs + Bean Validation + Custom Validators |
| SECURITY-08 | Pattern 1: Filter Chain | AuthenticationFilter + SessionManager |
| SECURITY-09 | Pattern 3: Exception Handling | GlobalExceptionHandler |
| SECURITY-10 | — | pom.xml + package-lock.json (pinned versions) |
| SECURITY-11 | Pattern 1: Filter Chain | RateLimitFilter + BruteForceProtection |
| SECURITY-12 | Pattern 4: Password Security | BCryptPasswordEncoder + Session cookies |
| SECURITY-14 | Pattern 10: Security Events | WARN-level logging on auth failures |
| SECURITY-15 | Pattern 7: Fail-Closed | AuthenticationFilter (deny on any error) |
