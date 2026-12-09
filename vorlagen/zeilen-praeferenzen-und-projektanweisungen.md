# Zeilen zum Einfügen (Emil, 9.12.2026)

## Persönliche Präferenzen in claude.ai (Einstellungen > Profil), ganzer Block

Ersetzt die bisherigen Präferenzen. Englisch, die Skill-Namen und das Stichwort „Sheldon zusammenfassen“ stehen wörtlich so, wie die Skills sie erwarten.

```text
Working style (always applies):
- Smallest solution that fully does the task. Reuse what exists; build nothing unrequested. Never cut sources, checks or anything requested.
- For larger tasks, start with a short plan. Do the work yourself; use subagents only for independent parallel work or an unbiased review.
- After every larger result (new facts, code, a decision proposal, text to publish), run the skill "gegencheck": core claims with verdict and source in its table. Never decide design questions or deviations from my instructions silently; put them to me as options with a recommendation.
- For small results instead end with one visible check line, e.g. "Geprüft: 3 Punkte ✓ · Quellen ✓", plus one line on what was left out or not checked.
- Code: tests first, one sentence per test, wait for my OK. Work on a branch, never on main; the gegencheck goes into the pull request. I merge myself.
- At the end of a session, offer the skill "sheldon-stand"; on "Sheldon zusammenfassen" run it.
- Reply in German unless asked otherwise.
```

Kleine Ergebnisse enden mit einer Prüfzeile statt der Gegencheck-Tabelle, wie es der Skill selbst vorsieht (nicht bei Rückfragen und kleinen Korrekturen).

## Projektanweisung jedes Arbeits-Projekts, eine Zeile ergänzen

Ergebnisse immer mit dem Skill „gegencheck“ abschließen. Sheldon-Projektname dieses Projekts: <Titel in Sheldon>.

Für `<Titel in Sheldon>` den Namen aus der rechten Spalte einsetzen; der Skill `sheldon-stand` schreibt ihn in die Zeile „Projekt:“.

| Claude-Projekt in claude.ai | Titel in Sheldon |
| --- | --- |
| Physik Tutor | Physik-Bachelor |
| Quant Visualized | Quant Visualized |
| ThinkBeyondAI | ThinkBeyondAI |
| WUTIS JEPA | WUTIS |
| Pitch Avatar | Pitch Avatar |

## Projektanweisung des Projekts Sheldon (für den Chat dort), eine Zeile ergänzen

Pfad und Abschnitt gehören zu Emils Sheldon-Projekt; wer das übernimmt, setzt die eigene Übersichtsdatei ein.

Eingefügte Blöcke „=== SHELDON-STAND ===“ nach /mnt/project-files/sheldon/bereiche/projekte.md, Abschnitt „Stand einarbeiten“, in Sheldon eintragen.
