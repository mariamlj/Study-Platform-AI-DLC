# AI-DLC Adaptiver Workflow - Ueberblick

**Zweck**: Technische Referenz fuer KI-Modell und Entwickler zum Verstaendnis der vollstaendigen Workflow-Struktur.

**Hinweis**: Aehnlicher Inhalt existiert in welcome-message.md (Benutzer-Willkommensnachricht) und README.md (Dokumentation). Diese Duplizierung ist BEABSICHTIGT - jede Datei dient einem anderen Zweck:
- **Diese Datei**: Detaillierte technische Referenz mit Mermaid-Diagramm fuer KI-Modell-Kontextladung
- **welcome-message.md**: Benutzerorientierte Willkommensnachricht mit ASCII-Diagramm
- **README.md**: Menschenlesbare Dokumentation fuer das Repository

## Der Drei-Phasen-Lebenszyklus:
* **INCEPTION-PHASE**: Planung und Architektur (Workspace-Erkennung + bedingte Phasen + Workflow-Planung)
* **CONSTRUCTION-PHASE**: Design, Implementierung, Build und Test (pro Unit-Design + Code-Generierung + Build & Test)
* **OPERATIONS-PHASE**: Platzhalter fuer zukuenftige Deployment- und Monitoring-Workflows

## Der adaptive Workflow:
* **Workspace-Erkennung** (immer) -> **Reverse Engineering** (nur Brownfield) -> **Anforderungsanalyse** (immer, adaptive Tiefe) -> **Bedingte Phasen** (nach Bedarf) -> **Workflow-Planung** (immer) -> **Code-Generierung** (immer, pro Unit) -> **Build und Test** (immer)

## So funktioniert es:
* **KI analysiert** Ihre Anfrage, Ihren Workspace und die Komplexitaet, um zu bestimmen, welche Stufen benoetigt werden
* **Diese Stufen werden immer ausgefuehrt**: Workspace-Erkennung, Anforderungsanalyse (adaptive Tiefe), Workflow-Planung, Code-Generierung (pro Unit), Build und Test
* **Alle anderen Stufen sind bedingt**: Reverse Engineering, User Stories, Anwendungsdesign, Units-Generierung, Pro-Unit-Design-Stufen (Funktionales Design, NFR-Anforderungen, NFR-Design, Infrastruktur-Design)
* **Keine festen Reihenfolgen**: Stufen werden in der Reihenfolge ausgefuehrt, die fuer Ihre spezifische Aufgabe sinnvoll ist

## Die Rolle Ihres Teams:
* **Fragen beantworten** in dedizierten Fragedateien mit [Answer]:-Tags und Buchstabenauswahl (A, B, C, D, E)
* **Option E verfuegbar**: "Andere" waehlen und Ihre benutzerdefinierte Antwort beschreiben, wenn die angebotenen Optionen nicht passen
* **Als Team arbeiten**, um jede Phase zu ueberpruefen und zu genehmigen, bevor fortgefahren wird
* **Gemeinsam entscheiden** ueber den architektonischen Ansatz bei Bedarf
* **Wichtig**: Dies ist eine Teamarbeit - relevante Stakeholder fuer jede Phase einbeziehen

## AI-DLC Drei-Phasen-Workflow:

```mermaid
flowchart TD
    Start(["Benutzeranfrage"])
    
    subgraph INCEPTION["🔵 INCEPTION-PHASE"]
        WD["Workspace-Erkennung<br/><b>IMMER</b>"]
        RE["Reverse Engineering<br/><b>BEDINGT</b>"]
        RA["Anforderungsanalyse<br/><b>IMMER</b>"]
        Stories["User Stories<br/><b>BEDINGT</b>"]
        WP["Workflow-Planung<br/><b>IMMER</b>"]
        AppDesign["Anwendungsdesign<br/><b>BEDINGT</b>"]
        UnitsG["Units-Generierung<br/><b>BEDINGT</b>"]
    end
    
    subgraph CONSTRUCTION["🟢 CONSTRUCTION-PHASE"]
        FD["Funktionales Design<br/><b>BEDINGT</b>"]
        NFRA["NFR-Anforderungen<br/><b>BEDINGT</b>"]
        NFRD["NFR-Design<br/><b>BEDINGT</b>"]
        ID["Infrastruktur-Design<br/><b>BEDINGT</b>"]
        CG["Code-Generierung<br/><b>IMMER</b>"]
        BT["Build und Test<br/><b>IMMER</b>"]
    end
    
    subgraph OPERATIONS["🟡 OPERATIONS-PHASE"]
        OPS["Operations<br/><b>PLATZHALTER</b>"]
    end
    
    Start --> WD
    WD -.-> RE
    WD --> RA
    RE --> RA
    
    RA -.-> Stories
    RA --> WP
    Stories --> WP
    
    WP -.-> AppDesign
    WP -.-> UnitsG
    AppDesign -.-> UnitsG
    UnitsG --> FD
    FD -.-> NFRA
    NFRA -.-> NFRD
    NFRD -.-> ID
    
    WP --> CG
    FD --> CG
    NFRA --> CG
    NFRD --> CG
    ID --> CG
    CG -.->|Naechste Unit| FD
    CG --> BT
    BT -.-> OPS
    BT --> End(["Abgeschlossen"])
    
    style WD fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style RA fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style WP fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff

    style CG fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style BT fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style OPS fill:#BDBDBD,stroke:#424242,stroke-width:2px,stroke-dasharray: 5 5,color:#000
    style RE fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray: 5 5,color:#000
    style Stories fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray: 5 5,color:#000
    style AppDesign fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray: 5 5,color:#000

    style UnitsG fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray: 5 5,color:#000
    style FD fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray: 5 5,color:#000
    style NFRA fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray: 5 5,color:#000
    style NFRD fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray: 5 5,color:#000
    style ID fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray: 5 5,color:#000
    style INCEPTION fill:#BBDEFB,stroke:#1565C0,stroke-width:3px, color:#000
    style CONSTRUCTION fill:#C8E6C9,stroke:#2E7D32,stroke-width:3px, color:#000
    style OPERATIONS fill:#FFF59D,stroke:#F57F17,stroke-width:3px, color:#000
    style Start fill:#CE93D8,stroke:#6A1B9A,stroke-width:3px,color:#000
    style End fill:#CE93D8,stroke:#6A1B9A,stroke-width:3px,color:#000
    
    linkStyle default stroke:#333,stroke-width:2px
```

**Stufenbeschreibungen:**

**🔵 INCEPTION-PHASE** - Planung und Architektur
- Workspace-Erkennung: Workspace-Zustand und Projekttyp analysieren (IMMER)
- Reverse Engineering: Bestehende Codebasis analysieren (BEDINGT - nur Brownfield)
- Anforderungsanalyse: Anforderungen sammeln und validieren (IMMER - Adaptive Tiefe)
- User Stories: User Stories und Personas erstellen (BEDINGT)
- Workflow-Planung: Ausfuehrungsplan erstellen (IMMER)
- Anwendungsdesign: High-Level-Komponentenidentifikation und Service-Layer-Design (BEDINGT)
- Units-Generierung: In Arbeitseinheiten zerlegen (BEDINGT)

**🟢 CONSTRUCTION-PHASE** - Design, Implementierung, Build und Test
- Funktionales Design: Detailliertes Geschaeftslogik-Design pro Unit (BEDINGT, pro Unit)
- NFR-Anforderungen: NFRs bestimmen und Tech-Stack auswaehlen (BEDINGT, pro Unit)
- NFR-Design: NFR-Muster und logische Komponenten einarbeiten (BEDINGT, pro Unit)
- Infrastruktur-Design: Auf tatsaechliche Infrastruktur-Services abbilden (BEDINGT, pro Unit)
- Code-Generierung: Code generieren mit Teil 1 - Planung, Teil 2 - Generierung (IMMER, pro Unit)
- Build und Test: Alle Units bauen und umfassende Tests ausfuehren (IMMER)

**🟡 OPERATIONS-PHASE** - Platzhalter
- Operations: Platzhalter fuer zukuenftige Deployment- und Monitoring-Workflows (PLATZHALTER)

**Schluesselprinzipien:**
- Phasen werden nur ausgefuehrt, wenn sie Mehrwert bieten
- Jede Phase wird unabhaengig bewertet
- INCEPTION konzentriert sich auf "Was" und "Warum"
- CONSTRUCTION konzentriert sich auf "Wie" plus "Build und Test"
- OPERATIONS ist Platzhalter fuer zukuenftige Erweiterung
- Einfache Aenderungen koennen bedingte INCEPTION-Stufen ueberspringen
- Komplexe Aenderungen erhalten vollstaendige INCEPTION- und CONSTRUCTION-Behandlung
