# Plataforma de Estudo para Vestibular

Plataforma web para estudantes de vestibular com conteúdo curado, quizzes com feedback imediato, flashcards com repetição espaçada e painel de progresso.

Projeto desenvolvido com auxílio do **AI-DLC** (AI-assisted Development Life Cycle).

## Tech Stack

- **Backend**: Java 21 + Spring Boot 3.3 + Spring Data JPA + SQLite
- **Frontend**: React 18 + CRA + React Router 6 + react-i18next
- **Segurança**: Session-based auth, BCrypt, brute-force protection
- **Testes**: JUnit 5 + jqwik (PBT) · Jest + fast-check (PBT)

## Funcionalidades

- Cadastro e login com email/senha
- Catálogo de conteúdo por disciplina (4 áreas ENEM)
- Quizzes com feedback imediato (uma questão por vez)
- Upload de texto com geração automática de questões
- Flashcards com repetição espaçada (SM-2)
- Painel de progresso semanal
- Menu lateral responsivo
- Internacionalização (pt-BR)

## Como Rodar

O código-fonte está no ZIP anexo. Após extrair:

```bash
# Backend
cd backend
mvn spring-boot:run
# → http://localhost:8080

# Frontend
cd frontend
npm install
npm start
# → http://localhost:3000
```

**Pré-requisitos**: Java 21+, Maven 3.9+, Node.js 18+

**Usuário demo**: demo@vestibular.com / 12345678

## Estrutura do Código (dentro do ZIP)

```
backend/
├── src/main/java/com/vestibular/app/
│   ├── controller/   # 6 REST controllers
│   ├── service/      # 6 services (auth, content, quiz, generator, flashcard, progress)
│   ├── repository/   # 8 repositories
│   ├── model/        # 9 entidades JPA
│   ├── dto/          # DTOs
│   └── config/       # Security, CORS, session, seed data

frontend/
├── src/
│   ├── pages/        # 11 páginas
│   ├── components/   # 8 componentes reutilizáveis
│   ├── hooks/        # 4 custom hooks
│   ├── services/     # 6 API services
│   └── i18n/         # pt-BR
```

## Sobre o AI-DLC

O workflow AI-DLC guiou todo o desenvolvimento em 3 fases:

1. **Inception** — Requisitos, user stories, application design, decomposição em 3 unidades
2. **Construction** — Functional design, NFR, code generation por unidade
3. **Build & Test** — Instruções de build e testes

Documentação completa do processo disponível em `aidlc-docs/` dentro do ZIP.
