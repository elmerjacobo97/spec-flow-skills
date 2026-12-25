---
name: spec-close
description: Closes an approved or already-implemented spec — state gate to Implementado and minimal project-memory sync (CLAUDE.md/AGENTS.md/README). Never commits, merges, pushes, or opens PRs; git stays with you.
disable-model-invocation: true
argument-hint: <NN-spec-name>
allowed-tools: Bash(git status:*), Bash(git branch:*), Bash(git log:*), Bash(git diff:*), Bash(cat:*), Bash(ls:*)
---

# /spec-close — Close an implemented spec

**Language:** reply in the language of the user's prose prompt; if invoked with only a command + spec id/slug (no prose), detect and match the language the target spec file is written in (Spanish spec → Spanish, English spec → English). **Never mix languages:** translate every heading, label, and option into that single language. Keep only code, commands, paths, ids, and branch names untouched.

Closes the spec loop after implementation and audit: marks the spec `Implementado` and syncs minimal project memory. That is all. It never commits, merges, deletes branches, pushes, or opens PRs/MRs — all git work stays with you and your own workflow.

## Session context

Working tree:
!`git status --short`

Current branch:
!`git branch --show-current`

Specs available in this folder:
!`ls specs/ 2>/dev/null || echo "The specs/ folder does not exist"`

---

## Instructions

### Phase 1 — Identify the spec

The received argument is: `$ARGUMENTS`

- If it has a value, find the file with the same flexible matching the other skills use: full name (`03-levels-and-highscores`), only the number (`03`), or only the slug (`levels-and-highscores`). If you do not find it, show the available specs and ask for the correct name.
- If it is empty and the current branch is `spec-NN-slug` (or a branch whose id matches the `Ticket` line of exactly one spec), use the matching `specs/NN-slug.md` directly and mention how it was matched in the final report.
- If it is empty and there is no obvious match, list the specs available above and ask which one to close. Stop and wait.

### Phase 2 — State gate

Read the spec's state line, matching by meaning (any language):

| State found                                                    | Action                                                                                                                                   |
| -------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Already means "Implemented" (`Implementado`, `Implemented`, …) | Do not rewrite it. Note "already Implemented" and continue (memory sync may still apply).                                                |
| Means "Approved" (`Aprobado`, `Approved`, …)                   | Change it to the Implemented equivalent **using the file's own label and language** (`**Estado:** Implementado` / `**Status:** Implemented`). |
| Anything else (Draft, In review, Obsolete, unrecognized)       | **Refuse to close.** Show the state found; only approved or already-implemented specs can be closed. Do not edit anything.               |

### Phase 3 — Sync project memory

1. Find the project-memory file (first hit: `CLAUDE.md`, `AGENTS.md`, `GEMINI.md`, `README.md`). If that file only imports another one (a line like `@AGENTS.md`), the imported file is the real memory: read and edit that one, never the pointer.
2. Extract only facts **this** spec introduced: new dependencies, new modules/directories, new commands/scripts, changed conventions. Keep the file thin — never rewrite, never turn it into a changelog, never add prose rules that belong in a linter or `docs/CODING_STANDARDS.md`. If `GLOSSARY.md` already exists and this spec settled a canonical domain term, include a 1-line glossary edit.
3. Compute minimal `old → new` lines to apply in Phase 4, or explicitly report no update needed.

### Phase 4 — Apply

Invoking `/spec-close` is the approval: do not ask for confirmation and do not show a preview first. Apply the state edit (`Aprobado` → `Implementado`) and the minimal memory edits from Phase 3. Nothing else.

No phase narration: the first visible output is the compact report below (never wrap it in a code fence; translate headings and labels to the response language; list files as sub-bullets):

### Closed `specs/NN-slug.md` — `<previous state>` → `<new state>`

- **Memory:** `<CLAUDE.md — N edits>` *(or: no changes / no memory file found)*
  - `<edit 1, one line>`

Then state that nothing was committed. Leave the git work to the user: the spec, memory, and implementation files are pending in the working tree, ready to commit, merge, or open a PR/MR with their own workflow. If the run hit environment friction, mention `/spec-retro` as an optional follow-up.

---

## Hard rules

- **Never run any git write command** — no `add`, `commit`, `merge`, `checkout`, `branch -d`, `push`, and no PR/MR. Git stays with the user.
- **Never edit code, tests, or other specs.** Only the state line of the target spec and approved memory files.
- **Memory edits are minimal and factual.** Never rewrite, never add a changelog, never create new sections without approval.
- **Never edit the state line outside the gate in Phase 2.**
- **No confirmation prompts.** Invoking the skill is the approval; the only stops are the refusals in Phase 1 and Phase 2.
- **No phase narration.** The first visible output is the Phase 4 report.

## Summary of expected behavior

```
/spec-close 03-levels-and-highscores   (state: Aprobado)

  Phase 1–3  →  Finds spec, validates state, computes minimal memory edits
  Phase 4    →  Applies state + memory edits and reports; leaves git to the user. No git writes.

/spec-close 05-draft-feature   (state: Borrador)

  Phase 2    →  Refuses: only approved or already-implemented specs can be closed
```
