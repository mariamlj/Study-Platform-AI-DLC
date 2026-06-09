# Abhaengigkeiten der Arbeitseinheiten -- Lernplattform fuer Vestibular

## Abhaengigkeitsmatrix

| Einheit | Abhaengig von | Grund |
|---------|--------------|-------|
| Einheit 1: Lernkern | -- (keine) | Basis des Systems, wird zuerst implementiert |
| Einheit 2: Personalisierte Uebung | Einheit 1 | Verwendet AuthService, SecurityConfig, Sidebar, ProtectedRoute, useAuth, useApi. Generiertes Quiz nutzt QuizPage-Muster wieder. |
| Einheit 3: Fortschritt und Feinschliff | Einheit 1, Einheit 2 | Fragt Daten von QuizResult, ContentAccess und Flashcard ab, die von vorherigen Einheiten generiert wurden |

## Implementierungsreihenfolge

```
Einheit 1: Lernkern
    |
    | (abhaengig von Auth, Navigation, Basisinfrastruktur)
    v
Einheit 2: Personalisierte Uebung
    |
    | (abhaengig von Daten generiert durch Einheit 1 und Einheit 2)
    v
Einheit 3: Fortschritt und Feinschliff
```

**Obligatorische Reihenfolge**: Einheit 1 -> Einheit 2 -> Einheit 3 (keine Parallelisierung moeglich)

## Gemeinsame Komponenten (erstellt in Einheit 1, wiederverwendet in den uebrigen)

### Backend - Gemeinsam
| Komponente | Erstellt in | Verwendet von |
|-----------|-------------|---------------|
| SecurityConfig | Einheit 1 | Einheit 2, Einheit 3 |
| GlobalExceptionHandler | Einheit 1 | Einheit 2, Einheit 3 |
| User-Model + UserRepository | Einheit 1 | Einheit 2, Einheit 3 |
| CorsConfig | Einheit 1 | Einheit 2, Einheit 3 |
| Discipline-Enum | Einheit 1 | Einheit 2 |
| Basis-DTOs (Fehlerantworten) | Einheit 1 | Einheit 2, Einheit 3 |

### Frontend - Gemeinsam
| Komponente | Erstellt in | Verwendet von |
|-----------|-------------|---------------|
| Sidebar | Einheit 1 | Einheit 2, Einheit 3 |
| ProtectedRoute | Einheit 1 | Einheit 2, Einheit 3 |
| useAuth-Hook | Einheit 1 | Einheit 2, Einheit 3 |
| useApi-Hook | Einheit 1 | Einheit 2, Einheit 3 |
| LoadingSpinner | Einheit 1 | Einheit 2, Einheit 3 |
| ErrorMessage | Einheit 1 | Einheit 2, Einheit 3 |
| App.js (Routing) | Einheit 1 | Einheit 2 (Routen hinzufuegen), Einheit 3 (Routen hinzufuegen) |
| DisciplineFilter | Einheit 1 | Einheit 2 |

## Integrationspunkte

### Einheit 1 -> Einheit 2
- FlashcardController und UploadController verwenden dasselbe Authentifizierungsmuster (SecurityConfig)
- UploadPage und FlashcardListPage verwenden Sidebar und ProtectedRoute
- Generiertes Quiz nutzt QuestionCard-Komponente und Feedback-Muster wieder

### Einheit 2 -> Einheit 3
- ProgressService fragt FlashcardRepository ab (erstellt in Einheit 2)
- ProgressService fragt QuizResultRepository und ContentAccessRepository ab (erstellt in Einheit 1)
- ProfilePage verwendet Sidebar und ProtectedRoute (erstellt in Einheit 1)

## Risikominderung
- **Einheit 1 ist die groesste und kritischste** -- bei Verzoegerung wird alles beeinflusst. Minderung: Fokus auf minimales funktionales MVP.
- **Einheit 2 hat einen komplexen Algorithmus (SM-2)** -- Fehlerrisiko. Minderung: PBT mit gut definierten Eigenschaften.
- **Einheit 3 ist die kleinste und einfachste** -- geringes Risiko. Nur aggregierte Abfragen und UI.
