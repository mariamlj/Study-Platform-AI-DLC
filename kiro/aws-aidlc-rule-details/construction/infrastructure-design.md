# Infrastruktur-Design

## Voraussetzungen
- Funktionales Design muss fuer die Unit abgeschlossen sein
- NFR-Design empfohlen (bietet logische Komponenten zum Abbilden)
- Ausfuehrungsplan muss anzeigen, dass die Infrastruktur-Design-Stufe ausgefuehrt werden soll

## Ueberblick
Logische Softwarekomponenten auf tatsaechliche Infrastrukturentscheidungen fuer Deployment-Umgebungen abbilden.

## Auszufuehrende Schritte

### Schritt 1: Design-Artefakte analysieren
- Funktionales Design aus `aidlc-docs/construction/{unit-name}/functional-design/` lesen
- NFR-Design aus `aidlc-docs/construction/{unit-name}/nfr-design/` lesen (falls vorhanden)
- Logische Komponenten identifizieren, die Infrastruktur benoetigen

### Schritt 2: Infrastruktur-Design-Plan erstellen
- Plan mit Checkboxen [] fuer Infrastruktur-Design generieren
- Fokus auf Abbildung auf tatsaechliche Services (AWS, Azure, GCP, On-Premise)
- Jeder Schritt sollte eine Checkbox [] haben

### Schritt 3: Kontextangemessene Fragen generieren
**ANWEISUNG**: Das funktionale und NFR-Design gruendlich analysieren, um ALLE Bereiche zu identifizieren, in denen Klaerung Infrastrukturentscheidungen verbessern wuerde. Proaktiv Fragen stellen, um umfassende Infrastrukturabdeckung sicherzustellen.

**KRITISCH**: Standardmaessig Fragen stellen, wenn es IRGENDEINE Mehrdeutigkeit oder fehlende Details gibt, die die Infrastrukturqualitaet beeinflussen koennten. Es ist besser, zu viele Fragen zu stellen, als falsche Infrastrukturannahmen zu treffen.

**VERPFLICHTEND**: ALLE der folgenden Kategorien bewerten, indem gezielte Fragen zu jeder gestellt werden. Fuer jede Kategorie die Anwendbarkeit basierend auf Nachweisen aus den funktionalen und NFR-Design-Artefakten bestimmen -- keine Kategorien ohne ausdrueckliche Begruendung ueberspringen:

- Fragen im [Answer]:-Tag-Format EINBETTEN
- Auf JEDE Mehrdeutigkeit, fehlende Informationen oder Bereiche konzentrieren, die Klaerung benoetigen
- Fragen generieren, wo immer Benutzereingabe Infrastrukturentscheidungen verbessern wuerde
- **Im Zweifel die Frage stellen** - Ueberkonfidenz fuehrt zu schlechten Infrastrukturauswahlen

**Zu bewertende Fragenkategorien** (ALLE Kategorien beruecksichtigen):
- **Deployment-Umgebung** - Nach Cloud-Anbieter-Praeferenzen, Umgebungs-Setup und Deployment-Zielen fragen
- **Compute-Infrastruktur** - Nach Compute-Service-Auswahl, Dimensionierung und Skalierungsanforderungen fragen
- **Speicher-Infrastruktur** - Nach Datenbankauswahl, Speichermustern und Datenlebenszyklus-Beduerfnissen fragen
- **Messaging-Infrastruktur** - Nach Messaging-/Warteschlangen-Services, Event-Driven-Mustern und asynchroner Verarbeitung fragen
- **Netzwerk-Infrastruktur** - Nach Load Balancing, API-Gateway-Ansatz und Netzwerktopologie fragen
- **Monitoring-Infrastruktur** - Nach Observability-Tooling, Alarmierungsstrategie und Protokollierungsanforderungen fragen
- **Geteilte Infrastruktur** - Nach Infrastruktur-Sharing-Strategie, Multi-Tenancy und Ressourcenisolation fragen

### Schritt 4: Plan speichern
- Als `aidlc-docs/construction/plans/{unit-name}-infrastructure-design-plan.md` speichern
- Alle [Answer]:-Tags fuer Benutzereingabe einschliessen

### Schritt 5: Antworten sammeln und analysieren
- Warten, bis der Benutzer alle [Answer]:-Tags ausgefuellt hat
- Auf vage oder mehrdeutige Antworten ueberpruefen
- Bei Bedarf Folgefragen hinzufuegen

### Schritt 6: Infrastruktur-Design-Artefakte generieren
- `aidlc-docs/construction/{unit-name}/infrastructure-design/infrastructure-design.md` erstellen
- `aidlc-docs/construction/{unit-name}/infrastructure-design/deployment-architecture.md` erstellen
- Falls geteilte Infrastruktur: `aidlc-docs/construction/shared-infrastructure.md` erstellen

### Schritt 7: Abschlussnachricht praesentieren
- Abschlussnachricht in dieser Struktur praesentieren:
     1. **Abschlussankuendigung** (verpflichtend): Immer damit beginnen:

```markdown
# 🏢 Infrastruktur-Design abgeschlossen - [unit-name]
```

     2. **KI-Zusammenfassung** (optional): Strukturierte Zusammenfassung des Infrastruktur-Designs in Aufzaehlungspunkten
        - Format: "Infrastruktur-Design hat [Beschreibung] abgebildet:"
        - Wichtige Infrastruktur-Services und -Komponenten auflisten (Aufzaehlungspunkte)
        - Deployment-Architektur-Entscheidungen und Begruendung auflisten
        - Cloud-Anbieter-Auswahl und Service-Zuordnungen erwaehnen
        - KEINE Workflow-Anweisungen einschliessen ("bitte ueberpruefen", "lassen Sie mich wissen", "zur naechsten Phase fortfahren", "bevor wir fortfahren")
        - Sachlich und inhaltsorientiert bleiben
     3. **Formatierte Workflow-Nachricht** (verpflichtend): Immer mit diesem exakten Format enden:

```markdown
> **📋 <u>**UEBERPRUEFUNG ERFORDERLICH:**</u>**  
> Bitte ueberpruefen Sie das Infrastruktur-Design unter: `aidlc-docs/construction/[unit-name]/infrastructure-design/`



> **🚀 <u>**WIE GEHT ES WEITER?**</u>**
>
> **Sie koennen:**
>
> 🔧 **Aenderungen anfordern** - Basierend auf Ihrer Ueberpruefung Aenderungen am Infrastruktur-Design anfordern  
> ✅ **Zur naechsten Stufe fortfahren** - Infrastruktur-Design genehmigen und zu **Code-Generierung** fortfahren

---
```

### Schritt 8: Auf ausdrueckliche Genehmigung warten
- Nicht fortfahren, bis der Benutzer das Infrastruktur-Design ausdruecklich genehmigt
- Die Genehmigung muss klar und eindeutig sein
- Wenn der Benutzer Aenderungen wuenscht, das Design aktualisieren und Genehmigungsprozess wiederholen

### Schritt 9: Genehmigung aufzeichnen und Fortschritt aktualisieren
- Genehmigung in audit.md mit Zeitstempel protokollieren
- Die Genehmigungsantwort des Benutzers mit Zeitstempel aufzeichnen
- Infrastruktur-Design-Stufe als abgeschlossen in aidlc-state.md markieren
