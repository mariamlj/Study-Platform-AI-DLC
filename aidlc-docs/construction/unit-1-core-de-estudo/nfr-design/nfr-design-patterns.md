# NFR Design Patterns — Unit 1: Core de Estudo

## Security Patterns

### Pattern 1: Authentication Filter Chain (SECURITY-08, SECURITY-12)

```
HTTP Request
    |
    v
[CorsFilter] ──→ Validate origin (localhost:3000 only)
    |
    v
[SecurityHeadersFilter] ──→ Add CSP, HSTS, X-Content-Type-Options, X-Frame-Options, Referrer-Policy
    |
    v
[CorrelationIdFilter] ──→ Generate UUID, set MDC, add to response header
    |
    v
[AuthenticationFilter] ──→ Extract SESSION_ID cookie
    |                       ├── No cookie → 401 (if protected route)
    |                       ├── Invalid/expired session → 401
    |                       └── Valid session → set userId in request attribute
    v
[RateLimitFilter] ──→ Check brute-force lock (login endpoint only)
    |                  ├── Locked → 429 Too Many Requests
    |                  └── Not locked → proceed
    v
[Controller] ──→ Process request
```

**Implementation**: Spring Security filter chain com custom filters.
- Rotas públicas: `/api/users/register`, `/api/users/login`
- Todas as demais rotas: requerem sessão válida

### Pattern 2: Input Validation Layer (SECURITY-05)

```
Controller Method
    |
    v
[@Valid annotation] ──→ Bean Validation (Jakarta)
    |                    ├── @NotBlank, @Email, @Size, @Min, @Max
    |                    └── Validation failure → 400 Bad Request
    |
    v
[Custom Validators] ──→ Business rule validation
    |                    ├── Email uniqueness (register)
    |                    ├── Discipline enum validity
    |                    └── Ownership check (userId match)
    |
    v
[Service Layer] ──→ Business logic execution
```

**Implementation**: 
- DTOs com annotations Jakarta Validation
- `@ControllerAdvice` para capturar `MethodArgumentNotValidException`
- Custom validators como Spring `@Component`

### Pattern 3: Global Exception Handling (SECURITY-09, SECURITY-15)

```
Exception thrown anywhere
    |
    v
[GlobalExceptionHandler (@ControllerAdvice)]
    |
    ├── ValidationException → 400 {error: "Dados inválidos", details: [...]}
    ├── AuthenticationException → 401 {error: "Não autenticado"}
    ├── ForbiddenException → 403 {error: "Acesso negado"}
    ├── NotFoundException → 404 {error: "Recurso não encontrado"}
    ├── RateLimitException → 429 {error: "Muitas tentativas. Tente em X minutos"}
    └── Exception (generic) → 500 {error: "Erro interno do servidor"}
         └── Log full stack trace (NEVER expose to client)
```

**Implementation**: `@RestControllerAdvice` com `@ExceptionHandler` methods.

### Pattern 4: Password Security (SECURITY-12)

```
Registration:
  password → BCryptPasswordEncoder.encode(password, strength=10) → passwordHash → DB

Login:
  password + storedHash → BCryptPasswordEncoder.matches(password, storedHash) → boolean
```

**Implementation**: Spring Security `BCryptPasswordEncoder` bean.

---

## Performance Patterns

### Pattern 5: Lazy Loading with Fetch Strategy

```
Quiz listing: SELECT quiz + COUNT(questions) ──→ QuizSummaryDTO (no questions loaded)
Quiz execution: SELECT quiz JOIN questions ──→ QuizDTO (questions eager-loaded)
Content listing: SELECT content (body excluded) ──→ ContentSummaryDTO
Content view: SELECT content (full) ──→ ContentDTO
```

**Implementation**: 
- JPA `@EntityGraph` para controlar fetch strategy
- DTOs separados para summary vs full (evita N+1)
- `@Query` customizadas com projections

### Pattern 6: Connection Pooling

```
Application → HikariCP (default Spring Boot) → SQLite
  - Maximum pool size: 10 (SQLite é single-writer)
  - Connection timeout: 30s
  - Idle timeout: 600s
```

**Implementation**: Configuração em `application.properties`. SQLite suporta múltiplos readers mas single writer — pool size limitado.

---

## Reliability Patterns

### Pattern 7: Fail-Closed Authentication (SECURITY-15)

```
Session validation:
  - Any exception during validation → DENY access (401)
  - Never fail-open (never allow access on error)
  - Log the failure for debugging
```

### Pattern 8: Transactional Boundaries

```
Read operations: @Transactional(readOnly = true)
Write operations: @Transactional
  - Quiz result submission: atomic (calculate + persist)
  - User registration: atomic (check uniqueness + create)
  - Content access: atomic (check dedup + create if needed)
```

**Implementation**: Spring `@Transactional` em service methods.

---

## Observability Patterns

### Pattern 9: Structured Logging with Correlation (SECURITY-03)

```
Request arrives
    |
    v
[CorrelationIdFilter]
    - Generate: correlationId = UUID.randomUUID()
    - MDC.put("correlationId", correlationId)
    - Response header: X-Correlation-Id = correlationId
    |
    v
[All subsequent log statements include correlationId automatically]
    - Format: timestamp [thread] [correlationId] level logger - message
    |
    v
[Request completes]
    - MDC.remove("correlationId")
```

### Pattern 10: Security Event Logging (SECURITY-14)

```
Events logged at WARN level:
  - Login failure (email, IP, timestamp)
  - Account locked (email, failCount, lockUntil)
  - Session expired (sessionId, userId)
  - Unauthorized access attempt (path, sessionId)
  - Ownership violation (userId attempted to access resourceId owned by otherUserId)

Events logged at INFO level:
  - Successful login (userId, email)
  - Successful registration (userId, email)
  - Logout (userId)
```

---

## Frontend Patterns

### Pattern 11: Protected Route Pattern

```jsx
<ProtectedRoute>
  - Check: useAuth().isAuthenticated
  - If false: <Navigate to="/login" />
  - If true: render children
  - On 401 response from API: clear auth state, redirect to login
</ProtectedRoute>
```

### Pattern 12: API Error Handling (Frontend)

```
useApi hook:
  try {
    response = await fetch(url, options)
    if (response.status === 401) → logout + redirect to /login
    if (response.status === 429) → show rate limit message
    if (!response.ok) → extract error message from body
    return response.json()
  } catch (networkError) {
    → show "Erro de conexão. Verifique sua internet."
  }
```

### Pattern 13: Form Validation (Client + Server)

```
Client-side (immediate feedback):
  - Required fields: visual indicator + disable submit
  - Email format: regex check on blur
  - Password length: min 8 chars check on input
  - Confirm password: match check on input

Server-side (authoritative):
  - All validations repeated server-side
  - Server errors displayed in form (e.g., "Email já cadastrado")
  - Client validation is UX only — never trusted
```
