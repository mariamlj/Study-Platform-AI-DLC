# Domain Entities — Unit 1: Core de Estudo

## Entity: User

| Atributo | Tipo | Constraints | Descrição |
|----------|------|-------------|-----------|
| id | Long | PK, auto-increment | Identificador único |
| name | String | NOT NULL, max 100 chars | Nome do estudante |
| email | String | NOT NULL, UNIQUE, max 255 chars, formato email | Email para login |
| passwordHash | String | NOT NULL | Senha hasheada (bcrypt) |
| createdAt | LocalDateTime | NOT NULL, default NOW | Data de criação |

## Entity: Content

| Atributo | Tipo | Constraints | Descrição |
|----------|------|-------------|-----------|
| id | Long | PK, auto-increment | Identificador único |
| title | String | NOT NULL, max 200 chars | Título do material |
| body | String (TEXT) | NOT NULL | Conteúdo em texto/markdown |
| discipline | Discipline (enum) | NOT NULL | Área do ENEM |
| createdAt | LocalDateTime | NOT NULL, default NOW | Data de criação |

## Entity: Quiz

| Atributo | Tipo | Constraints | Descrição |
|----------|------|-------------|-----------|
| id | Long | PK, auto-increment | Identificador único |
| title | String | NOT NULL, max 200 chars | Título do quiz |
| discipline | Discipline (enum) | NOT NULL | Área do ENEM |
| createdAt | LocalDateTime | NOT NULL, default NOW | Data de criação |

## Entity: Question

| Atributo | Tipo | Constraints | Descrição |
|----------|------|-------------|-----------|
| id | Long | PK, auto-increment | Identificador único |
| quizId | Long | FK → Quiz.id, NOT NULL | Quiz ao qual pertence |
| statement | String (TEXT) | NOT NULL | Enunciado da questão |
| optionA | String | NOT NULL, max 500 chars | Alternativa A |
| optionB | String | NOT NULL, max 500 chars | Alternativa B |
| optionC | String | NOT NULL, max 500 chars | Alternativa C |
| optionD | String | NOT NULL, max 500 chars | Alternativa D |
| optionE | String | NULL (opcional), max 500 chars | Alternativa E |
| correctAnswer | String | NOT NULL, enum (A,B,C,D,E) | Resposta correta |
| explanation | String (TEXT) | NOT NULL | Explicação do gabarito |

## Entity: QuizResult

| Atributo | Tipo | Constraints | Descrição |
|----------|------|-------------|-----------|
| id | Long | PK, auto-increment | Identificador único |
| userId | Long | FK → User.id, NOT NULL | Estudante que fez o quiz |
| quizId | Long | FK → Quiz.id, NOT NULL | Quiz realizado |
| correctCount | Integer | NOT NULL, >= 0 | Questões acertadas |
| totalCount | Integer | NOT NULL, > 0 | Total de questões |
| percentage | Double | NOT NULL, 0.0-100.0 | Percentual de acerto |
| completedAt | LocalDateTime | NOT NULL, default NOW | Data de conclusão |

## Entity: ContentAccess

| Atributo | Tipo | Constraints | Descrição |
|----------|------|-------------|-----------|
| id | Long | PK, auto-increment | Identificador único |
| userId | Long | FK → User.id, NOT NULL | Estudante que acessou |
| contentId | Long | FK → Content.id, NOT NULL | Material acessado |
| accessedAt | LocalDateTime | NOT NULL, default NOW | Data/hora do acesso |

## Enum: Discipline

| Valor | Label (pt-BR) |
|-------|--------------|
| LINGUAGENS | Linguagens, Códigos e suas Tecnologias |
| MATEMATICA | Matemática e suas Tecnologias |
| CIENCIAS_HUMANAS | Ciências Humanas e suas Tecnologias |
| CIENCIAS_NATUREZA | Ciências da Natureza e suas Tecnologias |

## Relationships

```
User (1) ──── (N) QuizResult
User (1) ──── (N) ContentAccess
Quiz (1) ──── (N) Question
Quiz (1) ──── (N) QuizResult
Content (1) ──── (N) ContentAccess
```

## Session (In-Memory)

| Atributo | Tipo | Descrição |
|----------|------|-----------|
| sessionId | String (UUID) | ID da sessão (cookie HttpOnly) |
| userId | Long | Usuário associado |
| createdAt | LocalDateTime | Criação da sessão |
| expiresAt | LocalDateTime | Expiração (24h após criação) |

> Sessões armazenadas em memória (ConcurrentHashMap). Perdem-se ao reiniciar o servidor — aceitável para MVP local.
