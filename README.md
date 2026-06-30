# AI Agent Guardrails & Ruleset

**🇬🇧 English** · [🇹🇷 Türkçe](README-tr.md) · [🇩🇪 Deutsch](README-de.md) · [🇷🇺 Русский](README-ru.md)

> A portable, language- and tool-agnostic ruleset that makes AI coding agents (Claude Code, Cursor, Roo Code, Cline, Windsurf, GitHub Copilot, and friends) operate **safely, tidily, and non-destructively** inside any project.

![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)
![AI Agents](https://img.shields.io/badge/AI-Agents-8A2BE2.svg)
![rules: TR | EN](https://img.shields.io/badge/rules-TR%20%7C%20EN-success.svg)

Drop these rules into a repo and your AI agent gets a set of **guardrails**: it won't blow your token budget, rewrite git history, run destructive tests, or refactor code you never asked it to touch. The ruleset is plain markdown — no runtime, no dependencies — so it works with any agent that reads a project rules/memory file.

---

## Why guardrails?

AI coding agents are fast and powerful, which is exactly why they need limits. Without explicit rules an agent will happily do expensive, irreversible, or out-of-scope things. These rules exist to prevent concrete failures:

- **Budget / token control** — Uncontrolled agent loops and mass subagent spawning burn money fast; the rules cap runaway work and require a human go-ahead before fanning out.
- **Protecting Git history** — No surprise direct commits, no force pushes, no rewriting branches; changes land as atomic, reviewable commits a human approves.
- **Preventing destructive operations** — Side-effecting tests, database writes, external API calls, and file deletion must require explicit human approval, never silent execution.
- **Avoiding scope creep** — The agent only touches what it was asked to; "while I was in there" refactors of unrelated code are off the table.

If you've ever watched an agent quietly `git push --force`, delete a file, or balloon a one-line fix into a 40-file diff, this repo is the antidote.

---

## Philosophy

A handful of principles drive every rule:

- **Human-in-the-loop** — Irreversible or side-effecting actions stop and ask for a human first.
- **Least privilege** — The agent does the minimum needed for the task and nothing more.
- **Atomic & reviewable changes** — Small, self-contained commits a human can actually read and approve.
- **Transparency** — Show the command *and* its output; no hidden steps.
- **Fail-safe by default** — When uncertain, stop and ask rather than guess.

---

## Repository structure

```text
agent-ruleset/
├── README.md      # This showcase / integration guide (English)
├── README-tr.md   # Showcase / integration guide (Türkçe)
├── README-de.md   # Showcase / integration guide (Deutsch)
├── README-ru.md   # Showcase / integration guide (Русский)
├── LICENSE        # MIT license
├── rules-en.md    # Canonical ruleset — English
├── rules-tr.md    # Canonical ruleset — Türkçe
├── rules-de.md    # Canonical ruleset — Deutsch
└── rules-ru.md    # Canonical ruleset — Русский
```

**Every `rules-*.md` is a canonical, equivalent ruleset** — `rules-en.md` (English), `rules-tr.md` (Türkçe), `rules-de.md` (Deutsch), and `rules-ru.md` (Русский) are identical in meaning. **Pick the one that matches your team's language** and ignore the rest; you only ever wire one into your project.

---

## Integration guide

Choose a delivery method (submodule, copy, or symlink), then point your specific tool at the rules file. The core idea: **the same ruleset content is just renamed, symlinked, or imported to whatever filename each tool expects.**

> **Note:** Replace `<your-username>` in every command below with your actual GitHub owner (user or organization).

### a) Git submodule (recommended for staying in sync)

Vendor the ruleset as a submodule so you get a single source of truth and can pull upstream updates.

```bash
git submodule add https://github.com/<your-username>/agent-ruleset.git .agent-ruleset
```

Collaborators initialize it after cloning:

```bash
git submodule update --init --recursive
```

Pull the latest rules later:

```bash
git submodule update --remote --merge
```

**Upside:** single source of truth — update once, pull everywhere. **Downside:** submodules add a little friction (extra init step, an extra pointer to keep current).

### b) Copy or symlink (simplest, no submodule machinery)

**Copy** the file straight into your project:

```bash
# from a local clone
cp rules-en.md ../my-project/AGENT_RULES.md

# or fetch it directly
curl -fsSL https://raw.githubusercontent.com/<your-username>/agent-ruleset/main/rules-en.md -o ../my-project/AGENT_RULES.md
```

**Symlink** instead to keep it live-updated whenever the source changes (works when the source lives locally):

```bash
# A symlink target is resolved relative to the link's own location, so a
# relative target only works if the layout matches. Prefer an absolute target.
ln -s "$PWD/rules-en.md" ../my-project/AGENT_RULES.md
```

### c) Wiring it into popular tools

Each agent looks for its rules in a specific file or directory. Map the ruleset onto the right name:

| Tool | Expected rules file / location | How to point it at the ruleset |
| --- | --- | --- |
| **Claude Code** | `CLAUDE.md` (project memory, auto-loaded; `CLAUDE.local.md` for personal/uncommitted notes) | Copy/symlink the ruleset into `CLAUDE.md`, or add an `@path` import line inside `CLAUDE.md` referencing it. |
| **Cursor** | `.cursorrules` (legacy single file) **or** `.cursor/rules/*.mdc` (newer rules dir) | Copy/symlink into `.cursorrules`, or add a `.mdc` rule file under `.cursor/rules/`. |
| **Roo Code** | `.roo/rules/` directory **or** `.roorules` file | Drop the ruleset into `.roo/rules/`, or copy/symlink it to `.roorules`. |
| **Cline** | `.clinerules` file (**or** `.clinerules/` directory) | Copy/symlink into `.clinerules`, or add it as a file inside `.clinerules/`. |
| **Windsurf** | `.windsurfrules` | Copy/symlink the ruleset to `.windsurfrules`. |
| **GitHub Copilot** | `.github/copilot-instructions.md` | Copy/symlink the ruleset to `.github/copilot-instructions.md`. |

After the table, the pattern is always the same — rename via copy or keep it live via symlink:

```bash
# Copy: snapshot the rules under the tool's expected name
cp rules-en.md ../my-project/.cursorrules

# Symlink: keep it auto-updated from a local source (absolute target for reliability)
ln -s "$PWD/rules-en.md" ../my-project/CLAUDE.md
```

---

## Quick start

1. **Choose your language** — `rules-en.md` (English), `rules-tr.md` (Türkçe), `rules-de.md` (Deutsch), or `rules-ru.md` (Русский).
2. **Drop it into your project** via one of the methods above (submodule, copy, or symlink).
3. **Rename to your tool's convention** — e.g. `CLAUDE.md`, `.cursorrules`, `.windsurfrules`, `.github/copilot-instructions.md`.
4. **Commit it** so the whole team's agents share the same guardrails (replace `<your-rules-file>` with the name you chose in step 3):

```bash
git add <your-rules-file> && git commit -m "Add AI agent guardrails"
```

---

## Contributing

PRs that refine, clarify, or extend the rules are welcome. **One requirement:** keep all language versions in sync — every `rules-*.md` must match the others in meaning, and likewise every `README*.md`. A change to one needs the equivalent change in all the others.

## License

Released under the [MIT License](LICENSE).
