# AI Agent Guardrails & Ruleset

[🇬🇧 English](README.md) · [🇹🇷 Türkçe](README-tr.md) · **🇩🇪 Deutsch** · [🇷🇺 Русский](README-ru.md)

> Ein portables, sprach- und werkzeugunabhängiges Regelwerk, das KI-Coding-Agenten (Claude Code, Cursor, Roo Code, Cline, Windsurf, GitHub Copilot und Co.) dazu bringt, in jedem Projekt **sicher, ordentlich und nicht-destruktiv** zu arbeiten.

![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)
![AI Agents](https://img.shields.io/badge/AI-Agents-8A2BE2.svg)
![rules: TR | EN](https://img.shields.io/badge/rules-TR%20%7C%20EN-success.svg)

Lege diese Regeln in ein Repository, und dein KI-Agent erhält eine Reihe von **Schutzplanken** (Guardrails): Er sprengt nicht dein Token-Budget, schreibt die Git-Historie nicht um, führt keine destruktiven Tests aus und refaktoriert keinen Code, den du nie angefasst haben wolltest. Das Regelwerk ist reines Markdown – keine Laufzeit, keine Abhängigkeiten – und funktioniert daher mit jedem Agenten, der eine Projekt-Regel-/Speicherdatei liest.

---

## Warum Schutzplanken (Guardrails)?

KI-Coding-Agenten sind schnell und mächtig – genau deshalb brauchen sie Grenzen. Ohne explizite Regeln erledigt ein Agent bereitwillig teure, unumkehrbare oder über den Auftrag hinausgehende Dinge. Diese Regeln verhindern konkrete Fehlschläge:

- **Budget-/Token-Kontrolle** – Unkontrollierte Agentenschleifen und massenhaftes Subagent-Spawnen verbrennen schnell Geld; die Regeln begrenzen ausufernde Arbeit und verlangen eine menschliche Freigabe vor dem Fan-out.
- **Schutz der Git-Historie** – Keine überraschenden Direkt-Commits, keine Force-Pushes, kein Umschreiben von Branches; Änderungen landen als atomare, überprüfbare Commits, die ein Mensch freigibt.
- **Verhindern destruktiver Operationen** – Tests mit Seiteneffekten, Datenbankschreibvorgänge, externe API-Aufrufe und das Löschen von Dateien müssen eine ausdrückliche menschliche Freigabe erfordern, niemals stille Ausführung.
- **Vermeiden von Scope Creep** – Der Agent fasst nur das an, worum er gebeten wurde; „Wenn ich schon mal dabei bin"-Refactorings von unbeteiligtem Code sind tabu.

Wenn du je gesehen hast, wie ein Agent klammheimlich `git push --force` ausführte, eine Datei löschte oder einen Einzeiler-Fix zu einem 40-Dateien-Diff aufblähte, ist dieses Repository das Gegenmittel.

---

## Philosophie

Hinter jeder Regel stehen einige wenige Prinzipien:

- **Human-in-the-Loop** – Unumkehrbare oder seiteneffektbehaftete Aktionen halten an und fragen zuerst einen Menschen.
- **Least Privilege** – Der Agent tut das Minimum, das für die Aufgabe nötig ist, und nicht mehr.
- **Atomare & überprüfbare Änderungen** – Kleine, in sich geschlossene Commits, die ein Mensch tatsächlich lesen und freigeben kann.
- **Transparenz** – Zeige den Befehl *und* seine Ausgabe; keine versteckten Schritte.
- **Fail-Safe als Standard** – Im Zweifel anhalten und fragen, statt zu raten.

---

## Repository-Struktur

```text
agent-ruleset/
├── README.md       # Schaufenster / Integrationsleitfaden (English)
├── README-tr.md    # Schaufenster / Integrationsleitfaden (Türkçe)
├── README-de.md    # Schaufenster / Integrationsleitfaden (Deutsch)
├── README-ru.md    # Schaufenster / Integrationsleitfaden (Русский)
├── LICENSE         # MIT-Lizenz
├── rules-en.md     # Kanonisches Regelwerk — English
├── rules-tr.md     # Kanonisches Regelwerk — Türkçe
├── rules-de.md     # Kanonisches Regelwerk — Deutsch
└── rules-ru.md     # Kanonisches Regelwerk — Русский
```

**Jede `rules-*.md` ist ein kanonisches, gleichwertiges Regelwerk** – `rules-en.md` (Englisch), `rules-tr.md` (Türkisch), `rules-de.md` (Deutsch) und `rules-ru.md` (Russisch) sind inhaltlich identisch. **Wähle die Version, die zur Sprache deines Teams passt,** und ignoriere die übrigen; du bindest immer nur eine in dein Projekt ein.

---

## Integrationsleitfaden

Wähle eine Bereitstellungsmethode (Submodule, Kopieren oder Symlink) und richte dann dein konkretes Werkzeug auf die Regeldatei aus. Die Kernidee: **derselbe Regelwerk-Inhalt wird lediglich umbenannt, per Symlink verknüpft oder importiert – auf den Dateinamen, den das jeweilige Werkzeug erwartet.**

> **Hinweis:** Ersetze in allen folgenden Befehlen `<your-username>` durch deinen tatsächlichen GitHub-Eigentümer (Benutzer oder Organisation).

### a) Git-Submodule (empfohlen, um synchron zu bleiben)

Binde das Regelwerk als Submodule ein, damit du eine einzige Quelle der Wahrheit (Single Source of Truth) hast und Upstream-Aktualisierungen ziehen kannst.

```bash
git submodule add https://github.com/<your-username>/agent-ruleset.git .agent-ruleset
```

Mitwirkende initialisieren es nach dem Klonen:

```bash
git submodule update --init --recursive
```

Später die neuesten Regeln ziehen:

```bash
git submodule update --remote --merge
```

**Vorteil:** eine einzige Quelle der Wahrheit – einmal aktualisieren, überall ziehen. **Nachteil:** Submodules bringen etwas Reibung mit (zusätzlicher Init-Schritt, ein weiterer Zeiger, der aktuell gehalten werden muss).

### b) Kopieren oder Symlink (am einfachsten, ohne Submodule-Mechanik)

Datei direkt in dein Projekt **kopieren**:

```bash
# aus einem lokalen Klon
cp rules-en.md ../my-project/AGENT_RULES.md

# oder direkt herunterladen
curl -fsSL https://raw.githubusercontent.com/<your-username>/agent-ruleset/main/rules-en.md -o ../my-project/AGENT_RULES.md
```

Stattdessen einen **Symlink** verwenden, damit es bei jeder Quelländerung live aktuell bleibt (funktioniert, wenn die Quelle lokal liegt):

```bash
# Das Ziel eines Symlinks wird relativ zum Ort des Links aufgelöst; ein
# relatives Ziel funktioniert daher nur, wenn das Layout passt. Bevorzuge ein absolutes Ziel.
ln -s "$PWD/rules-en.md" ../my-project/AGENT_RULES.md
```

### c) Einbindung in beliebte Werkzeuge

Jeder Agent sucht seine Regeln in einer bestimmten Datei oder einem bestimmten Verzeichnis. Bilde das Regelwerk auf den richtigen Namen ab:

| Werkzeug | Erwartete Regeldatei / erwarteter Ort | So richtest du es auf das Regelwerk aus |
| --- | --- | --- |
| **Claude Code** | `CLAUDE.md` (Projektspeicher, automatisch geladen; `CLAUDE.local.md` für persönliche/nicht eingecheckte Notizen) | Kopiere/verlinke das Regelwerk in `CLAUDE.md` oder füge in `CLAUDE.md` eine `@path`-Importzeile hinzu, die darauf verweist. |
| **Cursor** | `.cursorrules` (veraltete Einzeldatei) **oder** `.cursor/rules/*.mdc` (neueres Regelverzeichnis) | Kopiere/verlinke in `.cursorrules` oder füge eine `.mdc`-Regeldatei unter `.cursor/rules/` hinzu. |
| **Roo Code** | Verzeichnis `.roo/rules/` **oder** Datei `.roorules` | Lege das Regelwerk in `.roo/rules/` ab oder kopiere/verlinke es als `.roorules`. |
| **Cline** | Datei `.clinerules` (**oder** Verzeichnis `.clinerules/`) | Kopiere/verlinke in `.clinerules` oder füge es als Datei in `.clinerules/` ein. |
| **Windsurf** | `.windsurfrules` | Kopiere/verlinke das Regelwerk als `.windsurfrules`. |
| **GitHub Copilot** | `.github/copilot-instructions.md` | Kopiere/verlinke das Regelwerk als `.github/copilot-instructions.md`. |

Nach der Tabelle ist das Muster stets dasselbe – per Kopie umbenennen oder per Symlink live halten:

```bash
# Kopieren: Schnappschuss der Regeln unter dem vom Werkzeug erwarteten Namen
cp rules-en.md ../my-project/.cursorrules

# Symlink: aus einer lokalen Quelle automatisch aktuell halten (absolutes Ziel für Zuverlässigkeit)
ln -s "$PWD/rules-en.md" ../my-project/CLAUDE.md
```

---

## Schnellstart

1. **Wähle deine Sprache** – `rules-en.md` (Englisch), `rules-tr.md` (Türkisch), `rules-de.md` (Deutsch) oder `rules-ru.md` (Russisch).
2. **Lege sie in dein Projekt** – über eine der obigen Methoden (Submodule, Kopieren oder Symlink).
3. **Benenne sie nach der Konvention deines Werkzeugs um** – z. B. `CLAUDE.md`, `.cursorrules`, `.windsurfrules`, `.github/copilot-instructions.md`.
4. **Committe sie**, damit die Agenten des gesamten Teams dieselben Schutzplanken teilen (ersetze `<your-rules-file>` durch den in Schritt 3 gewählten Namen):

```bash
git add <your-rules-file> && git commit -m "Add AI agent guardrails"
```

---

## Mitwirken

PRs, die die Regeln verfeinern, klarstellen oder erweitern, sind willkommen. **Eine Bedingung:** Halte alle Sprachversionen synchron – jede `rules-*.md` muss den anderen inhaltlich entsprechen, ebenso jede `README*.md`. Eine Änderung an einer erfordert die entsprechende Änderung in allen anderen.

## Lizenz

Veröffentlicht unter der [MIT-Lizenz](LICENSE).
