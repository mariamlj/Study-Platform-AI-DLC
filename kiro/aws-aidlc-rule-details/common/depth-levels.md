# Adaptive Tiefe

**Zweck**: Erklaeren, wie AI-DLC den Detaillierungsgrad an die Problemkomplexitaet anpasst

## Grundprinzip

**Wenn eine Stufe ausgefuehrt wird, werden ALLE definierten Artefakte erstellt. Die "Tiefe" bezieht sich auf den Detaillierungsgrad und die Gruendlichkeit innerhalb dieser Artefakte, die sich an die Komplexitaet des Problems anpassen.**

## Stufenauswahl vs. Detaillierungsgrad

### Stufenauswahl (Binaer)
- **Workflow-Planung** entscheidet: AUSFUEHREN oder UEBERSPRINGEN fuer jede Stufe
- **Wenn AUSFUEHREN**: Stufe laeuft und erstellt ALLE definierten Artefakte
- **Wenn UEBERSPRINGEN**: Stufe laeuft ueberhaupt nicht

### Detaillierungsgrad (Adaptiv)
- **Einfache Probleme**: Knappe Artefakte mit wesentlichen Details
- **Komplexe Probleme**: Umfassende Artefakte mit ausfuehrlichen Details
- **Modell entscheidet**: Basierend auf Problemeigenschaften, nicht auf vorschreibenden Regeln

## Faktoren, die den Detaillierungsgrad beeinflussen

Das Modell beruecksichtigt diese Faktoren bei der Bestimmung des angemessenen Details:

1. **Klarheit der Anfrage**: Wie klar und vollstaendig ist die Anfrage des Benutzers?
2. **Problemkomplexitaet**: Wie komplex ist der Loesungsraum?
3. **Umfang**: Einzelne Datei, Komponente, mehrere Komponenten oder systemweit?
4. **Risikoniveau**: Was ist die Auswirkung von Fehlern oder Auslassungen?
5. **Verfuegbarer Kontext**: Greenfield vs. Brownfield, vorhandene Dokumentation
6. **Benutzerpraeferenzen**: Hat der Benutzer eine Praeferenz fuer Kuerze oder Detail geaeussert?

## Beispiel: Anforderungsanalyse-Artefakte

**Alle Szenarien erstellen die gleichen Artefakte**:
- `requirement-verification-questions.md` (falls benoetigt)
- `requirements.md`

**Hinweis**: Die erste Anfrage des Benutzers wird in `audit.md` erfasst (kein separates user-intent.md erforderlich)

**Detaillierungsgrad variiert nach Komplexitaet**:

### Einfaches Szenario (Bugfix)
- **requirement-verification-questions.md**: notwendige Klaerungsfragen
- **requirements.md**: Knappe funktionale Anforderung, minimale Abschnitte

### Komplexes Szenario (Systemmigration)
- **requirement-verification-questions.md**: Mehrere Runden, 10+ Fragen
- **requirements.md**: Umfassende funktionale + nicht-funktionale Anforderungen, Rueckverfolgbarkeit, Akzeptanzkriterien

## Beispiel: Anwendungsdesign-Artefakte

**Alle Szenarien erstellen die gleichen Artefakte**:
- `application-design.md`
- `component-diagram.md`

**Detaillierungsgrad variiert nach Komplexitaet**:

### Einfaches Szenario (Einzelne Komponente)
- **application-design.md**: Grundlegende Komponentenbeschreibung, Hauptmethoden
- **component-diagram.md**: Einfaches Diagramm mit wesentlichen Beziehungen

### Komplexes Szenario (Multi-Komponenten-System)
- **application-design.md**: Detaillierte Komponentenverantwortlichkeiten, alle Methoden mit Signaturen, Design-Patterns, betrachtete Alternativen
- **component-diagram.md**: Umfassendes Diagramm mit allen Beziehungen, Datenfluessen, Integrationspunkten

## Leitprinzip fuer das Modell

**"Erstelle genau die Details, die fuer das vorliegende Problem benoetigt werden - nicht mehr, nicht weniger."**

- Einfache Probleme nicht kuenstlich mit unnoetigem Detail aufblaehen
- Komplexe Probleme nicht durch Auslassen kritischer Details benachteiligen
- Problemeigenschaften den Detaillierungsgrad natuerlich bestimmen lassen
- Alle erforderlichen Artefakte werden immer erstellt, wenn die Stufe ausgefuehrt wird
