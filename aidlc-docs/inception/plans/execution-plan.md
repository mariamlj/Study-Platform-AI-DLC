# Execution Plan — Plataforma de Estudo para Vestibular

## Detailed Analysis Summary

### Change Impact Assessment
- **User-facing changes**: Yes — toda a aplicação é nova e user-facing
- **Structural changes**: Yes — definição de arquitetura completa (frontend + backend + banco)
- **Data model changes**: Yes — modelos de dados novos (usuários, conteúdo, quizzes, flashcards, progresso)
- **API changes**: Yes — API REST completa a ser definida
- **NFR impact**: Yes — segurança (Security Baseline), performance, testabilidade (PBT)

### Risk Assessment
- **Risk Level**: Medium — projeto greenfield com stack bem definida, mas múltiplas funcionalidades
- **Rollback Complexity**: Easy — greenfield, sem impacto em sistemas existentes
- **Testing Complexity**: Moderate — PBT full enforcement + Security Baseline requerem cobertura abrangente

---

## Workflow Visualization

```mermaid
flowchart TD
    Start(["User Request"])
    
    subgraph INCEPTION["INCEPTION PHASE"]
        WD["Workspace Detection<br/>COMPLETED"]
        RA["Requirements Analysis<br/>COMPLETED"]
        US["User Stories<br/>COMPLETED"]
        WP["Workflow Planning<br/>COMPLETED"]
        AD["Application Design<br/>EXECUTE"]
        UG["Units Generation<br/>EXECUTE"]
    end
    
    subgraph CONSTRUCTION["CONSTRUCTION PHASE"]
        FD["Functional Design<br/>EXECUTE (per-unit)"]
        NFRA["NFR Requirements<br/>EXECUTE (per-unit)"]
        NFRD["NFR Design<br/>EXECUTE (per-unit)"]
        CG["Code Generation<br/>EXECUTE (per-unit)"]
        BT["Build and Test<br/>EXECUTE"]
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
    CG -.->|Next Unit| FD
    CG --> BT
    BT --> End(["Complete"])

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

### Text Alternative
```
INCEPTION PHASE:
  1. Workspace Detection ........... COMPLETED
  2. Requirements Analysis ......... COMPLETED
  3. User Stories .................. COMPLETED
  4. Workflow Planning ............. COMPLETED
  5. Application Design ........... EXECUTE
  6. Units Generation ............. EXECUTE

CONSTRUCTION PHASE (per-unit loop):
  7. Functional Design ............ EXECUTE
  8. NFR Requirements ............. EXECUTE
  9. NFR Design ................... EXECUTE
  10. Infrastructure Design ....... SKIP
  11. Code Generation ............. EXECUTE
  12. Build and Test .............. EXECUTE
```

---

## Phases to Execute

### INCEPTION PHASE
- [x] Workspace Detection (COMPLETED)
- [x] Requirements Analysis (COMPLETED)
- [x] User Stories (COMPLETED)
- [x] Workflow Planning (COMPLETED)
- [ ] Application Design - EXECUTE
  - **Rationale**: Projeto novo com múltiplos componentes (frontend, backend, banco). Necessário definir componentes, métodos, serviços e dependências antes de gerar código.
- [ ] Units Generation - EXECUTE
  - **Rationale**: Sistema com 7 funcionalidades distintas que se beneficiam de decomposição em unidades de trabalho para implementação organizada.

### CONSTRUCTION PHASE
- [ ] Functional Design - EXECUTE (per-unit)
  - **Rationale**: Novos modelos de dados, regras de negócio (repetição espaçada, geração de quiz por regras), lógica de cálculo de progresso. PBT-01 exige identificação de propriedades testáveis.
- [ ] NFR Requirements - EXECUTE (per-unit)
  - **Rationale**: Security Baseline (15 regras) + PBT (10 regras) + definição de tech stack detalhada (Spring Boot config, CRA setup, SQLite config). PBT-09 exige seleção de framework.
- [ ] NFR Design - EXECUTE (per-unit)
  - **Rationale**: Padrões de segurança (SECURITY-04 headers, SECURITY-05 validação, SECURITY-08 auth, SECURITY-12 credenciais) precisam ser incorporados no design.
- [ ] Infrastructure Design - SKIP
  - **Rationale**: Execução local sem cloud. Sem serviços de infraestrutura a mapear. SQLite é arquivo local.
- [ ] Code Generation - EXECUTE (per-unit, ALWAYS)
  - **Rationale**: Implementação completa do sistema.
- [ ] Build and Test - EXECUTE (ALWAYS)
  - **Rationale**: Instruções de build, testes unitários, PBT, integração.

### OPERATIONS PHASE
- [ ] Operations - PLACEHOLDER
  - **Rationale**: Sem deploy na v1. Placeholder para futuro.

---

## Estimated Timeline
- **Total Stages to Execute**: 9 (5 INCEPTION completed + 4 CONSTRUCTION stages per unit + Build and Test)
- **Estimated Units**: 3-4 unidades de trabalho (a definir em Units Generation)
- **Estimated Duration**: Compatível com prazo de 1 semana para MVP

## Success Criteria
- **Primary Goal**: Plataforma funcional rodando localmente com todas as 7 funcionalidades do MVP
- **Key Deliverables**: Frontend React + Backend Spring Boot + SQLite + Seed data + Testes
- **Quality Gates**: Security Baseline compliance + PBT compliance + 70% cobertura em lógica de negócio
