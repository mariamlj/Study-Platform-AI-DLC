# Arbeitseinheiten -- Story Map

## Story-zu-Einheit-Zuordnung

| Story | Titel | Einheit | Begruendung |
|-------|-------|---------|-------------|
| US-01 | Kontoregistrierung | Einheit 1: Lernkern | Technische Voraussetzung fuer alle Features |
| US-02 | Anmeldung und Abmeldung | Einheit 1: Lernkern | Technische Voraussetzung fuer alle Features |
| US-03 | Inhalte durchsuchen und abrufen | Einheit 1: Lernkern | Kernwert -- verstreute Suche loesen |
| US-04 | Quiz mit Feedback absolvieren | Einheit 1: Lernkern | Kernwert -- sofortiges Feedback |
| US-08 | Mit Seitenmenue navigieren | Einheit 1: Lernkern | Anwendungs-Shell, notwendig fuer UX |
| US-05 | Quiz durch Upload generieren | Einheit 2: Personalisierte Uebung | Personalisierungsfeature, abhaengig von Quiz-Infrastruktur |
| US-06 | Karteikarten mit verteilter Wiederholung | Einheit 2: Personalisierte Uebung | Personalisierungsfeature, unabhaengig |
| US-07 | Woechentlichen Fortschritt anzeigen | Einheit 3: Fortschritt und Feinschliff | Abhaengig von Daten aus Einheit 1 und 2 |

## Abdeckungspruefung

- **Stories gesamt**: 8
- **Zugewiesene Stories**: 8 (100% Abdeckung)
- **Einheit 1**: 5 Stories (US-01, US-02, US-03, US-04, US-08)
- **Einheit 2**: 2 Stories (US-05, US-06)
- **Einheit 3**: 1 Story (US-07)

## Wertlieferung pro Einheit

| Einheit | Gelieferter Wert | Unabhaengig? |
|---------|-----------------|--------------|
| Einheit 1 | Student kann auf Inhalte zugreifen und Quizzes mit Feedback machen -- loest 2 der 3 Hauptprobleme | Ja -- funktioniert allein |
| Einheit 2 | Student kann Lernen mit Upload und Karteikarten personalisieren -- loest Memorisierungsproblem | Ja (mit Einheit 1) -- fuegt inkrementellen Wert hinzu |
| Einheit 3 | Student kann Fortschritt verfolgen -- loest Problem fehlender Sichtbarkeit | Ja (mit Einheit 1+2) -- vervollstaendigt das Wertversprechen |

## Prioritaetsausrichtung

| Einheit | Stories nach Prioritaet |
|---------|------------------------|
| Einheit 1 | 5x P1 (alle P1 des Projekts) |
| Einheit 2 | 2x P2 |
| Einheit 3 | 1x P2 |

Die Zerlegung ist an der Priorisierung ausgerichtet: Einheit 1 liefert alle P1, Einheiten 2 und 3 liefern P2.
