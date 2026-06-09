# Reverse Engineering

**Zweck**: Bestehende Codebasis analysieren und umfassende Design-Artefakte generieren

**Ausfuehren wenn**: Brownfield-Projekt erkannt (bestehender Code im Workspace gefunden)

**Ueberspringen wenn**: Greenfield-Projekt (kein bestehender Code)

**Verhalten bei erneuter Ausfuehrung**: Erneute Ausfuehrung wird durch workspace-detection.md gesteuert. Wenn bestehende Reverse-Engineering-Artefakte gefunden werden und noch aktuell sind, werden sie geladen und Reverse Engineering wird uebersprungen. Wenn Artefakte veraltet sind (aelter als die letzte signifikante Aenderung der Codebasis) oder der Benutzer ausdruecklich eine erneute Ausfuehrung anfordert, wird Reverse Engineering erneut ausgefuehrt, um sicherzustellen, dass Artefakte den aktuellen Code-Zustand widerspiegeln

## Schritt 1: Multi-Paket-Erkennung

### 1.1 Workspace scannen
- Alle Pakete (nicht nur erwaehnte)
- Paketbeziehungen ueber Konfigurationsdateien
- Pakettypen: Anwendung, CDK/Infrastruktur, Modelle, Clients, Tests

### 1.2 Geschaeftskontext verstehen
- Das Kerngeschaeft, das das System insgesamt implementiert
- Die Geschaeftsuebersicht jedes Pakets
- Liste der Geschaeftstransaktionen, die im System implementiert sind

### 1.3 Infrastruktur-Erkennung
- CDK-Pakete (package.json mit CDK-Abhaengigkeiten)
- Terraform (.tf-Dateien)
- CloudFormation (.yaml/.json-Templates)
- Deployment-Skripte

### 1.4 Build-System-Erkennung
- Build-Systeme: Brazil, Maven, Gradle, npm
- Konfigurationsdateien fuer Build-System-Deklarationen
- Build-Abhaengigkeiten zwischen Paketen

### 1.5 Service-Architektur-Erkennung
- Lambda-Funktionen (Handler, Trigger)
- Container-Services (Docker/ECS-Konfigurationen)
- API-Definitionen (Smithy-Modelle, OpenAPI-Spezifikationen)
- Datenspeicher (DynamoDB, S3 usw.)

### 1.6 Codequalitaets-Analyse
- Programmiersprachen und Frameworks
- Testabdeckungs-Indikatoren
- Linting-Konfigurationen
- CI/CD-Pipelines

## Schritt 2: Geschaeftsuebersicht-Dokumentation generieren

`aidlc-docs/inception/reverse-engineering/business-overview.md` erstellen:

```markdown
# Geschaeftsuebersicht

## Geschaeftskontext-Diagramm
[Mermaid-Diagramm, das den Geschaeftskontext zeigt]

## Geschaeftsbeschreibung
- **Geschaeftsbeschreibung**: [Gesamte Geschaeftsbeschreibung dessen, was das System tut]
- **Geschaeftstransaktionen**: [Liste der Geschaeftstransaktionen, die das System implementiert, und deren Beschreibungen]
- **Geschaeftswoerterbuch**: [Geschaeftsbegriffe, denen das System folgt, und deren Bedeutung]

## Geschaeftsbeschreibungen auf Komponentenebene
### [Paket-/Komponentenname]
- **Zweck**: [Was es aus Geschaeftsperspektive tut]
- **Verantwortlichkeiten**: [Hauptverantwortlichkeiten]
```

## Schritt 3: Architektur-Dokumentation generieren

`aidlc-docs/inception/reverse-engineering/architecture.md` erstellen:

```markdown
# Systemarchitektur

## Systemueberblick
[High-Level-Beschreibung des Systems]

## Architekturdiagramm
[Mermaid-Diagramm, das alle Pakete, Services, Datenspeicher, Beziehungen zeigt]

## Komponentenbeschreibungen
### [Paket-/Komponentenname]
- **Zweck**: [Was es tut]
- **Verantwortlichkeiten**: [Hauptverantwortlichkeiten]
- **Abhaengigkeiten**: [Wovon es abhaengt]
- **Typ**: [Anwendung/Infrastruktur/Modell/Client/Test]

## Datenfluss
[Mermaid-Sequenzdiagramm der wichtigsten Workflows]

## Integrationspunkte
- **Externe APIs**: [Liste mit Zwecken]
- **Datenbanken**: [Liste mit Zwecken]
- **Drittanbieter-Services**: [Liste mit Zwecken]

## Infrastrukturkomponenten
- **CDK-Stacks**: [Liste mit Zwecken]
- **Deployment-Modell**: [Beschreibung]
- **Netzwerk**: [VPC, Subnetze, Security Groups]
```

## Schritt 4: Codestruktur-Dokumentation generieren

`aidlc-docs/inception/reverse-engineering/code-structure.md` erstellen:

```markdown
# Codestruktur

## Build-System
- **Typ**: [Maven/Gradle/npm/Brazil]
- **Konfiguration**: [Wichtige Build-Dateien und Einstellungen]

## Wichtige Klassen/Module
[Mermaid-Klassendiagramm oder Modulhierarchie]

### Bestandsaufnahme bestehender Dateien
[Alle Quelldateien mit ihren Zwecken auflisten - diese sind Kandidaten fuer Modifikation in Brownfield-Projekten]

**Beispielformat**:
- `[pfad/zur/datei]` - [Zweck/Verantwortlichkeit]

## Design-Patterns
### [Pattern-Name]
- **Speicherort**: [Wo verwendet]
- **Zweck**: [Warum verwendet]
- **Implementierung**: [Wie implementiert]

## Kritische Abhaengigkeiten
### [Abhaengigkeitsname]
- **Version**: [Versionsnummer]
- **Verwendung**: [Wie und wo verwendet]
- **Zweck**: [Warum benoetigt]
```

## Schritt 5: API-Dokumentation generieren

`aidlc-docs/inception/reverse-engineering/api-documentation.md` erstellen:

```markdown
# API-Dokumentation

## REST-APIs
### [Endpunktname]
- **Methode**: [GET/POST/PUT/DELETE]
- **Pfad**: [/api/pfad]
- **Zweck**: [Was es tut]
- **Anfrage**: [Anfrageformat]
- **Antwort**: [Antwortformat]

## Interne APIs
### [Schnittstellen-/Klassenname]
- **Methoden**: [Liste mit Signaturen]
- **Parameter**: [Parameterbeschreibungen]
- **Rueckgabetypen**: [Rueckgabetyp-Beschreibungen]

## Datenmodelle
### [Modellname]
- **Felder**: [Feldbeschreibungen]
- **Beziehungen**: [Verwandte Modelle]
- **Validierung**: [Validierungsregeln]
```

## Schritt 6: Komponenteninventar generieren

`aidlc-docs/inception/reverse-engineering/component-inventory.md` erstellen:

```markdown
# Komponenteninventar

## Anwendungspakete
- [Paketname] - [Zweck]

## Infrastrukturpakete
- [Paketname] - [CDK/Terraform] - [Zweck]

## Geteilte Pakete
- [Paketname] - [Modelle/Utilities/Clients] - [Zweck]

## Testpakete
- [Paketname] - [Integration/Last/Unit] - [Zweck]

## Gesamtzahl
- **Gesamtpakete**: [Anzahl]
- **Anwendung**: [Anzahl]
- **Infrastruktur**: [Anzahl]
- **Geteilt**: [Anzahl]
- **Test**: [Anzahl]
```

## Schritt 7: Technologie-Stack-Dokumentation generieren

`aidlc-docs/inception/reverse-engineering/technology-stack.md` erstellen:

```markdown
# Technologie-Stack

## Programmiersprachen
- [Sprache] - [Version] - [Verwendung]

## Frameworks
- [Framework] - [Version] - [Zweck]

## Infrastruktur
- [Service] - [Zweck]

## Build-Tools
- [Tool] - [Version] - [Zweck]

## Test-Tools
- [Tool] - [Version] - [Zweck]
```

## Schritt 8: Abhaengigkeiten-Dokumentation generieren

`aidlc-docs/inception/reverse-engineering/dependencies.md` erstellen:

```markdown
# Abhaengigkeiten

## Interne Abhaengigkeiten
[Mermaid-Diagramm, das Paketabhaengigkeiten zeigt]

### [Paket A] haengt ab von [Paket B]
- **Typ**: [Compile/Runtime/Test]
- **Grund**: [Warum die Abhaengigkeit existiert]

## Externe Abhaengigkeiten
### [Abhaengigkeitsname]
- **Version**: [Version]
- **Zweck**: [Warum verwendet]
- **Lizenz**: [Lizenztyp]
```

## Schritt 9: Codequalitaets-Bewertung generieren

`aidlc-docs/inception/reverse-engineering/code-quality-assessment.md` erstellen:

```markdown
# Codequalitaets-Bewertung

## Testabdeckung
- **Gesamt**: [Prozentsatz oder Gut/Maessig/Schlecht/Keine]
- **Unit-Tests**: [Status]
- **Integrationstests**: [Status]

## Codequalitaets-Indikatoren
- **Linting**: [Konfiguriert/Nicht konfiguriert]
- **Code-Stil**: [Konsistent/Inkonsistent]
- **Dokumentation**: [Gut/Maessig/Schlecht]

## Technische Schulden
- [Problembeschreibung und Speicherort]

## Muster und Anti-Muster
- **Gute Muster**: [Liste]
- **Anti-Muster**: [Liste mit Speicherorten]
```

## Schritt 10: Zeitstempel-Datei erstellen

`aidlc-docs/inception/reverse-engineering/reverse-engineering-timestamp.md` erstellen:

```markdown
# Reverse-Engineering-Metadaten

**Analysedatum**: [ISO-Zeitstempel]
**Analysator**: AI-DLC
**Workspace**: [Workspace-Pfad]
**Gesamtzahl analysierter Dateien**: [Anzahl]

## Generierte Artefakte
- [x] architecture.md
- [x] code-structure.md
- [x] api-documentation.md
- [x] component-inventory.md
- [x] technology-stack.md
- [x] dependencies.md
- [x] code-quality-assessment.md
```

## Schritt 11: Status-Tracking aktualisieren

`aidlc-docs/aidlc-state.md` aktualisieren:

```markdown
## Reverse-Engineering-Status
- [x] Reverse Engineering - Abgeschlossen am [Zeitstempel]
- **Artefakt-Speicherort**: aidlc-docs/inception/reverse-engineering/
```

## Schritt 12: Abschlussnachricht dem Benutzer praesentieren

```markdown
# 🔍 Reverse Engineering abgeschlossen

[KI-generierte Zusammenfassung der wichtigsten Ergebnisse aus der Analyse in Aufzaehlungspunkten]

> **📋 <u>**UEBERPRUEFUNG ERFORDERLICH:**</u>**  
> Bitte ueberpruefen Sie die Reverse-Engineering-Artefakte unter: `aidlc-docs/inception/reverse-engineering/`

> **🚀 <u>**WIE GEHT ES WEITER?**</u>**
>
> **Sie koennen:**
>
> 🔧 **Aenderungen anfordern** - Bei Bedarf Aenderungen an der Reverse-Engineering-Analyse anfordern
> ✅ **Genehmigen & Fortfahren** - Analyse genehmigen und zu **Anforderungsanalyse** fortfahren
```

## Schritt 13: Auf Benutzergenehmigung warten

- **VERPFLICHTEND**: Nicht fortfahren, bis der Benutzer ausdruecklich genehmigt
- **VERPFLICHTEND**: Antwort des Benutzers in audit.md mit vollstaendiger Roheingabe protokollieren
