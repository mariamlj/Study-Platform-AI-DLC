# Integration Test Instructions — Plataforma de Estudo para Vestibular

## Purpose
Testar interações entre frontend e backend, e entre diferentes services do backend.

## Setup

### 1. Iniciar Backend
```bash
cd backend
./mvnw spring-boot:run
```
Aguardar: `Started VestibularApplication`

### 2. Iniciar Frontend
```bash
cd frontend
npm start
```
Aguardar: `Compiled successfully`

---

## Test Scenarios

### Scenario 1: Fluxo de Autenticação Completo
1. Acessar `http://localhost:3000` → redirect para `/login`
2. Clicar "Cadastre-se" → navegar para `/register`
3. Preencher: nome, email, senha (8+ chars), confirmar senha
4. Submeter → redirect para `/` (home)
5. Verificar: menu lateral visível, conteúdo carregado
6. Clicar "Sair" → redirect para `/login`
7. Login com credenciais criadas → sucesso

**Resultado esperado**: Fluxo completo sem erros, sessão persistida via cookie.

### Scenario 2: Fluxo de Estudo (Conteúdo + Quiz)
1. Login
2. Na home, verificar materiais organizados por disciplina
3. Filtrar por "Matemática" → apenas materiais de matemática
4. Clicar em um material → visualizar conteúdo completo
5. Navegar para "Quizzes" → lista de quizzes
6. Selecionar quiz → iniciar (uma questão por vez)
7. Responder questão → feedback imediato (correto/incorreto + explicação)
8. Completar todas as questões → ver resultado (acertos/total, %)

**Resultado esperado**: Feedback imediato funciona, resultado é salvo.

### Scenario 3: Upload e Geração de Quiz
1. Login
2. Navegar para "Meus Materiais"
3. Upload de arquivo .txt com 50+ palavras
4. Verificar: material aparece na lista
5. Clicar "Ver Quiz Gerado" → questões cloze e V/F exibidas
6. Verificar: questões fazem sentido com o texto original

**Resultado esperado**: Questões geradas automaticamente a partir do texto.

### Scenario 4: Flashcards com Repetição Espaçada
1. Login
2. Navegar para "Flashcards"
3. Criar novo flashcard (frente, verso, disciplina)
4. Verificar: card aparece na lista
5. Clicar "Iniciar Revisão"
6. Ver frente → clicar para virar → ver verso
7. Avaliar (0-5) → próximo card ou sessão completa
8. Verificar: nextReviewDate atualizado conforme SM-2

**Resultado esperado**: Algoritmo SM-2 funciona, cards reagendados.

### Scenario 5: Painel de Progresso
1. Login
2. Completar pelo menos 1 quiz e acessar 1 material
3. Navegar para "Perfil"
4. Verificar contadores: quizzes completados > 0, materiais acessados > 0

**Resultado esperado**: Métricas refletem atividade real.

### Scenario 6: Segurança
1. Tentar acessar `/api/contents` sem cookie → 401
2. Tentar login com senha errada 5x → 429 (locked)
3. Verificar headers de segurança (CSP, HSTS, etc.) nas responses
4. Tentar acessar flashcard de outro usuário → 404 (ownership)

**Resultado esperado**: Proteções de segurança funcionam.

---

## Executar Integration Tests (Automatizados)

```bash
# Backend integration tests (Spring Boot Test)
cd backend
./mvnw test -Dtest="*IntegrationTest"

# Frontend E2E (se Cypress/Playwright configurado - futuro)
# cd frontend && npx cypress run
```

## Cleanup

```bash
# Parar backend: Ctrl+C no terminal
# Parar frontend: Ctrl+C no terminal
# Reset banco: rm backend/data/vestibular.db (será recriado no próximo start)
```
