---
name: spec-verify
description: Read-only two-axis audit of an implementation against its spec — Axis 1 (Spec completeness, correctness, adversarial edge cases, scope creep, coherence) and Axis 2 (Repo standards + Fowler smell baseline), reported separately without re-ranking, plus a mismatch-direction verdict. Never edits code, checkboxes, or the state line.
disable-model-invocation: true
argument-hint: <NN-spec-name>
context: fork
allowed-tools: Bash(git status:*), Bash(git branch:*), Bash(git diff:*), Bash(git log:*), Bash(git merge-base:*), Bash(cat:*), Bash(ls:*)
---

# /spec-verify — Independent audit of spec against code

**Language:** reply in the language of the user's prose prompt; if invoked with only a command + spec id/slug (no prose), detect and match the language the target spec file is written in (Spanish spec → Spanish, English spec → English). **Never mix languages:** translate every heading, label, severity tag (`CRITICAL`/`WARNING`/`SUGGESTION` → e.g. `CRÍTICO`/`ADVERTENCIA`/`SUGERENCIA` in Spanish), and field (`Fix:` → `Solución:`, `Verdict:` → `Veredicto:`) into that single language. Keep only code, commands, paths, ids, literal program strings, and branch names untouched.

`/spec-impl` verifies the acceptance criteria at the end of its own run. This skill is different: it is a **second, independent look**, and it can be re-run at any time — before merging, after a refactor, or months later to catch drift.

It is an audit. It reads, searches, and runs checks; it never fixes anything.

**Runs isolated.** Where the agent supports it, this skill runs in a forked subagent that does not see the conversation that produced the code — that is what makes the look independent. A forked run cannot wait for the user's reply, so every point below that would ask a question instead reports and ends.

## Session context

Current repository state:
!`git status --short`

Current branch:
!`git branch --show-current`

Specs available in this folder:
!`ls specs/ 2>/dev/null || echo "The specs/ folder does not exist"`

---

## Instructions

### Phase 1 — Identify the spec

The received argument is: `$ARGUMENTS`

If it is empty, list the specs available above, tell the user to re-run with one of them (`/spec-verify <NN-slug>`), and end.

If it has a value, find the file using the same flexible matching the other skills use: full name (`03-levels-and-highscores`), only the number (`03`), or only the slug (`levels-and-highscores`). If you do not find it, show the available specs, tell the user to re-run with the correct name, and end.

### Phase 2 — Read and index

Read the spec completely. Index, by meaning rather than exact wording:

- The **state** — you need it for the verdict.
- The **implementation plan**: groups, steps, and which ones are already checked (`- [x]`).
- The **acceptance criteria** and which ones are checked.
- The **decisions** section, the **testing seams**, the **data model**, and the **interface** (if present) — all are things code can contradict.
- The areas of the codebase the spec touches (files it names, modules it describes).
- **Optional repo context:** if `GLOSSARY.md` (or `GLOSSARY-MAP.md`) exists, read it for domain terminology checks. Locate any coding standards file (check `docs/CODING_STANDARDS.md` first, then `CODING_STANDARDS.md` or `CONTRIBUTING.md`) for Axis 2.
- **Diff scope:** determine the implementation diff (`git diff --merge-base <base-branch>` plus any untracked files) if on a feature branch, so Axis 1 can spot scope creep and Axis 2 can review the actual hunks.

If the spec shows **no implementation progress** (nothing checked, state still `Draft` / `In review` / equivalent), say so and stop: there is nothing to verify yet. Suggest `/spec-impl` when it is approved.

### Phase 3 — Two-axis evidence gathering

Run **two independent audit axes** so clean code never masks a spec deviation (and vice versa). When your agent supports subagents, run Axis 1 and Axis 2 as **parallel fresh-context subagents** (cap each axis report at ~400 words). When running single-agent, execute Axis 1 completely before starting Axis 2.

#### Axis 1 — Spec audit (completeness, correctness, scope creep, coherence)

Checkboxes are a claim, not evidence. Verify each one against the real code:

- **Completeness & Correctness:** for every plan step and acceptance criterion, find the code (`file:line`). Run the project's test suite, build, or linter (`package.json`, `Makefile`, CI config) and record the exact command and result. Absence of tests is itself a finding.
- **Scope creep:** inspect the diff for behavior not requested by the spec (especially anything listed under *Out of scope*). Cite the exact spec line alongside `file:line`.
- **Coherence:** verify data model names, interface components and new dependencies, decisions, testing seams, and `GLOSSARY.md` terms (if present) match the code.

#### Phase 3b — Adversarial pass (inside Axis 1)

Switch role: you are an attacker, not an auditor. Your only job is to find an input or state that breaks the implementation. The implementer and its tests share the same blind spots, so do not trust a passing suite as proof.

For each acceptance criterion, business rule, and decision in the spec:

- Invent 2–3 hostile cases: boundary values (0, negative, maximum), empty or null input, duplicates, wrong order, data from another owner or scope, repeated or concurrent calls, a user with the wrong role.
- Search the tests for each case. A hostile case with no test is a WARNING.
- Read the code path for each case. If you can show it fails, it is a CRITICAL with `file:line` and the exact input.
- You may run existing tests or read-only commands. Never write files in the repo.

Report these findings inside Axis 1 (`CORRECTNESS`).

#### Axis 2 — Standards & Smells audit

Review only the code touched by this spec (its diff or the files it owns) against:

1. **Repo coding standards** (`docs/CODING_STANDARDS.md` first, then `CODING_STANDARDS.md`, `CONTRIBUTING.md`, or coding rules in `CLAUDE.md`/`AGENTS.md`). Repo standards always override the baseline.
2. **Sibling module consistency:** compare touched/new files against 1–2 existing sibling modules in the same area (folder placement, layer boundaries, error handling, export style) so architectural conventions are enforced even when no `docs/CODING_STANDARDS.md` exists yet.
3. **Baseline (smells, size, security)** — read `standards.md` (in this skill's directory) for the 12 Fowler smells, the smart file/function size thresholds, the security baseline, and precedence rules. Smells are judgement calls (`SUGGESTION`, or `WARNING` when they create clear maintenance/bug risk), never hard violations. Security findings use the baseline's own severity rules and must name the concrete input → sink data flow.
4. **Skip what tooling already checks:** omit formatting, lint, or type errors already enforced by the project's automated checks.

### Phase 4 — Report (two separate axes, never merged)

Present Axis 1 and Axis 2 **separately without merging or re-ranking across axes**, rendered **directly as clean Markdown in chat** (never wrapped in a code fence; translate headings and labels to the response language; keep paths, symbols, and `file:line` in backticks). Every finding carries a severity, a concrete fix, and `file:line` (plus spec line for Axis 1).

When running as a forked subagent, the report is your final message and the main session fixes from it: return it **complete and verbatim** — every finding with its `file:line` and fix, never a summary.

### 🔍 spec-verify — `specs/NN-slug.md` (state: `<STATE>`)

#### Axis 1 — Spec

- **Completeness**
  - ✓ 7/7 plan steps checked and evidenced in code
  - ✓ 5/6 acceptance criteria found in code
  - ⚠ **WARNING** — Criterion "Reloading the page preserves high-scores" (`spec:L42`): persistence code not found (searched `localStorage`/`IndexedDB`).
- **Correctness**
  - ✓ Implementation matches the spec's intent for level progression
  - ⚠ **WARNING** — Edge case from the spec ("empty high-score list", `spec:L45`) not handled (`src/ui/scores.js:44`).
  - ✗ **CRITICAL** — Score formula adds 5 points, `spec:L40` says exactly 10 (`src/game/scoring.js:12`).
- **Scope & Coherence**
  - ✓ Decisions reflected: versioned key `save:v1` used (`src/persistence.js:8`).
  - ⚠ **SUGGESTION** — Spec names the module `src/levels.js`, code calls it `src/stages.js`.

#### Axis 2 — Standards & Smells

- ✓ Follows repo standards (no hard violations)
- ⚠ **SUGGESTION** — Feature Envy: `renderScoreboard` reaches into `persistence` internals instead of calling `loadHighScores()` (`src/ui/scores.js:28`).

Severity rules:

- **CRITICAL** — the code contradicts the spec, fails an adversarial case, violates a hard repo standard, or misses something the user would notice.
- **WARNING** — gap or risk: edge case unhandled, claim without evidence, scope creep, missing test coverage for a criterion, or a smell with real maintenance risk.
- **SUGGESTION** — naming, structure, documentation drift, or minor smell. Nothing is broken.

### Phase 5 — Verdict and mismatch direction

Close with a compact Markdown summary reporting counts and worst finding **per axis**:

#### Summary

- **Axis 1 (Spec):** Critical: 0 · Warnings: 2 · Suggestions: 1 *(worst: missing persistence check)*
- **Axis 2 (Standards):** Critical: 0 · Warnings: 0 · Suggestions: 1 *(worst: Feature Envy in `scores.js:28`)*
- **Verdict:** safe to merge with warnings
- **Mismatch:** `none` | `spec is stale` (fix with `/spec-edit`) | `code drifted` (fix the code)

**Decisions** — only when the mismatch is `spec is stale` or a finding could be fixed on either side (spec or code). Never leave it as "decide if…": for each one, give numbered options with the recommendation first and marked `(Recommended)`, each with its consequence. The steps below assume the recommendation; the user can answer with another option in the main session.

**Next steps** — numbered, in order, one action each, every one ready to copy:

1. **Spec** (only if the spec must change): the exact `/spec-edit NN-slug "<change>"` command, with the change written out. Add "re-approve the spec afterwards" if it was `Aprobado`.
2. **Fix** — pick one path and say which:
   - **Step 1 is present** → `/spec-edit` turns the change into new unchecked plan steps, so the fix is the exact `/spec-impl NN-slug` command. No paste block is needed: say so.
   - **No spec change** → one block to paste that lists every CRITICAL and WARNING fix, one per line, with its `file:line`. Suggestions go on a separate line marked optional. Name where to paste it in plain words: "this same chat" (or `/spec-impl` during its pause) — never "the main session" alone.
3. **Check again**: `/spec-verify NN-slug`.
4. **Then**: `/spec-close NN-slug` once the audit has no CRITICAL or WARNING left.

When the audit is clean, skip the decisions and go straight to step 4.

If no `docs/CODING_STANDARDS.md` (or root `CODING_STANDARDS.md`) exists in the repo, add a single optional 1-line note at the end mentioning that `/spec-retro` can generate a short project-tailored `docs/CODING_STANDARDS.md` from this codebase's real conventions if desired.

If any check is `Not verified` and there is no CRITICAL, do not say "safe to merge". Say instead: "No critical issues in the checks that ran; not verified: <checks and reasons>."

The **mismatch direction** matters and must be explicit:

- **Code is right, the spec is stale** → the authoritative fix is `/spec-edit NN-slug` (reconcile the spec to reality).
- **Spec is right, the code drifted** → the fix is code; the biggest gaps are already listed with locations.

Never decide this silently in ambiguous cases — present what you found and let the human choose.

**Closing is a separate step.** This skill never commits, merges, or marks the spec. When the audit passes, the close request is `/spec-close NN-slug`; when it finds gaps, point at `/spec-edit` (stale spec) or the code fix first, and close after that.

---

## Hard rules

- **Read-only.** Never edit code, never edit the spec, never mark checkboxes, never touch the `**Estado:**` / `**Status:**` line.
- **Never fix while verifying.** Fixes happen after this audit ends, outside it: code fixes in the main session (or `/spec-impl`), spec fixes with `/spec-edit`. Then re-run `/spec-verify` for a fresh look.
- **Checkboxes are claims, not evidence.** A checked box with no code behind it is a finding.
- **Evidence or it did not happen.** Every finding carries a `file:line` or the exact command and result.
- **No tests defined?** Say it plainly — do not pretend the absence of tests is a pass.
- **Never count a skipped check as a pass.** A check that applies but has no usable evidence is reported as `Not verified (<reason>)`. A check that does not apply to this spec is `Not applicable`. Only the first one lowers confidence in the verdict.
- **When unsure, pick the lower severity** (SUGGESTION < WARNING < CRITICAL). Every finding carries a concrete fix and `file:line`; no vague advice like "consider reviewing".

## Summary of expected behavior

```
/spec-verify 03-levels-and-highscores   (state: Implementado)

  Phase 1  →  Finds specs/03-levels-and-highscores.md
  Phase 2  →  Indexes plan steps, criteria, decisions, data model
  Phase 3  →  Searches code for each claim; runs tests/build/lint if defined
  Phase 4  →  Reports completeness / correctness / coherence with severities
  Phase 5  →  Verdict + mismatch direction + next step (close with /spec-close when clean)

/spec-verify 04-draft-feature   (state: Borrador, nothing checked)

  Phase 2  →  No implementation progress → says so and stops
```
