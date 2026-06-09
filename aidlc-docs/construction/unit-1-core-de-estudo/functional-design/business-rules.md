# Geschaeftsregeln -- Einheit 1: Lernkern

## BR-AUTH: Authentifizierungsregeln

### BR-AUTH-01: Benutzerregistrierung
- E-Mail muss gueltiges Format haben (Regex)
- E-Mail muss systemweit eindeutig sein
- Passwort mindestens 8 Zeichen
- Name darf nicht leer sein, maximal 100 Zeichen
- Passwort wird mit bcrypt (Cost Factor 10) vor der Speicherung gehasht
- Nach erfolgreicher Registrierung wird automatisch eine Session erstellt (implizite Anmeldung)

### BR-AUTH-02: Anmeldung
- Benutzer wird nach E-Mail gesucht (ohne Beruecksichtigung von Gross-/Kleinschreibung)
- Eingegebenes Passwort wird mit gespeichertem Hash verglichen (bcrypt verify)
- Bei ungueltigen Zugangsdaten: generischer Fehler "E-Mail oder Passwort falsch" (verraet nicht welches Feld fehlerhaft ist)
- Bei gueltigen Zugangsdaten: Session (UUID) mit 24h Ablaufzeit erstellen
- Session in ConcurrentHashMap gespeichert (sessionId -> userId + expiresAt)
- HttpOnly-, Secure-, SameSite=Strict-Cookie mit sessionId

### BR-AUTH-03: Session-Validierung
- Jede authentifizierte Anfrage muss ein Cookie mit sessionId enthalten
- Session wird in der In-Memory-Map nachgeschlagen
- Falls Session nicht existiert oder abgelaufen: 401 Unauthorized zurueckgeben
- Falls Session gueltig: userId extrahieren und fortfahren

### BR-AUTH-04: Abmeldung
- Session aus der In-Memory-Map entfernen
- Cookie in der Antwort loeschen
- 200 OK zurueckgeben

### BR-AUTH-05: Brute-Force-Schutz
- Nach 5 aufeinanderfolgenden fehlgeschlagenen Anmeldeversuchen fuer dieselbe E-Mail: 15 Minuten sperren
- Zaehler wird nach erfolgreicher Anmeldung zurueckgesetzt
- Im Arbeitsspeicher gespeichert (ConcurrentHashMap: email -> failCount + lockUntil)

---

## BR-CONTENT: Inhaltsregeln

### BR-CONTENT-01: Auflistung nach Fachbereich
- Materialien nach Discipline-Enum filtern
- Liste sortiert nach createdAt zurueckgeben (neueste zuerst)
- Nur zusammengefasste Felder zurueckgeben (id, title, discipline, createdAt)

### BR-CONTENT-02: Material-Ansicht
- Material nach ID suchen
- Falls nicht gefunden: 404 zurueckgeben
- Zugriff aufzeichnen (ContentAccess) mit userId + contentId + Zeitstempel
- Keinen doppelten Eintrag erstellen, wenn derselbe Benutzer am gleichen Tag erneut zugreift (1 Zugriff/Tag/Material/Benutzer)
- Vollstaendiges Material zurueckgeben (id, title, body, discipline, createdAt)

---

## BR-QUIZ: Quiz-Regeln

### BR-QUIZ-01: Quiz-Auflistung
- Quizzes nach Discipline-Enum filtern
- Liste mit zusammengefassten Feldern zurueckgeben (id, title, discipline, questionCount)
- questionCount = Anzahl der mit dem Quiz verbundenen Questions

### BR-QUIZ-02: Quiz zur Ausfuehrung abrufen
- Quiz nach ID mit allen Fragen suchen
- Fragen OHNE korrekte Antwort und OHNE Erklaerung zurueckgeben (um nichts vor der Beantwortung zu verraten)
- Reihenfolge der Fragen: gleiche Reihenfolge wie in der Datenbank (nach question.id)

### BR-QUIZ-03: Einzelne Antwort einreichen (Sofortiges Feedback)
- Student beantwortet eine Frage auf einmal
- Bei Einreichung einer Antwort fuer eine Frage:
  - Ausgewaehlte Antwort mit correctAnswer vergleichen
  - Zurueckgeben: isCorrect (boolean) + correctAnswer + explanation
- Einzelne Antworten werden nicht persistiert -- nur das Endergebnis

### BR-QUIZ-04: Quiz-Abschluss
- Nachdem alle Fragen beantwortet sind, schliesst der Student das Quiz ab
- Berechnung: correctCount = Summe der richtigen Antworten, totalCount = Gesamtzahl der Fragen
- percentage = (correctCount / totalCount) * 100, gerundet auf 1 Dezimalstelle
- QuizResult speichern (userId, quizId, correctCount, totalCount, percentage, completedAt)
- Vollstaendiges Ergebnis zurueckgeben

### BR-QUIZ-05: Quiz-Validierungen
- Quiz kann nicht ohne Beantwortung aller Fragen abgeschlossen werden
- Frage, die nicht zum Quiz gehoert, kann nicht beantwortet werden
- Bereits abgeschlossenes Quiz kann in derselben Session nicht erneut eingereicht werden

---

## BR-VALIDATION: Allgemeine Validierungsregeln

### BR-VAL-01: Eingabevalidierung (alle Endpunkte)
- Strings: vor der Validierung trimmen, ablehnen falls nach dem Trimmen leer
- Maximale Laengen gemaess domain-entities.md
- Numerische IDs: muessen positiv sein
- Enum-Werte: muessen gueltige Werte des Discipline-Enums sein

### BR-VAL-02: Fehlerantworten
- Validierungsfehler: 400 Bad Request mit beschreibender Nachricht
- Ressource nicht gefunden: 404 Not Found
- Nicht authentifiziert: 401 Unauthorized
- Nicht autorisiert (Ressource eines anderen Benutzers): 403 Forbidden
- Interner Fehler: 500 Internal Server Error mit generischer Nachricht (ohne Stack-Trace)

### BR-VAL-03: Eigentuemer-Validierung
- QuizResult: userId muss mit dem authentifizierten Benutzer uebereinstimmen
- ContentAccess: userId muss mit dem authentifizierten Benutzer uebereinstimmen
- Zugriff auf Daten eines anderen Benutzers ist nicht moeglich
