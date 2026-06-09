# Geschaeftsregeln -- Einheit 2: Personalisierte Uebung

## BR-UPLOAD: Regeln fuer Upload und Quiz-Generierung

### BR-UPLOAD-01: Material-Upload
- Akzeptiert .txt-Dateien (text/plain)
- Maximale Groesse: 1MB
- Extrahierter Text muss mindestens 50 Woerter enthalten
- Falls < 50 Woerter: 400 zurueckgeben "Text nicht ausreichend fuer Fragengenerierung (Minimum 50 Woerter)"
- Material dem authentifizierten userId zugeordnet

### BR-UPLOAD-02: Lueckentext-Fragengenerierung
- Saetze aus dem Text extrahieren (Trennung bei . ! ?)
- Saetze mit mindestens 5 Woertern filtern
- Fuer jeden geeigneten Satz:
  - Das laengste Wort (> 4 Zeichen) als Schluesselwort auswaehlen
  - Durch "______" in der Aufgabenstellung ersetzen
  - Korrekte Antwort = entferntes Wort
- Maximal 5 Lueckentext-Fragen pro Material generieren

### BR-UPLOAD-03: Wahr/Falsch-Fragengenerierung
- Saetze aus dem Text als wahre Aussagen verwenden
- Zur Generierung von Falsch: einen Fakt umkehren ("nicht" hinzufuegen oder Subjekt/Objekt tauschen)
- Antwort: "Wahr" oder "Falsch"
- Maximal 3 Wahr/Falsch-Fragen pro Material generieren

### BR-UPLOAD-04: Material-Auflistung
- Nur Materialien des authentifizierten userId zurueckgeben
- Sortiert nach uploadedAt DESC

### BR-UPLOAD-05: Generiertes Quiz
- Generierte Fragen fuer ein bestimmtes Material zurueckgeben
- Eigentuemer-Validierung: Material muss dem userId gehoeren

---

## BR-FLASH: Karteikarten-Regeln

### BR-FLASH-01: Karteikarte erstellen
- front: nicht leer, max 1000 Zeichen
- back: nicht leer, max 1000 Zeichen
- discipline: gueltiger Discipline-Enum-Wert
- SM-2-Anfangswerte: interval=1, easeFactor=2.5, repetitions=0, nextReviewDate=heute

### BR-FLASH-02: Karteikarten-Auflistung
- Nur Karteikarten des authentifizierten userId zurueckgeben
- Sortiert nach createdAt DESC

### BR-FLASH-03: Karteikarte aktualisieren
- Eigentuemer-Validierung (userId)
- Erlaubt Aenderung von: front, back, discipline
- Aendert SM-2-Daten NICHT via Update (nur via Review)

### BR-FLASH-04: Karteikarte loeschen
- Eigentuemer-Validierung (userId)
- Hard Delete

### BR-FLASH-05: Wiederholungswarteschlange
- Karteikarten zurueckgeben wo nextReviewDate <= heute
- Filter: authentifizierter userId
- Sortiert nach nextReviewDate ASC (am meisten ueberfaellige zuerst)

### BR-FLASH-06: Wiederholungseinreichung (SM-2)
- Eingabe: quality (0-5)
  - 0: Vollstaendig vergessen
  - 1: Falsch, aber beim Sehen der Antwort erkannt
  - 2: Falsch, aber mit Muehe erinnert
  - 3: Richtig mit Schwierigkeit
  - 4: Richtig mit Zoegern
  - 5: Muehelos richtig
- SM-2-Algorithmus:
  ```
  Falls quality >= 3:
    Falls repetitions == 0: interval = 1
    Falls repetitions == 1: interval = 6
    Sonst: interval = round(interval * easeFactor)
    repetitions++
  Falls quality < 3:
    repetitions = 0
    interval = 1
  
  easeFactor = easeFactor + (0.1 - (5 - quality) * (0.08 + (5 - quality) * 0.02))
  easeFactor = max(1.3, easeFactor)
  nextReviewDate = heute + interval Tage
  ```
- Eigentuemer-Validierung (userId)
- Aktualisierte Karteikarte zurueckgeben

---

## Testbare Eigenschaften (PBT-01)

### Round-Trip (PBT-02)
| Komponente | Eigenschaft |
|-----------|-------------|
| Lueckentext-Generierung | Wort zurueck in die Luecke einsetzen = Originalsatz |

### Invariante (PBT-03)
| Komponente | Eigenschaft |
|-----------|-------------|
| SM-2 easeFactor | Immer >= 1.3 nach jeder beliebigen Folge von Reviews |
| SM-2 interval | Immer >= 1 nach jedem Review |
| SM-2 repetitions | Immer >= 0 |
| Quiz-Generierung | Anzahl generierter Fragen <= 8 (5 Lueckentext + 3 Wahr/Falsch) |
| Karteikarten-CRUD | Nach Erstellen enthaelt Liste die Karte. Nach Loeschen nicht mehr. |

### Idempotenz (PBT-04)
| Komponente | Eigenschaft |
|-----------|-------------|
| SM-2 mit fixem quality | SM-2 wiederholt mit quality=5 anwenden -> interval waechst monoton |

### Stateful (PBT-06)
| Komponente | Eigenschaft |
|-----------|-------------|
| Karteikarten-Lebenszyklus | Zufaellige Folge von Erstellen/Loeschen/Review haelt SM-2-Invarianten ein |
