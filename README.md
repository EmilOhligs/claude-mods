# claude-mods

Meine Mods für Claude Code, gebündelt als Marketplace. Jeder Eintrag ist ein eigenes Plugin und kann einzeln installiert werden.

## Mods

| Mod | Was er macht |
| --- | --- |
| [tdd-guard](tdd-guard/) | Erzwingt Test-first in jedem Git-Projekt: Code erst nach rotem Test, keine neuen skip-Marker, Zug und Commit nur mit grüner Suite |

## Installation

Aus der Shell, in zwei Schritten (Marketplace eintragen, dann installieren):

    claude plugin marketplace add EmilOhligs/claude-mods
    claude plugin install tdd-guard@claude-mods

Im Prompt von Claude Code geht dasselbe mit `/plugin marketplace add EmilOhligs/claude-mods` und `/plugin install tdd-guard@claude-mods`; dort öffnet der zweite Befehl die Plugin-Ansicht, in der man den Scope wählt.

Neuere Versionen können beides in einem Befehl, Shell ab 2.1.292, Prompt ab 2.1.275 (dort mit Rückfrage vor dem Eintragen):

    claude plugin install tdd-guard --marketplace EmilOhligs/claude-mods
    /plugin install tdd-guard --marketplace EmilOhligs/claude-mods

In der Desktop-App: **+** neben dem Prompt → **Add plugins** (oder **Plugins** → **Browse plugins**), tdd-guard wählen, Scope wählen. Den Marketplace vorher wie oben per Befehl eintragen.

Prüfen: `claude plugin list` zeigt `tdd-guard` als aktiviert. Der Mod wirkt ab der nächsten neuen Sitzung oder nach `/reload-plugins`.

Updates: Auto-Update ist für diesen Marketplace standardmäßig aus; einschalten unter `/plugin`, Tab Marketplaces. Von Hand: `claude plugin marketplace update claude-mods`, dann `claude plugin update tdd-guard@claude-mods`. Ein Update kommt nur an, wenn sich die `version` in `tdd-guard/.claude-plugin/plugin.json` ändert.

Bei einem privaten Repo muss auf dem Rechner ein git-Zugang für github.com eingerichtet sein (SSH-Key oder `gh auth login` und `gh auth setup-git`).

## Neuen Mod hinzufügen

1. Ordner `<mod-name>/` mit `.claude-plugin/plugin.json` und `hooks/` anlegen.
2. Eintrag in `.claude-plugin/marketplace.json` ergänzen: `{ "name": "<mod-name>", "source": "./<mod-name>" }`.
3. In der Tabelle oben eintragen.

## Projektsystem (Skills und Vorlagen)

Neben den Mods liegen hier die Teile für Emils Arbeitsweise mit Claude: die Skills [gegencheck](skills/gegencheck/) und [sheldon-stand](skills/sheldon-stand/) sowie Vorlagen in [`vorlagen/`](vorlagen/) für die CLAUDE.md, die PR-Beschreibung und claude.ai. Sie sind kein Plugin, sondern werden nach `~/.claude/skills/` verlinkt bzw. in claude.ai hochgeladen. Ablauf und Installation: [PROJEKTSYSTEM.md](PROJEKTSYSTEM.md). Worauf die Bauteile beruhen, mit Quellen und Grenzen: [METHODIK.md](METHODIK.md).

## Archiv

In [`_archiv/`](_archiv/) liegen frühere Mods, die nicht mehr im Marketplace stehen und sich nicht mehr installieren lassen: [team](_archiv/team/), [lean-code](_archiv/lean-code/), [token-counter](_archiv/token-counter/) und [skills-collection](_archiv/skills-collection/).
