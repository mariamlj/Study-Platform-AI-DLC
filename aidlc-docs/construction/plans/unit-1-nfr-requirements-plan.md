# NFR Requirements Plan — Unit 1: Core de Estudo

## Context
NFRs de alto nível já definidos em requirements.md (NFR-01 a NFR-06). Este stage detalha decisões técnicas específicas para implementação.

---

## Clarifying Questions

Por favor, responda as perguntas abaixo preenchendo a letra da opção escolhida após a tag [Answer]:

### Question 1
Sobre a versão do Java para o backend Spring Boot:

A) Java 17 (LTS, amplamente suportado, mínimo para Spring Boot 3.x)

B) Java 21 (LTS mais recente, virtual threads, pattern matching)

X) Other (please describe after [Answer]: tag below)

[Answer]: B

### Question 2
Sobre o build tool do backend:

A) Maven (XML, mais comum, vasta documentação)

B) Gradle (Groovy/Kotlin DSL, mais conciso, builds mais rápidos)

X) Other (please describe after [Answer]: tag below)

[Answer]: A

### Question 3
Sobre o acesso a dados com SQLite no Spring Boot:

A) Spring Data JPA + Hibernate (ORM completo, entities anotadas, queries derivadas)

B) Spring JDBC Template (SQL direto, mais controle, menos abstração)

C) JOOQ (type-safe SQL, geração de código a partir do schema)

X) Other (please describe after [Answer]: tag below)

[Answer]: A

### Question 4
Sobre logging no backend:

A) SLF4J + Logback (padrão Spring Boot, configuração XML)

B) SLF4J + Log4j2 (mais features, async logging)

X) Other (please describe after [Answer]: tag below)

[Answer]: A

---

## Execution Plan

### Phase 1: NFR Assessment
- [x] Detalhar requisitos de performance para Unit 1
- [x] Detalhar requisitos de segurança para Unit 1
- [x] Detalhar requisitos de testabilidade (PBT-09 framework selection)
- [x] Documentar em nfr-requirements.md

### Phase 2: Tech Stack Decisions
- [x] Definir versões específicas de todas as dependências
- [x] Definir configurações de segurança (headers, CORS, session)
- [x] Definir frameworks de teste (JUnit 5, jqwik, Jest, fast-check)
- [x] Documentar em tech-stack-decisions.md
