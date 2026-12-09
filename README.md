# claude-mods

Meine Mods für Claude Code, gebündelt als Marketplace. Jeder Eintrag ist ein eigenes Plugin und kann einzeln installiert werden.

## Mods

| Mod | Was er macht |
| --- | --- |
| [tdd-guard](tdd-guard/) | Erzwingt Test-first in jedem Git-Projekt: Code erst nach rotem Test, der Umsetzer ändert keine Tests, Zug und Commit nur mit grüner Suite |

## Installation

Im Terminal-Prompt von Claude Code:

    /plugin install tdd-guard --marketplace EmilOhligs/claude-mods

Aus der Shell:

    claude plugin install tdd-guard --marketplace EmilOhligs/claude-mods

In der Desktop-App: **+** neben dem Prompt, dann Plugins, Add marketplace mit `EmilOhligs/claude-mods`, dann Add plugin.

Bei einem privaten Repo muss auf dem Rechner ein git-Zugang für github.com eingerichtet sein (SSH-Key oder `gh auth login` und `gh auth setup-git`).

## Neuen Mod hinzufügen

1. Ordner `<mod-name>/` mit `.claude-plugin/plugin.json` und `hooks/` anlegen.
2. Eintrag in `.claude-plugin/marketplace.json` ergänzen: `{ "name": "<mod-name>", "source": "./<mod-name>" }`.
3. In der Tabelle oben eintragen.

## Projektsystem (Skills und Vorlagen)

Neben den Mods liegen hier die Teile für Emils Arbeitsweise mit Claude: die Skills [gegencheck](skills/gegencheck/) und [sheldon-stand](skills/sheldon-stand/) sowie Vorlagen in [`vorlagen/`](vorlagen/) für die CLAUDE.md, die PR-Beschreibung und claude.ai. Sie sind kein Plugin, sondern werden nach `~/.claude/skills/` verlinkt bzw. in claude.ai hochgeladen. Ablauf und Installation: [PROJEKTSYSTEM.md](PROJEKTSYSTEM.md). Worauf die Bauteile beruhen, mit Quellen und Grenzen: [METHODIK.md](METHODIK.md).

## Archiv

In [`_archiv/`](_archiv/) liegen frühere Mods, die nicht mehr im Marketplace stehen und sich nicht mehr installieren lassen: [team](_archiv/team/), [lean-code](_archiv/lean-code/), [token-counter](_archiv/token-counter/) und [skills-collection](_archiv/skills-collection/).
