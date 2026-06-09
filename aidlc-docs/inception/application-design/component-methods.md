# Komponentenmethoden -- Lernplattform fuer Vestibular

> **Hinweis**: Detaillierte Geschaeftsregeln werden im Functional Design (CONSTRUCTION-Phase) definiert. Hier stehen die uebergeordneten Signaturen.

## Backend -- Controller

### AuthController
| Methode | HTTP | Endpunkt | Eingabe | Ausgabe |
|---------|------|----------|---------|---------|
| register | POST | /api/users/register | RegisterDTO (Name, E-Mail, Passwort) | UserDTO |
| login | POST | /api/users/login | LoginDTO (E-Mail, Passwort) | TokenDTO |
| logout | POST | /api/users/logout | - (Session-Cookie) | void |
| getProfile | GET | /api/users/me | - (Auth-Header) | UserDTO |

### ContentController
| Methode | HTTP | Endpunkt | Eingabe | Ausgabe |
|---------|------|----------|---------|---------|
| listByDiscipline | GET | /api/contents?discipline={d} | discipline (Query-Parameter) | Liste von ContentSummaryDTO |
| getById | GET | /api/contents/{id} | id (Pfad-Parameter) | ContentDTO |

### QuizController
| Methode | HTTP | Endpunkt | Eingabe | Ausgabe |
|---------|------|----------|---------|---------|
| listByDiscipline | GET | /api/quizzes?discipline={d} | discipline (Query-Parameter) | Liste von QuizSummaryDTO |
| getById | GET | /api/quizzes/{id} | id (Pfad-Parameter) | QuizDTO (mit Fragen) |
| submitResult | POST | /api/quiz-results | QuizResultDTO (quizId, Antworten) | QuizResultResponseDTO |

### UploadController
| Methode | HTTP | Endpunkt | Eingabe | Ausgabe |
|---------|------|----------|---------|---------|
| uploadMaterial | POST | /api/uploads | file (Multipart) | UploadedMaterialDTO |
| listMyMaterials | GET | /api/uploads | - (Auth) | Liste von UploadedMaterialDTO |
| getGeneratedQuiz | GET | /api/uploads/{id}/quiz | materialId (Pfad) | Liste von GeneratedQuestionDTO |

### FlashcardController
| Methode | HTTP | Endpunkt | Eingabe | Ausgabe |
|---------|------|----------|---------|---------|
| create | POST | /api/flashcards | FlashcardCreateDTO (Vorderseite, Rueckseite, Fachbereich) | FlashcardDTO |
| list | GET | /api/flashcards | - (Auth) | Liste von FlashcardDTO |
| update | PUT | /api/flashcards/{id} | FlashcardUpdateDTO | FlashcardDTO |
| delete | DELETE | /api/flashcards/{id} | id (Pfad) | void |
| getReviewQueue | GET | /api/flashcards/review | - (Auth) | Liste von FlashcardDTO (ausstehend) |
| submitReview | POST | /api/flashcards/{id}/review | ReviewDTO (quality: 0-5) | FlashcardDTO (aktualisiert) |

### ProgressController
| Methode | HTTP | Endpunkt | Eingabe | Ausgabe |
|---------|------|----------|---------|---------|
| getWeeklyProgress | GET | /api/progress/weekly | - (Auth) | WeeklyProgressDTO |

---

## Backend -- Services

### AuthService
| Methode | Eingabe | Ausgabe | Zweck |
|---------|---------|---------|-------|
| register(dto) | RegisterDTO | User | Benutzer mit gehashtem Passwort erstellen |
| authenticate(dto) | LoginDTO | Token | Zugangsdaten validieren, Token/Session generieren |
| invalidateSession(token) | String | void | Session beenden |
| getCurrentUser(token) | String | User | Benutzer ueber Session abrufen |

### ContentService
| Methode | Eingabe | Ausgabe | Zweck |
|---------|---------|---------|-------|
| findByDiscipline(discipline) | String | Liste von Content | Materialien nach Fachbereich auflisten |
| findById(id, userId) | Long, Long | Content | Material abrufen und Zugriff aufzeichnen |

### QuizService
| Methode | Eingabe | Ausgabe | Zweck |
|---------|---------|---------|-------|
| findByDiscipline(discipline) | String | Liste von Quiz | Quizzes nach Fachbereich auflisten |
| findById(id) | Long | Quiz | Quiz mit Fragen abrufen |
| submitResult(userId, dto) | Long, QuizResultDTO | QuizResult | Ergebnis berechnen und speichern |

### QuizGeneratorService
| Methode | Eingabe | Ausgabe | Zweck |
|---------|---------|---------|-------|
| generateFromText(text, materialId) | String, Long | Liste von GeneratedQuestion | Lueckentext- und Wahr/Falsch-Fragen generieren |
| extractSentences(text) | String | Liste von String | Saetze aus Text extrahieren |
| generateCloze(sentence) | String | GeneratedQuestion | Lueckentextfrage generieren |
| generateTrueFalse(sentence) | String | GeneratedQuestion | Wahr/Falsch-Frage generieren |

### FlashcardService
| Methode | Eingabe | Ausgabe | Zweck |
|---------|---------|---------|-------|
| create(userId, dto) | Long, FlashcardCreateDTO | Flashcard | Karteikarte erstellen |
| findByUser(userId) | Long | Liste von Flashcard | Karteikarten des Benutzers auflisten |
| update(id, userId, dto) | Long, Long, FlashcardUpdateDTO | Flashcard | Karteikarte aktualisieren |
| delete(id, userId) | Long, Long | void | Karteikarte loeschen |
| getReviewQueue(userId) | Long | Liste von Flashcard | Karten mit nextReview <= heute |
| submitReview(id, userId, quality) | Long, Long, int | Flashcard | SM-2 anwenden und aktualisieren |

### ProgressService
| Methode | Eingabe | Ausgabe | Zweck |
|---------|---------|---------|-------|
| getWeeklyProgress(userId) | Long | WeeklyProgress | Metriken der letzten 7 Tage berechnen |

---

## Frontend -- Hooks

### useAuth
| Methode/Status | Typ | Zweck |
|---------------|-----|-------|
| user | User oder null | Aktuell angemeldeter Benutzer |
| isAuthenticated | boolean | Ob authentifiziert |
| login(email, password) | async function | Anmelden |
| register(name, email, password) | async function | Registrieren |
| logout() | async function | Abmelden |

### useApi
| Methode | Typ | Zweck |
|---------|-----|-------|
| get(url) | async function | GET mit Auth-Header |
| post(url, data) | async function | POST mit Auth-Header |
| put(url, data) | async function | PUT mit Auth-Header |
| del(url) | async function | DELETE mit Auth-Header |
| loading | boolean | Ladezustand |
| error | string oder null | Fehlermeldung |

### useQuiz
| Methode/Status | Typ | Zweck |
|---------------|-----|-------|
| currentQuestion | number | Index der aktuellen Frage |
| answers | Map | Ausgewaehlte Antworten |
| selectAnswer(questionId, answer) | function | Antwort registrieren |
| nextQuestion() | function | Zur naechsten Frage |
| submitQuiz() | async function | Antworten absenden |
| result | QuizResult oder null | Ergebnis nach Absenden |

### useFlashcardReview
| Methode/Status | Typ | Zweck |
|---------------|-----|-------|
| currentCard | Flashcard oder null | Aktuelle Karte der Wiederholung |
| isFlipped | boolean | Ob Rueckseite angezeigt wird |
| flip() | function | Karte umdrehen |
| submitQuality(quality) | async function | Bewertung absenden (0-5) |
| remaining | number | Verbleibende Karten in der Sitzung |
| completed | boolean | Ob Sitzung beendet |
