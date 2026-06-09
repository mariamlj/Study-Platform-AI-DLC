# AI-DLC Workflow-Diagramme

Generiert aus `audit.md` -- dokumentieren den vollstaendigen Ablauf des Vestibular-App-Projekts.

---

## 1. Uebersicht der AI-DLC-Phasen

```mermaid
flowchart LR
    subgraph INCEPTION["🔵 INCEPTION"]
        direction TB
        WD[Workspace-Erkennung]
        RA[Anforderungsanalyse]
        US[User Stories]
        WP[Workflow-Planung]
        AD[Application Design]
        UG[Einheiten-Generierung]
        WD --> RA --> US --> WP --> AD --> UG
    end

    subgraph CONSTRUCTION["🟢 CONSTRUCTION"]
        direction TB
        U1[Einheit 1: Lernkern]
        U2[Einheit 2: Personalisierte Uebung]
        U3[Einheit 3: Fortschritt und Feinschliff]
        BT[Build and Test]
        U1 --> U2 --> U3 --> BT
    end

    subgraph OPERATIONS["🟡 OPERATIONS"]
        OP[Platzhalter]
    end

    INCEPTION --> CONSTRUCTION --> OPERATIONS
```

---

## 2. Detaillierter Ablauf der INCEPTION-Phase

```mermaid
flowchart TD
    START([Start: Benutzeranfrage]) --> WD

    subgraph WD["Workspace-Erkennung"]
        WD1[Workspace scannen] --> WD2{Vorhandener Code?}
        WD2 -->|Nein| WD3[Greenfield]
        WD2 -->|Ja| WD4[Brownfield -> Reverse Engineering]
    end

    WD3 --> RA

    subgraph RA["Anforderungsanalyse"]
        RA1[Verifikationsfragen erstellen] --> RA2[12 Fragen generiert]
        RA2 --> RA3[Auf Benutzerantworten warten]
        RA3 --> RA4[Widersprueche analysieren]
        RA4 --> RA5[requirements.md generieren]
        RA5 --> RA6{Benutzerfreigabe?}
        RA6 -->|Ja| RA7[Freigegeben]
    end

    RA7 --> US

    subgraph US["User Stories"]
        US1[Notwendigkeit fuer Stories bewerten] --> US2[Plan mit 5 Fragen erstellen]
        US2 --> US3[Auf Antworten warten]
        US3 --> US4[Mehrdeutigkeiten analysieren]
        US4 --> US5[personas.md + stories.md generieren]
        US5 --> US6{Benutzerfreigabe?}
        US6 -->|Ja| US7[Freigegeben]
    end

    US7 --> WP

    subgraph WP["Workflow-Planung"]
        WP1[Vorherigen Kontext laden] --> WP2[Erforderliche Phasen bestimmen]
        WP2 --> WP3[execution-plan.md generieren]
        WP3 --> WP4{Benutzerfreigabe?}
        WP4 -->|Ja| WP5[Freigegeben]
    end

    WP5 --> AD

    subgraph AD["Application Design"]
        AD1[Plan mit 5 Fragen erstellen] --> AD2[Auf Antworten warten]
        AD2 --> AD3[5 Design-Artefakte generieren]
        AD3 --> AD4{Benutzerfreigabe?}
        AD4 -->|Ja| AD5[Freigegeben]
    end

    AD5 --> UG

    subgraph UG["Einheiten-Generierung"]
        UG1[Plan mit 3 Fragen erstellen] --> UG2[Auf Antworten warten]
        UG2 --> UG3[3 Arbeitseinheiten generieren]
        UG3 --> UG4{Benutzerfreigabe?}
        UG4 -->|Ja| UG5[Freigegeben]
    end

    UG5 --> CONST([-> CONSTRUCTION])
```

---

## 3. Ablauf pro Einheit in der CONSTRUCTION-Phase

```mermaid
flowchart TD
    START([Start der Einheit]) --> FD

    subgraph FD["Functional Design"]
        FD1[Design-Fragen erstellen] --> FD2[Auf Antworten warten]
        FD2 --> FD3[Artefakte generieren]
        FD3 --> FD4{Freigabe?}
        FD4 -->|Ja| FD5[Freigegeben]
    end

    FD5 --> NFR_REQ

    subgraph NFR_REQ["NFR Requirements"]
        NR1[Technische Fragen erstellen] --> NR2[Auf Antworten warten]
        NR2 --> NR3[nfr-requirements.md + tech-stack-decisions.md generieren]
        NR3 --> NR4{Freigabe?}
        NR4 -->|Ja| NR5[Freigegeben]
    end

    NR5 --> NFR_DES

    subgraph NFR_DES["NFR Design"]
        ND1[Muster aus NFR Req ableiten] --> ND2[nfr-design-patterns.md + logical-components.md generieren]
        ND2 --> ND3{Freigabe?}
        ND3 -->|Ja| ND4[Freigegeben]
    end

    ND4 --> CG

    subgraph CG["Code Generation"]
        CG1[Detaillierten Plan mit Schritten erstellen] --> CG2{Planfreigabe?}
        CG2 -->|Ja| CG3[Codegenerierung ausfuehren]
        CG3 --> CG4[Backend + Frontend + Konfiguration]
        CG4 --> CG5{Freigabe?}
        CG5 -->|Ja| CG6[Freigegeben]
    end

    CG6 --> NEXT([-> Naechste Einheit oder Build and Test])
```

---

## 4. Vollstaendige Zeitleiste -- Fragen, Antworten und Freigaben

```mermaid
sequenceDiagram
    participant U as Benutzer
    participant AI as AI-DLC
    participant FS as Dateisystem

    Note over U,FS: 🔵 INCEPTION-PHASE

    U->>AI: "Usando AI-DLC, me auxilie a desenvolver..."
    AI->>FS: Workspace scannen -> Greenfield
    AI->>FS: aidlc-state.md erstellen

    rect rgb(200, 220, 255)
        Note over U,AI: Anforderungsanalyse
        AI->>FS: requirement-verification-questions.md erstellen (12 Fragen)
        AI->>U: Fragen praesentieren
        U->>AI: "Respondido" (12 Antworten)
        AI->>FS: requirements.md generieren
        AI->>U: Freigabe anfordern
        U->>AI: "prossiga para user stories" ✅
    end

    rect rgb(200, 220, 255)
        Note over U,AI: User Stories
        AI->>FS: story-generation-plan.md erstellen (5 Fragen)
        AI->>U: Fragen praesentieren
        U->>AI: "Respondido" (5 Antworten)
        AI->>FS: personas.md + stories.md generieren
        AI->>U: Freigabe anfordern
        U->>AI: "pode continuar" ✅
    end

    rect rgb(200, 220, 255)
        Note over U,AI: Workflow-Planung
        AI->>FS: execution-plan.md generieren
        AI->>U: Freigabe anfordern
        U->>AI: "pode continuar" ✅
    end

    rect rgb(200, 220, 255)
        Note over U,AI: Application Design
        AI->>FS: application-design-plan.md erstellen (5 Fragen)
        AI->>U: Fragen praesentieren
        U->>AI: "RESPONDIDO" (5 Antworten)
        AI->>FS: 5 Design-Artefakte generieren
        AI->>U: Freigabe anfordern
        U->>AI: "pode continuar" ✅
    end

    rect rgb(200, 220, 255)
        Note over U,AI: Einheiten-Generierung
        AI->>FS: unit-of-work-plan.md erstellen (3 Fragen)
        AI->>U: Fragen praesentieren
        U->>AI: "Respondido" (3 Antworten)
        AI->>FS: 3 Arbeitseinheiten generieren
        AI->>U: Freigabe anfordern
        U->>AI: "pode continuar" ✅
    end

    Note over U,FS: 🟢 CONSTRUCTION-PHASE

    rect rgb(200, 255, 200)
        Note over U,AI: Einheit 1 -- Lernkern
        AI->>FS: Functional Design (3 Fragen)
        U->>AI: "Respondido" -> "pode continuar" ✅
        AI->>FS: NFR Requirements (4 Fragen)
        U->>AI: "Respondido" -> "pode continuar" ✅
        AI->>FS: NFR Design (keine Fragen)
        U->>AI: "ok!" ✅
        AI->>FS: Code Gen Plan (16 Schritte)
        U->>AI: "pode prosseguir" ✅
        AI->>FS: Code Gen Ausfuehrung (Backend + Frontend)
        U->>AI: "proxima unit" ✅
    end

    rect rgb(200, 255, 200)
        Note over U,AI: Einheit 2 -- Personalisierte Uebung
        AI->>FS: Functional Design + NFR + Code Gen
        U->>AI: "proxima unit" ✅
    end

    rect rgb(200, 255, 200)
        Note over U,AI: Einheit 3 -- Fortschritt und Feinschliff
        AI->>FS: Functional Design + NFR + Code Gen
        U->>AI: "pode prosseguir para build e test" ✅
    end

    rect rgb(255, 255, 200)
        Note over U,AI: Build and Test
        AI->>FS: Build- und Testanweisungen generieren
        Note over AI: AI-DLC-Workflow abgeschlossen ✅
    end
```

---

## 5. Karte der generierten Artefakte nach Phase

```mermaid
flowchart LR
    subgraph INCEPTION_ARTIFACTS["INCEPTION-Artefakte"]
        direction TB
        A1[aidlc-state.md]
        A2[requirement-verification-questions.md]
        A3[requirements.md]
        A4[user-stories-assessment.md]
        A5[story-generation-plan.md]
        A6[personas.md]
        A7[stories.md]
        A8[execution-plan.md]
        A9[application-design-plan.md]
        A10[components.md]
        A11[component-methods.md]
        A12[services.md]
        A13[component-dependency.md]
        A14[application-design.md]
        A15[unit-of-work-plan.md]
        A16[unit-of-work.md]
        A17[unit-of-work-dependency.md]
        A18[unit-of-work-story-map.md]
    end

    subgraph CONSTRUCTION_ARTIFACTS["CONSTRUCTION-Artefakte"]
        direction TB
        B1[unit-1-functional-design-plan.md]
        B2[domain-entities.md]
        B3[business-rules.md]
        B4[business-logic-model.md]
        B5[frontend-components.md]
        B6[unit-1-nfr-requirements-plan.md]
        B7[nfr-requirements.md]
        B8[tech-stack-decisions.md]
        B9[nfr-design-patterns.md]
        B10[logical-components.md]
        B11[unit-1-code-generation-plan.md]
        B12[Code Backend - Java/Spring Boot]
        B13[Code Frontend - React]
        B14[build-instructions.md]
        B15[unit-test-instructions.md]
        B16[integration-test-instructions.md]
        B17[build-and-test-summary.md]
    end
```

---

## 6. Zusammenfassung der Benutzerentscheidungen

```mermaid
flowchart TD
    subgraph DECISIONS["Wichtige Projektentscheidungen"]
        direction TB
        D1["Auth: E-Mail/Passwort mit In-Memory-Session"]
        D2["Inhalte: Seed-Daten (kein CMS)"]
        D3["Quiz: Regelbasierte Generierung"]
        D4["Karteikarten: CRUD + SM-2 verteilte Wiederholung"]
        D5["Backend: Spring Boot + Java 21 + Maven"]
        D6["Frontend: CRA + useState/useContext"]
        D7["DB: SQLite + Spring Data JPA"]
        D8["Sprache: pt-BR + i18n-Struktur"]
        D9["Sicherheit: Extension aktiviert"]
        D10["PBT: Extension aktiviert (vollstaendig)"]
        D11["Zerlegung: 3 vertikale Einheiten nach Feature"]
        D12["Priorisierung: Wert zuerst"]
        D13["Quiz-UX: Eine Frage auf einmal mit Feedback"]
        D14["Algorithmus: SM-2 fuer verteilte Wiederholung"]
    end
```

---

## 7. Freigabeablauf (Gate Pattern)

```mermaid
stateDiagram-v2
    [*] --> WorkspaceDetection
    WorkspaceDetection --> RequirementsAnalysis: Automatisch

    RequirementsAnalysis --> RequirementsGate: Artefakte bereit
    RequirementsGate --> UserStories: "prossiga para user stories" ✅

    UserStories --> StoriesGate: Artefakte bereit
    StoriesGate --> WorkflowPlanning: "pode continuar" ✅

    WorkflowPlanning --> PlanningGate: Plan bereit
    PlanningGate --> ApplicationDesign: "pode continuar" ✅

    ApplicationDesign --> DesignGate: Artefakte bereit
    DesignGate --> UnitsGeneration: "pode continuar" ✅

    UnitsGeneration --> UnitsGate: Einheiten definiert
    UnitsGate --> Unit1_FD: "pode continuar" ✅

    Unit1_FD --> Unit1_FD_Gate: Artefakte bereit
    Unit1_FD_Gate --> Unit1_NFR_Req: "pode continuar" ✅

    Unit1_NFR_Req --> Unit1_NFR_Gate: Artefakte bereit
    Unit1_NFR_Gate --> Unit1_NFR_Design: "pode continuar" ✅

    Unit1_NFR_Design --> Unit1_NFR_D_Gate: Artefakte bereit
    Unit1_NFR_D_Gate --> Unit1_CodeGen_Plan: "ok!" ✅

    Unit1_CodeGen_Plan --> Unit1_CG_Plan_Gate: Plan bereit
    Unit1_CG_Plan_Gate --> Unit1_CodeGen_Exec: "pode prosseguir" ✅

    Unit1_CodeGen_Exec --> Unit1_CG_Gate: Code generiert
    Unit1_CG_Gate --> Unit2: "proxima unit" ✅

    Unit2 --> Unit2_Gate: Code generiert
    Unit2_Gate --> Unit3: "proxima unit" ✅

    Unit3 --> Unit3_Gate: Code generiert
    Unit3_Gate --> BuildAndTest: "pode prosseguir para build e test" ✅

    BuildAndTest --> [*]: Workflow abgeschlossen ✅
```

---

## 8. Workflow-Statistiken

| Metrik | Wert |
|--------|------|
| Gesamtzahl ausgefuehrter Phasen | 15 |
| Gesamtzahl gestellter Fragen an den Benutzer | 32 |
| Gesamtzahl angeforderter Freigaben | 12 |
| Gesamtzahl der Dokumentationsartefakte | ~35 |
| Arbeitseinheiten | 3 |
| Workflow-Phasen | 3 (Inception, Construction, Operations) |
| Aktivierte Extensions | 2 (Security Baseline, PBT Full) |
| Projekttyp | Greenfield |
| Uebersprungene Phasen | 2 (Reverse Engineering, Infrastructure Design) |

---

## Legende

| Symbol | Bedeutung |
|--------|-----------|
| 🔵 | INCEPTION-Phase (Planung) |
| 🟢 | CONSTRUCTION-Phase (Implementierung) |
| 🟡 | OPERATIONS-Phase (Platzhalter) |
| ✅ | Benutzerfreigabe |
| -> | Automatischer Uebergang |
| ⏸️ | Freigabe-Gate (wartet auf Benutzer) |
