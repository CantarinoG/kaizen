---
name: kaizen
description: Suggest N improvements for the current project, let the user tick which to implement, implement them, and remember the decisions so ideas are not repeated.
argument-hint: "[N] [focus]"
disable-model-invocation: true
---

# Kaizen

Arguments: `$ARGUMENTS`

The first integer is N, the number of suggestions (default 5, maximum 16; if
asked for more, use 16 and say so). Any other words are the focus, such as
`security` or `ux`.

## 1. Prepare

- Read `.kaizen/ledger.md` at the project root, if it exists.
- In a git repository, also read the ledger on every branch not yet merged into
  the current one, or decisions from earlier runs are missed. From the project
  root:

  ```bash
  git for-each-ref --no-merged HEAD --format='%(refname)' refs/heads refs/remotes |
  while read -r ref; do git show "$ref:./.kaizen/ledger.md" 2>/dev/null; done
  ```

  Combine all of them for filtering. Where they disagree about an idea,
  `implemented` or `rejected` from any file beats `deferred` or `failed`,
  because the latter are older, undecided states. For any other disagreement,
  the current file wins.
- Find the user's git workflow in their instructions (CLAUDE.md, AGENTS.md,
  CONTRIBUTING, or what they said in this session).
- If the project is a git repository with uncommitted changes, ask the user how
  to handle them before going further. Never mix their work into yours. Changes
  to `.kaizen/ledger.md` alone are expected: keep them and carry on.

## 2. Analyze with a clean context

Start a **new** `general-purpose` agent (never a fork: it must not inherit this
conversation). Give it the text of [analyst.md](analyst.md) with these filled in:
project root, N, focus, and the combined ledger contents.

Do not add your own opinions about the project to its prompt.

Check the result against the ledger and drop anything that repeats an
implemented or rejected entry, even if worded differently. Do not replace
dropped items with filler. If nothing is left, say so and stop.

## 3. Let the user choose

First print the numbered suggestions in full: title, what and why, evidence,
impact, effort.

Then ask with `AskUserQuestion`, `multiSelect: true`:

**Question set A: "Which should I implement now?"**
One option per suggestion, labelled `<number>. <short title>`. Each question
holds 2 to 4 options and each call at most 4 questions, so split the list
evenly (5 becomes 3 + 2; never leave a question with 1 option).

**Question set B: "Which of the others should never be suggested again?"**
Only the unticked suggestions, same splitting. Tell the user they can type a
reason in "Other", for example `3: too complex for this project`.

With only one item to ask about, use a single-select question instead
(set A and B combined: Implement / Not now / Never).

Ticked in A: implement. Ticked in B: `rejected`. Everything else: `deferred`.
No answer is never a rejection. If the user dismisses the questions, mark
everything `deferred`, save the ledger and stop.

## 4. Implement

Implement accepted items immediately, one at a time, without asking for another
approval. After each, run the project's tests, linter or build, whichever exist.
If there are none, verify the behaviour directly and say how.

If an item breaks checks you cannot fix, or turns out far bigger than its
estimate, undo only that item's changes, mark it `failed` with the reason, and
continue with the next.

### Git

Follow the user's git workflow if there is one. It overrides what follows.

Otherwise, in a git repository:

- Create one branch for the run: `kaizen/YYYY-MM-DD` (add `-2`, `-3` if taken).
- After each successful item, `git add` its files as a checkpoint, so a later
  failed item can be undone without losing earlier ones.
- When all items are done, make a single commit listing them, including the
  ledger. Do not push, open a PR or merge.
- If nothing was implemented, commit nothing: create no branch (or delete the
  empty one and return to the starting branch) and leave the ledger uncommitted
  in the working tree. Never commit on the branch you started from.

Outside a git repository, just edit the files. Do not run `git init`.

## 5. Record

Write every suggestion from this run to `.kaizen/ledger.md`, creating it if
needed, and commit it as the git rules above say. Save it even if nothing was
accepted.

Also copy in any `rejected` lines found only on other branches, so they survive
if those branches are deleted. If the current file has that idea as deferred or
failed, move its line to Rejected. Do not copy their other lines: that work may
never be merged.

```markdown
# Kaizen ledger

## Implemented
- 2026-01-31 | Validate config on startup | src/config.py

## Rejected
- 2026-01-31 | Add a plugin system | reason: too complex for this project

## Deferred
- 2026-01-31 | Cache API responses

## Failed
- 2026-01-31 | Move to async I/O | reason: client library is sync only
```

One line per idea, with a title specific enough to recognise it when reworded.
If a deferred or failed idea is later implemented or rejected, move its line
instead of adding a second one.

## 6. Report

Say what was implemented, how it was checked, what failed and why, and where the
changes are (branch, commit or PR).
