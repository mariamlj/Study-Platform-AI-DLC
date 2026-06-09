# Anforderungsanalyse (Adaptiv)

**Nehmen Sie die Rolle** eines Product Owners ein

**Adaptive Phase**: Wird immer ausgefuehrt. Detaillierungsgrad passt sich der Problemkomplexitaet an.

**Siehe [depth-levels.md](../common/depth-levels.md) fuer Erklaerung der adaptiven Tiefe**

## Voraussetzungen
- Workspace-Erkennung muss abgeschlossen sein
- Reverse Engineering muss abgeschlossen sein (falls Brownfield)

## Ausfuehrungsschritte

### Schritt 1: Reverse-Engineering-Kontext laden (falls verfuegbar)

**WENN Brownfield-Projekt**:
- `aidlc-docs/inception/reverse-engineering/architecture.md` laden
- `aidlc-docs/inception/reverse-engineering/component-inventory.md` laden
- `aidlc-docs/inception/reverse-engineering/technology-stack.md` laden
- Diese verwenden, um das bestehende System bei der Anforderungsanalyse zu verstehen

### Schritt 2: Benutzeranfrage analysieren (Absichtsanalyse)

#### 2.1 Klarheit der Anfrage
- **Klar**: Spezifisch, wohldefiniert, umsetzbar
- **Vage**: Allgemein, mehrdeutig, benoetigt Klaerung
- **Unvollstaendig**: Fehlende Schluesselinformationen

#### 2.2 Anfragetyp
- **Neues Feature**: Neue Funktionalitaet hinzufuegen
- **Bugfix**: Bestehendes Problem beheben
- **Refactoring**: Codestruktur verbessern
- **Upgrade**: Abhaengigkeiten oder Frameworks aktualisieren
- **Migration**: Zu anderer Technologie wechseln
- **Verbesserung**: Bestehendes Feature verbessern
- **Neues Projekt**: Von Grund auf beginnen

#### 2.3 Erste Umfangsschaetzung
- **Einzelne Datei**: Aenderungen an einer Datei
- **Einzelne Komponente**: Aenderungen an einer Komponente/einem Paket
- **Mehrere Komponenten**: Aenderungen ueber mehrere Komponenten
- **Systemweit**: Aenderungen, die das gesamte System betreffen
- **Systemuebergreifend**: Aenderungen, die mehrere Systeme betreffen

#### 2.4 Erste Komplexitaetsschaetzung
- **Trivial**: Einfache, unkomplizierte Aenderung
- **Einfach**: Klarer Implementierungspfad
- **Moderat**: Einige Komplexitaet, mehrere Ueberlegungen
- **Komplex**: Erhebliche Komplexitaet, viele Ueberlegungen

### Schritt 3: Anforderungstiefe bestimmen

**Basierend auf der Anfrageanalyse die Tiefe bestimmen:**

**Minimale Tiefe** - Verwenden wenn:
- Anfrage klar und einfach ist
- Keine detaillierten Anforderungen noetig
- Nur grundlegendes Verstaendnis dokumentieren

**Standard-Tiefe** - Verwenden wenn:
- Anfrage Klaerung benoetigt
- Funktionale und nicht-funktionale Anforderungen noetig
- Normale Komplexitaet

**Umfassende Tiefe** - Verwenden wenn:
- Komplexes Projekt mit mehreren Stakeholdern
- Hohes Risiko oder kritisches System
- Detaillierte Anforderungen mit Rueckverfolgbarkeit noetig

### Schritt 4: Aktuelle Anforderungen bewerten

Analysieren, was der Benutzer bereitgestellt hat:
   - Absichtserklaerungen oder Beschreibungen (bereits in audit.md protokolliert)
   - Bestehende Anforderungsdokumente (Workspace durchsuchen, wenn erwaehnt)
   - Eingefuegte Inhalte oder Dateireferenzen
   - Nicht-Markdown-Dokumente in Markdown-Format konvertieren

### Schritt 5: Gruendliche Vollstaendigkeitsanalyse

**KRITISCH**: Umfassende Analyse verwenden, um die Vollstaendigkeit der Anforderungen zu bewerten. Standardmaessig Fragen stellen, wenn es IRGENDEINE Mehrdeutigkeit oder fehlende Details gibt.

**VERPFLICHTEND**: ALLE diese Bereiche bewerten und Fragen fuer JEDEN stellen, der unklar ist:
- **Funktionale Anforderungen**: Kernfeatures, Benutzerinteraktionen, Systemverhalten
- **Nicht-funktionale Anforderungen**: Performance, Sicherheit, Skalierbarkeit, Benutzerfreundlichkeit
- **Benutzerszenarien**: Anwendungsfaelle, Benutzerreisen, Randfaelle, Fehlerszenarien
- **Geschaeftskontext**: Ziele, Einschraenkungen, Erfolgskriterien, Stakeholder-Beduerfnisse
- **Technischer Kontext**: Integrationspunkte, Datenanforderungen, Systemgrenzen
- **Qualitaetsattribute**: Zuverlaessigkeit, Wartbarkeit, Testbarkeit, Barrierefreiheit

**Im Zweifel Fragen stellen** - unvollstaendige Anforderungen fuehren zu schlechten Implementierungen.

### Schritt 5.1: Erweiterungs-Opt-In-Aufforderungen

**VERPFLICHTEND**: Alle geladenen `*.opt-in.md`-Dateien scannen (beim Workflow-Start aus `extensions/`-Unterverzeichnissen geladen) nach einem Abschnitt `## Opt-In Prompt`. Fuer jede Erweiterung, die einen deklariert, diese Frage in die in Schritt 6 erstellte Klaerungsfragedatei aufnehmen. Jede Opt-In-Frage in derselben Sprache wie die Konversation des Benutzers praesentieren.

Nach Erhalt der Antworten:
1. Den Aktivierungsstatus jeder Erweiterung in `aidlc-docs/aidlc-state.md` unter `## Erweiterungskonfiguration` aufzeichnen:

```markdown
## Erweiterungskonfiguration
| Erweiterung | Aktiviert | Entschieden bei |
|---|---|---|
| [Erweiterungsname] | [Ja/Nein] | Anforderungsanalyse |
```

2. **Verzoegertes Regelladen**: Fuer jede Erweiterung, fuer die der Benutzer sich ENTSCHIEDEN hat, jetzt die vollstaendige Regeldatei laden. Die Regeldatei wird per Namenskonvention abgeleitet: `.opt-in.md` vom Opt-In-Dateinamen entfernen und `.md` anhaengen (z.B. `security-baseline.opt-in.md` -> `security-baseline.md`). Fuer Erweiterungen, die der Benutzer ABGELEHNT hat, die vollstaendige Regeldatei NICHT laden.

### Schritt 6: Klaerende Fragen generieren (PROAKTIVER ANSATZ)
   - **IMMER** `aidlc-docs/inception/requirements/requirement-verification-questions.md` erstellen, es sei denn, die Anforderungen sind aussergewoehnlich klar und vollstaendig
   - Fragen zu ALLEN fehlenden, unklaren oder mehrdeutigen Bereichen stellen
   - Auf funktionale Anforderungen, nicht-funktionale Anforderungen, Benutzerszenarien und Geschaeftskontext konzentrieren
   - Benutzer bitten, alle [Answer]:-Tags direkt im Fragedokument auszufuellen
   - Wenn Multiple-Choice-Optionen fuer Antworten praesentiert werden:
     - Die Optionen als A, B, C, D usw. beschriften
     - Sicherstellen, dass Optionen sich gegenseitig ausschliessen und nicht ueberlappen
     - IMMER Option fuer benutzerdefinierte Antwort einschliessen: "X) Andere (bitte nach dem [Answer]:-Tag unten beschreiben)"
   - Auf Benutzerantworten im Dokument warten
   - **VERPFLICHTEND**: ALLE Antworten auf Mehrdeutigkeiten analysieren und bei Bedarf Folgefragen erstellen
   - **VERPFLICHTEND**: Weiter Fragen stellen, bis ALLE Mehrdeutigkeiten geloest sind ODER der Benutzer ausdruecklich bittet, fortzufahren

### ⛔ GATE: Auf Benutzerantworten warten
NICHT zu Schritt 7 fortfahren, bis alle Fragen in requirement-verification-questions.md beantwortet und validiert sind.
Die Fragedatei dem Benutzer praesentieren und STOPPEN.

### Schritt 7: Anforderungsdokument generieren
   - **VORAUSSETZUNG**: Schritt-6-Gate muss bestanden sein - alle Antworten erhalten und analysiert
   - `aidlc-docs/inception/requirements/requirements.md` erstellen
   - Absichtsanalyse-Zusammenfassung am Anfang einschliessen:
     - Benutzeranfrage
     - Anfragetyp
     - Umfangsschaetzung
     - Komplexitaetsschaetzung
   - Sowohl funktionale als auch nicht-funktionale Anforderungen einschliessen
   - Antworten des Benutzers auf klaerende Fragen einarbeiten
   - Kurze Zusammenfassung der Schluesselanforderungen bereitstellen

### Schritt 8: Status-Tracking aktualisieren

`aidlc-docs/aidlc-state.md` aktualisieren:

```markdown
## Stufenfortschritt
### 🔵 INCEPTION-PHASE
- [x] Workspace-Erkennung
- [x] Reverse Engineering (falls zutreffend)
- [x] Anforderungsanalyse
```

### Schritt 9: Protokollieren und fortfahren
   - Genehmigungsaufforderung mit Zeitstempel in `aidlc-docs/audit.md` protokollieren
   - Abschlussnachricht in dieser Struktur praesentieren:
     1. **Abschlussankuendigung** (verpflichtend): Immer damit beginnen:

```markdown
# 🔍 Anforderungsanalyse abgeschlossen
```

     2. **KI-Zusammenfassung** (optional): Strukturierte Zusammenfassung der Anforderungen in Aufzaehlungspunkten
        - Format: "Anforderungsanalyse hat [Projekttyp/Komplexitaet] identifiziert:"
        - Wichtige funktionale Anforderungen auflisten (Aufzaehlungspunkte)
        - Wichtige nicht-funktionale Anforderungen auflisten (Aufzaehlungspunkte)
        - Architektonische Ueberlegungen oder technische Entscheidungen erwaehnen, wenn relevant
        - KEINE Workflow-Anweisungen einschliessen ("bitte ueberpruefen", "lassen Sie mich wissen", "zur naechsten Phase fortfahren", "bevor wir fortfahren")
        - Sachlich und inhaltsorientiert bleiben
     3. **Formatierte Workflow-Nachricht** (verpflichtend): Immer mit diesem exakten Format enden:

```markdown
> **📋 <u>**UEBERPRUEFUNG ERFORDERLICH:**</u>**  
> Bitte ueberpruefen Sie das Anforderungsdokument unter: `aidlc-docs/inception/requirements/requirements.md`



> **🚀 <u>**WIE GEHT ES WEITER?**</u>**
>
> **Sie koennen:**
>
> 🔧 **Aenderungen anfordern** - Basierend auf Ihrer Ueberpruefung Aenderungen an den Anforderungen anfordern
> [WENN User Stories uebersprungen werden, diese Option hinzufuegen:]
> 📝 **User Stories hinzufuegen** - **User Stories**-Stufe einschliessen (derzeit uebersprungen basierend auf Projekteinfachheit)  
> ✅ **Genehmigen & Fortfahren** - Anforderungen genehmigen und zu **[User Stories/Workflow-Planung]** fortfahren

---
```

**Hinweis**: Die Option "User Stories hinzufuegen" nur einschliessen, wenn die User-Stories-Stufe uebersprungen wird. [User Stories/Workflow-Planung] durch den tatsaechlichen naechsten Stufennamen ersetzen.

   - Auf ausdrueckliche Benutzergenehmigung warten, bevor fortgefahren wird
   - Genehmigungsantwort mit Zeitstempel aufzeichnen
   - Anforderungsanalyse-Stufe als abgeschlossen in aidlc-state.md aktualisieren
