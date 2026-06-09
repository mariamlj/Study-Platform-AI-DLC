# NFR-Designmuster -- Einheit 1: Lernkern

## Sicherheitsmuster

### Muster 1: Authentifizierungs-Filterkette (SECURITY-08, SECURITY-12)

```
HTTP Request
    |
    v
[CorsFilter] ──→ Origin validieren (nur localhost:3000)
    |
    v
[SecurityHeadersFilter] ──→ CSP, HSTS, X-Content-Type-Options, X-Frame-Options, Referrer-Policy hinzufuegen
    |
    v
[CorrelationIdFilter] ──→ UUID generieren, MDC setzen, zum Response-Header hinzufuegen
    |
    v
[AuthenticationFilter] ──→ SESSION_ID-Cookie extrahieren
    |                       ├── Kein Cookie -> 401 (falls geschuetzte Route)
    |                       ├── Ungueltige/abgelaufene Session -> 401
    |                       └── Gueltige Session -> userId im Request-Attribut setzen
    v
[RateLimitFilter] ──→ Brute-Force-Sperre pruefen (nur Login-Endpunkt)
    |                  ├── Gesperrt -> 429 Too Many Requests
    |                  └── Nicht gesperrt -> fortfahren
    v
[Controller] ──→ Request verarbeiten
```

**Implementierung**: Spring Security Filterkette mit benutzerdefinierten Filtern.
- Oeffentliche Routen: `/api/users/register`, `/api/users/login`
- Alle anderen Routen: erfordern gueltige Session

### Muster 2: Eingabevalidierungsschicht (SECURITY-05)

```
Controller-Methode
    |
    v
[@Valid Annotation] ──→ Bean Validation (Jakarta)
    |                    ├── @NotBlank, @Email, @Size, @Min, @Max
    |                    └── Validierungsfehler -> 400 Bad Request
    |
    v
[Benutzerdefinierte Validatoren] ──→ Geschaeftsregel-Validierung
    |                    ├── E-Mail-Eindeutigkeit (Registrierung)
    |                    ├── Discipline-Enum-Gueltigkeit
    |                    └── Eigentuemerpruefung (userId-Abgleich)
    |
    v
[Service-Schicht] ──→ Geschaeftslogik-Ausfuehrung
```

**Implementierung**: 
- DTOs mit Jakarta-Validation-Annotationen
- `@ControllerAdvice` zum Abfangen von `MethodArgumentNotValidException`
- Benutzerdefinierte Validatoren als Spring `@Component`

### Muster 3: Globale Ausnahmebehandlung (SECURITY-09, SECURITY-15)

```
Ausnahme irgendwo geworfen
    |
    v
[GlobalExceptionHandler (@ControllerAdvice)]
    |
    ├── ValidationException -> 400 {error: "Ungueltige Daten", details: [...]}
    ├── AuthenticationException -> 401 {error: "Nicht authentifiziert"}
    ├── ForbiddenException -> 403 {error: "Zugriff verweigert"}
    ├── NotFoundException -> 404 {error: "Ressource nicht gefunden"}
    ├── RateLimitException -> 429 {error: "Zu viele Versuche. Versuchen Sie es in X Minuten"}
    └── Exception (generisch) -> 500 {error: "Interner Serverfehler"}
         └── Vollstaendigen Stack-Trace protokollieren (NIEMALS dem Client offenlegen)
```

**Implementierung**: `@RestControllerAdvice` mit `@ExceptionHandler`-Methoden.

### Muster 4: Passwortsicherheit (SECURITY-12)

```
Registrierung:
  password -> BCryptPasswordEncoder.encode(password, strength=10) -> passwordHash -> DB

Anmeldung:
  password + storedHash -> BCryptPasswordEncoder.matches(password, storedHash) -> boolean
```

**Implementierung**: Spring Security `BCryptPasswordEncoder` Bean.

---

## Performance-Muster

### Muster 5: Lazy Loading mit Fetch-Strategie

```
Quiz-Auflistung: SELECT quiz + COUNT(questions) ──→ QuizSummaryDTO (keine Fragen geladen)
Quiz-Ausfuehrung: SELECT quiz JOIN questions ──→ QuizDTO (Fragen eager-loaded)
Inhaltsauflistung: SELECT content (body ausgeschlossen) ──→ ContentSummaryDTO
Inhaltsansicht: SELECT content (vollstaendig) ──→ ContentDTO
```

**Implementierung**: 
- JPA `@EntityGraph` zur Steuerung der Fetch-Strategie
- Getrennte DTOs fuer Summary vs. Full (vermeidet N+1)
- Benutzerdefinierte `@Query` mit Projektionen

### Muster 6: Connection Pooling

```
Anwendung -> HikariCP (Spring Boot Standard) -> SQLite
  - Maximale Pool-Groesse: 10 (SQLite ist Single-Writer)
  - Verbindungs-Timeout: 30s
  - Leerlauf-Timeout: 600s
```

**Implementierung**: Konfiguration in `application.properties`. SQLite unterstuetzt mehrere Reader aber nur einen Writer -- Pool-Groesse begrenzt.

---

## Zuverlaessigkeitsmuster

### Muster 7: Fail-Closed-Authentifizierung (SECURITY-15)

```
Session-Validierung:
  - Jede Ausnahme waehrend der Validierung -> Zugriff VERWEIGERN (401)
  - Niemals fail-open (niemals Zugriff bei Fehler erlauben)
  - Fehler fuer Debugging protokollieren
```

### Muster 8: Transaktionsgrenzen

```
Leseoperationen: @Transactional(readOnly = true)
Schreiboperationen: @Transactional
  - Quiz-Ergebnis-Einreichung: atomar (berechnen + speichern)
  - Benutzerregistrierung: atomar (Eindeutigkeit pruefen + erstellen)
  - Inhaltszugriff: atomar (Dedup pruefen + bei Bedarf erstellen)
```

**Implementierung**: Spring `@Transactional` an Service-Methoden.

---

## Beobachtbarkeitsmuster

### Muster 9: Strukturiertes Logging mit Korrelation (SECURITY-03)

```
Request trifft ein
    |
    v
[CorrelationIdFilter]
    - Generieren: correlationId = UUID.randomUUID()
    - MDC.put("correlationId", correlationId)
    - Response-Header: X-Correlation-Id = correlationId
    |
    v
[Alle nachfolgenden Log-Eintraege enthalten correlationId automatisch]
    - Format: timestamp [thread] [correlationId] level logger - message
    |
    v
[Request abgeschlossen]
    - MDC.remove("correlationId")
```

### Muster 10: Sicherheitsereignis-Logging (SECURITY-14)

```
Ereignisse auf WARN-Level protokolliert:
  - Anmeldefehler (E-Mail, IP, Zeitstempel)
  - Konto gesperrt (E-Mail, failCount, lockUntil)
  - Session abgelaufen (sessionId, userId)
  - Unautorisierter Zugriffsversuch (Pfad, sessionId)
  - Eigentumsverletzung (userId versuchte auf resourceId zuzugreifen, die otherUserId gehoert)

Ereignisse auf INFO-Level protokolliert:
  - Erfolgreiche Anmeldung (userId, E-Mail)
  - Erfolgreiche Registrierung (userId, E-Mail)
  - Abmeldung (userId)
```

---

## Frontend-Muster

### Muster 11: Protected-Route-Muster

```jsx
<ProtectedRoute>
  - Pruefen: useAuth().isAuthenticated
  - Falls false: <Navigate to="/login" />
  - Falls true: children rendern
  - Bei 401-Antwort von API: Auth-State loeschen, zu Login weiterleiten
</ProtectedRoute>
```

### Muster 12: API-Fehlerbehandlung (Frontend)

```
useApi-Hook:
  try {
    response = await fetch(url, options)
    if (response.status === 401) -> abmelden + zu /login weiterleiten
    if (response.status === 429) -> Rate-Limit-Nachricht anzeigen
    if (!response.ok) -> Fehlermeldung aus Body extrahieren
    return response.json()
  } catch (networkError) {
    -> "Verbindungsfehler. Pruefen Sie Ihre Internetverbindung." anzeigen
  }
```

### Muster 13: Formularvalidierung (Client + Server)

```
Client-seitig (sofortiges Feedback):
  - Pflichtfelder: visueller Indikator + Submit deaktivieren
  - E-Mail-Format: Regex-Pruefung bei Blur
  - Passwortlaenge: min 8 Zeichen Pruefung bei Eingabe
  - Passwortbestaetigung: Uebereinstimmungspruefung bei Eingabe

Server-seitig (massgeblich):
  - Alle Validierungen serverseitig wiederholt
  - Serverfehler im Formular angezeigt (z.B. "E-Mail bereits registriert")
  - Client-Validierung ist nur UX -- nie vertrauenswuerdig
```
