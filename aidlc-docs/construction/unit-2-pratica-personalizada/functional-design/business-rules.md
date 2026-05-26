# Business Rules — Unit 2: Prática Personalizada

## BR-UPLOAD: Regras de Upload e Geração de Quiz

### BR-UPLOAD-01: Upload de Material
- Aceita arquivos .txt (text/plain)
- Tamanho máximo: 1MB
- Texto extraído deve ter no mínimo 50 palavras
- Se < 50 palavras: retorna 400 "Texto insuficiente para gerar questões (mínimo 50 palavras)"
- Material associado ao userId autenticado

### BR-UPLOAD-02: Geração de Questões Cloze
- Extrai sentenças do texto (split por . ! ?)
- Filtra sentenças com pelo menos 5 palavras
- Para cada sentença elegível:
  - Seleciona a palavra mais longa (> 4 caracteres) como palavra-chave
  - Substitui por "______" no enunciado
  - Resposta correta = palavra removida
- Gera no máximo 5 questões cloze por material

### BR-UPLOAD-03: Geração de Questões Verdadeiro/Falso
- Usa sentenças do texto como afirmações verdadeiras
- Para gerar falso: inverte um fato (adiciona "não" ou troca sujeito/objeto)
- Resposta: "Verdadeiro" ou "Falso"
- Gera no máximo 3 questões V/F por material

### BR-UPLOAD-04: Listagem de Materiais
- Retorna apenas materiais do userId autenticado
- Ordenados por uploadedAt DESC

### BR-UPLOAD-05: Quiz Gerado
- Retorna questões geradas para um material específico
- Validação de ownership: material deve pertencer ao userId

---

## BR-FLASH: Regras de Flashcards

### BR-FLASH-01: Criação de Flashcard
- front: não vazio, max 1000 chars
- back: não vazio, max 1000 chars
- discipline: enum Discipline válido
- Valores iniciais SM-2: interval=1, easeFactor=2.5, repetitions=0, nextReviewDate=hoje

### BR-FLASH-02: Listagem de Flashcards
- Retorna apenas flashcards do userId autenticado
- Ordenados por createdAt DESC

### BR-FLASH-03: Atualização de Flashcard
- Validação de ownership (userId)
- Permite alterar: front, back, discipline
- NÃO altera dados SM-2 via update (apenas via review)

### BR-FLASH-04: Deleção de Flashcard
- Validação de ownership (userId)
- Hard delete

### BR-FLASH-05: Fila de Revisão
- Retorna flashcards onde nextReviewDate <= hoje
- Filtro: userId autenticado
- Ordenados por nextReviewDate ASC (mais atrasados primeiro)

### BR-FLASH-06: Submissão de Revisão (SM-2)
- Input: quality (0-5)
  - 0: Esqueceu completamente
  - 1: Errou, mas reconheceu ao ver resposta
  - 2: Errou, mas lembrou com esforço
  - 3: Acertou com dificuldade
  - 4: Acertou com hesitação
  - 5: Acertou facilmente
- Algoritmo SM-2:
  ```
  Se quality >= 3:
    Se repetitions == 0: interval = 1
    Se repetitions == 1: interval = 6
    Senão: interval = round(interval * easeFactor)
    repetitions++
  Se quality < 3:
    repetitions = 0
    interval = 1
  
  easeFactor = easeFactor + (0.1 - (5 - quality) * (0.08 + (5 - quality) * 0.02))
  easeFactor = max(1.3, easeFactor)
  nextReviewDate = hoje + interval dias
  ```
- Validação de ownership (userId)
- Retorna flashcard atualizado

---

## Testable Properties (PBT-01)

### Round-trip (PBT-02)
| Component | Property |
|-----------|----------|
| Cloze generation | Inserir palavra de volta na lacuna = sentença original |

### Invariant (PBT-03)
| Component | Property |
|-----------|----------|
| SM-2 easeFactor | Sempre >= 1.3 após qualquer sequência de reviews |
| SM-2 interval | Sempre >= 1 após qualquer review |
| SM-2 repetitions | Sempre >= 0 |
| Quiz generation | Número de questões geradas <= 8 (5 cloze + 3 V/F) |
| Flashcard CRUD | Após create, list contém o card. Após delete, list não contém. |

### Idempotence (PBT-04)
| Component | Property |
|-----------|----------|
| SM-2 com quality fixo | Aplicar SM-2 com quality=5 repetidamente → interval cresce monotonicamente |

### Stateful (PBT-06)
| Component | Property |
|-----------|----------|
| Flashcard lifecycle | Sequência aleatória de create/delete/review mantém invariantes SM-2 |
