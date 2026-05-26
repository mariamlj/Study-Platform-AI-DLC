# Business Rules — Unit 1: Core de Estudo

## BR-AUTH: Regras de Autenticação

### BR-AUTH-01: Registro de Usuário
- Email deve ser formato válido (regex)
- Email deve ser único no sistema
- Senha mínimo 8 caracteres
- Nome não pode ser vazio, máximo 100 caracteres
- Senha é hasheada com bcrypt (cost factor 10) antes de persistir
- Após registro bem-sucedido, sessão é criada automaticamente (login implícito)

### BR-AUTH-02: Login
- Busca usuário por email (case-insensitive)
- Compara senha informada com hash armazenado (bcrypt verify)
- Se credenciais inválidas: retorna erro genérico "Email ou senha incorretos" (não revela qual campo falhou)
- Se credenciais válidas: cria sessão (UUID) com expiração de 24h
- Sessão armazenada em ConcurrentHashMap (sessionId → userId + expiresAt)
- Cookie HttpOnly, Secure, SameSite=Strict com sessionId

### BR-AUTH-03: Validação de Sessão
- Toda request autenticada deve conter cookie com sessionId
- Busca sessão no mapa em memória
- Se sessão não existe ou expirada: retorna 401 Unauthorized
- Se sessão válida: extrai userId e prossegue

### BR-AUTH-04: Logout
- Remove sessão do mapa em memória
- Limpa cookie no response
- Retorna 200 OK

### BR-AUTH-05: Proteção contra Brute-Force
- Após 5 tentativas de login falhas consecutivas para o mesmo email: bloqueia por 15 minutos
- Contador resetado após login bem-sucedido
- Armazenado em memória (ConcurrentHashMap: email → failCount + lockUntil)

---

## BR-CONTENT: Regras de Conteúdo

### BR-CONTENT-01: Listagem por Disciplina
- Filtra materiais pelo enum Discipline
- Retorna lista ordenada por createdAt (mais recente primeiro)
- Retorna apenas campos resumidos (id, title, discipline, createdAt)

### BR-CONTENT-02: Visualização de Material
- Busca material por ID
- Se não encontrado: retorna 404
- Registra acesso (ContentAccess) com userId + contentId + timestamp
- Não duplica registro se mesmo usuário acessar novamente no mesmo dia (1 acesso/dia/material/usuário)
- Retorna material completo (id, title, body, discipline, createdAt)

---

## BR-QUIZ: Regras de Quiz

### BR-QUIZ-01: Listagem de Quizzes
- Filtra quizzes pelo enum Discipline
- Retorna lista com campos resumidos (id, title, discipline, questionCount)
- questionCount = contagem de Questions associadas ao Quiz

### BR-QUIZ-02: Obter Quiz para Execução
- Busca quiz por ID com todas as questões
- Retorna questões SEM a resposta correta e SEM a explicação (para não revelar antes de responder)
- Ordem das questões: mesma ordem do banco (por question.id)

### BR-QUIZ-03: Submissão de Resposta Individual (Feedback Imediato)
- Estudante responde uma questão por vez
- Ao submeter resposta de uma questão:
  - Compara resposta selecionada com correctAnswer
  - Retorna: isCorrect (boolean) + correctAnswer + explanation
- Não persiste respostas individuais — apenas o resultado final

### BR-QUIZ-04: Finalização de Quiz
- Após responder todas as questões, estudante finaliza o quiz
- Calcula: correctCount = soma de acertos, totalCount = total de questões
- percentage = (correctCount / totalCount) * 100, arredondado para 1 casa decimal
- Persiste QuizResult (userId, quizId, correctCount, totalCount, percentage, completedAt)
- Retorna resultado completo

### BR-QUIZ-05: Validações de Quiz
- Não permite finalizar quiz sem responder todas as questões
- Não permite responder questão que não pertence ao quiz
- Não permite submeter quiz já finalizado na mesma sessão

---

## BR-VALIDATION: Regras Gerais de Validação

### BR-VAL-01: Input Validation (todos os endpoints)
- Strings: trim antes de validar, rejeitar se vazio após trim
- Tamanhos máximos conforme domain-entities.md
- IDs numéricos: devem ser positivos
- Enum values: devem ser valores válidos do enum Discipline

### BR-VAL-02: Error Responses
- Erros de validação: 400 Bad Request com mensagem descritiva
- Recurso não encontrado: 404 Not Found
- Não autenticado: 401 Unauthorized
- Não autorizado (recurso de outro usuário): 403 Forbidden
- Erro interno: 500 Internal Server Error com mensagem genérica (sem stack trace)

### BR-VAL-03: Ownership Validation
- QuizResult: userId deve corresponder ao usuário autenticado
- ContentAccess: userId deve corresponder ao usuário autenticado
- Não é possível acessar dados de outro usuário
