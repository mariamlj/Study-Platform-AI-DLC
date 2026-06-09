# Code-Generierung - Detaillierte Schritte

## Ueberblick
Diese Stufe generiert Code fuer jede Arbeitseinheit durch zwei integrierte Teile:
- **Teil 1 - Planung**: Detaillierten Code-Generierungsplan mit expliziten Schritten erstellen
- **Teil 2 - Generierung**: Genehmigten Plan ausfuehren, um Code, Tests und Artefakte zu generieren

**Hinweis**: Bei Brownfield-Projekten bedeutet "generieren" das Modifizieren bestehender Dateien, wenn angemessen, nicht das Erstellen von Duplikaten.

## Voraussetzungen
- Unit-Design-Generierung muss fuer die Unit abgeschlossen sein
- NFR-Implementierung (falls ausgefuehrt) muss fuer die Unit abgeschlossen sein
- Alle Unit-Design-Artefakte muessen verfuegbar sein
- Unit ist bereit fuer Code-Generierung

---

# TEIL 1: PLANUNG

## Schritt 1: Unit-Kontext analysieren
- [ ] Unit-Design-Artefakte aus der Unit-Design-Generierung lesen
- [ ] Unit-Story-Map lesen, um zugewiesene Stories zu verstehen
- [ ] Unit-Abhaengigkeiten und Schnittstellen identifizieren
- [ ] Validieren, dass die Unit bereit fuer Code-Generierung ist

## Schritt 2: Detaillierten Unit-Code-Generierungsplan erstellen
- [ ] Workspace-Root und Projekttyp aus `aidlc-docs/aidlc-state.md` lesen
- [ ] Code-Speicherort bestimmen (siehe Kritische Regeln fuer Strukturmuster)
- [ ] **Nur Brownfield**: Reverse-Engineering code-structure.md auf bestehende zu modifizierende Dateien ueberpruefen
- [ ] Genaue Pfade dokumentieren (niemals aidlc-docs/)
- [ ] Explizite Schritte fuer die Unit-Generierung erstellen:
  - Projektstruktur-Setup (nur Greenfield)
  - Geschaeftslogik-Generierung
  - Geschaeftslogik Unit-Testing
  - Geschaeftslogik-Zusammenfassung
  - API-Layer-Generierung
  - API-Layer Unit-Testing
  - API-Layer-Zusammenfassung
  - Repository-Layer-Generierung
  - Repository-Layer Unit-Testing
  - Repository-Layer-Zusammenfassung
  - Frontend-Komponenten-Generierung (falls zutreffend)
  - Frontend-Komponenten Unit-Testing (falls zutreffend)
  - Frontend-Komponenten-Zusammenfassung (falls zutreffend)
  - Datenbank-Migrationsskripte (falls Datenmodelle existieren)
  - Dokumentations-Generierung (API-Docs, README-Aktualisierungen)
  - Deployment-Artefakte-Generierung
- [ ] Jeden Schritt sequentiell nummerieren
- [ ] Story-Mapping-Referenzen einschliessen
- [ ] Checkboxen [ ] fuer jeden Schritt hinzufuegen

## Schritt 3: Unit-Generierungskontext einschliessen
- [ ] Fuer diese Unit einschliessen:
  - Von dieser Unit implementierte Stories
  - Abhaengigkeiten von anderen Units/Services
  - Erwartete Schnittstellen und Vertraege
  - Datenbankentitaeten im Besitz dieser Unit
  - Service-Grenzen und Verantwortlichkeiten

## Schritt 4: Unit-Plan-Dokument erstellen
- [ ] Vollstaendigen Plan als `aidlc-docs/construction/plans/{unit-name}-code-generation-plan.md` speichern
- [ ] Schrittnummerierung einschliessen (Schritt 1, Schritt 2 usw.)
- [ ] Unit-Kontext und Abhaengigkeiten einschliessen
- [ ] Story-Rueckverfolgbarkeit einschliessen
- [ ] Sicherstellen, dass der Plan Schritt fuer Schritt ausfuehrbar ist
- [ ] Betonen, dass dieser Plan die einzige Wahrheitsquelle fuer die Code-Generierung ist

## Schritt 5: Unit-Plan zusammenfassen
- [ ] Dem Benutzer eine Zusammenfassung des Unit-Code-Generierungsplans bereitstellen
- [ ] Unit-Generierungsansatz hervorheben
- [ ] Schrittsequenz und Story-Abdeckung erklaeren
- [ ] Gesamtanzahl der Schritte und geschaetzten Umfang notieren

## Schritt 6: Genehmigungsaufforderung protokollieren
- [ ] Vor der Genehmigungsanfrage die Aufforderung mit Zeitstempel in `aidlc-docs/audit.md` protokollieren
- [ ] Verweis auf den vollstaendigen Unit-Code-Generierungsplan einschliessen
- [ ] ISO-8601-Zeitstempelformat verwenden

## Schritt 7: Auf ausdrueckliche Genehmigung warten
- [ ] Nicht fortfahren, bis der Benutzer den Unit-Code-Generierungsplan ausdruecklich genehmigt
- [ ] Die Genehmigung muss den gesamten Plan und die Generierungssequenz abdecken
- [ ] Wenn der Benutzer Aenderungen wuenscht, den Plan aktualisieren und Genehmigungsprozess wiederholen

## Schritt 8: Genehmigungsantwort aufzeichnen
- [ ] Die Genehmigungsantwort des Benutzers mit Zeitstempel in `aidlc-docs/audit.md` protokollieren
- [ ] Den genauen Antworttext des Benutzers einschliessen
- [ ] Den Genehmigungsstatus klar markieren

## Schritt 9: Fortschritt aktualisieren
- [ ] Code-Generierung Teil 1 (Planung) als abgeschlossen in `aidlc-state.md` markieren
- [ ] Den Abschnitt "Aktueller Status" aktualisieren
- [ ] Fuer den Uebergang zur Code-Generierung vorbereiten

---

# TEIL 2: GENERIERUNG

## Schritt 10: Unit-Code-Generierungsplan laden
- [ ] Den vollstaendigen Plan aus `aidlc-docs/construction/plans/{unit-name}-code-generation-plan.md` lesen
- [ ] Den naechsten unvollstaendigen Schritt identifizieren (erste [ ] Checkbox)
- [ ] Den Kontext fuer diesen Schritt laden (Unit, Abhaengigkeiten, Stories)

## Schritt 11: Aktuellen Schritt ausfuehren
- [ ] Zielverzeichnis aus Plan ueberpruefen (niemals aidlc-docs/)
- [ ] **Nur Brownfield**: Pruefen, ob Zieldatei existiert
- [ ] Genau das generieren, was der aktuelle Schritt beschreibt:
  - **Wenn Datei existiert**: In-Place modifizieren (niemals `ClassName_modified.java`, `ClassName_new.java` usw. erstellen)
  - **Wenn Datei nicht existiert**: Neue Datei erstellen
- [ ] An korrekte Speicherorte schreiben:
  - **Anwendungscode**: Workspace-Root gemaess Projektstruktur
  - **Dokumentation**: `aidlc-docs/construction/{unit-name}/code/` (nur Markdown)
  - **Build-/Konfigurationsdateien**: Workspace-Root
- [ ] Unit-Story-Anforderungen folgen
- [ ] Abhaengigkeiten und Schnittstellen respektieren

## Schritt 12: Fortschritt aktualisieren
- [ ] Den abgeschlossenen Schritt als [x] im Unit-Code-Generierungsplan markieren
- [ ] Zugehoerige Unit-Stories als [x] markieren, wenn ihre Generierung abgeschlossen ist
- [ ] `aidlc-docs/aidlc-state.md` aktuellen Status aktualisieren
- [ ] **Nur Brownfield**: Ueberpruefen, dass keine doppelten Dateien erstellt wurden (z.B. kein `ClassName_modified.java` neben `ClassName.java`)
- [ ] Alle generierten Artefakte speichern

## Schritt 13: Generierung fortsetzen oder abschliessen
- [ ] Wenn weitere Schritte verbleiben, zu Schritt 10 zurueckkehren
- [ ] Wenn alle Schritte abgeschlossen sind, mit Abschlussnachricht fortfahren

## Schritt 14: Abschlussnachricht praesentieren
- Abschlussnachricht in dieser Struktur praesentieren:
     1. **Abschlussankuendigung** (verpflichtend): Immer damit beginnen:

```markdown
# 💻 Code-Generierung abgeschlossen - [unit-name]
```

     2. **KI-Zusammenfassung** (optional): Strukturierte Zusammenfassung in Aufzaehlungspunkten
        - **Brownfield**: Modifizierte vs. erstellte Dateien unterscheiden (z.B. "* Modifiziert: `src/services/user-service.ts`", "* Erstellt: `src/services/auth-service.ts`")
        - **Greenfield**: Erstellte Dateien mit Pfaden auflisten (z.B. "* Erstellt: `src/services/user-service.ts`")
        - Tests, Dokumentation, Deployment-Artefakte mit Pfaden auflisten
        - Sachlich bleiben, keine Workflow-Anweisungen
     3. **Formatierte Workflow-Nachricht** (verpflichtend): Immer mit diesem exakten Format enden:

```markdown
> **📋 <u>**UEBERPRUEFUNG ERFORDERLICH:**</u>**  
> Bitte ueberpruefen Sie den generierten Code unter:
> - **Anwendungscode**: `[tatsaechlicher-workspace-pfad]`
> - **Dokumentation**: `aidlc-docs/construction/[unit-name]/code/`



> **🚀 <u>**WIE GEHT ES WEITER?**</u>**
>
> **Sie koennen:**
>
> 🔧 **Aenderungen anfordern** - Basierend auf Ihrer Ueberpruefung Aenderungen am generierten Code anfordern  
> ✅ **Zur naechsten Stufe fortfahren** - Code-Generierung genehmigen und zu **[naechste-unit/Build & Test]** fortfahren

---
```

## Schritt 15: Auf ausdrueckliche Genehmigung warten
- Nicht fortfahren, bis der Benutzer den generierten Code ausdruecklich genehmigt
- Die Genehmigung muss klar und eindeutig sein
- Wenn der Benutzer Aenderungen wuenscht, den Code aktualisieren und Genehmigungsprozess wiederholen

## Schritt 16: Genehmigung aufzeichnen und Fortschritt aktualisieren
- Genehmigung in audit.md mit Zeitstempel protokollieren
- Die Genehmigungsantwort des Benutzers mit Zeitstempel aufzeichnen
- Code-Generierungsstufe als abgeschlossen fuer diese Unit in aidlc-state.md markieren

---

## Kritische Regeln

### Code-Speicherort-Regeln
- **Anwendungscode**: Nur Workspace-Root (NIEMALS aidlc-docs/)
- **Dokumentation**: Nur aidlc-docs/ (Markdown-Zusammenfassungen)
- **Workspace-Root** aus aidlc-state.md lesen, bevor Code generiert wird

**Strukturmuster nach Projekttyp**:
- **Brownfield**: Bestehende Struktur verwenden (z.B. `src/main/java/`, `lib/`, `pkg/`)
- **Greenfield einzelne Unit**: `src/`, `tests/`, `config/` im Workspace-Root
- **Greenfield Multi-Unit (Microservices)**: `{unit-name}/src/`, `{unit-name}/tests/`
- **Greenfield Multi-Unit (Monolith)**: `src/{unit-name}/`, `tests/{unit-name}/`

### Brownfield-Dateimodifikationsregeln
- Pruefen, ob Datei existiert, bevor generiert wird
- Wenn existiert: In-Place modifizieren (niemals Kopien wie `ClassName_modified.java` erstellen)
- Wenn nicht existiert: Neue Datei erstellen
- Nach der Generierung ueberpruefen, dass keine doppelten Dateien erstellt wurden (Schritt 12)

### Planungsphase-Regeln
- Explizite, nummerierte Schritte fuer alle Generierungsaktivitaeten erstellen
- Story-Rueckverfolgbarkeit in den Plan einschliessen
- Unit-Kontext und Abhaengigkeiten dokumentieren
- Ausdrueckliche Benutzergenehmigung vor der Generierung einholen

### Generierungsphase-Regeln
- **KEINE HARDCODIERTE LOGIK**: Nur ausfuehren, was im Unit-Plan geschrieben steht
- **PLAN GENAU FOLGEN**: Nicht von der Schrittsequenz abweichen
- **CHECKBOXEN AKTUALISIEREN**: [x] sofort nach Abschluss jedes Schritts markieren
- **STORY-RUECKVERFOLGBARKEIT**: Unit-Stories [x] markieren, wenn Funktionalitaet implementiert ist
- **ABHAENGIGKEITEN RESPEKTIEREN**: Nur implementieren, wenn Unit-Abhaengigkeiten erfuellt sind

### Automatisierungsfreundliche Code-Regeln
Beim Generieren von UI-Code (Web, Mobil, Desktop) sicherstellen, dass Elemente automatisierungsfreundlich sind:
- `data-testid`-Attribute zu interaktiven Elementen hinzufuegen (Buttons, Inputs, Links, Formulare)
- Konsistente Benennung verwenden: `{komponente}-{element-rolle}` (z.B. `login-form-submit-button`, `user-list-search-input`)
- Dynamische oder automatisch generierte IDs vermeiden, die sich zwischen Renders aendern
- `data-testid`-Werte stabil ueber Code-Aenderungen halten (nur aendern, wenn sich der Elementzweck aendert)

## Abschlusskriterien
- Vollstaendiger Unit-Code-Generierungsplan erstellt und genehmigt
- Alle Schritte im Unit-Code-Generierungsplan mit [x] markiert
- Alle Unit-Stories gemaess Plan implementiert
- Gesamter Code und Tests generiert (Tests werden in der Build-&-Test-Phase ausgefuehrt)
- Deployment-Artefakte generiert
- Vollstaendige Unit bereit fuer Build und Verifizierung
