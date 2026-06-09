# User Stories -- Lernplattform fuer Vestibular

## Priorisierungslegende

Priorisierung durch Kombination von **Wert fuer den Benutzer** + **technischer Abhaengigkeit**:

| Prioritaet | Bedeutung |
|-----------|-----------|
| P1 | Essentiell -- blockiert andere Funktionalitaeten oder ist der Kern des Wertversprechens |
| P2 | Wichtig -- hoher Wert fuer den Benutzer, abhaengig von P1 |
| P3 | Wuenschenswert -- ergaenzt die Erfahrung, kann zuletzt implementiert werden |

---

## Epic 1: Authentifizierung (P1 -- Technische Abhaengigkeit: Basis fuer alles)

### US-01: Kontoregistrierung
**Als** Student,
**moechte ich** ein Konto mit E-Mail und Passwort erstellen,
**damit** ich ein persoenliches Profil habe und meine Daten gespeichert werden.

**Akzeptanzkriterien:**
- Gegeben ich bin auf der Registrierungsseite, Wenn ich gueltige E-Mail und Passwort (min 8 Zeichen) eingebe und auf "Registrieren" klicke, Dann wird mein Konto erstellt und ich werde zur Hauptseite weitergeleitet
- Gegeben ich gebe eine bereits registrierte E-Mail an, Wenn ich auf "Registrieren" klicke, Dann sehe ich eine Fehlermeldung, dass die E-Mail bereits verwendet wird
- Gegeben ich gebe ein Passwort mit weniger als 8 Zeichen an, Wenn ich auf "Registrieren" klicke, Dann sehe ich eine Validierungsmeldung zur Mindestlaenge

### US-02: Anmeldung und Abmeldung
**Als** Student,
**moechte ich** mich mit E-Mail und Passwort anmelden und die Plattform verlassen koennen,
**damit** ich sicher auf meine Daten zugreife.

**Akzeptanzkriterien:**
- Gegeben ich habe ein Konto, Wenn ich korrekte E-Mail und Passwort eingebe und auf "Anmelden" klicke, Dann werde ich authentifiziert und zur Hauptseite weitergeleitet
- Gegeben ich gebe ungueltige Zugangsdaten ein, Wenn ich auf "Anmelden" klicke, Dann sehe ich eine generische Fehlermeldung (ohne zu verraten welches Feld falsch ist)
- Gegeben ich bin angemeldet, Wenn ich auf "Abmelden" klicke, Dann wird meine Session beendet und ich werde zur Anmeldeseite weitergeleitet

---

## Epic 2: Inhaltskatalog (P1 -- Kern des Wertversprechens)

### US-03: Inhalte nach Fachbereich durchsuchen und abrufen
**Als** Student,
**moechte ich** Lernmaterialien organisiert nach den 4 ENEM-Bereichen sehen und den vollstaendigen Inhalt abrufen,
**damit** ich schnell finde was ich lernen muss, ohne Zeit mit Google-Suche zu verlieren.

**Akzeptanzkriterien:**
- Gegeben ich bin auf der Hauptseite, Wenn ich den Katalog ansehe, Dann sehe ich die Materialien organisiert nach Sprachen, Mathematik, Humanwissenschaften und Naturwissenschaften
- Gegeben ich waehle einen Fachbereich, Wenn ich ein Material anklicke, Dann sehe ich den vollstaendigen Inhalt (Titel, Text, Datum)
- Gegeben ich rufe ein Material ab, Wenn die Seite laedt, Dann wird der Zugriff fuer mein Fortschritts-Dashboard aufgezeichnet

---

## Epic 3: Plattform-Quizzes (P1 -- Kern des Wertversprechens)

### US-04: Quiz mit sofortigem Feedback absolvieren
**Als** Student,
**moechte ich** nach Fachbereich organisierte Quizzes machen und sofortiges Feedback zu jeder Frage erhalten,
**damit** ich weiss ob ich richtig liege und meine Fehler verstehe.

**Akzeptanzkriterien:**
- Gegeben ich bin im Quiz-Bereich, Wenn ich einen Fachbereich auswaehle, Dann sehe ich die Liste verfuegbarer Quizzes
- Gegeben ich starte ein Quiz, Wenn ich eine Frage beantworte und bestaetige, Dann sehe ich sofort ob ich richtig oder falsch lag mit der Loesungserklaerung
- Gegeben ich habe alle Fragen abgeschlossen, Wenn ich das Quiz beende, Dann sehe ich mein Ergebnis (Richtige/Gesamt, Prozentsatz) und das Ergebnis wird in meinem Verlauf gespeichert

---

## Epic 4: Quiz-Generierung durch Upload (P2 -- Hoher Wert, abhaengig von Basisinfrastruktur)

### US-05: Quiz aus eigenem Material generieren
**Als** Student,
**moechte ich** einen Text (Zusammenfassung, Notizen) hochladen und automatisch Fragen generieren lassen,
**damit** ich auf Basis meines eigenen Lernmaterials ohne manuellen Aufwand uebe.

**Akzeptanzkriterien:**
- Gegeben ich bin im Bereich "Meine Materialien", Wenn ich eine Textdatei hochlade, Dann verarbeitet das System den Inhalt und generiert Fragen (Wahr/Falsch und Lueckentext)
- Gegeben Fragen wurden generiert, Wenn ich das generierte Quiz aufrufe, Dann kann ich sie mit sofortigem Feedback beantworten (gleiche Erfahrung wie Plattform-Quizzes)
- Gegeben der Text ist zu kurz (weniger als 50 Woerter), Wenn ich hochlade, Dann sehe ich eine Meldung dass der Text nicht ausreicht um Fragen zu generieren

---

## Epic 5: Karteikarten mit verteilter Wiederholung (P2 -- Hoher Wert, unabhaengig)

### US-06: Karteikarten mit verteilter Wiederholung erstellen und wiederholen
**Als** Student,
**moechte ich** Karteikarten (Vorder-/Rueckseite) erstellen und sie mit einem System wiederholen das Karten priorisiert die ich oefter falsch habe,
**damit** ich Inhalte effizient mit bewaehrten Lerntechniken memorisiere.

**Akzeptanzkriterien:**
- Gegeben ich bin im Karteikarten-Bereich, Wenn ich eine neue Karte erstelle (Vorderseite, Rueckseite, Fachbereich), Dann wird sie gespeichert und erscheint in meiner Sammlung
- Gegeben ich habe zur Wiederholung ausstehende Karten, Wenn ich eine Wiederholungssitzung starte, Dann zeigt mir das System die Karten in der vom Algorithmus fuer verteilte Wiederholung definierten Reihenfolge
- Gegeben ich wiederhole eine Karte, Wenn ich meine Antwort klassifiziere (leicht/mittel/schwer), Dann berechnet das System das naechste Wiederholungsdatum basierend auf der Schwierigkeit

---

## Epic 6: Fortschritts-Dashboard (P2 -- Abhaengig von Daten aus Quizzes und Inhalten)

### US-07: Woechentlichen Fortschritt anzeigen
**Als** Student,
**moechte ich** eine Zusammenfassung meiner Leistung der letzten Woche sehen,
**damit** ich weiss ob ich eine konsistente Lernroutine einhalte und mich weiterentwickle.

**Akzeptanzkriterien:**
- Gegeben ich bin in meinem Profil, Wenn ich den Fortschrittsbereich aufrufe, Dann sehe ich: abgeschlossene Quizzes der Woche, allgemeine Trefferquote, aufgerufene Materialien und wiederholte Karteikarten
- Gegeben ich habe in der Woche keine Aktivitaet gehabt, Wenn ich den Fortschritt aufrufe, Dann sehe ich die Zaehler auf Null (ohne Fehler oder leere Seite)
- Gegeben ich habe Aktivitaeten abgeschlossen, Wenn die Daten angezeigt werden, Dann spiegeln sie nur die letzten 7 Tage wider

---

## Epic 7: Navigation und Struktur (P1 -- Technische Abhaengigkeit: Anwendungs-Shell)

### US-08: Mit Seitenmenue durch die Plattform navigieren
**Als** Student,
**moechte ich** alle Bereiche der Plattform (Inhalte, Quizzes, Karteikarten, Meine Materialien, Profil) ueber ein Seitenmenue erreichen,
**damit** ich schnell und intuitiv navigiere ohne mich zu verlieren.

**Akzeptanzkriterien:**
- Gegeben ich bin auf einer beliebigen Seite, Wenn ich das Seitenmenue ansehe, Dann sehe ich Links zu: Inhalte, Quizzes, Karteikarten, Meine Materialien, Profil/Fortschritt
- Gegeben ich bin auf einem Mobilgeraet, Wenn ich die Plattform aufrufe, Dann passt sich das Layout an (einklappbares Menue, responsiver Inhalt)
- Gegeben ich klicke auf einen Menueeintrag, Wenn die Seite laedt, Dann wird der aktive Eintrag visuell hervorgehoben

---

## Priorisierungsuebersicht

| Story | Epic | Prioritaet | Begruendung |
|-------|------|-----------|-------------|
| US-01 | Authentifizierung | P1 | Basis fuer alle personalisierten Funktionen |
| US-02 | Authentifizierung | P1 | Notwendig fuer Session und Sicherheit |
| US-03 | Katalog | P1 | Kernwert -- Problem verstreuter Suche loesen |
| US-04 | Quizzes | P1 | Kernwert -- sofortiges Feedback |
| US-08 | Navigation | P1 | Anwendungs-Shell, notwendig fuer alles |
| US-05 | Upload/Quiz | P2 | Hoher Wert, abhaengig von Quiz-Infrastruktur |
| US-06 | Karteikarten | P2 | Hoher Wert, relativ unabhaengig |
| US-07 | Fortschritt | P2 | Abhaengig von durch P1 generierten Daten |

---

## Anforderungsabdeckung

| Anforderung | Story(s) |
|------------|----------|
| FR-01: Authentifizierung | US-01, US-02 |
| FR-02: Inhaltskatalog | US-03 |
| FR-03: Plattform-Quizzes | US-04 |
| FR-04: Quiz-Generierung durch Upload | US-05 |
| FR-05: Karteikarten mit verteilter Wiederholung | US-06 |
| FR-06: Fortschritts-Dashboard | US-07 |
| FR-07: Navigation und Struktur | US-08 |

Alle funktionalen Anforderungen sind abgedeckt.

---

## Persona-Zuordnung

Alle Stories sind der Persona **Lucas -- Der autodidaktische Vestibular-Student** zugeordnet, dem einzigen Benutzerprofil der v1.
