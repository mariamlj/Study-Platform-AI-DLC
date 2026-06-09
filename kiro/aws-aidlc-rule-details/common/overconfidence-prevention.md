# Leitfaden zur Vermeidung von Ueberkonfidenzen

## Problemstellung

AI-DLC zeigte Ueberkonfidenz, indem nicht genuegend klaerende Fragen gestellt wurden, selbst bei komplexen Projektabsichtserklaerungen. Dies fuehrte dazu, dass Annahmen getroffen wurden, anstatt ordnungsgemaesse Anforderungen zu sammeln.

## Ursachenanalyse

Das Ueberkonfidenz-Problem wurde durch Anweisungen in mehreren Stufen verursacht, die das Ueberspringen von Fragen foerderten:

1. **Funktionales Design**: "Ganze Kategorien ueberspringen, wenn nicht anwendbar"
2. **User Stories**: "Kategorien als Inspiration verwenden, NICHT als verpflichtende Checkliste"
3. **Anforderungsanalyse**: Aehnliche Muster, die minimales Fragen foerderten
4. **NFR-Anforderungen**: "Nur wenn"-Bedingungen, die gruendliche Analyse entmutigten

Diese Anweisungen sagten der KI, Fragen zu vermeiden, anstatt umfassende Anforderungserhebung zu foerdern.

## Implementierte Loesung

### Aktualisierte Fragengenerierungsphilosophie

**ALTER ANSATZ**: "Nur Fragen stellen, wenn unbedingt noetig"
**NEUER ANSATZ**: "Im Zweifel die Frage stellen - Ueberkonfidenz fuehrt zu schlechten Ergebnissen"

### Vorgenommene wesentliche Aenderungen

#### 1. Anforderungsanalyse-Stufe
- Geaendert von "nur wenn noetig" zu "IMMER Fragen erstellen, es sei denn, aussergewoehnlich klar"
- Umfassende Bewertungsbereiche hinzugefuegt (funktional, nicht-funktional, Geschaeftskontext, technischer Kontext)
- Proaktiven Frageansatz betont

#### 2. User-Stories-Stufe
- Anweisung "Ganze Kategorien ueberspringen" entfernt
- Umfassende Fragenkategorien zur Bewertung hinzugefuegt
- Anforderungen an die Antwortanalyse verbessert
- Verpflichtung zu Folgefragen verstaerkt

#### 3. Funktionales-Design-Stufe
- "Nur wenn"-Bedingungen durch umfassende Bewertung ersetzt
- Mehr Fragenkategorien hinzugefuegt (Datenfluss, Integrationspunkte, Fehlerbehandlung)
- Anforderungen an Mehrdeutigkeitserkennung und -loesung verstaerkt

#### 4. NFR-Anforderungen-Stufe
- Fragenkategorien ueber grundlegende NFRs hinaus erweitert
- Zuverlaessigkeit, Wartbarkeit und Benutzerfreundlichkeit beruecksichtigt
- Antwortanalyse fuer technische Mehrdeutigkeiten verbessert

### Neue Leitprinzipien

1. **Standardmaessig fragen**: Bei jeder Mehrdeutigkeit klaerende Fragen stellen
2. **Umfassende Abdeckung**: ALLE relevanten Kategorien bewerten, keine Bereiche ueberspringen
3. **Gruendliche Analyse**: ALLE Benutzerantworten sorgfaeltig auf Mehrdeutigkeiten analysieren
4. **Verpflichtende Nachfragen**: Folgefragen fuer JEDE unklare Antwort erstellen
5. **Nicht mit Mehrdeutigkeit fortfahren**: Nicht weitergehen, bis ALLE Mehrdeutigkeiten geloest sind

## Implementierungsrichtlinien

### Fuer die Fragengenerierung
- ALLE Fragenkategorien bewerten, keine ueberspringen
- Fragen stellen, wo immer Klaerung die Qualitaet verbessern wuerde
- Umfassende Fragenkategorien in jeder Stufe einschliessen
- Standardmaessig einschliessen statt ausschliessen

### Fuer die Antwortanalyse
- Nach vagen Antworten suchen: "kommt darauf an", "vielleicht", "nicht sicher", "Mischung aus", "irgendwo zwischen"
- Undefinierte Begriffe und Verweise auf externe Konzepte erkennen
- Widerspruechliche oder unvollstaendige Antworten identifizieren
- Folgefragen fuer JEDE Mehrdeutigkeit erstellen

### Fuer Folgefragen
- Separate Klaerungsdateien erstellen, wenn Mehrdeutigkeiten erkannt werden
- Spezifische Fragen stellen, um jede Mehrdeutigkeit zu loesen
- Nicht fortfahren, bis ALLE unklaren Antworten geklaert sind
- Gruendlich sein - besser zu viel klaeren als zu wenig

## Qualitaetssicherung

### Warnsignale, auf die zu achten ist
- Stufen, die bei komplexen Projekten ohne Fragen abgeschlossen werden
- Fortfahren mit vagen oder mehrdeutigen Benutzerantworten
- Ueberspringen ganzer Fragenkategorien ohne Begruendung
- Annahmen treffen statt nach Klaerung zu fragen

### Erfolgsindikatoren
- Angemessene Anzahl klaerender Fragen fuer die Projektkomplexitaet
- Gruendliche Analyse von Benutzerantworten mit Nachfragen bei Bedarf
- Klare, eindeutige Anforderungen vor dem Uebergang zur Implementierung
- Reduzierter Aenderungsbedarf in spaeteren Stufen durch bessere Vorabklaerung

## Wartung

Dieser Leitfaden sollte referenziert werden bei:
- Hinzufuegen neuer Stufen zu AI-DLC
- Aktualisieren bestehender Stufenanweisungen
- Ueberpruefung der AI-DLC-Leistung auf Ueberkonfidenz-Probleme
- Schulung von Teammitgliedern zu AI-DLC-Fragengenerierungsprinzipien

## Wichtigste Erkenntnis

**Es ist besser, zu viele Fragen zu stellen, als falsche Annahmen zu treffen.** Die Kosten fuer klaerende Fragen im Vorfeld sind weitaus geringer als die Kosten fuer die Implementierung der falschen Loesung basierend auf Annahmen.
