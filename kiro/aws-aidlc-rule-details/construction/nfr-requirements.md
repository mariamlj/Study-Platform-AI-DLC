# NFR-Anforderungen

## Voraussetzungen
- Funktionales Design muss fuer die Unit abgeschlossen sein
- Funktionale Design-Artefakte der Unit muessen verfuegbar sein
- Ausfuehrungsplan muss anzeigen, dass die NFR-Anforderungsstufe ausgefuehrt werden soll

## Ueberblick
Nicht-funktionale Anforderungen fuer die Unit bestimmen und Tech-Stack-Entscheidungen treffen.

## Auszufuehrende Schritte

### Schritt 1: Funktionales Design analysieren
- Funktionale Design-Artefakte aus `aidlc-docs/construction/{unit-name}/functional-design/` lesen
- Geschaeftslogik-Komplexitaet und Anforderungen verstehen

### Schritt 2: NFR-Anforderungsplan erstellen
- Plan mit Checkboxen [] fuer NFR-Bewertung generieren
- Fokus auf Skalierbarkeit, Performance, Verfuegbarkeit, Sicherheit
- Jeder Schritt sollte eine Checkbox [] haben

### Schritt 3: Kontextangemessene Fragen generieren
**ANWEISUNG**: Das funktionale Design gruendlich analysieren, um ALLE Bereiche zu identifizieren, in denen NFR-Klaerung die Systemqualitaet und Architekturentscheidungen verbessern wuerde. Proaktiv Fragen stellen, um umfassende NFR-Abdeckung sicherzustellen.

**KRITISCH**: Standardmaessig Fragen stellen, wenn es IRGENDEINE Mehrdeutigkeit oder fehlende Details gibt, die die Systemqualitaet beeinflussen koennten. Es ist besser, zu viele Fragen zu stellen, als falsche NFR-Annahmen zu treffen.

- Fragen im [Answer]:-Tag-Format EINBETTEN
- Auf JEDE Mehrdeutigkeit, fehlende Informationen oder Bereiche konzentrieren, die Klaerung benoetigen
- Fragen generieren, wo immer Benutzereingabe NFR- und Tech-Stack-Entscheidungen verbessern wuerde
- **Im Zweifel die Frage stellen** - Ueberkonfidenz fuehrt zu schlechter Systemqualitaet

**Zu bewertende Fragenkategorien** (ALLE Kategorien beruecksichtigen):
- **Skalierbarkeitsanforderungen** - Nach erwarteter Last, Wachstumsmustern, Skalierungsausloesern und Kapazitaetsplanung fragen
- **Performance-Anforderungen** - Nach Antwortzeiten, Durchsatz, Latenz und Performance-Benchmarks fragen
- **Verfuegbarkeitsanforderungen** - Nach Betriebszeit-Erwartungen, Disaster Recovery, Failover und Geschaeftskontinuitaet fragen
- **Sicherheitsanforderungen** - Nach Datenschutz, Compliance, Authentifizierung, Autorisierung und Bedrohungsmodellen fragen
- **Tech-Stack-Auswahl** - Nach Technologiepraeferenzen, Einschraenkungen, bestehenden Systemen und Integrationsanforderungen fragen
- **Zuverlaessigkeitsanforderungen** - Nach Fehlerbehandlung, Fehlertoleranz, Monitoring und Alarmierungsbeduerfnissen fragen
- **Wartbarkeitsanforderungen** - Nach Codequalitaet, Dokumentation, Tests und Betriebsanforderungen fragen
- **Benutzerfreundlichkeitsanforderungen** - Nach Benutzererfahrung, Barrierefreiheit und Schnittstellenanforderungen fragen

### Schritt 4: Plan speichern
- Als `aidlc-docs/construction/plans/{unit-name}-nfr-requirements-plan.md` speichern
- Alle [Answer]:-Tags fuer Benutzereingabe einschliessen

### Schritt 5: Antworten sammeln und analysieren
- Warten, bis der Benutzer alle [Answer]:-Tags ausgefuellt hat
- **VERPFLICHTEND**: ALLE Antworten sorgfaeltig auf vage oder mehrdeutige Antworten ueberpruefen
- **KRITISCH**: Folgefragen fuer JEDE unklare Antwort hinzufuegen - nicht mit Mehrdeutigkeit fortfahren
- Nach Antworten wie "kommt darauf an", "vielleicht", "nicht sicher", "Mischung aus", "irgendwo zwischen", "standard", "typisch" suchen
- Klaerungsfragedatei erstellen, wenn IRGENDWELCHE Mehrdeutigkeiten erkannt werden
- **Nicht fortfahren, bis ALLE Mehrdeutigkeiten geloest sind**

### Schritt 6: NFR-Anforderungsartefakte generieren
- `aidlc-docs/construction/{unit-name}/nfr-requirements/nfr-requirements.md` erstellen
- `aidlc-docs/construction/{unit-name}/nfr-requirements/tech-stack-decisions.md` erstellen

### Schritt 7: Abschlussnachricht praesentieren
- Abschlussnachricht in dieser Struktur praesentieren:
     1. **Abschlussankuendigung** (verpflichtend): Immer damit beginnen:

```markdown
# 📊 NFR-Anforderungen abgeschlossen - [unit-name]
```

     2. **KI-Zusammenfassung** (optional): Strukturierte Zusammenfassung der NFR-Anforderungen in Aufzaehlungspunkten
        - Format: "NFR-Anforderungsbewertung hat [Beschreibung] identifiziert:"
        - Wichtige Skalierbarkeits-, Performance-, Verfuegbarkeitsanforderungen auflisten (Aufzaehlungspunkte)
        - Identifizierte Sicherheits- und Compliance-Anforderungen auflisten
        - Tech-Stack-Entscheidungen und Begruendung erwaehnen
        - KEINE Workflow-Anweisungen einschliessen ("bitte ueberpruefen", "lassen Sie mich wissen", "zur naechsten Phase fortfahren", "bevor wir fortfahren")
        - Sachlich und inhaltsorientiert bleiben
     3. **Formatierte Workflow-Nachricht** (verpflichtend): Immer mit diesem exakten Format enden:

```markdown
> **📋 <u>**UEBERPRUEFUNG ERFORDERLICH:**</u>**  
> Bitte ueberpruefen Sie die NFR-Anforderungen unter: `aidlc-docs/construction/[unit-name]/nfr-requirements/`



> **🚀 <u>**WIE GEHT ES WEITER?**</u>**
>
> **Sie koennen:**
>
> 🔧 **Aenderungen anfordern** - Basierend auf Ihrer Ueberpruefung Aenderungen an den NFR-Anforderungen anfordern  
> ✅ **Zur naechsten Stufe fortfahren** - NFR-Anforderungen genehmigen und zu **[naechster-stufenname]** fortfahren

---
```

### Schritt 8: Auf ausdrueckliche Genehmigung warten
- Nicht fortfahren, bis der Benutzer die NFR-Anforderungen ausdruecklich genehmigt
- Die Genehmigung muss klar und eindeutig sein
- Wenn der Benutzer Aenderungen wuenscht, die Anforderungen aktualisieren und Genehmigungsprozess wiederholen

### Schritt 9: Genehmigung aufzeichnen und Fortschritt aktualisieren
- Genehmigung in audit.md mit Zeitstempel protokollieren
- Die Genehmigungsantwort des Benutzers mit Zeitstempel aufzeichnen
- NFR-Anforderungsstufe als abgeschlossen in aidlc-state.md markieren
