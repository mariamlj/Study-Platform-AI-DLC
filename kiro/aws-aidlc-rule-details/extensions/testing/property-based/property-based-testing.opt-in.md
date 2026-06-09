# Eigenschaftsbasiertes Testen - Opt-In

**Erweiterung**: Eigenschaftsbasiertes Testen

## Opt-In-Aufforderung

Die folgende Frage wird automatisch in die Klaerungsfragen der Anforderungsanalyse aufgenommen, wenn diese Erweiterung geladen ist:

```markdown
## Frage: Erweiterung fuer eigenschaftsbasiertes Testen
Sollen Regeln fuer eigenschaftsbasiertes Testen (PBT) fuer dieses Projekt durchgesetzt werden?

A) Ja - alle PBT-Regeln als blockierende Einschraenkungen durchsetzen (empfohlen fuer Projekte mit Geschaeftslogik, Datentransformationen, Serialisierung oder zustandsbehafteten Komponenten)

B) Teilweise - PBT-Regeln nur fuer reine Funktionen und Serialisierungs-Roundtrips durchsetzen (geeignet fuer Projekte mit begrenzter algorithmischer Komplexitaet)

C) Nein - alle PBT-Regeln ueberspringen (geeignet fuer einfache CRUD-Anwendungen, reine UI-Projekte oder duenne Integrationsschichten ohne signifikante Geschaeftslogik)

X) Andere (bitte nach dem [Answer]:-Tag unten beschreiben)

[Answer]: 
```
