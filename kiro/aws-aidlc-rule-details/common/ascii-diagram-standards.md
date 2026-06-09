# ASCII-Diagramm-Standards

## VERPFLICHTEND: Nur grundlegendes ASCII verwenden

**KRITISCH**: Verwenden Sie IMMER grundlegende ASCII-Zeichen fuer Diagramme (maximale Kompatibilitaet).

### ✅ ERLAUBT: `+` `-` `|` `^` `v` `<` `>` und alphanumerischer Text

### ❌ VERBOTEN: Unicode-Rahmenzeichen
- NEIN: `┌` `─` `│` `└` `┐` `┘` `├` `┤` `┬` `┴` `┼` `▼` `▲` `►` `◄`
- Grund: Inkonsistente Darstellung ueber verschiedene Schriftarten/Plattformen

## Standard-ASCII-Diagrammmuster

### KRITISCH: Zeichenbreite-Regel
**Jede Zeile in einem Kasten MUSS EXAKT die gleiche Zeichenanzahl haben (einschliesslich Leerzeichen)**

✅ KORREKT (alle Zeilen = 67 Zeichen):
```
+---------------------------------------------------------------+
|                      Component Name                           |
|  Description text here                                        |
+---------------------------------------------------------------+
```

❌ FALSCH (inkonsistente Breiten):
```
+---------------------------------------------------------------+
|                      Component Name                           |
|  Description text here                                   |
+---------------------------------------------------------------+
```

### Kasten-Muster
```
+-----------------------------------------------------+
|                                                     |
|              Calculator Application                 |
|                                                     |
|  Provides basic arithmetic operations for users     |
|  through a web-based interface                      |
|                                                     |
+-----------------------------------------------------+
```

### Verschachtelte Kaesten
```
+-------------------------------------------------------+
|              Web Server (PHP Runtime)                 |
|  +-------------------------------------------------+  |
|  |  index.php (Monolithic Application)             |  |
|  |  +-------------------------------------------+  |  |
|  |  |  HTML Template (View Layer)               |  |  |
|  |  |  - Form rendering                         |  |  |
|  |  |  - Result display                         |  |  |
|  |  +-------------------------------------------+  |  |
|  +-------------------------------------------------+  |
+-------------------------------------------------------+
```

### Pfeile und Verbindungen
```
+----------+
|  Source  |
+----------+
     |
     | HTTP POST
     v
+----------+
|  Target  |
+----------+
```

### Horizontaler Fluss
```
+-------+     +-------+     +-------+
| Step1 | --> | Step2 | --> | Step3 |
+-------+     +-------+     +-------+
```

### Vertikaler Fluss mit Beschriftungen
```
User Action Flow:
    |
    v
+----------+
|  Input   |
+----------+
    |
    | validates
    v
+----------+
| Process  |
+----------+
    |
    | returns
    v
+----------+
|  Output  |
+----------+
```

## Validierung

Vor der Erstellung von Diagrammen:
- [ ] Nur grundlegendes ASCII: `+` `-` `|` `^` `v` `<` `>`
- [ ] Kein Unicode-Rahmenzeichnen
- [ ] Leerzeichen (keine Tabulatoren) fuer Ausrichtung
- [ ] Ecken verwenden `+`
- [ ] **ALLE Kastenzeilen gleiche Zeichenbreite** (Zeichen einschliesslich Leerzeichen zaehlen)
- [ ] Test: Ueberpruefen, dass Ecken vertikal in Monospace-Schrift ausgerichtet sind

## Alternative

Fuer komplexe Diagramme verwenden Sie Mermaid (siehe `content-validation.md`)
