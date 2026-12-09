# Methodik: Worauf das Projektsystem beruht

Dieses Dokument erklärt, wie ich (Emil) meine Arbeit mit Claude organisiere, und belegt jedes Bauteil mit einer Quelle. Es richtet sich auch an Leser, die das System nicht kennen. Wie man es einrichtet, steht in [PROJEKTSYSTEM.md](PROJEKTSYSTEM.md).

## Das System in Kürze

Ich arbeite mit Claude in mehreren Projekten: in Claude-Projekten auf claude.ai (Text, Recherche, Lernen) und in Git-Repositories mit Claude Code (Software). Drei Probleme treten dabei immer wieder auf:

1. **Plausibel, aber falsch.** Ein Sprachmodell formuliert Fehler genauso überzeugend wie richtige Aussagen.
2. **Kein Gedächtnis über Sitzungen.** Jede neue Sitzung beginnt ohne Wissen, wo ein Projekt steht.
3. **Kontrolle über Änderungen.** Code soll nicht unbemerkt auf dem Hauptzweig landen.

Das System antwortet darauf mit fünf festen Bauteilen, die ich als [Skills](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills) und Regeln hinterlegt habe:

| Bauteil | Kurz |
| --- | --- |
| **(a) Gegencheck** | Am Ende jedes größeren Ergebnisses eine Tabelle: jede Kernaussage mit Urteil (bestätigt, teilweise, nicht belegbar, Einschätzung) und Quelle mit wörtlichem Zitat. Skill: [skills/gegencheck](skills/gegencheck/SKILL.md). |
| **(b) Getrennter Prüfer** | Den Gegencheck macht nicht das Modell, das die Arbeit erledigt hat, sondern ein frisch gestarteter Subagent. Er bekommt nur Aussagen und Quellen, nicht die Herleitung, und soll aktiv nach Gegenbelegen suchen. |
| **(c) Sheldon-Stand** | Am Sitzungsende ein fester Textblock mit Stand, Erledigtem, nächsten Schritten und Offenem. Ich füge ihn in „Sheldon“ ein, mein Claude-Projekt für die Übersicht über alle Projekte. Skill: [skills/sheldon-stand](skills/sheldon-stand/SKILL.md). |
| **(d) Branch und Pull Request** | Claude arbeitet in Repositories nur auf einem eigenen Branch. Die PR-Beschreibung enthält den Gegencheck ([Vorlage](vorlagen/pull_request_template.md)). Ich lese und merge selbst. |
| **(e) Tests zuerst** | Bei Code schreibt Claude zuerst nur Tests, je Test ein Satz Erklärung. Erst wenn ich sie freigebe (im Chat oder per Merge), folgt die Umsetzung. Freigegebene Tests ändert Claude nicht. Der Mod [tdd-guard](tdd-guard/) erzwingt technisch, dass Code erst nach einem geänderten Test entsteht und nur mit grüner Suite committet wird; die Freigabe selbst bleibt eine Regel. |

Die Regeln dazu stehen in [vorlagen/claude-md-regel.md](vorlagen/claude-md-regel.md). Sie werden an die globale `~/.claude/CLAUDE.md` angehängt, die Claude Code zu Beginn jeder Sitzung liest.

## Bauteile und Belege

Zitate sind wörtlich und gekürzt; „Kernaussage“ heißt sinngemäß wiedergegeben. Details zu jeder Quelle im Abschnitt [Quellen](#quellen).

| Bauteil | Quelle | Was die Quelle sagt | Wie wir es umsetzen |
| --- | --- | --- | --- |
| (a) Gegencheck | Dhuliawala et al. 2024 (Chain-of-Verification) | Das Modell plant Prüffragen zu seinem Entwurf und beantwortet sie getrennt: „answers those questions independently so the answers are not biased by other responses“. Das senkt Halluzinationen über mehrere Aufgabenarten. | Jede Kernaussage wird einzeln gegen ihre Quelle geprüft, nicht der Text als Ganzes. |
| (a) Gegencheck | Anthropic, Demystifying evals | Kernaussage: Agenten-Evals kombinieren Code-, Modell- und menschliche Grader; zu jeder Aufgabe gehört eine Referenzlösung, die alle Grader besteht und so zeigt, dass Aufgabe und Grader stimmen. | Ich bin der menschliche Grader und antworte direkt auf die Tabelle. Dass die zitierte Quelle hier die Rolle einer Referenz übernimmt, ist eine Analogie (Einschätzung). |
| (b) Getrennter Prüfer | Anthropic, Harness design for long-running apps | „agents reliably skew positive when grading their own work.“ Kernaussage: Den arbeitenden vom urteilenden Agenten zu trennen, ist ein starker Hebel dagegen; die Nachsicht verschwindet dadurch aber nicht von selbst, der Prüfer muss auf Skepsis abgestimmt werden. | Der Prüfer ist ein eigener Subagent ohne die Herleitung des Hauptagenten; sein Auftrag verlangt ausdrücklich Skepsis und die Suche nach Gegenbelegen. |
| (b) Getrennter Prüfer | Huang et al., ICLR 2024 | „LLMs struggle to self-correct their responses without external feedback“; teils wird die Leistung nach der Selbstkorrektur schlechter. | Keine bloße Selbstkorrektur: Der Prüfer braucht ein äußeres Signal, nämlich die geöffnete Quelle. |
| (b) Getrennter Prüfer | Zheng et al., NeurIPS 2023 | Starke LLM-Richter erreichen „over 80% agreement“ mit Menschen, so viel wie Menschen untereinander; sie zeigen aber Verzerrungen, u. a. Bevorzugung eigener Antworten (self-enhancement bias). | Der Prüfer urteilt, aber das letzte Wort habe ich; die Tabelle ist so gebaut, dass ich jede Zeile in einer Minute selbst prüfen kann. |
| (b) Getrennter Prüfer | Anthropic, Demystifying evals | „LLM-as-judge graders should be closely calibrated with human experts“. | Meine Antworten („2 falsch, weil …“) sind die Kalibrierung; wiederkehrende Fehler werden zu Regeln. |
| (c) Sheldon-Stand | Anthropic, Effective harnesses for long-running agents | Kernaussage: Ein Agent über viele Kontextfenster braucht „a claude-progress.txt file that keeps a log of what agents have done“; die nächste Sitzung liest zuerst Fortschrittsdatei und Git-Log. | Der Sheldon-Stand ist diese Fortschrittsnotiz, in festem Format und ohne den Chat verständlich. |
| (c) Sheldon-Stand | Anthropic, Effective context engineering | Kernaussage: Strukturierte Notizen, die der Agent regelmäßig außerhalb des Kontextfensters schreibt, und Kompaktierung (Zusammenfassen nahe der Kontextgrenze) halten lange Arbeit zusammen. | Der Block ist eine bewusst knappe Kompaktierung der Sitzung; Sheldon hält die Notizen aller Projekte. |
| (c) Sheldon-Stand | Anthropic, Harness design for long-running apps | Kernaussage: Bei Kontext-Resets braucht es eine strukturierte Übergabe mit Zustand und nächsten Schritten. | Feste Felder „Stand“ und „Nächste Schritte“. |
| (d) Branch und PR | Anthropic, Building effective agents | Bei Coding-Agenten bleibt „human review“ entscheidend, damit Lösungen zu den übergeordneten Anforderungen passen; Agenten können an Checkpoints für menschliches Feedback pausieren. | Der Merge ist mein Checkpoint; der PR bündelt Änderung und Gegencheck an einer Stelle. |
| (d) Branch und PR | Anthropic, Effective harnesses for long-running agents | Kernaussage: Fortschritt in Git committen, mit aussagekräftigen Messages; so lassen sich schlechte Änderungen zurücknehmen. | Kleine Commits auf dem Branch; main bleibt unberührt, bis ich merge. |
| (e) Tests zuerst | Anthropic, Demystifying evals | Kernaussage: Coding-Evals prüfen Korrektheit meist mit Unit-Tests; empfohlen wird „eval-driven development“, also Prüfungen vor der Fähigkeit festzulegen. | Die Tests legen vorab fest, was „fertig“ heißt; ich gebe sie frei, bevor Code entsteht. |
| (e) Tests zuerst | Anthropic, Building effective agents | „Code solutions are verifiable through automated tests“; Agenten können Testergebnisse als Feedback nutzen. | Grüne Suite als Bedingung für Zugende und Commit (tdd-guard). |
| Form der Skills | Anthropic, Equipping agents with Agent Skills | Kernaussage: Ein Skill ist ein Ordner mit einer `SKILL.md`; Name und Beschreibung werden vorab geladen und entscheiden, wann der Skill greift; der Rest wird erst bei Bedarf gelesen (progressive disclosure). | Gegencheck und Sheldon-Stand sind solche Ordner; die Beschreibung enthält die Auslöser („prüf“, „Sheldon zusammenfassen“). |

## Abgrenzung zu ICM/MWP

Ein verwandter Ansatz ist die *Interpretable Context Methodology* (ICM), im Paper auch *Model Workspace Protocol* (MWP) genannt: Van Clief und McDermott, arXiv-Preprint 2603.16021 (v2 vom 18.03.2026), nicht begutachtet, mit [Beispiel-Repository](https://github.com/RinDig/Interpretable-Context-Methodology).

**Gemeinsam:**
- Der Kontext liegt beim Projekt, in Dateien, nicht in einem Orchestrierungs-Framework.
- Ein Mensch prüft an festen Stellen. Bei ICM ist laut README jedes Zwischenergebnis einer Stufe eine Datei, die der Mensch vor der nächsten Stufe lesen und ändern kann; bei uns sind es Gegencheck, PR und Testfreigabe.

**Anders:**
- ICM gliedert Arbeit in Stufen als nummerierte Ordner („Numbered folders represent stages.“). Wir haben keine Stufen-Ordner; die Struktur ist das jeweilige Projekt oder Repository, wie es ohnehin ist.
- Bei ICM hat laut README jede Stufe einen Vertrag in ihrer `CONTEXT.md` (was sie liest, was sie tut, was sie schreibt). Wir haben keine Verträge je Stufe, sondern wenige Regeln, die überall gelten, und zwei feste Ausgabeformate.
- ICM ist ein Muster für Abläufe in einem Arbeitsbereich. Unser System verbindet viele Projekte über eine Übersicht (Sheldon) und legt den Schwerpunkt auf Prüfen statt auf Ablaufsteuerung.

## Grenzen

- **Kein eigener Wirksamkeitsnachweis.** Belegt sind einzelne Bausteine in anderen Umgebungen. Ob das System als Ganzes Fehler senkt, habe ich nicht gemessen.
- **Praxisberichte statt Studien.** Die sechs Anthropic-Texte sind Leitfäden und Erfahrungsberichte, nicht begutachtet und ohne kontrollierte Vergleiche. *Harness design* nennt Zahlen zu Laufzeit und Kosten aus einzelnen Läufen. Begutachtet sind nur Huang et al., Dhuliawala et al. und Zheng et al.; ICM ist ein Preprint.
- **Übertragung ist Einschätzung.**
  - Huang et al. untersuchen Reasoning-Aufgaben, nicht das Prüfen von Quellen.
  - Chain-of-Verification lässt das Modell seine Prüffragen unabhängig vom Entwurf beantworten, aber aus eigenem Wissen; unser Prüfer öffnet echte Quellen. Das ist näher an „externem Feedback“, aber nicht dasselbe Verfahren.
  - In *Effective harnesses* liest der Agent seine Fortschrittsnotiz selbst. Beim Sheldon-Stand trägt ein Mensch sie in ein anderes Projekt.
- **Der Prüfer ist dasselbe Modell.** Ein frischer Kontext ohne Herleitung trennt Macher und Prüfer, aber der von Zheng et al. beschriebene self-enhancement bias kann bleiben. Deshalb steht die menschliche Antwort am Ende.
- **Nicht belegt sind:**
  - das konkrete Tabellenformat und die Grenze von 8 Aussagen (Gestaltungsentscheidung);
  - Branches und Pull Requests als Kontrollmittel. Die Quellen empfehlen Git-Commits und menschliches Review; Branches nennt keine, PRs kommen nur am Rand vor (Eval-Aufgaben als PR beitragen, PR-Beschreibungen als Aufgabeneingabe bei SWE-bench);
  - die menschliche Freigabe von Tests vor der Umsetzung. *Effective harnesses* verbietet zwar, Tests zu entfernen oder zu ändern, meint damit aber Einträge einer Feature-Liste, nicht Code-Tests.
- **ICM nur teilweise gelesen.** Grundlage der Abgrenzung sind Abstract und README, nicht der Volltext des Papers.

## Quellen

Alle Quellen wurden am 2026-12-09 aufgerufen.

| Quelle | Art |
| --- | --- |
| Erik S., Barry Zhang: [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents). Anthropic, 19.12.2024 | Leitfaden aus Kundenprojekten |
| Prithvi Rajasekaran: [Harness design for long-running application development](https://www.anthropic.com/engineering/harness-design-long-running-apps). Anthropic, 24.03.2026 | Praxisbericht mit Einzelläufen |
| Justin Young: [Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents). Anthropic, 26.11.2025 | Praxisbericht |
| Mikaela Grace, Jeremy Hadfield, Rodrigo Olivares, Jiri De Jonghe: [Demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents). Anthropic, 09.01.2026 | Leitfaden |
| Prithvi Rajasekaran, Ethan Dixon, Carly Ryan, Jeremy Hadfield: [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents). Anthropic, 29.09.2025 | Leitfaden |
| Barry Zhang, Keith Lazuka, Mahesh Murag: [Equipping agents for the real world with Agent Skills](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills). Anthropic, 16.10.2025 | Leitfaden |
| Jie Huang et al.: [Large Language Models Cannot Self-Correct Reasoning Yet](https://iclr.cc/virtual/2024/poster/18956). ICLR 2024 | Begutachtete Konferenzarbeit |
| Shehzaad Dhuliawala et al.: [Chain-of-Verification Reduces Hallucination in Large Language Models](https://aclanthology.org/2024.findings-acl.212). Findings of ACL 2024 | Begutachtete Konferenzarbeit |
| Lianmin Zheng et al.: [Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena](https://proceedings.neurips.cc/paper_files/paper/2023/hash/91f18a1287b398d378ef22505bf41832-Abstract.html). NeurIPS 2023, Datasets and Benchmarks Track | Begutachtete Konferenzarbeit |
| Jake Van Clief, David McDermott: [Interpretable Context Methodology: Folder Structure as Agentic Architecture](https://arxiv.org/abs/2603.16021). arXiv, v2 vom 18.03.2026; [Repository](https://github.com/RinDig/Interpretable-Context-Methodology) | Preprint, nicht begutachtet |
