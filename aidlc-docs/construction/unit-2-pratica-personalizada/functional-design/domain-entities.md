# Domain-Entitaeten -- Einheit 2: Personalisierte Uebung

## Entitaet: UploadedMaterial

| Attribut | Typ | Constraints | Beschreibung |
|----------|-----|-------------|--------------|
| id | Long | PK, auto-increment | Eindeutiger Bezeichner |
| userId | Long | FK -> User.id, NOT NULL | Student, der hochgeladen hat |
| originalFilename | String | NOT NULL, max 255 | Originaler Dateiname |
| textContent | String (TEXT) | NOT NULL, min 50 Woerter | Extrahierter Dateiinhalt |
| uploadedAt | LocalDateTime | NOT NULL, default NOW | Upload-Datum |

## Entitaet: GeneratedQuestion

| Attribut | Typ | Constraints | Beschreibung |
|----------|-----|-------------|--------------|
| id | Long | PK, auto-increment | Eindeutiger Bezeichner |
| materialId | Long | FK -> UploadedMaterial.id, NOT NULL | Ursprungsmaterial |
| type | QuestionType (Enum) | NOT NULL | CLOZE oder TRUE_FALSE |
| statement | String (TEXT) | NOT NULL | Aufgabenstellung |
| correctAnswer | String | NOT NULL, max 500 | Korrekte Antwort |
| createdAt | LocalDateTime | NOT NULL, default NOW | Erstellungsdatum |

## Entitaet: Flashcard

| Attribut | Typ | Constraints | Beschreibung |
|----------|-----|-------------|--------------|
| id | Long | PK, auto-increment | Eindeutiger Bezeichner |
| userId | Long | FK -> User.id, NOT NULL | Eigentuemer der Karteikarte |
| front | String (TEXT) | NOT NULL, max 1000 | Vorderseite (Frage) |
| back | String (TEXT) | NOT NULL, max 1000 | Rueckseite (Antwort) |
| discipline | Discipline (Enum) | NOT NULL | Fachbereich |
| interval | Integer | NOT NULL, default 1 | Tage bis zur naechsten Wiederholung |
| easeFactor | Double | NOT NULL, default 2.5 | Leichtigkeitsfaktor SM-2 |
| repetitions | Integer | NOT NULL, default 0 | Aufeinanderfolgende Wiederholungen mit quality >= 3 |
| nextReviewDate | LocalDate | NOT NULL, default HEUTE | Datum der naechsten Wiederholung |
| createdAt | LocalDateTime | NOT NULL, default NOW | Erstellungsdatum |

## Enum: QuestionType

| Wert | Beschreibung |
|------|--------------|
| CLOZE | Lueckentext |
| TRUE_FALSE | Wahr oder Falsch |

## Beziehungen

```
User (1) ──── (N) UploadedMaterial
User (1) ──── (N) Flashcard
UploadedMaterial (1) ──── (N) GeneratedQuestion
```
