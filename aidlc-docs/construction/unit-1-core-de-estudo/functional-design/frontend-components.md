# Frontend-Komponenten -- Einheit 1: Lernkern

## Seitenhierarchie

```
App.js (Router)
+-- LoginPage
+-- RegisterPage
+-- ProtectedRoute
    +-- Layout (Sidebar + Inhaltsbereich)
        +-- HomePage
        +-- ContentPage
        +-- QuizListPage
        +-- QuizPage
        +-- QuizResultPage
```

---

## Komponente: LoginPage

### Props
Keine (Seitenebene)

### State
| State | Typ | Standard | Beschreibung |
|-------|-----|----------|--------------|
| email | string | "" | Eingegebene E-Mail |
| password | string | "" | Eingegebenes Passwort |
| error | string | null | Fehlermeldung |
| loading | boolean | false | Ladeindikator |

### Interaktionen
- Formular absenden -> ruft useAuth.login(email, password) auf
- Bei Erfolg -> Weiterleitung zu HomePage
- Bei Fehler -> Fehlermeldung anzeigen
- Link zu RegisterPage

### Validierung (Client-seitig)
- E-Mail: gueltiges Format (einfacher Regex)
- Passwort: nicht leer

---

## Komponente: RegisterPage

### State
| State | Typ | Standard | Beschreibung |
|-------|-----|----------|--------------|
| name | string | "" | Eingegebener Name |
| email | string | "" | Eingegebene E-Mail |
| password | string | "" | Eingegebenes Passwort |
| confirmPassword | string | "" | Passwortbestaetigung |
| error | string | null | Fehlermeldung |
| loading | boolean | false | Ladeindikator |

### Interaktionen
- Formular absenden -> validieren -> useAuth.register(name, email, password) aufrufen
- Bei Erfolg -> Weiterleitung zu HomePage
- Bei Fehler -> Nachricht anzeigen
- Link zu LoginPage

### Validierung (Client-seitig)
- Name: nicht leer, max 100 Zeichen
- E-Mail: gueltiges Format
- Passwort: min 8 Zeichen
- Bestaetigung: muss mit Passwort uebereinstimmen

---

## Komponente: HomePage

### State
| State | Typ | Standard | Beschreibung |
|-------|-----|----------|--------------|
| contents | Content[] | [] | Liste der Materialien |
| selectedDiscipline | string | null | Aktiver Filter |
| loading | boolean | true | Erstladung |

### Interaktionen
- Beim Laden -> GET /api/contents (alle)
- DisciplineFilter klicken -> nach Fachbereich filtern (GET /api/contents?discipline=X)
- ContentCard klicken -> zu ContentPage navigieren

### Unterkomponenten
- DisciplineFilter (4 Buttons: Sprachen, Mathematik, Humanwissenschaften, Naturwissenschaften + "Alle")
- ContentCard (Titel, Fachbereich-Badge, createdAt) -- Kartenliste

---

## Komponente: ContentPage

### Props (via URL-Parameter)
| Prop | Typ | Beschreibung |
|------|-----|--------------|
| id | string (URL-Parameter) | ID des Materials |

### State
| State | Typ | Standard | Beschreibung |
|-------|-----|----------|--------------|
| content | Content | null | Vollstaendiges Material |
| loading | boolean | true | Ladezustand |
| error | string | null | Fehler |

### Interaktionen
- Beim Laden -> GET /api/contents/:id (Zugriff wird automatisch im Backend aufgezeichnet)
- Body als Markdown/Text rendern
- "Zurueck"-Button -> zu HomePage navigieren

---

## Komponente: QuizListPage

### State
| State | Typ | Standard | Beschreibung |
|-------|-----|----------|--------------|
| quizzes | QuizSummary[] | [] | Liste der Quizzes |
| selectedDiscipline | string | null | Aktiver Filter |
| loading | boolean | true | Ladezustand |

### Interaktionen
- Beim Laden -> GET /api/quizzes (alle)
- DisciplineFilter -> filtern (GET /api/quizzes?discipline=X)
- Quiz klicken -> zu QuizPage navigieren

### Unterkomponenten
- DisciplineFilter
- Quiz-Karten (Titel, Fachbereich, questionCount)

---

## Komponente: QuizPage

### State (via useQuiz-Hook)
| State | Typ | Standard | Beschreibung |
|-------|-----|----------|--------------|
| quiz | Quiz | null | Quiz mit Fragen |
| currentIndex | number | 0 | Index der aktuellen Frage |
| selectedAnswer | string | null | Ausgewaehlte Antwort (A-E) |
| feedback | AnswerFeedback | null | Feedback der aktuellen Frage |
| answers | Map<id, answer> | {} | Alle gegebenen Antworten |
| showingFeedback | boolean | false | Ob Feedback angezeigt wird |
| loading | boolean | true | Ladezustand |

### Interaktionen
1. Beim Laden -> GET /api/quizzes/:id -> Quiz mit Fragen laden
2. Student waehlt Alternative (A-E) -> selectedAnswer aktualisieren
3. "Bestaetigen" klicken -> POST Antwortpruefung -> Feedback erhalten (isCorrect, correctAnswer, explanation)
4. Feedback anzeigen (gruen=richtig, rot=falsch + Erklaerung)
5. "Naechste" klicken -> currentIndex erhoehen, Feedback loeschen
6. Bei letzter Frage "Abschliessen" klicken -> POST /api/quiz-results -> zu QuizResultPage navigieren

### Unterkomponenten
- QuestionCard: zeigt Aufgabenstellung + Alternativen (Radio-Buttons) + Feedback
- Fortschrittsanzeige: "Frage 3 von 10"

---

## Komponente: QuizResultPage

### Props (via URL-Parameter oder State)
| Prop | Typ | Beschreibung |
|------|-----|--------------|
| resultId | string | ID des Ergebnisses (oder Daten via Navigation-State) |

### State
| State | Typ | Standard | Beschreibung |
|-------|-----|----------|--------------|
| result | QuizResult | null | Quiz-Ergebnis |

### Interaktionen
- Anzeige: correctCount/totalCount, percentage
- Button "Weiteres Quiz machen" -> zu QuizListPage navigieren
- Button "Zurueck zur Startseite" -> zu HomePage navigieren

---

## Komponente: Sidebar

### Props
| Prop | Typ | Beschreibung |
|------|-----|--------------|
| activePath | string | Aktueller Pfad fuer Hervorhebung |

### Menuepunkte
| Bezeichnung | Pfad | Symbol |
|-------------|------|--------|
| Start | / | home |
| Inhalte | /contents | book |
| Quizzes | /quizzes | check-circle |
| Karteikarten | /flashcards | layers (Einheit 2) |
| Meine Materialien | /uploads | upload (Einheit 2) |
| Profil | /profile | user (Einheit 3) |

### Verhalten
- Desktop: fixierte Sidebar links (250px)
- Mobil: Hamburger-Menue -> Sidebar-Overlay
- Aktiver Eintrag: visuelle Hervorhebung (Hintergrundfarbe)

---

## Komponente: ProtectedRoute

### Props
| Prop | Typ | Beschreibung |
|------|-----|--------------|
| children | ReactNode | Geschuetzter Inhalt |

### Logik
- Prueft useAuth.isAuthenticated
- Falls nicht authentifiziert -> Weiterleitung zu /login
- Falls authentifiziert -> children rendern

---

## Komponente: QuestionCard

### Props
| Prop | Typ | Beschreibung |
|------|-----|--------------|
| question | Question | Fragendaten |
| selectedAnswer | string | Ausgewaehlte Antwort |
| feedback | AnswerFeedback | null | Feedback (falls bereits beantwortet) |
| onSelectAnswer | function | Callback bei Auswahl |
| disabled | boolean | Ob Optionen deaktiviert sind (nach Feedback) |

### Darstellung
- Aufgabenstellung (Text)
- 4-5 Radio-Buttons (A-E) mit Alternativtext
- Falls Feedback vorhanden:
  - Korrekte Alternative: gruene Hervorhebung
  - Falsch ausgewaehlte Alternative: rote Hervorhebung
  - Erklaerung der Loesung darunter

---

## Routing (React Router)

| Pfad | Komponente | Authentifizierung erforderlich |
|------|-----------|-------------------------------|
| /login | LoginPage | Nein |
| /register | RegisterPage | Nein |
| / | HomePage | Ja |
| /contents/:id | ContentPage | Ja |
| /quizzes | QuizListPage | Ja |
| /quizzes/:id | QuizPage | Ja |
| /quizzes/:id/result | QuizResultPage | Ja |
