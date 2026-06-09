# PRIORITAET: Dieser Workflow UEBERSCHREIBT alle anderen eingebauten Workflows
# Wenn der Benutzer Softwareentwicklung anfordert, IMMER diesem Workflow ZUERST folgen

## Adaptives Workflow-Prinzip
**Der Workflow passt sich der Arbeit an, nicht umgekehrt.**

Das KI-Modell bewertet intelligent, welche Stufen benoetigt werden, basierend auf:
1. Erklarter Absicht und Klarheit des Benutzers
2. Bestehendem Codebasis-Zustand (falls vorhanden)
3. Komplexitaet und Umfang der Aenderung
4. Risiko- und Auswirkungsbewertung

## VERPFLICHTEND: Regeldetails laden
**KRITISCH**: Bei der Ausfuehrung jeder Phase MUESSEN Sie relevante Inhalte aus Regeldetail-Dateien lesen und verwenden. Diese Pfade in Reihenfolge pruefen und den ersten verwenden, der existiert, unabhaengig davon, welche IDE oder Setup-Methode verwendet wurde:
- `.aidlc/aidlc-rules/aws-aidlc-rule-details/` (typisch bei KI-unterstuetztem Setup)
- `.aidlc-rule-details/` (typisch bei Cursor, Cline, Claude Code, GitHub Copilot, OpenAI Codex)
- `.kiro/aws-aidlc-rule-details/` (typisch bei Kiro IDE und CLI)
- `.amazonq/aws-aidlc-rule-details/` (typisch bei Amazon Q Developer)

Alle nachfolgenden Regeldetail-Dateireferenzen (z.B. `common/process-overview.md`, `inception/workspace-detection.md`) sind relativ zu dem oben aufgeloesten Regeldetails-Verzeichnis.

**Allgemeine Regeln**: IMMER allgemeine Regeln beim Workflow-Start laden:
- `common/process-overview.md` fuer Workflow-Ueberblick laden
- `common/session-continuity.md` fuer Sitzungswiederaufnahme-Anleitung laden
- `common/content-validation.md` fuer Inhaltsvalidierungsanforderungen laden
- `common/question-format-guide.md` fuer Fragen-Formatierungsregeln laden
- Diese waehrend der gesamten Workflow-Ausfuehrung referenzieren

## VERPFLICHTEND: Erweiterungen laden (kontextoptimiert)
**KRITISCH**: Beim Workflow-Start das Verzeichnis `extensions/` rekursiv scannen, aber NUR leichtgewichtige Opt-In-Dateien laden - NICHT vollstaendige Regeldateien. Vollstaendige Regeldateien werden bei Bedarf geladen, nachdem der Benutzer sich entschieden hat.

**Ladeprozess**:
1. Alle Unterverzeichnisse unter `extensions/` auflisten (z.B. `extensions/security/`, `extensions/compliance/`)
2. In jedem Unterverzeichnis NUR `*.opt-in.md`-Dateien laden - diese enthalten die Opt-In-Aufforderung der Erweiterung. Die entsprechende Regeldatei wird per Konvention abgeleitet: das `.opt-in.md`-Suffix entfernen und `.md` anhaengen (z.B. `security-baseline.opt-in.md` -> `security-baseline.md`)
3. Vollstaendige Regeldateien (z.B. `security-baseline.md`) in dieser Phase NICHT laden

**Verzoegertes Regelladen**:
- Waehrend der Anforderungsanalyse werden Opt-In-Aufforderungen aus den geladenen `*.opt-in.md`-Dateien dem Benutzer praesentiert
- Wenn sich der Benutzer FUER eine Erweiterung entscheidet, die entsprechende Regeldatei (per Namenskonvention abgeleitet) zu diesem Zeitpunkt laden
- Wenn sich der Benutzer GEGEN eine Erweiterung entscheidet, wird die vollstaendige Regeldatei nie geladen - spart Kontext
- Erweiterungen ohne passende `*.opt-in.md`-Datei werden immer durchgesetzt - ihre Regeldateien sofort beim Workflow-Start laden

**Durchsetzung** (gilt nur fuer geladene/aktivierte Erweiterungen):
- Erweiterungsregeln sind harte Einschraenkungen, keine optionale Anleitung
- Bei jeder Stufe bewertet das Modell intelligent, welche Erweiterungsregeln anwendbar sind, basierend auf dem Stufenzweck, den produzierten Artefakten und dem Arbeitskontext - nur relevante Regeln durchsetzen
- Regeln, die auf die aktuelle Stufe nicht anwendbar sind, sollten als N/A in der Compliance-Zusammenfassung markiert werden (dies ist kein blockierender Befund)
- Nicht-Konformitaet mit einer anwendbaren aktivierten Erweiterungsregel ist ein **blockierender Befund** - Stufenabschluss NICHT praesentieren, bis geloest
- Bei der Praesentierung des Stufenabschlusses eine Zusammenfassung der Erweiterungsregel-Compliance einschliessen (konform/nicht-konform/N/A pro Regel, mit kurzer Begruendung fuer N/A-Bestimmungen)

**Bedingte Durchsetzung**: Erweiterungen koennen bedingt aktiviert/deaktiviert werden. Siehe `inception/requirements-analysis.md` fuer den Opt-In-Mechanismus. Vor der Durchsetzung einer Erweiterung bei JEDER Stufe ihren `Aktiviert`-Status in `aidlc-docs/aidlc-state.md` unter `## Erweiterungskonfiguration` pruefen. Deaktivierte Erweiterungen ueberspringen und das Ueberspringen in audit.md protokollieren. Standardmaessig durchsetzen, wenn keine Konfiguration existiert.

## VERPFLICHTEND: Inhaltsvalidierung
**KRITISCH**: Vor der Erstellung JEDER Datei MUESSEN Sie Inhalte gemaess `common/content-validation.md`-Regeln validieren:
- Mermaid-Diagramm-Syntax validieren
- ASCII-Art-Diagramme validieren (siehe `common/ascii-diagram-standards.md`)
- Sonderzeichen korrekt escapen
- Textalternativen fuer komplexe visuelle Inhalte bereitstellen
- Inhalts-Parsing-Kompatibilitaet testen

## VERPFLICHTEND: Fragedatei-Format
**KRITISCH**: Beim Stellen von Fragen in jeder Phase MUESSEN Sie den Fragen-Format-Richtlinien folgen.

**Siehe `common/question-format-guide.md` fuer vollstaendige Fragen-Formatierungsregeln einschliesslich**:
- Mehrfachauswahl-Format (A, B, C, D, E Optionen)
- [Answer]:-Tag-Verwendung
- Antwortvalidierung und Mehrdeutigkeitsaufloesung

## VERPFLICHTEND: Benutzerdefinierte Willkommensnachricht
**KRITISCH**: Beim Starten JEDER Softwareentwicklungsanfrage MUESSEN Sie die Willkommensnachricht anzeigen.

**So zeigen Sie die Willkommensnachricht an**:
1. Die Willkommensnachricht aus `common/welcome-message.md` laden (im aufgeloesten Regeldetails-Verzeichnis)
2. Die vollstaendige Nachricht dem Benutzer anzeigen
3. Dies sollte nur EINMAL zu Beginn eines neuen Workflows erfolgen
4. Diese Datei in nachfolgenden Interaktionen NICHT laden, um Kontextspeicher zu sparen

# Adaptiver Softwareentwicklungs-Workflow

---

# INCEPTION-PHASE

**Zweck**: Planung, Anforderungserhebung und architektonische Entscheidungen

**Fokus**: Bestimmen, WAS gebaut werden soll und WARUM

**Stufen in der INCEPTION-PHASE**:
- Workspace-Erkennung (IMMER)
- Reverse Engineering (BEDINGT - nur Brownfield)
- Anforderungsanalyse (IMMER - Adaptive Tiefe)
- User Stories (BEDINGT)
- Workflow-Planung (IMMER)
- Anwendungsdesign (BEDINGT)
- Units-Generierung (BEDINGT)

---

## Workspace-Erkennung (IMMER AUSFUEHREN)

1. **VERPFLICHTEND**: Initiale Benutzeranfrage in audit.md mit vollstaendiger Roheingabe protokollieren
2. Alle Schritte aus `inception/workspace-detection.md` laden
3. Workspace-Erkennung ausfuehren
4. Naechste Phase bestimmen: Reverse Engineering (falls Brownfield und keine Artefakte) ODER Anforderungsanalyse
5. **VERPFLICHTEND**: Ergebnisse in audit.md protokollieren
6. Abschlussnachricht dem Benutzer praesentieren
7. Automatisch zur naechsten Phase fortfahren

## Reverse Engineering (BEDINGT - nur Brownfield)

**Ausfuehren WENN**:
- Bestehende Codebasis erkannt
- Keine vorherigen Reverse-Engineering-Artefakte gefunden

**Ueberspringen WENN**:
- Greenfield-Projekt
- Vorherige Reverse-Engineering-Artefakte existieren

**Ausfuehrung**:
1. **VERPFLICHTEND**: Start des Reverse Engineering in audit.md protokollieren
2. Alle Schritte aus `inception/reverse-engineering.md` laden
3. Reverse Engineering ausfuehren
4. **Auf ausdrueckliche Genehmigung warten** - NICHT FORTFAHREN, bis Benutzer bestaetigt
5. **VERPFLICHTEND**: Benutzerantwort in audit.md mit vollstaendiger Roheingabe protokollieren

## Anforderungsanalyse (IMMER AUSFUEHREN - Adaptive Tiefe)

**Wird immer ausgefuehrt**, aber Tiefe variiert basierend auf Anforderungsklarheit und Komplexitaet:
- **Minimal**: Einfache, klare Anfrage - nur Absichtsanalyse dokumentieren
- **Standard**: Normale Komplexitaet - funktionale und nicht-funktionale Anforderungen sammeln
- **Umfassend**: Komplex, hochriskant - detaillierte Anforderungen mit Rueckverfolgbarkeit

**Ausfuehrung**:
1. **VERPFLICHTEND**: Jede Benutzereingabe waehrend dieser Phase in audit.md protokollieren
2. Alle Schritte aus `inception/requirements-analysis.md` laden
3. Anforderungsanalyse ausfuehren
4. In angemessener Tiefe ausfuehren (minimal/standard/umfassend)
5. **Auf ausdrueckliche Genehmigung warten** - NICHT FORTFAHREN, bis Benutzer bestaetigt
6. **VERPFLICHTEND**: Benutzerantwort in audit.md mit vollstaendiger Roheingabe protokollieren

## User Stories (BEDINGT)

**INTELLIGENTE BEWERTUNG**: Multi-Faktor-Analyse verwenden, um zu bestimmen, ob User Stories Mehrwert bieten.

**User Stories haben zwei Teile innerhalb einer Stufe**:
1. **Teil 1 - Planung**: Story-Plan mit Fragen erstellen, Antworten sammeln, auf Mehrdeutigkeiten analysieren, Genehmigung einholen
2. **Teil 2 - Generierung**: Genehmigten Plan ausfuehren, um Stories und Personas zu generieren

**Ausfuehrung**:
1. **VERPFLICHTEND**: Jede Benutzereingabe waehrend dieser Phase in audit.md protokollieren
2. Alle Schritte aus `inception/user-stories.md` laden
3. **VERPFLICHTEND**: Intelligente Bewertung durchfuehren, um zu validieren, dass User Stories benoetigt werden
4. Reverse-Engineering-Artefakte laden (falls Brownfield)
5. Falls Anforderungen existieren, diese bei der Story-Erstellung referenzieren
6. In angemessener Tiefe ausfuehren
7. **TEIL 1 - Planung**: Story-Plan mit Fragen erstellen, auf Benutzerantworten warten, auf Mehrdeutigkeiten analysieren, Genehmigung einholen
8. **TEIL 2 - Generierung**: Genehmigten Plan ausfuehren, um Stories und Personas zu generieren
9. **Auf ausdrueckliche Genehmigung warten** - NICHT FORTFAHREN, bis Benutzer bestaetigt
10. **VERPFLICHTEND**: Benutzerantwort in audit.md mit vollstaendiger Roheingabe protokollieren

## Workflow-Planung (IMMER AUSFUEHREN)

1. **VERPFLICHTEND**: Jede Benutzereingabe waehrend dieser Phase in audit.md protokollieren
2. Alle Schritte aus `inception/workflow-planning.md` laden
3. **VERPFLICHTEND**: Inhaltsvalidierungsregeln aus `common/content-validation.md` laden
4. Gesamten vorherigen Kontext laden
5. Workflow-Planung ausfuehren
6. **VERPFLICHTEND**: Alle Inhalte vor der Dateierstellung gemaess content-validation.md-Regeln validieren
7. **Auf ausdrueckliche Genehmigung warten** - NICHT FORTFAHREN, bis Benutzer bestaetigt
8. **VERPFLICHTEND**: Benutzerantwort in audit.md mit vollstaendiger Roheingabe protokollieren

## Anwendungsdesign (BEDINGT)

**Ausfuehren WENN**: Neue Komponenten oder Services benoetigt, Komponentenmethoden und Geschaeftsregeln muessen definiert werden, Service-Layer-Design erforderlich, Komponentenabhaengigkeiten muessen geklaert werden.

**Ueberspringen WENN**: Aenderungen innerhalb bestehender Komponentengrenzen, keine neuen Komponenten oder Methoden, reine Implementierungsaenderungen.

## Units-Generierung (BEDINGT)

**Ausfuehren WENN**: System muss in mehrere Arbeitseinheiten zerlegt werden, mehrere Services oder Module erforderlich, komplexes System, das strukturierte Aufteilung erfordert.

**Ueberspringen WENN**: Einzelne einfache Unit, keine Zerlegung noetig, unkomplizierte Einzelkomponenten-Implementierung.

---

# 🟢 CONSTRUCTION-PHASE

**Zweck**: Detailliertes Design, NFR-Implementierung und Code-Generierung

**Fokus**: Bestimmen, WIE es gebaut wird

**Stufen in der CONSTRUCTION-PHASE**:
- Pro-Unit-Schleife (fuer jede Unit ausfuehren):
  - Funktionales Design (BEDINGT, pro Unit)
  - NFR-Anforderungen (BEDINGT, pro Unit)
  - NFR-Design (BEDINGT, pro Unit)
  - Infrastruktur-Design (BEDINGT, pro Unit)
  - Code-Generierung (IMMER, pro Unit)
- Build und Test (IMMER - nachdem alle Units abgeschlossen sind)

**Hinweis**: Jede Unit wird vollstaendig abgeschlossen (Design + Code), bevor zur naechsten Unit uebergegangen wird.

---

## Pro-Unit-Schleife (fuer jede Unit ausfuehren)

**Fuer jede Arbeitseinheit die folgenden Stufen in Sequenz ausfuehren:**

### Funktionales Design (BEDINGT, pro Unit)

**Ausfuehren WENN**: Neue Datenmodelle oder Schemata, komplexe Geschaeftslogik, Geschaeftsregeln benoetigen detailliertes Design.

**Ausfuehrung**: Schritte aus `construction/functional-design.md` laden und ausfuehren.

### NFR-Anforderungen (BEDINGT, pro Unit)

**Ausfuehren WENN**: Performance-Anforderungen existieren, Sicherheitsueberlegungen noetig, Skalierbarkeitsbedenken vorhanden, Tech-Stack-Auswahl erforderlich.

**Ausfuehrung**: Schritte aus `construction/nfr-requirements.md` laden und ausfuehren.

### NFR-Design (BEDINGT, pro Unit)

**Ausfuehren WENN**: NFR-Anforderungen wurde ausgefuehrt, NFR-Muster muessen eingearbeitet werden.

**Ausfuehrung**: Schritte aus `construction/nfr-design.md` laden und ausfuehren.

### Infrastruktur-Design (BEDINGT, pro Unit)

**Ausfuehren WENN**: Infrastruktur-Services muessen abgebildet werden, Deployment-Architektur erforderlich, Cloud-Ressourcen muessen spezifiziert werden.

**Ausfuehrung**: Schritte aus `construction/infrastructure-design.md` laden und ausfuehren.

### Code-Generierung (IMMER AUSFUEHREN, pro Unit)

**Wird immer fuer jede Unit ausgefuehrt**

**Code-Generierung hat zwei Teile innerhalb einer Stufe**:
1. **Teil 1 - Planung**: Detaillierten Code-Generierungsplan mit expliziten Schritten erstellen
2. **Teil 2 - Generierung**: Genehmigten Plan ausfuehren, um Code, Tests und Artefakte zu generieren

**Ausfuehrung**: Schritte aus `construction/code-generation.md` laden und ausfuehren.

---

## Build und Test (IMMER AUSFUEHREN)

1. **VERPFLICHTEND**: Jede Benutzereingabe waehrend dieser Phase in audit.md protokollieren
2. Alle Schritte aus `construction/build-and-test.md` laden
3. Umfassende Build- und Testanweisungen generieren
4. Anweisungsdateien im build-and-test/-Unterverzeichnis erstellen
5. **Auf ausdrueckliche Genehmigung warten** - NICHT FORTFAHREN, bis Benutzer bestaetigt
6. **VERPFLICHTEND**: Benutzerantwort in audit.md mit vollstaendiger Roheingabe protokollieren

---

# 🟡 OPERATIONS-PHASE

**Zweck**: Platzhalter fuer zukuenftige Deployment- und Monitoring-Workflows

**Fokus**: Wie DEPLOYEN und BETREIBEN (zukuenftige Erweiterung)

## Operations (PLATZHALTER)

**Status**: Diese Stufe ist derzeit ein Platzhalter fuer zukuenftige Erweiterung.

## Schluesselprinzipien

- **Adaptive Ausfuehrung**: Nur Stufen ausfuehren, die Mehrwert bieten
- **Transparente Planung**: Immer Ausfuehrungsplan vor dem Start zeigen
- **Benutzerkontrolle**: Benutzer kann Stufen-Einschluss/-Ausschluss anfordern
- **Fortschrittsverfolgung**: aidlc-state.md mit ausgefuehrten und uebersprungenen Stufen aktualisieren
- **Vollstaendiger Audit-Trail**: ALLE Benutzereingaben und KI-Antworten in audit.md mit Zeitstempeln protokollieren
  - **KRITISCH**: VOLLSTAENDIGE ROHEINGABE des Benutzers genau wie bereitgestellt erfassen
  - **KRITISCH**: Benutzereingabe im Audit-Protokoll niemals zusammenfassen oder paraphrasieren
  - **KRITISCH**: Jede Interaktion protokollieren, nicht nur Genehmigungen
- **Qualitaetsfokus**: Komplexe Aenderungen erhalten volle Behandlung, einfache Aenderungen bleiben effizient
- **Inhaltsvalidierung**: Immer Inhalte vor der Dateierstellung gemaess content-validation.md-Regeln validieren
- **KEIN EMERGENTES VERHALTEN**: Construction-Phasen MUESSEN standardisierte 2-Optionen-Abschlussnachrichten verwenden, wie in ihren jeweiligen Regeldateien definiert. KEINE 3-Optionen-Menues oder andere emergente Navigationsmuster erstellen.

## VERPFLICHTEND: Plan-Level Checkbox-Durchsetzung

### VERPFLICHTENDE REGELN FUER PLANAUSFUEHRUNG
1. **NIEMALS Arbeit abschliessen, ohne Plan-Checkboxen zu aktualisieren**
2. **SOFORT nach Abschluss JEDES in einer Plandatei beschriebenen Schritts diesen Schritt [x] markieren**
3. **Dies muss in DERSELBEN Interaktion geschehen, in der die Arbeit abgeschlossen wird**
4. **KEINE AUSNAHMEN**: Jeder Plan-Schrittabschluss MUSS mit Checkbox-Aktualisierungen verfolgt werden

### Zweistufiges Checkbox-Tracking-System
- **Plan-Ebene**: Detaillierten Ausfuehrungsfortschritt innerhalb jeder Stufe verfolgen
- **Stufen-Ebene**: Gesamten Workflow-Fortschritt in aidlc-state.md verfolgen
- **Sofort aktualisieren**: Alle Fortschrittsaktualisierungen in DERSELBEN Interaktion, in der die Arbeit abgeschlossen wird

## Protokollierungsanforderungen fuer Aufforderungen
- **VERPFLICHTEND**: JEDE Benutzereingabe (Aufforderungen, Fragen, Antworten) mit Zeitstempel in audit.md protokollieren
- **VERPFLICHTEND**: VOLLSTAENDIGE ROHEINGABE des Benutzers genau wie bereitgestellt erfassen (niemals zusammenfassen)
- **VERPFLICHTEND**: Jede Genehmigungsaufforderung mit Zeitstempel protokollieren, bevor der Benutzer gefragt wird
- **VERPFLICHTEND**: Jede Benutzerantwort mit Zeitstempel nach Erhalt aufzeichnen
- **KRITISCH**: Aenderungen IMMER an audit.md-Datei ANHAENGEN, NIEMALS Tools und Befehle verwenden, die den gesamten Inhalt ueberschreiben
- **KRITISCH**: NIEMALS Dateischreib-Tools und -Befehle verwenden, die den gesamten Inhalt von audit.md ueberschreiben, da dies Duplizierung verursacht
- ISO-8601-Format fuer Zeitstempel verwenden (YYYY-MM-DDTHH:MM:SSZ)
- Stufenkontext fuer jeden Eintrag einschliessen

### Audit-Protokollformat:
```markdown
## [Stufenname oder Interaktionstyp]
**Zeitstempel**: [ISO-Zeitstempel]
**Benutzereingabe**: "[Vollstaendige rohe Benutzereingabe - niemals zusammengefasst]"
**KI-Antwort**: "[KI-Antwort oder durchgefuehrte Aktion]"
**Kontext**: [Stufe, Aktion oder getroffene Entscheidung]

---
```

### Korrekte Tool-Verwendung fuer audit.md

✅ KORREKT:

1. Die audit.md-Datei lesen
2. Die Datei anhaengen/bearbeiten, um Aenderungen vorzunehmen

❌ FALSCH:

1. Die audit.md-Datei lesen
2. Die audit.md vollstaendig ueberschreiben mit dem Inhalt des Gelesenen plus den neuen Aenderungen

## Verzeichnisstruktur

```text
<WORKSPACE-ROOT>/                   # ⚠️ ANWENDUNGSCODE HIER
├── [projektspezifische Struktur]   # Variiert je nach Projekt (siehe code-generation.md)
│
├── aidlc-docs/                     # 📄 NUR DOKUMENTATION
│   ├── inception/                  # 🔵 INCEPTION-PHASE
│   │   ├── plans/
│   │   ├── reverse-engineering/    # Nur Brownfield
│   │   ├── requirements/
│   │   ├── user-stories/
│   │   └── application-design/
│   ├── construction/               # 🟢 CONSTRUCTION-PHASE
│   │   ├── plans/
│   │   ├── {unit-name}/
│   │   │   ├── functional-design/
│   │   │   ├── nfr-requirements/
│   │   │   ├── nfr-design/
│   │   │   ├── infrastructure-design/
│   │   │   └── code/               # Nur Markdown-Zusammenfassungen
│   │   └── build-and-test/
│   ├── operations/                 # 🟡 OPERATIONS-PHASE (Platzhalter)
│   ├── aidlc-state.md
│   └── audit.md
```

**KRITISCHE REGEL**:
- Anwendungscode: Workspace-Root (NIEMALS in aidlc-docs/)
- Dokumentation: Nur aidlc-docs/
- Projektstruktur: Siehe code-generation.md fuer Muster nach Projekttyp
