# NFR-Design

## Voraussetzungen
- NFR-Anforderungen muessen fuer die Unit abgeschlossen sein
- NFR-Anforderungsartefakte muessen verfuegbar sein
- Ausfuehrungsplan muss anzeigen, dass die NFR-Design-Stufe ausgefuehrt werden soll

## Ueberblick
NFR-Anforderungen in das Unit-Design unter Verwendung von Mustern und logischen Komponenten einarbeiten.

## Auszufuehrende Schritte

### Schritt 1: NFR-Anforderungen analysieren
- NFR-Anforderungen aus `aidlc-docs/construction/{unit-name}/nfr-requirements/` lesen
- Skalierbarkeits-, Performance-, Verfuegbarkeits-, Sicherheitsbeduerfnisse verstehen

### Schritt 2: NFR-Design-Plan erstellen
- Plan mit Checkboxen [] fuer NFR-Design generieren
- Fokus auf Design-Patterns und logische Komponenten
- Jeder Schritt sollte eine Checkbox [] haben

### Schritt 3: Kontextangemessene Fragen generieren
**ANWEISUNG**: Die NFR-Anforderungen gruendlich analysieren, um ALLE Bereiche zu identifizieren, in denen Klaerung die NFR-Design-Qualitaet verbessern wuerde. Proaktiv Fragen stellen, um umfassende nicht-funktionale Design-Abdeckung sicherzustellen.

**KRITISCH**: Standardmaessig Fragen stellen, wenn es IRGENDEINE Mehrdeutigkeit oder fehlende Details gibt, die die NFR-Design-Qualitaet beeinflussen koennten. Es ist besser, zu viele Fragen zu stellen, als falsche Annahmen ueber nicht-funktionale Muster zu treffen.

**VERPFLICHTEND**: ALLE der folgenden Kategorien bewerten, indem gezielte Fragen zu jeder gestellt werden. Fuer jede Kategorie die Anwendbarkeit basierend auf Nachweisen aus den NFR-Anforderungen bestimmen -- keine Kategorien ohne ausdrueckliche Begruendung ueberspringen:

- Fragen im [Answer]:-Tag-Format EINBETTEN
- Auf JEDE Mehrdeutigkeit, fehlende Informationen oder Bereiche konzentrieren, die Klaerung benoetigen
- Fragen generieren, wo immer Benutzereingabe Muster- und Komponentenentscheidungen verbessern wuerde
- **Im Zweifel die Frage stellen** - Ueberkonfidenz fuehrt zu schlechten nicht-funktionalen Designs

**Zu bewertende Fragenkategorien** (ALLE Kategorien beruecksichtigen):
- **Resilienzmuster** - Nach Fehlertoleranzzansatz, Wiederholungsstrategien und Erwartungen an Fehlerwiederherstellung fragen
- **Skalierbarkeitsmuster** - Nach Skalierungsmechanismen, Lastgrenzen und Wachstumsprognosen fragen
- **Performance-Muster** - Nach Optimierungsstrategie, Latenzzielen und Durchsatzanforderungen fragen
- **Sicherheitsmuster** - Nach Sicherheitsimplementierungsansatz, Bedrohungsmodell und Compliance-Einschraenkungen fragen
- **Logische Komponenten** - Nach Infrastrukturkomponenten (Warteschlangen, Caches, Circuit Breakers usw.) und deren Integrationsmuster fragen

### Schritt 4: Plan speichern
- Als `aidlc-docs/construction/plans/{unit-name}-nfr-design-plan.md` speichern
- Alle [Answer]:-Tags fuer Benutzereingabe einschliessen

### Schritt 5: Antworten sammeln und analysieren
- Warten, bis der Benutzer alle [Answer]:-Tags ausgefuellt hat
- Auf vage oder mehrdeutige Antworten ueberpruefen
- Bei Bedarf Folgefragen hinzufuegen

### Schritt 6: NFR-Design-Artefakte generieren
- `aidlc-docs/construction/{unit-name}/nfr-design/nfr-design-patterns.md` erstellen
- `aidlc-docs/construction/{unit-name}/nfr-design/logical-components.md` erstellen

### Schritt 7: Abschlussnachricht praesentieren
- Abschlussnachricht in dieser Struktur praesentieren:
     1. **Abschlussankuendigung** (verpflichtend): Immer damit beginnen:

```markdown
# 🎨 NFR-Design abgeschlossen - [unit-name]
```

     2. **KI-Zusammenfassung** (optional): Strukturierte Zusammenfassung des NFR-Designs in Aufzaehlungspunkten
        - Format: "NFR-Design hat [Beschreibung] eingearbeitet:"
        - Wichtige implementierte Design-Patterns auflisten (Aufzaehlungspunkte)
        - Logische Komponenten und Infrastrukturelemente auflisten
        - Angewendete Resilienz-, Skalierbarkeits- und Performance-Muster erwaehnen
        - KEINE Workflow-Anweisungen einschliessen ("bitte ueberpruefen", "lassen Sie mich wissen", "zur naechsten Phase fortfahren", "bevor wir fortfahren")
        - Sachlich und inhaltsorientiert bleiben
     3. **Formatierte Workflow-Nachricht** (verpflichtend): Immer mit diesem exakten Format enden:

```markdown
> **📋 <u>**UEBERPRUEFUNG ERFORDERLICH:**</u>**  
> Bitte ueberpruefen Sie das NFR-Design unter: `aidlc-docs/construction/[unit-name]/nfr-design/`



> **🚀 <u>**WIE GEHT ES WEITER?**</u>**
>
> **Sie koennen:**
>
> 🔧 **Aenderungen anfordern** - Basierend auf Ihrer Ueberpruefung Aenderungen am NFR-Design anfordern  
> ✅ **Zur naechsten Stufe fortfahren** - NFR-Design genehmigen und zu **[naechster-stufenname]** fortfahren

---
```

### Schritt 8: Auf ausdrueckliche Genehmigung warten
- Nicht fortfahren, bis der Benutzer das NFR-Design ausdruecklich genehmigt
- Die Genehmigung muss klar und eindeutig sein
- Wenn der Benutzer Aenderungen wuenscht, das Design aktualisieren und Genehmigungsprozess wiederholen

### Schritt 9: Genehmigung aufzeichnen und Fortschritt aktualisieren
- Genehmigung in audit.md mit Zeitstempel protokollieren
- Die Genehmigungsantwort des Benutzers mit Zeitstempel aufzeichnen
- NFR-Design-Stufe als abgeschlossen in aidlc-state.md markieren
