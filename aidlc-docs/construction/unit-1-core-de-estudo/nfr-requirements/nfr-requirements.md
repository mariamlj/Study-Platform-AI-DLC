# NFR Requirements — Unit 1: Core de Estudo

## Performance Requirements

| Requisito | Target | Medição |
|-----------|--------|---------|
| Tempo de resposta API (CRUD simples) | < 200ms (p95) | Tempo entre request e response |
| Tempo de resposta API (queries com joins) | < 500ms (p95) | Quiz com questões, listagens |
| Tempo de carregamento página principal | < 3s (first contentful paint) | Lighthouse/DevTools |
| Tamanho do bundle JS | < 500KB (gzipped) | Build output |
| Conexões simultâneas | 100 usuários | Teste de carga local |

## Security Requirements (Security Baseline Compliance)

| Rule | Requisito para Unit 1 | Status |
|------|----------------------|--------|
| SECURITY-01 | SQLite: encryption at rest N/A (local dev). TLS: N/A (localhost). | N/A (local) |
| SECURITY-02 | Access logging: N/A (sem load balancer/API gateway) | N/A (local) |
| SECURITY-03 | SLF4J + Logback structured logging. Correlation ID por request. Sem PII nos logs. | Applicable |
| SECURITY-04 | HTTP headers: CSP, HSTS, X-Content-Type-Options, X-Frame-Options, Referrer-Policy | Applicable |
| SECURITY-05 | Input validation em todos os endpoints (Bean Validation + custom). Queries parametrizadas (JPA). | Applicable |
| SECURITY-06 | N/A (sem IAM policies — app local) | N/A |
| SECURITY-07 | N/A (sem network config — localhost) | N/A |
| SECURITY-08 | Auth filter em todas as rotas (exceto /register, /login). Ownership check em resources. CORS restritivo. Session validation server-side. | Applicable |
| SECURITY-09 | Error responses genéricas (sem stack traces). Sem default credentials. | Applicable |
| SECURITY-10 | Dependency pinning (pom.xml versions fixas, package-lock.json). | Applicable |
| SECURITY-11 | Auth isolada em módulo dedicado. Rate limiting no login. | Applicable |
| SECURITY-12 | bcrypt password hashing. Session cookies HttpOnly/Secure/SameSite. Brute-force protection (5 attempts → 15min lock). | Applicable |
| SECURITY-13 | N/A (sem deserialization de dados externos, sem CDN) | N/A |
| SECURITY-14 | Logging de auth failures. Log retention: arquivo local (dev). | Applicable (simplified) |
| SECURITY-15 | Global exception handler. Fail-closed on auth errors. Resource cleanup em error paths. | Applicable |

## Testability Requirements (PBT Compliance)

| Rule | Requisito para Unit 1 | Status |
|------|----------------------|--------|
| PBT-01 | Properties identificadas no Functional Design (round-trip, invariant, idempotence) | Done |
| PBT-09 | Framework: jqwik (Java/backend), fast-check (JS/frontend) | Applicable |
| PBT-07 | Custom generators para domain objects (User, Quiz, Question) | Applicable |
| PBT-08 | Shrinking enabled, seed logging em CI | Applicable |
| PBT-10 | PBT complementa example-based tests (não substitui) | Applicable |

## Reliability Requirements

| Requisito | Descrição |
|-----------|-----------|
| Error handling | Global exception handler captura todas as exceções não tratadas |
| Graceful degradation | Se sessão expira, redirect para login (não crash) |
| Data integrity | Transações em operações de escrita (quiz result, content access) |
| Input sanitization | Rejeitar HTML/script em inputs de texto |

## Maintainability Requirements

| Requisito | Descrição |
|-----------|-----------|
| Code organization | Camadas separadas (controller/service/repository) |
| Documentation | Javadoc em services públicos, JSDoc em hooks |
| Test coverage | Mínimo 70% em services (lógica de negócio) |
| Dependency management | Versões fixas, sem ranges |
