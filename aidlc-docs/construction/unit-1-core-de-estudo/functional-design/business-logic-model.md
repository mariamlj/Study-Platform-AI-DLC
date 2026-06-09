# Geschaeftslogik-Modell -- Einheit 1: Lernkern

## Ablauf 1: Benutzerregistrierung

```
Eingabe: name, email, password
  |
  v
[Eingabe validieren]
  - name: nicht leer, max 100 Zeichen
  - email: gueltiges Format, max 255 Zeichen
  - password: min 8 Zeichen
  |
  v
[E-Mail-Eindeutigkeit pruefen]
  - Abfrage UserRepository.findByEmail(email.toLowerCase())
  - Falls vorhanden -> 409 Conflict "E-Mail bereits registriert"
  |
  v
[Passwort hashen]
  - bcrypt(password, cost=10) -> passwordHash
  |
  v
[Benutzer speichern]
  - UserRepository.save(User{name, email, passwordHash, createdAt=now})
  |
  v
[Session erstellen]
  - sessionId = UUID.randomUUID()
  - Im Arbeitsspeicher speichern: sessionId -> {userId, expiresAt=now+24h}
  - Cookie setzen: SESSION_ID=sessionId; HttpOnly; Secure; SameSite=Strict; Path=/; Max-Age=86400
  |
  v
Ausgabe: UserDTO{id, name, email} + Session-Cookie
```

## Ablauf 2: Benutzeranmeldung

```
Eingabe: email, password
  |
  v
[Brute-Force-Sperre pruefen]
  - failedAttempts-Map nach email.toLowerCase() durchsuchen
  - Falls gesperrt (lockUntil > now) -> 429 Too Many Requests "Versuchen Sie es in X Minuten erneut"
  |
  v
[Benutzer finden]
  - UserRepository.findByEmail(email.toLowerCase())
  - Falls nicht gefunden -> Fehlzaehler erhoehen, 401 "E-Mail oder Passwort falsch" zurueckgeben
  |
  v
[Passwort verifizieren]
  - bcrypt.verify(password, user.passwordHash)
  - Falls nicht uebereinstimmend -> Fehlzaehler erhoehen (falls >= 5: 15 Min sperren), 401 "E-Mail oder Passwort falsch" zurueckgeben
  |
  v
[Fehlzaehler zuruecksetzen]
  - E-Mail aus failedAttempts-Map entfernen
  |
  v
[Session erstellen]
  - Gleich wie beim Registrierungsablauf
  |
  v
Ausgabe: UserDTO{id, name, email} + Session-Cookie
```

## Ablauf 3: Session-Validierung (Interceptor/Filter)

```
Eingabe: HTTP-Request mit SESSION_ID-Cookie
  |
  v
[Session-ID aus Cookie extrahieren]
  - Falls kein Cookie -> 401 Unauthorized
  |
  v
[Session nachschlagen]
  - sessionMap.get(sessionId)
  - Falls nicht gefunden -> 401 Unauthorized
  |
  v
[Ablauf pruefen]
  - Falls session.expiresAt < now -> aus Map entfernen, 401 Unauthorized
  |
  v
[Benutzerkontext setzen]
  - userId an Request-Kontext anhaengen (ThreadLocal oder Request-Attribut)
  |
  v
Ausgabe: Request wird mit authentifizierter userId fortgesetzt
```

## Ablauf 4: Inhaltsauflistung

```
Eingabe: discipline (Query-Parameter, optional)
  |
  v
[Fachbereich validieren]
  - Falls angegeben: muss gueltiger Discipline-Enum-Wert sein
  - Falls nicht angegeben: alle Fachbereiche zurueckgeben
  |
  v
[Inhalte abfragen]
  - ContentRepository.findByDiscipline(discipline) sortiert nach createdAt DESC
  - Oder ContentRepository.findAll() sortiert nach createdAt DESC
  |
  v
Ausgabe: List<ContentSummaryDTO{id, title, discipline, createdAt}>
```

## Ablauf 5: Inhaltsansicht (mit Zugriffsverfolgung)

```
Eingabe: contentId (Pfad-Parameter), userId (aus Session)
  |
  v
[Inhalt finden]
  - ContentRepository.findById(contentId)
  - Falls nicht gefunden -> 404 Not Found
  |
  v
[Zugriff aufzeichnen (dedupliziert)]
  - Pruefen: ContentAccessRepository.existsByUserIdAndContentIdAndDate(userId, contentId, heute)
  - Falls nicht vorhanden: ContentAccess{userId, contentId, accessedAt=now} speichern
  - Falls vorhanden: ueberspringen (kein Duplikat fuer gleichen Tag)
  |
  v
Ausgabe: ContentDTO{id, title, body, discipline, createdAt}
```

## Ablauf 6: Quiz-Auflistung

```
Eingabe: discipline (Query-Parameter, optional)
  |
  v
[Quizzes abfragen]
  - QuizRepository.findByDiscipline(discipline) mit Fragenanzahl
  |
  v
Ausgabe: List<QuizSummaryDTO{id, title, discipline, questionCount}>
```

## Ablauf 7: Quiz-Ausfuehrung (Eine Frage auf einmal)

```
[Quiz starten]
Eingabe: quizId (Pfad-Parameter)
  |
  v
[Quiz mit Fragen finden]
  - QuizRepository.findByIdWithQuestions(quizId)
  - Falls nicht gefunden -> 404
  |
  v
Ausgabe: QuizDTO{id, title, discipline, questions: List<QuestionDTO{id, statement, optionA-E}>}
  (OHNE correctAnswer und explanation)

---

[Frage beantworten - Sofortiges Feedback]
Eingabe: quizId, questionId, selectedAnswer (A-E)
  |
  v
[Validieren]
  - Frage muss zum Quiz gehoeren
  - selectedAnswer muss gueltig sein (A-E)
  |
  v
[Antwort pruefen]
  - Frage aus DB laden
  - isCorrect = (selectedAnswer == question.correctAnswer)
  |
  v
Ausgabe: AnswerFeedbackDTO{questionId, selectedAnswer, correctAnswer, isCorrect, explanation}

---

[Quiz abschliessen]
Eingabe: quizId, answers: Map<questionId, selectedAnswer>
  |
  v
[Vollstaendigkeit validieren]
  - Alle Fragen im Quiz muessen eine Antwort haben
  |
  v
[Ergebnis berechnen]
  - correctCount = Anzahl wo Antwort == correctAnswer
  - totalCount = questions.size()
  - percentage = round((correctCount / totalCount) * 100, 1)
  |
  v
[Ergebnis speichern]
  - QuizResultRepository.save(QuizResult{userId, quizId, correctCount, totalCount, percentage, completedAt=now})
  |
  v
Ausgabe: QuizResultResponseDTO{id, quizId, correctCount, totalCount, percentage, completedAt}
```

---

## Testbare Eigenschaften (PBT-01)

### Eigenschaftskategorie: Round-Trip (PBT-02)
| Komponente | Eigenschaft | Beschreibung |
|-----------|-------------|--------------|
| Passwort-Hashing | bcrypt hash -> verify = true | hash(password) dann verify(password, hash) gibt immer true zurueck |
| Session-Serialisierung | create -> lookup = gleiche Daten | Gespeicherte und abgerufene Session liefert gleiche userId und Ablaufzeit |

### Eigenschaftskategorie: Invariante (PBT-03)
| Komponente | Eigenschaft | Beschreibung |
|-----------|-------------|--------------|
| Quiz-Bewertung | correctCount + incorrectCount = totalCount | Summe aus richtigen und falschen Antworten ergibt immer die Gesamtanzahl |
| Quiz-Bewertung | 0 <= percentage <= 100 | Prozentsatz liegt immer im gueltigen Bereich |
| Quiz-Bewertung | percentage = (correctCount/totalCount)*100 | Prozentberechnung ist konsistent |
| Inhaltsauflistung | result.size() <= Gesamtinhalte fuer Fachbereich | Gefilterte Ergebnisse uebersteigen nie die Gesamtanzahl |
| Inhaltszugriff-Dedup | max 1 Zugriff pro Benutzer/Inhalt/Tag | Mehrfache Aufrufe am gleichen Tag = 1 Zugriffsdatensatz |

### Eigenschaftskategorie: Idempotenz (PBT-04)
| Komponente | Eigenschaft | Beschreibung |
|-----------|-------------|--------------|
| Inhaltszugriff-Aufzeichnung | record(gleicher Benutzer, gleicher Inhalt, gleicher Tag) zweimal = 1 Datensatz | Deduplizierung ist idempotent |
| Abmeldung | logout(sessionId) zweimal = gleiches Ergebnis | Zweite Abmeldung ist No-Op (kein Fehler) |

### Eigenschaftskategorie: Einfache Verifikation (PBT-03 Variante)
| Komponente | Eigenschaft | Beschreibung |
|-----------|-------------|--------------|
| Quiz-Antwortpruefung | Fuer jede Frage ist genau eine von A-E korrekt | correctAnswer ist immer eine gueltige Option |
| Brute-Force-Sperre | Nach 5 Fehlversuchen wird Anmeldung blockiert | Sperre aktiviert sich deterministisch bei Schwellenwert |

---

## Seed-Daten-Spezifikation

### Volumen (Moderat)
- **Pro Fachbereich**: 5-8 Materialien + 2-3 Quizzes (10 Fragen je)
- **Gesamt**: ~24 Materialien + ~10 Quizzes + ~100 Fragen
- **Fachbereiche**: LINGUAGENS, MATEMATICA, CIENCIAS_HUMANAS, CIENCIAS_NATUREZA

### Seed-Daten-Format
- Materialien: echte und relevante Bildungsinhalte fuer Vestibular
- Fragen: ENEM-Stil (Aufgabenstellung + 5 Alternativen + Loesung + Erklaerung)
- Geladen via SQL-Skript (data.sql) oder CommandLineRunner in Spring Boot
