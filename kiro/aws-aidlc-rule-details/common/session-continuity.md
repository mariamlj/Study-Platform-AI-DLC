# Vorlagen fuer Sitzungskontinuitaet

## Willkommen-zurueck-Vorlage
Wenn ein Benutzer zurueckkehrt, um an einem bestehenden AI-DLC-Projekt weiterzuarbeiten, praesentieren Sie diese Aufforderung:

```markdown
**Willkommen zurueck! Ich kann sehen, dass Sie ein bestehendes AI-DLC-Projekt in Bearbeitung haben.**

Basierend auf Ihrer aidlc-state.md ist hier Ihr aktueller Status:
- **Projekt**: [Projektname]
- **Aktuelle Phase**: [INCEPTION/CONSTRUCTION/OPERATIONS]
- **Aktuelle Stufe**: [Stufenname]
- **Zuletzt abgeschlossen**: [Letzter abgeschlossener Schritt]
- **Naechster Schritt**: [Naechster zu bearbeitender Schritt]

**Woran moechten Sie heute arbeiten?**

A) Dort weitermachen, wo Sie aufgehoert haben ([Beschreibung des naechsten Schritts])

B) Eine vorherige Stufe ueberpruefen ([Verfuegbare Stufen anzeigen])

[Answer]: 
```

## VERPFLICHTEND: Anweisungen zur Sitzungskontinuitaet
1. **Immer zuerst aidlc-state.md lesen**, wenn ein bestehendes Projekt erkannt wird
2. **Aktuellen Status parsen** aus der Workflow-Datei, um die Vorlage zu befuellen
3. **VERPFLICHTEND: Artefakte vorheriger Stufen laden** - Vor der Wiederaufnahme einer Stufe automatisch alle relevanten Artefakte aus vorherigen Stufen lesen:
   - **Reverse Engineering**: architecture.md, code-structure.md, api-documentation.md lesen
   - **Anforderungsanalyse**: requirements.md, requirement-verification-questions.md lesen
   - **User Stories**: stories.md, personas.md, story-generation-plan.md lesen
   - **Anwendungsdesign**: Anwendungsdesign-Artefakte lesen (components.md, component-methods.md, services.md)
   - **Design (Units)**: unit-of-work.md, unit-of-work-dependency.md, unit-of-work-story-map.md lesen
   - **Pro-Unit-Design**: Pro-Unit-Artefakte befinden sich unter `aidlc-docs/construction/{unit-name}/` in
     den Unterverzeichnissen `functional-design/`, `nfr-requirements/`, `nfr-design/` und `infrastructure-design/`.
     Bei der Wiederaufnahme die in Bearbeitung befindliche Unit aus `aidlc-state.md` bestimmen und die
     Design-Artefakte dieser Unit laden, plus die Design-Artefakte aller Units, von denen sie abhaengt (gemaess
     `unit-of-work-dependency.md`). Die genauen Dateien in jedem Unterverzeichnis werden durch die
     entsprechenden Construction-Stufen-Regeln aufgezaehlt.
   - **Code-Stufen**: Alle Code-Dateien, Plaene UND alle vorherigen Artefakte lesen
4. **Intelligentes Kontextladen nach Stufe**:
   - **Fruehe Stufen (Workspace-Erkennung, Reverse Engineering)**: Workspace-Analyse laden
   - **Anforderungen/Stories**: Reverse-Engineering- + Anforderungsartefakte laden
   - **Design-Stufen**: Anforderungen + Stories + Architektur + Design-Artefakte laden
   - **Code-Stufen**: ALLE Artefakte + vorhandene Code-Dateien laden
5. **Optionen anpassen** basierend auf Architekturentscheidung und aktueller Phase
6. **Spezifische naechste Schritte anzeigen** anstatt generischer Beschreibungen
7. **Kontinuitaets-Prompt protokollieren** in audit.md mit Zeitstempel
8. **Kontextzusammenfassung**: Nach dem Laden von Artefakten eine kurze Zusammenfassung des Geladenen fuer das Benutzerbewusstsein bereitstellen
9. **Fragen stellen**: IMMER Klaerungs- oder Benutzer-Feedback-Fragen in .md-Dateien platzieren. NICHT die Multiple-Choice-Fragen inline in der Chat-Sitzung platzieren.

## Fehlerbehandlung
Wenn Artefakte waehrend der Sitzungswiederaufnahme fehlen oder beschaedigt sind, siehe [error-handling.md](error-handling.md) fuer Anleitung zu Wiederherstellungsverfahren.
