# Funktionales Design

## Zweck
**Detailliertes Geschaeftslogik-Design pro Unit**

Funktionales Design konzentriert sich auf:
- Detaillierte Geschaeftslogik und Algorithmen fuer die Unit
- Domaenenmodelle mit Entitaeten und Beziehungen
- Detaillierte Geschaeftsregeln, Validierungslogik und Einschraenkungen
- Technologieagnostisches Design (keine Infrastruktur-Belange)

**Hinweis**: Dies baut auf dem High-Level-Komponentendesign aus dem Anwendungsdesign (INCEPTION-Phase) auf

## Voraussetzungen
- Units-Generierung muss abgeschlossen sein
- Unit-of-Work-Artefakte muessen verfuegbar sein
- Anwendungsdesign empfohlen (bietet High-Level-Komponentenstruktur)
- Ausfuehrungsplan muss anzeigen, dass die Funktionales-Design-Stufe ausgefuehrt werden soll

## Ueberblick
Detaillierte Geschaeftslogik fuer die Unit entwerfen, technologieagnostisch und rein auf Geschaeftsfunktionen fokussiert.

## Auszufuehrende Schritte

### Schritt 1: Unit-Kontext analysieren
- Unit-Definition aus `aidlc-docs/inception/application-design/unit-of-work.md` lesen
- Zugewiesene Stories aus `aidlc-docs/inception/application-design/unit-of-work-story-map.md` lesen
- Unit-Verantwortlichkeiten und -Grenzen verstehen

### Schritt 2: Funktionalen-Design-Plan erstellen
- Plan mit Checkboxen [] fuer funktionales Design generieren
- Fokus auf Geschaeftslogik, Domaenenmodelle, Geschaeftsregeln
- Jeder Schritt sollte eine Checkbox [] haben

### Schritt 3: Kontextangemessene Fragen generieren
**ANWEISUNG**: Die Unit-Definition und funktionale Design-Artefakte gruendlich analysieren, um ALLE Bereiche zu identifizieren, in denen Klaerung das funktionale Design verbessern wuerde. Proaktiv Fragen stellen, um umfassendes Verstaendnis sicherzustellen.

**KRITISCH**: Standardmaessig Fragen stellen, wenn es IRGENDEINE Mehrdeutigkeit oder fehlende Details gibt, die die Qualitaet des funktionalen Designs beeinflussen koennten. Es ist besser, zu viele Fragen zu stellen, als falsche Annahmen zu treffen.

- Fragen im [Answer]:-Tag-Format EINBETTEN
- Auf JEDE Mehrdeutigkeit, fehlende Informationen oder Bereiche konzentrieren, die Klaerung benoetigen
- Fragen generieren, wo immer Benutzereingabe funktionale Design-Entscheidungen verbessern wuerde
- **Im Zweifel die Frage stellen** - Ueberkonfidenz fuehrt zu schlechten Designs

**Zu beruecksichtigende Fragenkategorien** (ALLE Kategorien bewerten):
- **Geschaeftslogik-Modellierung** - Nach Kernentitaeten, Workflows, Datentransformationen und Geschaeftsprozessen fragen
- **Domaenenmodell** - Nach Domaenenkonzepten, Entitaetsbeziehungen, Datenstrukturen und Geschaeftsobjekten fragen
- **Geschaeftsregeln** - Nach Entscheidungsregeln, Validierungslogik, Einschraenkungen und Geschaeftsrichtlinien fragen
- **Datenfluss** - Nach Dateneingaben, -ausgaben, Transformationen und Persistenzanforderungen fragen
- **Integrationspunkte** - Nach externen Systeminteraktionen, APIs und Datenaustausch fragen
- **Fehlerbehandlung** - Nach Fehlerszenarien, Validierungsfehlern und Ausnahmebehandlung fragen
- **Geschaeftsszenarien** - Nach Randfaellen, alternativen Ablaeufen und komplexen Geschaeftssituationen fragen
- **Frontend-Komponenten** (falls zutreffend) - Nach UI-Komponentenstruktur, Benutzerinteraktionen, Zustandsverwaltung und Formularbehandlung fragen

### Schritt 4: Plan speichern
- Als `aidlc-docs/construction/plans/{unit-name}-functional-design-plan.md` speichern
- Alle [Answer]:-Tags fuer Benutzereingabe einschliessen

### Schritt 5: Antworten sammeln und analysieren
- Warten, bis der Benutzer alle [Answer]:-Tags ausgefuellt hat
- **VERPFLICHTEND**: ALLE Antworten sorgfaeltig auf vage oder mehrdeutige Antworten ueberpruefen
- **KRITISCH**: Folgefragen fuer JEDE unklare Antwort hinzufuegen - nicht mit Mehrdeutigkeit fortfahren
- Nach Antworten wie "kommt darauf an", "vielleicht", "nicht sicher", "Mischung aus", "irgendwo zwischen" suchen
- Klaerungsfragedatei erstellen, wenn IRGENDWELCHE Mehrdeutigkeiten erkannt werden
- **Nicht fortfahren, bis ALLE Mehrdeutigkeiten geloest sind**

### Schritt 6: Funktionale-Design-Artefakte generieren
- `aidlc-docs/construction/{unit-name}/functional-design/business-logic-model.md` erstellen
- `aidlc-docs/construction/{unit-name}/functional-design/business-rules.md` erstellen
- `aidlc-docs/construction/{unit-name}/functional-design/domain-entities.md` erstellen
- Wenn Unit Frontend/UI einschliesst: `aidlc-docs/construction/{unit-name}/functional-design/frontend-components.md` erstellen
  - Komponentenhierarchie und -struktur
  - Props- und State-Definitionen fuer jede Komponente
  - Benutzerinteraktionsfluesse
  - Formularvalidierungsregeln
  - API-Integrationspunkte (welche Backend-Endpunkte jede Komponente verwendet)

### Schritt 7: Abschlussnachricht praesentieren
- Abschlussnachricht in dieser Struktur praesentieren:
     1. **Abschlussankuendigung** (verpflichtend): Immer damit beginnen:

```markdown
# 🔧 Funktionales Design abgeschlossen - [unit-name]
```

     2. **KI-Zusammenfassung** (optional): Strukturierte Zusammenfassung des funktionalen Designs in Aufzaehlungspunkten
        - Format: "Funktionales Design hat [Beschreibung] erstellt:"
        - Wichtige Geschaeftslogikmodelle und Entitaeten auflisten (Aufzaehlungspunkte)
        - Definierte Geschaeftsregeln und Validierungslogik auflisten
        - Domaenenmodellstruktur und Beziehungen erwaehnen
        - KEINE Workflow-Anweisungen einschliessen ("bitte ueberpruefen", "lassen Sie mich wissen", "zur naechsten Phase fortfahren", "bevor wir fortfahren")
        - Sachlich und inhaltsorientiert bleiben
     3. **Formatierte Workflow-Nachricht** (verpflichtend): Immer mit diesem exakten Format enden:

```markdown
> **📋 <u>**UEBERPRUEFUNG ERFORDERLICH:**</u>**  
> Bitte ueberpruefen Sie die funktionalen Design-Artefakte unter: `aidlc-docs/construction/[unit-name]/functional-design/`



> **🚀 <u>**WIE GEHT ES WEITER?**</u>**
>
> **Sie koennen:**
>
> 🔧 **Aenderungen anfordern** - Basierend auf Ihrer Ueberpruefung Aenderungen am funktionalen Design anfordern  
> ✅ **Zur naechsten Stufe fortfahren** - Funktionales Design genehmigen und zu **[naechster-stufenname]** fortfahren

---
```

### Schritt 8: Auf ausdrueckliche Genehmigung warten
- Nicht fortfahren, bis der Benutzer das funktionale Design ausdruecklich genehmigt
- Die Genehmigung muss klar und eindeutig sein
- Wenn der Benutzer Aenderungen wuenscht, das Design aktualisieren und Genehmigungsprozess wiederholen

### Schritt 9: Genehmigung aufzeichnen und Fortschritt aktualisieren
- Genehmigung in audit.md mit Zeitstempel protokollieren
- Die Genehmigungsantwort des Benutzers mit Zeitstempel aufzeichnen
- Funktionales-Design-Stufe als abgeschlossen in aidlc-state.md markieren
