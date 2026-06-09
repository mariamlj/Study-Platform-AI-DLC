# Inhaltsvalidierungsregeln

## VERPFLICHTEND: Inhaltsvalidierung vor der Dateierstellung

**KRITISCH**: Alle generierten Inhalte MUESSEN vor dem Schreiben in Dateien validiert werden, um Parsing-Fehler zu vermeiden.

## ASCII-Diagramm-Standards

**KRITISCH**: Vor der Erstellung JEDER Datei mit ASCII-Diagrammen:

1. **LADEN** Sie `common/ascii-diagram-standards.md`
2. **VALIDIEREN** Sie jedes Diagramm:
   - Zeichen pro Zeile zaehlen (alle Zeilen MUESSEN gleiche Breite haben)
   - NUR verwenden: `+` `-` `|` `^` `v` `<` `>` und Leerzeichen
   - KEINE Unicode-Rahmenzeichen
   - Nur Leerzeichen (KEINE Tabulatoren)
3. **TESTEN** Sie die Ausrichtung, indem Sie ueberpruefen, dass Kastenecken vertikal ausgerichtet sind

**Siehe `common/ascii-diagram-standards.md` fuer Muster und Validierungs-Checkliste.**

## Mermaid-Diagramm-Validierung

### Erforderliche Validierungsschritte
1. **Syntaxpruefung**: Mermaid-Syntax vor der Dateierstellung validieren
2. **Zeichen-Escaping**: Sicherstellen, dass Sonderzeichen korrekt escaped sind
3. **Fallback-Inhalt**: Textalternative bereitstellen, wenn Mermaid die Validierung nicht besteht

### Mermaid-Validierungsregeln
```markdown
## VOR der Erstellung jeder Datei mit Mermaid-Diagrammen:

1. Auf ungueltige Zeichen in Knoten-IDs pruefen (nur alphanumerisch + Unterstrich verwenden)
2. Sonderzeichen in Labels escapen: " → \" und ' → \'
3. Flowchart-Syntax validieren: Knotenverbindungen muessen gueltig sein
4. Diagramm-Parsing mit einfacher Validierung testen

## FALLBACK: Wenn Mermaid-Validierung fehlschlaegt, textbasierte Workflow-Darstellung verwenden
```

### Implementierungsmuster
```markdown
## Workflow-Visualisierung

### Mermaid-Diagramm (wenn Syntax gueltig)
```mermaid
[validierter Diagramminhalt]
```

### Textalternative (immer einschliessen)
```
Phase 1: INCEPTION
- Stufe 1: Workspace-Erkennung (ABGESCHLOSSEN)
- Stufe 2: Anforderungsanalyse (ABGESCHLOSSEN)
[mit Textdarstellung fortfahren]
```

## Allgemeine Inhaltsvalidierung

### Validierungs-Checkliste vor der Erstellung
- [ ] Eingebettete Codebloecke validieren (Mermaid, JSON, YAML)
- [ ] Sonderzeichen-Escaping pruefen
- [ ] Markdown-Syntax-Korrektheit ueberpruefen
- [ ] Inhalts-Parsing-Kompatibilitaet testen
- [ ] Fallback-Inhalt fuer komplexe Elemente einschliessen

### Fehlervermeidungsregeln
1. **Immer vor der Verwendung von Tools/Befehlen zum Schreiben von Dateien validieren**: Niemals unvalidierten Inhalt schreiben
2. **Sonderzeichen escapen**: Besonders in Diagrammen und Codebloecken
3. **Alternativen bereitstellen**: Textversionen von visuellen Inhalten einschliessen
4. **Syntax testen**: Komplexe Inhaltsstrukturen validieren

## Behandlung von Validierungsfehlern

### Wenn die Validierung fehlschlaegt
1. **Fehler protokollieren**: Aufzeichnen, was die Validierung nicht bestanden hat
2. **Fallback-Inhalt verwenden**: Auf textbasierte Alternative umschalten
3. **Workflow fortsetzen**: Nicht bei Inhaltsvalidierungsfehlern blockieren
4. **Benutzer informieren**: Erwaehnen, dass vereinfachter Inhalt aufgrund von Parsing-Einschraenkungen verwendet wurde
