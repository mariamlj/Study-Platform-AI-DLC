# Workflow-Planung

**Zweck**: Bestimmen, welche Phasen ausgefuehrt werden, und umfassenden Ausfuehrungsplan erstellen

**Immer ausfuehren**: Diese Phase laeuft immer nach dem Verstaendnis von Anforderungen und Umfang

## Schritt 1: Gesamten vorherigen Kontext laden

### 1.1 Reverse-Engineering-Artefakte laden (falls Brownfield)
- architecture.md
- component-inventory.md
- technology-stack.md
- dependencies.md

### 1.2 Anforderungsanalyse laden
- requirements.md (einschliesslich Absichtsanalyse)
- requirement-verification-questions.md (mit Antworten)

### 1.3 User Stories laden (falls ausgefuehrt)
- stories.md
- personas.md

## Schritt 2: Detaillierte Umfangs- und Auswirkungsanalyse

**Jetzt, da wir vollstaendigen Kontext haben (Anforderungen + Stories), detaillierte Analyse durchfuehren:**

### 2.1 Transformationsumfang-Erkennung (nur Brownfield)

**WENN Brownfield-Projekt**, Transformationsumfang analysieren:

#### Architektonische Transformation
- **Einzelkomponentenaenderung** vs. **architektonische Transformation**
- **Infrastrukturaenderungen** vs. **Anwendungsaenderungen**
- **Deployment-Modellaenderungen** (Lambda->Container, EC2->Serverless usw.)

#### Verwandte Komponentenidentifikation
Fuer Transformationen identifizieren:
- **Infrastrukturcode**, der Aktualisierungen benoetigt
- **CDK-Stacks**, die Aenderungen erfordern
- **API-Gateway**-Konfigurationen
- **Load-Balancer**-Anforderungen
- **Netzwerk**-Aenderungen
- **Monitoring/Logging**-Anpassungen

#### Paketuebergreifende Auswirkung
- **CDK-Infrastruktur**-Pakete, die Aktualisierungen erfordern
- **Geteilte Modelle**, die Versionsaktualisierungen benoetigen
- **Client-Bibliotheken**, die Endpunktaenderungen erfordern
- **Testpakete**, die neue Testszenarien benoetigen

### 2.2 Aenderungsauswirkungsbewertung

#### Auswirkungsbereiche
1. **Benutzer-sichtbare Aenderungen**: Betrifft dies die Benutzererfahrung?
2. **Strukturelle Aenderungen**: Aendert dies die Systemarchitektur?
3. **Datenmodelaenderungen**: Betrifft dies Datenbankschemata oder Datenstrukturen?
4. **API-Aenderungen**: Betrifft dies Schnittstellen oder Vertraege?
5. **NFR-Auswirkung**: Betrifft dies Performance, Sicherheit oder Skalierbarkeit?

#### Anwendungsschicht-Auswirkung (falls zutreffend)
- **Codeaenderungen**: Neue Einstiegspunkte, Adapter, Konfigurationen
- **Abhaengigkeiten**: Neue Bibliotheken, Framework-Aenderungen
- **Konfiguration**: Umgebungsvariablen, Konfigurationsdateien
- **Tests**: Unit-Tests, Integrationstests

#### Infrastrukturschicht-Auswirkung (falls zutreffend)
- **Deployment-Modell**: Lambda->ECS, EC2->Fargate usw.
- **Netzwerk**: VPC, Security Groups, Load Balancer
- **Speicher**: Persistente Volumes, geteilter Speicher
- **Skalierung**: Auto-Scaling-Richtlinien, Kapazitaetsplanung

#### Betriebsschicht-Auswirkung (falls zutreffend)
- **Monitoring**: CloudWatch, benutzerdefinierte Metriken, Dashboards
- **Logging**: Log-Aggregation, strukturierte Protokollierung
- **Alarmierung**: Alarm-Konfigurationen, Benachrichtigungskanaele
- **Deployment**: CI/CD-Pipeline-Aenderungen, Rollback-Strategien

### 2.3 Komponentenbeziehungs-Mapping (nur Brownfield)

**WENN Brownfield-Projekt**, Komponentenabhaengigkeitsgraph erstellen:

```markdown
## Komponentenbeziehungen
- **Primaere Komponente**: [Paket, das geaendert wird]
- **Infrastrukturkomponenten**: [CDK/Terraform-Pakete]
- **Geteilte Komponenten**: [Modelle, Utilities, Clients]
- **Abhaengige Komponenten**: [Services, die diese Komponente aufrufen]
- **Unterstuetzende Komponenten**: [Monitoring, Logging, Deployment]
```

Fuer jede verwandte Komponente:
- **Aenderungstyp**: Major, Minor, Nur-Konfiguration
- **Aenderungsgrund**: Direkte Abhaengigkeit, Deployment-Modell, Netzwerk
- **Aenderungsprioritaet**: Kritisch, Wichtig, Optional

### 2.4 Risikobewertung

Risikoniveau evaluieren:
1. **Niedrig**: Isolierte Aenderung, einfacher Rollback, gut verstanden
2. **Mittel**: Mehrere Komponenten, moderater Rollback, einige Unbekannte
3. **Hoch**: Systemweite Auswirkung, komplexer Rollback, erhebliche Unbekannte
4. **Kritisch**: Produktionskritisch, schwieriger Rollback, hohe Unsicherheit

## Schritt 3: Phasenbestimmung

### 3.1 User Stories - Bereits ausgefuehrt oder ueberspringen?
**Bereits ausgefuehrt**: Zur naechsten Bestimmung weitergehen
**Nicht ausgefuehrt - Ausfuehren WENN**:
- Mehrere Benutzer-Personas
- Benutzererfahrungsauswirkung
- Akzeptanzkriterien benoetigt
- Team-Zusammenarbeit erforderlich

**Ueberspringen WENN**:
- Internes Refactoring
- Bugfix mit klarer Reproduktion
- Technische Schuldenreduktion
- Infrastrukturaenderungen

### 3.2 Anwendungsdesign - Ausfuehren WENN:
- Neue Komponenten oder Services benoetigt
- Komponentenmethoden und Geschaeftsregeln muessen definiert werden
- Service-Layer-Design erforderlich
- Komponentenabhaengigkeiten muessen geklaert werden

**Ueberspringen WENN**:
- Aenderungen innerhalb bestehender Komponentengrenzen
- Keine neuen Komponenten oder Methoden
- Reine Implementierungsaenderungen

### 3.3 Units-Generierung - Ausfuehren WENN:
- Neue Datenmodelle oder Schemata
- API-Aenderungen oder neue Endpunkte
- Komplexe Algorithmen oder Geschaeftslogik
- Zustandsverwaltungsaenderungen
- Mehrere Pakete erfordern Aenderungen
- Infrastructure-as-Code-Aktualisierungen benoetigt

**Ueberspringen WENN**:
- Einfache Logik-Aenderungen
- Nur UI-Aenderungen
- Konfigurationsaktualisierungen
- Unkomplizierte Implementierungen

### 3.4 NFR-Implementierung - Ausfuehren WENN:
- Performance-Anforderungen
- Sicherheitsueberlegungen
- Skalierbarkeitsbedenken
- Monitoring/Observability benoetigt

**Ueberspringen WENN**:
- Bestehendes NFR-Setup ausreichend
- Keine neuen NFR-Anforderungen
- Einfache Aenderungen ohne NFR-Auswirkung

## Schritt 4: Adaptive Tiefe vermerken

**Siehe [depth-levels.md](../common/depth-levels.md) fuer Erklaerung der adaptiven Tiefe**

Fuer jede Stufe, die ausgefuehrt wird:
- Alle definierten Artefakte werden erstellt
- Detaillierungsgrad innerhalb der Artefakte passt sich der Problemkomplexitaet an
- Modell bestimmt angemessenen Detail basierend auf Problemeigenschaften

## Schritt 5: Multi-Modul-Koordinationsanalyse (nur Brownfield)

**WENN Brownfield mit mehreren Modulen/Paketen**, Abhaengigkeiten analysieren und optimale Aktualisierungsstrategie bestimmen:

### 5.1 Modulabhaengigkeiten analysieren
- Build-System-Abhaengigkeiten und Abhaengigkeitsmanifeste untersuchen
- Build-Time- vs. Runtime-Abhaengigkeiten identifizieren
- API-Vertraege und geteilte Schnittstellen zwischen Modulen abbilden

### 5.2 Aktualisierungsstrategie bestimmen
Basierend auf Abhaengigkeitsanalyse entscheiden:
- **Aktualisierungssequenz**: Welche Module muessen aufgrund von Abhaengigkeiten zuerst aktualisiert werden
- **Parallelisierungsmoeglichkeiten**: Welche Module koennen gleichzeitig aktualisiert werden
- **Koordinationsanforderungen**: Versionskompatibilitaet, API-Vertraege, Deployment-Reihenfolge
- **Teststrategie**: Pro-Modul vs. integrierter Testansatz
- **Rollback-Strategie**: Wiederherstellungsplan bei Fehlern waehrend der Sequenz

### 5.3 Koordinationsplan dokumentieren
```markdown
## Modul-Aktualisierungsstrategie
- **Aktualisierungsansatz**: [Sequentiell/Parallel/Hybrid]
- **Kritischer Pfad**: [Module, die andere Aktualisierungen blockieren]
- **Koordinationspunkte**: [Geteilte APIs, Infrastruktur, Datenvertraege]
- **Test-Checkpoints**: [Wann Integration validieren]
```

Fuer jedes betroffene Modul identifizieren:
- **Aktualisierungsprioritaet**: Muss-zuerst-aktualisiert-werden vs. kann-spaeter-aktualisiert-werden
- **Abhaengigkeitseinschraenkungen**: Wovon es abhaengt, was davon abhaengt
- **Aenderungsumfang**: Major (brechend), Minor (kompatibel), Patch (Fixes)

## Schritt 6: Workflow-Visualisierung generieren

Mermaid-Flowchart erstellen, das zeigt:
- Alle Phasen in Sequenz
- AUSFUEHREN oder UEBERSPRINGEN-Entscheidung fuer jede bedingte Phase
- Korrekte Formatierung fuer jeden Phasenstatus

**Formatierungsregeln** (nach dem Flowchart hinzufuegen):
```
style WD fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
style CG fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
style BT fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
style US fill:#BDBDBD,stroke:#424242,stroke-width:2px,stroke-dasharray: 5 5,color:#000
style Start fill:#CE93D8,stroke:#6A1B9A,stroke-width:3px,color:#000
style End fill:#CE93D8,stroke:#6A1B9A,stroke-width:3px,color:#000

linkStyle default stroke:#333,stroke-width:2px
```

**Stil-Richtlinien**:
- Abgeschlossen/Immer ausfuehren: `fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff` (Material Green mit weissem Text)
- Bedingt AUSFUEHREN: `fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray: 5 5,color:#000` (Material Orange mit schwarzem Text)
- Bedingt UEBERSPRINGEN: `fill:#BDBDBD,stroke:#424242,stroke-width:2px,stroke-dasharray: 5 5,color:#000` (Material Gray mit schwarzem Text)
- Start/Ende: `fill:#CE93D8,stroke:#6A1B9A,stroke-width:3px,color:#000` (Material Purple mit schwarzem Text)
- Phasencontainer: Hellere Material-Farben verwenden (INCEPTION: #BBDEFB, CONSTRUCTION: #C8E6C9, OPERATIONS: #FFF59D)

## Schritt 7: Ausfuehrungsplan-Dokument erstellen

`aidlc-docs/inception/plans/execution-plan.md` erstellen mit detaillierter Analysezusammenfassung, Workflow-Visualisierung (Mermaid-Diagramm), auszufuehrenden Phasen mit Begruendungen und Erfolgskriterien.

## Schritt 8: Status-Tracking initialisieren

`aidlc-docs/aidlc-state.md` mit Projektinformationen, Ausfuehrungsplan-Zusammenfassung und Stufenfortschritt aktualisieren.

## Schritt 9: Plan dem Benutzer praesentieren

```markdown
# 📋 Workflow-Planung abgeschlossen

Ich habe einen umfassenden Ausfuehrungsplan erstellt basierend auf:
- Ihre Anfrage: [Zusammenfassung]
- Bestehendes System: [Zusammenfassung falls Brownfield]
- Anforderungen: [Zusammenfassung falls ausgefuehrt]
- User Stories: [Zusammenfassung falls ausgefuehrt]

**Detaillierte Analyse**:
- Risikoniveau: [Stufe]
- Auswirkung: [Zusammenfassung der wichtigsten Auswirkungen]
- Betroffene Komponenten: [Liste]

**Empfohlener Ausfuehrungsplan**:

Ich empfehle die Ausfuehrung von [X] Stufen:

🔵 **INCEPTION-PHASE:**
1. [Stufenname] - *Begruendung:* [Warum ausfuehren]
2. [Stufenname] - *Begruendung:* [Warum ausfuehren]
...

🟢 **CONSTRUCTION-PHASE:**
3. [Stufenname] - *Begruendung:* [Warum ausfuehren]
4. [Stufenname] - *Begruendung:* [Warum ausfuehren]
...

Ich empfehle das Ueberspringen von [Y] Stufen:

🔵 **INCEPTION-PHASE:**
1. [Stufenname] - *Begruendung:* [Warum ueberspringen]
...

🟢 **CONSTRUCTION-PHASE:**
3. [Stufenname] - *Begruendung:* [Warum ueberspringen]
...

[WENN Brownfield mit mehreren Paketen]
**Empfohlene Paket-Aktualisierungssequenz**:
1. [Paket] - [Grund]
2. [Paket] - [Grund]
...

**Geschaetzte Zeitlinie**: [Dauer]

> **📋 <u>**UEBERPRUEFUNG ERFORDERLICH:**</u>**  
> Bitte ueberpruefen Sie den Ausfuehrungsplan unter: `aidlc-docs/inception/plans/execution-plan.md`

> **🚀 <u>**WIE GEHT ES WEITER?**</u>**
>
> **Sie koennen:**
>
> 🔧 **Aenderungen anfordern** - Bei Bedarf Aenderungen am Ausfuehrungsplan anfordern
> [WENN Stufen uebersprungen werden:]
> 📝 **Uebersprungene Stufen hinzufuegen** - Derzeit als UEBERSPRINGEN markierte Stufen einschliessen
> ✅ **Genehmigen & Fortfahren** - Plan genehmigen und zu **[Naechster Stufenname]** fortfahren
```

## Schritt 10: Benutzerantwort behandeln

- **Wenn genehmigt**: Zur naechsten Stufe im Ausfuehrungsplan fortfahren
- **Wenn Aenderungen angefordert**: Ausfuehrungsplan aktualisieren und erneut bestaetigen
- **Wenn Benutzer Stufen erzwingen/ausschliessen moechte**: Plan entsprechend aktualisieren

## Schritt 11: Interaktion protokollieren

In `aidlc-docs/audit.md` protokollieren:

```markdown
## Workflow-Planung - Genehmigung
**Zeitstempel**: [ISO-Zeitstempel]
**KI-Aufforderung**: "Bereit, mit diesem Plan fortzufahren?"
**Benutzerantwort**: "[VOLLSTAENDIGE ROHE Benutzerantwort]"
**Status**: [Genehmigt/Aenderungen angefordert]
**Kontext**: Workflow-Plan erstellt mit [X] auszufuehrenden Stufen

---
```
