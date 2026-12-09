# claude-mods

Mein (Emil Ohligs) Setup für die Arbeit mit Claude: ein Mod für Claude Code, zwei Skills, Vorlagen und die Doku dazu. Skills, Vorlagen und Regeln bilden zusammen das **Projektsystem**: Jedes größere Ergebnis wird gegen seine Quellen geprüft, Code kommt nur über Branch und Pull Request ins Repo, und am Ende jeder Sitzung entsteht ein kurzer Projektstand.

Alles ist einzeln nutzbar. Wer das Setup ganz übernehmen will, gibt Claude das [SETUP-BRIEFING.md](SETUP-BRIEFING.md); es führt Schritt für Schritt durch die Einrichtung.

## Inhalt

| Teil | Art | Was es tut | Wirkt in |
| --- | --- | --- | --- |
| [tdd-guard](tdd-guard/) | Mod | Erzwingt Test-first in Git-Projekten: Quellcode erst, wenn eine Testdatei geändert oder neu ist; keine neuen `skip`/`only`-Marker; Ende einer Antwort und `git commit` nur mit grüner Testsuite | Claude Code |
| [gegencheck](skills/gegencheck/SKILL.md) | Skill | Prüft die Kernaussagen eines Ergebnisses gegen ihre Quellen und zeigt sie als Tabelle mit Urteil und Quelle | Claude Code, claude.ai |
| [sheldon-stand](skills/sheldon-stand/SKILL.md) | Skill | Fasst am Sitzungsende den Projektstand als festen Textblock für die Projektübersicht zusammen | Claude Code, claude.ai |
| [vorlagen/](vorlagen/) | Vorlagen | Regeln für die CLAUDE.md, PR-Vorlage mit Abschnitt Gegencheck, Zeilen für claude.ai | zum Kopieren |

„Mod“ heißt hier ein Plugin für Claude Code, installiert über den Marketplace dieses Repos.

## Schnellstart

- **Nur den Gegencheck:** Repo klonen, den Skill nach `~/.claude/skills/` verlinken ([Laden in Claude Code](#laden-in-claude-code)) oder in claude.ai hochladen ([Laden in claude.ai](#laden-in-claudeai)).
- **Nur Test-first:** Mod installieren ([Installation](#installation)).
- **Alles:** Claude das [SETUP-BRIEFING.md](SETUP-BRIEFING.md) geben.

## Voraussetzungen

- Aktuelles **Claude Code** (Terminal oder Desktop-App) und **git**.
- Für tdd-guard: im Projekt ein Testrunner (pytest oder `npm test`), optional ein Linter.
- Für die Skills in claude.ai: „Code-Ausführung und Dateierstellung“ in den Einstellungen.
- Für Pull Requests aus Claude Code nach der Vorlage: das GitHub-CLI `gh`, angemeldet mit `gh auth login`.

Das Repo selbst, zum Beispiel nach `~/Developer/claude-mods` (die Befehle unten gehen von diesem Pfad aus; sonst anpassen):

```bash
git clone https://github.com/EmilOhligs/claude-mods.git ~/Developer/claude-mods
```

## Wie die Teile zusammenspielen

1. Claude arbeitet im jeweiligen Projekt: in einem Claude-Projekt auf claude.ai oder in einem Repo mit Claude Code.
2. Bei Code schreibt Claude zuerst nur Tests, je Test ein Satz Erklärung. Erst nach meiner Freigabe (Okay im Chat oder Merge eines Test-PRs) folgt die Umsetzung. `tdd-guard` lässt Quellcode erst zu, wenn eine Testdatei geändert ist, und Commits nur mit grüner Suite.
3. Am Ende jedes größeren Ergebnisses steht der **Gegencheck**: jede Kernaussage mit Urteil und Quelle. In Claude Code prüft ein Subagent, der die Herleitung nicht kennt; in claude.ai ein zweiter Durchgang, markiert „ohne Prüfer“.
4. Code geht über einen Branch in einen Pull Request, der Gegencheck steht in der Beschreibung. Den PR legt Claude mit `gh pr create` an; gemergt wird von Hand.
5. Am Sitzungsende gibt der Skill **sheldon-stand** den Projektstand als Block aus, für die Übersicht über alle Projekte (bei mir das Claude-Projekt „Sheldon“).

Warum es genau diese Bauteile sind, mit Quellen und Grenzen: [METHODIK.md](METHODIK.md). Den Ablauf im Detail beschreibt [PROJEKTSYSTEM.md](PROJEKTSYSTEM.md).

## Skills

### Was ein Skill ist und wie er geladen wird

Ein Skill ist ein Ordner mit einer Datei `SKILL.md`: oben die Felder `name` und `description`, darunter die Anleitung. Claude kennt von jedem installierten Skill zunächst nur Name und Beschreibung. Passt eine Aufgabe oder ein Auslösewort zur Beschreibung, lädt Claude die ganze Anleitung und folgt ihr; deshalb stehen die Auslöser in der Beschreibung. In Claude Code lässt sich ein Skill außerdem ausdrücklich aufrufen, etwa mit `/gegencheck`.

| Skill | Greift bei | Ergebnis |
| --- | --- | --- |
| `gegencheck` | Ende jedes größeren Ergebnisses (Fakten, Code, Entscheidungsvorlage, Text zum Veröffentlichen), vor jedem PR, auf „prüf“ oder „Gegencheck“ | Tabelle `# · Aussage · Urteil · Quelle` mit den Urteilen ✓ bestätigt, ~ teilweise, ✗ nicht belegbar, Einschätzung; je Aussage Zitat, „Warum wichtig“, „Selbst prüfen“; offene Entscheidungen mit Empfehlung |
| `sheldon-stand` | „Sheldon zusammenfassen“, „Sheldon-Stand“, „für Sheldon“, Sitzungsende | Block `=== SHELDON-STAND ===` mit Projekt, Datum, Stand, Erledigt, Nächste Schritte, Offen, Gegencheck, Links |

Die Skills sind bewusst kein Plugin: Skills aus einem Plugin tragen den Plugin-Namen als Präfix (`<plugin-name>:gegencheck`), die Regeln rufen sie aber als `gegencheck` und `sheldon-stand` auf.

### Laden in Claude Code

Claude Code liest persönliche Skills aus `~/.claude/skills/<name>/SKILL.md`; ein Eintrag dort darf ein Link auf einen Ordner anderswo sein. Am einfachsten verlinkt man die Ordner aus dem Repo, dann wirkt jede Änderung im Repo sofort:

```bash
mkdir -p ~/.claude/skills && ln -s ~/Developer/claude-mods/skills/gegencheck ~/Developer/claude-mods/skills/sheldon-stand ~/.claude/skills/
```

Legt den Ordner an, falls er fehlt, und zwei symbolische Links darin. Vorhandene Einträge gleichen Namens überspringt `ln` mit „File exists“, ohne sie zu überschreiben. Ändert nichts im Repo und gilt dauerhaft für alle Projekte.

Prüfen: `/skills` aufrufen, beide Skills müssen erscheinen. Claude Code übernimmt neue Skills in der laufenden Sitzung; eine neue Sitzung ist nicht nötig.

### Laden in claude.ai

Voraussetzung: Einstellungen › Fähigkeiten › „Code-Ausführung und Dateierstellung“ an. Dann je Skill-Ordner ein ZIP bauen und hochladen. Befehl, Menüweg und die Zeilen für Präferenzen und Projektanweisungen stehen in [PROJEKTSYSTEM.md](PROJEKTSYSTEM.md#claudeai). claude.ai liest das Repo nicht: Nach jeder Änderung am Skill das ZIP neu hochladen.

### Anpassen

Beide Skills sprechen mich (Emil) mit Namen an, und `sheldon-stand` nennt meine Projektnamen. Wer sie übernimmt, ersetzt das in der jeweiligen `SKILL.md`. Was sich übernehmen lässt und was nur zu meinem Setup gehört, steht in [SETUP-BRIEFING.md](SETUP-BRIEFING.md).

## Mod tdd-guard

Was der Mod im Einzelnen erzwingt und wie er sich pro Projekt einstellen lässt: [tdd-guard/README.md](tdd-guard/README.md).

### Installation

Aus der Shell, in zwei Schritten (Marketplace eintragen, dann installieren):

    claude plugin marketplace add EmilOhligs/claude-mods
    claude plugin install tdd-guard@claude-mods

Im Prompt von Claude Code geht dasselbe mit `/plugin marketplace add EmilOhligs/claude-mods` und `/plugin install tdd-guard@claude-mods`; dort öffnet der zweite Befehl die Plugin-Ansicht, in der man den Scope wählt (nur dieses Projekt oder alle).

Neuere Versionen können beides in einem Befehl, Shell ab 2.1.292, Prompt ab 2.1.275 (dort mit Rückfrage vor dem Eintragen):

    claude plugin install tdd-guard --marketplace EmilOhligs/claude-mods
    /plugin install tdd-guard --marketplace EmilOhligs/claude-mods

In der Desktop-App: **+** neben dem Prompt → **Add plugins** (oder **Plugins** → **Browse plugins**), tdd-guard wählen, Scope wählen. Den Marketplace vorher wie oben per Befehl eintragen.

Prüfen: `claude plugin list` zeigt `tdd-guard` als aktiviert. Der Mod wirkt ab der nächsten neuen Sitzung oder nach `/reload-plugins`.

Updates: Auto-Update ist für diesen Marketplace standardmäßig aus; einschalten unter `/plugin`, Tab Marketplaces. Von Hand: `claude plugin marketplace update claude-mods`, dann `claude plugin update tdd-guard@claude-mods`. Ein Update kommt nur an, wenn sich die `version` in `tdd-guard/.claude-plugin/plugin.json` ändert.

Bei einem privaten Repo muss auf dem Rechner ein git-Zugang für github.com eingerichtet sein (SSH-Key oder `gh auth login` und `gh auth setup-git`).

## Vorlagen

| Datei | Wofür | Wohin |
| --- | --- | --- |
| [claude-md-regel.md](vorlagen/claude-md-regel.md) | Regeln: Branch statt `main`, Tests vor Umsetzung, Gegencheck vor jedem PR, PR per `gh pr create`, Sheldon-Stand anbieten | an `~/.claude/CLAUDE.md` anhängen |
| [pull_request_template.md](vorlagen/pull_request_template.md) | PR-Beschreibung mit „Was und warum“, „Gegencheck“, „Selbst prüfen“ | `.github/pull_request_template.md` in jedem Code-Repo |
| [zeilen-praeferenzen-und-projektanweisungen.md](vorlagen/zeilen-praeferenzen-und-projektanweisungen.md) | Zeilen für claude.ai und die Zuordnung der Projektnamen | Präferenzen und Projektanweisungen in claude.ai |

## Dokumentation

| Datei | Wozu | Inhalt |
| --- | --- | --- |
| [PROJEKTSYSTEM.md](PROJEKTSYSTEM.md) | Einrichten und anwenden | Ablauf, Skills im Detail, claude.ai, CLAUDE.md-Regel, PR-Vorlage, Probelauf |
| [METHODIK.md](METHODIK.md) | Verstehen | Jedes Bauteil mit Quelle belegt, Abgrenzung zu ICM/MWP, Grenzen |
| [SETUP-BRIEFING.md](SETUP-BRIEFING.md) | Übernehmen | Anleitung für Claude, das Setup bei einer anderen Person einzurichten, mit Beispiel-Einstellungen |
| [tdd-guard/README.md](tdd-guard/README.md) | Mod | Regeln, Erkennung, Einstellungen von tdd-guard |

## Aufbau des Repos

```
.claude-plugin/marketplace.json   Marketplace mit dem Mod tdd-guard
tdd-guard/                        Mod: Manifest, Hooks, Tests, README
skills/gegencheck/SKILL.md        Skill gegencheck
skills/sheldon-stand/SKILL.md     Skill sheldon-stand
vorlagen/                         CLAUDE.md-Regel, PR-Vorlage, Zeilen für claude.ai
PROJEKTSYSTEM.md, METHODIK.md,    Doku
SETUP-BRIEFING.md
_archiv/                          frühere Mods, nicht mehr installierbar
```

## Erweitern

**Neuer Mod:**

1. Ordner `<mod-name>/` mit `.claude-plugin/plugin.json` (darin `name` und `version`) und `hooks/` anlegen. Ohne Versionssprung kommen spätere Änderungen bei Nutzern nicht an.
2. Eintrag in `.claude-plugin/marketplace.json` ergänzen: `{ "name": "<mod-name>", "source": "./<mod-name>" }`.
3. In „Inhalt“ und „Aufbau des Repos“ eintragen.

**Neuer Skill:**

1. Ordner `skills/<name>/` mit `SKILL.md` anlegen; oben `name` (sonst gilt der Ordnername) und `description`. In die Beschreibung gehören die Auslöser, denn nach ihr entscheidet Claude, wann der Skill greift.
2. In „Inhalt“, „Skills“ und „Aufbau des Repos“ eintragen.
3. Nach `~/.claude/skills/` verlinken bzw. in claude.ai hochladen.

## Archiv

In [`_archiv/`](_archiv/) liegen frühere Mods, die nicht mehr im Marketplace stehen und sich nicht mehr installieren lassen: [team](_archiv/team/), [lean-code](_archiv/lean-code/), [token-counter](_archiv/token-counter/) und [skills-collection](_archiv/skills-collection/).
