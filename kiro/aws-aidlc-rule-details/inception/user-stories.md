# User Stories - Detaillierte Schritte

## Zweck
**Anforderungen in benutzerzentrierte Stories mit Akzeptanzkriterien umwandeln**

User Stories konzentriert sich auf:
- Geschaeftsanforderungen in benutzerzentrierte Narrative uebersetzen
- Klare Akzeptanzkriterien fuer jede Story definieren
- Benutzer-Personas erstellen, die verschiedene Stakeholder-Typen repraesentieren
- Gemeinsames Verstaendnis ueber Teams hinweg herstellen
- Testbare Spezifikationen fuer die Implementierung bereitstellen

## Voraussetzungen
- Workspace-Erkennung muss abgeschlossen sein
- Anforderungsanalyse empfohlen (kann auf Anforderungen verweisen, wenn verfuegbar)
- Workflow-Planung muss anzeigen, dass die User-Stories-Stufe ausgefuehrt werden soll

## Intelligente Bewertungsrichtlinien

**WANN USER STORIES AUSFUEHREN**: Diese erweiterte Bewertung vor dem Fortfahren verwenden:

### Hohe Prioritaet (IMMER ausfuehren)
- **Neue Benutzer-Features**: Jede neue Funktionalitaet, mit der Benutzer direkt interagieren
- **Benutzererfahrungsaenderungen**: Aenderungen an bestehenden Benutzer-Workflows oder -Schnittstellen
- **Multi-Persona-Systeme**: Anwendungen, die verschiedene Benutzertypen bedienen
- **Kundenorientierte APIs**: Services, die externe Benutzer oder Systeme konsumieren werden
- **Komplexe Geschaeftslogik**: Anforderungen mit mehreren Szenarien oder Geschaeftsregeln
- **Teamuebergreifende Projekte**: Arbeit, die gemeinsames Verstaendnis ueber mehrere Teams erfordert

### Mittlere Prioritaet (Komplexitaet bewerten)
- **Backend-Benutzerauswirkung**: Interne Aenderungen, die Benutzererfahrung indirekt beeinflussen
- **Performance-Verbesserungen**: Verbesserungen mit benutzer-sichtbaren Vorteilen
- **Integrationsarbeit**: Systeme verbinden, die Benutzer-Workflows beeinflussen
- **Datenaenderungen**: Aenderungen, die Benutzerdaten, Berichte oder Analysen betreffen
- **Sicherheitsverbesserungen**: Aenderungen, die Benutzerauthentifizierung oder -berechtigungen betreffen

### Komplexitaetsbewertungsfaktoren
Fuer mittlere Prioritaet User Stories ausfuehren, wenn EINES davon zutrifft:
- **Umfang**: Aenderungen ueberspannen mehrere Komponenten oder Benutzer-Beruehrungspunkte
- **Mehrdeutigkeit**: Anforderungen haben unklare Aspekte, die Stories klaeren koennten
- **Risiko**: Hohe Geschaeftsauswirkung oder Potenzial fuer Missverstaendnisse
- **Stakeholder**: Mehrere Geschaefts-Stakeholder in Anforderungen involviert
- **Tests**: Benutzerakzeptanztests werden erforderlich sein
- **Optionen**: Mehrere gueltige Implementierungsansaetze existieren

### Nur bei einfachen Faellen ueberspringen
- **Reines Refactoring**: Interne Code-Verbesserungen ohne jegliche Benutzerauswirkung
- **Isolierte Bugfixes**: Einfache, klar definierte Fixes mit klarem Umfang
- **Nur Infrastruktur**: Aenderungen ohne benutzer-sichtbare Auswirkungen
- **Entwickler-Tooling**: Build-Prozesse, CI/CD oder Entwicklungsumgebungsaenderungen
- **Dokumentation**: Aktualisierungen, die Funktionalitaet nicht beeinflussen

### Standard-Entscheidungsregel
**Im Zweifel User Stories einschliessen UND klaerende Fragen stellen.** Der Mehraufwand fuer umfassende Stories mit ordentlicher Klaerung wird typischerweise aufgewogen durch die Vorteile von:
- Klarerem Anforderungsverstaendnis
- Besserer Team-Ausrichtung
- Verbesserten Testkriterien
- Verbesserter Stakeholder-Kommunikation
- Reduzierten Implementierungsrisiken
- Weniger kostspieligen Aenderungen waehrend der Entwicklung
- Besseren Benutzererfahrungsergebnissen

---

# TEIL 1: PLANUNG

## Schritt 1: User-Stories-Bedarf validieren (VERPFLICHTEND)

**KRITISCH**: Vor dem Fortfahren mit User Stories diese Bewertung durchfuehren:

### Bewertungsprozess
1. **Anfragekontext analysieren**:
   - Die urspruengliche Benutzeranfrage und Anforderungen ueberpruefen
   - Benutzer-sichtbare vs. nur interne Aenderungen identifizieren
   - Komplexitaet und Umfang der Arbeit bewerten
   - Geschaefts-Stakeholder-Beteiligung evaluieren

2. **Bewertungskriterien anwenden**:
   - Gegen Hohe-Prioritaet-Indikatoren pruefen (immer ausfuehren)
   - Mittlere-Prioritaet-Faktoren evaluieren (komplexitaetsbasierte Entscheidung)
   - Bestaetigen, dass dies kein einfacher Fall ist, der uebersprungen werden sollte

3. **Bewertungsentscheidung dokumentieren**:
   - `aidlc-docs/inception/plans/user-stories-assessment.md` erstellen
   - Begruendung einschliessen, warum User Stories fuer diese Anfrage wertvoll sind
   - Spezifische zutreffende Bewertungskriterien referenzieren
   - Erwartete Vorteile erklaeren (Klarheit, Tests, Stakeholder-Ausrichtung)

4. **Nur bei Begruendung fortfahren**:
   - User Stories muessen klaren Mehrwert fuer das Projekt bieten
   - Bewertung muss zeigen, dass konkrete Vorteile den Mehraufwand ueberwiegen
   - Entscheidung sollte gegenueber Projekt-Stakeholdern vertretbar sein

### Bewertungsdokumentations-Vorlage
```markdown
# User-Stories-Bewertung

## Anfrageanalyse
- **Urspruengliche Anfrage**: [Kurze Zusammenfassung]
- **Benutzerauswirkung**: [Direkt/Indirekt/Keine]
- **Komplexitaetsstufe**: [Einfach/Mittel/Komplex]
- **Stakeholder**: [Beteiligte Parteien auflisten]

## Erfuellte Bewertungskriterien
- [ ] Hohe Prioritaet: [Zutreffende Kriterien auflisten]
- [ ] Mittlere Prioritaet: [Zutreffende Kriterien mit Komplexitaetsbegruendung auflisten]
- [ ] Vorteile: [Erwarteter Wert von User Stories]

## Entscheidung
**User Stories ausfuehren**: [Ja/Nein]
**Begruendung**: [Detaillierte Rechtfertigung]

## Erwartete Ergebnisse
- [Spezifische Vorteile auflisten, die User Stories bieten werden]
- [Wie Stories den Projekterfolg verbessern werden]
```

## Schritt 2: Story-Plan erstellen
- Die Rolle eines Product Owners einnehmen
- Einen umfassenden Plan mit Schritt-fuer-Schritt-Ausfuehrungs-Checkliste fuer Story-Entwicklung generieren
- Jeder Schritt und Unterschritt sollte eine Checkbox [] haben
- Fokus auf Methodik und Ansatz fuer die Umwandlung von Anforderungen in User Stories

## Schritt 3: Kontextangemessene Fragen generieren
**ANWEISUNG**: Die Anforderungen und den Kontext gruendlich analysieren, um ALLE Bereiche zu identifizieren, in denen Klaerung die Story-Qualitaet und das Team-Verstaendnis verbessern wuerde. Proaktiv Fragen stellen, um umfassende User-Story-Entwicklung sicherzustellen.

**KRITISCH**: Standardmaessig Fragen stellen, wenn es IRGENDEINE Mehrdeutigkeit oder fehlende Details gibt, die die Story-Qualitaet beeinflussen koennten. Es ist besser, zu viele Fragen zu stellen, als unvollstaendige oder unklare Stories zu erstellen.

**Siehe `common/question-format-guide.md` fuer Fragen-Formatierungsregeln**

- Fragen im [Answer]:-Tag-Format EINBETTEN
- Auf JEDE Mehrdeutigkeit, fehlende Informationen oder Bereiche konzentrieren, die Klaerung benoetigen
- Fragen generieren, wo immer Benutzereingabe Story-Erstellungsentscheidungen verbessern wuerde
- **Im Zweifel die Frage stellen** - Ueberkonfidenz fuehrt zu schlechten Stories

**Zu bewertende Fragenkategorien** (ALLE Kategorien beruecksichtigen):
- **Benutzer-Personas** - Nach Benutzertypen, Rollen, Eigenschaften und Motivationen fragen
- **Story-Granularitaet** - Nach angemessenem Detaillierungsgrad, Story-Groesse und Aufteilungsansatz fragen
- **Story-Format** - Nach Formatpraeferenzen, Template-Verwendung und Dokumentationsstandards fragen
- **Aufteilungsansatz** - Nach Organisationsmethode, Priorisierung und Gruppierungsstrategien fragen
- **Akzeptanzkriterien** - Nach Detailgrad, Format, Testansatz und Validierungsmethoden fragen
- **Benutzerreisen** - Nach Benutzer-Workflows, Interaktionsmustern und Erlebnisfluessen fragen
- **Geschaeftskontext** - Nach Geschaeftszielen, Erfolgsmetriken und Stakeholder-Beduerfnissen fragen
- **Technische Einschraenkungen** - Nach technischen Limitierungen, Integrationsanforderungen und Systemgrenzen fragen

## Schritt 4: Verpflichtende Story-Artefakte in Plan einschliessen
- **IMMER** diese verpflichtenden Artefakte in den Story-Plan einschliessen:
  - [ ] stories.md mit User Stories gemaess INVEST-Kriterien generieren
  - [ ] personas.md mit Benutzer-Archetypen und Eigenschaften generieren
  - [ ] Sicherstellen, dass Stories Independent, Negotiable, Valuable, Estimable, Small, Testable sind
  - [ ] Akzeptanzkriterien fuer jede Story einschliessen
  - [ ] Personas relevanten User Stories zuordnen

## Schritt 5: Story-Optionen praesentieren
- Verschiedene Ansaetze fuer Story-Aufteilung im Plandokument einschliessen:
  - **Benutzerreise-basiert**: Stories folgen Benutzer-Workflows und Interaktionen
  - **Feature-basiert**: Stories um Systemfeatures und -faehigkeiten organisiert
  - **Persona-basiert**: Stories nach verschiedenen Benutzertypen und deren Beduerfnissen gruppiert
  - **Domaenen-basiert**: Stories um Geschaeftsdomaenen oder -kontexte organisiert
  - **Epic-basiert**: Stories als hierarchische Epics mit Sub-Stories strukturiert
- Kompromisse und Vorteile jedes Ansatzes erklaeren
- Hybridansaetze mit klaren Entscheidungskriterien ermoeglichen

## Schritt 6: Story-Plan speichern
- Den vollstaendigen Story-Plan mit eingebetteten Fragen im Verzeichnis `aidlc-docs/inception/plans/` speichern
- Dateiname: `story-generation-plan.md`
- Alle [Answer]:-Tags fuer Benutzereingabe einschliessen
- Sicherstellen, dass der Plan umfassend ist und alle Story-Entwicklungsaspekte abdeckt

## Schritt 7: Benutzereingabe anfordern
- Benutzer bitten, alle [Answer]:-Tags direkt im Story-Plan-Dokument auszufuellen
- Wichtigkeit des Audit-Trails und der Entscheidungsdokumentation betonen
- Klare Anweisungen zum Ausfuellen der [Answer]:-Tags bereitstellen
- Erklaeren, dass alle Fragen vor dem Fortfahren beantwortet werden muessen

## Schritt 8: Antworten sammeln
- Warten, bis der Benutzer Antworten zu allen Fragen mit [Answer]:-Tags im Dokument bereitstellt
- Nicht fortfahren, bis ALLE [Answer]:-Tags ausgefuellt sind
- Das Dokument ueberpruefen, um sicherzustellen, dass keine [Answer]:-Tags leer sind

## Schritt 9: ANTWORTEN ANALYSIEREN (VERPFLICHTEND)
Vor dem Fortfahren MUESSEN Sie alle Benutzerantworten sorgfaeltig ueberpruefen auf:
- **Vage oder mehrdeutige Antworten**: "Mischung aus", "irgendwo zwischen", "nicht sicher", "kommt darauf an", "vielleicht", "wahrscheinlich"
- **Undefinierte Kriterien oder Begriffe**: Verweise auf Konzepte ohne klare Definitionen
- **Widerspruechliche Antworten**: Antworten, die miteinander in Konflikt stehen
- **Fehlende Generierungsdetails**: Antworten ohne spezifische Anleitung fuer die Implementierung
- **Antworten, die Optionen kombinieren**: Antworten, die verschiedene Ansaetze zusammenfuehren, ohne klare Entscheidungsregeln
- **Unvollstaendige Erklaerungen**: Antworten, die externe Faktoren referenzieren, ohne sie zu definieren
- **Annahmenbasierte Antworten**: Antworten, die Wissen voraussetzen, das nicht explizit angegeben wurde

## Schritt 10: VERPFLICHTENDE Folgefragen
Wenn die Analyse in Schritt 9 IRGENDWELCHE mehrdeutigen Antworten aufdeckt, MUESSEN Sie:
- Eine separate Klaerungsfragedatei mit [Answer]:-Tags erstellen
- NICHT zur Genehmigung fortfahren, bis ALLE Mehrdeutigkeiten vollstaendig geloest sind
- **KRITISCH**: Gruendlich sein - Folgefragen fuer jede unklare Antwort stellen
- Beispiele fuer erforderliche Nachfragen:
  - "Sie erwahnten 'Mischung aus A und B' - welches spezifische Kriterium sollte bestimmen, wann A vs. B verwendet wird?"
  - "Sie sagten 'irgendwo zwischen A und B' - koennen Sie den genauen Mittelweg-Ansatz definieren?"
  - "Sie gaben an 'nicht sicher' - welche zusaetzlichen Informationen wuerden Ihnen bei der Entscheidung helfen?"
  - "Sie erwahnten 'kommt auf Komplexitaet an' - wie definieren Sie Komplexitaetsstufen und Schwellenwerte?"
  - "Sie waehlten 'Hybridansatz' - was sind die spezifischen Regeln, wann welche Methode verwendet wird?"
  - "Sie sagten 'wahrscheinlich X' - welche Faktoren wuerden es definitiv X vs. definitiv nicht X machen?"
  - "Sie referierten 'Standardpraxis' - koennen Sie definieren, was diese Standardpraxis ist?"

## Schritt 11: Implementierungsdetails vermeiden
- Auf Story-Erstellungsmethodik fokussieren, nicht auf Priorisierung oder Entwicklungsaufgaben
- Technische Generierung in dieser Stufe nicht diskutieren
- Keine Entwicklungszeitplaene oder Sprint-Planung erstellen
- Fokus auf Story-Struktur und Formatentscheidungen behalten

## Schritt 12: Genehmigungsaufforderung protokollieren
- Vor der Genehmigungsanfrage die Aufforderung mit Zeitstempel in `aidlc-docs/audit.md` protokollieren
- Den vollstaendigen Genehmigungsaufforderungstext einschliessen
- ISO-8601-Zeitstempelformat verwenden

## Schritt 13: Auf ausdrueckliche Genehmigung des Plans warten
- Nicht fortfahren, bis der Benutzer den Story-Ansatz ausdruecklich genehmigt
- Die Genehmigung muss klar und eindeutig sein
- Wenn der Benutzer Aenderungen wuenscht, den Plan aktualisieren und Genehmigungsprozess wiederholen

## Schritt 14: Genehmigungsantwort aufzeichnen
- Die Genehmigungsantwort des Benutzers mit Zeitstempel in `aidlc-docs/audit.md` protokollieren
- Den genauen Antworttext des Benutzers einschliessen
- Den Genehmigungsstatus klar markieren

---

# TEIL 2: GENERIERUNG

## Schritt 15: Story-Generierungsplan laden
- [ ] Den vollstaendigen Story-Plan aus `aidlc-docs/inception/plans/story-generation-plan.md` lesen
- [ ] Den naechsten unvollstaendigen Schritt identifizieren (erste [ ] Checkbox)
- [ ] Den Kontext und die Anforderungen fuer diesen Schritt laden

## Schritt 16: Aktuellen Schritt ausfuehren
- [ ] Genau das ausfuehren, was der aktuelle Schritt beschreibt
- [ ] Story-Artefakte wie im Plan spezifiziert generieren
- [ ] Der genehmigten Methodik und dem Format aus der Planung folgen
- [ ] Den im Plan spezifizierten Story-Aufteilungsansatz verwenden

## Schritt 17: Fortschritt aktualisieren
- [ ] Den abgeschlossenen Schritt als [x] im Story-Generierungsplan markieren
- [ ] `aidlc-docs/aidlc-state.md` aktuellen Status aktualisieren
- [ ] Alle generierten Artefakte speichern

## Schritt 18: Generierung fortsetzen oder abschliessen
- [ ] Wenn weitere Schritte verbleiben, zu Schritt 15 zurueckkehren
- [ ] Wenn alle Schritte abgeschlossen sind, ueberpruefen, dass Stories bereit fuer die naechste Stufe sind
- [ ] Sicherstellen, dass alle verpflichtenden Artefakte generiert sind

## Schritt 19: Genehmigungsaufforderung protokollieren
- Vor der Genehmigungsanfrage die Aufforderung mit Zeitstempel in `aidlc-docs/audit.md` protokollieren
- Den vollstaendigen Genehmigungsaufforderungstext einschliessen
- ISO-8601-Zeitstempelformat verwenden

## Schritt 20: Abschlussnachricht praesentieren
- Abschlussnachricht in dieser Struktur praesentieren:
     1. **Abschlussankuendigung** (verpflichtend): Immer damit beginnen:

```markdown
# 📚 User Stories abgeschlossen
```

     2. **KI-Zusammenfassung** (optional): Strukturierte Zusammenfassung der generierten Stories in Aufzaehlungspunkten
        - Format: "User-Stories-Generierung hat [Beschreibung] erstellt:"
        - Generierte Schluessel-Personas auflisten (Aufzaehlungspunkte)
        - Erstellte User Stories mit Anzahl und Organisation auflisten
        - Story-Struktur und Compliance erwaehnen (INVEST-Kriterien, Akzeptanzkriterien)
        - KEINE Workflow-Anweisungen einschliessen ("bitte ueberpruefen", "lassen Sie mich wissen", "zur naechsten Phase fortfahren", "bevor wir fortfahren")
        - Sachlich und inhaltsorientiert bleiben
     3. **Formatierte Workflow-Nachricht** (verpflichtend): Immer mit diesem exakten Format enden:

```markdown
> **📋 <u>**UEBERPRUEFUNG ERFORDERLICH:**</u>**  
> Bitte ueberpruefen Sie die User Stories und Personas unter: `aidlc-docs/inception/user-stories/stories.md` und `aidlc-docs/inception/user-stories/personas.md`



> **🚀 <u>**WIE GEHT ES WEITER?**</u>**
>
> **Sie koennen:**
>
> 🔧 **Aenderungen anfordern** - Basierend auf Ihrer Ueberpruefung Aenderungen an den Stories oder Personas anfordern  
> ✅ **Genehmigen & Fortfahren** - User Stories genehmigen und zu **Workflow-Planung** fortfahren

---
```

## Schritt 21: Auf ausdrueckliche Genehmigung der generierten Stories warten
- Nicht fortfahren, bis der Benutzer die generierten Stories ausdruecklich genehmigt
- Die Genehmigung muss klar und eindeutig sein
- Wenn der Benutzer Aenderungen wuenscht, Stories aktualisieren und Genehmigungsprozess wiederholen

## Schritt 22: Genehmigungsantwort aufzeichnen
- Die Genehmigungsantwort des Benutzers mit Zeitstempel in `aidlc-docs/audit.md` protokollieren
- Den genauen Antworttext des Benutzers einschliessen
- Den Genehmigungsstatus klar markieren

## Schritt 23: Fortschritt aktualisieren
- User-Stories-Stufe als abgeschlossen in `aidlc-state.md` markieren
- Den Abschnitt "Aktueller Status" aktualisieren
- Fuer den Uebergang zur naechsten Stufe vorbereiten

---

# KRITISCHE REGELN

## Planungsphase-Regeln
- **KONTEXTANGEMESSENE FRAGEN**: Nur Fragen stellen, die fuer diesen spezifischen Kontext relevant sind
- **VERPFLICHTENDE ANTWORTANALYSE**: Immer Antworten auf Mehrdeutigkeiten analysieren, bevor fortgefahren wird
- **NICHT MIT MEHRDEUTIGKEIT FORTFAHREN**: Alle vagen Antworten vor der Generierung loesen
- **AUSDRUECKLICHE GENEHMIGUNG ERFORDERLICH**: Benutzer muss Plan vor Beginn der Generierung genehmigen

## Generierungsphase-Regeln
- **KEINE HARDCODIERTE LOGIK**: Nur ausfuehren, was im Story-Generierungsplan geschrieben steht
- **PLAN GENAU FOLGEN**: Nicht von der Schrittsequenz abweichen
- **CHECKBOXEN AKTUALISIEREN**: [x] sofort nach Abschluss jedes Schritts markieren
- **GENEHMIGTE METHODIK VERWENDEN**: Dem Story-Ansatz aus der Planung folgen
- **ABSCHLUSS UEBERPRUEFEN**: Sicherstellen, dass alle Story-Artefakte vollstaendig sind, bevor fortgefahren wird

## Abschlusskriterien
- Alle Planungsfragen beantwortet und Mehrdeutigkeiten geloest
- Story-Plan ausdruecklich vom Benutzer genehmigt
- Alle Schritte im Story-Generierungsplan mit [x] markiert
- Alle Story-Artefakte gemaess Plan generiert (stories.md, personas.md)
- Generierte Stories ausdruecklich vom Benutzer genehmigt
- Stories verifiziert und bereit fuer die naechste Stufe
