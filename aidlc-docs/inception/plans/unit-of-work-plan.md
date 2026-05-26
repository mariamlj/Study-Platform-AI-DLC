# Unit of Work Plan — Plataforma de Estudo para Vestibular

## Objective
Decompor o sistema em unidades de trabalho gerenciáveis para implementação sequencial na CONSTRUCTION phase.

---

## Clarifying Questions

Por favor, responda as perguntas abaixo preenchendo a letra da opção escolhida após a tag [Answer]:

### Question 1
Sobre a estratégia de decomposição em unidades de trabalho, qual abordagem?

A) Por camada técnica — Unit 1: Backend completo, Unit 2: Frontend completo (implementa todo o backend primeiro, depois todo o frontend)

B) Por feature vertical (full-stack) — cada unit implementa uma feature completa de ponta a ponta (backend + frontend + testes de uma feature por vez)

C) Por prioridade — Unit 1: todas as features P1 (auth + conteúdo + quiz + navegação), Unit 2: features P2 (upload + flashcards + progresso)

X) Other (please describe after [Answer]: tag below)

[Answer]: B

### Question 2
Sobre a ordem de implementação das features, qual sequência faz mais sentido?

A) Infraestrutura primeiro: Auth → Navegação → Conteúdo → Quiz → Flashcards → Upload → Progresso

B) Valor primeiro: Conteúdo → Quiz → Auth → Flashcards → Upload → Navegação → Progresso

C) Dependência técnica: Auth → Conteúdo → Quiz → Upload (depende de quiz) → Flashcards → Progresso (depende de dados) → Navegação

X) Other (please describe after [Answer]: tag below)

[Answer]: B

### Question 3
Quantas unidades de trabalho você prefere para este MVP?

A) 2 unidades (agrupamento maior — menos overhead de coordenação)

B) 3 unidades (equilíbrio entre granularidade e overhead)

C) 4+ unidades (máxima granularidade — cada feature é uma unit)

X) Other (please describe after [Answer]: tag below)

[Answer]: 3

---

## Execution Plan

### Phase 1: Unit Definition
- [x] Definir unidades de trabalho com base nas respostas
- [x] Atribuir componentes (controllers, services, repositories, pages) a cada unit
- [x] Definir escopo e responsabilidades de cada unit
- [x] Documentar em unit-of-work.md

### Phase 2: Dependency Mapping
- [x] Mapear dependências entre units (qual deve ser implementada primeiro)
- [x] Identificar componentes compartilhados entre units
- [x] Definir sequência de implementação
- [x] Documentar em unit-of-work-dependency.md

### Phase 3: Story Mapping
- [x] Mapear user stories (US-01 a US-08) para units
- [x] Verificar cobertura completa (todas as stories atribuídas)
- [x] Validar que cada unit entrega valor independente
- [x] Documentar em unit-of-work-story-map.md
