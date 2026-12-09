## Gegencheck und Pull Requests (Emil, 9.12.2026)

- Nie direkt auf `main` committen. Arbeit auf einem Branch, Abschluss als Pull Request.
- Code ist test-driven: zuerst ein PR nur mit Tests (je Test ein Satz Erklärung in der Beschreibung). Freigabe durch Emils Okay im Chat oder durch Merge des Test-PRs. Erst danach die Umsetzung als zweiter PR; freigegebene Tests nicht ändern.
- Vor jedem PR den Skill `gegencheck` ausführen, mit Prüfer-Subagent ohne Vorwissen. Die Tabelle kommt in die PR-Beschreibung unter `## Gegencheck`.
- Den PR legt Claude mit `gh pr create` an, nachdem es Titel und Beschreibung gezeigt hat. Mergen tut Emil.
- Am Ende einer Sitzung den Skill `sheldon-stand` anbieten.
