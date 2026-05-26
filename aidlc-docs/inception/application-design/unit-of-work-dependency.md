# Unit of Work Dependencies — Plataforma de Estudo para Vestibular

## Dependency Matrix

| Unit | Depends On | Reason |
|------|-----------|--------|
| Unit 1: Core de Estudo | — (nenhuma) | Base do sistema, implementada primeiro |
| Unit 2: Prática Personalizada | Unit 1 | Usa AuthService, SecurityConfig, Sidebar, ProtectedRoute, useAuth, useApi. Quiz gerado reutiliza padrão de QuizPage. |
| Unit 3: Progresso e Polimento | Unit 1, Unit 2 | Consulta dados de QuizResult, ContentAccess e Flashcard gerados pelas units anteriores |

## Implementation Sequence

```
Unit 1: Core de Estudo
    |
    | (depende de auth, navegação, infra base)
    v
Unit 2: Prática Personalizada
    |
    | (depende de dados gerados por Unit 1 e Unit 2)
    v
Unit 3: Progresso e Polimento
```

**Sequência obrigatória**: Unit 1 → Unit 2 → Unit 3 (sem paralelização possível)

## Shared Components (criados na Unit 1, reutilizados nas demais)

### Backend Shared
| Componente | Criado em | Usado por |
|-----------|-----------|-----------|
| SecurityConfig | Unit 1 | Unit 2, Unit 3 |
| GlobalExceptionHandler | Unit 1 | Unit 2, Unit 3 |
| User model + UserRepository | Unit 1 | Unit 2, Unit 3 |
| CorsConfig | Unit 1 | Unit 2, Unit 3 |
| Discipline enum | Unit 1 | Unit 2 |
| Base DTOs (error responses) | Unit 1 | Unit 2, Unit 3 |

### Frontend Shared
| Componente | Criado em | Usado por |
|-----------|-----------|-----------|
| Sidebar | Unit 1 | Unit 2, Unit 3 |
| ProtectedRoute | Unit 1 | Unit 2, Unit 3 |
| useAuth hook | Unit 1 | Unit 2, Unit 3 |
| useApi hook | Unit 1 | Unit 2, Unit 3 |
| LoadingSpinner | Unit 1 | Unit 2, Unit 3 |
| ErrorMessage | Unit 1 | Unit 2, Unit 3 |
| App.js (routing) | Unit 1 | Unit 2 (add routes), Unit 3 (add routes) |
| DisciplineFilter | Unit 1 | Unit 2 |

## Integration Points

### Unit 1 → Unit 2
- FlashcardController e UploadController usam o mesmo padrão de autenticação (SecurityConfig)
- UploadPage e FlashcardListPage usam Sidebar e ProtectedRoute
- Quiz gerado reutiliza QuestionCard component e padrão de feedback

### Unit 2 → Unit 3
- ProgressService consulta FlashcardRepository (criado na Unit 2)
- ProgressService consulta QuizResultRepository e ContentAccessRepository (criados na Unit 1)
- ProfilePage usa Sidebar e ProtectedRoute (criados na Unit 1)

## Risk Mitigation
- **Unit 1 é a maior e mais crítica** — se atrasar, impacta tudo. Mitigação: foco em MVP mínimo funcional.
- **Unit 2 tem algoritmo complexo (SM-2)** — risco de bugs. Mitigação: PBT com propriedades bem definidas.
- **Unit 3 é a menor e mais simples** — baixo risco. Apenas consultas agregadas e UI.
