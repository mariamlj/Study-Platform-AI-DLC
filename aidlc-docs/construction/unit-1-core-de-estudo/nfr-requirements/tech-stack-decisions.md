# Tech-Stack-Entscheidungen -- Einheit 1: Lernkern

## Backend-Stack

| Technologie | Version | Begruendung |
|------------|---------|-------------|
| Java | 21 (LTS) | Neueste LTS-Version, Virtual Threads, Pattern Matching |
| Spring Boot | 3.3.x | Letzte stabile Version kompatibel mit Java 21 |
| Spring Web | (via Boot) | REST-Controller, Filter, Ausnahmebehandlung |
| Spring Data JPA | (via Boot) | ORM, Repositories, abgeleitete Abfragen |
| Hibernate | (via JPA) | JPA-Implementierung |
| SQLite JDBC | 3.45.x | JDBC-Treiber fuer SQLite |
| Hibernate Community Dialects | (sqlite) | SQLite-Dialect fuer Hibernate |
| Spring Security | (via Boot) | Authentifizierungsfilter, CORS, Header |
| BCrypt | (via Spring Security) | Passwort-Hashing |
| Bean Validation (Jakarta) | (via Boot) | Eingabevalidierungs-Annotationen |
| SLF4J + Logback | (via Boot) | Logging (Spring Boot Standard) |
| Jackson | (via Boot) | JSON-Serialisierung/Deserialisierung |

### Build-Tool
| Tool | Version | Konfiguration |
|------|---------|---------------|
| Maven | 3.9.x | pom.xml mit fixierten Versionen |
| Maven Wrapper | (mvnw) | Reproduzierbarkeit ohne globale Installation |

### Test-Stack (Backend)
| Technologie | Version | Zweck |
|------------|---------|-------|
| JUnit 5 | 5.10.x | Basis-Testframework |
| jqwik | 1.8.x | Property-Based Testing (PBT-09) |
| Mockito | 5.x | Mocking fuer Unit-Tests |
| Spring Boot Test | (via Boot) | Integrationstests, TestRestTemplate |
| H2 Database | (Test-Scope) | In-Memory-DB fuer Tests (Alternative zu SQLite in Tests) |

---

## Frontend-Stack

| Technologie | Version | Begruendung |
|------------|---------|-------------|
| React | 18.x | UI-Framework |
| Create React App | 5.x | Tooling/Bundling |
| React Router | 6.x | Client-seitiges Routing |
| react-i18next | 14.x | Internationalisierung (vorbereitete Struktur) |
| i18next | 23.x | i18n-Kern |

### Test-Stack (Frontend)
| Technologie | Version | Zweck |
|------------|---------|-------|
| Jest | (via CRA) | Test-Runner |
| React Testing Library | 14.x | Komponententests |
| fast-check | 3.x | Property-Based Testing (PBT-09) |
| MSW (Mock Service Worker) | 2.x | API-Mocking in Tests |

---

## Sicherheitskonfiguration

### HTTP-Sicherheitsheader (SECURITY-04)
```
Content-Security-Policy: default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'; img-src 'self' data:
Strict-Transport-Security: max-age=31536000; includeSubDomains
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Referrer-Policy: strict-origin-when-cross-origin
```

### CORS-Konfiguration (SECURITY-08)
```
Allowed Origins: http://localhost:3000
Allowed Methods: GET, POST, PUT, DELETE
Allowed Headers: Content-Type, Authorization
Allow Credentials: true
Max Age: 3600
```

### Session-Konfiguration
```
Cookie Name: SESSION_ID
HttpOnly: true
Secure: true (fuer localhost in Entwicklung gelockert)
SameSite: Strict
Path: /
Max-Age: 86400 (24h)
```

### Eingabevalidierung (SECURITY-05)
- Bean-Validation-Annotationen (@NotBlank, @Email, @Size, @Min, @Max)
- Benutzerdefinierte Validatoren fuer Geschaeftsregeln
- Request-Body-Groessenlimit: 1MB
- Maximale String-Laengen gemaess domain-entities.md

---

## Datenbankkonfiguration

### SQLite-Setup
```
Database file: backend/data/vestibular.db
Driver: org.sqlite.JDBC
URL: jdbc:sqlite:./data/vestibular.db
Hibernate DDL: update (Tabellen automatisch erstellen)
Dialect: org.hibernate.community.dialect.SQLiteDialect
```

### Seed-Daten-Strategie
- SQL-Skript: `src/main/resources/data.sql`
- Wird automatisch von Spring Boot beim Start ausgefuehrt
- Bedingt: wird nur ausgefuehrt wenn Tabellen leer sind (Pruefung via CommandLineRunner)

---

## Logging-Konfiguration (SECURITY-03)

### Format
```
%d{yyyy-MM-dd HH:mm:ss.SSS} [%thread] [%X{correlationId}] %-5level %logger{36} - %msg%n
```

### Level
| Paket | Level |
|-------|-------|
| com.vestibular.app | INFO |
| com.vestibular.app.controller | DEBUG (Entwicklung) |
| org.springframework | WARN |
| org.hibernate.SQL | DEBUG (Entwicklung) |

### Korrelations-ID
- Von Filter (UUID) zu Beginn jedes Requests generiert
- Ueber MDC (Mapped Diagnostic Context) propagiert
- In allen Log-Eintraegen des Requests enthalten

---

## Abhaengigkeits-Pinning (SECURITY-10)

### Backend (pom.xml)
- Alle Versionen explizit in der `<properties>`-Sektion
- Spring Boot BOM fuer transitives Versionsmanagement
- `<dependencyManagement>` fuer Override bei Bedarf

### Frontend (package.json)
- Exakte Versionen (ohne ^ oder ~) in Dependencies
- package-lock.json im Repository eingecheckt
- `npm ci` fuer deterministische Installation

---

## PBT-Framework-Konfiguration (PBT-09)

### Backend (jqwik)
```xml
<dependency>
    <groupId>net.jqwik</groupId>
    <artifactId>jqwik</artifactId>
    <version>1.8.4</version>
    <scope>test</scope>
</dependency>
```
- Integration mit JUnit 5 (JUnit Platform)
- Shrinking aktiviert (Standard)
- Seed-Logging: `@Property(seed = "...")` fuer Reproduzierbarkeit
- Benutzerdefinierte Generatoren im Paket `test/generators/`

### Frontend (fast-check)
```json
"devDependencies": {
    "fast-check": "3.15.0"
}
```
- Integration mit Jest (native Assertions)
- Shrinking aktiviert (Standard)
- Seed-Logging via `fc.configureGlobal({ seed: ... })`
- Benutzerdefinierte Arbitraries in `__tests__/arbitraries/`
