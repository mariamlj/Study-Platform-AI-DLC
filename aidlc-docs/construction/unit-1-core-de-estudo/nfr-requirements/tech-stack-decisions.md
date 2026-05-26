# Tech Stack Decisions — Unit 1: Core de Estudo

## Backend Stack

| Tecnologia | Versão | Justificativa |
|-----------|--------|---------------|
| Java | 21 (LTS) | Versão LTS mais recente, virtual threads, pattern matching |
| Spring Boot | 3.3.x | Última stable compatível com Java 21 |
| Spring Web | (via Boot) | REST controllers, filters, exception handling |
| Spring Data JPA | (via Boot) | ORM, repositories, derived queries |
| Hibernate | (via JPA) | JPA implementation |
| SQLite JDBC | 3.45.x | Driver JDBC para SQLite |
| Hibernate Community Dialects | (sqlite) | Dialect SQLite para Hibernate |
| Spring Security | (via Boot) | Filtros de autenticação, CORS, headers |
| BCrypt | (via Spring Security) | Password hashing |
| Bean Validation (Jakarta) | (via Boot) | Input validation annotations |
| SLF4J + Logback | (via Boot) | Logging (padrão Spring Boot) |
| Jackson | (via Boot) | JSON serialization/deserialization |

### Build Tool
| Tool | Versão | Config |
|------|--------|--------|
| Maven | 3.9.x | pom.xml com versões fixas |
| Maven Wrapper | (mvnw) | Reprodutibilidade sem instalação global |

### Test Stack (Backend)
| Tecnologia | Versão | Propósito |
|-----------|--------|-----------|
| JUnit 5 | 5.10.x | Test framework base |
| jqwik | 1.8.x | Property-based testing (PBT-09) |
| Mockito | 5.x | Mocking para unit tests |
| Spring Boot Test | (via Boot) | Integration tests, TestRestTemplate |
| H2 Database | (test scope) | In-memory DB para testes (alternativa ao SQLite em testes) |

---

## Frontend Stack

| Tecnologia | Versão | Justificativa |
|-----------|--------|---------------|
| React | 18.x | Framework UI |
| Create React App | 5.x | Tooling/bundling |
| React Router | 6.x | Client-side routing |
| react-i18next | 14.x | Internacionalização (estrutura preparada) |
| i18next | 23.x | Core i18n |

### Test Stack (Frontend)
| Tecnologia | Versão | Propósito |
|-----------|--------|-----------|
| Jest | (via CRA) | Test runner |
| React Testing Library | 14.x | Component testing |
| fast-check | 3.x | Property-based testing (PBT-09) |
| MSW (Mock Service Worker) | 2.x | API mocking em testes |

---

## Security Configuration

### HTTP Security Headers (SECURITY-04)
```
Content-Security-Policy: default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'; img-src 'self' data:
Strict-Transport-Security: max-age=31536000; includeSubDomains
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Referrer-Policy: strict-origin-when-cross-origin
```

### CORS Configuration (SECURITY-08)
```
Allowed Origins: http://localhost:3000
Allowed Methods: GET, POST, PUT, DELETE
Allowed Headers: Content-Type, Authorization
Allow Credentials: true
Max Age: 3600
```

### Session Configuration
```
Cookie Name: SESSION_ID
HttpOnly: true
Secure: true (relaxed for localhost in dev)
SameSite: Strict
Path: /
Max-Age: 86400 (24h)
```

### Input Validation (SECURITY-05)
- Bean Validation annotations (@NotBlank, @Email, @Size, @Min, @Max)
- Custom validators para regras de negócio
- Request body size limit: 1MB
- String max lengths conforme domain-entities.md

---

## Database Configuration

### SQLite Setup
```
Database file: backend/data/vestibular.db
Driver: org.sqlite.JDBC
URL: jdbc:sqlite:./data/vestibular.db
Hibernate DDL: update (auto-create tables)
Dialect: org.hibernate.community.dialect.SQLiteDialect
```

### Seed Data Strategy
- SQL script: `src/main/resources/data.sql`
- Executado automaticamente pelo Spring Boot na inicialização
- Condicional: só executa se tabelas estiverem vazias (check via CommandLineRunner)

---

## Logging Configuration (SECURITY-03)

### Format
```
%d{yyyy-MM-dd HH:mm:ss.SSS} [%thread] [%X{correlationId}] %-5level %logger{36} - %msg%n
```

### Levels
| Package | Level |
|---------|-------|
| com.vestibular.app | INFO |
| com.vestibular.app.controller | DEBUG (dev) |
| org.springframework | WARN |
| org.hibernate.SQL | DEBUG (dev) |

### Correlation ID
- Gerado por filtro (UUID) no início de cada request
- Propagado via MDC (Mapped Diagnostic Context)
- Incluído em todas as log entries da request

---

## Dependency Pinning (SECURITY-10)

### Backend (pom.xml)
- Todas as versões explícitas no `<properties>` section
- Spring Boot BOM para gerenciamento de versões transitivas
- `<dependencyManagement>` para override quando necessário

### Frontend (package.json)
- Versões exatas (sem ^ ou ~) em dependencies
- package-lock.json commitado no repositório
- `npm ci` para instalação determinística

---

## PBT Framework Configuration (PBT-09)

### Backend (jqwik)
```xml
<dependency>
    <groupId>net.jqwik</groupId>
    <artifactId>jqwik</artifactId>
    <version>1.8.4</version>
    <scope>test</scope>
</dependency>
```
- Integração com JUnit 5 (JUnit Platform)
- Shrinking habilitado (default)
- Seed logging: `@Property(seed = "...")` para reprodutibilidade
- Custom generators em package `test/generators/`

### Frontend (fast-check)
```json
"devDependencies": {
    "fast-check": "3.15.0"
}
```
- Integração com Jest (assertions nativas)
- Shrinking habilitado (default)
- Seed logging via `fc.configureGlobal({ seed: ... })`
- Custom arbitraries em `__tests__/arbitraries/`
