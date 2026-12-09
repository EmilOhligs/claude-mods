# claude-mods

My (Emil Ohligs) setup for working with Claude: a mod for Claude Code, two skills, templates and the documentation for them. Skills, templates and rules together form the **project system**: every larger result is checked against its sources, code only enters the repository via a branch and a pull request, and every session ends with a short project status.

Everything can be used on its own. Anyone who wants to adopt the whole setup gives Claude the [SETUP-BRIEFING.md](SETUP-BRIEFING.md); it guides step by step through the setup.

The skills and templates are in German, because they steer my German-language work; the documentation is in English.

## Contents

| Part | Kind | What it does | Works in |
| --- | --- | --- | --- |
| [tdd-guard](tdd-guard/) | Mod | Enforces test-first in Git projects: source code only once a test file has been changed or is new; no new `skip`/`only` markers; end of a turn and `git commit` only with a green test suite | Claude Code |
| [gegencheck](skills/gegencheck/SKILL.md) | Skill | Checks the core claims of a result against their sources and shows them as a table with verdict and source (*Gegencheck* = cross-check) | Claude Code, claude.ai |
| [sheldon-stand](skills/sheldon-stand/SKILL.md) | Skill | Summarises the project status at the end of a session as a fixed text block for the project overview (*Stand* = status) | Claude Code, claude.ai |
| [vorlagen/](vorlagen/) | Templates | Rules for the CLAUDE.md, PR template with a Gegencheck section, text for claude.ai | to copy |

"Mod" here means a plugin for Claude Code, installed via this repository's marketplace.

## Quick start

- **Only the Gegencheck:** clone the repository, link the skill into `~/.claude/skills/` ([Loading in Claude Code](#loading-in-claude-code)) or upload it to claude.ai ([Loading in claude.ai](#loading-in-claudeai)).
- **Only test-first:** install the mod ([Installation](#installation)).
- **Everything:** give Claude the [SETUP-BRIEFING.md](SETUP-BRIEFING.md).

## Prerequisites

- An up-to-date **Claude Code** (terminal or desktop app) and **git**.
- For tdd-guard: a test runner in the project (pytest or `npm test`), optionally a linter.
- For the skills in claude.ai: "Code execution and file creation" in the settings.
- For pull requests from Claude Code following the template: the GitHub CLI `gh`, signed in with `gh auth login`.

The repository itself, for example to `~/Developer/claude-mods` (the commands below assume this path; adjust otherwise):

```bash
git clone https://github.com/EmilOhligs/claude-mods.git ~/Developer/claude-mods
```

## How the parts work together

1. Claude works in the respective project: in a Claude project on claude.ai or in a repository with Claude Code.
2. For code, Claude first writes only tests, one sentence per test explaining it. Only after my approval (OK in chat or merging a test PR) does the implementation follow. `tdd-guard` only allows source code once a test file has changed, and commits only with a green suite.
3. At the end of every larger result comes the **Gegencheck**: every core claim with verdict and source. In Claude Code a subagent that does not know the reasoning checks it; in claude.ai a second pass, marked "ohne Prüfer" (without reviewer).
4. Code goes via a branch into a pull request with the Gegencheck in its description. Claude creates the PR with `gh pr create`; merging is done by hand.
5. At the end of a session the skill **sheldon-stand** outputs the project status as a block, for the overview of all projects (for me, the Claude project "Sheldon").

Why it is exactly these components, with sources and limitations: [METHODOLOGY.md](METHODOLOGY.md). The workflow in detail is described in [PROJECT-SYSTEM.md](PROJECT-SYSTEM.md).

## Skills

### What a skill is and how it is loaded

A skill is a folder with a file `SKILL.md`: at the top the fields `name` and `description`, below them the instructions. Of every installed skill, Claude initially knows only the name and description. If a task or a trigger word matches the description, Claude loads the full instructions and follows them; that is why the triggers are in the description. In Claude Code a skill can also be invoked explicitly, for example with `/gegencheck`.

| Skill | Triggers on | Result |
| --- | --- | --- |
| `gegencheck` | end of every larger result (facts, code, decision proposal, text for publication), before every PR, on "prüf" or "Gegencheck" | table `# · Aussage · Urteil · Quelle` (claim, verdict, source) with the verdicts ✓ bestätigt (confirmed), ~ teilweise (partly), ✗ nicht belegbar (not supported), Einschätzung (assessment); per claim the quote, why it matters, how to check it yourself; open decisions with a recommendation |
| `sheldon-stand` | "Sheldon zusammenfassen", "Sheldon-Stand", "für Sheldon", end of a session | block `=== SHELDON-STAND ===` with Projekt, Datum, Stand, Erledigt, Nächste Schritte, Offen, Gegencheck, Links (project, date, status, done, next steps, open, Gegencheck, links) |

The skills are deliberately not a plugin: skills from a plugin carry the plugin name as a prefix (`<plugin-name>:gegencheck`), while the rules call them `gegencheck` and `sheldon-stand`.

### Loading in Claude Code

Claude Code reads personal skills from `~/.claude/skills/<name>/SKILL.md`; an entry there may be a link to a folder elsewhere. The simplest way is to link the folders from the repository, so every change in the repository takes effect immediately:

```bash
mkdir -p ~/.claude/skills && ln -s ~/Developer/claude-mods/skills/gegencheck ~/Developer/claude-mods/skills/sheldon-stand ~/.claude/skills/
```

Creates the folder if it is missing, and two symbolic links in it. Existing entries of the same name are skipped by `ln` with "File exists", without overwriting them. Changes nothing in the repository and applies permanently to all projects.

Check: run `/skills`, both skills must appear. Claude Code picks up new skills in the running session; a new session is not needed.

### Loading in claude.ai

Prerequisite: Settings › Capabilities › "Code execution and file creation" switched on. Then build one ZIP per skill folder and upload it. The command, the menu path and the text for preferences and project instructions are in [PROJECT-SYSTEM.md](PROJECT-SYSTEM.md#claudeai). claude.ai does not read the repository: after every change to a skill, upload the ZIP again.

### Adapting

Both skills address me (Emil) by name, and `sheldon-stand` names my projects. Anyone adopting them replaces this in the respective `SKILL.md`. What can be adopted and what belongs only to my setup is described in [SETUP-BRIEFING.md](SETUP-BRIEFING.md).

## Mod tdd-guard

What the mod enforces in detail and how it can be configured per project: [tdd-guard/README.md](tdd-guard/README.md).

### Installation

From the shell, in two steps (add the marketplace, then install):

    claude plugin marketplace add EmilOhligs/claude-mods
    claude plugin install tdd-guard@claude-mods

In the Claude Code prompt the same works with `/plugin marketplace add EmilOhligs/claude-mods` and `/plugin install tdd-guard@claude-mods`; there the second command opens the plugin view, where you choose the scope (this project only or all).

Newer versions can do both in one command, shell from 2.1.292, prompt from 2.1.275 (there with a confirmation before adding):

    claude plugin install tdd-guard --marketplace EmilOhligs/claude-mods
    /plugin install tdd-guard --marketplace EmilOhligs/claude-mods

In the desktop app: **+** next to the prompt → **Add plugins** (or **Plugins** → **Browse plugins**), choose tdd-guard, choose the scope. Add the marketplace by command first, as above.

Check: `claude plugin list` shows `tdd-guard` as enabled. The mod takes effect from the next new session or after `/reload-plugins`.

Updates: auto-update is off by default for this marketplace; switch it on under `/plugin`, tab Marketplaces. By hand: `claude plugin marketplace update claude-mods`, then `claude plugin update tdd-guard@claude-mods`. An update only arrives when the `version` in `tdd-guard/.claude-plugin/plugin.json` changes.

For a private repository, git access to github.com must be set up on the machine (SSH key, or `gh auth login` and `gh auth setup-git`).

## Templates

| File | For | Where it goes |
| --- | --- | --- |
| [claude-md-regel.md](vorlagen/claude-md-regel.md) | Rules: branch instead of `main`, tests before implementation, Gegencheck before every PR, PR via `gh pr create`, offer the Sheldon status | append to `~/.claude/CLAUDE.md` |
| [pull_request_template.md](vorlagen/pull_request_template.md) | PR description with "Was und warum" (what and why), "Gegencheck", "Selbst prüfen" (check it yourself) | `.github/pull_request_template.md` in every code repository |
| [zeilen-praeferenzen-und-projektanweisungen.md](vorlagen/zeilen-praeferenzen-und-projektanweisungen.md) | Text for claude.ai and the mapping of project names | preferences and project instructions in claude.ai |

## Documentation

| File | Purpose | Contents |
| --- | --- | --- |
| [PROJECT-SYSTEM.md](PROJECT-SYSTEM.md) | Set up and use | Workflow, skills in detail, claude.ai, CLAUDE.md rule, PR template, trial run |
| [METHODOLOGY.md](METHODOLOGY.md) | Understand | Every component backed by a source, comparison with ICM/MWP, limitations |
| [SETUP-BRIEFING.md](SETUP-BRIEFING.md) | Adopt | Instructions for Claude to set up the system for another person, with example settings |
| [tdd-guard/README.md](tdd-guard/README.md) | Mod | Rules, detection and settings of tdd-guard |

## Repository layout

```
.claude-plugin/marketplace.json   marketplace with the mod tdd-guard
tdd-guard/                        mod: manifest, hooks, tests, README
skills/gegencheck/SKILL.md        skill gegencheck
skills/sheldon-stand/SKILL.md     skill sheldon-stand
vorlagen/                         CLAUDE.md rule, PR template, text for claude.ai
PROJECT-SYSTEM.md,                documentation
METHODOLOGY.md, SETUP-BRIEFING.md
_archiv/                          earlier mods, no longer installable
```

## Extending

**New mod:**

1. Create a folder `<mod-name>/` with `.claude-plugin/plugin.json` (containing `name` and `version`) and `hooks/`. Without a version bump, later changes do not reach users.
2. Add an entry to `.claude-plugin/marketplace.json`: `{ "name": "<mod-name>", "source": "./<mod-name>" }`.
3. Add it to "Contents" and "Repository layout".

**New skill:**

1. Create a folder `skills/<name>/` with a `SKILL.md`; at the top `name` (otherwise the folder name applies) and `description`. The triggers belong in the description, because Claude uses it to decide when the skill applies.
2. Add it to "Contents", "Skills" and "Repository layout".
3. Link it into `~/.claude/skills/` or upload it to claude.ai.

## Archive

[`_archiv/`](_archiv/) holds earlier mods that are no longer in the marketplace and can no longer be installed: [team](_archiv/team/), [lean-code](_archiv/lean-code/), [token-counter](_archiv/token-counter/) and [skills-collection](_archiv/skills-collection/).
