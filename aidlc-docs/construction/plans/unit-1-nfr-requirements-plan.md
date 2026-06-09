# NFR Requirements Plan -- Einheit 1: Lernkern

## Kontext
Uebergeordnete NFRs bereits in requirements.md definiert (NFR-01 bis NFR-06). Diese Phase detailliert spezifische technische Entscheidungen fuer die Implementierung.

---

## Klaerungsfragen

Bitte beantworten Sie die folgenden Fragen, indem Sie den Buchstaben der gewaehlten Option nach dem Tag [Answer] eintragen:

### Frage 1
Bezueglich der Java-Version fuer das Spring Boot Backend:

A) Java 17 (LTS, breit unterstuetzt, Minimum fuer Spring Boot 3.x)

B) Java 21 (neuestes LTS, Virtual Threads, Pattern Matching)

X) Sonstiges (bitte nach dem Tag [Answer]: beschreiben)

[Answer]: B

### Frage 2
Bezueglich des Build-Tools fuer das Backend:

A) Maven (XML, am weitesten verbreitet, umfangreiche Dokumentation)

B) Gradle (Groovy/Kotlin DSL, kompakter, schnellere Builds)

X) Sonstiges (bitte nach dem Tag [Answer]: beschreiben)

[Answer]: A

### Frage 3
Bezueglich des Datenzugriffs mit SQLite in Spring Boot:

A) Spring Data JPA + Hibernate (vollstaendiges ORM, annotierte Entities, abgeleitete Queries)

B) Spring JDBC Template (direktes SQL, mehr Kontrolle, weniger Abstraktion)

C) JOOQ (typsicheres SQL, Code-Generierung aus dem Schema)

X) Sonstiges (bitte nach dem Tag [Answer]: beschreiben)

[Answer]: A

### Frage 4
Bezueglich Logging im Backend:

A) SLF4J + Logback (Spring Boot Standard, XML-Konfiguration)

B) SLF4J + Log4j2 (mehr Features, Async-Logging)

X) Sonstiges (bitte nach dem Tag [Answer]: beschreiben)

[Answer]: A

---

## Ausfuehrungsplan

### Phase 1: NFR-Bewertung
- [x] Performance-Anforderungen fuer Einheit 1 detaillieren
- [x] Sicherheitsanforderungen fuer Einheit 1 detaillieren
- [x] Testbarkeitsanforderungen detaillieren (PBT-09 Framework-Auswahl)
- [x] In nfr-requirements.md dokumentieren

### Phase 2: Tech-Stack-Entscheidungen
- [x] Spezifische Versionen aller Abhaengigkeiten festlegen
- [x] Sicherheitskonfigurationen definieren (Header, CORS, Session)
- [x] Test-Frameworks definieren (JUnit 5, jqwik, Jest, fast-check)
- [x] In tech-stack-decisions.md dokumentieren
