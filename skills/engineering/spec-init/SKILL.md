---
name: spec-init
description: Sets the project's foundation once, before the first spec. Reads what the code already answers, sizes the project (small, medium, large), asks only the gaps (product, architecture, testing policy, code rules), and writes a thin project-memory file plus only the docs that have real content — never empty templates. Re-run later to fill gaps or fix drift. Never writes app code.
disable-model-invocation: true
argument-hint: "[one-sentence project description]"
allowed-tools: Bash(git status:*), Bash(git log:*), Bash(cat:*), Bash(ls:*), Bash(find:*), Bash(mkdir -p docs:*)
---

# /spec-init — Project foundation

**Language:** reply in the language of the user's prose prompt; with no prose, use the language of the existing project docs, or ask. **Never mix languages** inside one file or reply. The files this skill writes follow the language the project already uses for its docs; in a new project, the language the user chooses (ask once if unclear). Keep code, commands, paths, and identifiers untouched.

Every other skill starts by reading the project-memory file (`CLAUDE.md` → `AGENTS.md` → `GEMINI.md` → `README.md`). When that file is empty or missing, each spec and each implementation guesses the stack, the folder structure, the testing policy, and the code rules — and guesses differently each time. This skill writes those rules down **once**, so every later skill follows them without being changed.

Where it sits: **`/spec-init`** (once per project) → `/spec-explore` (optional) → `/spec` → …

It decides and documents. It never writes application code, configs, or scaffolding, and never installs anything.

## Session context

Project-memory and rules files at the root:
!`ls CLAUDE.md AGENTS.md GEMINI.md README.md CODING_STANDARDS.md docs/CODING_STANDARDS.md DESIGN.md GLOSSARY.md 2>/dev/null || echo "None of the usual root files exist"`

Docs folder:
!`[ -d docs ] && find docs -maxdepth 3 -type f | head -50 || echo "No docs/ folder"`

Manifests and tooling:
!`ls package.json pnpm-workspace.yaml composer.json pyproject.toml go.mod Cargo.toml Gemfile tsconfig.json 2>/dev/null || echo "No known manifest"`

Top-level layout:
!`ls -a 2>/dev/null`

Specs:
!`ls specs/ 2>/dev/null || echo "No specs/ folder yet"`

---

## Question protocol

Plain chat, so it works in any agent. Read the code first and **never ask what the project already answers** — cite it instead.

- **Decisions:** a numbered list, recommendation first and marked `(Recommended)`, each option with its consequence and a 1-line concrete example (`Ex:` / `Ej:`), closing with "or tell me something else". Up to 4 strictly independent questions per message, labeled `A`, `B`… with options `A1`, `A2`…
- **Confirmations:** one short plain question; any affirmative reply proceeds. No `[y/N]`, no magic words.
- **Minor details:** pick a sensible default and list it under "assumed unless you say otherwise" instead of asking.
- **Frontier order:** product → architecture → quality → code rules. Hold a question whose answer depends on an earlier one.

## Instructions

### Phase 1 — Mode

The received argument is: `$ARGUMENTS`

Decide the mode and say it in one line:

- **New** — no application code yet (empty repo or an untouched framework scaffold). Everything is a decision.
- **Existing** — the project has real code but its rules are not written down (or only partly). Capture first, ask only the gaps.
- **Update** — a foundation already exists (the memory file has real content, or `docs/` exists). Audit it against the code and propose only fixes for gaps and drift. Never regenerate it.

If the argument is empty and the mode is **New**, ask for a one-sentence description of the project before anything else.

### Phase 2 — Read what the project already answers

Read, when present: the memory files, `README.md`, `docs/`, the coding standards file (`docs/CODING_STANDARDS.md` or root `CODING_STANDARDS.md`), `DESIGN.md`, `GLOSSARY.md`, the manifests (dependencies and scripts), framework and tool configs (TypeScript, lint, format, test runner, styling, build), CI files, the top two levels of the folder tree, and two or three representative source files.

Build a **facts list**: each fact with the file it comes from. *Ex:* "Tests: Pest (`composer.json`, `tests/Pest.php`)." Facts are never asked again.

In **Existing** mode, describe the code as it is. When the user wants a rule the code does not follow yet (e.g. feature folders while the code groups by type), record the rule as the target and note "current code differs — migrate in a spec". Never pretend the code already follows it.

### Phase 3 — Size

Propose a size with a one-line reason and let the user confirm or change it. The size decides which files exist.

- **Small** — one deployable, no backend, auth, or database; few pages or one tool; one person. *Ex: a landing page, a portfolio, a CLI script.*
- **Medium** — a backend or database, auth, several features, maybe a small team. *Ex: an internal app, a client dashboard.*
- **Large** — several apps, packages, or services; a paid product with a business model; several roles or teams; external integrations. *Ex: a SaaS.*

### Phase 4 — Ask the gaps, block by block

Only what the facts list does not answer, on the frontier order. In **New** mode, every stack question carries a recommendation that fits the product.

1. **Product** — what it is, for whom, the problem it solves, what it is **not** (non-goals), and, for medium and large, the business model.
2. **Architecture** — stack, where data lives, hosting, folder structure, and the boundaries between layers or modules.
3. **Quality** — testing policy (none / minimal / full; which tool; which level: unit, component, end-to-end), lint and format, and the exact commands that verify a change.
4. **Code rules** — naming, file organization, error handling, comments, and anything the user always wants enforced.

Visual identity, voice for UI copy, and motion (animations or not) live in `DESIGN.md`, which `/spec-design` creates with the first spec that has screens. Do not ask them here. If the user volunteers them, tell them to give those inputs to `/spec-design`.

### Phase 5 — Place each fact in exactly one file

Create **only files that have real content**. Never write empty templates or placeholder sections.

| Content | Small | Medium | Large |
| --- | --- | --- | --- |
| Product: what, for whom, non-goals | Memory file, short `Product` section | `docs/product/vision.md` | `docs/product/vision.md`, plus `users.md` and `business-model.md` when there is content |
| Stack, folder structure, boundaries | Memory file, short `Stack & structure` section | `docs/architecture/overview.md` | `docs/architecture/overview.md` |
| Hard-to-reverse decisions | — | `docs/architecture/adr/NNNN-slug.md` | Same |
| Data model, API contracts | — | `docs/reference/` when it exists | `docs/reference/` |
| Setup and deploy | `README.md` | `README.md` | `docs/guides/setup.md`, `docs/guides/deploy.md` |
| Code rules and testing policy | `docs/CODING_STANDARDS.md` | Same | Same |
| Domain terms | — | `GLOSSARY.md` when the domain has its own terms | Same |
| Brand beyond the product (marketing, social) | — | — | `docs/brand/`; `DESIGN.md` links to it |

Rules:

- **Tool-read files keep the paths other skills look for:** the memory file, `README.md`, `DESIGN.md`, and `GLOSSARY.md` at the root; the coding standards at `docs/CODING_STANDARDS.md`. If the project already keeps `CODING_STANDARDS.md` at the root, leave it there — never move an existing file.
- **File names:** UPPERCASE only for well-known files that people and tools look up by exact name (`README.md`, `CODING_STANDARDS.md`, `DESIGN.md`, `GLOSSARY.md`, `AGENTS.md`, `CHANGELOG.md`); every other file under `docs/` is lowercase kebab-case (`vision.md`, `github-oauth-setup.md`). Follow the project's existing pattern if it already has a consistent one.
- **`docs/` holds durable truth; `specs/` holds changes.** Roadmaps, meeting notes, and status reports do not go in the repo — they go stale and mislead the agent.
- **When `docs/` holds more than the coding standards, `docs/README.md` is its index:** one line per file saying what it answers. Keep it current every time a file is added.
- **An ADR only for a decision that is hard to reverse, surprising without context, and a real trade-off.** One decision per file.

**The memory file** stays thin — something an agent can read in one glance:

- **One file with content: `AGENTS.md`.** Most agents read it directly. Claude Code reads it only when there is no `CLAUDE.md`, and Gemini CLI reads `GEMINI.md` unless configured otherwise, so those two files, when present, become one-line pointers: `@AGENTS.md`, plus only what is truly specific to that agent below it.
  - **None exists** → create only `AGENTS.md`. Do not create `CLAUDE.md` or `GEMINI.md`.
  - **Only one exists** → if it is `AGENTS.md`, update it. If it is `CLAUDE.md` or `GEMINI.md` with real content, propose moving that content into a new `AGENTS.md` and leaving the old file as the pointer.
  - **Several exist** → compare them and propose one `AGENTS.md` with all their content merged (duplicates once; contradictions listed so the user picks), and the others as pointers.
  - **A file is already a pointer** (only `@AGENTS.md` and agent-specific lines) → leave it; edit `AGENTS.md`.
  - Content is moved, never dropped: the preview shows where every section of the old files ends up, and nothing changes without the user's confirmation.
- **Contents:** one-line project summary; the commands (dev, build, verify); the stack in one line; a "where things live" map that links `docs/`, the coding standards file, `DESIGN.md`, and `specs/`; and one instruction: "Before writing code, read `docs/CODING_STANDARDS.md`" (with its real path). Small projects add the short `Product` and `Stack & structure` sections from the table.
- **Keep existing content.** Edit it minimally; never delete the user's sections or git rules.

### Phase 6 — Preview and write

1. Show the file tree that will exist after this run, marking each file `new` or `edited`.
2. Show each new file's content, and each edit to an existing file as a ` ```diff `.
3. Ask one confirmation. Apply change requests and show only what changed.
4. Create `docs/` subfolders only as files need them, then write.

In **Update** mode, the preview is the list of gaps and drift found (each with its source in the code) and the minimal edits that fix them.

### Phase 7 — Summary

Render as clean Markdown (never inside a code fence), translated:

### 🧭 spec-init — <project name>

- **Mode:** New / Existing / Update
- **Size:** Small / Medium / Large — <one-line reason>
- **Files:**
  - `<path>` — new / edited
- **Key decisions:** <testing policy, structure, and any other rule that changes how code is written, one line each>
- **Target rules the code does not follow yet:** <list, or "none">

---

- **Next:** run `/spec` for the first feature (or `/spec-explore` if the approach is still unclear). The first spec with screens goes through `/spec-design`, which creates `DESIGN.md`.

---

## Hard rules

- **Never write application code, configs, or scaffolding, and never install anything.** Setting up the stack is the first spec's job.
- **Only documentation files:** the memory file, `README.md`, `GLOSSARY.md`, and files under `docs/` (plus a root `CODING_STANDARDS.md` only if it already lives there). Never `DESIGN.md` (that is `/spec-design`'s), never `specs/`.
- **Never ask what the code answers.** Cite the file instead.
- **One fact, one file.** Other files link to it, never repeat it.
- **No empty templates.** A file or section exists only when it has real content.
- **Never regenerate an existing foundation.** Update mode proposes minimal edits.
- **Describe the code honestly.** A wished-for rule the code does not follow is recorded as a target, not as a fact.

## Summary of expected behavior

```
/spec-init "Marketing site for a small business"   (Existing: framework scaffold + first pages)

  Phase 1  →  Existing: real pages, memory file almost empty
  Phase 2  →  Facts: framework, styling library, package manager, test runner installed
  Phase 3  →  Small: static site, no backend
  Phase 4  →  Asks: non-goals, testing policy (user: no automated tests), code rules
  Phase 5  →  Memory file gets Product + Stack & structure; docs/CODING_STANDARDS.md created (no index: it is the only doc)
  Phase 6  →  Preview: memory file edited, docs/CODING_STANDARDS.md new → confirmed → written
  Phase 7  →  Next: /spec-edit the current spec to drop its tests, then continue

/spec-init "Multi-tenant invoicing SaaS"   (New: empty repo)

  Phase 3  →  Large: paid product, several roles, payments
  Phase 4  →  Four rounds: product + business model, stack, testing, code rules
  Phase 5  →  AGENTS.md, GLOSSARY.md, docs/README.md, docs/CODING_STANDARDS.md,
              docs/product/{vision,users,business-model}.md, docs/architecture/overview.md,
              docs/architecture/adr/0001-tenant-per-schema.md
  Phase 7  →  Next: /spec for the first feature

/spec-init   (Update: foundation exists, code moved on)

  Phase 1  →  Update
  Phase 6  →  3 drifts: new folder src/features/, test runner changed, README commands stale
              → minimal diffs, confirmed, applied
```
