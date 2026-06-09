# NFR-Anforderungen -- Einheit 1: Lernkern

## Performance-Anforderungen

| Anforderung | Ziel | Messung |
|-------------|------|---------|
| API-Antwortzeit (einfaches CRUD) | < 200ms (p95) | Zeit zwischen Request und Response |
| API-Antwortzeit (Abfragen mit Joins) | < 500ms (p95) | Quiz mit Fragen, Auflistungen |
| Ladezeit der Hauptseite | < 3s (First Contentful Paint) | Lighthouse/DevTools |
| JS-Bundle-Groesse | < 500KB (gzipped) | Build-Ausgabe |
| Gleichzeitige Verbindungen | 100 Benutzer | Lokaler Lasttest |

## Sicherheitsanforderungen (Security-Baseline-Konformitaet)

| Regel | Anforderung fuer Einheit 1 | Status |
|-------|---------------------------|--------|
| SECURITY-01 | SQLite: Verschluesselung im Ruhezustand nicht zutreffend (lokale Entwicklung). TLS: nicht zutreffend (localhost). | Nicht zutreffend (lokal) |
| SECURITY-02 | Zugriffsprotokollierung: nicht zutreffend (kein Load Balancer/API Gateway) | Nicht zutreffend (lokal) |
| SECURITY-03 | SLF4J + Logback strukturiertes Logging. Korrelations-ID pro Request. Keine PII in Logs. | Anwendbar |
| SECURITY-04 | HTTP-Header: CSP, HSTS, X-Content-Type-Options, X-Frame-Options, Referrer-Policy | Anwendbar |
| SECURITY-05 | Eingabevalidierung an allen Endpunkten (Bean Validation + benutzerdefiniert). Parametrisierte Abfragen (JPA). | Anwendbar |
| SECURITY-06 | Nicht zutreffend (keine IAM-Richtlinien -- lokale App) | Nicht zutreffend |
| SECURITY-07 | Nicht zutreffend (keine Netzwerkkonfiguration -- localhost) | Nicht zutreffend |
| SECURITY-08 | Auth-Filter an allen Routen (ausser /register, /login). Eigentuemerpruefung bei Ressourcen. Restriktives CORS. Serverseitige Session-Validierung. | Anwendbar |
| SECURITY-09 | Generische Fehlerantworten (keine Stack-Traces). Keine Standard-Zugangsdaten. | Anwendbar |
| SECURITY-10 | Abhaengigkeits-Pinning (fixierte pom.xml-Versionen, package-lock.json). | Anwendbar |
| SECURITY-11 | Auth in dediziertem Modul isoliert. Rate-Limiting beim Login. | Anwendbar |
| SECURITY-12 | bcrypt-Passwort-Hashing. Session-Cookies HttpOnly/Secure/SameSite. Brute-Force-Schutz (5 Versuche -> 15 Min Sperre). | Anwendbar |
| SECURITY-13 | Nicht zutreffend (keine Deserialisierung externer Daten, kein CDN) | Nicht zutreffend |
| SECURITY-14 | Protokollierung von Auth-Fehlern. Log-Aufbewahrung: lokale Datei (Entwicklung). | Anwendbar (vereinfacht) |
| SECURITY-15 | Globaler Exception-Handler. Fail-Closed bei Auth-Fehlern. Ressourcen-Bereinigung in Fehlerpfaden. | Anwendbar |

## Testbarkeitsanforderungen (PBT-Konformitaet)

| Regel | Anforderung fuer Einheit 1 | Status |
|-------|---------------------------|--------|
| PBT-01 | Eigenschaften im Functional Design identifiziert (Round-Trip, Invariante, Idempotenz) | Erledigt |
| PBT-09 | Framework: jqwik (Java/Backend), fast-check (JS/Frontend) | Anwendbar |
| PBT-07 | Benutzerdefinierte Generatoren fuer Domain-Objekte (User, Quiz, Question) | Anwendbar |
| PBT-08 | Shrinking aktiviert, Seed-Logging in CI | Anwendbar |
| PBT-10 | PBT ergaenzt beispielbasierte Tests (ersetzt sie nicht) | Anwendbar |

## Zuverlaessigkeitsanforderungen

| Anforderung | Beschreibung |
|-------------|--------------|
| Fehlerbehandlung | Globaler Exception-Handler faengt alle unbehandelten Ausnahmen ab |
| Graceful Degradation | Bei abgelaufener Session Weiterleitung zum Login (kein Absturz) |
| Datenintegritaet | Transaktionen bei Schreiboperationen (Quiz-Ergebnis, Inhaltszugriff) |
| Eingabebereinigung | HTML/Script in Texteingaben ablehnen |

## Wartbarkeitsanforderungen

| Anforderung | Beschreibung |
|-------------|--------------|
| Code-Organisation | Getrennte Schichten (Controller/Service/Repository) |
| Dokumentation | Javadoc an oeffentlichen Services, JSDoc an Hooks |
| Testabdeckung | Mindestens 70% in Services (Geschaeftslogik) |
| Abhaengigkeitsverwaltung | Fixierte Versionen, keine Bereiche |
