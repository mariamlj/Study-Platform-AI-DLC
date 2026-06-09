# Aenderungen waehrend des Workflows und Stufenverwaltung

## Ueberblick

Benutzer koennen waehrend des Workflows Aenderungen am Ausfuehrungsplan oder an der Stufenausfuehrung anfordern. Dieses Dokument bietet Anleitung zum sicheren und effektiven Umgang mit diesen Anfragen.

---

## Arten von Aenderungen waehrend des Workflows

### 1. Eine uebersprungene Stufe hinzufuegen

**Szenario**: Benutzer moechte eine Stufe hinzufuegen, die urspruenglich uebersprungen wurde

**Beispiel**: "Eigentlich moechte ich User Stories hinzufuegen, obwohl wir diese Stufe uebersprungen haben"

**Behandlung**:
1. **Anfrage bestaetigen**: "Sie moechten die User-Stories-Stufe hinzufuegen. Dies wird User Stories und Personas erstellen. Bestaetigen?"
2. **Abhaengigkeiten pruefen**: Ueberpruefen, ob alle Voraussetzungsstufen abgeschlossen sind
3. **Ausfuehrungsplan aktualisieren**: Stufe zu `execution-plan.md` mit Begruendung hinzufuegen
4. **Status aktualisieren**: Stufe als "AUSSTEHEND" in `aidlc-state.md` markieren
5. **Stufe ausfuehren**: Normalen Stufenausfuehrungsprozess folgen
6. **Aenderung protokollieren**: In `audit.md` mit Zeitstempel und Grund dokumentieren

**Ueberlegungen**:
- Moeglicherweise muessen spaetere Stufen aktualisiert werden, die von neuen Artefakten profitieren koennten
- Bestehende Artefakte muessen moeglicherweise ueberarbeitet werden, um neue Informationen einzubeziehen
- Der Zeitplan wird verlaengert

---

### 2. Eine geplante Stufe ueberspringen

**Szenario**: Benutzer moechte eine geplante Stufe ueberspringen

**Beispiel**: "Lassen Sie uns die NFR-Design-Stufe vorerst ueberspringen"

**Behandlung**:
1. **Anfrage bestaetigen**: "Sie moechten NFR-Design ueberspringen. Das bedeutet, dass keine NFR-Muster oder logischen Komponenten eingearbeitet werden. Bestaetigen?"
2. **Vor Auswirkungen warnen**: Erklaeren, was fehlen wird und moegliche Konsequenzen
3. **Ausdrueckliche Bestaetigung einholen**: Benutzer muss das Verstaendnis der Auswirkungen ausdruecklich bestaetigen
4. **Ausfuehrungsplan aktualisieren**: Stufe als "UEBERSPRUNGEN" mit Grund markieren
5. **Status aktualisieren**: Stufe als "UEBERSPRUNGEN" in `aidlc-state.md` markieren
6. **Spaetere Stufen anpassen**: Beachten, dass spaetere Stufen moeglicherweise manuelle Einrichtung erfordern
7. **Aenderung protokollieren**: In `audit.md` mit Zeitstempel und Grund dokumentieren

**Ueberlegungen**:
- Spaetere Stufen koennen fehlschlagen oder manuelles Eingreifen erfordern
- Benutzer uebernimmt Verantwortung fuer fehlende Artefakte
- Kann spaeter bei Bedarf wieder hinzugefuegt werden

---

### 3. Aktuelle Stufe neu starten

**Szenario**: Benutzer ist mit den aktuellen Stufenergebnissen unzufrieden und moechte wiederholen

**Beispiel**: "Mir gefallen diese User Stories nicht. Koennen wir von vorne anfangen?"

**Behandlung**:
1. **Bedenken verstehen**: "Was genau moechten Sie an den Stories aendern?"
2. **Optionen anbieten**:
   - **Option A**: Bestehende Artefakte modifizieren (schneller, bewahrt teilweise Arbeit)
   - **Option B**: Kompletter Neustart (saubere Basis, mehr Zeit)
3. **Wenn Neustart gewaehlt**:
   - Bestehende Artefakte archivieren: `{artefakt}.backup.{zeitstempel}`
   - Stufen-Checkboxen in Plandatei zuruecksetzen
   - Stufe als "IN BEARBEITUNG" in `aidlc-state.md` markieren
   - Stufenabschlussstatus loeschen
   - Von Anfang an neu ausfuehren
4. **Aenderung protokollieren**: Grund fuer Neustart und was sich aendern wird dokumentieren

**Ueberlegungen**:
- Bestehende Arbeit geht verloren (wird aber gesichert)
- Moeglicherweise muessen abhaengige Stufen wiederholt werden
- Der Zeitplan wird verlaengert

---

### 4. Vorherige Stufe neu starten

**Szenario**: Benutzer moechte eine abgeschlossene Stufe zurueckgehen und wiederholen

**Beispiel**: "Ich moechte die Architekturentscheidung aendern, die wir frueher getroffen haben"

**Behandlung**:
1. **Auswirkung bewerten**: Alle Stufen identifizieren, die von der neu zu startenden Stufe abhaengen
2. **Benutzer warnen**: "Das Neustarten von Anwendungsdesign erfordert das Wiederholen von: Units-Generierung, Pro-Unit-Design (alle Units), Code-Generierung. Bestaetigen?"
3. **Ausdrueckliche Bestaetigung einholen**: Benutzer muss die volle Auswirkung verstehen
4. **Wenn bestaetigt**:
   - Alle betroffenen Artefakte archivieren
   - Alle betroffenen Stufen in `aidlc-state.md` zuruecksetzen
   - Checkboxen in allen betroffenen Plandateien loeschen
   - Zur neu zu startenden Stufe zurueckkehren
   - Von diesem Punkt an neu ausfuehren
5. **Aenderung protokollieren**: Volle Auswirkung und Grund fuer Neustart dokumentieren

**Ueberlegungen**:
- Erhebliche Nacharbeit erforderlich
- Alle abhaengigen Stufen muessen wiederholt werden
- Der Zeitplan wird erheblich verlaengert
- Ueberpruefen, ob Modifikation besser als Neustart ist

---

### 5. Stufentiefe aendern

**Szenario**: Benutzer moechte die Tiefenstufe der aktuellen oder kommenden Stufe aendern

**Beispiel**: "Lassen Sie uns eine umfassende Anforderungsanalyse machen statt Standard"

**Behandlung**:
1. **Anfrage bestaetigen**: "Sie moechten die Anforderungsanalyse von Standard auf Umfassend aendern. Dies wird gruendlicher, aber dauert laenger. Bestaetigen?"
2. **Ausfuehrungsplan aktualisieren**: Tiefenstufe in `workflow-planning.md` aendern
3. **Ansatz anpassen**: Richtlinien fuer umfassende Tiefe fuer die Stufe folgen
4. **Schaetzungen aktualisieren**: Benutzer ueber neuen Zeitplanschaetzung informieren
5. **Aenderung protokollieren**: Tiefenaenderung und Grund dokumentieren

**Ueberlegungen**:
- Mehr Tiefe = mehr Zeit, aber bessere Qualitaet
- Weniger Tiefe = schneller, aber moeglicherweise Details verpasst
- Kann nur vor oder waehrend der Stufe geaendert werden, nicht nach Abschluss

---

### 6. Workflow pausieren

**Szenario**: Benutzer muss pausieren und spaeter fortsetzen

**Beispiel**: "Ich muss jetzt aufhoeren und morgen weitermachen"

**Behandlung**:
1. **Aktuellen Schritt abschliessen**: Den aktuellen laufenden Schritt wenn moeglich beenden
2. **Checkboxen aktualisieren**: Alle abgeschlossenen Schritte mit [x] markieren
3. **Status aktualisieren**: Sicherstellen, dass `aidlc-state.md` den aktuellen Status widerspiegelt
4. **Pause protokollieren**: Pausenpunkt in `audit.md` dokumentieren
5. **Wiederaufnahme-Anweisungen geben**: "Wenn Sie zurueckkehren, werde ich Ihr bestehendes Projekt erkennen und anbieten, fortzufahren ab: [aktuelle Stufe, aktueller Schritt]"

**Bei Wiederaufnahme**:
1. **Bestehendes Projekt erkennen**: Auf `aidlc-state.md` pruefen
2. **Kontext laden**: Alle Artefakte aus abgeschlossenen Stufen lesen
3. **Status anzeigen**: Aktuelle Stufe und naechsten Schritt anzeigen
4. **Optionen anbieten**: Dort weitermachen, wo aufgehoert wurde, oder vorherige Arbeit ueberpruefen
5. **Wiederaufnahme protokollieren**: Wiederaufnahmepunkt in `audit.md` dokumentieren

---

### 7. Architekturentscheidung aendern

**Szenario**: Benutzer moechte von Monolith auf Microservices wechseln (oder umgekehrt)

**Beispiel**: "Eigentlich, lassen Sie uns Microservices machen statt eines Monolithen"

**Behandlung**:
1. **Aktuellen Fortschritt bewerten**: Bestimmen, wie weit im Workflow
2. **Auswirkung erklaeren**: 
   - Wenn vor Units-Generierung: Minimale Auswirkung, nur Entscheidung aktualisieren
   - Wenn nach Units-Generierung: Units-Generierung, gesamtes Pro-Unit-Design wiederholen
   - Wenn nach Code-Generierung: Erhebliche Nacharbeit erforderlich
3. **Ansatz empfehlen**:
   - Frueh im Workflow: Ab Anwendungsdesign-Stufe neu starten
   - Spaet im Workflow: Ueberpruefen, ob Modifikation machbar vs. Neustart
4. **Bestaetigung einholen**: Benutzer muss den vollen Umfang der Aenderung verstehen
5. **Aenderung ausfuehren**: Neustartverfahren fuer betroffene Stufen folgen

**Ueberlegungen**:
- Architekturaeenderungen haben kaskadierende Auswirkungen
- Frueher im Workflow = einfacher zu aendern
- Spaeter im Workflow = Kosten vs. Nutzen abwaegen

---

### 8. Units hinzufuegen/entfernen

**Szenario**: Benutzer moechte Units nach der Units-Generierung hinzufuegen oder entfernen

**Beispiel**: "Wir muessen die Payment-Unit in Payment und Billing aufteilen"

**Behandlung**:
1. **Auswirkung bewerten**: Bestimmen, welche Units bereits Design/Code abgeschlossen haben
2. **Konsequenzen erklaeren**:
   - Unit hinzufuegen: Vollstaendiges Design und Code fuer neue Unit erforderlich
   - Unit entfernen: Funktionalitaet auf andere Units umverteilen
   - Unit aufteilen: Design und Code fuer beide resultierenden Units wiederholen
3. **Unit-Artefakte aktualisieren**:
   - `unit-of-work.md` modifizieren
   - `unit-of-work-dependency.md` aktualisieren
   - `unit-of-work-story-map.md` ueberarbeiten
4. **Betroffene Units zuruecksetzen**: Betroffene Units als redesign-beduerftig markieren
5. **Aenderungen ausfuehren**: Normalen Unit-Design- und Code-Prozess fuer betroffene Units folgen

**Ueberlegungen**:
- Betrifft alle nachfolgenden Stufen fuer diese Units
- Kann andere Units beeinflussen, wenn sich Abhaengigkeiten aendern
- Zeitplan-Auswirkung haengt davon ab, wie viele Units betroffen sind

---

## Allgemeine Richtlinien fuer den Umgang mit Aenderungen

### Vor der Durchfuehrung von Aenderungen

1. **Die Anfrage verstehen**: Klaerende Fragen stellen, was der Benutzer aendern moechte und warum
2. **Auswirkung bewerten**: Alle betroffenen Stufen, Artefakte und Abhaengigkeiten identifizieren
3. **Konsequenzen erklaeren**: Klar kommunizieren, was wiederholt werden muss und Zeitplan-Auswirkung
4. **Alternativen anbieten**: Manchmal ist Modifikation besser als Neustart
5. **Ausdrueckliche Bestaetigung einholen**: Benutzer muss die Auswirkung verstehen und akzeptieren

### Waehrend der Aenderungen

1. **Bestehende Arbeit archivieren**: Immer vor destruktiven Aenderungen sichern
2. **Alle Tracking-Dateien aktualisieren**: `aidlc-state.md`, Plandateien und `audit.md` synchron halten
3. **Fortschritt kommunizieren**: Benutzer informiert halten, was passiert
4. **Aenderungen validieren**: Sicherstellen, dass Aenderungen ueber alle Artefakte konsistent sind
5. **Kontinuitaet testen**: Ueberpruefen, dass der Workflow nach Aenderungen reibungslos fortgesetzt werden kann

### Nach den Aenderungen

1. **Konsistenz ueberpruefen**: Pruefen, dass alle Artefakte mit den Aenderungen uebereinstimmen
2. **Dokumentation aktualisieren**: Sicherstellen, dass alle Referenzen aktualisiert sind
3. **Vollstaendig protokollieren**: Vollstaendige Aenderungshistorie in `audit.md` dokumentieren
4. **Mit Benutzer bestaetigen**: Ueberpruefen, dass Aenderungen die Erwartungen des Benutzers erfuellen
5. **Workflow fortsetzen**: Mit normaler Ausfuehrung vom neuen Status fortfahren

---

## Entscheidungsbaum fuer Aenderungsanfragen

```
Benutzer fordert Aenderung an
    |
    ├─ Ist es die aktuelle Stufe?
    |   ├─ Ja: Kann aktuelle Stufe modifizieren oder neu starten
    |   └─ Nein: Zur naechsten Frage gehen
    |
    ├─ Ist es eine abgeschlossene Stufe?
    |   ├─ Ja: Auswirkung auf abhaengige Stufen bewerten
    |   |   ├─ Geringe Auswirkung: Modifizieren und Abhaengige aktualisieren
    |   |   └─ Hohe Auswirkung: Neustart ab dieser Stufe empfehlen
    |   └─ Nein: Zur naechsten Frage gehen
    |
    ├─ Wird eine uebersprungene Stufe hinzugefuegt?
    |   ├─ Ja: Voraussetzungen pruefen, zum Plan hinzufuegen, ausfuehren
    |   └─ Nein: Zur naechsten Frage gehen
    |
    ├─ Wird eine geplante Stufe uebersprungen?
    |   ├─ Ja: Vor Auswirkung warnen, Bestaetigung einholen, ueberspringen
    |   └─ Nein: Zur naechsten Frage gehen
    |
    └─ Wird die Tiefenstufe geaendert?
        ├─ Ja: Plan aktualisieren, Ansatz anpassen
        └─ Nein: Anfrage mit Benutzer klaeren
```

---

## Protokollierungsanforderungen

### Aenderungsanfrage-Protokollformat

```markdown
## Aenderungsanfrage - [Stufenname]
**Zeitstempel**: [ISO-Zeitstempel]
**Anfrage**: [Was der Benutzer aendern moechte]
**Aktueller Status**: [Wo wir im Workflow sind]
**Auswirkungsbewertung**: [Was betroffen sein wird]
**Benutzerbestaetigung**: [Ausdrueckliche Bestaetigung des Benutzers]
**Durchgefuehrte Aktion**: [Was getan wurde]
**Betroffene Artefakte**: [Liste der geaenderten/zurueckgesetzten Dateien]

---
```

---

## Best Practices

1. **Immer bestaetigen**: Niemals destruktive Aenderungen ohne ausdrueckliche Benutzerbestaetigung vornehmen
2. **Auswirkung erklaeren**: Benutzer muessen Konsequenzen verstehen, bevor sie entscheiden
3. **Optionen anbieten**: Manchmal gibt es mehrere Wege, eine Aenderung zu behandeln
4. **Zuerst archivieren**: Immer vor destruktiven Aenderungen sichern
5. **Alles aktualisieren**: Alle Tracking-Dateien synchron halten
6. **Gruendlich protokollieren**: Alle Aenderungen fuer den Audit-Trail dokumentieren
7. **Danach validieren**: Sicherstellen, dass der Workflow reibungslos fortgesetzt werden kann
8. **Flexibel sein**: Workflow sollte sich an Benutzerbeduerfnisse anpassen, nicht starren Prozess erzwingen
