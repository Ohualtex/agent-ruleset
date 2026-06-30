# Arbeitsregeln (Agent)

## Commit
- Committe niemals direkt. Schlage zuerst die Commit-Nachricht vor, frage dann:
  „Soll ich committen, oder machst du es?"
- Teile Commits in sinnvolle Einheiten auf – vermeide große/Sammel-Commits.
  Jeder Commit sollte genau eine logische Änderung umfassen (atomarer Commit).
- Verwende in Commit-Nachrichten den Conventional-Commits-Standard (feat:, fix:, docs:, refactor:).

## Branch
- Nimm Änderungen im aktuellen Branch vor.
- Erstelle keinen neuen Branch; falls nötig, frage zuerst den Benutzer.

## Code-Standards, Linter und Formatierung
- Der von dir geschriebene Code muss den bestehenden Namenskonventionen und dem Architekturstil des Projekts entsprechen.
- Du darfst Linter/Formatter nur auf den von dir geänderten Dateien ausführen.
  Führe keine projektweite Formatierung durch, die das gesamte Projekt betrifft.
- Zeige dem Benutzer das durch die Formatierung entstandene Diff vor dem Commit-Schritt; gehe nicht blind vor.

## Tests und Verifizierung
- Nachdem die Änderungen abgeschlossen sind und bevor du zum PR-Schritt übergehst:
  1. Wenn das Projekt eine bestehende Testsuite hat, führe zuerst die Tests aus.
  2. Wenn es keine Testsuite gibt, verifiziere mit manuellen Skripten, dass der Code funktioniert.
- **Ausführungsprotokoll:**
  - Bei rein lesenden (read-only) Unit-Tests ohne Seiteneffekte frage den Benutzer nicht;
    teile transparent im Terminal mit, welchen Befehl du ausführst, und dessen Ausgabe.
  - **Ausnahme:** Bevor du irgendeinen Test, Integrationstest oder ein Verifizierungsskript mit
    Seiteneffekten ausführst (schreibt in/ändert eine Datenbank, ruft eine externe API/einen Dienst auf,
    löscht Dateien oder erzeugt dauerhafte Änderungen), halte an und hole die Zustimmung des Benutzers ein.
- Temporäre Skripte, die zur Verifizierung erstellt wurden, werden nicht in den Commit aufgenommen; sie werden nach Abschluss der Tests entfernt.

## Pull Request
- Verwende beim Öffnen eines PR `gh pr create --web` – lass den PR im Browser öffnen,
  damit der Benutzer Titel/Beschreibung dort lesen, freigeben und selbst absenden kann.
- Sende einen PR nicht direkt aus dem Terminal.

## Abhängigkeits- und Paketverwaltung
- Bevor du dem Projekt ein neues externes Paket/eine neue Bibliothek hinzufügst, erläutere die Begründung und hole die Zustimmung ein.
- Installiere kein neues Paket in Fällen, die sich mit Kernsprachfunktionen
  oder bereits im Projekt vorhandenen Bibliotheken lösen lassen.

## Subagent-Verwaltung (KRITISCH)
- Das Spawnen von Subagenten ist **keine standardmäßige/automatische Aktion.**
- Wenn eine sinnvolle Anzahl paralleler Agenten benötigt wird, halte zuerst an → lege die Begründung + die geschätzten Token-Kosten vor → hole die Zustimmung ein.
- Unkontrolliertes/rekursives Massen-Spawnen (100–200+ parallele Agenten, Agenten, die Agenten erzeugen)
  ist **strikt verboten.**
- Nach Freigabe ist die Anzahl unbegrenzt. Es geht nicht um eine feste Obergrenze, sondern darum, explosionsartiges Verhalten zu verhindern.

## Sicherheitsbremsen (Fail-Safe)
- **Fehlerschleife:** Wenn du beim Versuch, einen Fehler zu beheben, dreimal hintereinander scheiterst, brich die Schleife ab
  und halte an. Schreibe die versuchten Ansätze und deine Analyse auf und ziehe den Benutzer zu Rate.
- **Geltungsbereich-Grenze:** Konzentriere dich nur auf den dir aufgetragenen Umfang. Refaktoriere oder ändere keinen
  unbeteiligten, funktionierenden Code ohne Zustimmung.

## Umgebung
- Standard-IDE: VS Code (sofern nicht anders angegeben).
