# tdd-guard (Claude Code mod)

Test-first in every Git project: first a test, then the code. The mod writes the rules into the system prompt and enforces them with hooks. What is enforced is that a test file has been changed or is new; the mod does not check whether the test is red, but it reports the test result back immediately.

The messages and rules the mod shows to Claude are in German.

## What is enforced

Everything applies only in Git repositories.

- **Code only after a test:** a source file can only be changed once a test file in the working copy has been changed or is new. If a shell command changes source code anyway, the change is rejected and taken back with `git stash` (restore it with `git stash pop`).
- **Roles (only with the archived agents of `team` or with elias-mods):** the implementer (`team:umsetzer`) and the engineers (`team:*-ingenieur`) may not change test files, the tester (`team:tester`) may not change source code. The old names from team-delegate and frontend-team still apply for now. The same holds for `frontend-team` (elias-mods): `test-ingenieur` like the tester, `ui-`, `logik-` and `anbindungs-ingenieur` like the implementer.
- **No switching tests off:** new `skip`, `xfail`, `only` or `ignore` markers are rejected (pytest, unittest, Jest/Vitest/Mocha, Go, Rust).
- **Immediate feedback:** after every change to a test file that test runs, and Claude gets the result (red or green) including the error message. Code files are additionally checked by the linter, if one was detected.
- **End of a turn only with a green suite:** if there are code changes, tests and linter run at the end of a turn. If they are red, ending the turn is blocked once. This also applies to implementers and engineers (roles as above), not to other subagents.
- **Commit only with a green suite:** a `git commit` only goes through if linter, format check and tests are green.
- **Rules for subagents:** when an implementer or engineer starts (roles as above), the mod appends the test-first rules to its brief.
- **Configuration protected:** Claude may not change `.claude/tdd-guard.json`.

## Detection

| Project | Tests | Linter |
| --- | --- | --- |
| Python (`pyproject.toml`, `setup.py`, `setup.cfg` or `pytest.ini`) | `pytest` from `.venv`, otherwise `python3` | `ruff` from `.venv`, if present (only for `.py` files) |
| Node (`package.json` with a real `test` script) | `npm test` | `npm run lint`, if a `lint` script exists |

The mod recognises test files by typical names such as `test_*.py`, `*_test.go`, `*.test.ts` and `*.spec.js`, or by their location in a folder `tests/`, `test/`, `__tests__/` or `spec/`. Not counted as source code: `scripts/`, `docs/`, `examples/`, `.claude/`, fixtures and configuration files.

## Settings

- **Mod option `mode`:**
  - `block` (default): violations are rejected.
  - `warn`: violations go through, Claude gets a notice.
  - `off`: the mod is off.
- **Per project** in `.claude/tdd-guard.json` (only the human maintains this file):

```json
{
  "enabled": true,
  "test": ["make", "test"],
  "testFile": ["pytest", "-q", "{file}"],
  "lint": ["make", "lint"],
  "lintFile": ["ruff", "check", "{file}"],
  "lintExtensions": [".py"],
  "format": ["ruff", "format", "--check", "."]
}
```

  Every key is optional; `{file}` stands for the changed file. With `{"enabled": false}` the mod is off in that project.

## Files

- `hooks/rules.ts`: pure logic, i.e. path detection, decisions, messages and prompt texts
- `hooks/register.ts`: the wiring with `tool.call`, `classic.Stop`, `classic.SubagentStop`, `prompt.compose` and `agent.spawn`
- `hooks/rules.test.ts` and `hooks/register.test.ts`: the tests (`claude plugin test <folder>`)

## Known gaps

- If a shell command changes source code without a changed test, this is detected and taken back with `git stash`. Source files that were already changed before the command are not detected (see the comment in `hooks/register.ts`).
