# Diagramas do Workflow AI-DLC

Gerados a partir do `audit.md` — documentam o fluxo completo do projeto Vestibular App.

---

## 1. Visão Geral das Fases do AI-DLC

```mermaid
flowchart LR
    subgraph INCEPTION["🔵 INCEPTION"]
        direction TB
        WD[Workspace Detection]
        RA[Requirements Analysis]
        US[User Stories]
        WP[Workflow Planning]
        AD[Application Design]
        UG[Units Generation]
        WD --> RA --> US --> WP --> AD --> UG
    end

    subgraph CONSTRUCTION["🟢 CONSTRUCTION"]
        direction TB
        U1[Unit 1: Core de Estudo]
        U2[Unit 2: Prática Personalizada]
        U3[Unit 3: Progresso e Polimento]
        BT[Build and Test]
        U1 --> U2 --> U3 --> BT
    end

    subgraph OPERATIONS["🟡 OPERATIONS"]
        OP[Placeholder]
    end

    INCEPTION --> CONSTRUCTION --> OPERATIONS
```

---

## 2. Fluxo Detalhado da Fase INCEPTION

```mermaid
flowchart TD
    START([Início: Pedido do Usuário]) --> WD

    subgraph WD["Workspace Detection"]
        WD1[Scan workspace] --> WD2{Código existente?}
        WD2 -->|Não| WD3[Greenfield]
        WD2 -->|Sim| WD4[Brownfield → Reverse Engineering]
    end

    WD3 --> RA

    subgraph RA["Requirements Analysis"]
        RA1[Criar perguntas de verificação] --> RA2[12 perguntas geradas]
        RA2 --> RA3[Aguardar respostas do usuário]
        RA3 --> RA4[Analisar contradições]
        RA4 --> RA5[Gerar requirements.md]
        RA5 --> RA6{Aprovação do usuário?}
        RA6 -->|Sim| RA7[Aprovado]
    end

    RA7 --> US

    subgraph US["User Stories"]
        US1[Avaliar necessidade de stories] --> US2[Criar plano com 5 perguntas]
        US2 --> US3[Aguardar respostas]
        US3 --> US4[Analisar ambiguidades]
        US4 --> US5[Gerar personas.md + stories.md]
        US5 --> US6{Aprovação do usuário?}
        US6 -->|Sim| US7[Aprovado]
    end

    US7 --> WP

    subgraph WP["Workflow Planning"]
        WP1[Carregar contexto anterior] --> WP2[Determinar fases necessárias]
        WP2 --> WP3[Gerar execution-plan.md]
        WP3 --> WP4{Aprovação do usuário?}
        WP4 -->|Sim| WP5[Aprovado]
    end

    WP5 --> AD

    subgraph AD["Application Design"]
        AD1[Criar plano com 5 perguntas] --> AD2[Aguardar respostas]
        AD2 --> AD3[Gerar 5 artefatos de design]
        AD3 --> AD4{Aprovação do usuário?}
        AD4 -->|Sim| AD5[Aprovado]
    end

    AD5 --> UG

    subgraph UG["Units Generation"]
        UG1[Criar plano com 3 perguntas] --> UG2[Aguardar respostas]
        UG2 --> UG3[Gerar 3 unidades de trabalho]
        UG3 --> UG4{Aprovação do usuário?}
        UG4 -->|Sim| UG5[Aprovado]
    end

    UG5 --> CONST([→ CONSTRUCTION])
```

---

## 3. Fluxo por Unidade na Fase CONSTRUCTION

```mermaid
flowchart TD
    START([Início da Unidade]) --> FD

    subgraph FD["Functional Design"]
        FD1[Criar perguntas de design] --> FD2[Aguardar respostas]
        FD2 --> FD3[Gerar artefatos]
        FD3 --> FD4{Aprovação?}
        FD4 -->|Sim| FD5[Aprovado]
    end

    FD5 --> NFR_REQ

    subgraph NFR_REQ["NFR Requirements"]
        NR1[Criar perguntas técnicas] --> NR2[Aguardar respostas]
        NR2 --> NR3[Gerar nfr-requirements.md + tech-stack-decisions.md]
        NR3 --> NR4{Aprovação?}
        NR4 -->|Sim| NR5[Aprovado]
    end

    NR5 --> NFR_DES

    subgraph NFR_DES["NFR Design"]
        ND1[Derivar padrões de NFR Req] --> ND2[Gerar nfr-design-patterns.md + logical-components.md]
        ND2 --> ND3{Aprovação?}
        ND3 -->|Sim| ND4[Aprovado]
    end

    ND4 --> CG

    subgraph CG["Code Generation"]
        CG1[Criar plano detalhado com steps] --> CG2{Aprovação do plano?}
        CG2 -->|Sim| CG3[Executar geração de código]
        CG3 --> CG4[Backend + Frontend + Config]
        CG4 --> CG5{Aprovação?}
        CG5 -->|Sim| CG6[Aprovado]
    end

    CG6 --> NEXT([→ Próxima Unidade ou Build and Test])
```

---

## 4. Linha do Tempo Completa — Perguntas, Respostas e Aprovações

```mermaid
sequenceDiagram
    participant U as Usuário
    participant AI as AI-DLC
    participant FS as Sistema de Arquivos

    Note over U,FS: 🔵 INCEPTION PHASE

    U->>AI: "Usando AI-DLC, me auxilie a desenvolver..."
    AI->>FS: Scan workspace → Greenfield
    AI->>FS: Criar aidlc-state.md

    rect rgb(200, 220, 255)
        Note over U,AI: Requirements Analysis
        AI->>FS: Criar requirement-verification-questions.md (12 perguntas)
        AI->>U: Apresentar perguntas
        U->>AI: "Respondido" (12 respostas)
        AI->>FS: Gerar requirements.md
        AI->>U: Solicitar aprovação
        U->>AI: "prossiga para user stories" ✅
    end

    rect rgb(200, 220, 255)
        Note over U,AI: User Stories
        AI->>FS: Criar story-generation-plan.md (5 perguntas)
        AI->>U: Apresentar perguntas
        U->>AI: "Respondido" (5 respostas)
        AI->>FS: Gerar personas.md + stories.md
        AI->>U: Solicitar aprovação
        U->>AI: "pode continuar" ✅
    end

    rect rgb(200, 220, 255)
        Note over U,AI: Workflow Planning
        AI->>FS: Gerar execution-plan.md
        AI->>U: Solicitar aprovação
        U->>AI: "pode continuar" ✅
    end

    rect rgb(200, 220, 255)
        Note over U,AI: Application Design
        AI->>FS: Criar application-design-plan.md (5 perguntas)
        AI->>U: Apresentar perguntas
        U->>AI: "RESPONDIDO" (5 respostas)
        AI->>FS: Gerar 5 artefatos de design
        AI->>U: Solicitar aprovação
        U->>AI: "pode continuar" ✅
    end

    rect rgb(200, 220, 255)
        Note over U,AI: Units Generation
        AI->>FS: Criar unit-of-work-plan.md (3 perguntas)
        AI->>U: Apresentar perguntas
        U->>AI: "Respondido" (3 respostas)
        AI->>FS: Gerar 3 unidades de trabalho
        AI->>U: Solicitar aprovação
        U->>AI: "pode continuar" ✅
    end

    Note over U,FS: 🟢 CONSTRUCTION PHASE

    rect rgb(200, 255, 200)
        Note over U,AI: Unit 1 — Core de Estudo
        AI->>FS: Functional Design (3 perguntas)
        U->>AI: "Respondido" → "pode continuar" ✅
        AI->>FS: NFR Requirements (4 perguntas)
        U->>AI: "Respondido" → "pode continuar" ✅
        AI->>FS: NFR Design (sem perguntas)
        U->>AI: "ok!" ✅
        AI->>FS: Code Gen Plan (16 steps)
        U->>AI: "pode prosseguir" ✅
        AI->>FS: Code Gen Execution (backend + frontend)
        U->>AI: "proxima unit" ✅
    end

    rect rgb(200, 255, 200)
        Note over U,AI: Unit 2 — Prática Personalizada
        AI->>FS: Functional Design + NFR + Code Gen
        U->>AI: "proxima unit" ✅
    end

    rect rgb(200, 255, 200)
        Note over U,AI: Unit 3 — Progresso e Polimento
        AI->>FS: Functional Design + NFR + Code Gen
        U->>AI: "pode prosseguir para build e test" ✅
    end

    rect rgb(255, 255, 200)
        Note over U,AI: Build and Test
        AI->>FS: Gerar instruções de build e teste
        Note over AI: Workflow AI-DLC Completo ✅
    end
```

---

## 5. Mapa de Artefatos Gerados por Estágio

```mermaid
flowchart LR
    subgraph INCEPTION_ARTIFACTS["Artefatos INCEPTION"]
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

    subgraph CONSTRUCTION_ARTIFACTS["Artefatos CONSTRUCTION"]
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
        B12[Código Backend - Java/Spring Boot]
        B13[Código Frontend - React]
        B14[build-instructions.md]
        B15[unit-test-instructions.md]
        B16[integration-test-instructions.md]
        B17[build-and-test-summary.md]
    end
```

---

## 6. Resumo de Decisões do Usuário

```mermaid
flowchart TD
    subgraph DECISIONS["Decisões-Chave do Projeto"]
        direction TB
        D1["Auth: Email/Senha com sessão in-memory"]
        D2["Conteúdo: Seed data (não CMS)"]
        D3["Quiz: Rule-based generation"]
        D4["Flashcards: CRUD + SM-2 spaced repetition"]
        D5["Backend: Spring Boot + Java 21 + Maven"]
        D6["Frontend: CRA + useState/useContext"]
        D7["DB: SQLite + Spring Data JPA"]
        D8["Idioma: pt-BR + estrutura i18n"]
        D9["Segurança: Extension habilitada"]
        D10["PBT: Extension habilitada (full)"]
        D11["Decomposição: 3 unidades verticais por feature"]
        D12["Priorização: Valor primeiro"]
        D13["Quiz UX: Uma pergunta por vez com feedback"]
        D14["Algoritmo: SM-2 para repetição espaçada"]
    end
```

---

## 7. Fluxo de Aprovações (Gate Pattern)

```mermaid
stateDiagram-v2
    [*] --> WorkspaceDetection
    WorkspaceDetection --> RequirementsAnalysis: Auto

    RequirementsAnalysis --> RequirementsGate: Artefatos prontos
    RequirementsGate --> UserStories: "prossiga para user stories" ✅

    UserStories --> StoriesGate: Artefatos prontos
    StoriesGate --> WorkflowPlanning: "pode continuar" ✅

    WorkflowPlanning --> PlanningGate: Plano pronto
    PlanningGate --> ApplicationDesign: "pode continuar" ✅

    ApplicationDesign --> DesignGate: Artefatos prontos
    DesignGate --> UnitsGeneration: "pode continuar" ✅

    UnitsGeneration --> UnitsGate: Unidades definidas
    UnitsGate --> Unit1_FD: "pode continuar" ✅

    Unit1_FD --> Unit1_FD_Gate: Artefatos prontos
    Unit1_FD_Gate --> Unit1_NFR_Req: "pode continuar" ✅

    Unit1_NFR_Req --> Unit1_NFR_Gate: Artefatos prontos
    Unit1_NFR_Gate --> Unit1_NFR_Design: "pode continuar" ✅

    Unit1_NFR_Design --> Unit1_NFR_D_Gate: Artefatos prontos
    Unit1_NFR_D_Gate --> Unit1_CodeGen_Plan: "ok!" ✅

    Unit1_CodeGen_Plan --> Unit1_CG_Plan_Gate: Plano pronto
    Unit1_CG_Plan_Gate --> Unit1_CodeGen_Exec: "pode prosseguir" ✅

    Unit1_CodeGen_Exec --> Unit1_CG_Gate: Código gerado
    Unit1_CG_Gate --> Unit2: "proxima unit" ✅

    Unit2 --> Unit2_Gate: Código gerado
    Unit2_Gate --> Unit3: "proxima unit" ✅

    Unit3 --> Unit3_Gate: Código gerado
    Unit3_Gate --> BuildAndTest: "pode prosseguir para build e test" ✅

    BuildAndTest --> [*]: Workflow Completo ✅
```

---

## 8. Estatísticas do Workflow

| Métrica | Valor |
|---------|-------|
| Total de estágios executados | 15 |
| Total de perguntas feitas ao usuário | 32 |
| Total de aprovações solicitadas | 12 |
| Total de artefatos de documentação | ~35 |
| Unidades de trabalho | 3 |
| Fases do workflow | 3 (Inception, Construction, Operations) |
| Extensions habilitadas | 2 (Security Baseline, PBT Full) |
| Tipo de projeto | Greenfield |
| Estágios pulados | 2 (Reverse Engineering, Infrastructure Design) |

---

## Legenda

| Símbolo | Significado |
|---------|-------------|
| 🔵 | Fase INCEPTION (planejamento) |
| 🟢 | Fase CONSTRUCTION (implementação) |
| 🟡 | Fase OPERATIONS (placeholder) |
| ✅ | Aprovação do usuário |
| → | Transição automática |
| ⏸️ | Gate de aprovação (aguarda usuário) |
