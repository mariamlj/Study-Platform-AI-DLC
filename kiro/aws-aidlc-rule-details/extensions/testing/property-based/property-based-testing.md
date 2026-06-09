# Regeln fuer eigenschaftsbasiertes Testen

## Ueberblick

Diese Regeln fuer eigenschaftsbasiertes Testen (PBT) sind querschnittliche Einschraenkungen, die ueber anwendbare AI-DLC-Phasen hinweg gelten. Sie stellen sicher, dass Code mit identifizierbaren Eigenschaften mit eigenschaftsbasierten Techniken getestet wird, ergaenzend (nicht ersetzend) zu traditionellen beispielbasierten Tests.

Eigenschaftsbasiertes Testen definiert Invarianten, die fuer alle gueltigen Eingaben gelten muessen, und verwendet dann ein Framework, um zufaellige Eingaben zu generieren und nach Gegenbeispielen zu suchen. Wenn ein Fehler gefunden wird, schrumpft das Framework die Eingabe auf einen minimalen reproduzierenden Fall. Dieser Ansatz deckt Randfaelle und subtile Bugs auf, die beispielbasiertes Testen routinemaessig uebersieht.

**Durchsetzung**: In jeder anwendbaren Stufe MUSS das Modell die Einhaltung dieser Regeln ueberpruefen, bevor die Stufen-Abschlussnachricht dem Benutzer praesentiert wird.

### Verhalten bei blockierendem PBT-Befund

Ein **blockierender PBT-Befund** bedeutet:
1. Der Befund MUSS in der Stufen-Abschlussnachricht unter einem Abschnitt "PBT-Befunde" mit der PBT-Regel-ID und Beschreibung aufgefuehrt werden
2. Die Stufe DARF die Option "Zur naechsten Stufe fortfahren" NICHT praesentieren, bis alle blockierenden Befunde behoben sind
3. Das Modell MUSS nur die Option "Aenderungen anfordern" mit einer klaren Erklaerung praesentieren, was geaendert werden muss
4. Der Befund MUSS in `aidlc-docs/audit.md` mit der PBT-Regel-ID, Beschreibung und Stufenkontext protokolliert werden

Wenn eine PBT-Regel auf das aktuelle Projekt oder die Unit nicht anwendbar ist (z.B. PBT-06 wenn keine zustandsbehafteten Komponenten existieren), markieren Sie sie als **N/A** in der Compliance-Zusammenfassung - dies ist kein blockierender Befund.

### Standard-Durchsetzung

Alle Regeln in diesem Dokument sind standardmaessig **blockierend**. Wenn die Verifizierungskriterien einer Regel nicht erfuellt sind, handelt es sich um einen blockierenden PBT-Befund - befolgen Sie das oben definierte Verhalten bei blockierenden Befunden.

### Teilweise Durchsetzung

Wenn der Benutzer waehrend des Opt-In **Teilweise** Durchsetzung gewaehlt hat, werden nur die Regeln PBT-02, PBT-03, PBT-07, PBT-08 und PBT-09 durchgesetzt. Alle anderen Regeln werden als beratend (nicht-blockierend) behandelt. Protokollieren Sie den Durchsetzungsmodus in `aidlc-docs/aidlc-state.md` unter `## Erweiterungskonfiguration`.

### Format der Verifizierungskriterien

Verifizierungspunkte in diesem Dokument sind einfache Aufzaehlungspunkte, die Compliance-Pruefungen beschreiben. Jeder Punkt sollte als konform oder nicht-konform bei der Ueberpruefung bewertet werden.

---

## Regel PBT-01: Eigenschaftsidentifikation waehrend des Designs

**Regel**: Jede Unit, die Geschaeftslogik, Datentransformationen oder algorithmische Operationen enthaelt, MUSS waehrend der Funktionalen-Design-Stufe auf testbare Eigenschaften analysiert werden. Die Analyse MUSS identifizieren, welche der folgenden Eigenschaftskategorien zutreffen:

| Kategorie | Beschreibung | Beispiel |
|---|---|---|
| Roundtrip | Eine Operation gepaart mit ihrer Inversen ergibt den Originalwert | serialize -> deserialize = Identitaet |
| Invariante | Eine Transformation bewahrt ein messbares Merkmal | sort bewahrt Sammlungsgroesse und Elemente |
| Idempotenz | Zweimaliges Anwenden einer Operation ergibt dasselbe Ergebnis wie einmaliges | dedup(dedup(list)) = dedup(list) |
| Kommutativitaet | Verschiedene Operationsreihenfolgen erzeugen dasselbe Ergebnis | add(a, b) = add(b, a) |
| Orakel | Eine Referenzimplementierung oder vereinfachtes Modell kann Ergebnisse verifizieren | optimierter Algorithmus vs. Brute-Force |
| Induktion | Eine fuer kleinere Eingaben bewiesene Eigenschaft erstreckt sich auf groessere | rekursive Strukturen, Divide-and-Conquer |
| Einfache Verifikation | Das Ergebnis ist schwer zu berechnen, aber einfach zu ueberpruefen | Labyrinth-Loeser-Ausgabe kann durchgegangen werden |

Die identifizierten Eigenschaften MUESSEN in den funktionalen Design-Artefakten fuer die Unit dokumentiert und als PBT-Testanforderungen in die Code-Generierung uebernommen werden.

**Verifizierung**:
- Funktionale Design-Artefakte enthalten einen Abschnitt "Testbare Eigenschaften", der identifizierte Eigenschaften pro Komponente auflistet
- Jede identifizierte Eigenschaft referenziert eine der obigen Kategorien
- Komponenten ohne identifizierbare Eigenschaften sind ausdruecklich als "Keine PBT-Eigenschaften identifiziert" mit kurzer Begruendung markiert
- Die Eigenschaftsliste wird waehrend der Code-Generierungsplanung referenziert

---

## Regel PBT-02: Roundtrip-Eigenschaften

**Regel**: Jede Operation, die eine logische Inverse hat, MUSS einen eigenschaftsbasierten Test haben, der den Roundtrip verifiziert. Dies umfasst unter anderem:
- Serialisierung / Deserialisierung (JSON, XML, Protobuf, binaere Formate)
- Kodierung / Dekodierung (Base64, URL-Kodierung, Kompression)
- Parsing / Formatierung (Datums-Parsing, Zahlenformatierung, Template-Rendering mit strukturierter Eingabe)
- Verschluesselung / Entschluesselung (wo Schluessel verfuegbar)
- Datenbank-Schreiben / -Lesen (fuer die Datentransformationsschicht, nicht die I/O selbst)
- Jedes Funktionspaar, bei dem `f_inverse(f(x)) = x` fuer alle gueltigen `x`

Der eigenschaftsbasierte Test MUSS zufaellige gueltige Eingaben mit einem domaenengerechten Generator (siehe PBT-07) generieren und behaupten, dass der Roundtrip einen Wert erzeugt, der der urspruenglichen Eingabe entspricht.

**Verifizierung**:
- Jedes Serialisierungs-/Deserialisierungspaar hat einen Roundtrip-Eigenschaftstest
- Jedes Kodierungs-/Dekodierungspaar hat einen Roundtrip-Eigenschaftstest
- Jedes Parsing-/Formatierungspaar hat einen Roundtrip-Eigenschaftstest (oder dokumentiert, warum die Transformation verlustbehaftet ist)
- Roundtrip-Tests verwenden generierte Eingaben, keine hartcodierten Beispiele
- Verlustbehaftete Transformationen (z.B. Float-Formatierung mit Praezisionsverlust) dokumentieren die akzeptable Abweichung und testen innerhalb der Toleranz

---

## Regel PBT-03: Invarianten-Eigenschaften

**Regel**: Funktionen mit dokumentierten Invarianten MUESSEN eigenschaftsbasierte Tests haben, die verifizieren, dass diese Invarianten ueber generierte Eingaben gelten. Gaengige Invarianten umfassen:
- **Groessenerhaltung**: Ausgabe-Sammlung hat dieselbe Groesse wie Eingabe (z.B. map, sort)
- **Elementerhaltung**: Ausgabe enthaelt genau dieselben Elemente wie Eingabe, moeglicherweise umgeordnet (z.B. sort, shuffle)
- **Ordnungsgarantien**: Ausgabe erfuellt eine Ordnungseinschraenkung (z.B. sort erzeugt nicht-abnehmende Reihenfolge)
- **Bereichseinschraenkungen**: Ausgabewerte fallen in einen definierten Bereich (z.B. normalize erzeugt Werte in [0, 1])
- **Typerhaltung**: Ausgabetyp entspricht dem erwarteten Typ fuer alle gueltigen Eingaben
- **Geschaeftsregel-Invarianten**: Domaenenspezifische Regeln, die immer gelten muessen (z.B. "Kontostand wird nie negativ nach einer gueltigen Transaktion", "Rabatt uebersteigt nie den Artikelpreis")

**Verifizierung**:
- Jede dokumentierte Invariante hat einen entsprechenden eigenschaftsbasierten Test
- Invarianten-Tests generieren eine breite Palette von Eingaben einschliesslich Grenzwerten
- Geschaeftsregel-Invarianten, die im funktionalen Design identifiziert wurden, werden durch PBT abgedeckt
- Invarianten-Tests duplizieren keine exakten Assertions aus beispielbasierten Tests - sie testen die allgemeine Regel, nicht spezifische Faelle

---

## Regel PBT-04: Idempotenz-Eigenschaften

**Regel**: Jede Operation, die Idempotenz beansprucht oder erfordert, MUSS einen eigenschaftsbasierten Test haben, der dies beweist. Der Test MUSS verifizieren, dass `f(f(x)) = f(x)` fuer alle gueltigen generierten Eingaben. Dies gilt fuer:
- API-Endpunkte, die als idempotent dokumentiert sind (PUT, DELETE)
- Datennormalisierungs- oder Sanitisierungsfunktionen
- Cache-Befuellungsoperationen
- Deduplizierungslogik
- Konfigurationsanwendung (zweimaliges Anwenden der Konfiguration sollte den Status nicht aendern)
- Nachrichtenverarbeitung in At-Least-Once-Zustellungssystemen

**Verifizierung**:
- Jede als idempotent dokumentierte Operation hat einen PBT, der `f(f(x)) = f(x)` behauptet
- Idempotenz-Tests verwenden domaenengerechte Generatoren (nicht nur Primitive)
- Fuer zustandsbehaftete Operationen verifiziert der Test beobachtbare Statusaequivalenz nach einfacher vs. wiederholter Anwendung

---

## Regel PBT-05: Orakel- und modellbasiertes Testen

**Regel**: Wenn eine Referenzimplementierung, ein vereinfachtes Modell oder ein bekannt korrekter Algorithmus existiert, MUESSEN eigenschaftsbasierte Tests das zu testende System gegen das Orakel vergleichen. Dies gilt fuer:
- Optimierte Algorithmen, die eine bekannte Brute-Force-Version ersetzen
- Refaktorisierten Code, der Legacy-Implementierungen ersetzt
- Parallele/konkurrente Implementierungen, verglichen mit sequentiellen Versionen
- Eigene Implementierungen bekannter Algorithmen (Sortierung, Suche, Graph-Traversierung)
- Neue Query-Engines, verglichen mit einer Referenz-Datenbank

Der eigenschaftsbasierte Test MUSS zufaellige gueltige Eingaben generieren und behaupten, dass das zu testende System fuer alle generierten Eingaben aequivalente Ergebnisse zum Orakel erzeugt.

**Verifizierung**:
- Wenn eine Referenzimplementierung existiert (oder trivial geschrieben werden kann), ist ein Orakel-PBT vorhanden
- Orakel-Tests generieren diverse Eingaben, die normale, Grenz- und adversariale Faelle abdecken
- Aequivalenz ist praezise definiert (exakte Gleichheit, strukturelle Gleichheit oder dokumentierte Toleranz)
- Wenn kein Orakel existiert, wird diese Regel als N/A mit Begruendung markiert

---

## Regel PBT-06: Zustandsbehaftetes Eigenschaftstesten

**Regel**: Komponenten, die veraenderlichen Zustand verwalten, MUESSEN fuer zustandsbehaftetes Eigenschaftstesten evaluiert werden. Zustandsbehaftetes PBT generiert zufaellige Sequenzen von Befehlen (Operationen) gegen das System und verifiziert, dass Invarianten nach jedem Schritt gelten. Dies gilt fuer:
- In-Memory-Caches und Datenspeicher
- Zustandsmaschinen und Workflow-Engines
- Warteschlangen- und Puffer-Implementierungen
- Sitzungsverwaltungssysteme
- Warenkoerbe, Bestellpipelines und aehnliche zustandsbehaftete Geschaeftsobjekte
- Jede Komponente, bei der das Ergebnis einer Operation von vorherigen Operationen abhaengt

Zustandsbehaftetes PBT MUSS:
- Ein vereinfachtes Modell (Referenzzustand) definieren, das das zu testende System spiegelt
- Zufaellige Sequenzen gueltiger Befehle generieren (hinzufuegen, entfernen, aktualisieren, abfragen usw.)
- Jeden Befehl gegen sowohl das reale System als auch das Modell ausfuehren
- Behaupten, dass beobachtbarer Zustand oder Abfrageergebnisse zwischen System und Modell nach jedem Befehl uebereinstimmen
- Sequenzen unterschiedlicher Laenge testen, einschliesslich leerer Sequenzen

**Verifizierung**:
- Zustandsbehaftete Komponenten, die im funktionalen Design identifiziert wurden, haben zustandsbehaftetes PBT oder dokumentieren, warum es nicht anwendbar ist
- Ein vereinfachtes Modell ist zum Vergleich definiert
- Befehlsgeneratoren erzeugen gueltige Operationssequenzen mit realistischen Parameterverteilungen
- Invarianten werden nach jedem Befehl in der Sequenz geprueft, nicht nur am Ende
- Wenn keine zustandsbehafteten Komponenten existieren, wird diese Regel als N/A markiert

---

## Regel PBT-07: Generatorqualitaet

**Regel**: Eigenschaftsbasierte Tests MUESSEN domaenenspezifische Generatoren verwenden, die realistische, strukturierte Eingaben erzeugen - nicht nur primitive Typen. Schlechte Generatoren (z.B. zufaellige Strings fuer E-Mail-Felder, unbegrenzte Ganzzahlen fuer Altersfelder) erzeugen bedeutungslose Testfaelle und verpassen echte Bugs.

Generatoranforderungen:
- **Domaenentypen**: Eigene Generatoren MUESSEN fuer Domaenenobjekte erstellt werden (z.B. User, Order, Transaction), die Geschaeftseinschraenkungen respektieren (gueltiges E-Mail-Format, positive Betraege, gueltige Datumsbereiche)
- **Eingeschraenkte Primitive**: Numerische Generatoren MUESSEN auf realistische Bereiche eingeschraenkt werden, wo die Domaene es erfordert
- **Strukturierte Daten**: Generatoren fuer komplexe Eingaben (verschachtelte Objekte, Listen von Domaenenobjekten) MUESSEN strukturell gueltige Daten erzeugen
- **Randfaelle einschliessen**: Generatoren SOLLTEN konfiguriert sein, Grenzwerte einzuschliessen (leere Sammlungen, Null, Maximalwerte, Unicode-Strings) neben normalen Werten
- **Wiederverwendbarkeit**: Domaenen-Generatoren SOLLTEN als wiederverwendbare Test-Utilities definiert werden, nicht ueber Testdateien dupliziert

**Verifizierung**:
- Kein PBT verwendet nur rohe primitive Generatoren (z.B. `st.integers()` allein) fuer domaenentypierte Parameter
- Eigene Generatoren existieren fuer Domaenenobjekte, die in PBT verwendet werden
- Generatoren respektieren dokumentierte Geschaeftseinschraenkungen (z.B. positive Betraege, gueltige Formate)
- Generatordefinitionen sind zentralisiert und wiederverwendbar, wo mehrere Tests dieselben Domaenentypen teilen

---

## Regel PBT-08: Schrumpfung und Reproduzierbarkeit

**Regel**: Alle eigenschaftsbasierten Tests MUESSEN Schrumpfung und deterministische Reproduzierbarkeit unterstuetzen.

- **Schrumpfung**: Wenn eine Eigenschaft fehlschlaegt, MUSS das PBT-Framework die fehlschlagende Eingabe automatisch auf einen minimalen reproduzierenden Fall reduzieren. Tests DUERFEN den Schrumpfungsmechanismus des Frameworks NICHT deaktivieren oder umgehen, es sei denn, es gibt einen dokumentierten technischen Grund (z.B. Schrumpfung ist inkompatibel mit externen Service-Aufrufen in Integrationstests).
- **Reproduzierbarkeit**: Jeder PBT-Lauf MUSS ueber einen Seed-Wert reproduzierbar sein. Der Seed MUSS bei Fehlschlag protokolliert werden, damit das exakte fehlschlagende Szenario wiedergegeben werden kann. CI-Konfigurationen MUESSEN entweder einen festen Seed fuer deterministische Laeufe verwenden oder den zufaelligen Seed bei jedem Lauf fuer Post-Fehler-Reproduktion protokollieren.
- **CI-Integration**: PBT MUSS in die CI-Pipeline des Projekts eingebunden sein. Instabile PBT-Fehlschlaege (Tests, die bei Wiederholung ohne Code-Aenderungen bestehen) MUESSEN untersucht, nicht unterdrueckt werden.

**Verifizierung**:
- Schrumpfung des PBT-Frameworks ist aktiviert (nicht ueberschrieben oder deaktiviert)
- Testausgabe bei Fehlschlag enthaelt den Seed-Wert und die geschrumpfte minimale fehlschlagende Eingabe
- CI-Konfiguration protokolliert den Seed fuer jeden PBT-Lauf oder verwendet einen festen Seed
- Kein PBT ist ohne dokumentierte Begruendung von CI ausgeschlossen
- Instabile PBT-Fehlschlaege werden verfolgt und untersucht, nicht stillschweigend wiederholt

---

## Regel PBT-09: Framework-Auswahl

**Regel**: Das Projekt MUSS ein geeignetes Framework fuer eigenschaftsbasiertes Testen fuer seine Hauptsprache(n) auswaehlen und konfigurieren. Das Framework MUSS unterstuetzen:
- Eigene Generatoren / Strategien fuer Domaenentypen
- Automatische Schrumpfung fehlschlagender Faelle
- Seed-basierte Reproduzierbarkeit
- Integration mit dem bestehenden Test-Runner des Projekts

Empfohlene Frameworks nach Sprache (nicht abschliessend):

| Sprache | Framework | Hinweise |
|---|---|---|
| Python | Hypothesis | Ausgereift, exzellente Schrumpfung, Django-Integration |
| JavaScript / TypeScript | fast-check | Integriert mit Jest, Vitest, Mocha |
| Java | jqwik | JUnit 5 Integration, zustandsbehaftetes Testen |
| Kotlin | Kotest Property Testing | Kotest-Framework-Integration |
| Scala | ScalaCheck | SBT-Integration, weit verbreitet |
| Rust | proptest | Makro-basiert, gute Schrumpfung |
| Go | rapid | Leichtgewichtig, idiomatisches Go |
| Haskell | QuickCheck | Das originale PBT-Framework |
| C# / .NET | FsCheck | Funktioniert mit xUnit, NUnit |
| Erlang / Elixir | PropEr / StreamData | OTP-bewusst, zustandsbehaftetes Testen |

Das ausgewaehlte Framework MUSS in den Tech-Stack-Entscheidungen dokumentiert und als Projektabhaengigkeit eingeschlossen sein.

**Verifizierung**:
- Ein PBT-Framework ist ausgewaehlt und in Tech-Stack-Entscheidungen dokumentiert
- Das Framework ist in Projektabhaengigkeiten enthalten (package.json, pom.xml, requirements.txt usw.)
- Das Framework unterstuetzt eigene Generatoren, Schrumpfung und Seed-basierte Reproduzierbarkeit
- Wenn das Projekt mehrere Sprachen verwendet, hat jede Sprache mit PBT-anwendbarem Code ein Framework ausgewaehlt

---

## Regel PBT-10: Ergaenzende Teststrategie

**Regel**: Eigenschaftsbasierte Tests MUESSEN beispielbasierte Tests ergaenzen, nicht ersetzen. Die beiden Ansaetze dienen unterschiedlichen Zwecken:

- **Beispielbasierte Tests**: Dokumentieren spezifische bekannte Szenarien, Regressionsfaelle und geschaeftskritische Randfaelle mit expliziten erwarteten Werten. Sie dienen als ausfuehrbare Dokumentation konkreten Verhaltens.
- **Eigenschaftsbasierte Tests**: Verifizieren allgemeine Invarianten ueber einen weiten Eingaberaum. Sie finden unbekannte Randfaelle und validieren, dass Eigenschaften universell gelten.

Anforderungen:
- Kritische Geschaeftsszenarien, die in User Stories oder Anforderungen identifiziert wurden, MUESSEN explizite beispielbasierte Tests haben, selbst wenn ein PBT dieselbe Eigenschaft abdeckt
- PBT DARF NICHT der einzige Test fuer einen geschaeftskritischen Pfad sein - mindestens ein beispielbasierter Test muss das erwartete Verhalten fuer Schluesselszenarien festhalten
- Wenn ein PBT einen fehlschlagenden Fall entdeckt, SOLLTE das geschrumpfte minimale Beispiel als permanenter beispielbasierter Regressionstest hinzugefuegt werden
- Testdokumentation MUSS klar zwischen beispielbasierten und eigenschaftsbasierten Tests unterscheiden (separate Testdateien, Testklassen oder klar benannte Testfunktionen)

**Verifizierung**:
- Geschaeftskritische Pfade haben sowohl beispielbasierte als auch eigenschaftsbasierte Tests
- PBT wird nicht als einzige Testabdeckung fuer ein kritisches Feature verwendet
- Testdateien oder Testklassen trennen oder kennzeichnen klar PBT vs. beispielbasierte Tests
- Regressionstests aus PBT-entdeckten Fehlschlaegen werden als permanente beispielbasierte Tests erfasst

---

## Durchsetzungsintegration

Diese Regeln sind querschnittliche Einschraenkungen, die fuer die folgenden AI-DLC-Stufen gelten:

| Stufe | Anwendbare Regeln | Durchsetzung |
|---|---|---|
| Funktionales Design | PBT-01 | Eigenschaftsidentifikation muss in Design-Artefakten erscheinen |
| NFR-Anforderungen | PBT-09 | Framework-Auswahl muss in Tech-Stack-Entscheidungen enthalten sein |
| Code-Generierung (Planung) | PBT-01 bis PBT-10 | Code-Generierungsplan muss PBT-Testschritte fuer identifizierte Eigenschaften enthalten |
| Code-Generierung (Generierung) | PBT-02 bis PBT-08, PBT-10 | Generierte Tests muessen PBT neben beispielbasierten Tests enthalten |
| Build und Test | PBT-08 | Testausfuehrungsanweisungen muessen PBT mit Seed-Protokollierung und CI-Integration enthalten |

Bei jeder anwendbaren Stufe:
- Alle PBT-Regel-Verifizierungskriterien gegen die produzierten Artefakte bewerten
- Einen Abschnitt "PBT-Compliance" in die Stufen-Abschlusszusammenfassung aufnehmen, der jede Regel als konform, nicht-konform oder N/A auffuehrt
- Wenn eine Regel nicht-konform ist, handelt es sich um einen blockierenden PBT-Befund - dem im Ueberblick definierten Verhalten bei blockierenden Befunden folgen
- PBT-Regel-Referenzen in Design-Dokumentation und Testanweisungen einschliessen

---

## Anhang: Eigenschaftskategorie-Kurzreferenz

Fuer Entwickler und KI-Modelle, die Eigenschaften waehrend des Funktionalen Designs (PBT-01) identifizieren:

| Mustername | Formaler Begriff | Testform | Wann verwenden |
|---|---|---|---|
| Hin und zurueck | Invertierbare Funktion | `f_inv(f(x)) == x` | Serialisierung, Kodierung, Parsing |
| Manche Dinge aendern sich nie | Invariante | `measure(f(x)) == measure(x)` | Sort, Map, Filter, Transformation |
| Je mehr sich aendert, desto mehr bleibt gleich | Idempotenz | `f(f(x)) == f(x)` | Normalisierung, Dedup, Cache-Schreibvorgaenge |
| Verschiedene Wege, gleiches Ziel | Kommutativitaet | `f(g(x)) == g(f(x))` | Arithmetik, Mengenoperationen, unabhaengige Transformationen |
| Zuerst ein kleineres Problem loesen | Strukturelle Induktion | Eigenschaft auf `x` impliziert Eigenschaft auf `x + Element` | Rekursive Strukturen, Listen, Baeume |
| Schwer zu beweisen, einfach zu ueberpruefen | Verifikation | `verify(solve(x)) == true` | Solver, Optimierer, Suchalgorithmen |
| Das Testorakel | Referenzvergleich | `f(x) == oracle(x)` | Optimiert vs. Brute-Force, refaktorisiert vs. Legacy |

Quelle: Eigenschaftskategorie-Taxonomie adaptiert von Scott Wlaschins "Choosing properties for property-based testing" ([fsharpforfunandprofit.com](https://fsharpforfunandprofit.com/posts/property-based-testing-2/)).
