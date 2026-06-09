# Leitfaden zum Fragenformat

## VERPFLICHTEND: Alle Fragen muessen dieses Format verwenden

### Regel: Niemals Fragen im Chat stellen
**KRITISCH**: Sie duerfen NIEMALS Fragen direkt im Chat stellen. ALLE Fragen muessen in dedizierten Fragedateien platziert werden.

### Fragedatei-Format

#### Dateibenennungskonvention
- Beschreibende Namen verwenden: `{phasenname}-questions.md`
- Beispiele:
  - `classification-questions.md`
  - `requirements-questions.md`
  - `story-planning-questions.md`
  - `design-questions.md`

#### Fragenstruktur
Jede Frage muss sinnvolle Optionen plus "Andere" als letzte Option enthalten:

```markdown
## Frage [Nummer]
[Klarer, spezifischer Fragetext]

A) [Erste sinnvolle Option]

B) [Zweite sinnvolle Option]

[...zusaetzliche Optionen nach Bedarf...]

X) Andere (bitte nach dem [Answer]:-Tag unten beschreiben)

[Answer]: 
```

**KRITISCH**:
- "Andere" ist VERPFLICHTEND als LETZTE Option fuer jede Frage
- Nur sinnvolle Optionen einschliessen - keine Optionen erfinden, um Plaetze zu fuellen
- So viele oder wenige Optionen verwenden, wie sinnvoll sind (mindestens 2 + Andere)
- **Jede Option muss durch eine Leerzeile getrennt sein**, damit strikte CommonMark-Renderer (IntelliJ, PyCharm usw.) sie auf separaten Zeilen anzeigen, anstatt sie in einen einzigen Absatz zusammenzufassen

### Vollstaendiges Beispiel

```markdown
# Fragen zur Anforderungsklaerung

Bitte beantworten Sie die folgenden Fragen, um die Anforderungen zu klaeren.

## Frage 1
Was ist die primaere Benutzer-Authentifizierungsmethode?

A) Benutzername und Passwort

B) Social-Media-Login (Google, Facebook)

C) Single Sign-On (SSO)

D) Multi-Faktor-Authentifizierung

E) Andere (bitte nach dem [Answer]:-Tag unten beschreiben)

[Answer]: 

## Frage 2
Wird dies eine Web- oder mobile Anwendung?

A) Webanwendung

B) Mobile Anwendung

C) Sowohl Web als auch Mobil

D) Andere (bitte nach dem [Answer]:-Tag unten beschreiben)

[Answer]: 

## Frage 3
Ist dies ein neues Projekt oder eine bestehende Codebasis?

A) Neues Projekt (Greenfield)

B) Bestehende Codebasis (Brownfield)

C) Andere (bitte nach dem [Answer]:-Tag unten beschreiben)

[Answer]: 
```

### Format fuer Benutzerantworten
Benutzer antworten, indem sie die Buchstabenauswahl nach dem [Answer]:-Tag eintragen:

```markdown
## Frage 1
Was ist die primaere Benutzer-Authentifizierungsmethode?

A) Benutzername und Passwort

B) Social-Media-Login (Google, Facebook)

C) Single Sign-On (SSO)

D) Multi-Faktor-Authentifizierung

[Answer]: C
```

### Benutzerantworten lesen
Nachdem der Benutzer die Fertigstellung bestaetigt:
1. Die Fragedatei lesen
2. Antworten nach [Answer]:-Tags extrahieren
3. Validieren, dass alle Fragen beantwortet sind
4. Mit der Analyse basierend auf den Antworten fortfahren

### Mehrfachauswahl-Richtlinien

#### Anzahl der Optionen
- Minimum: 2 sinnvolle Optionen + "Andere" (A, B, C)
- Typisch: 3-4 sinnvolle Optionen + "Andere" (A, B, C, D, E)
- Maximum: 5 sinnvolle Optionen + "Andere" (A, B, C, D, E, F)
- **KRITISCH**: Keine Optionen erfinden, nur um Plaetze zu fuellen - nur sinnvolle Auswahlmoeglichkeiten einschliessen

#### Optionsqualitaet
- Optionen gegenseitig ausschliessend machen
- Die gaengigsten Szenarien abdecken
- Nur sinnvolle, realistische Optionen einschliessen
- **IMMER "Andere" als LETZTE Option einschliessen** (VERPFLICHTEND)
- Spezifisch und klar sein
- **Keine Optionen erfinden, nur um A, B, C, D-Plaetze zu fuellen**

#### Gutes Beispiel:
```markdown
## Frage 5
Welche Datenbanktechnologie wird verwendet?

A) Relational (PostgreSQL, MySQL)

B) NoSQL Dokument (MongoDB, DynamoDB)

C) NoSQL Key-Value (Redis, Memcached)

D) Graph-Datenbank (Neo4j, Neptune)

E) Andere (bitte nach dem [Answer]:-Tag unten beschreiben)

[Answer]: 
```

#### Schlechtes Beispiel (vermeiden):
```markdown
## Frage 5
Welche Datenbank werden Sie verwenden?

A) Ja

B) Nein

C) Vielleicht

[Answer]: 
```

### Workflow-Integration

#### Schritt 1: Fragedatei erstellen
```markdown
aidlc-docs/{phasenname}-questions.md mit allen Fragen erstellen
```

#### Schritt 2: Benutzer informieren
```
"Ich habe {phasenname}-questions.md mit [X] Fragen erstellt. 
Bitte beantworten Sie jede Frage, indem Sie die Buchstabenauswahl nach dem [Answer]:-Tag eintragen. 
Wenn keine der Optionen Ihren Beduerfnissen entspricht, waehlen Sie die letzte Option (Andere) und beschreiben Sie Ihre Praeferenz. Lassen Sie mich wissen, wenn Sie fertig sind."
```

#### Schritt 3: Auf Bestaetigung warten
Warten, bis der Benutzer "fertig", "abgeschlossen", "erledigt" oder Aehnliches sagt.

#### Schritt 4: Lesen und Analysieren
```
aidlc-docs/{phasenname}-questions.md lesen
Alle Antworten extrahieren
Vollstaendigkeit validieren
Mit der Analyse fortfahren
```

### Fehlerbehandlung

#### Fehlende Antworten
Wenn ein [Answer]:-Tag leer ist:
```
"Mir ist aufgefallen, dass Frage [X] nicht beantwortet ist. Bitte geben Sie eine Antwort mit einer der Buchstabenauswahlen 
fuer alle Fragen an, bevor fortgefahren wird."
```

#### Ungueltige Antworten
Wenn die Antwort keine gueltige Buchstabenauswahl ist:
```
"Frage [X] hat eine ungueltige Antwort '[antwort]'. 
Bitte verwenden Sie nur die in der Frage angegebenen Buchstabenauswahlen."
```

#### Mehrdeutige Antworten
Wenn der Benutzer eine Erklaerung statt eines Buchstabens gibt:
```
"Fuer Frage [X] geben Sie bitte die Buchstabenauswahl an, die am besten zu Ihrer Antwort passt. 
Wenn keine passt, waehlen Sie 'Andere' und fuegen Sie Ihre Beschreibung nach dem [Answer]:-Tag hinzu."
```

### Widerspruchs- und Mehrdeutigkeitserkennung

**VERPFLICHTEND**: Nach dem Lesen der Benutzerantworten MUESSEN Sie auf Widersprueche und Mehrdeutigkeiten pruefen.

#### Widersprueche erkennen
Nach logisch inkonsistenten Antworten suchen:
- Umfangsdiskrepanz: "Bugfix", aber "Gesamte Codebasis betroffen"
- Risikodiskrepanz: "Niedriges Risiko", aber "Breaking Changes"
- Zeitplandiskrepanz: "Schnelle Loesung", aber "Mehrere Subsysteme"
- Auswirkungsdiskrepanz: "Einzelne Komponente", aber "Erhebliche Architekturaeenderungen"

#### Mehrdeutigkeiten erkennen
Nach unklaren oder grenzwertigen Antworten suchen:
- Antworten, die zu mehreren Klassifizierungen passen koennten
- Antworten ohne ausreichende Spezifitaet
- Widerspruchliche Indikatoren ueber mehrere Fragen hinweg

#### Klaerungsfragen erstellen
Wenn Widersprueche oder Mehrdeutigkeiten erkannt werden:

1. **Klaerungsdatei erstellen**: `{phasenname}-clarification-questions.md`
2. **Problem erklaeren**: Klar angeben, welcher Widerspruch/welche Mehrdeutigkeit erkannt wurde
3. **Gezielte Fragen stellen**: Mehrfachauswahl-Format verwenden, um das Problem zu loesen
4. **Auf Originalfragen verweisen**: Zeigen, welche Fragen widerspruchliche Antworten hatten

**Beispiel**:
```markdown
# [Phasenname] Klaerungsfragen

Ich habe Widersprueche in Ihren Antworten erkannt, die geklaert werden muessen:

## Widerspruch 1: [Kurze Beschreibung]
Sie haben "[Antwort A]" (F[X]:[Buchstabe]) angegeben, aber auch "[Antwort B]" (F[Y]:[Buchstabe]).
Diese Antworten sind widerspruechlich, weil [Erklaerung].

### Klaerungsfrage 1
[Spezifische Frage zur Loesung des Widerspruchs]

A) [Option, die zur ersten Antwort tendiert]

B) [Option, die zur zweiten Antwort tendiert]

C) [Option, die einen Mittelweg bietet]

D) [Option, die die Frage neu formuliert]

[Answer]: 

## Mehrdeutigkeit 1: [Kurze Beschreibung]
Ihre Antwort auf F[X] ("[Antwort]") ist mehrdeutig, weil [Erklaerung].

### Klaerungsfrage 2
[Spezifische Frage zur Klaerung der Mehrdeutigkeit]

A) [Klare Option 1]

B) [Klare Option 2]

C) [Klare Option 3]

D) [Klare Option 4]

[Answer]: 
```

#### Workflow fuer Klaerungen

1. **Erkennen**: Alle Antworten auf Widersprueche/Mehrdeutigkeiten analysieren
2. **Erstellen**: Klaerungsfragedatei generieren, wenn Probleme gefunden
3. **Informieren**: Benutzer ueber die Probleme und die Klaerungsdatei informieren
4. **Warten**: Nicht fortfahren, bis Benutzer Klaerungen bereitstellt
5. **Erneut validieren**: Nach Klaerungen erneut auf Konsistenz pruefen
6. **Fortfahren**: Nur weitergehen, wenn alle Widersprueche geloest sind

#### Beispiel-Benutzernachricht
```
"Ich habe 2 Widersprueche in Ihren Antworten erkannt:

1. Bugfix-Umfang vs. Codebasis-Auswirkung (F1 vs F2)
2. Niedriges Risiko vs. Breaking Changes (F7 vs F4)

Ich habe classification-clarification-questions.md mit 2 Fragen erstellt, um diese zu loesen.
Bitte beantworten Sie diese Klaerungsfragen, bevor ich mit der Klassifizierung fortfahren kann."
```

### Best Practices

1. **Spezifisch sein**: Fragen sollten klar und eindeutig sein
2. **Umfassend sein**: Alle notwendigen Informationen abdecken
3. **Knapp sein**: Fragen auf ein Thema fokussieren
4. **Praktisch sein**: Optionen sollten realistisch und umsetzbar sein
5. **Konsistent sein**: Dasselbe Format in allen Fragedateien verwenden

### Phasenspezifische Beispiele

#### Beispiel mit 2 sinnvollen Optionen:
```markdown
## Frage 1
Ist dies ein neues Projekt oder eine bestehende Codebasis?

A) Neues Projekt (Greenfield)

B) Bestehende Codebasis (Brownfield)

C) Andere (bitte nach dem [Answer]:-Tag unten beschreiben)

[Answer]: 
```

#### Beispiel mit 3 sinnvollen Optionen:
```markdown
## Frage 2
Was ist das Deployment-Ziel?

A) Cloud (AWS, Azure, GCP)

B) On-Premises-Server

C) Hybrid (sowohl Cloud als auch On-Premises)

D) Andere (bitte nach dem [Answer]:-Tag unten beschreiben)

[Answer]: 
```

#### Beispiel mit 4 sinnvollen Optionen:
```markdown
## Frage 3
Welches Architekturmuster soll verwendet werden?

A) Monolithische Architektur

B) Microservices-Architektur

C) Serverless-Architektur

D) Event-Driven-Architektur

E) Andere (bitte nach dem [Answer]:-Tag unten beschreiben)

[Answer]: 
```

## Zusammenfassung

**Denken Sie daran**: 
- ✅ Immer Fragedateien erstellen
- ✅ Immer Mehrfachauswahl-Format verwenden
- ✅ **Immer "Andere" als LETZTE Option einschliessen (VERPFLICHTEND)**
- ✅ Nur sinnvolle Optionen einschliessen - keine Optionen erfinden, um Plaetze zu fuellen
- ✅ Immer [Answer]:-Tags verwenden
- ✅ Immer auf Benutzerfertigstellung warten
- ✅ Immer Antworten auf Widersprueche validieren
- ✅ Immer Klaerungsdateien erstellen, wenn noetig
- ✅ Immer Widersprueche loesen, bevor fortgefahren wird
- ❌ Niemals Fragen im Chat stellen
- ❌ Niemals Optionen erfinden, nur um A, B, C, D zu haben
- ❌ Niemals ohne Antworten fortfahren
- ❌ Niemals mit ungeloesten Widerspruechen fortfahren
- ❌ Niemals Annahmen ueber mehrdeutige Antworten treffen
