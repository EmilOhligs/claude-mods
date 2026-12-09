# Projektsystem: Gegencheck, Pull Requests, Sheldon-Stand

Stand: 2026-12-09. Wie Emil mit Claude in Projekten arbeitet, und wie die Teile dafür eingerichtet werden. Begründung und Quellen: [METHODIK.md](METHODIK.md).

## Ablauf

1. **Arbeiten im Projekt.** Claude arbeitet direkt im jeweiligen Claude-Projekt (claude.ai) oder Repo (Claude Code), nicht mehr über Sheldon.
2. **Code:** Claude arbeitet auf einem Branch, nie direkt auf `main`. Zuerst die Tests (je Test ein Satz Erklärung), Emil gibt sie frei, dann die Umsetzung. Laut [CLAUDE.md-Regel](vorlagen/claude-md-regel.md) sind das zwei Pull Requests: erst nur die Tests (Freigabe durch Emils Okay im Chat oder Merge), dann die Umsetzung.
3. **Gegencheck:** Am Ende jedes größeren Ergebnisses steht die Gegencheck-Tabelle im Chat; bei Code zusätzlich in der PR-Beschreibung unter `## Gegencheck`.
4. **Review und Merge:** Emil liest den PR samt Gegencheck und merged selbst. Es gibt keine technische Merge-Sperre; die Vorlage sagt nur „ohne Gegencheck nicht mergen“.
5. **Sheldon-Stand:** Am Sitzungsende schreibt Emil „Sheldon zusammenfassen“. Claude gibt den Block `=== SHELDON-STAND ===` aus, Emil fügt ihn im Projekt Sheldon ein. Sheldon ist nur noch die Projektübersicht.

## Bestandteile

| Datei | Zweck | Wohin |
| --- | --- | --- |
| [skills/gegencheck/SKILL.md](skills/gegencheck/SKILL.md) | Skill `gegencheck` | Claude Code und claude.ai |
| [skills/sheldon-stand/SKILL.md](skills/sheldon-stand/SKILL.md) | Skill `sheldon-stand` | Claude Code und claude.ai |
| [vorlagen/claude-md-regel.md](vorlagen/claude-md-regel.md) | Regel für die globale CLAUDE.md | an `~/.claude/CLAUDE.md` anhängen |
| [vorlagen/pull_request_template.md](vorlagen/pull_request_template.md) | PR-Vorlage mit Pflichtabschnitt Gegencheck | `.github/pull_request_template.md` in jedem Code-Repo |
| [vorlagen/zeilen-praeferenzen-und-projektanweisungen.md](vorlagen/zeilen-praeferenzen-und-projektanweisungen.md) | Zeilen für claude.ai | Präferenzen und Projektanweisungen |

Die Skills liegen bewusst nicht in einem Plugin: Plugin-Skills bekämen ein Präfix (`plugin:gegencheck`), die Regeln rufen sie aber als `gegencheck` und `sheldon-stand` auf.

### Skill `gegencheck`

Prüft die Kernaussagen eines Ergebnisses gegen ihre Quellen. Löst aus am Ende jedes größeren Ergebnisses (neue Fakten, Code, Entscheidungsvorlage, Text zum Veröffentlichen), vor jedem PR und auf „prüf“ oder „Gegencheck“.

- Höchstens 8 Aussagen, je als `belegt` (mit Quelle und wörtlichem Zitat) oder `Einschätzung`.
- In Claude Code prüft ein Subagent ohne Vorwissen jede Quelle selbst; ohne Subagent ein zweiter Durchgang, Kopfzeile „ohne Prüfer“.
- Ausgabe: Tabelle `# | Aussage | Urteil | Quelle`, Urteile `✓ bestätigt`, `~ teilweise`, `✗ nicht belegbar`, `Einschätzung`; darunter je Aussage Zitat, „Warum wichtig“, „Selbst prüfen“, und offene Entscheidungen mit Empfehlung.
- Emil antwortet kurz („1 ok, 2 falsch weil …“). Falsches wird zuerst korrigiert.

### Skill `sheldon-stand`

Fasst am Sitzungsende den Projektstand als festen Klartext-Block zusammen. Löst aus bei „Sheldon zusammenfassen“, „Sheldon-Stand“, „für Sheldon“ oder Sitzungsende.

- Felder in fester Reihenfolge: Projekt, Datum, Stand, Erledigt, Nächste Schritte (höchstens 3), Offen, Gegencheck, Links.
- Claude ändert Sheldon nie selbst; Emil fügt den Block dort ein, der Sheldon-Chat arbeitet ihn ein.

## Installation

Die Repo-Pfade unten gehen von `~/Developer/claude-mods` aus.

### Claude Code (Mac)

Beide Skills nach `~/.claude/skills/` verlinken; so wirken Änderungen im Repo sofort:

```bash
mkdir -p ~/.claude/skills && ln -s ~/Developer/claude-mods/skills/gegencheck ~/Developer/claude-mods/skills/sheldon-stand ~/.claude/skills/
```

Legt den Ordner an, falls er fehlt, und zwei symbolische Links darin. Ändert nichts im Repo; dauerhaft für alle Claude-Code-Sitzungen. Gibt es dort schon einen Eintrag gleichen Namens, überspringt `ln` ihn mit „File exists“ (nichts wird überschrieben) und legt den anderen Link trotzdem an; danach mit `ls -l ~/.claude/skills` nachsehen.

Prüfen: in einer neuen Sitzung `/skills` aufrufen, beide müssen erscheinen.

### claude.ai

Voraussetzung: Einstellungen › Fähigkeiten › „Code-Ausführung und Dateierstellung“ an. Dann je Skill-Ordner ein ZIP bauen und über „Plugins“ in der Seitenleiste (claude.ai/plugins, „Add“ → „Upload plugin“) hochladen; in der älteren Oberfläche unter Customize › Skills → „+“ → „Upload a skill“ ([Hilfeseite](https://support.claude.com/en/articles/12512180-use-skills-in-claude)). Alternativ über die Speicherkarte im Chat speichern.

```bash
cd ~/Developer/claude-mods/skills && zip -r ~/Desktop/gegencheck.zip gegencheck && zip -r ~/Desktop/sheldon-stand.zip sheldon-stand
```

Packt jeden Skill-Ordner in ein eigenes ZIP auf dem Schreibtisch. Ändert nichts im Repo, kein Netzwerk; ein vorhandenes ZIP gleichen Namens wird ergänzt, also vorher löschen, wenn es alt ist.

Nach einer Änderung am Skill das ZIP neu bauen und erneut hochladen; claude.ai liest das Repo nicht.

### CLAUDE.md-Regel

Den Inhalt von [vorlagen/claude-md-regel.md](vorlagen/claude-md-regel.md) an `~/.claude/CLAUDE.md` anhängen. Die Regel verlangt Branch statt `main`, Tests vor Umsetzung, Gegencheck mit Prüfer vor jedem PR und das Angebot des Sheldon-Stands am Sitzungsende.

Zusammenspiel mit der bestehenden CLAUDE.md: Dort gilt „Commit nur auf ausdrückliches Wort“. Den PR legt Claude mit `gh pr create` an, nachdem es Titel und Beschreibung samt `## Gegencheck` gezeigt hat; mergen tut Emil. Damit `gh` trotz Sandbox läuft, stehen nur die PR-Befehle in `sandbox.excludedCommands` (siehe [SETUP-BRIEFING.md](SETUP-BRIEFING.md), Abschnitt „Zugriffe und Sicherheit“). Tests gelten als freigegeben durch Emils Okay im Chat oder durch Merge des Test-PRs; so steht es in der Regel und im Skill `gegencheck`; die bestehende CLAUDE.md nennt das Okay im Chat.

### PR-Vorlage

In jedem Repo, in dem Claude Code arbeitet, [vorlagen/pull_request_template.md](vorlagen/pull_request_template.md) als `.github/pull_request_template.md` ablegen und committen. GitHub füllt damit jede neue PR-Beschreibung mit den Abschnitten „Was und warum“, „Gegencheck“ und „Selbst prüfen“ vor. Branch-Schutz oder Prüfungssperre gehören nicht dazu.

### Präferenzen und Projektanweisungen (claude.ai)

Die Zeilen aus [vorlagen/zeilen-praeferenzen-und-projektanweisungen.md](vorlagen/zeilen-praeferenzen-und-projektanweisungen.md) einfügen:

- eine Zeile in die persönlichen Präferenzen,
- eine Zeile in die Projektanweisung jedes Arbeits-Projekts, mit dessen Namen in Sheldon,
- eine Zeile in die Projektanweisung von Sheldon.

## Umstieg und Probelauf

Den alten Loop (Runden, Nachtläufe) nicht mehr starten; Offenes im jeweiligen Projekt-Chat abschließen und dort mit „Sheldon zusammenfassen“ beenden.

Probelauf: In einem Projekt-Chat eine kleine Aufgabe erledigen lassen. Am Ende muss die Gegencheck-Tabelle stehen. Dann „Sheldon zusammenfassen“ schreiben und den Block in Sheldon einfügen; Sheldon bestätigt mit einer Zeile „<Projekt>: Stand vom … eingetragen …“.
