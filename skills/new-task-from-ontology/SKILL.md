---
name: new-task-from-ontology
description: Start a new task in a new terminal window with its own agent session, briefed from the user's ontology repository. Finds what the ontology knows about the task, asks the user the open questions, writes one complete goal prompt, picks the launcher and model, and opens the window. Use when the user, working in an ontology repository, says "new task", "start a session for", "open a terminal for", "nieuwe taak", "start dit in een nieuw venster", or runs /new-task-from-ontology.
argument-hint: <task description>
---

# New task from ontology

The task is: $ARGUMENTS

Goal: a new session in another terminal window can do the task without this conversation. Everything it
needs is in its first prompt or in files that prompt names.

Run this from the ontology repository. Project rules in AGENTS.md or CLAUDE.md win over this skill.

## 1. Read the local setup

Find these in CLAUDE.md or AGENTS.md (global and project). If one is missing, ask the user and offer to add
it there; do not guess.

- **Launchers**: the command per launcher, the models it can start, and which kind of task goes to which.
- **Terminal**: how to open a new window and run a command in it (app, shell syntax).
- **Ontology entry points**: which files to read first (for example an ongoing-affairs file and a README).

## 2. Gather context from the ontology

1. Read the entry points. Then search the ontology for the task's people, organisations, projects,
   repositories, decisions and ongoing affairs.
2. Find the working directory: the project's repository or folder. Read its AGENTS.md / CLAUDE.md and
   worklog head, so the prompt does not repeat or contradict them.
3. Keep facts with their source (`file:path`). Mark anything inferred as inferred.
4. Tell the user in a few lines what applies: related ongoing affairs, earlier decisions, deadlines.

## 3. Ask the open questions

Ask once, numbered and closed, all in one message. Turn every assumption into a question. Cover at least:

1. Scope: what is in and what is out.
2. Done: how the user will check that the task is finished.
3. Working directory, if step 2 did not settle it.
4. Constraints: deadline, budget, tools or materials that must or must not be used.
5. Mode: `/orchestrator` or `/continue-autonomously`. The user chooses; never pick one yourself.

Ask follow-up questions until nothing material is open.

## 4. Write the goal prompt

One prompt, in the language of the target project. Sections:

- **Goal**: one or two sentences.
- **Context**: the ontology facts from step 2, with sources.
- **Requirements and constraints**: from the answers in step 3.
- **Done when**: checkable acceptance criteria.
- **Files**: paths to read first, including attachments.
- **Open questions**: what the new session must ask before it builds.

**Large task**: more than one session of work, several deliverables, or several phases. Then the prompt
starts with the agent's built-in `/goal` command followed by the goal and the done criteria, and names the
chosen mode as the way of working. Use `/goal` only for such a task. Otherwise the prompt starts with the
chosen mode's slash command.

Attachments (images, sketches, documents) go into the working directory first, at a path the prompt names.
Temporary or chat-only files are not reachable from the new session.

## 5. Pick launcher and model

Apply the routing from step 1 to the task. Say which launcher and model you chose and why, in one line.

If the setup names a separate model for executor sub-agents (for example on long tasks), put that model
in the prompt as the one to use for sub-agents.

## 6. Approve and launch

1. Show the user: working directory, launcher, model, mode, and the full prompt.
2. Wait for approval. Invoking the skill is not approval.
3. Write the prompt to a file in the working directory or a durable temporary location, and start the
   launcher in a new terminal window with that file's contents as the first prompt.
4. Report what was launched and where the prompt file is. You cannot see the new window: say that its
   start-up is not checked.

## 7. Update the ontology

If the task is a new ongoing affair, project or decision, record it in the ontology following its
AGENTS.md (for example a line in the ongoing-affairs file with the next step). Task progress does not go
there.
