# Build-Anweisungen -- Lernplattform fuer Vestibular

## Voraussetzungen

| Voraussetzung | Version | Pruefung |
|---------------|---------|----------|
| Java JDK | 21+ | `java --version` |
| Maven | 3.9+ | `mvn --version` |
| Node.js | 18+ | `node --version` |
| npm | 9+ | `npm --version` |

**System**: macOS, Linux oder Windows
**Arbeitsspeicher**: Mindestens 4 GB RAM
**Festplatte**: 500 MB frei

## Build-Schritte

### 1. Backend -- Abhaengigkeiten installieren und kompilieren

```bash
cd backend
./mvnw clean compile
```

Falls der Maven Wrapper nicht vorhanden ist, verwenden Sie:
```bash
mvn clean compile
```

**Erwartete Ausgabe**: `BUILD SUCCESS`

### 2. Backend -- Ausfuehren

```bash
cd backend
./mvnw spring-boot:run
```

**Pruefung**:
- Konsole zeigt: `Started VestibularApplication in X seconds`
- Zugriff auf: `http://localhost:8080/api/contents` -> muss 401 zurueckgeben (nicht authentifiziert)
- Datei `backend/data/vestibular.db` wird automatisch erstellt
- Seed-Daten geladen (24 Materialien, 8 Quizzes)

### 3. Frontend -- Abhaengigkeiten installieren

```bash
cd frontend
npm ci
```

Falls `package-lock.json` nicht existiert:
```bash
npm install
```

### 4. Frontend -- Ausfuehren

```bash
cd frontend
npm start
```

**Pruefung**:
- Browser oeffnet sich unter `http://localhost:3000`
- Anmeldeseite wird angezeigt
- Nach Registrierung/Anmeldung zeigt die Hauptseite Materialien an

### 5. Produktions-Build (Frontend)

```bash
cd frontend
npm run build
```

**Ausgabe**: Ordner `frontend/build/` mit optimierten statischen Dateien.

## Fehlerbehebung

### "Port 8080 already in use"
```bash
lsof -i :8080
kill -9 <PID>
```

### "SQLite database locked"
- Schliessen Sie andere Verbindungen zur Datenbank
- Loeschen Sie `backend/data/vestibular.db` und starten Sie neu (wird mit Seed-Daten neu erstellt)

### "npm ERR! peer dependency"
```bash
npm install --legacy-peer-deps
```

### "Java version mismatch"
- Pruefen Sie, dass `JAVA_HOME` auf JDK 21 zeigt
- `export JAVA_HOME=$(/usr/libexec/java_home -v 21)` (macOS)
