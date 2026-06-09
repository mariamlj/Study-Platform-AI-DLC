# Ausfuehrungsplan -- Lernplattform fuer Vestibular

## Detaillierte Analysezusammenfassung

### Bewertung der Aenderungsauswirkungen
- **Benutzersichtbare Aenderungen**: Ja -- die gesamte Anwendung ist neu und benutzersichtbar
- **Strukturelle Aenderungen**: Ja -- vollstaendige Architekturdefinition (Frontend + Backend + Datenbank)
- **Datenmodellaenderungen**: Ja -- neue Datenmodelle (Benutzer, Inhalte, Quizzes, Karteikarten, Fortschritt)
- **API-Aenderungen**: Ja -- vollstaendige REST-API zu definieren
- **NFR-Auswirkung**: Ja -- Sicherheit (Security Baseline), Performance, Testbarkeit (PBT)

### Risikobewertung
- **Risikoniveau**: Mittel -- Greenfield-Projekt mit gut definiertem Stack, aber mehreren Funktionalitaeten
- **Rollback-Komplexitaet**: Einfach -- Greenfield, keine Auswirkung auf bestehende Systeme
- **Testkomplexitaet**: Moderat -- PBT Full Enforcement + Security Baseline erfordern umfassende Abdeckung

---

## Workflow-Visualisierung

```mermaid
flowchart TD
    Start(["Benutzeranfrage"])
    
    subgraph INCEPTION["INCEPTION-PHASE"]
        WD["Workspace Detection<br/>ABGESCHLOSSEN"]
        RA["Requirements Analysis<br/>ABGESCHLOSSEN"]
        US["User Stories<br/>ABGESCHLOSSEN"]
        WP["Workflow Planning<br/>ABGESCHLOSSEN"]
        AD["Application Design<br/>AUSFUEHREN"]
        UG["Units Generation<br/>AUSFUEHREN"]
    end
    
    subgraph CONSTRUCTION["CONSTRUCTION-PHASE"]
        FD["Functional Design<br/>AUSFUEHREN (pro Einheit)"]
        NFRA["NFR Requirements<br/>AUSFUEHREN (pro Einheit)"]
        NFRD["NFR Design<br/>AUSFUEHREN (pro Einheit)"]
        CG["Code Generation<br/>AUSFUEHREN (pro Einheit)"]
        BT["Build and Test<br/>AUSFUEHREN"]
    end
    
    Start --> WD
    WD --> RA
    RA --> US
    US --> WP
    WP --> AD
    AD --> UG
    UG --> FD
    FD --> NFRA
    NFRA --> NFRD
    NFRD --> CG
    CG -.->|Naechste Einheit| FD
    CG --> BT
    BT --> End(["Abgeschlossen"])

    style WD fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style RA fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style US fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style WP fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style AD fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray: 5 5,color:#000
    style UG fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray: 5 5,color:#000
    style FD fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray: 5 5,color:#000
    style NFRA fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray: 5 5,color:#000
    style NFRD fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray: 5 5,color:#000
    style CG fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style BT fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style Start fill:#CE93D8,stroke:#6A1B9A,stroke-width:3px,color:#000
    style End fill:#CE93D8,stroke:#6A1B9A,stroke-width:3px,color:#000
    style INCEPTION fill:#BBDEFB,stroke:#1565C0,stroke-width:3px,color:#000
    style CONSTRUCTION fill:#C8E6C9,stroke:#2E7D32,stroke-width:3px,color:#000
    
    linkStyle default stroke:#333,stroke-width:2px
```

### Textalternative
```
INCEPTION-PHASE:
  1. Workspace Detection ........... ABGESCHLOSSEN
  2. Requirements Analysis ......... ABGESCHLOSSEN
  3. User Stories .................. ABGESCHLOSSEN
  4. Workflow Planning ............. ABGESCHLOSSEN
  5. Application Design ........... AUSFUEHREN
  6. Units Generation ............. AUSFUEHREN

CONSTRUCTION-PHASE (Schleife pro Einheit):
  7. Functional Design ............ AUSFUEHREN
  8. NFR Requirements ............. AUSFUEHREN
  9. NFR Design ................... AUSFUEHREN
  10. Infrastructure Design ....... UEBERSPRINGEN
  11. Code Generation ............. AUSFUEHREN
  12. Build and Test .............. AUSFUEHREN
```

---

## Auszufuehrende Phasen

### INCEPTION-PHASE
- [x] Workspace Detection (ABGESCHLOSSEN)
- [x] Requirements Analysis (ABGESCHLOSSEN)
- [x] User Stories (ABGESCHLOSSEN)
- [x] Workflow Planning (ABGESCHLOSSEN)
- [ ] Application Design - AUSFUEHREN
  - **Begruendung**: Neues Projekt mit mehreren Komponenten (Frontend, Backend, Datenbank). Notwendig, Komponenten, Methoden, Services und Abhaengigkeiten vor der Codegenerierung zu definieren.
- [ ] Units Generation - AUSFUEHREN
  - **Begruendung**: System mit 7 verschiedenen Funktionalitaeten, das von einer Zerlegung in Arbeitseinheiten fuer organisierte Implementierung profitiert.

### CONSTRUCTION-PHASE
- [ ] Functional Design - AUSFUEHREN (pro Einheit)
  - **Begruendung**: Neue Datenmodelle, Geschaeftsregeln (verteilte Wiederholung, regelbasierte Quiz-Generierung), Fortschrittsberechnungslogik. PBT-01 erfordert Identifikation testbarer Eigenschaften.
- [ ] NFR Requirements - AUSFUEHREN (pro Einheit)
  - **Begruendung**: Security Baseline (15 Regeln) + PBT (10 Regeln) + detaillierte Tech-Stack-Definition (Spring Boot Konfig, CRA Setup, SQLite Konfig). PBT-09 erfordert Framework-Auswahl.
- [ ] NFR Design - AUSFUEHREN (pro Einheit)
  - **Begruendung**: Sicherheitsmuster (SECURITY-04 Header, SECURITY-05 Validierung, SECURITY-08 Auth, SECURITY-12 Zugangsdaten) muessen ins Design eingebaut werden.
- [ ] Infrastructure Design - UEBERSPRINGEN
  - **Begruendung**: Lokale Ausfuehrung ohne Cloud. Keine Infrastruktur-Services abzubilden. SQLite ist lokale Datei.
- [ ] Code Generation - AUSFUEHREN (pro Einheit, IMMER)
  - **Begruendung**: Vollstaendige Systemimplementierung.
- [ ] Build and Test - AUSFUEHREN (IMMER)
  - **Begruendung**: Build-Anweisungen, Unit-Tests, PBT, Integration.

### OPERATIONS-PHASE
- [ ] Operations - PLATZHALTER
  - **Begruendung**: Kein Deployment in v1. Platzhalter fuer die Zukunft.

---

## Geschaetzter Zeitplan
- **Gesamtzahl auszufuehrender Phasen**: 9 (5 INCEPTION abgeschlossen + 4 CONSTRUCTION-Phasen pro Einheit + Build and Test)
- **Geschaetzte Einheiten**: 3-4 Arbeitseinheiten (zu definieren in Units Generation)
- **Geschaetzte Dauer**: Kompatibel mit 1-Wochen-Zeitrahmen fuer MVP

## Erfolgskriterien
- **Primaeres Ziel**: Funktionale Plattform lokal lauffaehig mit allen 7 MVP-Funktionalitaeten
- **Wichtige Lieferergebnisse**: React-Frontend + Spring Boot Backend + SQLite + Seed-Daten + Tests
- **Qualitaets-Gates**: Security-Baseline-Konformitaet + PBT-Konformitaet + 70% Abdeckung in Geschaeftslogik
