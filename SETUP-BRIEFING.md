# Briefing: claude-mods einrichten

Dieses Briefing ist für Claude (Claude Code oder Claude im Chat) auf dem Account einer Person, die Teile von Emils Claude-Setup übernehmen möchte. Lies es ganz, erkläre der Person das Repo und führe sie Schritt für Schritt durch die Einrichtung.

## Deine Rolle als Claude

- Erkläre kurz die zwei Teile des Repos (Mod und Projektsystem) und frag, was die Person haben möchte. Beides ist unabhängig voneinander nutzbar.
- Führe die Installation Schritt für Schritt durch. Die Person tippt die Befehle selbst oder bestätigt sie.
- Emils Einstellungen weiter unten sind **ein Beispiel, keine Vorgabe**. Was Claude auf dem Rechner lesen, schreiben und im Netz erreichen darf, entscheidet die Person. Frag nach, statt Emils Werte zu kopieren.
- Ändere `~/.claude/settings.json` und `~/.claude/CLAUDE.md` nur nach ausdrücklicher Zustimmung und zeig vorher den geplanten Inhalt.
- Übernimm keine Pfade oder Dienste, die nur Emil hat (Abschnitt „Nur bei Emil“).

## Was das Repo enthält

**1. Der Mod `tdd-guard`**, ein Plugin für Claude Code, installierbar über den Marketplace in `.claude-plugin/marketplace.json`:

| Mod | Was er macht | Einstellbar |
| --- | --- | --- |
| `tdd-guard` | Erzwingt **Test-first** in Git-Projekten: Quellcode erst nach geändertem Test, keine neuen `skip`/`only`-Marker, Zugende und `git commit` nur mit grüner Suite. Erkennt Python (pytest, ruff) und Node (`npm test`, `npm run lint`). Details: [tdd-guard/README.md](tdd-guard/README.md). | `mode` (`block`/`warn`/`off`), pro Projekt `.claude/tdd-guard.json` |

Tipp für den Einstieg: `block` ist streng. Wer Test-first nicht gewohnt ist, startet mit `warn`.

**2. Das Projektsystem**, kein Plugin, sondern Skills und Vorlagen für eine feste Arbeitsweise: Gegencheck am Ende jeder Arbeit, Code auf Branch mit Pull Request, Fortschrittsnotiz am Sitzungsende. Ablauf und Installation: [PROJEKTSYSTEM.md](PROJEKTSYSTEM.md), Begründung mit Quellen: [METHODIK.md](METHODIK.md).

| Teil | Für andere brauchbar? |
| --- | --- |
| Skill [`gegencheck`](skills/gegencheck/SKILL.md): Kernaussagen mit Urteil und Quelle als Tabelle, geprüft von einem Subagenten | Ja. Er spricht Emil mit Namen an; den Namen im Skill ersetzen. |
| Skill [`sheldon-stand`](skills/sheldon-stand/SKILL.md): Projektstand als fester Block für eine Übersicht | Nur als Muster. „Sheldon“ ist Emils Übersichtsprojekt; wer keines hat, lässt den Skill weg oder benennt Block und Ziel um. |
| [`vorlagen/claude-md-regel.md`](vorlagen/claude-md-regel.md): Regeln für die globale CLAUDE.md | Ja, nach Anpassung von Namen und Ablauf. |
| [`vorlagen/pull_request_template.md`](vorlagen/pull_request_template.md): PR-Vorlage mit Abschnitt Gegencheck | Ja. |
| [`vorlagen/zeilen-praeferenzen-und-projektanweisungen.md`](vorlagen/zeilen-praeferenzen-und-projektanweisungen.md): Zeilen für claude.ai | Nur als Muster; Projektnamen sind Emils. |

Frühere Mods (`team`, `lean-code`, `token-counter`, `skills-collection`) liegen in `_archiv/` und lassen sich nicht mehr installieren. Erwähnen `tdd-guard` oder andere Texte noch `team:umsetzer` und Ähnliches, betrifft das nur, wer diese alten Agenten noch hat; `tdd-guard` läuft auch allein.

## Voraussetzungen

- Aktuelles **Claude Code** (Terminal oder Desktop-App, Code-Tab). Der Mod nutzt das Hook- und Mod-System von Claude Code, also vorher aktualisieren.
- **git**.
- Für `tdd-guard`: im jeweiligen Projekt ein Testrunner (pytest bzw. `npm test`), optional ein Linter.
- Für die Skills in claude.ai: Einstellungen › Fähigkeiten › „Code-Ausführung und Dateierstellung“ an (englisch: Settings › Capabilities › „Code execution and file creation“).
- Für Pull Requests aus Claude Code: das GitHub-CLI `gh`, angemeldet mit `gh auth login` (macht die Person selbst).

## Installation

### Mod `tdd-guard`

Variante A, aus dem Ordner (Emil hat ihn weitergegeben). Im Terminal:

```bash
claude plugin marketplace add /pfad/zu/claude-mods
```

Variante B, von GitHub (nur mit Zugriff auf `EmilOhligs/claude-mods`; bei einem privaten Repo braucht die Person einen git-Zugang zu github.com):

```bash
claude plugin marketplace add EmilOhligs/claude-mods
```

Danach:

```bash
claude plugin install tdd-guard@claude-mods
```

Neuere Versionen können beides in einem Befehl: `claude plugin install tdd-guard --marketplace EmilOhligs/claude-mods` (Shell ab 2.1.292). In der Desktop-App: **+** neben dem Prompt → **Add plugins** (oder **Plugins** → **Browse plugins**), tdd-guard wählen; den Marketplace vorher per Befehl eintragen. Im Terminal-Claude über `/plugin`. Prüfen mit `claude plugin list`. Die Option `mode` lässt sich bei der Installation oder später über `/plugin` einstellen. Der Mod wirkt ab der nächsten neuen Sitzung oder nach `/reload-plugins`.

**Updates bei Variante B:** Auto-Update ist für diesen Marketplace standardmäßig aus; einschalten unter `/plugin`, Tab Marketplaces. Von Hand: `claude plugin marketplace update claude-mods`, dann `claude plugin update tdd-guard@claude-mods`. Ein Update kommt nur an, wenn sich die `version` in `tdd-guard/.claude-plugin/plugin.json` ändert. **Bei Variante A** lädt Claude Code das Plugin direkt aus dem Ordner, unabhängig von `version`: Ordner ersetzen genügt, wirksam ab der nächsten Sitzung oder nach `/reload-plugins`.

### Projektsystem

Schritt für Schritt nach [PROJEKTSYSTEM.md](PROJEKTSYSTEM.md), Abschnitt „Installation“: Skills nach `~/.claude/skills/` verlinken (Claude Code) bzw. als ZIP hochladen (claude.ai), Regel an `~/.claude/CLAUDE.md` anhängen, PR-Vorlage in die eigenen Repos legen. Vorher mit der Person klären, welche Teile sie will und welche Namen ersetzt werden.

## Zugriffe und Sicherheit: alles optional

Diese Einstellungen gehören nicht zum Repo, sondern zu Claude Code selbst, in `~/.claude/settings.json` (gilt für alle Projekte) oder `.claude/settings.json` in einem Projekt. Emil nutzt sie so; die Person übernimmt davon nur, was sie will.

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
    "additionalDirectories": ["~/Documents/<eigener Ordner>"]
  },
  "sandbox": {
    "enabled": true,
    "failIfUnavailable": true,
    "allowUnsandboxedCommands": false,
    "excludedCommands": ["gh pr create *", "gh pr view *", "gh pr list *", "gh pr checks *", "gh pr edit *", "gh auth status"],
    "filesystem": { "allowWrite": ["~/Documents/<eigener Ordner>"] },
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

Was die Blöcke bedeuten und was man anpassen kann:

- **`permissions.deny`**: Claude darf Schlüssel und Geheimnisse (SSH, AWS, GPG, `.env`) nicht lesen und die eigenen Einstellungen nicht ändern. Sehr empfehlenswert, Liste nach Bedarf erweitern.
- **`permissions.additionalDirectories`** und **`sandbox.filesystem.allowWrite`**: Ordner außerhalb des Projekts, die Claude zusätzlich lesen bzw. beschreiben darf. Bei Emil ist das sein Notizordner. Ohne eigenen Bedarf weglassen.
- **`sandbox`**: Shell-Befehle laufen in einer Sandbox des Betriebssystems (macOS: Seatbelt, Linux: bubblewrap). `failIfUnavailable: true` bricht ab, wenn es keine Sandbox gibt; `allowUnsandboxedCommands: false` verbietet, dass Claude einzelne Befehle aus der Sandbox nimmt.
- **`sandbox.excludedCommands`**: Befehle, die außerhalb der Sandbox laufen, mit den vollen Rechten der Person. `gh` scheitert in der Sandbox auf macOS an der Zertifikatsprüfung; Emil gibt deshalb nur die PR-Befehle frei, nicht `gh *`: anlegen, lesen, Checks ansehen und bearbeiten (Titel, Beschreibung, Labels, Ziel-Branch). Andere `gh`-Befehle (mergen, löschen, `gh api`) laufen damit weiter in der Sandbox und scheitern dort. Die Grenze zieht der Musterabgleich von Claude Code, keine Rechteprüfung bei GitHub: Das Token von `gh` selbst darf mehr. `excludedCommands` gehört in `~/.claude/settings.json`; in Projektdateien wird es ignoriert, wenn die Sandbox über Managed Settings erzwungen ist. Wer keine PRs aus Claude Code will, lässt den Eintrag weg.
- **`sandbox.network.allowedDomains`**: Welche Hosts Shell-Befehle erreichen dürfen. Emil hat GitHub und PyPI; wer mit Node arbeitet, ergänzt z. B. `registry.npmjs.org`.
- **`autoMode`**: Zusätzliche Grenzen für den Auto-Modus (Claude arbeitet ohne Nachfrage). Nur relevant, wenn die Person den Auto-Modus nutzt.

Pro Projekt lässt sich `tdd-guard` in `.claude/tdd-guard.json` anpassen oder mit `{"enabled": false}` abschalten (siehe `tdd-guard/README.md`). Diese Datei pflegt nur der Mensch; Claude darf sie nicht ändern.

## Nur bei Emil, nicht übernehmen

- **Claude-Gehirn** (`~/Documents/Claude-Gehirn`) und Emils globale `~/.claude/CLAUDE.md`: Emils persönliches Notizsystem und seine Regeln. Wer so etwas will, legt eigene an; die Vorlage `vorlagen/claude-md-regel.md` ist ein Ausgangspunkt.
- **Sheldon**: Emils Claude-Projekt für die Übersicht über alle Projekte, samt Pfad in der Projektanweisung (`/mnt/project-files/sheldon/…`) und Projektnamen in den Vorlagen.
- Emils Pfade, Netzwerk-Freigaben und Notizordner in den Einstellungen oben.

## Prüfen, ob alles läuft

In einer **neuen** Sitzung:

1. `tdd-guard`: In einem Git-Projekt eine Quelldatei ohne geänderten Test bearbeiten lassen; die Änderung wird abgelehnt (bzw. bei `warn` nur kommentiert). Optional die Tests des Mods: `claude plugin test tdd-guard`.
2. Skills in Claude Code: `/skills` listet `gegencheck` (und `sheldon-stand`, falls übernommen).
3. Gegencheck: eine kleine Rechercheaufgabe stellen; am Ende muss die Tabelle mit Urteil und Quelle stehen.
4. PRs, falls eingerichtet: Claude führt `gh auth status` aus; die Ausgabe muss das Konto als angemeldet zeigen.

## Abschalten

- Mod: `/plugin` → deaktivieren, oder in `~/.claude/settings.json` unter `enabledPlugins` auf `false` setzen. Nur lockern: Option `mode` auf `warn` oder `off`.
- Skills: den Link bzw. Ordner in `~/.claude/skills/` entfernen; in claude.ai den Skill deaktivieren.
- Regeln: den angehängten Abschnitt aus `~/.claude/CLAUDE.md` löschen.
