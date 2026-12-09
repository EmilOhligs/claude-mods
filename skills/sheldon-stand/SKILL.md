---
name: sheldon-stand
description: Fasst am Sitzungsende den Projektstand als festen Block „SHELDON-STAND“ zusammen, den Emil in Sheldon einfügt. Bei „Sheldon zusammenfassen“, „Sheldon-Stand“, „für Sheldon“ oder Sitzungsende.
---

# Sheldon-Stand

Sheldon ist Emils Projektübersicht. Am Sitzungsende gibst du den aktuellen Stand als Block aus; Emil fügt ihn im Claude-Projekt „Sheldon“ ein, dort wird er eingearbeitet. Du änderst Sheldon nie selbst.

## Regeln

- Genau ein Block je Projekt, in einem Codeblock, Felder in dieser Reihenfolge, Klartext, kein JSON.
- **Projekt:** Name des Projekts wie in Sheldon (z. B. WUTIS, Quant Visualized, ThinkBeyondAI, Pitch Avatar, Physik-Bachelor). Bei Unterprojekten deren Titel. Unsicher: den Namen dieses Claude-Projekts.
- **Datum:** heute, JJJJ-MM-TT.
- **Stand:** 2 bis 4 Sätze, wo das Projekt jetzt steht, nicht was in der Sitzung passiert ist. Muss ohne den Chat verständlich sein.
- **Erledigt:** was in dieser Sitzung fertig wurde, je Punkt eine Zeile.
- **Nächste Schritte:** höchstens 3, konkret, der wichtigste zuerst.
- **Offen:** Entscheidungen, Blocker, Fragen an andere (mit Namen).
- **Gegencheck:** „ja“ mit Anzahl Aussagen und was falsch war, oder „nein“. Lief keiner, sag es ehrlich.
- **Links:** PRs, Commits, Dateien, je Zeile Beschriftung und URL. Keine: Zeile weglassen.
- Nichts erfinden. Was du nicht weißt, gehört unter Offen.

## Format (genau so)

```
=== SHELDON-STAND ===
Projekt: WUTIS
Datum: 2026-12-09
Stand: Context Encoder steht und ist getestet. Der PR wartet auf Emils Review.
Erledigt:
- Tests für den Encoder (30) freigegeben und grün
Nächste Schritte:
- PR #12 reviewen und mergen
- Target-Encoder mit EMA
Offen:
- Pavlo: Positionskodierung im Encoder oder im Tokenizer?
Gegencheck: ja, 5 Aussagen, 1 falsch korrigiert
Links:
- PR #12 https://github.com/…/pull/12
=== ENDE ===
```

Darunter ein Satz: „Diesen Block im Projekt Sheldon einfügen.“
