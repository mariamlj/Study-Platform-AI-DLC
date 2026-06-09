# Build und Test

**Zweck**: Alle Units bauen und umfassende Teststrategie ausfuehren

## Voraussetzungen
- Code-Generierung muss fuer alle Units abgeschlossen sein
- Alle Code-Artefakte muessen generiert sein
- Projekt ist bereit fuer Build und Tests

---

## Schritt 1: Testanforderungen analysieren

Das Projekt analysieren, um die geeignete Teststrategie zu bestimmen:
- **Unit-Tests**: Bereits pro Unit waehrend der Code-Generierung generiert
- **Integrationstests**: Interaktionen zwischen Units/Services testen
- **Performance-Tests**: Last-, Stress- und Skalierbarkeits-Tests
- **End-to-End-Tests**: Vollstaendige Benutzer-Workflows
- **Contract-Tests**: API-Vertragsvalidierung zwischen Services
- **Sicherheitstests**: Schwachstellen-Scanning, Penetrationstests

---

## Schritt 2: Build-Anweisungen generieren

`aidlc-docs/construction/build-and-test/build-instructions.md` erstellen:

```markdown
# Build-Anweisungen

## Voraussetzungen
- **Build-Tool**: [Tool-Name und Version]
- **Abhaengigkeiten**: [Alle erforderlichen Abhaengigkeiten auflisten]
- **Umgebungsvariablen**: [Erforderliche Umgebungsvariablen auflisten]
- **Systemanforderungen**: [Betriebssystem, Arbeitsspeicher, Festplattenspeicher]

## Build-Schritte

### 1. Abhaengigkeiten installieren
\`\`\`bash
[Befehl zur Installation der Abhaengigkeiten]
# Beispiel: npm install, mvn dependency:resolve, pip install -r requirements.txt
\`\`\`

### 2. Umgebung konfigurieren
\`\`\`bash
[Befehle zur Einrichtung der Umgebung]
# Beispiel: Variablen exportieren, Anmeldedaten konfigurieren
\`\`\`

### 3. Alle Units bauen
\`\`\`bash
[Befehl zum Bauen aller Units]
# Beispiel: mvn clean install, npm run build, brazil-build
\`\`\`

### 4. Build-Erfolg ueberpruefen
- **Erwartete Ausgabe**: [Erfolgreiche Build-Ausgabe beschreiben]
- **Build-Artefakte**: [Generierte Artefakte und Speicherorte auflisten]
- **Haeufige Warnungen**: [Akzeptable Warnungen notieren]

## Fehlerbehebung

### Build schlaegt mit Abhaengigkeitsfehlern fehl
- **Ursache**: [Haeufige Ursachen]
- **Loesung**: [Schritt-fuer-Schritt-Behebung]

### Build schlaegt mit Kompilierungsfehlern fehl
- **Ursache**: [Haeufige Ursachen]
- **Loesung**: [Schritt-fuer-Schritt-Behebung]
```

---

## Schritt 3: Unit-Test-Ausfuehrungsanweisungen generieren

`aidlc-docs/construction/build-and-test/unit-test-instructions.md` erstellen:

```markdown
# Unit-Test-Ausfuehrung

## Unit-Tests ausfuehren

### 1. Alle Unit-Tests ausfuehren
\`\`\`bash
[Befehl zum Ausfuehren aller Unit-Tests]
# Beispiel: mvn test, npm test, pytest tests/unit
\`\`\`

### 2. Testergebnisse ueberpruefen
- **Erwartet**: [X] Tests bestehen, 0 Fehler
- **Testabdeckung**: [Erwarteter Abdeckungsprozentsatz]
- **Testbericht-Speicherort**: [Pfad zu Testberichten]

### 3. Fehlgeschlagene Tests beheben
Wenn Tests fehlschlagen:
1. Testausgabe in [Speicherort] ueberpruefen
2. Fehlgeschlagene Testfaelle identifizieren
3. Code-Probleme beheben
4. Tests erneut ausfuehren, bis alle bestehen
```

---

## Schritt 4: Integrationstest-Anweisungen generieren

`aidlc-docs/construction/build-and-test/integration-test-instructions.md` erstellen:

```markdown
# Integrationstest-Anweisungen

## Zweck
Interaktionen zwischen Units/Services testen, um sicherzustellen, dass sie korrekt zusammenarbeiten.

## Testszenarien

### Szenario 1: [Unit A] → [Unit B] Integration
- **Beschreibung**: [Was getestet wird]
- **Setup**: [Erforderliches Testumgebungs-Setup]
- **Testschritte**: [Schritt-fuer-Schritt-Testausfuehrung]
- **Erwartete Ergebnisse**: [Was passieren sollte]
- **Bereinigung**: [Wie nach dem Test bereinigt wird]

### Szenario 2: [Unit B] → [Unit C] Integration
[Aehnliche Struktur]

## Integrationstest-Umgebung einrichten

### 1. Erforderliche Services starten
\`\`\`bash
[Befehle zum Starten der Services]
# Beispiel: docker-compose up, Testdatenbank starten
\`\`\`

### 2. Service-Endpunkte konfigurieren
\`\`\`bash
[Befehle zur Konfiguration der Endpunkte]
# Beispiel: export API_URL=http://localhost:8080
\`\`\`

## Integrationstests ausfuehren

### 1. Integrationstest-Suite ausfuehren
\`\`\`bash
[Befehl zum Ausfuehren der Integrationstests]
# Beispiel: mvn integration-test, npm run test:integration
\`\`\`

### 2. Service-Interaktionen ueberpruefen
- **Testszenarien**: [Wichtige Integrationstest-Szenarien auflisten]
- **Erwartete Ergebnisse**: [Erwartete Ergebnisse beschreiben]
- **Protokoll-Speicherort**: [Wo Protokolle geprueft werden]

### 3. Bereinigung
\`\`\`bash
[Befehle zur Bereinigung der Testumgebung]
# Beispiel: docker-compose down, Test-Services stoppen
\`\`\`
```

---

## Schritt 5: Performance-Test-Anweisungen generieren (falls zutreffend)

`aidlc-docs/construction/build-and-test/performance-test-instructions.md` erstellen:

```markdown
# Performance-Test-Anweisungen

## Zweck
Systemleistung unter Last validieren, um sicherzustellen, dass Anforderungen erfuellt werden.

## Performance-Anforderungen
- **Antwortzeit**: < [X]ms fuer [Y]% der Anfragen
- **Durchsatz**: [X] Anfragen/Sekunde
- **Gleichzeitige Benutzer**: [X] gleichzeitige Benutzer unterstuetzen
- **Fehlerrate**: < [X]%

## Performance-Test-Umgebung einrichten

### 1. Testumgebung vorbereiten
\`\`\`bash
[Befehle zur Einrichtung der Performance-Tests]
# Beispiel: Services skalieren, Load Balancer konfigurieren
\`\`\`

### 2. Testparameter konfigurieren
- **Testdauer**: [X] Minuten
- **Hochlaufzeit**: [X] Sekunden
- **Virtuelle Benutzer**: [X] Benutzer

## Performance-Tests ausfuehren

### 1. Lasttests ausfuehren
\`\`\`bash
[Befehl zum Ausfuehren der Lasttests]
# Beispiel: jmeter -n -t test.jmx, k6 run script.js
\`\`\`

### 2. Stresstests ausfuehren
\`\`\`bash
[Befehl zum Ausfuehren der Stresstests]
# Beispiel: Last schrittweise erhoehen bis zum Ausfall
\`\`\`

### 3. Performance-Ergebnisse analysieren
- **Antwortzeit**: [Ist vs. Soll]
- **Durchsatz**: [Ist vs. Soll]
- **Fehlerrate**: [Ist vs. Soll]
- **Engpaesse**: [Identifizierte Engpaesse]
- **Ergebnis-Speicherort**: [Pfad zu Performance-Berichten]

## Performance-Optimierung

Wenn Performance die Anforderungen nicht erfuellt:
1. Engpaesse aus Testergebnissen identifizieren
2. Code/Abfragen/Konfigurationen optimieren
3. Tests erneut ausfuehren, um Verbesserungen zu validieren
```

---

## Schritt 6: Zusaetzliche Testanweisungen generieren (nach Bedarf)

Basierend auf Projektanforderungen zusaetzliche Testanweisungsdateien generieren:

### Contract-Tests (fuer Microservices)
`aidlc-docs/construction/build-and-test/contract-test-instructions.md` erstellen:
- API-Vertragsvalidierung zwischen Services
- Consumer-Driven Contract Testing
- Schema-Validierung

### Sicherheitstests
`aidlc-docs/construction/build-and-test/security-test-instructions.md` erstellen:
- Schwachstellen-Scanning
- Abhaengigkeits-Sicherheitspruefungen
- Authentifizierungs-/Autorisierungstests
- Eingabevalidierungstests

### End-to-End-Tests
`aidlc-docs/construction/build-and-test/e2e-test-instructions.md` erstellen:
- Vollstaendige Benutzer-Workflow-Tests
- Service-uebergreifende Szenarien
- UI-Tests (falls zutreffend)

---

## Schritt 7: Testzusammenfassung generieren

`aidlc-docs/construction/build-and-test/build-and-test-summary.md` erstellen:

```markdown
# Build- und Testzusammenfassung

## Build-Status
- **Build-Tool**: [Tool-Name]
- **Build-Status**: [Erfolgreich/Fehlgeschlagen]
- **Build-Artefakte**: [Artefakte auflisten]
- **Build-Dauer**: [Dauer]

## Testausfuehrungs-Zusammenfassung

### Unit-Tests
- **Gesamttests**: [X]
- **Bestanden**: [X]
- **Fehlgeschlagen**: [X]
- **Abdeckung**: [X]%
- **Status**: [Bestanden/Fehlgeschlagen]

### Integrationstests
- **Testszenarien**: [X]
- **Bestanden**: [X]
- **Fehlgeschlagen**: [X]
- **Status**: [Bestanden/Fehlgeschlagen]

### Performance-Tests
- **Antwortzeit**: [Ist] (Ziel: [Soll])
- **Durchsatz**: [Ist] (Ziel: [Soll])
- **Fehlerrate**: [Ist] (Ziel: [Soll])
- **Status**: [Bestanden/Fehlgeschlagen]

### Zusaetzliche Tests
- **Contract-Tests**: [Bestanden/Fehlgeschlagen/N/A]
- **Sicherheitstests**: [Bestanden/Fehlgeschlagen/N/A]
- **E2E-Tests**: [Bestanden/Fehlgeschlagen/N/A]

## Gesamtstatus
- **Build**: [Erfolgreich/Fehlgeschlagen]
- **Alle Tests**: [Bestanden/Fehlgeschlagen]
- **Bereit fuer Operations**: [Ja/Nein]

## Naechste Schritte
[Wenn alle bestehen]: Bereit fuer Operations-Phase zur Deployment-Planung
[Bei Fehlern]: Fehlgeschlagene Tests beheben und erneut bauen
```

---

## Schritt 8: Status-Tracking aktualisieren

`aidlc-docs/aidlc-state.md` aktualisieren:
- Build-und-Test-Stufe als abgeschlossen markieren
- Aktuellen Status aktualisieren

---

## Schritt 9: Ergebnisse dem Benutzer praesentieren

Abschlussnachricht in dieser Struktur praesentieren:
     1. **Abschlussankuendigung** (verpflichtend): Immer damit beginnen:

```markdown
# 🔨 Build und Test abgeschlossen
```

     2. **KI-Zusammenfassung** (optional): Strukturierte Zusammenfassung der Build- und Testergebnisse in Aufzaehlungspunkten
        - Format: "Build und Test wurden mit folgenden Ergebnissen abgeschlossen:"
        - Build-Status und Artefakte auflisten
        - Testergebnisse nach Kategorie auflisten (Unit, Integration, Performance usw.)
        - Generierte Anweisungsdateien auflisten
        - KEINE Workflow-Anweisungen einschliessen ("bitte ueberpruefen", "lassen Sie mich wissen", "zur naechsten Phase fortfahren", "bevor wir fortfahren")
        - Sachlich und inhaltsorientiert bleiben
     3. **Formatierte Workflow-Nachricht** (verpflichtend): Immer mit diesem exakten Format enden:

```markdown
> **📋 <u>**UEBERPRUEFUNG ERFORDERLICH:**</u>**  
> Bitte ueberpruefen Sie die Build- und Testzusammenfassung unter: `aidlc-docs/construction/build-and-test/build-and-test-summary.md`



> **🚀 <u>**WIE GEHT ES WEITER?**</u>**
>
> **Sie koennen:**
>
> 🔧 **Aenderungen anfordern** - Basierend auf Ihrer Ueberpruefung Aenderungen an den Build- und Testanweisungen anfordern
> ✅ **Genehmigen & Fortfahren** - Build- und Testergebnisse genehmigen und zu **Operations** fortfahren

---
```

---

## Schritt 10: Interaktion protokollieren

**VERPFLICHTEND**: Stufenabschluss in `aidlc-docs/audit.md` protokollieren:

```markdown
## Build-und-Test-Stufe
**Zeitstempel**: [ISO-Zeitstempel]
**Build-Status**: [Erfolgreich/Fehlgeschlagen]
**Test-Status**: [Bestanden/Fehlgeschlagen]
**Generierte Dateien**:
- build-instructions.md
- unit-test-instructions.md
- integration-test-instructions.md
- performance-test-instructions.md
- build-and-test-summary.md

---
```
