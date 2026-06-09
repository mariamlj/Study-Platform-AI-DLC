# AI-DLC Terminologie-Glossar

## Kernterminologie

### Phase vs. Stufe

**Phase**: Eine der drei uebergeordneten Lebenszyklus-Phasen in AI-DLC
- 🔵 **INCEPTION-PHASE** - Planung & Architektur (WAS und WARUM)
- 🟢 **CONSTRUCTION-PHASE** - Design, Implementierung & Test (WIE)
- 🟡 **OPERATIONS-PHASE** - Deployment & Monitoring (zukuenftige Erweiterung)

**Stufe**: Eine einzelne Workflow-Aktivitaet innerhalb einer Phase
- Beispiele: Context-Assessment-Stufe, Requirements-Assessment-Stufe, Code-Generation-Stufe
- Jede Stufe hat spezifische Voraussetzungen, Schritte und Ausgaben
- Stufen koennen IMMER-AUSFUEHREN oder BEDINGT sein

**Verwendungsbeispiele**:
- ✅ "Die CONSTRUCTION-Phase enthaelt 7 Stufen"
- ✅ "Die Code-Generation-Stufe wird immer ausgefuehrt"
- ✅ "Wir sind in der INCEPTION-Phase und fuehren die Requirements-Assessment-Stufe aus"
- ❌ "Die Requirements-Assessment-Phase" (sollte "Stufe" sein)
- ❌ "Die CONSTRUCTION-Stufe" (sollte "Phase" sein)

## Drei-Phasen-Lebenszyklus

### INCEPTION-PHASE
**Zweck**: Planung und architektonische Entscheidungen  
**Fokus**: Bestimmen, WAS gebaut wird und WARUM  
**Speicherort**: `inception/`-Verzeichnis

**Stufen**:
- Workspace-Erkennung (IMMER)
- Reverse Engineering (BEDINGT - nur Brownfield)
- Anforderungsanalyse (IMMER - Adaptive Tiefe)
- User Stories (BEDINGT)
- Workflow-Planung (IMMER)
- Anwendungsdesign (BEDINGT)
- Units-Generierung (BEDINGT)

**Ausgaben**: Anforderungen, User Stories, architektonische Entscheidungen, Unit-Definitionen

### CONSTRUCTION-PHASE
**Zweck**: Detailliertes Design und Implementierung  
**Fokus**: Bestimmen, WIE es gebaut wird  
**Speicherort**: `construction/`-Verzeichnis

**Stufen**:
- Funktionales Design (BEDINGT, pro Unit)
- NFR-Anforderungen (BEDINGT, pro Unit)
- NFR-Design (BEDINGT, pro Unit)
- Infrastruktur-Design (BEDINGT, pro Unit)
- Code-Generierung (IMMER) - umfasst Teil 1: Planung und Teil 2: Generierung
- Build und Test (IMMER)

**Ausgaben**: Design-Artefakte, NFR-Implementierungen, Code, Tests

### OPERATIONS-PHASE
**Zweck**: Deployment und Betriebsbereitschaft  
**Fokus**: Wie DEPLOYEN und BETREIBEN  
**Speicherort**: `operations/`-Verzeichnis

**Stufen**:
- Operations (PLATZHALTER)

**Ausgaben**: Build-Anweisungen, Deployment-Leitfaeden, Monitoring-Setup, Verifizierungsverfahren

---

## Workflow-Stufen

### Immer-Ausfuehren-Stufen
- **Workspace-Erkennung**: Erstanalyse des Workspace-Zustands und Projekttyps
- **Anforderungsanalyse**: Anforderungen sammeln (Tiefe variiert basierend auf Komplexitaet)
- **Workflow-Planung**: Ausfuehrungsplan erstellen, welche Phasen ausgefuehrt werden
- **Code-Generierung**: Einzelne Stufe mit zwei Teilen - Teil 1 (Planung) erstellt detaillierte Implementierungsplaene, Teil 2 (Generierung) generiert tatsaechlichen Code basierend auf Plaenen und vorherigen Artefakten
- **Build und Test**: Alle Units bauen und umfassende Tests ausfuehren

### Bedingte Stufen
- **Reverse Engineering**: Bestehende Codebasis analysieren (nur Brownfield-Projekte)
- **User Stories**: User Stories und Personas erstellen (umfasst Story-Planung und Story-Generierung)
- **Anwendungsdesign**: Anwendungskomponenten, Methoden, Geschaeftsregeln und Services entwerfen
- **Units-Generierung**: System in Arbeitseinheiten zerlegen (umfasst interne Planungs- und Generierungs-Unterschritte, plus Pro-Unit-Design)
- **Funktionales Design**: Technologieagnostisches Geschaeftslogik-Design (pro Unit)
- **NFR-Anforderungen**: NFRs bestimmen und Tech-Stack auswaehlen (pro Unit)
- **NFR-Design**: NFR-Muster und logische Komponenten einarbeiten (pro Unit)
- **Infrastruktur-Design**: Auf tatsaechliche Infrastruktur-Services abbilden (pro Unit)

## Anwendungsdesign-Begriffe

- **Komponente**: Eine funktionale Einheit mit spezifischen Verantwortlichkeiten
- **Methode**: Eine Funktion oder Operation innerhalb einer Komponente mit definierten Geschaeftsregeln
- **Geschaeftsregel**: Logik, die Methodenverhalten und Validierung steuert
- **Service**: Orchestrierungsschicht, die Geschaeftslogik ueber Komponenten hinweg koordiniert
- **Komponentenabhaengigkeit**: Beziehung und Kommunikationsmuster zwischen Komponenten

## Architekturbegriffe (Infrastruktur)

### Arbeitseinheit (Unit of Work)
Eine logische Gruppierung von User Stories fuer Entwicklungszwecke. Der Begriff wird waehrend der Planung und Zerlegung verwendet.

**Verwendung**: "Wir muessen das System in Arbeitseinheiten zerlegen"

### Service
Eine unabhaengig deploybare Komponente in einer Microservices-Architektur. Jeder Service ist eine separate Arbeitseinheit.

**Verwendung**: "Der Payment-Service verarbeitet alle Zahlungen"

### Modul
Eine logische Gruppierung von Funktionalitaet innerhalb eines einzelnen Services oder Monolithen. Module sind nicht unabhaengig deploybar.

**Verwendung**: "Das Authentifizierungsmodul innerhalb des User-Service"

### Komponente
Ein wiederverwendbarer Baustein innerhalb eines Services oder Moduls. Komponenten sind Klassen, Funktionen oder Pakete, die spezifische Funktionalitaet bieten.

**Verwendung**: "Die EmailValidator-Komponente validiert E-Mail-Adressen"

## Terminologie-Richtlinien

### Wann welchen Begriff verwenden

**Arbeitseinheit (Unit of Work)**:
- Waehrend der Units-Generierungsstufe
- Bei der Diskussion der Systemzerlegung
- In Planungsdokumenten und -diskussionen
- Beispiel: "Wie sollen wir dies in Arbeitseinheiten zerlegen?"

**Service**:
- Bei Bezug auf unabhaengig deploybare Komponenten
- Im Kontext von Microservices-Architektur
- In Deployment- und Infrastruktur-Diskussionen
- Beispiel: "Der Order-Service wird auf ECS deployed"

**Modul**:
- Bei Bezug auf logische Gruppierungen innerhalb eines Services
- Im Kontext von Monolith-Architektur
- Bei der Diskussion interner Organisation
- Beispiel: "Das Reporting-Modul generiert alle Berichte"

**Komponente**:
- Bei Bezug auf spezifische Klassen, Funktionen oder Pakete
- In Design- und Implementierungsdiskussionen
- Bei der Diskussion wiederverwendbarer Bausteine
- Beispiel: "Die DatabaseConnection-Komponente verwaltet Verbindungen"

## Stufen-Terminologie

### Planung vs. Generierung
- **Planung**: Erstellen eines Plans mit Fragen und Checkboxen zur Ausfuehrung
- **Generierung**: Ausfuehren des Plans zur Erstellung von Artefakten

Beispiele (dies sind interne Unterschritte innerhalb einer einzelnen Stufe, keine separaten Stufen):
- Story-Planung -> Story-Generierung (innerhalb der User-Stories-Stufe)
- Units-Planung -> Units-Generierung (innerhalb der Units-Generierungsstufe)
- Unit-Design-Planung -> Unit-Design-Generierung (innerhalb des Pro-Unit-Designs)
- NFR-Planung -> NFR-Generierung (innerhalb der NFR-Anforderungsstufe)
- Code-Generierung Teil 1 (Planung) -> Code-Generierung Teil 2 (Generierung)

### Tiefenstufen
- **Minimal**: Schnelle, fokussierte Ausfuehrung fuer einfache Aenderungen
- **Standard**: Normale Tiefe mit Standard-Artefakten fuer typische Projekte
- **Umfassend**: Volle Tiefe mit allen Artefakten fuer komplexe/hochriskante Projekte

## Artefakttypen

### Plaene
Dokumente mit Checkboxen und Fragen, die die Ausfuehrung leiten.
- Gespeichert in `aidlc-docs/plans/`
- Beispiele: `story-generation-plan.md`, `unit-of-work-plan.md`

### Artefakte
Generierte Ausgaben aus der Ausfuehrung von Plaenen.
- Gespeichert in verschiedenen `aidlc-docs/`-Unterverzeichnissen
- Beispiele: `requirements.md`, `stories.md`, `design.md`

### Statusdateien
Dateien, die den Workflow-Fortschritt und -Status verfolgen.
- `aidlc-state.md`: Gesamter Workflow-Status
- `audit.md`: Vollstaendiger Audit-Trail aller Interaktionen

## Gaengige Abkuerzungen

- **AI-DLC**: AI-Driven Development Life Cycle (KI-gesteuerter Entwicklungslebenszyklus)
- **NFR**: Non-Functional Requirements (Nicht-funktionale Anforderungen)
- **UOW**: Unit of Work (Arbeitseinheit)
- **API**: Application Programming Interface (Anwendungsprogrammierschnittstelle)
- **CDK**: Cloud Development Kit (AWS)
