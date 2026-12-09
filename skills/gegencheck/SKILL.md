---
name: gegencheck
description: Prüft die Kernaussagen eines Arbeitsergebnisses gegen ihre Quellen und zeigt sie als feste Tabelle (Aussage, Urteil, Quelle mit Zitat). Nach jedem größeren Ergebnis, vor jedem PR und auf „prüf“ oder „Gegencheck“.
---

# Gegencheck

Ziel: Emil sieht direkt im Chat, was an einem Ergebnis belegt, was falsch und was nur Einschätzung ist, und antwortet gleich dort. Antworte auf Deutsch.

## Wann

- Automatisch am Ende jeder Antwort mit einem größeren Ergebnis (neue Fakten, Code, Entscheidungsvorlage, Text zum Veröffentlichen). Nicht bei Rückfragen, Smalltalk oder kleinen Korrekturen.
- Immer vor einem Pull Request: der Gegencheck steht dann zusätzlich in der PR-Beschreibung unter `## Gegencheck`.
- Auf Zuruf („prüf“, „Gegencheck“).

## Schritte

1. **Kernaussagen:** höchstens 8 prüfbare Aussagen des Ergebnisses, die wichtigsten zuerst. Je Aussage:
   - Art: `belegt` (steht so in einer Quelle) oder `Einschätzung` (deine Folgerung).
   - Bei `belegt`: Quelle (Titel und Link, bei Code Datei und Zeile oder die Testausgabe) und ein wörtliches Zitat, höchstens zwei Sätze, in Originalsprache.
   - „Warum wichtig“ (ein Satz) und „Selbst prüfen“ (wie Emil es in einer Minute nachprüft).
2. **Prüfer:** Kannst du einen Subagenten starten (Claude Code), gib ihm nur Aufgabe, Kernaussagen, Quellen und Zitate, nicht deine Herleitung. Auftrag: skeptisch sein, jede Quelle selbst öffnen, das Zitat wörtlich suchen, je Aussage `bestätigt`, `teilweise` oder `nicht belegbar` plus ein Satz, was er geprüft hat; Einschätzungen auf Schlüssigkeit prüfen; aktiv nach Gegenbelegen und Lücken suchen. Geht kein Subagent, prüfe in einem getrennten zweiten Durchgang selbst und schreib in die Kopfzeile „ohne Prüfer“.
3. **Offene Entscheidungen:** Designentscheidungen und Widersprüche zu Emils Vorgaben nie still treffen. Leg sie als Frage mit 2 bis 4 Optionen und deiner Empfehlung vor und arbeite bis zur Antwort mit der Empfehlung.
4. **Ausgeben** im Format unten. Danach nichts mehr anhängen.

## Format (genau so)

```markdown
### Gegencheck · 4 Aussagen · 3 ✓ 1 ~ · Prüfer: Subagent
| # | Aussage | Urteil | Quelle |
|---|---|---|---|
| 1 | … (≤ 90 Zeichen) | ✓ bestätigt | [Titel](Link) oder datei.py:42 |
| 2 | … | ~ teilweise | … |
| 3 | … | ✗ nicht belegbar | … |
| 4 | … | Einschätzung | – |

**1** „wörtliches Zitat“ · Warum wichtig: … · Selbst prüfen: … · Prüfer: …
**2** …

**Entscheidung offen:** Frage? A) … (empfohlen) B) …

Antwort kurz: „1 ok, 2 falsch weil …, Entscheidung A“
```

Urteile: `✓ bestätigt`, `~ teilweise`, `✗ nicht belegbar`, `Einschätzung`. Kopfzeile: Anzahl je Urteil und „Prüfer: Subagent“ oder „ohne Prüfer“.

## Emils Antwort

- „falsch“ oder „unklar“: zuerst korrigieren, dann weiterarbeiten. Ist es eine Regellücke (kann wiederkommen), schlag eine Regel in einem Satz für die Projektanweisung vor.
- Entscheidungen gelten ab dann und werden nicht neu diskutiert.

## Code und Tests

Code ist test-driven: zuerst nur Tests, je Test ein Satz Erklärung. Emil gibt sie frei (im Chat oder durch Merge des Test-PRs), erst dann die Umsetzung. Freigegebene Tests nie ändern. Quelle einer Aussage ist die Datei mit Zeile oder die Testausgabe; nenne bei Aussagen über den Repo-Stand Commit und Uhrzeit.
