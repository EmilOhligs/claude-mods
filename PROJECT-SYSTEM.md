# Project system: Gegencheck, pull requests, Sheldon status

As of 2026-12-09. How Emil works with Claude across projects, and how the parts are set up. Rationale and sources: [METHODOLOGY.md](METHODOLOGY.md).

The skills and templates are written in German because they steer German-language work; this document describes them in English. German terms that appear in Claude's output are kept as they are, with a translation where helpful.

## Workflow

1. **Work happens in the project.** Claude works directly in the respective Claude project (claude.ai) or repository (Claude Code), no longer through Sheldon.
2. **Code:** Claude works on a branch, never directly on `main`. Tests come first (one sentence per test explaining it), Emil approves them, then the implementation follows. According to the [CLAUDE.md rule](vorlagen/claude-md-regel.md) these are two pull requests: first tests only (approved by Emil's OK in chat or by merging), then the implementation.
3. **Gegencheck** (cross-check): at the end of every larger result, the Gegencheck table appears in the chat; for code it also goes into the PR description under `## Gegencheck`.
4. **Review and merge:** Emil reads the PR including the Gegencheck and merges himself. There is no technical merge block; the template only says "do not merge without a Gegencheck".
5. **Sheldon status:** at the end of a session Emil writes "Sheldon zusammenfassen" ("summarise for Sheldon"). Claude outputs the block `=== SHELDON-STAND ===`, and Emil pastes it into the Sheldon project. Sheldon is now only the project overview.

## Components

| File | Purpose | Where it goes |
| --- | --- | --- |
| [skills/gegencheck/SKILL.md](skills/gegencheck/SKILL.md) | Skill `gegencheck` | Claude Code and claude.ai |
| [skills/sheldon-stand/SKILL.md](skills/sheldon-stand/SKILL.md) | Skill `sheldon-stand` | Claude Code and claude.ai |
| [vorlagen/claude-md-regel.md](vorlagen/claude-md-regel.md) | Rule for the global CLAUDE.md | append to `~/.claude/CLAUDE.md` |
| [vorlagen/pull_request_template.md](vorlagen/pull_request_template.md) | PR template with a mandatory Gegencheck section | `.github/pull_request_template.md` in every code repository |
| [vorlagen/zeilen-praeferenzen-und-projektanweisungen.md](vorlagen/zeilen-praeferenzen-und-projektanweisungen.md) | Text for claude.ai | personal preferences and project instructions |

The skills are deliberately not packaged as a plugin: plugin skills would carry the plugin name as a prefix (`<plugin-name>:gegencheck`), while the rules call them `gegencheck` and `sheldon-stand`.

### Skill `gegencheck`

Checks the core claims of a result against their sources. Triggers at the end of every larger result (new facts, code, a decision proposal, text for publication), before every PR, and on "prüf" ("check") or "Gegencheck".

- At most 8 claims, each marked `belegt` (sourced, with source and verbatim quote) or `Einschätzung` (assessment).
- In Claude Code a subagent with no prior context checks every source itself; without a subagent Claude does a separate second pass and the header says "ohne Prüfer" (without reviewer).
- Output: a table `# | Aussage | Urteil | Quelle` (claim, verdict, source) with the verdicts `✓ bestätigt` (confirmed), `~ teilweise` (partly), `✗ nicht belegbar` (not supported) and `Einschätzung` (assessment); below it, per claim, the quote, why it matters and how to check it yourself, plus open decisions with a recommendation.
- Emil answers briefly ("1 ok, 2 wrong because …"). Anything wrong is corrected first.

### Skill `sheldon-stand`

Summarises the project status at the end of a session as a fixed plain-text block. Triggers on "Sheldon zusammenfassen", "Sheldon-Stand", "für Sheldon" or the end of a session.

- Fields in a fixed order: Projekt, Datum, Stand, Erledigt, Nächste Schritte (at most 3), Offen, Gegencheck, Links (project, date, status, done, next steps, open, Gegencheck, links).
- Claude never changes Sheldon itself; Emil pastes the block there and the Sheldon chat incorporates it.

## Installation

The repository paths below assume `~/Developer/claude-mods`.

### Claude Code (Mac)

Link both skills into `~/.claude/skills/`; the command and its explanation are in the [README, Loading in Claude Code](README.md#loading-in-claude-code). Check: run `/skills`, both must appear.

### claude.ai

Prerequisite: Settings › Capabilities › "Code execution and file creation" switched on. Then build one ZIP per skill folder and upload it via "Plugins" in the sidebar (claude.ai/plugins, "Add" → "Upload plugin"); in the older interface under Customize › Skills → "+" → "Upload a skill" ([help page](https://support.claude.com/en/articles/12512180-use-skills-in-claude)). Alternatively save it via the save card in the chat.

```bash
cd ~/Developer/claude-mods/skills && zip -r ~/Desktop/gegencheck.zip gegencheck && zip -r ~/Desktop/sheldon-stand.zip sheldon-stand
```

Packs each skill folder into its own ZIP on the desktop. Changes nothing in the repository, no network; an existing ZIP of the same name is added to, so delete it first if it is old.

After changing a skill, rebuild the ZIP and upload it again; claude.ai does not read the repository.

### CLAUDE.md rule

Append the contents of [vorlagen/claude-md-regel.md](vorlagen/claude-md-regel.md) to `~/.claude/CLAUDE.md`. The rule requires a branch instead of `main`, tests before implementation, a Gegencheck with a reviewer before every PR, PRs created with `gh pr create`, and offering the Sheldon status at the end of a session.

Interplay with the existing CLAUDE.md: there, "commit only on explicit instruction" applies. Claude creates the PR with `gh pr create` after showing the title and description including `## Gegencheck`; Emil merges. So that `gh` works despite the sandbox, only the PR commands are listed in `sandbox.excludedCommands` (see [SETUP-BRIEFING.md](SETUP-BRIEFING.md), section "Access and security"). Tests count as approved by Emil's OK in chat or by merging the test PR; the rule and the `gegencheck` skill say so, the existing CLAUDE.md names the OK in chat.

### PR template

In every repository Claude Code works in, place [vorlagen/pull_request_template.md](vorlagen/pull_request_template.md) as `.github/pull_request_template.md` and commit it. GitHub then pre-fills every new PR description with the sections "Was und warum" (what and why), "Gegencheck" and "Selbst prüfen" (check it yourself). Branch protection or a review block are not part of this.

### Preferences and project instructions (claude.ai)

Paste the text from [vorlagen/zeilen-praeferenzen-und-projektanweisungen.md](vorlagen/zeilen-praeferenzen-und-projektanweisungen.md):

- the whole block as personal preferences (it replaces the previous ones),
- one line into the project instructions of each working project, with that project's name in Sheldon,
- one line into the project instructions of Sheldon.

## Switching over and trial run

Do not start the old loop (rounds, overnight runs) any more; finish open work in the respective project chat and close it there with "Sheldon zusammenfassen".

Trial run: have a small task done in a project chat. The Gegencheck table must appear at the end. Then write "Sheldon zusammenfassen" and paste the block into Sheldon; Sheldon confirms with a line "<project>: Stand vom … eingetragen …" (status of … recorded).
