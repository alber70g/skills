# Skills

A collection of agent skills for Claude Code and other agents, following the [Agent Skills](https://agentskills.io/) spec. Browse and install them with [skills.sh](https://skills.sh/).

- [Skills](#skills)
	- [autoresearch](#autoresearch)
	- [compact-for-task](#compact-for-task)
	- [continue-autonomously](#continue-autonomously)
	- [deepseek-harness-plugin-dev](#deepseek-harness-plugin-dev)
	- [expert-opinion](#expert-opinion)
	- [fsearch](#fsearch)
	- [general-guidelines](#general-guidelines)
	- [harness-2](#harness-2)
	- [linkedin-post-formatter](#linkedin-post-formatter)
	- [new-task-from-ontology](#new-task-from-ontology)
	- [notify-user](#notify-user)
	- [orchestrator](#orchestrator)
	- [review-session](#review-session)
	- [save-and-push](#save-and-push)
	- [turn-based-discovery](#turn-based-discovery)
	- [writing-clearly](#writing-clearly)

Install skills interactively:

```bash
npx skills@latest add alber70g/skills
# you'll be interactively guided to choose skills to install global or locally
bun x skills add alber70g/skills
```

## autoresearch

Autonomous experimentation mode: interviews you, sets up a `.lab/` directory, then explores freely — think, test, reflect — until stopped or a target is hit. Works for any domain where results can be measured.

```bash
npx skills@latest add alber70g/skills --skill autoresearch
```

## compact-for-task

Writes one `/compact` command for the task you name: a Keep list (goal, spec and file paths, decisions, constraints, progress, open questions) and a Drop list (stale logs and test output, abandoned approaches, large file contents). Adds the prompt to run after compaction. Does not start the task or change files.

```bash
npx skills@latest add alber70g/skills --skill compact-for-task
```

## continue-autonomously

Keeps the agent moving without stopping to ask. Sorts decisions into three tiers: trivial (just decide), load-bearing (log to `DECISIONS.md` and proceed), and high-risk (log and stop).

```bash
npx skills@latest add alber70g/skills --skill continue-autonomously
```

## deepseek-harness-plugin-dev

Creates, modifies, debugs and packages DeepSeek Harness (`dsh`) plugins built on Cordis: function plugins, model-callable tools, services, events, configurable plugins and installable bundles. `references/` holds one guide per topic (lifecycle and effects, tools, services, events, composition and HMR, config and packaging, diagnostics), `assets/` holds plugin templates, and `scripts/scaffold.mjs` generates a starting plugin. Requires a DeepSeek Harness checkout or an installed `dsh`.

```bash
npx skills@latest add alber70g/skills --skill deepseek-harness-plugin-dev
```

## expert-opinion

Analyzes a strategy meeting transcript or notes as a senior expert consultant. Names the two visions debated, ranks 3–5 decision criteria, evaluates both against them and gives one recommendation with a confidence level, its biggest risk and the conditions that would flip it.

```bash
npx skills@latest add alber70g/skills --skill expert-opinion
```

## fsearch

Searches local macOS files with the installed FSearch CLI by fuzzy name, path, indexed contents, symbol definition, size, type, or modification age.

```bash
npx skills@latest add alber70g/skills --skill fsearch
```

## general-guidelines

Behavioral guidelines to reduce common LLM coding mistakes, derived from Andrej Karpathy's observations: think before coding, keep it simple, make surgical changes, define verifiable success criteria.

```bash
npx skills@latest add alber70g/skills --skill general-guidelines
```

## harness-2

Improves an agent's execution harness (system prompt, guardrails, memory, tool guidance, skills, scripts, subagents, hooks) around a fixed model, adapted from [Harness²](https://arxiv.org/abs/2610.14224). Per task it runs Propose → Probe → Compose: two editors write candidate harnesses, each runs in a fresh session on the same inputs, and a composer merges the changes the observed runs support. Lessons backed by execution evidence go into an improvement library for later tasks. Commands: `optimize-task`, `resume`, `status`, `library` and `reset`. Evidence stays in an ignored `.harness2/` folder; `scripts/lab.py` handles setup, logging, snapshots and checks that session inputs contain no scores or rubrics.

```bash
npx skills@latest add alber70g/skills --skill harness-2
```

## linkedin-post-formatter

Formats and drafts LinkedIn posts using Unicode bold/italic typography (LinkedIn has no Markdown), visual separators, and engagement-optimized structures.

```bash
npx skills@latest add alber70g/skills --skill linkedin-post-formatter
```

## new-task-from-ontology

Starts a task in a new terminal window with its own agent session, from an ontology repository. Searches the ontology for what is relevant to the task, asks the user the open questions, and writes one goal prompt with context, requirements and acceptance criteria. Uses `/goal` for large tasks; the user chooses `/orchestrator` or `/continue-autonomously`. Picks the launcher and model, shows everything for approval, then opens the window. Launchers, models and terminal command come from `AGENTS.md` or `CLAUDE.md`, not from the skill.

```bash
npx skills@latest add alber70g/skills --skill new-task-from-ontology
```

## notify-user

Speaks local notifications when a task finishes, work is blocked, or your attention is needed. Includes the macOS notifier and Soprano setup under `references/`.

```bash
npx skills@latest add alber70g/skills --skill notify-user
```

## orchestrator

Session mode, started with `/orchestrator`, where the main thread plans and validates while subagents on a cheaper model do research and execution. Follows a research, plan, act, validate loop, and tells you the plan and any changes to it.

```bash
npx skills@latest add alber70g/skills --skill orchestrator
```

## review-session

Reviews a session, started with `/review-session`: traces each user correction, then tunes the skills involved and adds references, examples and evals so the same mistake doesn't repeat. Asks first whether the session ran in Claude Code or Grok; for Claude Code it reads `references/claude-code-sessions.md` for transcript locations and where each fix belongs. `scripts/stats.py` records each review in the project the session worked on (`.review-session/`, git-ignored): skill findings, skill usage and CLAUDE.md or other instruction findings. Before each change plan it reports files tuned in two or more reviews, so a fix that didn't stick gets rewritten instead of patched again.

```bash
npx skills@latest add alber70g/skills --skill review-session
```

## save-and-push

Saves the session state to the project worklog so a new session can continue without the conversation: one block with all open items at the top, session entries newest first. Migrates a worklog that is oldest-first or has open items spread over its entries, after approval, and reports entry and item counts before and after. Then sorts changed files into include, leave out and ask, shows the file list and commit message, and commits and pushes only after the user approves. Project rules in `AGENTS.md` or `CLAUDE.md` win.

```bash
npx skills@latest add alber70g/skills --skill save-and-push
```

## turn-based-discovery

Replaces prose interrogation with structured multiple-choice questions (via the AskUserQuestion tool) to quickly resolve ambiguity when scoping work.

```bash
npx skills@latest add alber70g/skills --skill turn-based-discovery
```

## writing-clearly

Keeps text written for others plain, concrete and verified: descriptive titles, the reason first, exact commands and numbers instead of figures of speech, and nothing stated that wasn't checked. Comes with before/after examples grouped by rule, a feedback loop that adds each caught slip back into the rules, and instructions for making a message sendable, distilling a text and matching earlier emails to a group.

```bash
npx skills@latest add alber70g/skills --skill writing-clearly
```
