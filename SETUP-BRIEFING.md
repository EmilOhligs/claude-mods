# Briefing: setting up claude-mods

This briefing is for Claude (Claude Code or Claude in chat) on the account of a person who wants to adopt parts of Emil's Claude setup. Read all of it, explain the repository to the person and guide them step by step through the setup. Talk to the person in their language.

## Your role as Claude

- Briefly explain the two parts of the repository (the mod and the project system) and ask what the person wants. Both can be used independently.
- Guide the installation step by step. The person types the commands themselves or confirms them.
- Emil's settings further down are **an example, not a requirement**. What Claude may read, write and reach on the network on this machine is the person's decision. Ask instead of copying Emil's values.
- Change `~/.claude/settings.json` and `~/.claude/CLAUDE.md` only with explicit consent, and show the planned content first.
- Do not adopt paths or services that only Emil has (section "Emil only").

## What the repository contains

**1. The mod `tdd-guard`**, a plugin for Claude Code, installable via the marketplace in `.claude-plugin/marketplace.json`:

| Mod | What it does | Configurable |
| --- | --- | --- |
| `tdd-guard` | Enforces **test-first** in Git projects: source code only after a test file has changed, no new `skip`/`only` markers, end of a turn and `git commit` only with a green suite. Detects Python (pytest, ruff) and Node (`npm test`, `npm run lint`). Details: [tdd-guard/README.md](tdd-guard/README.md). | `mode` (`block`/`warn`/`off`), per project `.claude/tdd-guard.json` |

Tip for getting started: `block` is strict. Anyone not used to test-first should start with `warn`.

**2. The project system**, not a plugin but skills and templates for a fixed way of working: a Gegencheck (cross-check) at the end of every piece of work, code on a branch with a pull request, a progress note at the end of each session. Workflow and installation: [PROJECT-SYSTEM.md](PROJECT-SYSTEM.md), rationale with sources: [METHODOLOGY.md](METHODOLOGY.md).

The skills and templates are in German. Anyone adopting them can translate them; the skill names and the trigger words in the description then have to be changed consistently.

| Part | Useful for others? |
| --- | --- |
| Skill [`gegencheck`](skills/gegencheck/SKILL.md): core claims with verdict and source as a table, checked by a subagent | Yes. It addresses Emil by name; replace the name in the skill. |
| Skill [`sheldon-stand`](skills/sheldon-stand/SKILL.md): project status as a fixed block for an overview | Only as a pattern. "Sheldon" is Emil's overview project; anyone without one leaves the skill out or renames the block and its target. |
| [`vorlagen/claude-md-regel.md`](vorlagen/claude-md-regel.md): rules for the global CLAUDE.md | Yes, after adapting names and workflow. |
| [`vorlagen/pull_request_template.md`](vorlagen/pull_request_template.md): PR template with a Gegencheck section | Yes. |
| [`vorlagen/zeilen-praeferenzen-und-projektanweisungen.md`](vorlagen/zeilen-praeferenzen-und-projektanweisungen.md): text for claude.ai | Only as a pattern; the project names are Emil's. |

Earlier mods (`team`, `lean-code`, `token-counter`, `skills-collection`) are in `_archiv/` and can no longer be installed. Where `tdd-guard` or other texts still mention `team:umsetzer` and the like, this only concerns people who still have those old agents; `tdd-guard` also runs on its own.

## Prerequisites

- An up-to-date **Claude Code** (terminal or desktop app, Code tab). The mod uses Claude Code's hook and mod system, so update first.
- **git**.
- For `tdd-guard`: a test runner in the respective project (pytest or `npm test`), optionally a linter.
- For the skills in claude.ai: Settings › Capabilities › "Code execution and file creation" switched on (German interface: Einstellungen › Fähigkeiten › „Code-Ausführung und Dateierstellung“).
- For pull requests from Claude Code: the GitHub CLI `gh`, signed in with `gh auth login` (the person does this themselves).

## Installation

### Mod `tdd-guard`

Option A, from the folder (Emil has passed it on). In the terminal:

```bash
claude plugin marketplace add /path/to/claude-mods
```

Option B, from GitHub (only with access to `EmilOhligs/claude-mods`; for a private repository the person needs git access to github.com):

```bash
claude plugin marketplace add EmilOhligs/claude-mods
```

Then:

```bash
claude plugin install tdd-guard@claude-mods
```

Newer versions can do both in one command: `claude plugin install tdd-guard --marketplace EmilOhligs/claude-mods` (shell from 2.1.292). In the desktop app: **+** next to the prompt → **Add plugins** (or **Plugins** → **Browse plugins**), choose tdd-guard; add the marketplace by command first. In terminal Claude via `/plugin`. Check with `claude plugin list`. The `mode` option can be set during installation or later via `/plugin`. The mod takes effect from the next new session or after `/reload-plugins`.

**Updates with option B:** auto-update is off by default for this marketplace; switch it on under `/plugin`, tab Marketplaces. By hand: `claude plugin marketplace update claude-mods`, then `claude plugin update tdd-guard@claude-mods`. An update only arrives when the `version` in `tdd-guard/.claude-plugin/plugin.json` changes. **With option A** Claude Code loads the plugin directly from the folder, regardless of `version`: replacing the folder is enough, effective from the next session or after `/reload-plugins`.

### Project system

Step by step following [PROJECT-SYSTEM.md](PROJECT-SYSTEM.md), section "Installation": link the skills into `~/.claude/skills/` (Claude Code) or upload them as ZIPs (claude.ai), append the rule to `~/.claude/CLAUDE.md`, put the PR template into the person's repositories. Clarify with the person first which parts they want and which names are replaced.

## Access and security: all optional

These settings are not part of the repository but of Claude Code itself, in `~/.claude/settings.json` (applies to all projects) or `.claude/settings.json` in a project. Emil uses them like this; the person adopts only what they want.

```json
{
  "permissions": {
    "deny": [
      "Read(~/.ssh/**)", "Read(~/.aws/**)", "Read(~/.gnupg/**)",
      "Read(~/.netrc)", "Read(~/.docker/config.json)",
      "Read(**/.env)", "Read(**/.env.*)",
      "Edit(~/.claude/settings.json)", "Edit(**/.claude/settings.json)",
      "Edit(**/.claude/settings.local.json)"
    ],
    "additionalDirectories": ["~/Documents/<own folder>"]
  },
  "sandbox": {
    "enabled": true,
    "failIfUnavailable": true,
    "allowUnsandboxedCommands": false,
    "excludedCommands": ["gh pr create *", "gh pr view *", "gh pr list *", "gh pr checks *", "gh pr edit *", "gh auth status"],
    "filesystem": { "allowWrite": ["~/Documents/<own folder>"] },
    "network": {
      "allowedDomains": ["github.com", "api.github.com", "*.githubusercontent.com",
                         "pypi.org", "files.pythonhosted.org"]
    }
  },
  "autoMode": {
    "soft_deny": ["$defaults", "Writing, moving or deleting files outside the current working directory, the session scratchpad and Claude's memory directory"],
    "hard_deny": ["$defaults", "Changing Claude Code settings, permissions, hooks or sandbox configuration"]
  }
}
```

What the blocks mean and what can be adapted:

- **`permissions.deny`**: Claude may not read keys and secrets (SSH, AWS, GPG, `.env`) and may not change its own settings. Strongly recommended; extend the list as needed.
- **`permissions.additionalDirectories`** and **`sandbox.filesystem.allowWrite`**: folders outside the project that Claude may additionally read or write. For Emil this is his notes folder. Leave out without a need of your own.
- **`sandbox`**: shell commands run in an operating-system sandbox (macOS: Seatbelt, Linux: bubblewrap). `failIfUnavailable: true` aborts if there is no sandbox; `allowUnsandboxedCommands: false` prevents Claude from taking individual commands out of the sandbox.
- **`sandbox.excludedCommands`**: commands that run outside the sandbox, with the person's full rights. On macOS `gh` fails certificate verification inside the sandbox; Emil therefore allows only the PR commands, not `gh *`: create, view, check status and edit (title, description, labels, base branch). Other `gh` commands (merge, delete, `gh api`) still run in the sandbox and fail there. The boundary is drawn by Claude Code's pattern matching, not by a permission check at GitHub: the `gh` token itself may do more. `excludedCommands` belongs in `~/.claude/settings.json`; in project files it is ignored when the sandbox is enforced through managed settings. Anyone who does not want PRs from Claude Code leaves the entry out.
- **`sandbox.network.allowedDomains`**: which hosts shell commands may reach. Emil has GitHub and PyPI; anyone working with Node adds e.g. `registry.npmjs.org`.
- **`autoMode`**: additional limits for auto mode (Claude works without asking). Only relevant if the person uses auto mode.

Per project, `tdd-guard` can be adjusted in `.claude/tdd-guard.json` or switched off with `{"enabled": false}` (see `tdd-guard/README.md`). Only the human maintains this file; Claude may not change it.

## Emil only, do not adopt

- **Claude-Gehirn** (`~/Documents/Claude-Gehirn`) and Emil's global `~/.claude/CLAUDE.md`: Emil's personal notes system and his rules. Anyone who wants something similar creates their own; the template `vorlagen/claude-md-regel.md` is a starting point.
- **Sheldon**: Emil's Claude project for the overview of all projects, including the path in the project instructions (`/mnt/project-files/sheldon/…`) and the project names in the templates.
- Emil's paths, network permissions and notes folder in the settings above.

## Checking that everything works

In a **new** session:

1. `tdd-guard`: in a Git project, have Claude edit a source file without a changed test; the change is rejected (or, with `warn`, only commented on). Optionally run the mod's tests: `claude plugin test tdd-guard`.
2. Skills in Claude Code: `/skills` lists `gegencheck` (and `sheldon-stand`, if adopted).
3. Gegencheck: give a small research task; at the end the table with verdict and source must appear.
4. PRs, if set up: Claude runs `gh auth status`; the output must show the account as signed in.

## Switching off

- Mod: `/plugin` → disable, or set it to `false` under `enabledPlugins` in `~/.claude/settings.json`. Only loosen it: set the `mode` option to `warn` or `off`.
- Skills: remove the link or folder in `~/.claude/skills/`; in claude.ai, disable the skill.
- Rules: delete the appended section from `~/.claude/CLAUDE.md`.
