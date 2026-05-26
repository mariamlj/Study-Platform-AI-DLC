# Requirements Document — Plataforma de Estudo para Vestibular

## Intent Analysis

| Aspecto | Avaliação |
|---------|-----------|
| **User Request** | Desenvolver a aplicação mapeada no documento de vision (plataforma web de estudo para vestibular) |
| **Request Type** | New Project (greenfield) |
| **Scope Estimate** | System-wide — múltiplos componentes (frontend, backend, banco de dados) |
| **Complexity Estimate** | Moderate — múltiplas funcionalidades, mas stack bem definida e escopo MVP claro |
| **Request Clarity** | Clear — vision document detalhado com critérios de sucesso |

---

## Functional Requirements

### FR-01: Autenticação de Usuário
- Cadastro com email e senha (formulário próprio)
- Login/logout com sessão persistente
- Recuperação de senha (email)
- Perfil do usuário com dados básicos (nome, email)

### FR-02: Catálogo de Conteúdo Curado
- Conteúdo pré-carregado no banco via seed de dados
- Organizado pelas 4 áreas do ENEM: Linguagens, Matemática, Ciências Humanas, Ciências da Natureza
- Cada material possui: título, descrição, conteúdo (texto/markdown), disciplina, data de criação
- Listagem e busca por disciplina
- Visualização individual do material

### FR-03: Quizzes da Plataforma
- Banco de questões pré-carregado via seed
- Questões organizadas por disciplina (4 áreas ENEM)
- Cada questão possui: enunciado, alternativas (A-E), resposta correta, explicação do gabarito
- Execução de quiz com feedback imediato (acerto/erro + explicação)
- Registro de resultado (pontuação, data, questões acertadas/erradas)

### FR-04: Geração de Quizzes por Upload (Baseada em Regras)
- Estudante faz upload de material em texto (txt, pdf simples)
- Sistema gera questões automaticamente usando regras:
  - Preenchimento de lacunas (cloze)
  - Verdadeiro/Falso extraído de sentenças do texto
- Questões geradas ficam associadas ao material do estudante
- Estudante pode executar quiz gerado com feedback imediato

### FR-05: Flashcards com Repetição Espaçada
- CRUD completo: criar, editar, deletar flashcards
- Cada flashcard possui: frente (pergunta), verso (resposta), disciplina
- Visualização frente/verso (flip)
- Sistema de repetição espaçada (spaced repetition):
  - Algoritmo baseado em dificuldade (fácil/médio/difícil)
  - Cálculo de próxima revisão baseado na resposta do estudante
  - Fila de revisão diária com cards pendentes

### FR-06: Painel de Progresso
- Contadores básicos semanais:
  - Quantidade de quizzes completados
  - Taxa de acerto geral
  - Quantidade de materiais acessados
  - Quantidade de flashcards revisados
- Dados calculados por semana (últimos 7 dias)
- Exibido no perfil do usuário

### FR-07: Navegação e Estrutura
- Página principal com conteúdo organizado por disciplina
- Menu lateral com acesso a: Conteúdo, Quizzes, Flashcards, Meus Materiais, Perfil/Progresso
- Interface responsiva (funciona em desktop e mobile)

---

## Non-Functional Requirements

### NFR-01: Performance
- Tempo de carregamento da página principal: < 3 segundos
- Resposta de API para operações CRUD: < 500ms
- Suporte a pelo menos 100 usuários simultâneos (local/dev)

### NFR-02: Usabilidade
- Interface em português brasileiro (pt-BR)
- Estrutura preparada para i18n (internacionalização futura)
- Design limpo e intuitivo para público jovem (17-20 anos)
- Acessibilidade básica (contraste, navegação por teclado, alt text)

### NFR-03: Segurança
- Senhas hasheadas com algoritmo adaptativo (bcrypt/argon2)
- Proteção contra brute-force no login
- Validação de input em todos os endpoints
- Queries parametrizadas (prevenção SQL injection)
- Headers de segurança HTTP (CSP, HSTS, X-Content-Type-Options, etc.)
- Sessões com cookies Secure/HttpOnly/SameSite
- CORS restritivo
- Tratamento de erros sem exposição de detalhes internos

### NFR-04: Manutenibilidade
- Código organizado em camadas (Controller → Service → Repository)
- Separação clara frontend/backend
- Documentação de API (endpoints, payloads)
- Código comentado em pontos complexos

### NFR-05: Testabilidade
- Testes unitários para lógica de negócio
- Property-based testing (jqwik para Java, fast-check para JS)
- Testes de integração para endpoints críticos
- Cobertura mínima: 70% em lógica de negócio

### NFR-06: Portabilidade
- Execução local sem dependências externas de cloud
- SQLite como banco (arquivo local)
- Instruções claras de setup (README)

---

## Technical Stack

| Componente | Tecnologia |
|-----------|-----------|
| Frontend | React (Create React App) + JavaScript |
| Backend | Java + Spring Boot |
| Banco de Dados | SQLite |
| Build Frontend | npm/yarn |
| Build Backend | Maven ou Gradle |
| Testes Backend | JUnit 5 + jqwik (PBT) |
| Testes Frontend | Jest + React Testing Library + fast-check (PBT) |
| Internacionalização | Estrutura i18n preparada (react-i18next) |
| Execução | Local (sem deploy cloud) |

---

## Constraints

- Prazo: 1 semana para MVP funcional
- Sem dependências de serviços externos (sem APIs pagas, sem cloud)
- Geração de quiz por regras simples (sem LLM/IA externa)
- Conteúdo inicial via seed (sem painel admin na v1)
- Apenas 4 áreas do ENEM na v1

---

## Extension Configuration

| Extension | Enabled | Decided At |
|---|---|---|
| Security Baseline | Yes | Requirements Analysis |
| Property-Based Testing | Yes (Full) | Requirements Analysis |

---

## Out of Scope (v1)

- Deploy em cloud
- Painel administrativo
- Login social (Google/Facebook)
- Integração com LLM/IA
- Gamificação (badges, rankings)
- Chat/fórum entre estudantes
- App mobile nativo
- Gráficos de evolução temporal (apenas contadores na v1)
