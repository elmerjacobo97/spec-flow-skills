---
name: spec-retro
description: Reviews friction from the current session or recent spec run and suggests high-leverage improvements to the agent's environment (deterministic checks, navigation pointers, coding standards, steering-file pruning, tooling), ordered by severity. Proposes fixes first and applies only what you approve.
disable-model-invocation: true
argument-hint: [optional focus or NN-spec-name]
allowed-tools: Bash(git status:*), Bash(git log:*), Bash(cat:*), Bash(ls:*)
---

# /spec-retro — Improve the agent's environment after a spec run

**Language:** reply in the language of the user's prose prompt; if invoked with no prose (bare command or only a spec id/slug), match the language of the target spec (if named) or the predominant language of existing files in `specs/` (or `Language:` in `specs/.spec-config.yml` if set). **Never mix languages:** translate every heading, label, and category tag into that single language; keep only code, commands, paths, ids, and branch names untouched.

When a spec run hits friction — repeated mistakes, slow navigation, broken checks, bloated steering files — the fix is rarely "remind the agent harder next time". The fix is improving the **environment** so the next session gets it right by default.

## Session context

Current repository state:
!`git status --short`

Recent commits:
!`git log -n 5 --oneline 2>/dev/null || echo "no commits"`

Specs available:
!`ls specs/ 2>/dev/null || echo "none"`

---

## Core principle — Mechanical vs. judgement

- **Mechanical errors** (forbidden imports, wrong file location, formatting, missing exports, broken types) → **build a deterministic check** (linter rule, typecheck, pre-commit hook, test, CI step). Do **not** add a prose rule to `CLAUDE.md` / `AGENTS.md`.
- **Judgement calls** (module boundaries, naming conventions, error-handling style, file-size limits) → place in `docs/CODING_STANDARDS.md` (or root `CODING_STANDARDS.md` if the repo already uses that path), which `/spec-verify` reads during review — keeping `CLAUDE.md` / `AGENTS.md` thin for `/spec-impl` where context pressure is highest.

---

## Instructions

### Phase 1 — Gather real evidence

Ground every finding in what actually happened in this session or exists in the repo — never invent generic advice.

1. Read the project-memory file (first hit: `CLAUDE.md`, `AGENTS.md`, `GEMINI.md`, `README.md`; if that file only imports another one (a line like `@AGENTS.md`), the imported file is the real memory: read and edit that one, never the pointer) and `docs/CODING_STANDARDS.md` (or root `CODING_STANDARDS.md`) if present.
2. Inspect existing automated checks (`package.json` scripts, `Makefile`, CI workflows, pre-commit config) to see what is already enforced and what is broken or unwired.
3. If `$ARGUMENTS` names a spec (`NN-slug`, `NN`, or slug), read `specs/NN-slug.md` to check for deviations or recurring friction points.
4. Review the current session's friction: detours, wrong guesses, test failures, repeated corrections, or verbose instructions that made no difference.

### Phase 2 — Audit the 7 environment levers

Evaluate only what produced real friction, ordered from highest to lowest leverage:

1. **Automated checks:** mechanical mistakes that a linter, typecheck, hook, or CI script would catch automatically. Also flag a repo with zero automated guardrails.
2. **Navigation & hidden dependencies:** places where the agent hunted across files or hit an undocumented coupling → add a 1-line navigation pointer to the project-memory file.
3. **Coding standards (judgement calls):** recurring style, architecture, or file-size corrections → record in `docs/CODING_STANDARDS.md` (read at `/spec-verify` time, not implementation time). If `docs/CODING_STANDARDS.md` does not exist yet and real project conventions or friction justify it, propose bootstrapping a short, project-tailored `docs/CODING_STANDARDS.md` (30–60 lines inferred from the actual codebase — never a generic boilerplate guide) and create it only if the user approves.
4. **Steering-file bloat & no-ops:** rules in `CLAUDE.md`/`AGENTS.md` that are outdated, duplicated, already discoverable from `package.json`/`--help`, or ignored no-ops → propose deleting or moving them to `docs/CODING_STANDARDS.md`.
5. **Tool & context economy:** noisy commands or repeated multi-step inspections that deserve a short script or narrower command.
6. **Information access:** missing dev-server logs, hard-to-run smoke tests, or blind spots that prevented fast verification.
7. **Domain vocabulary:** recurring terminology confusion → suggest a minimal `GLOSSARY.md` only when the confusion actually hurt the session.

### Phase 3 — Present ranked proposals

Show **at most 5** concrete proposals, ordered by severity (most impactful first), rendered **directly as clean Markdown in chat** (never wrapped in a code fence; translate headings and labels to the response language):

### 🔧 spec-retro — Environment improvements

1. **[Deterministic check] `<short title>`**
   - **Symptom:** <what actually went wrong in this session or repo>
   - **Fix:** <exact change and file path>

2. **[Prune bloat] `<short title>`**
   - **Symptom:** <exact lines in `CLAUDE.md`/`AGENTS.md` that add noise or duplicate tooling>
   - **Fix:** <what to remove or move to `CODING_STANDARDS.md`>

---

If the session ran smoothly and no real environment gap surfaced, say so plainly and stop — an empty retro is a valid outcome.

### Phase 4 — Apply only what is approved

Close with one plain-chat question in the user's language:

> Which of these should I apply (e.g. `1, 2`), or skip for now?

Apply only the selected items. Keep edits minimal and never touch unrelated code or spec states.

---

## Hard rules

- **Evidence-only:** every proposal cites a real friction from this session or a verified gap in the repo. No generic checklists.
- **Mechanical → check, never prose:** if a linter/test/hook can catch it, propose the check instead of adding a line to `CLAUDE.md`.
- **Keep `CLAUDE.md`/`AGENTS.md` thin:** prefer navigation pointers and pruning over adding new paragraphs.
- **No edits before approval:** always present the ranked list and wait for the user to pick.
