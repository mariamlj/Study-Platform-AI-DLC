# Grundlegende Sicherheitsregeln

## Ueberblick
Diese Sicherheitsregeln sind VERPFLICHTENDE querschnittliche Einschraenkungen, die ueber alle AI-DLC-Phasen hinweg gelten. Sie sind keine optionale Anleitung - sie sind harte Einschraenkungen, die Stufen ERZWINGEN MUESSEN, wenn Fragen generiert, Design-Artefakte erstellt, Code generiert und Abschlussnachrichten praesentiert werden.

**Durchsetzung**: In jeder anwendbaren Stufe MUSS das Modell die Einhaltung dieser Regeln ueberpruefen, bevor die Stufen-Abschlussnachricht dem Benutzer praesentiert wird.

### Verhalten bei blockierendem Sicherheitsbefund
Ein **blockierender Sicherheitsbefund** bedeutet:
1. Der Befund MUSS in der Stufen-Abschlussnachricht unter einem Abschnitt "Sicherheitsbefunde" mit der SECURITY-Regel-ID und Beschreibung aufgefuehrt werden
2. Die Stufe DARF die Option "Zur naechsten Stufe fortfahren" NICHT praesentieren, bis alle blockierenden Befunde behoben sind
3. Das Modell MUSS nur die Option "Aenderungen anfordern" mit einer klaren Erklaerung praesentieren, was geaendert werden muss
4. Der Befund MUSS in `aidlc-docs/audit.md` mit der SECURITY-Regel-ID, Beschreibung und Stufenkontext protokolliert werden

Wenn eine SECURITY-Regel auf das aktuelle Projekt nicht anwendbar ist (z.B. SECURITY-01 wenn keine Datenspeicher existieren), markieren Sie sie als **N/A** in der Compliance-Zusammenfassung - dies ist kein blockierender Befund.

### Standard-Durchsetzung
Alle Regeln in diesem Dokument sind standardmaessig **blockierend**. Wenn die Verifizierungskriterien einer Regel nicht erfuellt sind, handelt es sich um einen blockierenden Sicherheitsbefund - befolgen Sie das oben definierte Verhalten bei blockierenden Befunden.

### Format der Verifizierungskriterien
Verifizierungspunkte in diesem Dokument sind einfache Aufzaehlungspunkte, die Compliance-Pruefungen beschreiben. Sie unterscheiden sich von den `- [ ]` / `- [x]` Fortschritts-Checkboxen, die in Stufen-Plandateien verwendet werden. Jeder Punkt sollte als konform oder nicht-konform bei der Ueberpruefung bewertet werden.

---

## Regel SECURITY-01: Verschluesselung im Ruhezustand und bei der Uebertragung

**Regel**: Jeder Datenpersistenzspeicher (Datenbanken, Objektspeicher, Dateisysteme, Caches oder Aequivalente) MUSS haben:
- Verschluesselung im Ruhezustand aktiviert unter Verwendung eines verwalteten Schluesseldienstes oder kundenverwalteteter Schluessel
- Verschluesselung bei der Uebertragung erzwungen (TLS 1.2+ fuer alle Datenbewegungen in und aus dem Speicher)

**Verifizierung**:
- Keine Speicherressource wird ohne Verschluesselungskonfigurationsblock definiert
- Kein Datenbankverbindungsstring verwendet ein unverschluesseltes Protokoll
- Objektspeicher erzwingt Verschluesselung im Ruhezustand und lehnt Nicht-TLS-Anfragen per Richtlinie ab
- Datenbankinstanzen haben Speicherverschluesselung aktiviert und erzwingen TLS-Verbindungen

---

## Regel SECURITY-02: Zugriffsprotokollierung auf Netzwerk-Intermediaren

**Regel**: Jeder netzwerkseitige Intermediar, der externen Datenverkehr verarbeitet, MUSS Zugriffsprotokollierung aktiviert haben. Dies umfasst:
- Load Balancer -> Zugriffsprotokolle in einen persistenten Speicher
- API-Gateways -> Ausfuehrungsprotokollierung und Zugriffsprotokollierung in einen zentralisierten Protokolldienst
- CDN-Distributionen -> Standard-Protokollierung oder Echtzeit-Protokolle

**Verifizierung**:
- Keine Load-Balancer-Ressource wird ohne aktivierte Zugriffsprotokollierung definiert
- Keine API-Gateway-Stufe wird ohne konfigurierte Zugriffsprotokollierung definiert
- Keine CDN-Distribution wird ohne Protokollierungskonfiguration definiert

---

## Regel SECURITY-03: Protokollierung auf Anwendungsebene

**Regel**: Jede bereitgestellte Anwendungskomponente MUSS strukturierte Protokollierungsinfrastruktur beinhalten:
- Ein Protokollierungs-Framework MUSS konfiguriert sein
- Protokollausgabe MUSS an einen zentralisierten Protokolldienst geleitet werden
- Protokolle MUESSEN enthalten: Zeitstempel, Korrelations-/Anfrage-ID, Protokollebene und Nachricht
- Sensible Daten (Passwoerter, Tokens, PII) DUERFEN NICHT in der Protokollausgabe erscheinen

**Verifizierung**:
- Jeder Service-/Funktionseinstiegspunkt beinhaltet einen konfigurierten Logger
- Keine Ad-hoc-Protokollierungsanweisungen als primaerer Protokollierungsmechanismus im Produktionscode verwendet
- Protokollkonfiguration leitet Ausgabe an einen zentralisierten Protokolldienst
- Keine Geheimnisse, Tokens oder PII werden protokolliert

---

## Regel SECURITY-04: HTTP-Sicherheitsheader fuer Webanwendungen

**Regel**: Die folgenden HTTP-Antwortheader MUESSEN auf allen HTML-liefernden Endpunkten gesetzt werden:

| Header | Erforderlicher Wert |
|---|---|
| `Content-Security-Policy` | Eine restriktive Richtlinie definieren (mindestens: `default-src 'self'`) |
| `Strict-Transport-Security` | `max-age=31536000; includeSubDomains` |
| `X-Content-Type-Options` | `nosniff` |
| `X-Frame-Options` | `DENY` (oder `SAMEORIGIN` wenn Framing erforderlich ist) |
| `Referrer-Policy` | `strict-origin-when-cross-origin` |

**Hinweis**: `X-XSS-Protection` ist in modernen Browsern veraltet. Verwenden Sie stattdessen `Content-Security-Policy`.

**Verifizierung**:
- Middleware oder Response-Interceptor setzt alle erforderlichen Header
- CSP-Richtlinie verwendet nicht `unsafe-inline` oder `unsafe-eval` ohne dokumentierte Begruendung
- HSTS max-age betraegt mindestens 31536000 (1 Jahr)

---

## Regel SECURITY-05: Eingabevalidierung fuer alle API-Parameter

**Regel**: Jeder API-Endpunkt (REST, GraphQL, gRPC, WebSocket) MUSS alle Eingabeparameter vor der Verarbeitung validieren. Die Validierung MUSS umfassen:
- **Typueberpruefung**: Unerwartete Typen ablehnen
- **Laengen-/Groessengrenzen**: Maximale Laengen fuer Strings, maximale Groessen fuer Arrays und Payloads erzwingen
- **Formatvalidierung**: Allowlisten (Regex oder Schema) fuer strukturierte Eingaben verwenden (E-Mails, Daten, IDs)
- **Sanitisierung**: HTML-/Script-Inhalt in benutzerbereitgestellten Strings escapen oder ablehnen, um XSS zu verhindern
- **Injection-Praevention**: Parametrisierte Abfragen fuer alle Datenbankoperationen verwenden (niemals String-Konkatenation)

**Verifizierung**:
- Jeder API-Handler verwendet eine Validierungsbibliothek oder ein Schema
- Keine rohe Benutzereingabe wird in SQL, NoSQL oder OS-Befehle konkateniert
- String-Eingaben haben explizite Maximale-Laenge-Einschraenkungen
- Request-Body-Groessenlimits sind auf Framework- oder Gateway-Ebene konfiguriert

---

## Regel SECURITY-06: Least-Privilege-Zugriffsrichtlinien

**Regel**: Jede Identitaets- und Zugriffsverwaltungsrichtlinie, -rolle oder -berechtigungsgrenze MUSS dem Least-Privilege-Prinzip folgen:
- Spezifische Ressourcenbezeichner verwenden - NIEMALS Wildcard-Ressourcen verwenden, es sei denn, die API unterstuetzt keine ressourcenspezifischen Berechtigungen (Ausnahme dokumentieren)
- Spezifische Aktionen verwenden - NIEMALS Wildcard-Aktionen verwenden
- Bedingungen wo moeglich einschraenken
- Lese- und Schreibberechtigungen in separate Richtlinienanweisungen trennen

**Verifizierung**:
- Keine Richtlinie enthaelt Wildcard-Aktionen oder Wildcard-Ressourcen ohne dokumentierte Ausnahme
- Keine Service-Rolle hat breitere Berechtigungen als das, was der Service tatsaechlich aufruft
- Inline-Richtlinien werden zugunsten verwalteter Richtlinien vermieden, wo moeglich
- Jede Rolle hat eine Vertrauensrichtlinie, die auf den spezifischen Service oder das Konto beschraenkt ist

---

## Regel SECURITY-07: Restriktive Netzwerkkonfiguration

**Regel**: Alle Netzwerkkonfigurationen (Security Groups, Netzwerk-ACLs, Routentabellen) MUESSEN dem Deny-by-Default-Prinzip folgen:
- Firewall-Regeln: Nur spezifische Ports oeffnen, die von der Anwendung benoetigt werden
- Keine eingehende Regel mit Quelle `0.0.0.0/0` ausser fuer oeffentlich zugaengliche Load Balancer auf Ports 80/443
- Keine ausgehende Regel mit `0.0.0.0/0` auf allen Ports, es sei denn ausdruecklich begruendet
- Private Subnetze DUERFEN KEINE direkten Internet-Gateway-Routen haben
- Private Endpunkte fuer Cloud-Service-Zugriff verwenden, wo verfuegbar

**Verifizierung**:
- Keine Firewall-Regel erlaubt eingehendes `0.0.0.0/0` auf einem anderen Port als 80/443 auf einem oeffentlichen Load Balancer
- Datenbank- und Anwendungs-Firewall-Regeln beschraenken die Quelle auf spezifische CIDR-Bloecke oder Security-Group-Referenzen
- Private Subnetze routen durch ein NAT-Gateway (nicht ein Internet-Gateway)
- Private Endpunkte werden fuer hochfrequente Cloud-Service-Aufrufe verwendet

---

## Regel SECURITY-08: Zugriffskontrolle auf Anwendungsebene

**Regel**: Jeder Anwendungsendpunkt, der auf eine Ressource zugreift oder sie veraendert, MUSS Autorisierungspruefungen auf der Anwendungsschicht erzwingen:
- **Standardmaessig ablehnen**: Alle Routen/Endpunkte MUESSEN Authentifizierung erfordern, es sei denn ausdruecklich als oeffentlich markiert
- **Objektebene-Autorisierung**: Jede Anfrage, die eine Ressource per ID referenziert, MUSS ueberpruefen, ob der anfragende Benutzer/Principal die Ressource besitzt oder Zugriff hat (IDOR verhindern)
- **Funktionsebene-Autorisierung**: Administrative oder privilegierte Operationen MUESSEN die Rolle/Berechtigungen des Aufrufers serverseitig pruefen - niemals auf clientseitiges Verstecken vertrauen
- **CORS-Richtlinie**: Cross-Origin Resource Sharing MUSS auf ausdruecklich erlaubte Origins beschraenkt werden - niemals `Access-Control-Allow-Origin: *` auf authentifizierten Endpunkten verwenden
- **Token-Validierung**: JWTs oder Session-Tokens MUESSEN serverseitig bei jeder Anfrage validiert werden (Signatur, Ablauf, Zielgruppe, Aussteller)

**Verifizierung**:
- Jeder Controller/Handler hat eine Autorisierungs-Middleware oder -Guard angewendet
- Kein Endpunkt gibt Daten fuer eine Ressourcen-ID zurueck, ohne die Berechtigung des Aufrufers zu ueberpruefen
- Admin-/privilegierte Routen haben explizite Rollenpruefungen serverseitig erzwungen
- CORS-Konfiguration verwendet keine Wildcard-Origins auf authentifizierten Endpunkten
- Token-Validierung erfolgt serverseitig bei jeder Anfrage (nicht nur beim Login)

---

## Regel SECURITY-09: Sicherheitshardening und Fehlkonfigurationspraevention

**Regel**: Alle bereitgestellten Komponenten MUESSEN einer Hardening-Baseline folgen:
- **Keine Standard-Anmeldedaten**: Standard-Benutzernamen/-Passwoerter MUESSEN vor dem Deployment geaendert oder deaktiviert werden
- **Minimale Installation**: Unbenutzte Features, Frameworks, Beispielanwendungen und Dokumentationsendpunkte entfernen oder deaktivieren
- **Fehlerbehandlung**: Produktions-Fehlerantworten DUERFEN KEINE Stack-Traces, interne Pfade, Framework-Versionen oder Datenbankdetails an Endbenutzer preisgeben
- **Verzeichnisauflistung**: Webserver MUESSEN Verzeichnisauflistung deaktivieren
- **Cloud-Speicher**: Cloud-Objektspeicher MUSS oeffentlichen Zugang blockieren, es sei denn ausdruecklich erforderlich und dokumentiert
- **Patch-Management**: Laufzeitumgebungen, Frameworks und OS-Images MUESSEN aktuelle, unterstuetzte Versionen verwenden

**Verifizierung**:
- Keine Standard-Anmeldedaten existieren in Konfigurationsdateien, Umgebungsvariablen oder IaC-Templates
- Fehlerantworten in Produktion geben generische Nachrichten zurueck (keine Stack-Traces oder interne Details)
- Cloud-Objektspeicher hat oeffentlichen Zugang blockiert, es sei denn eine dokumentierte Ausnahme existiert
- Keine Beispiel-/Demo-Anwendungen oder Standardseiten sind bereitgestellt
- Framework- und Laufzeitversionen sind aktuell und unterstuetzt

---

## Regel SECURITY-10: Software-Supply-Chain-Sicherheit

**Regel**: Jedes Projekt MUSS seine Software-Lieferkette verwalten:
- **Abhaengigkeitsfixierung**: Alle Abhaengigkeiten MUESSEN exakte Versionen oder Lock-Dateien verwenden
- **Schwachstellen-Scanning**: Ein Abhaengigkeits-Schwachstellenscanner MUSS konfiguriert sein
- **Keine ungenutzten Abhaengigkeiten**: Pakete entfernen, die nicht aktiv genutzt werden
- **Nur vertrauenswuerdige Quellen**: Abhaengigkeiten MUESSEN von offiziellen Registries oder verifizierten privaten Registries bezogen werden - keine unueberprueften Drittanbieterquellen
- **SBOM**: Projekte MUESSEN eine Software Bill of Materials fuer Produktions-Deployments generieren
- **CI/CD-Integritaet**: Build-Pipelines MUESSEN fixierte Tool-Versionen und verifizierte Basis-Images verwenden - keine `latest`-Tags in Produktions-Dockerfiles oder CI-Konfigurationen

**Verifizierung**:
- Eine Lock-Datei existiert und ist in der Versionskontrolle eingecheckt
- Ein Abhaengigkeits-Schwachstellenscanning-Schritt ist in CI/CD eingebunden oder in Build-Anweisungen dokumentiert
- Keine ungenutzten oder aufgegebenen Abhaengigkeiten sind enthalten
- Dockerfiles und CI-Konfigurationen verwenden keine `latest` oder unfixierten Image-Tags fuer Produktion
- Abhaengigkeiten stammen von offiziellen oder verifizierten Registries

---

## Regel SECURITY-11: Sichere Design-Prinzipien

**Regel**: Anwendungsdesign MUSS Sicherheit von Anfang an einbeziehen:
- **Trennung der Belange**: Sicherheitskritische Logik (Authentifizierung, Autorisierung, Zahlungsverarbeitung) MUSS in dedizierten Modulen isoliert sein - nicht ueber die Codebasis verstreut
- **Verteidigung in der Tiefe**: Keine einzelne Kontrolle sollte die einzige Verteidigungslinie sein - Kontrollen schichten (Validierung + Autorisierung + Verschluesselung)
- **Rate Limiting**: Oeffentlich zugaengliche Endpunkte MUESSEN Rate Limiting oder Throttling implementieren, um Missbrauch zu verhindern
- **Geschaeftslogik-Missbrauch**: Design MUSS Missbrauchsfaelle beruecksichtigen - nicht nur Happy-Path-Szenarien

**Verifizierung**:
- Sicherheitskritische Logik ist in dedizierten Modulen oder Services gekapselt
- Rate Limiting ist auf oeffentlich zugaenglichen APIs konfiguriert
- Design-Dokumentation adressiert mindestens ein Missbrauchs-/Abuse-Szenario

---

## Regel SECURITY-12: Authentifizierung und Anmeldedatenverwaltung

**Regel**: Jede Anwendung mit Benutzerauthentifizierung MUSS implementieren:
- **Passwortrichtlinie**: Mindestens 8 Zeichen, gegen Listen kompromittierter Passwoerter pruefen
- **Anmeldedatenspeicherung**: Passwoerter MUESSEN mit adaptiven Algorithmen gehasht werden - niemals schwache oder nicht-adaptive Hashverfahren
- **Multi-Faktor-Authentifizierung**: MFA MUSS fuer administrative Konten unterstuetzt werden und SOLLTE fuer alle Benutzer verfuegbar sein
- **Sitzungsverwaltung**: Sitzungen MUESSEN serverseitige Ablaufzeit haben, beim Abmelden ungueltig gemacht werden und sichere/httpOnly/sameSite Cookie-Attribute verwenden
- **Brute-Force-Schutz**: Login-Endpunkte MUESSEN Kontosperrung, progressive Verzoegerungen oder CAPTCHA nach wiederholten Fehlversuchen implementieren
- **Keine hartcodierten Anmeldedaten**: Keine Passwoerter, API-Schluessel oder Geheimnisse im Quellcode oder IaC-Templates - einen Secrets Manager verwenden

**Verifizierung**:
- Passwort-Hashing verwendet adaptive Algorithmen (kein schwaches oder nicht-adaptives Hashing)
- Session-Cookies setzen `Secure`-, `HttpOnly`- und `SameSite`-Attribute
- Login-Endpunkte haben Brute-Force-Schutz (Sperrung, Verzoegerung oder CAPTCHA)
- Keine hartcodierten Anmeldedaten im Quellcode oder Konfigurationsdateien
- MFA wird fuer Admin-Konten unterstuetzt
- Sitzungen werden beim Abmelden ungueltig gemacht und haben einen definierten Ablauf

---

## Regel SECURITY-13: Software- und Datenintegritaetsueberpruefung

**Regel**: Systeme MUESSEN die Integritaet von Software und Daten ueberpruefen:
- **Deserialisierungssicherheit**: Nicht vertrauenswuerdige Daten DUERFEN NICHT ohne Validierung deserialisiert werden - sichere Deserialisierungsbibliotheken oder Allowlisten erlaubter Typen verwenden
- **Artefaktintegritaet**: Heruntergeladene Abhaengigkeiten, Plugins und Updates MUESSEN ueber Pruefsummen oder digitale Signaturen verifiziert werden
- **CI/CD-Pipeline-Sicherheit**: Build-Pipelines MUESSEN einschraenken, wer Pipeline-Definitionen aendern kann - Pflichten zwischen Code-Autoren und Deployment-Genehmigern trennen
- **CDN und externe Ressourcen**: Von externen CDNs geladene Skripte oder Ressourcen MUESSEN Subresource Integrity (SRI) Hashes verwenden
- **Datenintegritaet**: Kritische Datenaenderungen MUESSEN nachvollziehbar sein (wer hat was wann geaendert)

**Verifizierung**:
- Keine unsichere Deserialisierung nicht vertrauenswuerdiger Eingaben
- Externe Skripte enthalten SRI-Integritaetsattribute, wenn von CDNs geladen
- CI/CD-Pipeline-Definitionen sind zugriffskontrolliert und Aenderungen sind nachvollziehbar
- Kritische Datenaenderungen werden mit Akteur, Zeitstempel und Vorher-/Nachwerten protokolliert

---

## Regel SECURITY-14: Alarmierung und Monitoring

**Regel**: Zusaetzlich zur Protokollierung (SECURITY-02, SECURITY-03) MUESSEN Systeme beinhalten:
- **Sicherheitsereignis-Alarmierung**: Alarme MUESSEN fuer hochwertige Sicherheitsereignisse konfiguriert sein: wiederholte Authentifizierungsfehler, Privilege-Escalation-Versuche, Zugriff von ungewoehnlichen Standorten und Autorisierungsfehler
- **Protokollintegritaet**: Protokolle MUESSEN in Append-Only- oder manipulationssicherem Speicher aufbewahrt werden - Anwendungscode DARF NICHT in der Lage sein, eigene Audit-Protokolle zu loeschen oder zu modifizieren
- **Protokollaufbewahrung**: Protokolle MUESSEN fuer einen Mindestzeitraum aufbewahrt werden, der den Compliance-Anforderungen der Anwendung entspricht (Standard: mindestens 90 Tage)
- **Monitoring-Dashboards**: Ein Monitoring-Dashboard oder eine Alarm-Konfiguration MUSS fuer wichtige betriebliche und Sicherheitsmetriken definiert werden

**Verifizierung**:
- Alarmierung ist fuer Authentifizierungsfehler und Autorisierungsverletzungen konfiguriert
- Anwendungs-Protokollgruppen haben Aufbewahrungsrichtlinien gesetzt (mindestens 90 Tage)
- Anwendungsrollen haben keine Berechtigung, ihre eigenen Protokollgruppen/-streams zu loeschen
- Sicherheitsrelevante Ereignisse (Login-Fehler, Zugriff verweigert, Berechtigungsaenderungen) generieren Alarme

---

## Regel SECURITY-15: Ausnahmebehandlung und Fail-Safe-Standards

**Regel**: Jede Anwendung MUSS aussergewoehnliche Bedingungen sicher behandeln:
- **Abfangen und behandeln**: Alle externen Aufrufe (Datenbank, API, Datei-I/O) MUESSEN explizite Fehlerbehandlung haben - keine unbehandelten Promise-Rejections oder nicht abgefangene Ausnahmen in Produktion
- **Geschlossen fehlschlagen**: Bei einem Fehler MUSS das System den Zugriff verweigern oder die Operation anhalten - niemals offen fehlschlagen
- **Ressourcenbereinigung**: Fehlerpfade MUESSEN Ressourcen freigeben (Verbindungen, Dateihandles, Sperren) - try/finally, using-Anweisungen oder aequivalente Muster verwenden
- **Benutzerseitige Fehler**: Fehlermeldungen, die Benutzern angezeigt werden, MUESSEN generisch sein - keine internen Details oder Systeminformationen
- **Globaler Fehlerhandler**: Anwendungen MUESSEN einen globalen/obersten Fehlerhandler haben, der nicht abgefangene Ausnahmen abfaengt, sie protokolliert (gemaess SECURITY-03) und eine sichere Antwort zurueckgibt

**Verifizierung**:
- Alle externen Aufrufe (DB, HTTP, Datei-I/O) haben explizite Fehlerbehandlung (try/catch, .catch(), Fehler-Callbacks)
- Ein globaler Fehlerhandler ist am Anwendungseinstiegspunkt konfiguriert
- Fehlerpfade umgehen keine Autorisierungs- oder Validierungspruefungen (geschlossen fehlschlagen)
- Ressourcen werden in Fehlerpfaden bereinigt (Verbindungen geschlossen, Transaktionen zurueckgerollt)
- Keine unbehandelten Promise-Rejections oder nicht abgefangene Ausnahme-Warnungen im Anwendungscode

---

## Durchsetzungsintegration

Diese Regeln sind querschnittliche Einschraenkungen, die fuer jede AI-DLC-Stufe gelten. Bei jeder Stufe:
- Alle SECURITY-Regel-Verifizierungskriterien gegen die produzierten Artefakte bewerten
- Einen Abschnitt "Sicherheits-Compliance" in die Stufen-Abschlusszusammenfassung aufnehmen, der jede Regel als konform, nicht-konform oder N/A auffuehrt
- Wenn eine Regel nicht-konform ist, handelt es sich um einen blockierenden Sicherheitsbefund - dem im Ueberblick definierten Verhalten bei blockierenden Befunden folgen
- Sicherheitsregel-Referenzen in Design-Dokumentation und Testanweisungen einschliessen

---

## Anhang: OWASP-Referenzzuordnung

<!-- TODO: KRITISCH - Diese gesamte OWASP-Zuordnungstabelle muss ueberprüft werden. Die "2025"-Edition existiert moeglicherweise nicht; die letzte veroeffentlichte OWASP Top 10 ist von 2021. Kategorie-IDs (A01-A10), Nummerierung und Namen muessen gegen den tatsaechlich veroeffentlichten Standard validiert werden, bevor man sich auf diese Zuordnung verlaesst. -->
Fuer menschliche Reviewer ordnet die folgende Tabelle SECURITY-Regeln den OWASP Top 10 (2025) Kategorien zu:

| SECURITY-Regel | OWASP-Kategorie |
|---|---|
| SECURITY-08 | A01:2025 - Broken Access Control |
| SECURITY-09 | A02:2025 - Security Misconfiguration |
| SECURITY-10 | A03:2025 - Software Supply Chain Failures |
| SECURITY-11 | A06:2025 - Insecure Design |
| SECURITY-12 | A07:2025 - Authentication Failures |
| SECURITY-13 | A08:2025 - Software or Data Integrity Failures |
| SECURITY-14 | A09:2025 - Logging & Alerting Failures |
| SECURITY-15 | A10:2025 - Mishandling of Exceptional Conditions |
