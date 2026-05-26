# Domain Entities — Unit 2: Prática Personalizada

## Entity: UploadedMaterial

| Atributo | Tipo | Constraints | Descrição |
|----------|------|-------------|-----------|
| id | Long | PK, auto-increment | Identificador único |
| userId | Long | FK → User.id, NOT NULL | Estudante que fez upload |
| originalFilename | String | NOT NULL, max 255 | Nome original do arquivo |
| textContent | String (TEXT) | NOT NULL, min 50 palavras | Conteúdo extraído do arquivo |
| uploadedAt | LocalDateTime | NOT NULL, default NOW | Data do upload |

## Entity: GeneratedQuestion

| Atributo | Tipo | Constraints | Descrição |
|----------|------|-------------|-----------|
| id | Long | PK, auto-increment | Identificador único |
| materialId | Long | FK → UploadedMaterial.id, NOT NULL | Material de origem |
| type | QuestionType (enum) | NOT NULL | CLOZE ou TRUE_FALSE |
| statement | String (TEXT) | NOT NULL | Enunciado da questão |
| correctAnswer | String | NOT NULL, max 500 | Resposta correta |
| createdAt | LocalDateTime | NOT NULL, default NOW | Data de criação |

## Entity: Flashcard

| Atributo | Tipo | Constraints | Descrição |
|----------|------|-------------|-----------|
| id | Long | PK, auto-increment | Identificador único |
| userId | Long | FK → User.id, NOT NULL | Dono do flashcard |
| front | String (TEXT) | NOT NULL, max 1000 | Frente (pergunta) |
| back | String (TEXT) | NOT NULL, max 1000 | Verso (resposta) |
| discipline | Discipline (enum) | NOT NULL | Disciplina |
| interval | Integer | NOT NULL, default 1 | Dias até próxima revisão |
| easeFactor | Double | NOT NULL, default 2.5 | Fator de facilidade SM-2 |
| repetitions | Integer | NOT NULL, default 0 | Revisões consecutivas com quality >= 3 |
| nextReviewDate | LocalDate | NOT NULL, default TODAY | Data da próxima revisão |
| createdAt | LocalDateTime | NOT NULL, default NOW | Data de criação |

## Enum: QuestionType

| Valor | Descrição |
|-------|-----------|
| CLOZE | Preenchimento de lacuna |
| TRUE_FALSE | Verdadeiro ou Falso |

## Relationships

```
User (1) ──── (N) UploadedMaterial
User (1) ──── (N) Flashcard
UploadedMaterial (1) ──── (N) GeneratedQuestion
```
