---
name: changelog
description: Generate a session changelog entry under docs/changelogs documenting what this session changed and why. Use when asked to document the session's updates, write a changelog, or record session changes.
---

# Session changelog

Write one markdown entry under `docs/changelogs/` capturing what this session changed and — just as important — the reasoning behind each change. The entry is for a future reader (including a future session) who has the diff but not the conversation: preserve the _why_ that only the conversation knows.

## 1. Establish scope

The scope is everything this session changed: uncommitted working-tree changes plus any commits made during the session.

- The conversation is ground truth for **why**: the problem, the diagnosis, decisions made (and rejected alternatives), verification performed.
- The diff is ground truth for **what**: `git status --short` and `git diff HEAD` for uncommitted work; for commits made during the session, diff from the session's starting commit.
- If you're resuming cold and don't know from the conversation which commits belong to the session, ask the user which commits are in scope — don't guess from `git log`.

## 2. Name the file

`docs/changelogs/YYYY-MM-DD-<topic-slug>.md` — today's date plus a short kebab-case slug of the dominant change (e.g. `2026-07-08-session-changes.md`). If an entry with that name already exists (second session same day), extend or vary the slug — never overwrite an existing entry.

## 3. Write the entry

Use this skeleton, dropping sections that don't apply to the change type:

```markdown
# YYYY-MM-DD — <Title>

## Summary

One paragraph: what changed, why, and the files touched.

## Problem <- bug fixes: the user-visible symptom

## Context <- features/refactors: the motivation, instead of Problem

## Root cause <- bug fixes only: the diagnosis, with file references

## Changes and reasoning

Per-file breakdown. For each change, the decision behind it — including
deliberate non-choices ("X was left alone because…"). Code identifiers
in backticks.

## Verification

What was actually run and observed (builds, tests, app runs, captures),
plus any outstanding manual checks that couldn't be automated.

## Tooling <- optional: dev-environment or skill changes
```

The following is one example structure for voice and depth: explanatory prose matching the rest of `docs/`, reasoning over play-by-play, honest about what verification did and didn't cover. Keep terminology consistent with the projects's copy constraints.

## 4. Fact-check before finishing

Re-read the finished entry against the actual diff. Every named API, parameter, file path, and behavior claim must match the code as it exists now — not your memory of it. Fix any drift.

## 5. Update the index

Add a line for the new entry at the **top** of the list in `docs/changelogs/README.md` (newest first):

```markdown
- [<Title>](<filename>.md) — <one-sentence summary>
```

If the README doesn't exist, create it with a one-line header explaining the directory, then the list.
