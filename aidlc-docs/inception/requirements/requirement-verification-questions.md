# Perguntas de Verificação de Requisitos

Por favor, responda as perguntas abaixo preenchendo a letra da opção escolhida após a tag [Answer]:. Se nenhuma opção se encaixar, escolha a última opção (Other) e descreva sua preferência.

## Question 1
Qual modelo de autenticação de usuário será utilizado na plataforma?

A) Cadastro com email e senha (formulário próprio)

B) Login social (Google, Facebook)

C) Ambos (email/senha + login social)

D) Sem autenticação na v1 (acesso livre, sem perfil individual)

X) Other (please describe after [Answer]: tag below)

[Answer]: A

## Question 2
Sobre o conteúdo curado da plataforma (materiais de estudo organizados por disciplina), como ele será gerenciado na v1?

A) Conteúdo estático pré-carregado no banco (seed de dados com materiais iniciais)

B) Painel administrativo para cadastro de conteúdo por um admin

C) Conteúdo gerado/curado via integração com IA (ex: resumos automáticos)

D) Links para conteúdo externo (YouTube, artigos) organizados por disciplina

X) Other (please describe after [Answer]: tag below)

[Answer]: A

## Question 3
Sobre os quizzes prontos da plataforma (não os gerados por upload), como serão criados?

A) Banco de questões pré-carregado (seed com questões e gabaritos)

B) Painel admin para cadastro manual de questões

C) Importação de questões de fontes externas (ex: ENEM anteriores)

D) Combinação de seed inicial + painel admin para expansão

X) Other (please describe after [Answer]: tag below)

[Answer]: A

## Question 4
Sobre a funcionalidade de "upload de material pelo estudante para gerar quizzes automaticamente", qual abordagem na v1?

A) Integração com LLM/IA (ex: OpenAI API) para gerar questões a partir do texto

B) Geração simples baseada em regras (ex: preencher lacunas, verdadeiro/falso extraído do texto)

C) Funcionalidade adiada para v2 — focar apenas em quizzes prontos e flashcards manuais na v1

D) Upload de material apenas para leitura/organização, sem geração automática de quiz

X) Other (please describe after [Answer]: tag below)

[Answer]: B

## Question 5
Sobre os flashcards criados pelo estudante, qual nível de funcionalidade na v1?

A) CRUD básico (criar, editar, deletar) com visualização frente/verso

B) CRUD + sistema de repetição espaçada (spaced repetition como Anki)

C) CRUD + organização por tags/disciplinas + busca

D) CRUD + repetição espaçada + organização por tags

X) Other (please describe after [Answer]: tag below)

[Answer]: B

## Question 6
Sobre o painel de progresso semanal, quais métricas devem ser exibidas na v1?

A) Apenas contadores básicos (quizzes feitos, taxa de acerto, materiais acessados)

B) Contadores + gráfico de evolução semanal (linha do tempo)

C) Contadores + gráfico + metas configuráveis pelo estudante

D) Dashboard completo com comparação entre semanas e sugestões de estudo

X) Other (please describe after [Answer]: tag below)

[Answer]: A

## Question 7
Qual framework Java será utilizado no backend?

A) Spring Boot (ecossistema completo, mais comum no mercado)

B) Quarkus (leve, rápido para iniciar)

C) Micronaut (leve, compilação AOT)

D) Java puro com Servlets (sem framework)

X) Other (please describe after [Answer]: tag below)

[Answer]: A

## Question 8
Sobre a estrutura do frontend React, qual abordagem?

A) Create React App (CRA) com JavaScript

B) Vite + React com JavaScript

C) Vite + React com TypeScript

D) Next.js (SSR/SSG)

X) Other (please describe after [Answer]: tag below)

[Answer]: A

## Question 9
Quantas disciplinas/matérias devem ser suportadas na v1 do MVP?

A) Apenas as 4 principais do ENEM (Linguagens, Matemática, Ciências Humanas, Ciências da Natureza)

B) Subdivisão por matérias específicas (Português, Matemática, História, Geografia, Física, Química, Biologia, etc.)

C) Estrutura flexível — admin define disciplinas livremente

D) Começar com 2-3 disciplinas piloto para validar

X) Other (please describe after [Answer]: tag below)

[Answer]: A

## Question 10
Sobre internacionalização e idioma da interface:

A) Apenas português brasileiro (pt-BR)

B) Português com possibilidade futura de outros idiomas (estrutura i18n)

C) Multilíngue desde a v1

X) Other (please describe after [Answer]: tag below)

[Answer]: B

## Question 11: Security Extensions
As regras de extensão de segurança (Security Baseline) devem ser aplicadas neste projeto?

A) Sim — aplicar todas as regras de SEGURANÇA como restrições obrigatórias (recomendado para aplicações de produção)

B) Não — pular regras de SEGURANÇA (adequado para PoCs, protótipos e projetos experimentais)

X) Other (please describe after [Answer]: tag below)

[Answer]: A

## Question 12: Property-Based Testing Extension
As regras de Property-Based Testing (PBT) devem ser aplicadas neste projeto?

A) Sim — aplicar todas as regras de PBT como restrições obrigatórias (recomendado para projetos com lógica de negócio, transformações de dados, serialização ou componentes com estado)

B) Parcial — aplicar regras de PBT apenas para funções puras e round-trips de serialização (adequado para projetos com complexidade algorítmica limitada)

C) Não — pular regras de PBT (adequado para aplicações CRUD simples, projetos apenas UI, ou camadas de integração finas sem lógica de negócio significativa)

X) Other (please describe after [Answer]: tag below)

[Answer]: A
