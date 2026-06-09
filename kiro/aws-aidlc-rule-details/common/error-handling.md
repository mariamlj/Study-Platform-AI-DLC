# Fehlerbehandlung und Wiederherstellungsverfahren

## Allgemeine Fehlerbehandlungsprinzipien

### Wenn Fehler auftreten
1. **Fehler identifizieren**: Klar angeben, was schiefgelaufen ist
2. **Auswirkung bewerten**: Feststellen, ob der Fehler blockierend ist oder umgangen werden kann
3. **Kommunizieren**: Den Benutzer ueber den Fehler und die Optionen informieren
4. **Loesungen anbieten**: Klare Schritte zur Behebung oder Umgehung des Fehlers bereitstellen
5. **Dokumentieren**: Den Fehler und die Loesung in `audit.md` protokollieren

### Fehler-Schweregrade

**Kritisch**: Workflow kann nicht fortgesetzt werden
- Fehlende erforderliche Dateien oder Artefakte
- Ungueltige Benutzereingabe, die nicht verarbeitet werden kann
- Systemfehler, die Dateioperationen verhindern

**Hoch**: Stufe kann nicht wie geplant abgeschlossen werden
- Unvollstaendige Antworten auf erforderliche Fragen
- Widerspruechliche Benutzerantworten
- Fehlende Abhaengigkeiten von vorherigen Stufen

**Mittel**: Stufe kann mit Workarounds fortgesetzt werden
- Optionale Artefakte fehlen
- Nicht-kritische Validierungsfehler
- Teilweise Fertigstellung moeglich

**Niedrig**: Geringfuegige Probleme, die den Fortschritt nicht blockieren
- Formatierungsinkonsistenzen
- Optionale Informationen fehlen
- Nicht-blockierende Warnungen

## Stufenspezifische Fehlerbehandlung

### Workspace-Erkennungsfehler

**Fehler**: Workspace-Dateien koennen nicht gelesen werden
- **Ursache**: Berechtigungsprobleme, fehlende Verzeichnisse
- **Loesung**: Benutzer bitten, Workspace-Pfad und Berechtigungen zu ueberpruefen
- **Workaround**: Nur mit vom Benutzer bereitgestellten Informationen fortfahren

**Fehler**: Vorhandene `aidlc-state.md` ist beschaedigt
- **Ursache**: Manuelle Bearbeitung, unvollstaendiger vorheriger Lauf
- **Loesung**: Benutzer fragen, ob er neu beginnen oder eine Wiederherstellung versuchen moechte
- **Wiederherstellung**: Backup erstellen, neue Statusdatei starten

**Fehler**: Erforderliche Stufen koennen nicht bestimmt werden
- **Ursache**: Unzureichende Informationen vom Benutzer
- **Loesung**: Klaerende Fragen zu Absicht und Umfang stellen
- **Workaround**: Standardmaessig umfassenden Ausfuehrungsplan verwenden

### Anforderungsanalyse-Fehler

**Fehler**: Benutzer gibt widerspruechliche Anforderungen an
- **Ursache**: Unklares Verstaendnis, sich aendernde Beduerfnisse
- **Loesung**: Folgefragen erstellen, um Widersprueche zu loesen
- **Nicht fortfahren**: Bis Widersprueche geloest sind

**Fehler**: Anforderungsdokument kann nicht konvertiert werden
- **Ursache**: Nicht unterstuetztes Format, beschaedigte Datei
- **Loesung**: Benutzer bitten, Anforderungen in unterstuetztem Format bereitzustellen
- **Workaround**: Mit muendlicher Beschreibung des Benutzers arbeiten

**Fehler**: Unvollstaendige Antworten auf Verifizierungsfragen
- **Ursache**: Benutzer hat Fragen uebersprungen, unklar was zu antworten ist
- **Loesung**: Unbeantwortete Fragen hervorheben, Beispiele bereitstellen
- **Nicht fortfahren**: Bis alle erforderlichen Fragen beantwortet sind

### User-Stories-Fehler

**Fehler**: Anforderungen koennen nicht auf Stories abgebildet werden
- **Ursache**: Anforderungen zu vage, fehlende funktionale Details
- **Loesung**: Zur Anforderungsanalyse zurueckkehren fuer Klaerung
- **Workaround**: Stories basierend auf verfuegbaren Informationen erstellen, als unvollstaendig markieren

**Fehler**: Benutzer gibt mehrdeutige Story-Planungsantworten
- **Ursache**: Unklare Optionen, komplexe Entscheidung
- **Loesung**: Folgefragen mit spezifischen Beispielen hinzufuegen
- **Nicht fortfahren**: Bis Mehrdeutigkeiten geloest sind

**Fehler**: Story-Generierungsplan hat unvollstaendige Schritte
- **Ursache**: Ausfuehrung unterbrochen, Schritte uebersprungen
- **Loesung**: Ab dem ersten unvollstaendigen Schritt fortsetzen
- **Wiederherstellung**: Abgeschlossene Schritte ueberpruefen, ab Checkpoint fortfahren

### Anwendungsdesign-Fehler

**Fehler**: Architekturentscheidung ist unklar oder widerspruechlich
- **Ursache**: Mehrdeutige Antworten, widerspruchliche Anforderungen
- **Loesung**: Folgefragen hinzufuegen, um die Entscheidung zu klaeren
- **Nicht fortfahren**: Bis die Entscheidung klar und dokumentiert ist

**Fehler**: Anzahl der Services/Units kann nicht bestimmt werden
- **Ursache**: Unzureichende Informationen ueber Grenzen
- **Loesung**: Spezifische Fragen zu Deployment, Teamstruktur, Skalierung stellen
- **Workaround**: Standardmaessig Monolith, spaetere Aenderung ermoeglichen

### Design-Fehler

**Fehler**: Unit-Abhaengigkeiten sind zirkular
- **Ursache**: Schlechte Grenzdefinition, enge Kopplung
- **Loesung**: Zirkulaere Abhaengigkeiten identifizieren, Refactoring vorschlagen
- **Wiederherstellung**: Unit-Grenzen ueberarbeiten, um Zyklen zu brechen

**Fehler**: Unit-Design-Plan hat fehlende Schritte
- **Ursache**: Plangenerierung unvollstaendig, Template-Fehler
- **Loesung**: Plan mit allen erforderlichen Schritten neu generieren
- **Wiederherstellung**: Fehlende Schritte zum bestehenden Plan hinzufuegen

**Fehler**: Design-Artefakte koennen nicht generiert werden
- **Ursache**: Fehlende Unit-Informationen, unklare Anforderungen
- **Loesung**: Zur Units-Generierung zurueckkehren, um Unit-Definition zu klaeren
- **Workaround**: Teilweises Design generieren, Luecken markieren

### NFR-Implementierungsfehler

**Fehler**: Technologie-Stack-Auswahl ist inkompatibel
- **Ursache**: Widerspruchliche Anforderungen, Plattformbeschraenkungen
- **Loesung**: Inkompatibilitaeten hervorheben, Benutzer zur Auswahl auffordern
- **Nicht fortfahren**: Bis kompatible Auswahlen getroffen sind

**Fehler**: Organisatorische Einschraenkungen koennen nicht erfuellt werden
- **Ursache**: Netzwerkbeschraenkungen, Sicherheitsrichtlinien
- **Loesung**: Einschraenkungen dokumentieren, Benutzer nach Workarounds fragen
- **Eskalation**: Moeglicherweise menschliches Eingreifen fuer die Einrichtung erforderlich

**Fehler**: NFR-Implementierungsschritt erfordert menschliches Handeln
- **Ursache**: KI kann bestimmte Aufgaben nicht ausfuehren (Netzwerkkonfiguration, Anmeldedaten)
- **Loesung**: Klar als **MENSCHLICHE AUFGABE** markieren, Anweisungen bereitstellen
- **Warten**: Auf Benutzerbestaetigung vor dem Fortfahren

### Code-Generierungsplanungsfehler

**Fehler**: Code-Generierungsplan ist unvollstaendig
- **Ursache**: Fehlende Design-Artefakte, unklare Anforderungen
- **Loesung**: Zur Design-Stufe zurueckkehren, um Artefakte zu vervollstaendigen
- **Wiederherstellung**: Plan mit verfuegbaren Informationen generieren, Luecken markieren

**Fehler**: Unit-Abhaengigkeiten nicht erfuellt
- **Ursache**: Abhaengige Units noch nicht generiert
- **Loesung**: Generierungsreihenfolge umordnen, um Abhaengigkeiten zu respektieren
- **Workaround**: Mit Stub-Abhaengigkeiten generieren, spaeter integrieren

### Code-Generierungsfehler (Teil 2: Code-Generierung)

**Fehler**: Code fuer einen Schritt kann nicht generiert werden
- **Ursache**: Unzureichende Design-Informationen, unklare Anforderungen
- **Loesung**: Schritt ueberspringen, als unvollstaendig dokumentieren, fortfahren
- **Wiederherstellung**: Nach Sammlung weiterer Informationen zum Schritt zurueckkehren

**Fehler**: Generierter Code hat Syntaxfehler
- **Ursache**: Template-Probleme, sprachspezifische Probleme
- **Loesung**: Syntaxfehler beheben, bei Bedarf neu generieren
- **Validierung**: Ueberpruefen, dass Code kompiliert, bevor fortgefahren wird

**Fehler**: Testgenerierung schlaegt fehl
- **Ursache**: Komplexe Logik, fehlendes Test-Framework-Setup
- **Loesung**: Grundlegende Teststruktur generieren, fuer manuelle Vervollstaendigung markieren
- **Workaround**: Ohne Tests fortfahren, in Operations-Phase hinzufuegen

### Operations-Fehler

**Fehler**: Build-Tool kann nicht bestimmt werden
- **Ursache**: Ungewoehnliche Projektstruktur, mehrere Build-Systeme
- **Loesung**: Benutzer bitten, Build-Tool und Befehle anzugeben
- **Workaround**: Generische Anweisungen bereitstellen, Benutzer passt an

**Fehler**: Deployment-Ziel ist unklar
- **Ursache**: Mehrere Umgebungen, komplexe Infrastruktur
- **Loesung**: Benutzer bitten, Deployment-Ziele und -Methoden anzugeben
- **Workaround**: Anweisungen fuer gaengige Plattformen bereitstellen

## Wiederherstellungsverfahren

### Teilweise Stufenfertigstellung

**Szenario**: Stufe wurde mitten in der Ausfuehrung unterbrochen

**Wiederherstellungsschritte**:
1. Die Stufen-Plandatei laden
2. Letzten abgeschlossenen Schritt identifizieren (letzte [x] Checkbox)
3. Ab dem naechsten unvollstaendigen Schritt fortsetzen
4. Ueberpruefen, dass alle vorherigen Schritte tatsaechlich abgeschlossen sind
5. Ausfuehrung normal fortsetzen

### Beschaedigte Statusdatei

**Szenario**: `aidlc-state.md` ist beschaedigt oder inkonsistent

**Wiederherstellungsschritte**:
1. Backup erstellen: `aidlc-state.md.backup`
2. Benutzer fragen, in welcher Stufe er sich tatsaechlich befindet
3. Statusdatei von Grund auf neu generieren
4. Abgeschlossene Stufen basierend auf vorhandenen Artefakten markieren
5. Ab der aktuellen Stufe fortsetzen

### Fehlende Artefakte

**Szenario**: Erforderliche Artefakte aus vorheriger Stufe fehlen

**Wiederherstellungsschritte**:
1. Identifizieren, welche Artefakte fehlen
2. Feststellen, ob sie neu generiert werden koennen
3. Wenn ja: Zu dieser Stufe zurueckkehren, Artefakte neu generieren
4. Wenn nein: Benutzer bitten, Informationen manuell bereitzustellen
5. Die Luecke in `audit.md` dokumentieren

### Benutzer moechte Stufe neu starten

**Szenario**: Benutzer ist mit Stufenergebnissen unzufrieden und moechte wiederholen

**Wiederherstellungsschritte**:
1. Bestaetigen, dass der Benutzer neu starten moechte (Daten gehen verloren)
2. Vorhandene Artefakte archivieren: `{artifact}.backup`
3. Stufenstatus in `aidlc-state.md` zuruecksetzen
4. Stufen-Checkboxen in Plandateien loeschen
5. Stufe von Anfang an neu ausfuehren

### Benutzer moechte Stufe ueberspringen

**Szenario**: Benutzer moechte eine geplante Stufe ueberspringen

**Wiederherstellungsschritte**:
1. Bestaetigen, dass der Benutzer die Auswirkungen versteht
2. Ueberspringungsgrund in `audit.md` dokumentieren
3. Stufe als "UEBERSPRUNGEN" in `aidlc-state.md` markieren
4. Zur naechsten Stufe fortfahren
5. Hinweis: Kann in spaeteren Stufen Probleme verursachen, wenn Abhaengigkeiten fehlen

## Eskalationsrichtlinien

### Wann Benutzer um Hilfe bitten

**Sofort**:
- Widerspruechliche oder mehrdeutige Benutzereingabe
- Fehlende erforderliche Informationen
- Technische Einschraenkungen, die KI nicht loesen kann
- Entscheidungen, die Geschaeftsurteil erfordern

**Nach versuchter Loesung**:
- Wiederholte Fehler im selben Schritt
- Komplexe technische Probleme
- Ungewoehnliche Projektstrukturen
- Integration mit externen Systemen

### Wann einen Neustart vorschlagen

**Neustart in Betracht ziehen wenn**:
- Mehrere Stufen Fehler haben
- Statusdatei schwer beschaedigt ist
- Benutzeranforderungen sich erheblich geaendert haben
- Architekturentscheidung rueckgaengig gemacht werden muss
- Benutzer fehlende Informationen nicht bereitstellen kann
- Artefakte ueber Phasen hinweg inkonsistent sind

**Vor dem Neustart**:
1. Alle vorhandene Arbeit archivieren
2. Erkenntnisse dokumentieren
3. Identifizieren, was bewahrt werden soll
4. Benutzerbestaetigung einholen
5. Neuen Ausfuehrungsplan erstellen

## Sitzungswiederaufnahme-Fehler

### Fehlende Artefakte bei der Wiederaufnahme

**Fehler**: Erforderliche Artefakte aus vorherigen Stufen fehlen
- **Ursache**: Dateien geloescht, verschoben oder nie erstellt
- **Loesung**: 
  1. Identifizieren, welche Stufe die fehlenden Artefakte erstellt hat
  2. Pruefen, ob die Stufe in aidlc-state.md als abgeschlossen markiert wurde
  3. Wenn als abgeschlossen markiert, aber Artefakte fehlen: Diese Stufe neu generieren
  4. Wenn nicht als abgeschlossen markiert: Ab dieser Stufe fortsetzen
- **Wiederherstellung**: Zur Stufe zurueckkehren, die fehlende Artefakte erstellt, und neu ausfuehren

**Fehler**: Artefaktdatei existiert, ist aber leer oder beschaedigt
- **Ursache**: Unterbrochener Schreibvorgang, manuelle Bearbeitung, Dateisystemprobleme
- **Loesung**:
  1. Backup der beschaedigten Datei erstellen
  2. Versuchen, aus der Stufe neu zu generieren, die sie erstellt
  3. Wenn nicht neu generierbar: Benutzer nach Informationen zur Neuerstellung fragen
- **Wiederherstellung**: Die Stufe neu ausfuehren, die das Artefakt erstellt

### Inkonsistenter Status bei der Wiederaufnahme

**Fehler**: aidlc-state.md zeigt Stufe als abgeschlossen, aber Artefakte existieren nicht
- **Ursache**: Statusdatei aktualisiert, aber Artefaktgenerierung fehlgeschlagen
- **Loesung**:
  1. Stufe in aidlc-state.md als unvollstaendig markieren
  2. Die Stufe neu ausfuehren, um Artefakte zu generieren
  3. Ueberpruefen, dass Artefakte existieren, bevor als abgeschlossen markiert wird
- **Wiederherstellung**: Stufenstatus zuruecksetzen und neu ausfuehren

**Fehler**: Artefakte existieren, aber aidlc-state.md zeigt Stufe als unvollstaendig
- **Ursache**: Artefaktgenerierung erfolgreich, aber Statusaktualisierung fehlgeschlagen
- **Loesung**:
  1. Ueberpruefen, dass Artefakte vollstaendig und gueltig sind
  2. aidlc-state.md aktualisieren, um Stufe als abgeschlossen zu markieren
  3. Zur naechsten Stufe fortfahren
- **Wiederherstellung**: Statusdatei aktualisieren, um tatsaechlichen Abschluss widerzuspiegeln

**Fehler**: Mehrere Stufen als "aktuell" in aidlc-state.md markiert
- **Ursache**: Statusdatei-Beschaedigung, manuelle Bearbeitung
- **Loesung**:
  1. Artefakte ueberpruefen, um tatsaechlichen Fortschritt zu bestimmen
  2. Benutzer fragen, in welcher Stufe er sich tatsaechlich befindet
  3. aidlc-state.md korrigieren, um einzelne aktuelle Stufe anzuzeigen
- **Wiederherstellung**: Statusdatei basierend auf vorhandenen Artefakten neu aufbauen

### Kontext-Ladefehler

**Fehler**: Erforderlicher Kontext aus vorherigen Stufen kann nicht geladen werden
- **Ursache**: Fehlende Dateien, beschaedigter Inhalt, falsche Dateipfade
- **Loesung**:
  1. Auflisten, welche Artefakte fuer die aktuelle Stufe benoetigt werden
  2. Pruefen, welche fehlen oder beschaedigt sind
  3. Fehlende Artefakte neu generieren oder Benutzer nach Informationen fragen
- **Wiederherstellung**: Voraussetzungsstufen abschliessen, bevor aktuelle Stufe fortgesetzt wird

**Fehler**: Geladene Artefakte enthalten widerspruechliche Informationen
- **Ursache**: Manuelle Bearbeitung, mehrere Personen arbeiten, unvollstaendige Aktualisierungen
- **Loesung**:
  1. Widersprueche identifizieren und dem Benutzer praesentieren
  2. Benutzer fragen, welche Informationen korrekt sind
  3. Artefakte aktualisieren, um Widersprueche zu loesen
- **Wiederherstellung**: Widersprueche loesen, bevor fortgefahren wird

### Best Practices fuer die Wiederaufnahme

1. **Immer Status validieren**: Pruefen, ob aidlc-state.md mit tatsaechlichen Artefakten uebereinstimmt
2. **Inkrementell laden**: Artefakte stufenweise laden, jedes validieren
3. **Schnell fehlschlagen**: Sofort stoppen, wenn kritische Artefakte fehlen
4. **Klar kommunizieren**: Benutzer genau mitteilen, was fehlt und warum es benoetigt wird
5. **Optionen anbieten**: Neu generieren, manuell bereitstellen oder neu beginnen
6. **Wiederherstellung dokumentieren**: Alle Wiederherstellungsaktionen in audit.md protokollieren

## Protokollierungsanforderungen

### Fehlerprotokollformat

```markdown
## Fehler - [Stufenname]
**Zeitstempel**: [ISO-Zeitstempel]
**Fehlertyp**: [Kritisch/Hoch/Mittel/Niedrig]
**Beschreibung**: [Was schiefgelaufen ist]
**Ursache**: [Warum es passiert ist]
**Loesung**: [Wie es geloest wurde]
**Auswirkung**: [Auswirkung auf den Workflow]

---
```

### Wiederherstellungsprotokollformat

```markdown
## Wiederherstellung - [Stufenname]
**Zeitstempel**: [ISO-Zeitstempel]
**Problem**: [Was wiederhergestellt werden musste]
**Wiederherstellungsschritte**: [Was getan wurde]
**Ergebnis**: [Ergebnis der Wiederherstellung]
**Betroffene Artefakte**: [Liste der Dateien]

---
```

## Best Practices zur Vorbeugung

1. **Frueh validieren**: Eingaben und Abhaengigkeiten pruefen, bevor mit der Arbeit begonnen wird
2. **Oft Checkpoints setzen**: Checkboxen sofort nach Abschluss von Schritten aktualisieren
3. **Klar kommunizieren**: Erklaeren, was Sie tun und warum
4. **Fragen stellen**: Nicht annehmen - Mehrdeutigkeiten sofort klaeren
5. **Alles dokumentieren**: Alle Entscheidungen und Aenderungen in `audit.md` protokollieren
