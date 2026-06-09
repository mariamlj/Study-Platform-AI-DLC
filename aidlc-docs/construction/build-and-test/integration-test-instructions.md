# Integrationstestanweisungen -- Lernplattform fuer Vestibular

## Zweck
Interaktionen zwischen Frontend und Backend sowie zwischen verschiedenen Backend-Services testen.

## Setup

### 1. Backend starten
```bash
cd backend
./mvnw spring-boot:run
```
Warten auf: `Started VestibularApplication`

### 2. Frontend starten
```bash
cd frontend
npm start
```
Warten auf: `Compiled successfully`

---

## Testszenarien

### Szenario 1: Vollstaendiger Authentifizierungsablauf
1. `http://localhost:3000` aufrufen -> Weiterleitung zu `/login`
2. "Registrieren" klicken -> zu `/register` navigieren
3. Ausfuellen: Name, E-Mail, Passwort (8+ Zeichen), Passwort bestaetigen
4. Absenden -> Weiterleitung zu `/` (Startseite)
5. Pruefen: Seitenmenue sichtbar, Inhalte geladen
6. "Abmelden" klicken -> Weiterleitung zu `/login`
7. Anmeldung mit erstellten Zugangsdaten -> Erfolg

**Erwartetes Ergebnis**: Vollstaendiger Ablauf ohne Fehler, Session via Cookie persistiert.

### Szenario 2: Lernablauf (Inhalt + Quiz)
1. Anmelden
2. Auf der Startseite Materialien nach Fachbereich organisiert pruefen
3. Nach "Mathematik" filtern -> nur Mathematik-Materialien
4. Material anklicken -> vollstaendigen Inhalt ansehen
5. Zu "Quizzes" navigieren -> Quiz-Liste
6. Quiz auswaehlen -> starten (eine Frage auf einmal)
7. Frage beantworten -> sofortiges Feedback (richtig/falsch + Erklaerung)
8. Alle Fragen abschliessen -> Ergebnis sehen (Richtige/Gesamt, %)

**Erwartetes Ergebnis**: Sofortiges Feedback funktioniert, Ergebnis wird gespeichert.

### Szenario 3: Upload und Quiz-Generierung
1. Anmelden
2. Zu "Meine Materialien" navigieren
3. .txt-Datei mit 50+ Woertern hochladen
4. Pruefen: Material erscheint in der Liste
5. "Generiertes Quiz anzeigen" klicken -> Luecken- und Wahr/Falsch-Fragen angezeigt
6. Pruefen: Fragen ergeben Sinn im Bezug zum Originaltext

**Erwartetes Ergebnis**: Fragen automatisch aus dem Text generiert.

### Szenario 4: Karteikarten mit verteilter Wiederholung
1. Anmelden
2. Zu "Karteikarten" navigieren
3. Neue Karteikarte erstellen (Vorderseite, Rueckseite, Fachbereich)
4. Pruefen: Karte erscheint in der Liste
5. "Wiederholung starten" klicken
6. Vorderseite sehen -> klicken zum Umdrehen -> Rueckseite sehen
7. Bewerten (0-5) -> naechste Karte oder Sitzung abgeschlossen
8. Pruefen: nextReviewDate gemaess SM-2 aktualisiert

**Erwartetes Ergebnis**: SM-2-Algorithmus funktioniert, Karten neu eingeplant.

### Szenario 5: Fortschritts-Dashboard
1. Anmelden
2. Mindestens 1 Quiz abschliessen und 1 Material aufrufen
3. Zu "Profil" navigieren
4. Zaehler pruefen: abgeschlossene Quizzes > 0, aufgerufene Materialien > 0

**Erwartetes Ergebnis**: Metriken spiegeln tatsaechliche Aktivitaet wider.

### Szenario 6: Sicherheit
1. Versuch auf `/api/contents` ohne Cookie zuzugreifen -> 401
2. Versuch Anmeldung mit falschem Passwort 5x -> 429 (gesperrt)
3. Sicherheitsheader (CSP, HSTS, etc.) in den Antworten pruefen
4. Versuch auf Karteikarte eines anderen Benutzers zuzugreifen -> 404 (Eigentuemerpruefung)

**Erwartetes Ergebnis**: Sicherheitsschutzmassnahmen funktionieren.

---

## Automatisierte Integrationstests ausfuehren

```bash
# Backend-Integrationstests (Spring Boot Test)
cd backend
./mvnw test -Dtest="*IntegrationTest"

# Frontend E2E (wenn Cypress/Playwright konfiguriert - zukuenftig)
# cd frontend && npx cypress run
```

## Bereinigung

```bash
# Backend stoppen: Ctrl+C im Terminal
# Frontend stoppen: Ctrl+C im Terminal
# Datenbank zuruecksetzen: rm backend/data/vestibular.db (wird beim naechsten Start neu erstellt)
```
