# Anforderungsdokument -- Lernplattform fuer Vestibular

## Absichtsanalyse

| Aspekt | Bewertung |
|--------|-----------|
| **Benutzeranfrage** | Die im Vision-Dokument beschriebene Anwendung entwickeln (Web-Lernplattform fuer Vestibular) |
| **Anfragetyp** | Neues Projekt (Greenfield) |
| **Umfangsschaetzung** | Systemweit -- mehrere Komponenten (Frontend, Backend, Datenbank) |
| **Komplexitaetsschaetzung** | Moderat -- mehrere Funktionalitaeten, aber gut definierter Stack und klarer MVP-Umfang |
| **Klarheit der Anfrage** | Klar -- detailliertes Vision-Dokument mit Erfolgskriterien |

---

## Funktionale Anforderungen

### FR-01: Benutzerauthentifizierung
- Registrierung mit E-Mail und Passwort (eigenes Formular)
- Anmeldung/Abmeldung mit persistenter Session
- Passwortwiederherstellung (E-Mail)
- Benutzerprofil mit Basisdaten (Name, E-Mail)

### FR-02: Kuratierter Inhaltskatalog
- In der Datenbank vorgeladene Inhalte via Daten-Seed
- Organisiert nach den 4 ENEM-Bereichen: Sprachen, Mathematik, Humanwissenschaften, Naturwissenschaften
- Jedes Material besitzt: Titel, Beschreibung, Inhalt (Text/Markdown), Fachbereich, Erstellungsdatum
- Auflistung und Suche nach Fachbereich
- Individuelle Materialansicht

### FR-03: Plattform-Quizzes
- Vorgeladene Fragendatenbank via Seed
- Fragen nach Fachbereich organisiert (4 ENEM-Bereiche)
- Jede Frage besitzt: Aufgabenstellung, Alternativen (A-E), korrekte Antwort, Loesungserklaerung
- Quiz-Ausfuehrung mit sofortigem Feedback (richtig/falsch + Erklaerung)
- Ergebnisaufzeichnung (Punktzahl, Datum, richtige/falsche Fragen)

### FR-04: Quiz-Generierung durch Upload (Regelbasiert)
- Student laedt Material als Text hoch (txt, einfaches PDF)
- System generiert automatisch Fragen anhand von Regeln:
  - Lueckentext (Cloze)
  - Wahr/Falsch extrahiert aus Saetzen des Textes
- Generierte Fragen werden dem Material des Studenten zugeordnet
- Student kann generiertes Quiz mit sofortigem Feedback ausfuehren

### FR-05: Karteikarten mit verteilter Wiederholung
- Vollstaendiges CRUD: Karteikarten erstellen, bearbeiten, loeschen
- Jede Karteikarte besitzt: Vorderseite (Frage), Rueckseite (Antwort), Fachbereich
- Vorder-/Rueckseitenansicht (Flip)
- System fuer verteilte Wiederholung (Spaced Repetition):
  - Algorithmus basierend auf Schwierigkeit (leicht/mittel/schwer)
  - Berechnung der naechsten Wiederholung basierend auf der Antwort des Studenten
  - Taegliche Wiederholungswarteschlange mit ausstehenden Karten

### FR-06: Fortschritts-Dashboard
- Einfache woechentliche Zaehler:
  - Anzahl abgeschlossener Quizzes
  - Allgemeine Trefferquote
  - Anzahl aufgerufener Materialien
  - Anzahl wiederholter Karteikarten
- Daten pro Woche berechnet (letzte 7 Tage)
- Im Benutzerprofil angezeigt

### FR-07: Navigation und Struktur
- Hauptseite mit nach Fachbereich organisierten Inhalten
- Seitenmenue mit Zugang zu: Inhalte, Quizzes, Karteikarten, Meine Materialien, Profil/Fortschritt
- Responsive Oberflaeche (funktioniert auf Desktop und Mobilgeraeten)

---

## Nicht-funktionale Anforderungen

### NFR-01: Performance
- Ladezeit der Hauptseite: < 3 Sekunden
- API-Antwortzeit fuer CRUD-Operationen: < 500ms
- Unterstuetzung von mindestens 100 gleichzeitigen Benutzern (lokal/Entwicklung)

### NFR-02: Benutzerfreundlichkeit
- Oberflaeche in brasilianischem Portugiesisch (pt-BR)
- Fuer i18n vorbereitete Struktur (zukuenftige Internationalisierung)
- Sauberes und intuitives Design fuer junge Zielgruppe (17-20 Jahre)
- Grundlegende Barrierefreiheit (Kontrast, Tastaturnavigation, Alt-Text)

### NFR-03: Sicherheit
- Passwoerter mit adaptivem Algorithmus gehasht (bcrypt/argon2)
- Brute-Force-Schutz bei der Anmeldung
- Eingabevalidierung an allen Endpunkten
- Parametrisierte Abfragen (SQL-Injection-Praevention)
- HTTP-Sicherheitsheader (CSP, HSTS, X-Content-Type-Options, etc.)
- Sessions mit Secure/HttpOnly/SameSite-Cookies
- Restriktives CORS
- Fehlerbehandlung ohne Offenlegung interner Details

### NFR-04: Wartbarkeit
- Code in Schichten organisiert (Controller -> Service -> Repository)
- Klare Trennung Frontend/Backend
- API-Dokumentation (Endpunkte, Payloads)
- Kommentierter Code an komplexen Stellen

### NFR-05: Testbarkeit
- Unit-Tests fuer Geschaeftslogik
- Property-Based Testing (jqwik fuer Java, fast-check fuer JS)
- Integrationstests fuer kritische Endpunkte
- Mindestabdeckung: 70% in Geschaeftslogik

### NFR-06: Portabilitaet
- Lokale Ausfuehrung ohne externe Cloud-Abhaengigkeiten
- SQLite als Datenbank (lokale Datei)
- Klare Setup-Anweisungen (README)

---

## Technischer Stack

| Komponente | Technologie |
|-----------|-------------|
| Frontend | React (Create React App) + JavaScript |
| Backend | Java + Spring Boot |
| Datenbank | SQLite |
| Build Frontend | npm/yarn |
| Build Backend | Maven oder Gradle |
| Tests Backend | JUnit 5 + jqwik (PBT) |
| Tests Frontend | Jest + React Testing Library + fast-check (PBT) |
| Internationalisierung | Vorbereitete i18n-Struktur (react-i18next) |
| Ausfuehrung | Lokal (kein Cloud-Deployment) |

---

## Einschraenkungen

- Zeitrahmen: 1 Woche fuer funktionales MVP
- Keine externen Service-Abhaengigkeiten (keine kostenpflichtigen APIs, keine Cloud)
- Quiz-Generierung durch einfache Regeln (ohne externes LLM/KI)
- Anfangsinhalte via Seed (kein Admin-Panel in v1)
- Nur 4 ENEM-Bereiche in v1

---

## Extension-Konfiguration

| Extension | Aktiviert | Entschieden bei |
|---|---|---|
| Security Baseline | Ja | Requirements Analysis |
| Property-Based Testing | Ja (Vollstaendig) | Requirements Analysis |

---

## Ausserhalb des Umfangs (v1)

- Cloud-Deployment
- Administrationspanel
- Social Login (Google/Facebook)
- Integration mit LLM/KI
- Gamifizierung (Badges, Rankings)
- Chat/Forum zwischen Studenten
- Native mobile App
- Grafiken der zeitlichen Entwicklung (nur Zaehler in v1)
