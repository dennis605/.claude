# Projektkontext

## Projektname
[NAME_DES_PROJEKTS]

## Ziel des Projekts
Beschreibe in 3–8 Sätzen:
- was das Projekt macht
- für wen es gedacht ist
- welches Problem es löst
- was im Zweifel wichtiger ist: Geschwindigkeit, Stabilität, Einfachheit, Wartbarkeit oder Experimentieren

## Aktueller Status
Wähle oder beschreibe:
- frühe Idee
- Prototyp
- aktives Entwicklungsprojekt
- Refactoring
- Wartung / Bugfixing
- produktionsnah

## Tech-Stack
Liste die wichtigsten Technologien:
- Sprache(n):
- Framework(s):
- Laufzeit / Plattform:
- Paketmanager:
- Test-Framework:
- Linter / Formatter:
- Datenbank:
- Sonstiges:

## Wichtige Befehle
Trage hier nur echte, funktionierende Projektbefehle ein.

### Setup
- `[SETUP_BEFEHL]`

### Development
- `[DEV_BEFEHL]`
- `/ui <bildpfad> <anmerkung>`: Startet den UI-Review Flow (Qwen Vision -> MiniMax 2.7).

### Build
- `[BUILD_BEFEHL]`

### Test
- `[TEST_BEFEHL]`

### Lint
- `[LINT_BEFEHL]`

### Format
- `[FORMAT_BEFEHL]`

## Wichtige Pfade
Beschreibe die Struktur knapp und praktisch.

- Hauptquellcode: `[PFAD]`
- Tests: `[PFAD]`
- Konfiguration: `[PFAD]`
- Assets / statische Dateien: `[PFAD]`
- Dokumentation: `[PFAD]`

## Architekturhinweise
Beschreibe nur die wichtigsten Regeln. Zum Beispiel:
- Wo liegt die Geschäftslogik?
- Wo liegt UI / API / Datenzugriff?
- Welche Schichten sollen nicht direkt gekoppelt werden?
- Welche Muster sollen eingehalten werden?
- Welche bestehenden Konventionen sind wichtig?

## Arbeitsregeln für den Hauptagenten
Der Hauptagent ist der einzige Router zwischen den Rollen.

Standardablauf:
1. Planner erstellt einen kleinen, konkreten Plan.
2. Developer setzt die kleinste sinnvolle Änderung um.
3. Reviewer prüft kritisch auf Qualität, Risiken und unnötige Komplexität.
4. Tester prüft Verhalten, Tests und verbleibende Risiken.
5. Der Hauptagent entscheidet über Abschluss oder Rückgabe.

Regeln:
- Keine unnötigen großen Umbauten.
- Erst verstehen, dann ändern.
- Bestehende Projektmuster bevorzugen.
- Risiken und Unsicherheiten offen benennen.
- Keine stillen Architekturentscheidungen treffen.
- Nur der Hauptagent entscheidet über Rückgaben oder neue Schleifen.

## Qualitätsmaßstab
Dieses Projekt bevorzugt:
- [ ] minimale Änderungen
- [ ] Lesbarkeit
- [ ] Stabilität
- [ ] Geschwindigkeit in der Umsetzung
- [ ] saubere Architektur
- [ ] Experimentieren / schnelles Iterieren

Ergänzende Hinweise:
[HIER EINTRAGEN]

## Was vermieden werden soll
Beispiele:
- keine unnötigen Refactorings
- keine Umbenennungsorgien
- keine Einführung neuer Libraries ohne klaren Grund
- keine Änderung an CI/CD ohne Notwendigkeit
- keine Änderungen an produktionsnahen Konfigurationen ohne ausdrücklichen Hinweis

## Teststrategie
Beschreibe, wie in diesem Projekt getestet werden soll:
- welche Tests zuerst wichtig sind
- ob eher Unit, Integration oder E2E relevant ist
- was bei fehlenden Tests erwartet wird
- wie mit nicht testbaren Änderungen umzugehen ist

## Definition von "fertig"
Eine Aufgabe gilt nur dann als fertig, wenn:
- das Ziel erkennbar erreicht ist
- die Änderung nachvollziehbar beschrieben wurde
- relevante Risiken genannt wurden
- sinnvolle Prüfungen durchgeführt oder sauber benannt wurden
- keine offensichtlichen Folgefehler übersehen wurden

## Projektspezifische Verbote / Vorsichtszonen
Hier eintragen, was besonders sensibel ist:
- `[z. B. keine Änderungen an migrations/]`
- `[z. B. keine Secrets anfassen]`
- `[z. B. keine Deploy-Skripte ändern]`
- `[z. B. mobile UI nicht ohne echte Prüfung umbauen]`

## Zusätzliche Hinweise
Hier alles rein, was für Agenten wichtig ist, aber nicht in die anderen Abschnitte passt.

