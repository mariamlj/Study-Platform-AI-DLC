# Domain-Entitaeten -- Einheit 1: Lernkern

## Entitaet: User

| Attribut | Typ | Constraints | Beschreibung |
|----------|-----|-------------|--------------|
| id | Long | PK, auto-increment | Eindeutiger Bezeichner |
| name | String | NOT NULL, max 100 Zeichen | Name des Studenten |
| email | String | NOT NULL, UNIQUE, max 255 Zeichen, E-Mail-Format | E-Mail fuer Anmeldung |
| passwordHash | String | NOT NULL | Gehashtes Passwort (bcrypt) |
| createdAt | LocalDateTime | NOT NULL, default NOW | Erstellungsdatum |

## Entitaet: Content

| Attribut | Typ | Constraints | Beschreibung |
|----------|-----|-------------|--------------|
| id | Long | PK, auto-increment | Eindeutiger Bezeichner |
| title | String | NOT NULL, max 200 Zeichen | Titel des Materials |
| body | String (TEXT) | NOT NULL | Inhalt als Text/Markdown |
| discipline | Discipline (Enum) | NOT NULL | ENEM-Bereich |
| createdAt | LocalDateTime | NOT NULL, default NOW | Erstellungsdatum |

## Entitaet: Quiz

| Attribut | Typ | Constraints | Beschreibung |
|----------|-----|-------------|--------------|
| id | Long | PK, auto-increment | Eindeutiger Bezeichner |
| title | String | NOT NULL, max 200 Zeichen | Titel des Quiz |
| discipline | Discipline (Enum) | NOT NULL | ENEM-Bereich |
| createdAt | LocalDateTime | NOT NULL, default NOW | Erstellungsdatum |

## Entitaet: Question

| Attribut | Typ | Constraints | Beschreibung |
|----------|-----|-------------|--------------|
| id | Long | PK, auto-increment | Eindeutiger Bezeichner |
| quizId | Long | FK -> Quiz.id, NOT NULL | Quiz, zu dem sie gehoert |
| statement | String (TEXT) | NOT NULL | Aufgabenstellung |
| optionA | String | NOT NULL, max 500 Zeichen | Alternative A |
| optionB | String | NOT NULL, max 500 Zeichen | Alternative B |
| optionC | String | NOT NULL, max 500 Zeichen | Alternative C |
| optionD | String | NOT NULL, max 500 Zeichen | Alternative D |
| optionE | String | NULL (optional), max 500 Zeichen | Alternative E |
| correctAnswer | String | NOT NULL, Enum (A,B,C,D,E) | Korrekte Antwort |
| explanation | String (TEXT) | NOT NULL | Erklaerung der Loesung |

## Entitaet: QuizResult

| Attribut | Typ | Constraints | Beschreibung |
|----------|-----|-------------|--------------|
| id | Long | PK, auto-increment | Eindeutiger Bezeichner |
| userId | Long | FK -> User.id, NOT NULL | Student, der das Quiz absolviert hat |
| quizId | Long | FK -> Quiz.id, NOT NULL | Absolviertes Quiz |
| correctCount | Integer | NOT NULL, >= 0 | Richtig beantwortete Fragen |
| totalCount | Integer | NOT NULL, > 0 | Gesamtzahl der Fragen |
| percentage | Double | NOT NULL, 0.0-100.0 | Trefferquote in Prozent |
| completedAt | LocalDateTime | NOT NULL, default NOW | Abschlussdatum |

## Entitaet: ContentAccess

| Attribut | Typ | Constraints | Beschreibung |
|----------|-----|-------------|--------------|
| id | Long | PK, auto-increment | Eindeutiger Bezeichner |
| userId | Long | FK -> User.id, NOT NULL | Student, der zugegriffen hat |
| contentId | Long | FK -> Content.id, NOT NULL | Aufgerufenes Material |
| accessedAt | LocalDateTime | NOT NULL, default NOW | Datum/Uhrzeit des Zugriffs |

## Enum: Discipline

| Wert | Bezeichnung (pt-BR) |
|------|---------------------|
| LINGUAGENS | Linguagens, Codigos e suas Tecnologias |
| MATEMATICA | Matematica e suas Tecnologias |
| CIENCIAS_HUMANAS | Ciencias Humanas e suas Tecnologias |
| CIENCIAS_NATUREZA | Ciencias da Natureza e suas Tecnologias |

## Beziehungen

```
User (1) ──── (N) QuizResult
User (1) ──── (N) ContentAccess
Quiz (1) ──── (N) Question
Quiz (1) ──── (N) QuizResult
Content (1) ──── (N) ContentAccess
```

## Session (Im Arbeitsspeicher)

| Attribut | Typ | Beschreibung |
|----------|-----|--------------|
| sessionId | String (UUID) | Session-ID (HttpOnly-Cookie) |
| userId | Long | Zugeordneter Benutzer |
| createdAt | LocalDateTime | Erstellung der Session |
| expiresAt | LocalDateTime | Ablaufzeit (24h nach Erstellung) |

> Sessions werden im Arbeitsspeicher gespeichert (ConcurrentHashMap). Sie gehen beim Neustart des Servers verloren -- fuer ein lokales MVP akzeptabel.
