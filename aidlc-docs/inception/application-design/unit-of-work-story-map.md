# Unit of Work — Story Map

## Story-to-Unit Mapping

| Story | Título | Unit | Justificativa |
|-------|--------|------|---------------|
| US-01 | Cadastro de Conta | Unit 1: Core de Estudo | Pré-requisito técnico para todas as features |
| US-02 | Login e Logout | Unit 1: Core de Estudo | Pré-requisito técnico para todas as features |
| US-03 | Navegar e Acessar Conteúdo | Unit 1: Core de Estudo | Core value — resolver busca dispersa |
| US-04 | Realizar Quiz com Feedback | Unit 1: Core de Estudo | Core value — feedback imediato |
| US-08 | Navegar com Menu Lateral | Unit 1: Core de Estudo | Shell da aplicação, necessário para UX |
| US-05 | Gerar Quiz por Upload | Unit 2: Prática Personalizada | Feature de personalização, depende de infra quiz |
| US-06 | Flashcards com Repetição Espaçada | Unit 2: Prática Personalizada | Feature de personalização, independente |
| US-07 | Visualizar Progresso Semanal | Unit 3: Progresso e Polimento | Depende de dados gerados por Unit 1 e 2 |

## Coverage Verification

- **Total de stories**: 8
- **Stories atribuídas**: 8 (100% cobertura)
- **Unit 1**: 5 stories (US-01, US-02, US-03, US-04, US-08)
- **Unit 2**: 2 stories (US-05, US-06)
- **Unit 3**: 1 story (US-07)

## Value Delivery per Unit

| Unit | Valor Entregue | Independente? |
|------|---------------|---------------|
| Unit 1 | Estudante pode acessar conteúdo e fazer quizzes com feedback — resolve 2 das 3 dores principais | Sim — funcional sozinha |
| Unit 2 | Estudante pode personalizar estudo com upload e flashcards — resolve dor de memorização | Sim (com Unit 1) — adiciona valor incremental |
| Unit 3 | Estudante pode acompanhar progresso — resolve dor de falta de visibilidade | Sim (com Unit 1+2) — completa a proposta de valor |

## Priority Alignment

| Unit | Stories por Prioridade |
|------|----------------------|
| Unit 1 | 5x P1 (todas as P1 do projeto) |
| Unit 2 | 2x P2 |
| Unit 3 | 1x P2 |

A decomposição está alinhada com a priorização: Unit 1 entrega todo o P1, Units 2 e 3 entregam P2.
