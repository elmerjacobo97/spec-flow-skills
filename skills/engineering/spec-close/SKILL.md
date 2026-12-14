---
name: spec-close
description: Closes an approved or already-implemented spec — state gate to Implementado, a minimal sync of the project memory (CLAUDE.md/AGENTS.md) when the change added dependencies, modules, or commands, a commit of the pending changes attributable to the spec, then CloseMode follows — local merge plus branch deletion, or commit only for the MR with a later post-merge cleanup. It never pushes.
disable-model-invocation: true
argument-hint: <NN-spec-name>
allowed-tools: Bash(git status:*), Bash(git branch:*), Bash(git checkout:*), Bash(git symbolic-ref:*), Bash(git add:*), Bash(git commit:*), Bash(git merge:*), Bash(git pull:*), Bash(git log:*), Bash(git diff:*), Bash(cat:*), Bash(ls:*)
---

# /spec-close — Close an implemented spec

**Language:** reply in the language of the user's prose prompt; if invoked with only a command + spec id/slug (no prose), detect and match the language the target spec file is written in (Spanish spec → Spanish, English spec → English). **Never mix languages:** translate every heading, label, and option into that single language. Keep only code, commands, paths, ids, and branch names untouched.

Closes the loop after implementation and audit: marks the spec `Implementado`, commits what is still pending, and follows `CloseMode` — a local merge with branch deletion, or a commit that keeps the branch alive for the MR. Publishing is never part of this skill.

## Session context

Working tree:
!`git status --short`

Current branch:
!`git branch --show-current`

Default branch:
!`git symbolic-ref --short refs/remotes/origin/HEAD 2>/dev/null || echo "unknown"`

Specs available in this folder:
!`ls specs/ 2>/dev/null || echo "The specs/ folder does not exist"`

Close-mode config:
!`cat specs/.spec-config.yml 2>/dev/null || echo "No config file: CloseMode missing (ask in the confirmation)"`

---

## Instructions

### Phase 1 — Identify the spec

The received argument is: `$ARGUMENTS`

- If it has a value, find the file with the same flexible matching the other skills use: full name (`03-levels-and-highscores`), only the number (`03`), or only the slug (`levels-and-highscores`). If you do not find it, show the available specs and ask for the correct name.
- If it is empty and the current branch is `spec-NN-slug` (or a branch whose id matches the `Ticket` line of exactly one spec), propose the matching `specs/NN-slug.md` and ask for one confirmation before continuing.
- If it is empty and there is no obvious match, list the specs available above and ask which one to close. Stop and wait.

### Phase 2 — State gate

Read the spec's state line, matching by meaning (any language):

| State found                                                   | Action                                                                                                                          |
| ------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| Already means "Implemented" (`Implementado`, `Implemented`, …) | Do not rewrite it. Note "already Implemented" and continue.                                                                     |
| Means "Approved" (`Aprobado`, `Approved`, …)                   | Change it to the Implemented equivalent **using the file's own label and language** (`**Estado:** Implementado` / `**Status:** Implemented`) as part of the close commit. |
| Anything else (Draft, In review, Obsolete, unrecognized)      | **Refuse to close.** Show the state found; only approved or already-implemented specs can be closed. Do not commit, merge, or delete. |

### Phase 3 — Resolve the close mode

Read `CloseMode` from the config shown in the session context:

- `local` → commit, merge into the default branch, delete the local branch. The personal-project flow.
- `pr` (accept `mr`, `MR`, `PR`) → commit and stop: the branch stays alive for a pull/merge request; no merge, no deletion.
- Missing or unrecognized → the mode is a **decision**, not a confirmation: ask it as the single question of Phase 6, with the interactive question tool when available. Never assume a mode.

**The project's rule wins.** Read the project-memory file (first hit of `CLAUDE.md`, `AGENTS.md`, `GEMINI.md`, `README.md`). If it says the workflow is PR-based (e.g. `Git workflow: review` or `full`, or "never push or merge directly into <base>"), the mode is `pr` and the local merge is not offered, even when `specs/.spec-config.yml` says `local`; say that the project rule overrides the config. The memory file's `Base branch:` is the default branch, ahead of the `origin/HEAD` detection.

### Phase 4 — Classify the pending changes

Run `git status --short`, then read the diff of every pending file and sort them:

1. **Files the agent touched in this conversation** — the implementation or fixes that happened here. They enter the commit.
2. **Files of the spec being closed** — `specs/NN-slug.md` (the file read in Phase 2) and its companion `specs/NN-slug.brief.md` when it exists. They always enter the commit without asking: the spec file carries the state change from Phase 2 and the brief shares its number. Files of another spec do not fall in this bucket.
3. **Attributable changes** — pending files whose path or diff matches this spec's plan, its decisions, or their fallout (migration churn included). They enter the commit; report only their count, never a per-file question.
4. **Unattributable changes** — a dependency the human added, a manual edit, anything the diff does not connect to this spec. They stay **out of the commit** by default and appear under `Not included:` in the confirmation. Never revert or delete one.

If you have no reliable run list (a different session, context compaction, manual work), bucket 1 is empty: attribute each pending file by reviewing its diff against the spec. A file whose diff does not clearly match is unattributable — never guess it in. If the human wants to approve file by file, they will say so; only then ask per file.

### Phase 5 — Sync project memory

The close is the last moment the implementation facts are fresh. Check whether the project-memory file still describes the project accurately, and propose the minimum needed.

1. **Find the memory file**, first hit in this order: `CLAUDE.md`, `AGENTS.md`, `GEMINI.md`, `README.md`. If none exists, report `Memory: no memory file found — skipped` and move on.
2. **Extract the facts this spec introduced** from the spec itself (`## Data model`, `## Decisions`) and from the pending diff: new dependencies, new modules or directories, new commands or scripts, changed conventions. Only facts introduced by **this** spec — no general cleanup, no rewriting for style, and no prose rules that belong in a linter or `CODING_STANDARDS.md` (keep the project-memory file thin). If `GLOSSARY.md` already exists and this spec settled a new canonical domain term, include a 1-line glossary edit too.
3. **Evaluate always** and be explicit about the outcome:
   - Nothing relevant: `Memory: no update needed — this change adds no dependencies, modules, or commands.` Continue with no edit.
   - Relevant facts: prepare **minimal edits** in the memory file's own language and format, and show them in the confirmation as `old → new` pairs, one line per edit. Never regenerate the file, never turn it into a changelog.
4. **Section placement:** use an existing section that fits. If no section fits, ask before creating one; never invent structure without approval.
5. Approved memory edits become part of the close commit (Phase 7), staged with the other approved paths.

### Phase 6 — One confirmation, one question

No phase narration, no progress prelude: the first visible output is the compact Markdown block below (never wrap it in a code fence; translate headings and labels to the response language; list `Not included` files as bullet points when present):

### Close `specs/NN-slug.md` — `<current state>` → `<new state>`

- **Branch:** `<current branch>` → `<default branch>`
- **Commit:** `feat(<scope>): <objective from the spec>`
- **Files:** `<N>` pending — spec + code attributable to this spec
- **Risk:** `<two-way | one-way>` door · blast radius: `<low | medium | high>` (<affected consumers/surfaces>)
- **Memory:** `<CLAUDE.md — N edits>` *(or: no changes / no memory file found)*
  - `<edit 1, one line>`
  - `<edit 2>`
- **Not included:** *(list as sub-bullets when present, or `none`)*
  - `<path>`

---

Compute `Risk:` from the actual diff: `one-way` for destructive/irreversible changes (schema drops, data migrations, public contract breaks), `two-way` for easily revertible changes; blast radius names what breaks if this goes wrong.

**Commit scope.** Use the project's commit format from the memory file when it defines one (e.g. Conventional Commits with the task id as scope: `feat(S1-11): ...`). Find the id in this order: the spec's `Ticket` header line → parsed from the current branch name with the project's branch pattern → ask in the single question below. With no project convention, the scope is `spec-NN-slug`. This skill makes one commit and follows the project's commit *format* only; if the project asks for several commits per task (e.g. one per purpose), that grouping stays with the human or the project's own git-workflow tooling.

Then the single question, in plain chat and in the user's language: a numbered list, one line per choice saying what it does to the repo, the recommendation first, and "or tell me something else". If the agent has a selection tool it may be used with the same content; it is never required. Option names are plain words, not config keys.

- `CloseMode` missing or unrecognized: `1. Commit and merge into <default branch> locally; the branch is deleted, nothing is pushed`, `2. Commit only; the branch stays for the pull request`, `3. Cancel`.
- `CloseMode` set: `1.` the configured mode in the same words, marked `(Recommended)`, `2.` the other mode, `3. Cancel`.

The answer is the approval: choosing 1 or 2 (by number, by words, or any clear equivalent) runs Phases 7–8; cancel or an unclear answer stops. No yes/no prompt and no second confirmation.

Never change the case of an id or branch name taken from the `Ticket` line or the project's pattern (`S1-11` stays `S1-11`); only the slug is lowercase.

Unattributable files stay out and are listed on the `Not included:` line; the human can ask for `diff <path>` or to include one in chat before answering.

### Phase 7 — Commit

Stage the paths selected in Phase 4 (buckets 1–3) plus the approved memory edits with `git add <path> …` — never `git add -A`. Commit with the proposed message (`feat(<scope>): <objective>`, scope as resolved in Phase 6), including the state change when it applies. If the tree is clean, skip the commit and say so.

### Phase 8 — Finish according to the mode

- **`local`:** if the current branch **is** the default branch, there is nothing to merge — skip both merge and deletion. Otherwise `git checkout <default branch>` then `git merge <branch>` (fast-forward when possible). On any conflict: stop, report the conflicting files, leave the repository on the default branch, and never resolve the conflict or force anything by yourself. Then delete the local branch: `git branch -d <branch>` (safe delete; it refuses unmerged branches). If the branch is a ticket branch (`feat/…`, `fix/…` — anything that is not `spec-NN-slug`), ask before deleting it. If `-d` fails, report why and stop. **Never use `-D`.**
- **`pr`:** do not merge, do not delete. Close with clean Markdown (translate labels to the response language) and a copyable ` ```bash ` block for the human's next commands:

  ### ✅ Committed on `<branch>` — branch kept for the MR

  **Next (yours — I never push):**

  ```bash
  git push -u origin <branch>
  ```

  - Open the MR → `<default branch>` *(or ask your project's git-workflow skill to open it)*
  - After the MR is merged, run `/spec-close` again (or say "cleanup the spec branch") to run `git checkout <default branch>` → `git pull` → `git branch -d <branch>`.

  Include a 3-line PR summary hint right below if helpful (smallest visual/file tree + before/after test or UI evidence + the **Risk** line above).

State plainly which of the two happened: in `local` mode, the branch was merged locally and deleted and **nothing was pushed**; in `pr` mode, only the commit happened and the branch is waiting for the MR. In both modes, publishing is the human's (`git push`), and the spec is now marked Implemented when that change was applied. If the run hit environment friction (flaky checks, unclear repo docs, repeated mistakes), mention `/spec-retro` as an optional follow-up.

### Post-merge cleanup (pr mode)

If the spec is already implemented and its branch still exists after the MR was merged, the same command performs the cleanup instead of a new close:

1. **Verify the merge landed in the default branch:** `git branch --merged <default>` lists the branch, or the branch's commits appear in `git log <default> --oneline`. If it is not merged, refuse: say so and stop. Never delete a branch whose work is not in the default branch yet.
2. `git checkout <default branch>` then `git pull` (this brings the merged MR into the local default branch). If the pull fails or produces conflicts, stop and report.
3. `git branch -d <branch>` — ask first if it is a ticket branch; never `-D`.
4. The **remote** branch is not touched: remind the human to delete it from the MR interface or by hand. `git push origin --delete` is theirs to run, never yours.

---

## Hard rules

- **Never `git push` or touch a remote** — including remote branch deletion. Publishing always stays with the human.
- **Never `-D`.** Safe delete only; if it refuses, report why.
- **Never revert or delete a file.** Unattributable changes stay out of the commit by default; nothing is ever reverted or removed.
- **No phase narration.** Never open with "Phase 1–5 done", "spec found", "gate passed", or a checklist of what was just reviewed. The first visible output is the Phase 6 block.
- **The mode question is the only question.** The numbered answer is the whole approval; unattributable files stay out unless the human asks otherwise in chat.
- **Memory edits are minimal and factual.** Only facts this spec introduced, in the file's existing language and format; never a rewrite, never a changelog, never a new section without approval.
- **Never edit the state line outside the gate in Phase 2.**
- **Checkboxes are claims; this skill does not re-audit.** If the human wants verification first, that is `/spec-verify`.
- **No push, no remote, no conflict resolution on your own.**

## Summary of expected behavior

```
/spec-close 03-levels-and-highscores   (state: Aprobado, CloseMode: local)

  Phase 1  →  Finds specs/03-levels-and-highscores.md
  Phase 2  →  State gate: Aprobado → Implementado
  Phase 3  →  CloseMode: local
  Phase 4  →  Attributes every pending change: spec files + attributable code go in; unattributable stays out
  Phase 5  →  Memory sync: checks CLAUDE.md/AGENTS.md → no update needed, or minimal old → new edits
  Phase 6  →  One compact block + one plain-chat question: 1) merge locally  2) commit only for the PR  3) cancel
  Phase 7  →  Commit feat(spec-03-levels-and-highscores): <objective>
  Phase 8  →  Merge into main (no push), delete local branch spec-03-levels-and-highscores

/spec-close 06-new-thing   (state: Aprobado, CloseMode: missing)

  Phase 6  →  Same block, then the same three options — no mode assumed

/spec-close 04-payments   (state: Aprobado, CloseMode: pr)

  Phase 8  →  Commit only; branch kept for the MR
              Output: git push -u origin spec-04-payments + open the MR (human does both)
              Later: /spec-close 04-payments again → git pull + git branch -d

/spec-close 05-draft-feature   (state: Borrador)

  Phase 2  →  Refuses: only approved or already-implemented specs can be closed
```
