# Logische Komponenten -- Einheit 1: Lernkern

## Backend - Logische Komponenten

### Sicherheitsschicht

| Komponente | Typ | Verantwortlichkeit |
|-----------|-----|-------------------|
| CorsFilter | Filter (Reihenfolge 1) | Origin validieren, CORS-Header setzen |
| SecurityHeadersFilter | Filter (Reihenfolge 2) | Sicherheits-Response-Header hinzufuegen (CSP, HSTS, etc.) |
| CorrelationIdFilter | Filter (Reihenfolge 3) | Korrelations-ID generieren, MDC setzen |
| AuthenticationFilter | Filter (Reihenfolge 4) | Session-Cookie validieren, Benutzerkontext setzen |
| RateLimitFilter | Filter (Reihenfolge 5) | Brute-Force-Sperre am Login-Endpunkt pruefen |
| SessionManager | Component | In-Memory-Session-Speicher (ConcurrentHashMap) |
| BruteForceProtection | Component | Fehlgeschlagene Anmeldeversuche verfolgen, Sperren verwalten |

### Validierungsschicht

| Komponente | Typ | Verantwortlichkeit |
|-----------|-----|-------------------|
| RegisterDTO | DTO + Validierung | @NotBlank name, @Email email, @Size(min=8) password |
| LoginDTO | DTO + Validierung | @NotBlank @Email email, @NotBlank password |
| QuizSubmitDTO | DTO + Validierung | @NotNull quizId, @NotEmpty answers-Map |
| GlobalExceptionHandler | @ControllerAdvice | Ausnahmen auf HTTP-Fehlerantworten abbilden |

### Datenzugriffsschicht

| Komponente | Typ | Verantwortlichkeit |
|-----------|-----|-------------------|
| UserRepository | JpaRepository | findByEmailIgnoreCase, existsByEmailIgnoreCase |
| ContentRepository | JpaRepository | findByDisciplineOrderByCreatedAtDesc |
| QuizRepository | JpaRepository | findByDisciplineWithQuestionCount |
| QuestionRepository | JpaRepository | findByQuizId |
| QuizResultRepository | JpaRepository | save, findByUserIdAndCompletedAtAfter |
| ContentAccessRepository | JpaRepository | existsByUserIdAndContentIdAndAccessedAtBetween, save |

### Konfigurationskomponenten

| Komponente | Typ | Verantwortlichkeit |
|-----------|-----|-------------------|
| SecurityConfig | @Configuration | Filterkette konfigurieren, oeffentliche/geschuetzte Routen |
| CorsConfig | @Configuration | CORS-Richtlinie (localhost:3000) |
| WebConfig | @Configuration | Request-Body-Groessenlimit, statische Ressourcen |
| JpaConfig | @Configuration | SQLite-Dialect, Connection Pool |

---

## Frontend - Logische Komponenten

### Auth-Schicht

| Komponente | Typ | Verantwortlichkeit |
|-----------|-----|-------------------|
| AuthContext | React Context | Benutzerstatus speichern, Auth-Methoden bereitstellen |
| useAuth | Custom Hook | login, register, logout, isAuthenticated, user |
| ProtectedRoute | HOC/Wrapper | Zu /login weiterleiten falls nicht authentifiziert |
| authService | API Service | HTTP-Aufrufe an /api/users/* |

### API-Schicht

| Komponente | Typ | Verantwortlichkeit |
|-----------|-----|-------------------|
| useApi | Custom Hook | Zentralisierter Fetch mit Auth-Cookie, Fehlerbehandlung |
| API_BASE_URL | Konstante | http://localhost:8080/api |
| Error-Interceptor | Logik in useApi | 401 behandeln (Abmelden), 429 (Rate-Limit), Netzwerkfehler |

### UI-Schicht

| Komponente | Typ | Verantwortlichkeit |
|-----------|-----|-------------------|
| Sidebar | Layout-Komponente | Navigationsmenue, responsiv (Desktop fixiert / Mobil Overlay) |
| DisciplineFilter | Filter-Komponente | 4 Fachbereich-Buttons + "Alle" |
| LoadingSpinner | Feedback-Komponente | Visueller Ladeindikator |
| ErrorMessage | Feedback-Komponente | Fehleranzeige mit Wiederholungsoption |
| ContentCard | Anzeige-Komponente | Material-Vorschaukarte |
| QuestionCard | Interaktive Komponente | Frage mit Optionen + Feedback-Anzeige |

### Routing-Schicht

| Komponente | Typ | Verantwortlichkeit |
|-----------|-----|-------------------|
| App.js | Router-Root | BrowserRouter + Route-Definitionen |
| PublicRoutes | Route-Gruppe | /login, /register (Weiterleitung falls authentifiziert) |
| ProtectedRoutes | Route-Gruppe | Alle anderen Routen (erfordern Auth) |

---

## Komponenten-Interaktionsdiagramm

```
+------------------------------------------------------------------+
|                        FRONTEND (React)                            |
|                                                                    |
|  [AuthContext] <── [useAuth] <── [ProtectedRoute]                |
|       |                                                            |
|       v                                                            |
|  [useApi] ──→ fetch() ──→ HTTP ──→ Backend                       |
|       |                                                            |
|  [Seiten] ──→ [Komponenten] ──→ [Hooks]                          |
+------------------------------------------------------------------+
                              |
                         HTTP REST
                              |
+------------------------------------------------------------------+
|                     BACKEND (Spring Boot)                          |
|                                                                    |
|  [Filter: CORS -> Header -> CorrelationId -> Auth -> RateLimit]  |
|       |                                                            |
|       v                                                            |
|  [Controller] ──→ [@Valid DTOs] ──→ [Services]                   |
|                                           |                        |
|                                           v                        |
|                                    [Repositories] ──→ [SQLite]    |
|                                                                    |
|  [GlobalExceptionHandler] <── faengt alle Ausnahmen ab            |
|  [SessionManager] <── ConcurrentHashMap (In-Memory)              |
|  [BruteForceProtection] <── ConcurrentHashMap (In-Memory)        |
+------------------------------------------------------------------+
```

---

## In-Memory-Speicher (Einheit 1)

| Speicher | Datenstruktur | Schluessel | Wert | Bereinigung |
|----------|--------------|-----------|------|-------------|
| Sessions | ConcurrentHashMap | sessionId (UUID) | {userId, expiresAt} | Bei Ablaufpruefung oder Abmeldung |
| Fehlgeschlagene Anmeldungen | ConcurrentHashMap | email (Kleinbuchstaben) | {failCount, lockUntil} | Bei erfolgreicher Anmeldung (Zuruecksetzen) |

> **Hinweis**: In-Memory-Speicher sind fuer ein lokales MVP akzeptabel. Daten gehen beim Neustart des Servers verloren. Fuer Produktion auf Redis oder Datenbank migrieren.

---

## Zusammenfassung der Sicherheitskonformitaet

| SECURITY-Regel | Angewandtes Muster | Komponente |
|---------------|-------------------|-----------|
| SECURITY-03 | Muster 9: Strukturiertes Logging | CorrelationIdFilter + Logback-Konfiguration |
| SECURITY-04 | Muster 1: Filterkette | SecurityHeadersFilter |
| SECURITY-05 | Muster 2: Eingabevalidierung | DTOs + Bean Validation + Benutzerdefinierte Validatoren |
| SECURITY-08 | Muster 1: Filterkette | AuthenticationFilter + SessionManager |
| SECURITY-09 | Muster 3: Ausnahmebehandlung | GlobalExceptionHandler |
| SECURITY-10 | -- | pom.xml + package-lock.json (fixierte Versionen) |
| SECURITY-11 | Muster 1: Filterkette | RateLimitFilter + BruteForceProtection |
| SECURITY-12 | Muster 4: Passwortsicherheit | BCryptPasswordEncoder + Session-Cookies |
| SECURITY-14 | Muster 10: Sicherheitsereignisse | WARN-Level-Logging bei Auth-Fehlern |
| SECURITY-15 | Muster 7: Fail-Closed | AuthenticationFilter (Zugriff bei jedem Fehler verweigern) |
