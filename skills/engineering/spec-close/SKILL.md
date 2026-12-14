---
name: spec-close
description: Closes an approved or already-implemented spec — state gate to Implementado, minimal project-memory sync (CLAUDE.md/AGENTS.md), merge-danger check, separate commits grouped by purpose (never one mega-commit), and optional local merge. Never pushes or opens PRs.
disable-model-invocation: true
argument-hint: <NN-spec-name>
allowed-tools: Bash(git status:*), Bash(git branch:*), Bash(git checkout:*), Bash(git symbolic-ref:*), Bash(git add:*), Bash(git commit:*), Bash(git merge:*), Bash(git log:*), Bash(git diff:*), Bash(cat:*), Bash(ls:*)
---

# /spec-close — Close an implemented spec

**Language:** reply in the language of the user's prose prompt; if invoked with only a command + spec id/slug (no prose), detect and match the language the target spec file is written in (Spanish spec → Spanish, English spec → English). **Never mix languages:** translate every heading, label, and option into that single language. Keep only code, commands, paths, ids, and branch names untouched.

Closes the spec loop after implementation and audit: marks the spec `Implementado`, syncs minimal project memory, groups pending changes into **separate commits by purpose**, and optionally merges locally into the default branch. It never pushes, opens PRs/MRs, or touches remotes — publishing and PR workflows belong to your git tooling (e.g. `/git-flow`).

## Session context

Working tree:
!`git status --short`

Current branch:
!`git branch --show-current`

Default branch:
!`git symbolic-ref --short refs/remotes/origin/HEAD 2>/dev/null || echo "unknown"`

Specs available in this folder:
!`ls specs/ 2>/dev/null || echo "The specs/ folder does not exist"`

---

## Instructions

### Phase 1 — Identify the spec

The received argument is: `$ARGUMENTS`

- If it has a value, find the file with the same flexible matching the other skills use: full name (`03-levels-and-highscores`), only the number (`03`), or only the slug (`levels-and-highscores`). If you do not find it, show the available specs and ask for the correct name.
- If it is empty and the current branch is `spec-NN-slug` (or a branch whose id matches the `Ticket` line of exactly one spec), propose the matching `specs/NN-slug.md` and ask for one confirmation before continuing.
- If it is empty and there is no obvious match, list the specs available above and ask which one to close. Stop and wait.

### Phase 2 — State gate

Read the spec's state line, matching by meaning (any language):

| State found                                                    | Action                                                                                                                                   |
| -------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Already means "Implemented" (`Implementado`, `Implemented`, …) | Do not rewrite it. Note "already Implemented" and continue.                                                                              |
| Means "Approved" (`Aprobado`, `Approved`, …)                   | Change it to the Implemented equivalent **using the file's own label and language** (`**Estado:** Implementado` / `**Status:** Implemented`). |
| Anything else (Draft, In review, Obsolete, unrecognized)       | **Refuse to close.** Show the state found; only approved or already-implemented specs can be closed. Do not edit, commit, or merge.       |

### Phase 3 — Classify and group pending changes

Run `git status --short` and read the diff of pending files:

1. **Attributable changes** (included):
   - Files the agent touched in this conversation.
   - The spec being closed (`specs/NN-slug.md` and its companion `specs/NN-slug.brief.md` if present).
   - Pending files whose path or diff clearly matches this spec's plan or decisions.
2. **Unattributable changes** (excluded by default):
   - Manual edits, unrelated dependencies, or anything not clearly connected to this spec. Keep them out of every commit and list them under **Not included**. Never revert or delete them.

**Group attributable files into separate commits by purpose (never one commit for everything):**

- **Feature / fix group** (`feat(<scope>): ...` or `fix(<scope>): ...`): implementation code + the tests that cover it.
- **Docs / spec group** (`docs(spec-NN-slug): ...`): `specs/NN-slug.md` (with `Implementado`), its `.brief.md` if present, and any approved edits to `CLAUDE.md`/`AGENTS.md`/`GLOSSARY.md`.
- **Tooling / config group** (`chore(<scope>): ...`): config, scripts, or build files if any changed.
- Skip any empty group (e.g. if code was already committed group-by-group during `/spec-impl`, only the `docs` group remains).

**Commit scope:** use the project's commit format from `CLAUDE.md`/`AGENTS.md` when defined (using the spec's `Ticket` id when present, preserving its exact casing); otherwise use `spec-NN-slug`.

### Phase 4 — Sync project memory

1. Find the project-memory file (first hit: `CLAUDE.md`, `AGENTS.md`, `GEMINI.md`, `README.md`). Also check if `Base branch:` or a PR-only rule (`Git workflow: review` / `full`, or "never merge directly into `<base>`") is declared there.
2. Extract only facts **this** spec introduced: new dependencies, new modules/directories, new commands/scripts, changed conventions. Keep the file thin — never rewrite, never turn it into a changelog, never add prose rules that belong in a linter or `docs/CODING_STANDARDS.md`. If `GLOSSARY.md` already exists and this spec settled a canonical domain term, include a 1-line glossary edit.
3. Show minimal `old → new` lines in Phase 5, or explicitly report no update needed.

### Phase 5 — One confirmation, one question

No phase narration, no progress prelude: the first visible output is the compact Markdown block below (never wrap it in a code fence; translate headings and labels to the response language; list files as sub-bullets):

### Close `specs/NN-slug.md` — `<current state>` → `<new state>`

- **Branch:** `<current branch>` → `<default branch>`
- **Planned commits:**
  1. `feat(<scope>): <short description>`
     - `<path>`
  2. `docs(spec-NN-slug): mark spec implemented and sync memory`
     - `specs/NN-slug.md`
     - `CLAUDE.md` *(if edited)*
- **Risk:** `<two-way | one-way>` door · blast radius: `<low | medium | high>` (<affected consumers/surfaces>)
- **Memory:** `<CLAUDE.md — N edits>` *(or: no changes / no memory file found)*
  - `<edit 1, one line>`
- **Not included:** *(sub-bullets when present, or `none`)*
  - `<path>`

---

Compute **Risk** from the actual diff: `one-way` for destructive/irreversible changes (schema drops, data migrations, public contract breaks), `two-way` for easily revertible changes.

Then ask **one numbered question** in plain chat in the user's language (omit option 1 if the project's memory file forbids local merges into `<default branch>`):

1. **Commit grouped by purpose + merge locally into `<default branch>`** (deletes local branch with `-d`, nothing pushed)
2. **Close spec & update memory only — no commit, no merge** (leaves git to `/git-flow` or your PR workflow)
3. **Commit grouped by purpose on `<current branch>` only** (no merge)
4. **Cancel**

The answer is the approval: apply the spec state edit (`Aprobado` → `Implementado`) and approved memory edits, then execute only what was chosen.

### Phase 6 — Execute chosen action

- **Option 2 (spec & memory only):** apply the state edit and approved memory edits, stop, and tell the user the tree is ready for `/git-flow` or their git workflow.
- **Options 1 & 3 (grouped commits):** stage each commit group separately with `git add <path> …` (never `git add -A`) and commit one group at a time. Skip if the tree is clean.
- **Option 1 (local merge):** if already on `<default branch>`, skip merge and deletion. Otherwise `git checkout <default branch>` → `git merge <branch>` (fast-forward when possible). On any conflict: stop, report the conflicting files, leave the repo on `<default branch>`, and never resolve conflicts on your own. Then `git branch -d <branch>` (ask first if it is a ticket branch; **never use `-D`**).

State plainly what happened and remind the user that nothing was pushed. If the run hit environment friction, mention `/spec-retro` as an optional follow-up.

---

## Hard rules

- **Never `git push`, open a PR/MR, or touch any remote.** Git publishing belongs to the human or `/git-flow`.
- **Never one commit for everything.** Group commits by purpose (`feat`/`fix` + tests vs. `docs` vs. `chore`).
- **Never `-D`.** Safe delete (`git branch -d`) only.
- **Never revert or delete a file.** Unattributable changes stay untouched outside every commit.
- **No phase narration.** The first visible output is the Phase 5 block.
- **Memory edits are minimal and factual.** Never rewrite, never add a changelog, never create new sections without approval.
- **Never edit the state line outside the gate in Phase 2.**
- **No conflict resolution on your own.**

## Summary of expected behavior

```
/spec-close 03-levels-and-highscores   (state: Aprobado)

  Phase 1–4  →  Finds spec, validates state, groups attributable files by purpose, checks memory sync
  Phase 5    →  Compact Markdown preview (planned commits, Risk, Memory, Not included) + 1 question:
                1) grouped commits + local merge  2) spec & memory only (for /git-flow)  3) grouped commits only  4) cancel
  Phase 6    →  Executes chosen option; never pushes or opens PRs

/spec-close 05-draft-feature   (state: Borrador)

  Phase 2    →  Refuses: only approved or already-implemented specs can be closed
```
