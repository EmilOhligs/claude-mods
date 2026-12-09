# Methodology: what the project system is based on

This document explains how I (Emil) organise my work with Claude and backs every component with a source. It is also written for readers who do not know the system. How to set it up is described in [PROJECT-SYSTEM.md](PROJECT-SYSTEM.md).

The skills themselves are in German; their names are kept here: *Gegencheck* (cross-check) and *Sheldon-Stand* (Sheldon status).

## The system in brief

I work with Claude across several projects: in Claude projects on claude.ai (writing, research, learning) and in Git repositories with Claude Code (software). Three problems keep coming up:

1. **Plausible but wrong.** A language model states errors just as convincingly as correct claims.
2. **No memory across sessions.** Every new session starts without knowing where a project stands.
3. **Control over changes.** Code should not land on the main branch unnoticed.

The system answers these with five fixed components, which I have set up as [skills](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills) and rules:

| Component | In short |
| --- | --- |
| **(a) Gegencheck** | At the end of every larger result, a table: each core claim with a verdict (confirmed, partly, not supported, assessment) and a source with a verbatim quote. Skill: [skills/gegencheck](skills/gegencheck/SKILL.md). |
| **(b) Separate reviewer** | The Gegencheck is not done by the model that did the work but by a freshly started subagent. It receives only the claims and sources, not the reasoning, and is asked to actively look for counter-evidence. |
| **(c) Sheldon status** | At the end of a session, a fixed text block with status, what was done, next steps and open items. I paste it into "Sheldon", my Claude project for the overview of all projects. Skill: [skills/sheldon-stand](skills/sheldon-stand/SKILL.md). |
| **(d) Branch and pull request** | In repositories Claude works only on its own branch. The PR description contains the Gegencheck ([template](vorlagen/pull_request_template.md)). I read and merge myself. |
| **(e) Tests first** | For code, Claude first writes only tests, one sentence per test. Only after I approve them (in chat or by merging) does the implementation follow. Claude does not change approved tests. The mod [tdd-guard](tdd-guard/) technically enforces that source code is only written after a test file has changed and is only committed with a green suite; the approval itself remains a rule. |

The rules for this are in [vorlagen/claude-md-regel.md](vorlagen/claude-md-regel.md). They are appended to the global `~/.claude/CLAUDE.md`, which Claude Code reads at the start of every session.

## Components and evidence

Quotes are verbatim and shortened; "key point" means paraphrased. Details on each source are in the section [Sources](#sources).

| Component | Source | What the source says | How we apply it |
| --- | --- | --- | --- |
| (a) Gegencheck | Dhuliawala et al. 2024 (Chain-of-Verification) | The model plans verification questions about its draft and answers them separately: "answers those questions independently so the answers are not biased by other responses". This reduces hallucinations across several task types. | Each core claim is checked against its source on its own, not the text as a whole. |
| (a) Gegencheck | Anthropic, Demystifying evals | Key point: agent evals combine code-based, model-based and human graders; each task has a reference solution that passes all graders and so shows that task and graders are sound. | I am the human grader and answer directly on the table. That the quoted source plays the role of a reference here is an analogy (assessment). |
| (b) Separate reviewer | Anthropic, Harness design for long-running apps | "agents reliably skew positive when grading their own work." Key point: separating the working agent from the judging one is a strong lever against this; the leniency does not disappear by itself, though, and the evaluator has to be tuned towards scepticism. | The reviewer is a separate subagent without the main agent's reasoning; its brief explicitly demands scepticism and a search for counter-evidence. |
| (b) Separate reviewer | Huang et al., ICLR 2024 | "LLMs struggle to self-correct their responses without external feedback"; at times performance even degrades after self-correction. | No mere self-correction: the reviewer needs an external signal, namely the opened source. |
| (b) Separate reviewer | Zheng et al., NeurIPS 2023 | Strong LLM judges reach "over 80% agreement" with humans, as much as humans among themselves; but they show biases, including favouring their own answers (self-enhancement bias). | The reviewer judges, but I have the final say; the table is built so that I can check every row myself within a minute. |
| (b) Separate reviewer | Anthropic, Demystifying evals | "LLM-as-judge graders should be closely calibrated with human experts". | My replies ("2 wrong because …") are the calibration; recurring errors become rules. |
| (c) Sheldon status | Anthropic, Effective harnesses for long-running agents | Key point: an agent working across many context windows needs "a claude-progress.txt file that keeps a log of what agents have done"; the next session first reads the progress file and the git log. | The Sheldon status is this progress note, in a fixed format and understandable without the chat. |
| (c) Sheldon status | Anthropic, Effective context engineering | Key point: structured notes that the agent regularly writes outside the context window, and compaction (summarising near the context limit), keep long-running work together. | The block is a deliberately brief compaction of the session; Sheldon holds the notes of all projects. |
| (c) Sheldon status | Anthropic, Harness design for long-running apps | Key point: context resets require a structured handoff with state and next steps. | Fixed fields "Stand" (status) and "Nächste Schritte" (next steps). |
| (d) Branch and PR | Anthropic, Building effective agents | For coding agents "human review" remains crucial so that solutions fit the broader requirements; agents can pause at checkpoints for human feedback. | The merge is my checkpoint; the PR bundles the change and the Gegencheck in one place. |
| (d) Branch and PR | Anthropic, Effective harnesses for long-running agents | Key point: commit progress to git with descriptive messages; this makes it possible to revert bad changes. | Small commits on the branch; main stays untouched until I merge. |
| (e) Tests first | Anthropic, Demystifying evals | Key point: coding evals mostly check correctness with unit tests; "eval-driven development" is recommended, i.e. defining the checks before the capability exists. | The tests define in advance what "done" means; I approve them before code is written. |
| (e) Tests first | Anthropic, Building effective agents | "Code solutions are verifiable through automated tests"; agents can use test results as feedback. | A green suite as a condition for ending a turn and for committing (tdd-guard). |
| Form of the skills | Anthropic, Equipping agents with Agent Skills | Key point: a skill is a folder with a `SKILL.md`; name and description are loaded up front and decide when the skill applies; the rest is only read when needed (progressive disclosure). | Gegencheck and Sheldon status are such folders; the description contains the triggers ("prüf", "Sheldon zusammenfassen"). |

## How it differs from ICM/MWP

A related approach is the *Interpretable Context Methodology* (ICM), also called *Model Workspace Protocol* (MWP) in the paper: Van Clief and McDermott, arXiv preprint 2603.16021 (v2 of 2026-03-18), not peer-reviewed, with an [example repository](https://github.com/RinDig/Interpretable-Context-Methodology).

**In common:**
- Context lives with the project, in files, not in an orchestration framework.
- A human checks at fixed points. In ICM, according to the README, every intermediate result of a stage is a file the human can read and edit before the next stage; for us these points are the Gegencheck, the PR and the test approval.

**Different:**
- ICM organises work in stages as numbered folders ("Numbered folders represent stages."). We have no stage folders; the structure is the respective project or repository as it already is.
- In ICM, according to the README, each stage has a contract in its `CONTEXT.md` (what it reads, what it does, what it writes). We have no per-stage contracts but a few rules that apply everywhere, and two fixed output formats.
- ICM is a pattern for workflows within one workspace. Our system connects many projects through one overview (Sheldon) and puts the emphasis on checking rather than on workflow control.

## Limitations

- **No evidence of effectiveness of our own.** What is supported are individual components in other settings. Whether the system as a whole reduces errors I have not measured.
- **Practitioner reports rather than studies.** The six Anthropic texts are guides and experience reports, not peer-reviewed and without controlled comparisons. *Harness design* gives runtime and cost figures from individual runs. Only Huang et al., Dhuliawala et al. and Zheng et al. are peer-reviewed; ICM is a preprint.
- **Transfer is an assessment.**
  - Huang et al. study reasoning tasks, not checking sources.
  - Chain-of-Verification has the model answer its verification questions independently of the draft, but from its own knowledge; our reviewer opens real sources. That is closer to "external feedback" but not the same procedure.
  - In *Effective harnesses* the agent reads its progress note itself. With the Sheldon status, a human carries it into another project.
- **The reviewer is the same model.** A fresh context without the reasoning separates doer and reviewer, but the self-enhancement bias described by Zheng et al. may remain. That is why the human reply comes last.
- **Not supported by the sources:**
  - the specific table format and the limit of 8 claims (a design decision);
  - branches and pull requests as a means of control. The sources recommend git commits and human review; none mentions branches, and PRs only appear in passing (contributing eval tasks as a PR, PR descriptions as task input in SWE-bench);
  - human approval of tests before implementation. *Effective harnesses* does forbid removing or editing tests, but refers to entries in a feature list, not to code tests.
- **ICM only partly read.** The comparison is based on the abstract and the README, not on the full text of the paper.

## Sources

All sources were accessed on 2026-12-09.

| Source | Type |
| --- | --- |
| Erik S., Barry Zhang: [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents). Anthropic, 2024-12-19 | Guide based on customer projects |
| Prithvi Rajasekaran: [Harness design for long-running application development](https://www.anthropic.com/engineering/harness-design-long-running-apps). Anthropic, 2026-03-24 | Practitioner report with individual runs |
| Justin Young: [Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents). Anthropic, 2025-11-26 | Practitioner report |
| Mikaela Grace, Jeremy Hadfield, Rodrigo Olivares, Jiri De Jonghe: [Demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents). Anthropic, 2026-01-09 | Guide |
| Prithvi Rajasekaran, Ethan Dixon, Carly Ryan, Jeremy Hadfield: [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents). Anthropic, 2025-09-29 | Guide |
| Barry Zhang, Keith Lazuka, Mahesh Murag: [Equipping agents for the real world with Agent Skills](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills). Anthropic, 2025-10-16 | Guide |
| Jie Huang et al.: [Large Language Models Cannot Self-Correct Reasoning Yet](https://iclr.cc/virtual/2024/poster/18956). ICLR 2024 | Peer-reviewed conference paper |
| Shehzaad Dhuliawala et al.: [Chain-of-Verification Reduces Hallucination in Large Language Models](https://aclanthology.org/2024.findings-acl.212). Findings of ACL 2024 | Peer-reviewed conference paper |
| Lianmin Zheng et al.: [Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena](https://proceedings.neurips.cc/paper_files/paper/2023/hash/91f18a1287b398d378ef22505bf41832-Abstract.html). NeurIPS 2023, Datasets and Benchmarks Track | Peer-reviewed conference paper |
| Jake Van Clief, David McDermott: [Interpretable Context Methodology: Folder Structure as Agentic Architecture](https://arxiv.org/abs/2603.16021). arXiv, v2 of 2026-03-18; [repository](https://github.com/RinDig/Interpretable-Context-Methodology) | Preprint, not peer-reviewed |
