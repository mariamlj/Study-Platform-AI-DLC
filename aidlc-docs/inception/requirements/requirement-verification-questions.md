# Fragen zur Anforderungsverifikation

Bitte beantworten Sie die folgenden Fragen, indem Sie den Buchstaben der gewaehlten Option nach dem Tag [Answer]: eintragen. Falls keine Option passt, waehlen Sie die letzte Option (Other) und beschreiben Sie Ihre Praeferenz.

## Frage 1
Welches Benutzer-Authentifizierungsmodell soll auf der Plattform verwendet werden?

A) Registrierung mit E-Mail und Passwort (eigenes Formular)

B) Social Login (Google, Facebook)

C) Beides (E-Mail/Passwort + Social Login)

D) Keine Authentifizierung in v1 (freier Zugang, ohne individuelles Profil)

X) Sonstiges (bitte nach dem Tag [Answer]: beschreiben)

[Answer]: A

## Frage 2
Bezueglich der kuratierten Plattforminhalte (nach Fachbereich organisierte Lernmaterialien), wie werden diese in v1 verwaltet?

A) Statische, in der Datenbank vorgeladene Inhalte (Seed-Daten mit Anfangsmaterialien)

B) Administrationspanel zur Inhaltspflege durch einen Admin

C) Ueber KI-Integration generierte/kuratierte Inhalte (z.B.: automatische Zusammenfassungen)

D) Links zu externen Inhalten (YouTube, Artikel) organisiert nach Fachbereich

X) Sonstiges (bitte nach dem Tag [Answer]: beschreiben)

[Answer]: A

## Frage 3
Bezueglich der fertigen Plattform-Quizzes (nicht die durch Upload generierten), wie werden diese erstellt?

A) Vorgeladene Fragendatenbank (Seed mit Fragen und Loesungen)

B) Admin-Panel zur manuellen Fragenerfassung

C) Import von Fragen aus externen Quellen (z.B.: fruehere ENEM-Pruefungen)

D) Kombination aus anfaenglichem Seed + Admin-Panel zur Erweiterung

X) Sonstiges (bitte nach dem Tag [Answer]: beschreiben)

[Answer]: A

## Frage 4
Bezueglich der Funktion "Material-Upload durch den Studenten zur automatischen Quiz-Generierung", welcher Ansatz in v1?

A) Integration mit LLM/KI (z.B.: OpenAI API) zur Fragengenerierung aus dem Text

B) Einfache regelbasierte Generierung (z.B.: Lueckentext, Wahr/Falsch extrahiert aus dem Text)

C) Funktionalitaet auf v2 verschoben -- in v1 nur auf fertige Quizzes und manuelle Karteikarten fokussieren

D) Material-Upload nur zum Lesen/Organisieren, ohne automatische Quiz-Generierung

X) Sonstiges (bitte nach dem Tag [Answer]: beschreiben)

[Answer]: B

## Frage 5
Bezueglich der vom Studenten erstellten Karteikarten, welcher Funktionsumfang in v1?

A) Einfaches CRUD (Erstellen, Bearbeiten, Loeschen) mit Vorder-/Rueckseitenansicht

B) CRUD + System fuer verteilte Wiederholung (Spaced Repetition wie Anki)

C) CRUD + Organisation nach Tags/Fachbereichen + Suche

D) CRUD + verteilte Wiederholung + Organisation nach Tags

X) Sonstiges (bitte nach dem Tag [Answer]: beschreiben)

[Answer]: B

## Frage 6
Bezueglich des woechentlichen Fortschritts-Dashboards, welche Metriken sollen in v1 angezeigt werden?

A) Nur einfache Zaehler (abgeschlossene Quizzes, Trefferquote, aufgerufene Materialien)

B) Zaehler + woechentliches Entwicklungsdiagramm (Zeitachse)

C) Zaehler + Diagramm + vom Studenten konfigurierbare Ziele

D) Vollstaendiges Dashboard mit Wochenvergleich und Lernvorschlaegen

X) Sonstiges (bitte nach dem Tag [Answer]: beschreiben)

[Answer]: A

## Frage 7
Welches Java-Framework wird im Backend verwendet?

A) Spring Boot (vollstaendiges Oekosystem, am weitesten verbreitet)

B) Quarkus (leichtgewichtig, schneller Start)

C) Micronaut (leichtgewichtig, AOT-Kompilierung)

D) Reines Java mit Servlets (ohne Framework)

X) Sonstiges (bitte nach dem Tag [Answer]: beschreiben)

[Answer]: A

## Frage 8
Bezueglich der React-Frontend-Struktur, welcher Ansatz?

A) Create React App (CRA) mit JavaScript

B) Vite + React mit JavaScript

C) Vite + React mit TypeScript

D) Next.js (SSR/SSG)

X) Sonstiges (bitte nach dem Tag [Answer]: beschreiben)

[Answer]: A

## Frage 9
Wie viele Fachbereiche/Faecher sollen in v1 des MVP unterstuetzt werden?

A) Nur die 4 Hauptbereiche des ENEM (Sprachen, Mathematik, Humanwissenschaften, Naturwissenschaften)

B) Unterteilung in spezifische Faecher (Portugiesisch, Mathematik, Geschichte, Geografie, Physik, Chemie, Biologie, etc.)

C) Flexible Struktur -- Admin definiert Fachbereiche frei

D) Mit 2-3 Pilotfachbereichen zur Validierung beginnen

X) Sonstiges (bitte nach dem Tag [Answer]: beschreiben)

[Answer]: A

## Frage 10
Bezueglich Internationalisierung und Oberflaechensprache:

A) Nur brasilianisches Portugiesisch (pt-BR)

B) Portugiesisch mit zukuenftiger Moeglichkeit fuer andere Sprachen (i18n-Struktur)

C) Mehrsprachig ab v1

X) Sonstiges (bitte nach dem Tag [Answer]: beschreiben)

[Answer]: B

## Frage 11: Sicherheits-Extensions
Sollen die Sicherheits-Extension-Regeln (Security Baseline) in diesem Projekt angewandt werden?

A) Ja -- alle SICHERHEITS-Regeln als verbindliche Einschraenkungen anwenden (empfohlen fuer Produktionsanwendungen)

B) Nein -- SICHERHEITS-Regeln ueberspringen (geeignet fuer PoCs, Prototypen und experimentelle Projekte)

X) Sonstiges (bitte nach dem Tag [Answer]: beschreiben)

[Answer]: A

## Frage 12: Property-Based Testing Extension
Sollen die Property-Based Testing (PBT) Regeln in diesem Projekt angewandt werden?

A) Ja -- alle PBT-Regeln als verbindliche Einschraenkungen anwenden (empfohlen fuer Projekte mit Geschaeftslogik, Datentransformationen, Serialisierung oder zustandsbehafteten Komponenten)

B) Teilweise -- PBT-Regeln nur fuer reine Funktionen und Serialisierungs-Round-Trips anwenden (geeignet fuer Projekte mit begrenzter algorithmischer Komplexitaet)

C) Nein -- PBT-Regeln ueberspringen (geeignet fuer einfache CRUD-Anwendungen, reine UI-Projekte oder duenne Integrationsschichten ohne bedeutende Geschaeftslogik)

X) Sonstiges (bitte nach dem Tag [Answer]: beschreiben)

[Answer]: A
