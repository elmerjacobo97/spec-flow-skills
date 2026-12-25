---
name: spec-impl
description: Implements an approved spec group by group. Validates that the state means "Approved" (in any language), resolves the git branch (reuses the ticket work branch when one is active, otherwise follows the project's branch convention, otherwise creates spec-NN-slug), ticks off the implementation plan inside the spec as it progresses, stops after each group for review and commit, and verifies the acceptance criteria at the end. With --one-shot it runs every group without pauses.
disable-model-invocation: true
argument-hint: <NN-spec-name> [--one-shot]
allowed-tools: Bash(git status:*), Bash(git branch:*), Bash(git checkout:*), Bash(git symbolic-ref:*), Bash(cat:*), Bash(ls:*)
---

# /spec-impl — Implementer of approved specs

**Language:** reply in the language of the user's prose prompt; if invoked with only a command + spec id/slug (no prose), detect and match the language the target spec file is written in (Spanish spec → Spanish, English spec → English). **Never mix languages:** translate every heading, label, and field (`Steps:`, `Files:`, `Verified:`, `Pending:`, `How to test:`, `Expect:`, `Next:`) into that single language. Keep only code, commands, paths, ids, literal program strings, and branch names untouched.

## Session context

Current repository state:
!`git status --short`

Current branch:
!`git branch --show-current`

Default branch:
!`git symbolic-ref --short refs/remotes/origin/HEAD 2>/dev/null || echo "unknown"`

Specs available in this folder:
!`ls specs/ 2>/dev/null || echo "The specs/ folder does not exist"`

Branch-creation config:
!`cat specs/.spec-config.yml 2>/dev/null || echo "AutoCreateBranch: true (default, no config file)"`

---

## Instructions

Follow these four phases in strict order. **Do not advance to the next phase if the previous one did not complete correctly.**

---

### Phase 1 — Identify the spec

The received argument is: `$ARGUMENTS`

First, parse the argument:

- If it contains `--one-shot` (anywhere), remove it and remember: **one-shot mode is on**. In one-shot mode you still work group by group internally, but you do not pause between groups — see Phase 4.
- The rest of the argument is the spec name.

If the spec name is empty:

- List the files available in `specs/` (you already have them above).
- Ask the user to specify the exact name of the spec.
- Stop and wait for an answer. Do not continue.

If the spec name has a value:

- Look for the file in `specs/`. The user may have written the full name (`01-mvp-arkanoid`), only the number (`01`), or only the slug (`mvp-arkanoid`). Try to find the correct file in any of those cases.
- If you do not find the file, show the available specs and ask the user to correct the name.
- If you do find it, continue to Phase 2.

---

### Phase 2 — Validate the spec's state

Read the spec file you located in Phase 1 using the Read tool or `cat`.

In the file's contents, look for the line that contains the spec's state. The header label is typically `**Status:**` (English) or `**Estado:**` (Spanish), but it may use any language. Match by position (status line near the top of the spec) and by the surrounding state machine, not by the exact label.

**Absolute rule:** You can only continue if the state **means "Approved"** — regardless of the language used.

Treat any of the following (and their equivalents in other languages) as the **Approved** state and continue:

- English: `Approved`
- Spanish: `Aprobado`
- Portuguese: `Aprovado`
- French: `Approuvé`
- German: `Genehmigt`
- Italian: `Approvato`
- …or any other language's word that clearly means "approved"

Anything else (Draft / Borrador, In review / En revisión, Implemented / Implementado, Obsolete / Obsoleto, or any unrecognized value) means **stop** and show the error message below.

| State category                            | Examples (any language)                           | Action                                                                     |
| ----------------------------------------- | ------------------------------------------------- | -------------------------------------------------------------------------- |
| Approved                                  | `Approved`, `Aprobado`, `Aprovado`, `Approuvé`, … | Continue to Phase 3.                                                       |
| Draft                                     | `Draft`, `Borrador`, …                            | Stop. Show the error message below.                                        |
| In review                                 | `In review`, `En revisión`, …                     | Stop. Show the error message below.                                        |
| Implemented                               | `Implemented`, `Implementado`, …                  | Stop. Show the error message below.                                        |
| Obsolete                                  | `Obsolete`, `Obsoleto`, …                         | Stop. Show the error message below.                                        |
| State line not found / unrecognized value | —                                                 | Stop. The file does not follow the expected format. Tell this to the user. |

If you are unsure whether a value means "approved", **do not assume**. Stop and ask the user to clarify or to update the spec to the canonical wording.

**Standard error message when the state does not mean Approved:**

```
❌ I cannot implement this spec.

Current state: [STATE FOUND]
I only work with specs whose state means "Approved" (e.g. `Approved`, `Aprobado`,
or the equivalent in another language).

To continue you have two options:
  1. If the spec is ready to be implemented, open it and change the state
     to "Approved" (or the equivalent term your team uses) manually.
     That change is made by the human, not the agent.
  2. If the spec still needs work, use /spec [name] to resume it.
```

Do not offer alternatives, do not suggest "I can still start if you want". The block is intentional.

---

### Phase 3 — Resolve the git branch and switch to it

Once you have confirmed the state means `Approved`:

1. Derive the **default** branch name from the spec file's full name, without the extension. Format: `spec-NN-slug`. It is used only when the project defines no convention (step 4). Examples:

   - `01-mvp-arkanoid.md` → branch `spec-01-mvp-arkanoid`
   - `02-powerups.md` → branch `spec-02-powerups`

2. Determine the **current branch** and the **default branch** from the Session context above. Strip the `origin/` prefix from the default branch. If it shows `unknown`, fall back in order to `development`, `develop`, `main`, `master` — the first one that exists locally or remotely.

3. **Existing work branch (ticket flow) — check this before anything else.**

   If the current branch is **neither the default branch nor `spec-NN-slug`**, treat it as an existing work branch (typically created by the ticket flow, e.g. `feat/<slug>`, `fix/<slug>`, `spec-NN/T<N>-<slug>`):

   - **Do not create any branch. Do not read or apply `AutoCreateBranch`.** Stay on the current branch.
   - Announce: `Using existing work branch: <branch> (ticket flow; no new branch created).`
   - Skip to step 6.

   This rule exists so `/spec-impl` cooperates with ticket-driven work: the ticket is the unit of tracking, and there is one work branch per task. Do not duplicate it with `spec-NN-slug`.

4. **Resolve the branch name.** The project's own convention wins over the default `spec-NN-slug`.

   - Read the project-memory file (first hit of `CLAUDE.md`, `AGENTS.md`, `GEMINI.md`, `README.md`) and look for its git rules: a branch-name pattern, the base branch, the workflow mode.
   - If a pattern exists, fill its placeholders: `{id}` ← the spec's `Ticket` header line; `{short-description}` / `{slug}` ← the spec's slug without the `NN-` prefix. Example: pattern `feature/{id}-{short-description}`, `Ticket: S1-11`, spec `01-user-administration` → `feature/S1-11-user-administration`.
   - If the pattern needs `{id}` and the spec has no `Ticket` line: ask once for the id, use it for this run, and suggest recording it with `/spec-edit` (this skill never edits the header).
   - If the memory file names a `Base branch:`, treat it as the default branch, ahead of the `origin/HEAD` detection above.
   - If no convention is found, the name is `spec-NN-slug`.
   - From here on, `<branch>` means the name resolved in this step.

5. Read the `AutoCreateBranch` flag from the **Branch-creation config** shown in the session context above.

   - If the config file does not exist, the value is missing, or the value is unrecognized → treat it as `true` (the default).
   - Only an explicit `false` (in any capitalization) disables automatic branch creation.

   **If `AutoCreateBranch` is `true` (default):** proceed without asking.

   - If the branch **does not exist**: create it with `git checkout -b <branch>`.
   - If the branch **already exists**: inform the user that the branch already existed (it may mean previous work is being resumed).
   - If the **current branch is already** `<branch>`: stay on it and tell the user previous work is being resumed.
   - In all cases: switch to the branch with `git checkout <branch>` and confirm the change was successful before continuing.

   **If `AutoCreateBranch` is `false`:** ask before touching git. Show:

   ```
   AutoCreateBranch is off. Shall I create and switch to the branch <branch> (<project convention | default>)?
   ```

   Plain chat, in the user's language.

   - Any affirmative reply: create/switch to the branch exactly as in the `true` case above.
   - A refusal, or no clear answer: **do not create any branch.** Say you will implement on the current branch (the one shown in the session context above) and ask whether to continue there. Do not improvise — wait for the answer.

6. Visually confirm to the user the spec is ready and which branch is active, rendered as clean Markdown (translate labels to the response language):

   ### ✅ Ready to implement

   - **Spec:** `specs/NN-slug.md`
   - **Branch:** `<branch>` (active — e.g. `created, default` / `created, project convention` / `resumed` / `existing ticket branch`)
   - **State:** `Approved` *(echo back the actual value found in the spec)*

7. **Do not start implementing yet.** First show the spec summary to the user so they have it fresh. Extract and show:
   - The **objective** (the line after `**Objective:**` / `**Objetivo:**` / equivalent label).
   - The **scope** (the `## Scope` / `## Alcance` / equivalent section).
   - The **implementation plan** (the grouped checkbox steps — `## Implementation plan` / `## Plan de implementación` / equivalent). If it has no groups, Phase 4 will propose them.
   - The **acceptance criteria** (the checklist — `## Acceptance criteria` / `## Criterios de aceptación` / equivalent).

Match section headings by meaning, not by exact wording — the spec may be authored in any language.

---

### Phase 4 — Implement group by group

**First, resolve the groups.** The implementation plan may already be organized in groups (`### Group N — …`, `## Phase N`, `## Fase N`, or any heading that clearly means a group). Match by meaning, not by exact wording.

- **If the plan has groups:** use them as they are.
- **If the plan is a flat checklist:** propose a grouping of related steps — 2–5 steps per group, each group a coherent, independently reviewable chunk (e.g. schema → backend → UI → wiring). Show the proposed mapping to the user, ask for confirmation, and once confirmed write the group headings into the spec above the corresponding steps (`### Group 1 — <name>`). Do not reorder steps.
- **If the plan has neither checkboxes nor groups** (legacy numbered list): convert it once — group headings plus `- [ ] N.M ...` steps — show the result, confirm, and continue.

Then, depending on the mode:

**Default mode — group by group.** Invoking `/spec-impl` on an approved spec is the go-ahead: do not ask for a start confirmation. Announce the plan and begin:

```
Implementing the plan group by group. After each group I stop so you can review the diff and commit.

Group 1/M: <name> — starting now.
```

Then, for each group, from first to last:

1. Implement the group's steps **in order**, without stopping between steps. If `GLOSSARY.md` (or `GLOSSARY-MAP.md`) exists, read it silently so new symbols and files match the project's domain vocabulary.
   - **Vertical slices (red → green):** for each step, write the failing test for the acceptance criterion it serves before writing the code, then write the minimal code to make it pass. Never write all tests for the group upfront (no horizontal slicing) and keep structural refactoring out of the red-green loop.
   - **Testing seams & anti-patterns:** exercise the public seam(s) defined in the spec's `Testing seams` block (if absent, state your chosen seam in 1 line — what it catches and leaves out — before the first test). Derive expectations from the criterion text (no tautological formulas), test through public interfaces (no internal mocks or side-channel assertions), and mock only true external boundaries. Read `testing.md` (in this skill's directory) for concrete good/bad examples. Write at most one test per criterion, except for critical business rules (money, locked/closed records, access scope), which may have one more per failure mode. Skip tests only when the project has no test suite or the step is pure copy, styling, or layout.
   - **Graduated cadence:** run typecheck + the affected test file(s) per step; run the full test suite once at the end of the group.
   - **Screens:** when a step builds UI, follow the spec's Interface section (states, components, copied-from files, key copy), take values and visual rules from `DESIGN.md` if it exists (if the app's theme does not reflect its tokens yet, as in a new project, apply them to the theme in the first UI step), and open the linked prototype (`specs/ui/NN-slug.html` or the user's reference) for layout. The spec wins over the prototype on behavior; the prototype is a visual reference, never code to copy.
2. After each step completes, edit the spec and change that step's `- [ ]` to `- [x]`. One line, nothing else.
3. When the group's last step is done, give a compact Markdown mini-summary (never wrap it in a code fence; translate labels to the response language; list touched files as bullet points, never comma-separated):

   ### ✅ Group N/M completed — <name>

   - **Files:**
     - `<path>`
     - `<path>`
   - **What:** <one or two lines>
   - **Why:** <key decisions or deviations, each with its reason — or "no deviations">

   ---

   End the summary with one natural question in the user's language, e.g. "Want me to continue with Group N+1 once you've reviewed?"

   On the **last** group, skip the closing question, say that final verification of the acceptance criteria comes next, and continue to the verification below instead of stopping.

4. **Stop and wait for the review (default mode — mandatory).** End your turn right after the question. Never start the next group in the same turn, even if the spec is small, the next group looks trivial, or nothing failed. Only `--one-shot` skips this pause. Do not start the next group until the user answers. Any reply that is not a stop or a change request means go on ("ok", "sigue", "next", "looks good", "dale", a thumbs-up…): no magic word is ever required. If the reply asks for changes to the group, make them first, then ask again.
5. If a group is interrupted mid-way, the first unchecked `- [ ]` step is where work resumes — including in a later session. Skip steps already marked `- [x]`.

**One-shot mode (`--one-shot`).** Same group logic, but never pause between groups: after each group's mini-summary, continue immediately to the next group. Pause only on one of the stop conditions below. Use it for small specs where reviewing group by group adds no value.

**Rules that hold in both modes:**

**One rule above all:** implement what the spec says. If something in the spec looks suboptimal to you, mention it as an observation but implement what was agreed. Changes to the spec go into the spec, not into the code by surprise (use `/spec-edit` for that).

**Re-read the spec from disk before each group.** The human may have edited it since you last read it; never rely on the earlier read.

**Only four reasons to stop *inside a group* (the mandatory pause after each group in default mode, step 4 above, is separate and always applies; these four also stop one-shot mode between groups):**

1. **Real ambiguity** the spec does not resolve: describe it exactly, present two or three concrete options, wait for the user's decision. Do not improvise.
2. **A step fails** or leaves the project broken (tests, build, or the step's own check fail): stop, report what failed, and do **not** mark that step `- [x]`. When diagnosing a failure, never theorize or edit blindly before having a single fast reproducing command that actually fails (*red-capable*); form 2–3 falsifiable hypotheses before instrumenting, remove any temporary debug logs, and if no clean seam exists for a regression test, flag it for `/spec-retro`.
3. **The user asks for something out of scope:** remind them it is out of this spec's scope, suggest noting it for the next spec, do not implement it on this branch.
4. **The spec turns out to be wrong or incomplete:** implementing it would require cutting, narrowing, deferring, or adjusting specified behavior, or the work needs more than the spec describes. Stop, describe exactly what does not fit, suggest `/spec-edit`, and do not absorb the change silently.

**Keep a running list of your own changes.** From the first group on, accumulate every file you create or modify during this run (each group summary already prints a `Files:` line). The `/spec-close` skill uses that list to tell your changes apart from the human's: the spec's own files (`specs/NN-slug.md` and its brief) and any pending change attributable to this spec's plan go into the close commit; anything unattributable stays out by default.

**When the last group is done — verify the acceptance criteria:**

1. Go through the spec's acceptance criteria one by one.
2. For each one, look for real evidence: run the project's test suite, build, or linter, or the manual check the spec itself describes (if cheap to run). Do not mark anything you did not actually verify.
3. Mark `- [x]` only the criteria you verified with evidence. Leave the rest unchecked.
4. Never edit the `**Estado:**` / `**Status:**` line. That change is made by the human, not the agent.

**Final summary (chat only — do not append it to the spec):**

Render it **directly as clean Markdown in chat** — never wrap the summary in a ` ```markdown ` fence. Translate section headings and labels into the response language; keep commands, paths, ids, and branch names exact; always list files as bullet points (never comma-separated):

### ✅ Spec implemented — M/M groups completed

- **Steps:** N/N completed (spec checkboxes updated)
- **Files:**
  - `<path>`
  - `<path>`
- **Why:** <key decisions or deviations during the whole run — or "no deviations">
- **Verified:** <acceptance criteria marked [x], with the evidence used>
- **Pending:** <criteria left unchecked and why they need human review>

#### How to test

**Automated:**

```bash
<exact test/build/typecheck commands that exist in this repo>
```

**Manual:**

1. <how to start/invoke the app or CLI + exact input> — **Expect:** <observable result>
2. <edge/error case when applicable> — **Expect:** <observable result>

---

- **Next:** optionally run `/spec-qa NN-slug` for black-box acceptance tests written from the spec alone and, when the spec has screens, `/spec-ui-review NN-slug` to see them in a real browser; then `/spec-verify NN-slug` for a fresh, independent audit without implementation blind spots. When it passes, run `/spec-close NN-slug` to mark the spec Implemented and sync memory, then commit, merge, and open the PR/MR with your own git workflow.

Build **How to test** from real commands discovered in the repo (`package.json`, `Makefile`, `pyproject.toml`, `Cargo.toml`, `CLAUDE.md`) and from the spec's acceptance criteria (especially any **Pending** items requiring human verification). Never invent commands that do not exist in the project.

---

## Summary of expected behavior

```
/spec-impl 01-mvp-arkanoid              → Approved gate → branch → group-by-group (vertical-slice TDD + pause per group) → verify criteria → summary
/spec-impl 01-mvp-arkanoid --one-shot   → Same group logic with no pauses between groups (still stops on ambiguity, failure, scope, or wrong spec)
/spec-impl 01-mvp-arkanoid (on feat/..) → Reuses existing ticket work branch; never creates spec-NN-slug
/spec-impl 02-powerups (state: Draft)   → Aborts at Phase 2; touches neither git nor code
```

Closing is a separate, explicit command: `/spec-impl` never commits, merges, or marks the spec Implemented. Hand off to `/spec-verify` and `/spec-close NN-slug`.
