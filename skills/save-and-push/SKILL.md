---
name: save-and-push
description: Save the session state to the project worklog (newest entry first, open items in one block at the top) so a new session can continue without this conversation, then commit and push after the user approves. Use when the user says "save and push", "sla op en push", "wrap up", "leg vast", or wants to end or hand over a session.
---

# Save and push

Goal: a new session that reads only the top of the worklog knows what is open and where to continue.

Project rules in AGENTS.md or CLAUDE.md win over this skill: language, file locations, commit rules,
attribution. Write the worklog in the language the project uses.

## 1. Find the worklog

- Use `worklog.md` or `WORKLOG.md` in the repository root. If there is none, create `WORKLOG.md`.
- Required layout:
  1. Title.
  2. One block with all open items ("Open items" / "Lopende zaken"), grouped by topic.
  3. Session entries, newest first, each `## YYYY-MM-DD: topic`.

## 2. Migrate if the layout differs (once)

Migrate when entries are oldest-first, or open items are spread over the entries.

1. Tell the user what will change and wait for approval.
2. Reverse the entry order. Do not edit the text of old entries, except step 3.
3. Move every unchecked `- [ ]` item to the top block. Merge duplicates. Drop an item only when a later entry
   shows it is done or cancelled, and list each dropped item with that reason. Remove the per-entry lists
   that are now empty.
4. Check: the number of entries is the same before and after, and every unchecked item from before is either
   in the top block or in the dropped list. Report both counts.
5. If the project instructions tell agents to read the worklog, change that line to: read the open-items
   block and the newest entries.

## 3. Save

- Add one entry directly below the open-items block: what was done, what was established (with source file
  or who said it), decisions, files created or changed. State what is unverified. No narrative.
- Update the open-items block: remove what is done, add what is new. Each item stands alone: what, which
  file, deadline if any. Put the item to pick up first at the top.
- If the project keeps topic memory files, update those the session touched.
- Anything that exists only in this conversation and is needed later goes into a file now.

## 4. Choose what to commit

Run `git status`. Sort every changed or untracked path:

- Include: files this session created or changed for its task, and the worklog.
- Leave out: changes that were already there before the session and are unrelated.
- Ask, with a recommendation per path, when unsure. Recommend `.gitignore` for generated indexes, caches and
  tool output; recommend leaving out, pending a decision, any file over 5 MB and anything that looks like a
  secret.

## 5. Approve, commit, push

1. Show: files to commit, files left out and why, the commit message, branch and remote, and how many earlier
   commits the push will also send.
2. Wait for the user's approval. Invoking the skill is not approval.
3. Commit and push. No force push. Follow the project's attribution rules.
4. If the push fails, report the exact error and stop.

## 6. Report

Commit hash, whether the push succeeded, what was left out, and the first open item for the next session.
