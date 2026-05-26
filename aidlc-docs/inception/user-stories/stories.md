# User Stories — Plataforma de Estudo para Vestibular

## Legenda de Priorização

Priorização por combinação de **valor para o usuário** + **dependência técnica**:

| Prioridade | Significado |
|-----------|-------------|
| P1 | Essencial — bloqueia outras funcionalidades ou é o core da proposta de valor |
| P2 | Importante — alto valor para o usuário, depende de P1 |
| P3 | Desejável — complementa a experiência, pode ser implementado por último |

---

## Epic 1: Autenticação (P1 — Dependência técnica: base para tudo)

### US-01: Cadastro de Conta
**Como** estudante,
**Eu quero** criar uma conta com email e senha,
**Para que** eu tenha um perfil pessoal e meus dados sejam salvos.

**Critérios de Aceitação:**
- Dado que estou na página de cadastro, Quando preencho email válido e senha (min 8 caracteres) e clico em "Cadastrar", Então minha conta é criada e sou redirecionado à página principal
- Dado que informo um email já cadastrado, Quando clico em "Cadastrar", Então vejo mensagem de erro informando que o email já está em uso
- Dado que informo senha com menos de 8 caracteres, Quando clico em "Cadastrar", Então vejo mensagem de validação sobre o tamanho mínimo

### US-02: Login e Logout
**Como** estudante,
**Eu quero** fazer login com meu email e senha e poder sair da plataforma,
**Para que** eu acesse meus dados de forma segura.

**Critérios de Aceitação:**
- Dado que tenho uma conta, Quando informo email e senha corretos e clico em "Entrar", Então sou autenticado e redirecionado à página principal
- Dado que informo credenciais inválidas, Quando clico em "Entrar", Então vejo mensagem de erro genérica (sem revelar qual campo está errado)
- Dado que estou logado, Quando clico em "Sair", Então minha sessão é encerrada e sou redirecionado à página de login

---

## Epic 2: Catálogo de Conteúdo (P1 — Core da proposta de valor)

### US-03: Navegar e Acessar Conteúdo por Disciplina
**Como** estudante,
**Eu quero** ver materiais de estudo organizados pelas 4 áreas do ENEM e acessar o conteúdo completo,
**Para que** eu encontre rapidamente o que preciso estudar sem perder tempo buscando no Google.

**Critérios de Aceitação:**
- Dado que estou na página principal, Quando visualizo o catálogo, Então vejo os materiais organizados por Linguagens, Matemática, Ciências Humanas e Ciências da Natureza
- Dado que seleciono uma disciplina, Quando clico em um material, Então vejo o conteúdo completo (título, texto, data)
- Dado que acesso um material, Quando a página carrega, Então o acesso é registrado para meu painel de progresso

---

## Epic 3: Quizzes da Plataforma (P1 — Core da proposta de valor)

### US-04: Realizar Quiz com Feedback Imediato
**Como** estudante,
**Eu quero** fazer quizzes organizados por disciplina e receber feedback imediato sobre cada questão,
**Para que** eu saiba se estou acertando e entenda meus erros.

**Critérios de Aceitação:**
- Dado que estou na seção de quizzes, Quando seleciono uma disciplina, Então vejo a lista de quizzes disponíveis
- Dado que inicio um quiz, Quando respondo uma questão e confirmo, Então vejo imediatamente se acertei ou errei com a explicação do gabarito
- Dado que completo todas as questões, Quando finalizo o quiz, Então vejo meu resultado (acertos/total, percentual) e o resultado é salvo no meu histórico

---

## Epic 4: Geração de Quizzes por Upload (P2 — Alto valor, depende de infra base)

### US-05: Gerar Quiz a partir de Material Próprio
**Como** estudante,
**Eu quero** fazer upload de um texto (resumo, anotação) e ter questões geradas automaticamente,
**Para que** eu pratique com base no meu próprio material de estudo sem esforço manual.

**Critérios de Aceitação:**
- Dado que estou na seção "Meus Materiais", Quando faço upload de um arquivo de texto, Então o sistema processa o conteúdo e gera questões (verdadeiro/falso e preencher lacunas)
- Dado que questões foram geradas, Quando acesso o quiz gerado, Então posso respondê-las com feedback imediato (mesma experiência dos quizzes da plataforma)
- Dado que o texto é muito curto (menos de 50 palavras), Quando faço upload, Então vejo mensagem informando que o texto é insuficiente para gerar questões

---

## Epic 5: Flashcards com Repetição Espaçada (P2 — Alto valor, independente)

### US-06: Criar e Revisar Flashcards com Repetição Espaçada
**Como** estudante,
**Eu quero** criar flashcards (frente/verso) e revisá-los com um sistema que prioriza os cards que estou errando mais,
**Para que** eu memorize conteúdo de forma eficiente usando técnicas comprovadas de aprendizagem.

**Critérios de Aceitação:**
- Dado que estou na seção de flashcards, Quando crio um novo card (frente, verso, disciplina), Então ele é salvo e aparece na minha coleção
- Dado que tenho cards pendentes de revisão, Quando inicio uma sessão de revisão, Então o sistema me mostra os cards na ordem definida pelo algoritmo de repetição espaçada
- Dado que reviso um card, Quando classifico minha resposta (fácil/médio/difícil), Então o sistema calcula a próxima data de revisão baseado na dificuldade

---

## Epic 6: Painel de Progresso (P2 — Depende de dados de quizzes e conteúdo)

### US-07: Visualizar Progresso Semanal
**Como** estudante,
**Eu quero** ver um resumo do meu desempenho na última semana,
**Para que** eu saiba se estou mantendo uma rotina de estudo consistente e evoluindo.

**Critérios de Aceitação:**
- Dado que estou no meu perfil, Quando acesso a seção de progresso, Então vejo: quizzes completados na semana, taxa de acerto geral, materiais acessados e flashcards revisados
- Dado que não fiz nenhuma atividade na semana, Quando acesso o progresso, Então vejo os contadores zerados (sem erro ou tela vazia)
- Dado que completei atividades, Quando os dados são exibidos, Então refletem apenas os últimos 7 dias

---

## Epic 7: Navegação e Estrutura (P1 — Dependência técnica: shell da aplicação)

### US-08: Navegar pela Plataforma com Menu Lateral
**Como** estudante,
**Eu quero** acessar todas as seções da plataforma (Conteúdo, Quizzes, Flashcards, Meus Materiais, Perfil) através de um menu lateral,
**Para que** eu navegue de forma rápida e intuitiva sem me perder.

**Critérios de Aceitação:**
- Dado que estou em qualquer página, Quando visualizo o menu lateral, Então vejo links para: Conteúdo, Quizzes, Flashcards, Meus Materiais, Perfil/Progresso
- Dado que estou em um dispositivo mobile, Quando acesso a plataforma, Então o layout se adapta (menu colapsável, conteúdo responsivo)
- Dado que clico em um item do menu, Quando a página carrega, Então o item ativo é destacado visualmente

---

## Resumo de Priorização

| Story | Epic | Prioridade | Justificativa |
|-------|------|-----------|---------------|
| US-01 | Autenticação | P1 | Base para todas as funcionalidades personalizadas |
| US-02 | Autenticação | P1 | Necessário para sessão e segurança |
| US-03 | Catálogo | P1 | Core value — resolver problema de busca dispersa |
| US-04 | Quizzes | P1 | Core value — feedback imediato |
| US-08 | Navegação | P1 | Shell da aplicação, necessário para tudo |
| US-05 | Upload/Quiz | P2 | Alto valor, depende de infra de quiz |
| US-06 | Flashcards | P2 | Alto valor, relativamente independente |
| US-07 | Progresso | P2 | Depende de dados gerados por P1 |

---

## Cobertura de Requisitos

| Requisito | Story(ies) |
|-----------|-----------|
| FR-01: Autenticação | US-01, US-02 |
| FR-02: Catálogo de Conteúdo | US-03 |
| FR-03: Quizzes da Plataforma | US-04 |
| FR-04: Geração de Quizzes por Upload | US-05 |
| FR-05: Flashcards com Repetição Espaçada | US-06 |
| FR-06: Painel de Progresso | US-07 |
| FR-07: Navegação e Estrutura | US-08 |

Todos os requisitos funcionais estão cobertos.

---

## Persona Mapping

Todas as stories são mapeadas para a persona **Lucas — O Vestibulando Autodidata**, que é o único perfil de usuário da v1.
