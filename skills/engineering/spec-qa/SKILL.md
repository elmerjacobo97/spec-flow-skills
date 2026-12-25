---
name: spec-qa
description: Black-box acceptance testing of an implemented spec. Reads only the acceptance criteria, interface, and testing seams — never the implementation logic — writes new test files with the project's own test runner (e2e, component, or HTTP, chosen per criterion), runs them, and reports each criterion as passed, failed, or not verified. Never edits production code, the spec, checkboxes, or the state line.
disable-model-invocation: true
argument-hint: <NN-spec-name>
context: fork
allowed-tools: Bash(git status:*), Bash(git branch:*), Bash(git diff:*), Bash(git merge-base:*), Bash(cat:*), Bash(ls:*)
---

# /spec-qa — Black-box acceptance tests for a spec

**Language:** reply in the language of the user's prose prompt; if invoked with only a command + spec id/slug (no prose), detect and match the language the target spec file is written in (Spanish spec → Spanish, English spec → English). **Never mix languages:** translate every heading, label, result tag (`PASSED`/`FAILED`/`NOT VERIFIED` → e.g. `PASA`/`FALLA`/`NO VERIFICADO` in Spanish), and field (`Evidence:` → `Evidencia:`, `Next:` → `Siguiente:`) into that single language. Keep only code, commands, paths, ids, literal program strings, and branch names untouched. Test names and test code follow the project's conventions, not the response language.

`/spec-impl` writes tests while it builds, so its tests share the implementer's blind spots: they prove what the code *thinks* it does. This skill is a suspicious user. It proves what the spec *promised*, from the outside, and leaves that proof as tests anyone can re-run.

It writes tests. It never fixes the code those tests exercise.

**Runs isolated.** Where the agent supports it, this skill runs in a forked subagent that does not see the conversation that produced the code. A forked run cannot wait for the user's reply, so every point below that would ask a question instead reports and ends.

Where it sits in the chain: `/spec-impl` → **`/spec-qa`** → `/spec-verify` → `/spec-close`. It is optional and re-runnable.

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

If it is empty, list the specs available above, tell the user to re-run with one of them (`/spec-qa <NN-slug>`), and end.

If it has a value, find the file using the same flexible matching the other skills use: full name (`03-levels-and-highscores`), only the number (`03`), or only the slug (`levels-and-highscores`). If you do not find it, show the available specs, tell the user to re-run with the correct name, and end.

### Phase 2 — State gate and index

Read the spec completely. Match the state line by position and meaning, not exact label (`**Estado:**`, `**Status:**`, any language).

- **Approved** (`Aprobado`, `Approved`, or equivalent) with implementation progress (at least one plan step checked), or **Implemented** (`Implementado`, `Implemented`, or equivalent) → continue.
- Anything else (`Borrador`, `En revisión`, `Obsoleto`, or Approved with nothing checked) → say there is nothing to test yet, suggest `/spec-impl NN-slug` once it is approved, and end.

Then index, by meaning rather than exact wording:

- The **acceptance criteria** — your test targets. Number them `C1…Cn` in spec order.
- The **testing seams** line — the public interfaces the spec agreed to test through.
- The **interface** table (if present) — screens, components, and visible behavior.
- The **data model** and any API contract (routes, payloads, status codes, roles) the spec defines.
- The **out of scope** section — never test what the spec excludes.

These are your only sources for expected behavior. Never derive an expected value from the implementation.

### Phase 3 — Detect the test tooling (per package)

Discover what the project already has. Never install or add a dependency.

1. Find the packages: the repo root and, in a monorepo, every workspace (`apps/*`, `packages/*`, or whatever `package.json` workspaces, `pnpm-workspace.yaml`, `composer.json`, `pyproject.toml`, or `go.work` declare). Map each criterion to the package(s) whose behavior it describes.
2. For each package, read its manifest and config files and the test commands listed in `CLAUDE.md` / `AGENTS.md`. Classify what is available:

| Level | Signals | Use it for |
| --- | --- | --- |
| **E2E** | `playwright.config.*`, `cypress.config.*` | Flows across screens, auth, permissions, anything needing frontend + backend together |
| **Component** | Testing Library (`@testing-library/*`) plus a DOM environment (`jsdom`, `happy-dom`) or Vitest Browser Mode | One screen or component: forms, validation messages, empty and error states |
| **HTTP / feature** | Pest/PHPUnit feature tests, `supertest`, pytest with a test client, Go `httptest` | API routes: status codes, payloads, roles, tenant isolation |
| **Unit** | Any runner (Vitest, Jest, Pest, pytest, `go test`) with no DOM or HTTP layer | Pure rules the criterion states directly (a formula, a validation) |

3. For each criterion pick the **highest available level that can observe it** from the outside: E2E → Component → HTTP → Unit. A UI criterion with only a unit runner is tested at the logic level it can reach, and its visible part is `Not verified`.
4. If no level can observe a criterion, mark it `Not verified (<missing tool>)` with the one concrete thing to add (e.g. "add `@testing-library/react` + `jsdom` to `apps/web`"). Do not invent commands.

Find the exact run command for each package from its scripts (`package.json`, `composer.json`, `Makefile`) — never guess one.

### Phase 4 — Write the tests (black-box)

Before writing, read 1–2 existing tests at the same level in the same package and copy their placement, naming, setup, factories, and helpers. If there are none, follow the runner's default layout.

For each criterion you can observe:

- **Outside in.** Drive the system only through its public surface: URLs, visible text, accessible roles and labels, HTTP routes, exported functions named in the testing seams. You may read routes, component names, and accessible labels to *reach* the behavior; never read business logic to decide what the result *should* be.
- **Expected values come from the spec.** Quote the criterion's wording or worked example. If the spec does not state a value precisely enough to assert, the criterion is `Not verified (criterion not testable as written)` — a candidate for `/spec-edit`.
- **One criterion, at least one test.** Add one hostile case when the criterion implies a boundary: another tenant's data, the wrong role, empty input, a duplicate, the limit value.
- **Traceable.** Name each test after its criterion (e.g. `spec 04 · C3 · user cannot open another company's invoice`) so a failure points straight back to the spec.
- **New files only.** Create new test files; never edit or delete existing tests, fixtures, or production code. A shared helper you would need to change is a finding, not an edit.
- **Test environment only.** Use the project's test database, test env file, and mocking setup (e.g. MSW if present). Never point tests at a real or production database or URL, and never run commands that wipe or reseed real data.

### Phase 5 — Run and classify

Run only the new test files, with each package's real command.

E2E needs the app running: use the runner's own server setup (e.g. `webServer` in `playwright.config.*`). If it has none and the app is not reachable, do not start long-running servers yourself — mark those criteria `Not verified (app not running)` and give the exact start command from the project's scripts.

Classify every failure before reporting it:

- **The test is wrong** (bad selector, wrong setup, missing fixture, typo): fix your own test. At most 2 attempts per test; after that, mark it `Not verified (<reason>)`.
- **The app is wrong** (the system does something the spec says it must not, or fails to do what it must): this is the finding. Keep the test failing. Never weaken an assertion, skip the test, or change production code to make it pass.

### Phase 6 — Report

The report is your final message, and the main session fixes from it: return it **complete and verbatim**, never a summary. Render it directly as clean Markdown (never inside a code fence), translated to the response language:

### 🧪 spec-qa — `specs/NN-slug.md` (state: `<STATE>`)

| # | Criterion | Level | Test | Result |
| --- | --- | --- | --- | --- |
| C1 | Owner sees their invoice list | E2E | `apps/web/e2e/invoices.spec.ts:12` | ✓ PASSED |
| C2 | Another company's invoice returns 403 | HTTP | `apps/api/tests/Feature/InvoiceAccessTest.php:20` | ✗ FAILED |
| C3 | Duplicate email shows an error | Component | `apps/web/src/signup/SignupForm.qa.test.tsx:8` | ✓ PASSED |
| C4 | PDF download respects tenant | — | — | NOT VERIFIED (no e2e runner in `apps/web`) |

**Failures** (one block per ✗):

- **C2** — `GET /invoices/{id}` as company A for company B's invoice returned `200`; the spec (`spec:L48`) requires `403`.
  - **Evidence:** `<exact command>` → `<the failing assertion line from the output>`
  - **Likely direction:** code drifted (fix the code) · or spec stale (`/spec-edit`) when the spec itself looks wrong — never decide silently when it is ambiguous.

**Not verified** (one line each): criterion, reason, and the one thing that would make it testable.

**Files created:**

- `<path>`

**Re-run:**

```bash
<exact command(s) for the new test files>
```

#### Summary

- **Passed:** N · **Failed:** N · **Not verified:** N (of M criteria)

**Decisions** — only when a failure's likely direction is ambiguous (the spec may be the one that is wrong). Never leave it as "decide if…": give numbered options with the recommendation first and marked `(Recommended)`, each with its consequence. The steps below assume the recommendation; the user can answer with another option in the main session.

**Next steps** — numbered, in order, one action each, every one ready to copy:

1. **Spec** (only if the spec must change): the exact `/spec-edit NN-slug "<change>"` command, with the change written out. Add "re-approve the spec afterwards" if it was `Aprobado`.
2. **Fix** — pick one path and say which:
   - **Step 1 is present** → `/spec-edit` turns the change into new unchecked plan steps, so the fix is the exact `/spec-impl NN-slug` command. No paste block is needed: say so.
   - **No spec change** → one block to paste that lists every failing criterion to fix, one per line, with the expected behavior from the spec and the file when known. Never ask to change the new tests to make them pass. Name where to paste it in plain words: "this same chat" (or `/spec-impl` during its pause) — never "the main session" alone.
3. **Check again**: the exact re-run command for the new tests, then `/spec-qa NN-slug` if the criteria changed.
4. **Then**: `/spec-verify NN-slug`, and commit the new test files with your own git workflow.

When everything passes, skip the decisions and go straight to step 4.

If any criterion is `Not verified` and none failed, do not say "all criteria pass". Say: "No failures in the criteria tested; not verified: <list>."

---

## Hard rules

- **Black-box.** Expected behavior comes only from the spec. Never read implementation logic to decide what a test should assert.
- **Writes tests, never fixes.** Create new test files only. Never edit production code, existing tests, the spec, its checkboxes, or the `**Estado:**` / `**Status:**` line.
- **A failing test stays failing.** Never weaken, skip, or delete a test to get a green run.
- **Never install anything.** Missing tooling is a `Not verified` with a concrete suggestion.
- **Test environment only.** Never touch a real database or production URL; never run destructive data commands.
- **Never count a skipped check as a pass.** Not verified is reported as such and lowers confidence in the result.
- **Evidence or it did not happen.** Every result carries the test `file:line` and, for failures, the exact command and failing output.

## Summary of expected behavior

```
/spec-qa 04-invoices   (state: Aprobado, plan done)

  Phase 1  →  Finds specs/04-invoices.md
  Phase 2  →  Gate passes; indexes C1…C6, seams, interface, API contract
  Phase 3  →  apps/web: Vitest + Testing Library · apps/api: Pest feature tests · no e2e
  Phase 4  →  Writes new component and HTTP tests, one+ per criterion, named after it
  Phase 5  →  Runs them; fixes its own broken tests; keeps app failures failing
  Phase 6  →  Per-criterion table, failures with evidence, files, re-run command, next step

/spec-qa 05-reports    (state: Borrador)

  Phase 2  →  Nothing to test yet → suggests /spec-impl once approved, ends
```
