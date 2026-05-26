# Application Design Plan — Plataforma de Estudo para Vestibular

## Objective
Definir componentes de alto nível, interfaces, serviços e dependências da aplicação.

---

## Clarifying Questions

Por favor, responda as perguntas abaixo preenchendo a letra da opção escolhida após a tag [Answer]:

### Question 1
Sobre a organização do backend Spring Boot, qual padrão de pacotes?

A) Por camada (controller/, service/, repository/, model/) — padrão clássico

B) Por feature/domínio (auth/, content/, quiz/, flashcard/, progress/) — cada feature tem suas camadas internas

C) Híbrido — camadas no topo, mas subpacotes por domínio dentro de service/ e repository/

X) Other (please describe after [Answer]: tag below)

[Answer]: A

### Question 2
Sobre a comunicação frontend-backend, qual padrão de API?

A) REST puro com endpoints por recurso (GET /api/quizzes, POST /api/flashcards, etc.)

B) REST com agrupamento por domínio (/api/auth/*, /api/content/*, /api/quiz/*, etc.)

C) GraphQL (query flexível, um único endpoint)

X) Other (please describe after [Answer]: tag below)

[Answer]: A

### Question 3
Sobre o gerenciamento de estado no frontend React, qual abordagem?

A) useState/useContext nativos do React (sem biblioteca externa)

B) Redux (store global centralizado)

C) Zustand (leve, simples, sem boilerplate)

D) React Query/TanStack Query (foco em server state + cache)

X) Other (please describe after [Answer]: tag below)

[Answer]: A

### Question 4
Sobre a estrutura de componentes React, qual organização?

A) Por tipo (components/, pages/, hooks/, services/, utils/)

B) Por feature (auth/, content/, quiz/, flashcard/, progress/ — cada um com seus componentes)

C) Atomic Design (atoms/, molecules/, organisms/, templates/, pages/)

X) Other (please describe after [Answer]: tag below)

[Answer]: A

### Question 5
Sobre o algoritmo de repetição espaçada para flashcards, qual base?

A) SM-2 simplificado (algoritmo do Anki — intervalos baseados em qualidade da resposta 0-5)

B) Leitner System (caixas 1-5, acertou sobe de caixa, errou volta para caixa 1)

C) Intervalo fixo progressivo (1 dia → 3 dias → 7 dias → 14 dias → 30 dias)

X) Other (please describe after [Answer]: tag below)

[Answer]: A

---

## Execution Plan

### Phase 1: Component Identification
- [x] Identificar componentes backend (controllers, services, repositories)
- [x] Identificar componentes frontend (pages, components, hooks)
- [x] Definir responsabilidades de cada componente
- [x] Documentar em components.md

### Phase 2: Component Methods
- [x] Definir métodos/endpoints de cada controller
- [x] Definir interfaces de cada service
- [x] Definir queries de cada repository
- [x] Definir hooks e funções utilitárias do frontend
- [x] Documentar em component-methods.md

### Phase 3: Service Layer
- [x] Definir serviços de orquestração
- [x] Mapear fluxos de dados entre serviços
- [x] Definir contratos de comunicação (DTOs)
- [x] Documentar em services.md

### Phase 4: Dependencies
- [x] Mapear dependências entre componentes backend
- [x] Mapear dependências entre componentes frontend
- [x] Mapear comunicação frontend ↔ backend (API contracts)
- [x] Documentar em component-dependency.md

### Phase 5: Consolidation
- [x] Criar application-design.md consolidando todos os artefatos
- [x] Validar completude e consistência
