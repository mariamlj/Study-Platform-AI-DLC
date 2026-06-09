# Lernplattform fuer Vestibular - AI-DLC Workshop Vision

## Ausgewaehlter Anwendungsfall

- **Name des Anwendungsfalls:** Web-Lernplattform fuer Vestibular mit kuratierten Inhalten, Quizzes mit Loesungen und Fortschritts-Dashboard
- **Kontext:** Greenfield-Projekt. React (Frontend) + Java (Backend) + SQLite (Datenbank). Lokale Ausfuehrung ohne Deployment in der ersten Version. Zeitrahmen von 1 Woche fuer funktionales MVP.
- **Warum dieser Anwendungsfall gewaehlt wurde:** Web ist die zugaenglichste Form fuer die Zielgruppe (keine Installation, funktioniert auf jedem Geraet, kostenlos). Loest direkt die 3 identifizierten Probleme: verstreute Suche, fehlende Rueckmeldung und fehlende Fortschrittskontrolle.

## Verworfene Anwendungsfaelle

- Bot in Messengern (WhatsApp/Telegram) -- begrenzt im Inhaltsformat, schwierig reichhaltige Materialien und Fortschritts-Dashboard darzustellen
- Native mobile App -- Installationsbarriere fuer ein Publikum, das sofortigen und kostenlosen Zugang sucht
- Browser-Plugin -- zu nischenhaft, loest das Problem der Inhaltszentralisierung nicht

---

## VISION STATEMENT

### Problemstellung

Heute sind Vestibular-Studenten zwischen 17-20 Jahren, die allein zu Hause lernen, auf YouTube und Google angewiesen, um Lernmaterial zu finden. Dieser Prozess kostet etwa 2 Stunden pro Woche allein fuer die Suche nach zuverlaessigen Inhalten. Wenn sie Uebungsfragen finden, gibt es haeufig keine Loesung -- der Student weiss nicht, ob er richtig oder falsch geantwortet hat, noch versteht er den Grund. Es existiert kein Mechanismus zur Fortschrittsverfolgung. Bezahlplattformen wie Descomplica beschraenken den Zugang zu Inhalten durch eine Paywall und draengen den Studenten zurueck zu verstreuten und unstrukturierten Quellen.

### Kernproblem

Es gibt keine kostenlose Loesung, die zuverlaessige Vestibular-Inhalte zentralisiert, Uebung mit sofortigem Feedback bietet und dem autodidaktischen Studenten ermoeglicht, seinen Fortschritt zu visualisieren. Der Student ist gezwungen, seinen eigenen Lernweg aus fragmentierten Quellen zusammenzustellen, ohne Validierung und ohne Sichtbarkeit der Entwicklung.

### Zielnutzer

- Vestibular-Studenten (17-20 Jahre), die die Oberschule abschliessen
- Autodidakten, die allein zu Hause lernen
- Studenten ohne Mittel fuer Bezahlplattformen

### Gewuenschtes Ergebnis

- Student findet qualitativ hochwertige Inhalte in weniger als 5 Minuten (vs. 2h/Woche heute)
- Student uebt mit Quizzes und erhaelt sofortiges Feedback ueber richtige und falsche Antworten
- Student verfolgt seine woechentliche Leistung (abgerufene Materialien, abgeschlossene Quizzes, Trefferquote)
- Student erstellt eigene Karteikarten und generiert Quizzes aus hochgeladenem Material

### Erfolgsvision

Der Student oeffnet die Plattform und findet auf der Hauptseite bereits nach Themen organisierte Inhalte -- ohne im Google suchen zu muessen. Im Seitenmenue greift er auf selbst erstellte Karteikarten und automatisch generierte Quizzes aus hochgeladenen Materialien zu, zusaetzlich zu fertigen Quizzes der Plattform, organisiert nach Fachbereich. Nach Abschluss eines Quiz erhaelt er sofortiges Feedback. Im Profil verfolgt er seine woechentliche Leistung: Menge an abgerufenen Materialien, beantwortete Quizzes und Trefferquote -- alles an einem Ort. Der Hauptvorteil fuer den Studenten ist die Zeitersparnis.

### Alleinstellungsmerkmal

- Kostenlos und ohne Paywall -- anders als Descomplica und Aehnliche
- Zentralisiert Inhalte + Uebung + Fortschritt an einem Ort -- beseitigt die Fragmentierung YouTube/Google/verstreute Fragen
- Automatisch generierte Quizzes aus dem Upload des Studenten -- Personalisierung ohne Aufwand
- Sofortiges Feedback bei allen Fragen -- loest das Problem "Ich habe die Frage bearbeitet, aber weiss nicht, ob ich richtig lag"
- Woechentliches Fortschritts-Dashboard -- bietet Sichtbarkeit der Entwicklung, die bei keiner kostenlosen Alternative existiert

### Erfolgskriterien

- **Suchzeit fuer Material:** < 5 Minuten auf der Plattform (Ausgangswert: ~2h/Woche bei Google/YouTube)
- **Abgeschlossene Quizzes pro Woche/Nutzer:** Mindestens 3 (Ausgangswert: 0, kein Tool vorhanden)
- **Woechentliche Bindung:** 50%+ der Nutzer kehren in der folgenden Woche zurueck (Ausgangswert: k.A.)
- **Woechentlich aktive Nutzer:** 1.000 in 3 Monaten (Ausgangswert: 0)

---

## Technischer Kontext

| Aspekt | Entscheidung |
|--------|-------------|
| Projekttyp | Greenfield (von Grund auf) |
| Frontend | React |
| Backend | Java |
| Datenbank | SQLite |
| Deployment | Lokal (kein Cloud-Deployment in v1) |
| Compliance/Sicherheit | Keine Einschraenkungen derzeit |
| Vorhandener Beispielcode | Nein -- alles wird von Grund auf definiert |

> **Hinweis:** Das vollstaendige Dokument `tech-env.md` mit NFRs, Architekturmustern, Teststrategie und Liste erlaubter/verbotener Services muss vom Entwicklungsteam vor Tag 1 des AI-DLC finalisiert werden.
