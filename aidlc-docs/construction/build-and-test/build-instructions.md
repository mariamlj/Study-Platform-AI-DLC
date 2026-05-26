# Build Instructions — Plataforma de Estudo para Vestibular

## Prerequisites

| Requisito | Versão | Verificação |
|-----------|--------|-------------|
| Java JDK | 21+ | `java --version` |
| Maven | 3.9+ | `mvn --version` |
| Node.js | 18+ | `node --version` |
| npm | 9+ | `npm --version` |

**Sistema**: macOS, Linux ou Windows
**Memória**: 4GB RAM mínimo
**Disco**: 500MB livre

## Build Steps

### 1. Backend — Instalar Dependências e Compilar

```bash
cd backend
./mvnw clean compile
```

Se não tiver o Maven Wrapper, use:
```bash
mvn clean compile
```

**Output esperado**: `BUILD SUCCESS`

### 2. Backend — Executar

```bash
cd backend
./mvnw spring-boot:run
```

**Verificação**:
- Console mostra: `Started VestibularApplication in X seconds`
- Acesse: `http://localhost:8080/api/contents` → deve retornar 401 (não autenticado)
- Arquivo `backend/data/vestibular.db` é criado automaticamente
- Seed data carregado (24 materiais, 8 quizzes)

### 3. Frontend — Instalar Dependências

```bash
cd frontend
npm ci
```

Se `package-lock.json` não existir:
```bash
npm install
```

### 4. Frontend — Executar

```bash
cd frontend
npm start
```

**Verificação**:
- Browser abre em `http://localhost:3000`
- Página de login é exibida
- Após cadastro/login, página principal mostra materiais

### 5. Build de Produção (Frontend)

```bash
cd frontend
npm run build
```

**Output**: Pasta `frontend/build/` com arquivos estáticos otimizados.

## Troubleshooting

### "Port 8080 already in use"
```bash
lsof -i :8080
kill -9 <PID>
```

### "SQLite database locked"
- Feche outras conexões ao banco
- Delete `backend/data/vestibular.db` e reinicie (será recriado com seed)

### "npm ERR! peer dependency"
```bash
npm install --legacy-peer-deps
```

### "Java version mismatch"
- Verifique `JAVA_HOME` aponta para JDK 21
- `export JAVA_HOME=$(/usr/libexec/java_home -v 21)` (macOS)
