# Plataforma de Estudo para Vestibular - AI-DLC Workshop Vision

## Selected Use Case

- **Use Case Name:** Plataforma web de estudo para vestibular com conteúdo curado, quizzes com gabarito e painel de progresso
- **Context:** Projeto greenfield. React (frontend) + Java (backend) + SQLite (banco). Execução local sem deploy na primeira versão. Prazo de 1 semana para MVP funcional.
- **Why this use case was selected:** Web é a forma mais acessível para o público-alvo (sem instalação, funciona em qualquer dispositivo, gratuita). Resolve diretamente as 3 dores mapeadas: busca dispersa, falta de feedback e falta de controle de evolução.

## Discarded Use Cases

- Bot em mensageiros (WhatsApp/Telegram) — limitado em formato de conteúdo, difícil apresentar materiais ricos e painel de progresso
- App mobile nativo — barreira de instalação para público que busca acesso imediato e gratuito
- Plugin de navegador — nicho demais, não resolve o problema de centralização de conteúdo

---

## VISION STATEMENT

### Problem Statement

Hoje, estudantes de vestibular entre 17-20 anos que estudam sozinhos em casa dependem do YouTube e Google para encontrar material de estudo. Esse processo consome cerca de 2 horas por semana apenas em busca por conteúdo confiável. Quando encontram questões para praticar, frequentemente não há gabarito disponível — o estudante não sabe se acertou ou errou, nem entende o porquê. Não existe nenhum mecanismo de acompanhamento de evolução. Plataformas pagas como Descomplica limitam acesso ao conteúdo por paywall, empurrando o estudante de volta para fontes dispersas e não estruturadas.

### Core Problem

Não existe uma solução gratuita que centralize conteúdo confiável de vestibular, ofereça prática com feedback imediato e permita ao estudante autodidata visualizar seu progresso. O estudante é forçado a montar sua própria jornada de estudo a partir de fontes fragmentadas, sem validação e sem visibilidade de evolução.

### Target Users

- Estudantes de vestibular (17-20 anos) terminando o ensino médio
- Autodidatas que estudam sozinhos em casa
- Estudantes sem recursos para plataformas pagas

### Desired Outcome

- Estudante encontra conteúdo de qualidade em menos de 5 minutos (vs. 2h/semana hoje)
- Estudante pratica com quizzes e recebe feedback imediato sobre acertos e erros
- Estudante acompanha seu desempenho semanal (material acessado, quizzes completados, taxa de acerto)
- Estudante cria seus próprios flashcards e gera quizzes a partir de material que faz upload

### Success Vision

O estudante abre a plataforma e na página principal já encontra conteúdo organizado por assuntos — sem precisar garimpar no Google. No menu lateral, acessa flashcards que ele mesmo criou e quizzes gerados automaticamente a partir de materiais que ele fez upload, além de quizzes prontos da plataforma organizados por disciplina. Ao terminar um quiz, recebe feedback imediato. No perfil, acompanha seu desempenho semanal: quantidade de material acessado, quizzes respondidos e taxa de acerto — tudo em um só lugar. O benefício principal sentido pelo estudante é a economia de tempo.

### Unique Value

- Gratuita e sem paywall — diferente de Descomplica e similares
- Centraliza conteúdo + prática + progresso em um só lugar — elimina a fragmentação YouTube/Google/questões avulsas
- Quizzes gerados automaticamente a partir de upload do próprio estudante — personalização sem esforço
- Feedback imediato em todas as questões — resolve o problema de "fiz a questão mas não sei se acertei"
- Painel de progresso semanal — dá visibilidade de evolução que não existe em nenhuma alternativa gratuita

### Success Criteria

- **Tempo de busca por material:** < 5 minutos na plataforma (baseline: ~2h/semana no Google/YouTube)
- **Quizzes completados por semana/usuário:** Mínimo 3 (baseline: 0, não existe ferramenta)
- **Retenção semanal:** 50%+ dos usuários voltam na semana seguinte (baseline: N/A)
- **Usuários ativos semanais:** 1.000 em 3 meses (baseline: 0)

---

## Technical Context

| Aspecto | Decisão |
|---------|---------|
| Tipo de projeto | Greenfield (do zero) |
| Frontend | React |
| Backend | Java |
| Banco de dados | SQLite |
| Deploy | Local (sem deploy cloud na v1) |
| Compliance/Segurança | Nenhuma restrição no momento |
| Código exemplo existente | Não — tudo será definido do zero |

> **Nota:** O documento completo `tech-env.md` com NFRs, padrões de arquitetura, estratégia de testes e lista de serviços permitidos/proibidos deve ser finalizado pelo time de engenharia antes do dia 1 do AI-DLC.
