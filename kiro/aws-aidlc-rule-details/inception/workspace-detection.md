# Workspace-Erkennung

**Zweck**: Workspace-Zustand bestimmen und auf bestehende AI-DLC-Projekte pruefen

## Schritt 1: Auf bestehendes AI-DLC-Projekt pruefen

Pruefen, ob `aidlc-docs/aidlc-state.md` existiert:
- **Wenn existiert**: Ab der letzten Phase fortsetzen (Kontext aus vorherigen Phasen laden)
- **Wenn nicht existiert**: Mit neuer Projektbewertung fortfahren

## Schritt 2: Workspace nach bestehendem Code scannen

**Bestimmen, ob der Workspace bestehenden Code hat:**
- Workspace nach Quellcode-Dateien scannen (.java, .py, .js, .ts, .jsx, .tsx, .kt, .kts, .scala, .groovy, .go, .rs, .rb, .php, .c, .h, .cpp, .hpp, .cc, .cs, .fs usw.)
- Nach Build-Dateien pruefen (pom.xml, package.json, build.gradle usw.)
- Nach Projektstruktur-Indikatoren suchen
- Workspace-Root-Verzeichnis identifizieren (NICHT aidlc-docs/)

**Ergebnisse aufzeichnen:**
```markdown
## Workspace-Zustand
- **Bestehender Code**: [Ja/Nein]
- **Programmiersprachen**: [Liste, falls gefunden]
- **Build-System**: [Maven/Gradle/npm/usw., falls gefunden]
- **Projektstruktur**: [Monolith/Microservices/Bibliothek/Leer]
- **Workspace-Root**: [Absoluter Pfad]
```

## Schritt 3: Naechste Phase bestimmen

**WENN Workspace leer ist (kein bestehender Code)**:
- Flag setzen: `brownfield = false`
- Naechste Phase: Anforderungsanalyse

**WENN Workspace bestehenden Code hat**:
- Flag setzen: `brownfield = true`
- Auf bestehende Reverse-Engineering-Artefakte in `aidlc-docs/inception/reverse-engineering/` pruefen
- **WENN Reverse-Engineering-Artefakte existieren**:
    - Pruefen, ob Artefakte veraltet sind (Artefakt-Zeitstempel mit letzter signifikanter Aenderung der Codebasis vergleichen)
    - **WENN Artefakte aktuell sind**: Laden, zur Anforderungsanalyse springen
    - **WENN Artefakte veraltet sind**: Naechste Phase ist Reverse Engineering (erneut ausfuehren, um Artefakte zu aktualisieren)
    - **WENN Benutzer ausdruecklich erneute Ausfuehrung anfordert**: Naechste Phase ist Reverse Engineering unabhaengig vom Alter
- **WENN keine Reverse-Engineering-Artefakte**: Naechste Phase ist Reverse Engineering

## Schritt 4: Initiale Statusdatei erstellen

`aidlc-docs/aidlc-state.md` erstellen:

```markdown
# AI-DLC Status-Tracking

## Projektinformationen
- **Projekttyp**: [Greenfield/Brownfield]
- **Startdatum**: [ISO-Zeitstempel]
- **Aktuelle Stufe**: INCEPTION - Workspace-Erkennung

## Workspace-Zustand
- **Bestehender Code**: [Ja/Nein]
- **Reverse Engineering erforderlich**: [Ja/Nein]
- **Workspace-Root**: [Absoluter Pfad]

## Code-Speicherort-Regeln
- **Anwendungscode**: Workspace-Root (NIEMALS in aidlc-docs/)
- **Dokumentation**: Nur aidlc-docs/
- **Strukturmuster**: Siehe code-generation.md Kritische Regeln

## Stufenfortschritt
[Wird im Verlauf des Workflows befuellt]
```

## Schritt 5: Abschlussnachricht praesentieren

**Fuer Brownfield-Projekte:**
```markdown
# 🔍 Workspace-Erkennung abgeschlossen

Ergebnisse der Workspace-Analyse:
* **Projekttyp**: Brownfield-Projekt
* [KI-generierte Zusammenfassung der Workspace-Ergebnisse in Aufzaehlungspunkten]
* **Naechster Schritt**: Fortfahren mit **Reverse Engineering** zur Analyse der bestehenden Codebasis...
```

**Fuer Greenfield-Projekte:**
```markdown
# 🔍 Workspace-Erkennung abgeschlossen

Ergebnisse der Workspace-Analyse:
* **Projekttyp**: Greenfield-Projekt
* **Naechster Schritt**: Fortfahren mit **Anforderungsanalyse**...
```

## Schritt 6: Automatisch fortfahren

- **Keine Benutzergenehmigung erforderlich** - dies ist nur informativ
- Automatisch zur naechsten Phase fortfahren:
  - **Brownfield**: Reverse Engineering (wenn keine bestehenden Artefakte) oder Anforderungsanalyse (wenn Artefakte existieren)
  - **Greenfield**: Anforderungsanalyse
