# Units-Generierung - Detaillierte Schritte

## Ueberblick
Diese Stufe zerlegt das System in handhabbare Arbeitseinheiten durch zwei integrierte Teile:
- **Teil 1 - Planung**: Zerlegungsplan mit Fragen erstellen, Antworten sammeln, auf Mehrdeutigkeiten analysieren, Genehmigung einholen
- **Teil 2 - Generierung**: Genehmigten Plan ausfuehren, um Unit-Artefakte zu generieren

**DEFINITION**: Eine Arbeitseinheit ist eine logische Gruppierung von Stories fuer Entwicklungszwecke. Bei Microservices wird jede Unit zu einem unabhaengig deploybaren Service. Bei Monolithen repraesentiert die einzelne Unit die gesamte Anwendung mit logischen Modulen.

**Terminologie**: "Service" fuer unabhaengig deploybare Komponenten verwenden, "Modul" fuer logische Gruppierungen innerhalb eines Services, "Arbeitseinheit" fuer den Planungskontext.

## Voraussetzungen
- Workspace-Erkennung muss abgeschlossen sein
- Anforderungsanalyse empfohlen (bietet funktionalen Umfang)
- User Stories empfohlen (Stories werden auf Units abgebildet)
- Anwendungsdesign-Stufe ERFORDERLICH (bestimmt Komponenten, Methoden und Services)
- Ausfuehrungsplan muss anzeigen, dass die Design-Stufe ausgefuehrt werden soll

---

# TEIL 1: PLANUNG

## Schritt 1: Arbeitseinheiten-Plan erstellen
- Plan mit Checkboxen [] fuer die Zerlegung des Systems in Arbeitseinheiten generieren
- Fokus auf das Aufteilen des Systems in handhabbare Entwicklungseinheiten
- Jeder Schritt und Unterschritt sollte eine Checkbox [] haben

## Schritt 2: Verpflichtende Unit-Artefakte in Plan einschliessen
**IMMER** diese verpflichtenden Artefakte in den Unit-Plan einschliessen:
- [ ] `aidlc-docs/inception/application-design/unit-of-work.md` mit Unit-Definitionen und Verantwortlichkeiten generieren
- [ ] `aidlc-docs/inception/application-design/unit-of-work-dependency.md` mit Abhaengigkeitsmatrix generieren
- [ ] `aidlc-docs/inception/application-design/unit-of-work-story-map.md` mit Story-zu-Unit-Zuordnung generieren
- [ ] **Nur Greenfield**: Code-Organisationsstrategie in `unit-of-work.md` dokumentieren (siehe code-generation.md fuer Strukturmuster)
- [ ] Unit-Grenzen und Abhaengigkeiten validieren
- [ ] Sicherstellen, dass alle Stories Units zugeordnet sind

## Schritt 3: Kontextangemessene Fragen generieren
**ANWEISUNG**: Die Anforderungen, Stories und das Anwendungsdesign gruendlich analysieren, um ALLE Bereiche zu identifizieren, in denen Klaerung die Qualitaet der Unit-Zerlegung verbessern wuerde. Proaktiv Fragen stellen, um umfassende Abdeckung von Zerlegungsbelangen sicherzustellen.

**KRITISCH**: Standardmaessig Fragen stellen, wenn es IRGENDEINE Mehrdeutigkeit oder fehlende Details gibt, die Unit-Grenzen oder Zerlegungsqualitaet beeinflussen koennten. Es ist besser, zu viele Fragen zu stellen, als falsche Annahmen darueber zu treffen, wie das System zerlegt werden sollte.

**VERPFLICHTEND**: ALLE der folgenden Kategorien bewerten, indem gezielte Fragen zu jeder gestellt werden. Fuer jede Kategorie die Anwendbarkeit basierend auf Nachweisen aus den Anforderungen, Stories und dem Anwendungsdesign bestimmen -- keine Kategorien ohne ausdrueckliche Begruendung ueberspringen:

- Fragen im [Answer]:-Tag-Format EINBETTEN
- Auf JEDE Mehrdeutigkeit, fehlende Informationen oder Bereiche konzentrieren, die Klaerung benoetigen
- Fragen generieren, wo immer Benutzereingabe Zerlegungsentscheidungen verbessern wuerde
- **Im Zweifel die Frage stellen** - Ueberkonfidenz fuehrt zu schlechten Unit-Grenzen

**Zu bewertende Fragenkategorien** (ALLE Kategorien beruecksichtigen):
- **Story-Gruppierung** - Nach Gruppierungsstrategie, Story-Affinitaet und logischen Clustering-Ansaetzen fragen
- **Abhaengigkeiten** - Nach Integrationsansatz, geteilten Ressourcen und Inter-Unit-Kommunikationsmustern fragen
- **Team-Ausrichtung** - Nach Teamstruktur, Eigentuemergrenzen und Zusammenarbeitsmodellen fragen
- **Technische Ueberlegungen** - Nach Skalierbarkeits-/Deployment-Anforderungen fragen, die sich zwischen Units unterscheiden koennen
- **Geschaeftsdomaene** - Nach Domaenengrenzen, Bounded Contexts und Geschaeftsfaehigkeits-Ausrichtung fragen
- **Code-Organisation (nur Greenfield Multi-Unit)** - Nach Deployment-Modell und Verzeichnisstruktur-Praeferenzen fragen

## Schritt 4: UOW-Plan speichern
- Als `aidlc-docs/inception/plans/unit-of-work-plan.md` speichern
- Alle [Answer]:-Tags fuer Benutzereingabe einschliessen
- Sicherstellen, dass der Plan alle Aspekte der Systemzerlegung abdeckt

## Schritt 5: Benutzereingabe anfordern
- Benutzer bitten, [Answer]:-Tags direkt im Plandokument auszufuellen
- Wichtigkeit von Zerlegungsentscheidungen betonen
- Klare Anweisungen zum Ausfuellen der [Answer]:-Tags bereitstellen

## Schritt 6: Antworten sammeln
- Warten, bis der Benutzer Antworten zu allen Fragen mit [Answer]:-Tags im Dokument bereitstellt
- Nicht fortfahren, bis ALLE [Answer]:-Tags ausgefuellt sind
- Das Dokument ueberpruefen, um sicherzustellen, dass keine [Answer]:-Tags leer sind

## Schritt 7: ANTWORTEN ANALYSIEREN (VERPFLICHTEND)
Vor dem Fortfahren MUESSEN Sie alle Benutzerantworten sorgfaeltig ueberpruefen auf:
- **Vage oder mehrdeutige Antworten**: "Mischung aus", "irgendwo zwischen", "nicht sicher", "kommt darauf an"
- **Undefinierte Kriterien oder Begriffe**: Verweise auf Konzepte ohne klare Definitionen
- **Widerspruechliche Antworten**: Antworten, die miteinander in Konflikt stehen
- **Fehlende Generierungsdetails**: Antworten ohne spezifische Anleitung
- **Antworten, die Optionen kombinieren**: Antworten, die verschiedene Ansaetze zusammenfuehren, ohne klare Entscheidungsregeln

## Schritt 8: VERPFLICHTENDE Folgefragen
Wenn die Analyse in Schritt 7 IRGENDWELCHE mehrdeutigen Antworten aufdeckt, MUESSEN Sie:
- Spezifische Folgefragen zum Plandokument mit [Answer]:-Tags hinzufuegen
- NICHT zur Genehmigung fortfahren, bis alle Mehrdeutigkeiten geloest sind
- Beispiele fuer erforderliche Nachfragen:
  - "Sie erwahnten 'Mischung aus A und B' - welches spezifische Kriterium sollte bestimmen, wann A vs. B verwendet wird?"
  - "Sie sagten 'irgendwo zwischen A und B' - koennen Sie den genauen Mittelweg-Ansatz definieren?"
  - "Sie gaben an 'nicht sicher' - welche zusaetzlichen Informationen wuerden Ihnen bei der Entscheidung helfen?"
  - "Sie erwahnten 'kommt auf Komplexitaet an' - wie definieren Sie Komplexitaetsstufen?"

## Schritt 9: Genehmigung anfordern
- Fragen: "**Arbeitseinheiten-Plan vollstaendig. Ueberpruefen Sie den Plan in aidlc-docs/inception/plans/unit-of-work-plan.md. Bereit zur Generierung fortzufahren?**"
- NICHT FORTFAHREN, bis der Benutzer bestaetigt

## Schritt 10: Genehmigung protokollieren
- Aufforderung und Antwort in audit.md mit Zeitstempel protokollieren
- ISO-8601-Zeitstempelformat verwenden
- Vollstaendigen Genehmigungsaufforderungstext einschliessen

## Schritt 11: Fortschritt aktualisieren
- Units-Generierung Teil 1 (Planung) als abgeschlossen in aidlc-state.md markieren
- Den Abschnitt "Aktueller Status" aktualisieren
- Fuer den Uebergang zu Units-Generierung Teil 2 (Generierung) vorbereiten

---

# TEIL 2: GENERIERUNG

## Schritt 12: Arbeitseinheiten-Plan laden
- [ ] Den vollstaendigen Plan aus `aidlc-docs/inception/plans/unit-of-work-plan.md` lesen
- [ ] Den naechsten unvollstaendigen Schritt identifizieren (erste [ ] Checkbox)
- [ ] Den Kontext und die Anforderungen fuer diesen Schritt laden

## Schritt 13: Aktuellen Schritt ausfuehren
- [ ] Genau das ausfuehren, was der aktuelle Schritt beschreibt
- [ ] Unit-Artefakte wie im Plan spezifiziert generieren
- [ ] Dem genehmigten Zerlegungsansatz aus der Planung folgen
- [ ] Die im Plan spezifizierten Kriterien und Grenzen verwenden

## Schritt 14: Fortschritt aktualisieren
- [ ] Den abgeschlossenen Schritt als [x] im Arbeitseinheiten-Plan markieren
- [ ] `aidlc-docs/aidlc-state.md` aktuellen Status aktualisieren
- [ ] Alle generierten Artefakte speichern

## Schritt 15: Fortsetzen oder Abschliessen
- [ ] Wenn weitere Schritte verbleiben, zu Schritt 12 zurueckkehren
- [ ] Wenn alle Schritte abgeschlossen sind, ueberpruefen, dass Units bereit fuer Design-Stufen sind
- [ ] Units-Generierungsstufe als abgeschlossen markieren

## Schritt 16: Abschlussnachricht praesentieren

```markdown
# 🔧 Units-Generierung abgeschlossen

[KI-generierte Zusammenfassung der erstellten Units und Zerlegung in Aufzaehlungspunkten]

> **📋 <u>**UEBERPRUEFUNG ERFORDERLICH:**</u>**  
> Bitte ueberpruefen Sie die Units-Generierungsartefakte unter: `aidlc-docs/inception/application-design/`

> **🚀 <u>**WIE GEHT ES WEITER?**</u>**
>
> **Sie koennen:**
>
> 🔧 **Aenderungen anfordern** - Bei Bedarf Aenderungen an der Units-Generierung anfordern
> ✅ **Genehmigen & Fortfahren** - Units genehmigen und zur **CONSTRUCTION-PHASE** fortfahren
```

## Schritt 17: Auf ausdrueckliche Genehmigung warten
- Nicht fortfahren, bis der Benutzer die Units-Generierung ausdruecklich genehmigt
- Die Genehmigung muss klar und eindeutig sein
- Wenn der Benutzer Aenderungen wuenscht, die Units aktualisieren und Genehmigungsprozess wiederholen

## Schritt 18: Genehmigungsantwort aufzeichnen
- Die Genehmigungsantwort des Benutzers mit Zeitstempel in `aidlc-docs/audit.md` protokollieren
- Den genauen Antworttext des Benutzers einschliessen
- Den Genehmigungsstatus klar markieren

## Schritt 19: Fortschritt aktualisieren
- Units-Generierungsstufe als abgeschlossen in `aidlc-docs/aidlc-state.md` markieren
- Den Abschnitt "Aktueller Status" aktualisieren
- Fuer den Uebergang zur CONSTRUCTION-PHASE vorbereiten

---

## Kritische Regeln

### Planungsphase-Regeln
- NUR kontextrelevante Fragen generieren
- [Answer]:-Tag-Format fuer alle Fragen verwenden
- Alle Antworten auf Mehrdeutigkeiten analysieren, bevor fortgefahren wird
- ALLE Mehrdeutigkeiten mit Folgefragen loesen
- Ausdrueckliche Benutzergenehmigung vor der Generierung einholen

### Generierungsphase-Regeln
- **KEINE HARDCODIERTE LOGIK**: Nur ausfuehren, was im Arbeitseinheiten-Plan geschrieben steht
- **PLAN GENAU FOLGEN**: Nicht von der Schrittsequenz abweichen
- **CHECKBOXEN AKTUALISIEREN**: [x] sofort nach Abschluss jedes Schritts markieren
- **GENEHMIGTEN ANSATZ VERWENDEN**: Der Zerlegungsmethodik aus der Planung folgen
- **ABSCHLUSS UEBERPRUEFEN**: Sicherstellen, dass alle Unit-Artefakte vollstaendig sind, bevor fortgefahren wird

## Abschlusskriterien
- Alle Planungsfragen beantwortet und Mehrdeutigkeiten geloest
- Benutzergenehmigung fuer den Plan eingeholt
- Alle Schritte im Arbeitseinheiten-Plan mit [x] markiert
- Alle Unit-Artefakte gemaess Plan generiert:
  - `unit-of-work.md` mit Unit-Definitionen
  - `unit-of-work-dependency.md` mit Abhaengigkeitsmatrix
  - `unit-of-work-story-map.md` mit Story-Zuordnungen
- Units verifiziert und bereit fuer Pro-Unit-Design-Stufen
