# Anwendungsdesign - Detaillierte Schritte

## Zweck
**High-Level-Komponentenidentifikation und Service-Layer-Design**

Anwendungsdesign konzentriert sich auf:
- Identifikation der wichtigsten funktionalen Komponenten und ihrer Verantwortlichkeiten
- Definition von Komponentenschnittstellen (nicht detaillierte Geschaeftslogik)
- Design der Service-Schicht fuer Orchestrierung
- Festlegung von Komponentenabhaengigkeiten und Kommunikationsmustern

**Hinweis**: Detailliertes Geschaeftslogik-Design erfolgt spaeter im Funktionalen Design (pro Unit, CONSTRUCTION-Phase)

## Voraussetzungen
- Workspace-Erkennung muss abgeschlossen sein
- Anforderungsanalyse empfohlen (bietet funktionalen Kontext)
- User Stories empfohlen (User Stories leiten Design-Entscheidungen)
- Ausfuehrungsplan muss anzeigen, dass die Anwendungsdesign-Stufe ausgefuehrt werden soll

## Schritt-fuer-Schritt-Ausfuehrung

### 1. Kontext analysieren
- `aidlc-docs/inception/requirements/requirements.md` und `aidlc-docs/inception/user-stories/stories.md` lesen
- Wichtige Geschaeftsfaehigkeiten und Funktionsbereiche identifizieren
- Design-Umfang und Komplexitaet bestimmen

### 2. Anwendungsdesign-Plan erstellen
- Plan mit Checkboxen [] fuer Anwendungsdesign generieren
- Fokus auf Komponenten, Verantwortlichkeiten, Methoden, Geschaeftsregeln und Services
- Jeder Schritt und Unterschritt sollte eine Checkbox [] haben

### 3. Verpflichtende Design-Artefakte in Plan einschliessen
- **IMMER** diese verpflichtenden Artefakte in den Design-Plan einschliessen:
  - [ ] components.md mit Komponentendefinitionen und High-Level-Verantwortlichkeiten generieren
  - [ ] component-methods.md mit Methodensignaturen generieren (Geschaeftsregeln spaeter im Funktionalen Design detailliert)
  - [ ] services.md mit Service-Definitionen und Orchestrierungsmustern generieren
  - [ ] component-dependency.md mit Abhaengigkeitsbeziehungen und Kommunikationsmustern generieren
  - [ ] Design-Vollstaendigkeit und -Konsistenz validieren

### 4. Kontextangemessene Fragen generieren
**ANWEISUNG**: Die Anforderungen und Stories analysieren, um Fragen zu generieren, die fuer DIESES spezifische Anwendungsdesign relevant sind. Die folgenden Kategorien als Leitfaden verwenden. Jede Kategorie bewerten und, im Zweifel ueber die Anwendbarkeit, die Frage stellen statt sie zu ueberspringen - Ueberkonfidenz fuehrt zu schlechten Ergebnissen (siehe overconfidence-prevention.md).

- Fragen im [Answer]:-Tag-Format EINBETTEN
- Auf JEDE Mehrdeutigkeit, fehlende Informationen oder Bereiche konzentrieren, die Klaerung benoetigen
- Fragen generieren, wo immer Benutzereingabe Design-Entscheidungen verbessern wuerde
- **Im Zweifel die Frage stellen** - Ueberkonfidenz fuehrt zu schlechten Designs

**Zu bewertende Fragenkategorien** (ALLE Kategorien beruecksichtigen):
- **Komponentenidentifikation** - Nach Komponentengrenzen, Organisation und Gruppierungsstrategien fragen
- **Komponentenmethoden** - Nach Methodensignaturen, Eingabe-/Ausgabe-Erwartungen und Schnittstellenvertraegen fragen (detaillierte Geschaeftsregeln kommen spaeter)
- **Service-Layer-Design** - Nach Service-Orchestrierung, Grenzen und Koordinationsmustern fragen
- **Komponentenabhaengigkeiten** - Nach Kommunikationsmustern, Abhaengigkeitsverwaltung und Kopplungsbedenken fragen
- **Design-Patterns** - Nach Architekturstil-Praeferenzen, Pattern-Auswahl und Design-Einschraenkungen fragen

### 5. Anwendungsdesign-Plan speichern
- Als `aidlc-docs/inception/plans/application-design-plan.md` speichern
- Alle [Answer]:-Tags fuer Benutzereingabe einschliessen
- Sicherstellen, dass der Plan alle Design-Aspekte abdeckt

### 6. Benutzereingabe anfordern
- Benutzer bitten, [Answer]:-Tags direkt im Plandokument auszufuellen
- Wichtigkeit von Design-Entscheidungen betonen
- Klare Anweisungen zum Ausfuellen der [Answer]:-Tags bereitstellen

### 7. Antworten sammeln
- Warten, bis der Benutzer Antworten zu allen Fragen mit [Answer]:-Tags im Dokument bereitstellt
- Nicht fortfahren, bis ALLE [Answer]:-Tags ausgefuellt sind
- Das Dokument ueberpruefen, um sicherzustellen, dass keine [Answer]:-Tags leer sind

### 8. ANTWORTEN ANALYSIEREN (VERPFLICHTEND)
Vor dem Fortfahren MUESSEN Sie alle Benutzerantworten sorgfaeltig ueberpruefen auf:
- **Vage oder mehrdeutige Antworten**: "Mischung aus", "irgendwo zwischen", "nicht sicher", "kommt darauf an"
- **Undefinierte Kriterien oder Begriffe**: Verweise auf Konzepte ohne klare Definitionen
- **Widerspruechliche Antworten**: Antworten, die miteinander in Konflikt stehen
- **Fehlende Design-Details**: Antworten ohne spezifische Anleitung
- **Antworten, die Optionen kombinieren**: Antworten, die verschiedene Ansaetze zusammenfuehren, ohne klare Entscheidungsregeln

### 9. VERPFLICHTENDE Folgefragen
Wenn die Analyse in Schritt 8 IRGENDWELCHE mehrdeutigen Antworten aufdeckt, MUESSEN Sie:
- Spezifische Folgefragen zum Plandokument mit [Answer]:-Tags hinzufuegen
- NICHT zur Genehmigung fortfahren, bis alle Mehrdeutigkeiten geloest sind
- Beispiele fuer erforderliche Nachfragen:
  - "Sie erwahnten 'Mischung aus A und B' - welches spezifische Kriterium sollte bestimmen, wann A vs. B verwendet wird?"
  - "Sie sagten 'irgendwo zwischen A und B' - koennen Sie den genauen Mittelweg-Ansatz definieren?"
  - "Sie gaben an 'nicht sicher' - welche zusaetzlichen Informationen wuerden Ihnen bei der Entscheidung helfen?"
  - "Sie erwahnten 'kommt auf Komplexitaet an' - wie definieren Sie Komplexitaetsstufen?"

### 10. Anwendungsdesign-Artefakte generieren
- Den genehmigten Plan ausfuehren, um Design-Artefakte zu generieren
- `aidlc-docs/inception/application-design/components.md` erstellen mit:
  - Komponentenname und Zweck
  - Komponentenverantwortlichkeiten
  - Komponentenschnittstellen
- `aidlc-docs/inception/application-design/component-methods.md` erstellen mit:
  - Methodensignaturen fuer jede Komponente
  - High-Level-Zweck jeder Methode
  - Eingabe-/Ausgabetypen
  - Hinweis: Detaillierte Geschaeftsregeln werden im Funktionalen Design definiert (pro Unit, CONSTRUCTION-Phase)
- `aidlc-docs/inception/application-design/services.md` erstellen mit:
  - Service-Definitionen
  - Service-Verantwortlichkeiten
  - Service-Interaktionen und Orchestrierung
- `aidlc-docs/inception/application-design/component-dependency.md` erstellen mit:
  - Abhaengigkeitsmatrix, die Beziehungen zeigt
  - Kommunikationsmuster zwischen Komponenten
  - Datenflussdiagramme
- `aidlc-docs/inception/application-design/application-design.md` erstellen, das die oben erstellten mehreren Design-Dokumente in einem einzigen Dokument konsolidiert.

### 11. Genehmigung protokollieren
- Genehmigungsaufforderung mit Zeitstempel in `aidlc-docs/audit.md` protokollieren
- Vollstaendigen Genehmigungsaufforderungstext einschliessen
- ISO-8601-Zeitstempelformat verwenden

### 12. Abschlussnachricht praesentieren

```markdown
# 🏗️ Anwendungsdesign abgeschlossen

[KI-generierte Zusammenfassung der erstellten Anwendungsdesign-Artefakte in Aufzaehlungspunkten]

> **📋 <u>**UEBERPRUEFUNG ERFORDERLICH:**</u>**  
> Bitte ueberpruefen Sie die Anwendungsdesign-Artefakte unter: `aidlc-docs/inception/application-design/`

> **🚀 <u>**WIE GEHT ES WEITER?**</u>**
>
> **Sie koennen:**
>
> 🔧 **Aenderungen anfordern** - Bei Bedarf Aenderungen am Anwendungsdesign anfordern
> [WENN Units-Generierung uebersprungen wird:]
> 📝 **Units-Generierung hinzufuegen** - **Units-Generierung**-Stufe einschliessen (derzeit uebersprungen)
> ✅ **Genehmigen & Fortfahren** - Design genehmigen und zu **[Units-Generierung/CONSTRUCTION-PHASE]** fortfahren
```

### 13. Auf ausdrueckliche Genehmigung warten
- Nicht fortfahren, bis der Benutzer das Anwendungsdesign ausdruecklich genehmigt
- Die Genehmigung muss klar und eindeutig sein
- Wenn der Benutzer Aenderungen wuenscht, das Design aktualisieren und Genehmigungsprozess wiederholen

### 14. Genehmigungsantwort aufzeichnen
- Die Genehmigungsantwort des Benutzers mit Zeitstempel in `aidlc-docs/audit.md` protokollieren
- Den genauen Antworttext des Benutzers einschliessen
- Den Genehmigungsstatus klar markieren

### 15. Fortschritt aktualisieren
- Anwendungsdesign-Stufe als abgeschlossen in `aidlc-docs/aidlc-state.md` markieren
- Den Abschnitt "Aktueller Status" aktualisieren
- Fuer den Uebergang zur naechsten Stufe vorbereiten
