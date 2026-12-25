# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Purpose

This repo is a workspace for authoring Claude Code slash-command skills, specifically for a spec-driven development workflow. Skills are written in **Spanish**.

`reference/` is a vendored copy of `mattpocock/skills` kept as a structural/style reference — do not edit it during normal work. Its own `reference/CLAUDE.md` governs that subtree.

## Skill authoring conventions

Each skill lives under `skills/<bucket>/<name>/` (e.g. `skills/engineering/spec/`) as a directory containing at minimum a `SKILL.md`. Buckets group skills by domain (`engineering/` for skills that execute code or git, `product/` for skills that define business intent ahead of a technical spec). The YAML frontmatter of `SKILL.md` must declare:

```yaml
---
name: skill-name
description: One-line description (in Spanish)
disable-model-invocation: true
argument-hint: [hint]
---
```

Use `allowed-tools` in frontmatter to restrict what Bash commands a skill may run (see `skills/engineering/spec-verify/SKILL.md` for an example that limits to read-only git/fs).

Use `!`command`` shell snippets inside `SKILL.md` to inject live repo state at skill-load time (e.g., current branch, available specs). Embed them at the top of the skill body before the instructions.

Companion files (e.g., `template.md`) sit next to `SKILL.md` and are referenced by relative path within the skill body.

## The spec workflow

This repo encodes a skill chain: `/spec-init` (once per project) → `/product-spec` (optional) → `/spec` → `/spec-impl` → `/spec-close`, plus `/spec-edit` to revise an existing spec in place at any point. Seven auxiliary skills round it out: `/spec-explore` (optional pre-spec thinking pass, creates nothing), `/spec-status` (read-only board of `specs/`), `/spec-design` (optional designer for specs with screens, before approval), `/spec-qa` (optional black-box acceptance tests after `/spec-impl`), `/spec-ui-review` (optional visual and interaction review of the built screens in a real browser), `/spec-verify` (read-only two-axis audit of spec ↔ code, re-runnable), and `/spec-retro` (optional post-spec environment retrospective).

### `/product-spec`

Optional step before `/spec`. Single pass, not phased: asks for evidence, current workaround, a metric with baseline/target/check-in date, a 20% version, and a kill criterion. Saves `specs/NN-slug.brief.md` with status `Draft`.

If no baseline exists for the metric, the skill does not fabricate one — it outputs a brief whose only content is what to instrument (event names/properties) and stops there. This is a correct terminal output, not a failure state.

`/spec` Phase 1 checks for a matching `specs/NN-slug.brief.md` and, if found, reuses its exact `NN-slug` for the technical spec rather than assigning a new number — the brief and the spec are two files sharing one number, not two entries in the sequence.

This skill pair (below) is unchanged by the addition:

### `/spec`

Guides the user through 4 phases: read project context → clarify with questions → draft each spec section one at a time with user confirmation → save to `specs/NN-slug.md`.

Interaction is plain chat so it works in any agent: decisions are numbered options with a recommendation and a 1-line concrete practical example (`Ex:` / `Ej:`) per option (a selection tool such as `AskUserQuestion` is optional, never required), and confirmations are natural questions where any affirmative proceeds (no `[y/N]`, no magic words). Questions run in dynamic rounds on the material ambiguity frontier (facts come from code, minor defaults are listed instead of opening new rounds, and Phase 2 closes when the frontier is empty and the user confirms). Specs also include at most one clear explanatory **Mermaid** diagram (`flowchart`, `sequenceDiagram`, or `stateDiagram-v2`) in `## Architecture & Flow` when it adds clarity, include an **Interface** table (components, behavior, new dependencies) when the feature has screens, capture **Testing seams** before acceptance criteria, support **Expand–Contract** groups for wide refactors, and silently read `GLOSSARY.md` when present. All skills render drafts, previews, tables, and summaries directly as clean Markdown in chat (never wrapped in a ` ```markdown ` fence), using bullet lists for file paths, ` ```bash ` for runnable commands, ` ```diff ` for edit previews, and `---` before confirmation prompts.

On save, it also seeds `specs/.spec-config.yml` (default `AutoCreateBranch: true`) **only if the file is missing** — an existing config is never overwritten. This is how the `AutoCreateBranch` flag that `/spec-impl` reads gets created without the user knowing the file exists.

Output file format: `specs/NN-slug.md` with a header blockquote, one field per line (as in `skills/engineering/spec/template.md`):

```
> **Estado:** Borrador
> **Depende de:** ...
> **Ticket:** S4-06 (optional)
> **Fecha:** YYYY-MM-DD
> **Objetivo:** One sentence.
```

Header labels follow the repo's existing specs; for the first spec in a repo they follow the spec's language (English defaults `Status`/`Draft`/… otherwise), so labels and content never mix.

**Estado** after saving is always `Borrador`. State transitions are human-driven — Claude must never change `**Estado:**` automatically. The single exception is `/spec-close`: it runs only when invoked explicitly (the invocation is the approval, no confirmation step), and is the only skill allowed to write `Implementado`.

Valid states: `Borrador` → `En revisión` → `Aprobado` → `Implementado` · `Obsoleto`

### `/spec-edit`

Accepts `<NN-slug>` plus an optional free-text change request (e.g. `/spec-edit 03-levels "remove the combo system"`). Locates the spec with the same flexible matching as `/spec-impl`, reads and indexes it (sections by meaning, current state, which steps are checked), then:

- If the request is vague: asks one block of 2–4 concrete questions.
- Applies the update-vs-new-spec rule: same work refined → edit; intent fundamentally changed or scope exploded → recommends a new `/spec` instead.
- Impact analysis and preview: exact edits (`old → new`) per section, cascades (scope change → plan and criteria, reverted decision → decisions section), and conflicts (an edit touching a step already marked `- [x]`).
- One confirmation → applies minimal diffs, preserving language, heading and checkbox format; updates the header date.

Hard rules: edits only `specs/NN-slug.md` (never the `.brief.md`), never writes code, never regenerates the document, never unchecks `- [x]` without explicit permission, and **never edits `**Estado:**`**. If the spec was `Aprobado`, it tells the human to re-approve; if it was `Implementado`, it warns about code drift.

### `/spec-impl`

Accepts `<NN-slug>` as argument. Phases:

1. Locate `specs/<NN-slug>.md`.
2. Read `**Estado:**` — abort with a standard error message if it is not exactly `Aprobado`.
3. Resolve the branch, in this order: (a) if the current branch is neither the default branch nor `spec-NN-slug`, treat it as an existing work branch (the ticket flow created it) and stay on it; (b) otherwise, if the project-memory file defines a branch pattern (e.g. `feature/{id}-{short-description}`), build the name from it, with `{id}` taken from the spec's optional `**Ticket:**` header line (asked once if missing); (c) otherwise use `spec-NN-slug`. The `AutoCreateBranch` logic applies at (b) and (c).
4. Implement the spec's plan group by group using vertical-slice TDD at the spec's pre-agreed **Testing seams** (see `skills/engineering/spec-impl/testing.md` for anti-patterns and graduated verification cadence): tick each step off (`- [ ]` → `- [x]`) inside the spec file as it completes a group, then stop with a mini-summary so the human can review and commit; any reply that is not a stop or a change request continues (no magic word). At the end it verifies the acceptance criteria with real evidence and ticks only the ones it proved. `--one-shot` runs every group without the between-group pauses. It stops early only on a real ambiguity or a step that breaks the project.

It never commits, merges, or closes the spec: the final summary hands off to `/spec-verify` and `/spec-close`.

Branch creation in step 3 is gated by the `AutoCreateBranch` flag, read at skill-load time from `specs/.spec-config.yml` via a `!`cat`` snippet. Default (file or value absent) is `true` → branch is created automatically when starting from the default branch. An explicit `false` makes the skill ask in plain chat before creating the branch; on decline it implements on the current branch. The existing-work-branch rule takes precedence over the flag: in the ticket flow no branch is created and no question is asked. When the flag asks, the prompt shows the name resolved by the order above. There is still no runtime config infra — the flag is just a value injected into the prompt and interpreted by the model.

At completion it prints a chat summary (steps, files, why, verified/pending criteria) and suggests `/spec-verify` followed by `/spec-close`.

Changes to an approved spec go through `/spec-edit` and require the human to re-approve before the next `/spec-impl` run.

### `/spec-close`

Accepts `<NN-slug>` (same flexible matching as the other skills; with no argument it infers from the active `spec-NN-slug` branch or asks). Runs only when invoked explicitly — it is the only skill allowed to write `Implementado`. Focused strictly on the spec and project memory; all git work (commits, merge, branch cleanup, PRs/MRs) stays with the user:

1. State gate: `Aprobado` → `Implementado` (file's own label and language); already `Implementado` → no change; anything else → refuse.
2. Sync project memory: first hit of `CLAUDE.md` → `AGENTS.md` → `GEMINI.md` → `README.md` (plus `GLOSSARY.md` if present); when the hit is only an `@AGENTS.md`-style pointer, it edits the imported file instead. Minimal `old → new` edits for facts this spec introduced; explicit no-op when nothing relevant.
3. Applies both directly (invoking it is the approval) and reports what changed; leaves git to the user.

It never commits, merges, pushes, or opens PRs — every git write command is absent from its `allowed-tools`.

### `/spec-init`

Runs once per project, before the first spec (and again later in update mode to fix gaps and drift). Modes: **New** (no app code), **Existing** (code without written rules: captures first, asks only gaps), **Update** (foundation exists: audits against the code, minimal edits, never regenerates). Reads what the code answers (manifests, configs, folder tree, existing docs) and never asks it; sizes the project Small / Medium / Large; asks gaps block by block (product → architecture → quality/testing policy → code rules). Places each fact in exactly one file by size: Small keeps product and stack sections in the memory file (`docs/` holds only the coding standards); Medium and Large add `docs/product/`, `docs/architecture/` (+ `adr/` for hard-to-reverse decisions), `docs/reference/`, `docs/guides/`, with `docs/README.md` as the index. Code rules and testing policy always go in `docs/CODING_STANDARDS.md` (the path `/spec-verify` and `/spec-retro` read first; an existing root file stays put). File names: UPPERCASE only for well-known files (`README.md`, `CODING_STANDARDS.md`, `DESIGN.md`, `GLOSSARY.md`), lowercase kebab-case for the rest of `docs/`. Memory file: `AGENTS.md` is the single file with content (Claude Code reads it only when there is no `CLAUDE.md`, Gemini CLI reads `GEMINI.md` by default); `CLAUDE.md`/`GEMINI.md`, when present, become one-line `@AGENTS.md` pointers plus agent-specific lines, and when several files have content it proposes merging them into `AGENTS.md` (moved, never dropped, after confirmation); the memory file stays thin and tells agents to read the coding standards before writing code. No empty templates; roadmaps and meeting notes stay out of the repo. Never writes app code, configs, `DESIGN.md` (visual identity, UI voice, and motion belong to `/spec-design`), or `specs/`. `/spec` Phase 1 suggests it (without blocking) when the memory file is missing or says nothing about stack, structure, or testing.

### Auxiliary skills

`/spec-explore [topic]` — optional thinking pass before a spec exists. Reads the code (and `GLOSSARY.md` if present), presents 2–3 concrete options with tradeoffs (using Design It Twice with contrasting constraints for interfaces), gives an opinionated recommendation, creates nothing, and ends by recommending `/product-spec` or `/spec`.

`/spec-status` — read-only board of `specs/`: state, dependencies, plan/criteria progress per spec, flags for stale or blocked specs, and one suggested next action each. It never executes actions.

`/spec-design <NN-slug>` — optional designer for specs with screens, run after `/spec` and before approval; interactive (no fork). Gate: `Borrador`/`En revisión` (an `Aprobado` spec continues only after warning that it needs re-approval; `Implementado`/`Obsoleto` → suggest a new `/spec`). Creates the project's `DESIGN.md` once if missing, in the open Google DESIGN.md format (condensed in `skills/engineering/spec-design/format.md`), captured from the existing theme (token names and values copied exactly) or, in a greenfield project (no screens, untouched default theme), built from optional brand inputs and two contrasting directions shown side by side in `specs/ui/design-directions.html` for the user to pick from — `DESIGN.md` is the single source of visual values and rules, `CODING_STANDARDS.md` keeps code-writing rules, never the same rule in both. Sizes work by complexity: simple screens copy the closest existing screen (no prototype); new or complex flows get one self-contained HTML prototype at `specs/ui/NN-slug.html` (same number as the spec, every state visible, real-world facts it does not know shown as bracket placeholders such as `[Area 1]` instead of invented values, Tailwind Play CDN when the project uses Tailwind). Project/agent accessibility and styling standards override its short design-level baseline; it never names specific external skills. Writes only the spec (expanded Interface: states, components, copied-from, key copy, accessibility, prototype link; testable states become acceptance criteria), the prototype, and `DESIGN.md`. Phase 5 also decides **interaction** for every interactive part (distinct controls for different actions, expected placement, orientation, keyboard and touch, edge states), and reusable interaction patterns are proposed for `DESIGN.md`. Never writes app code or touches `Estado`. `/spec-impl` reads the Interface, `DESIGN.md`, and the linked prototype when building UI (spec wins on behavior), and applies `DESIGN.md` tokens to the theme in its first UI step when the theme does not reflect them yet; `/spec-design` never edits theme files.

`/spec-qa <NN-slug>` — optional black-box acceptance testing, run between `/spec-impl` and `/spec-verify` (forked subagent, `context: fork`). Gate: `Aprobado` with plan progress, or `Implementado`. Reads only acceptance criteria, testing seams, interface, data model/API contract, and out-of-scope — expected values never come from the implementation. Detects test tooling per package (monorepo-aware) and picks per criterion the highest observable level: E2E → Component (Testing Library + DOM) → HTTP/feature → Unit; never installs anything, so missing tooling is `Not verified` with a concrete suggestion. Writes **new test files only** (never production code, existing tests, the spec, checkboxes, or `Estado`), test environment only, names tests after criteria (`spec NN · Cn · …`). Fixes its own broken tests (max 2 tries) but keeps real app failures failing. Returns the full per-criterion report verbatim, ending with the same direct next steps as `/spec-verify`; fixes happen in the main session, then re-run.

`/spec-ui-review <NN-slug> [url] [--headed]` — optional visual and interaction review for specs with screens, after `/spec-impl` (and `/spec-qa`) and before `/spec-verify`; forked subagent (`context: fork`), which also keeps screenshots out of the main session. Gate: `Aprobado` with plan progress, or `Implementado`, with screens. Opens the app only if it is already running (argument URL → documented local URL → framework config or default port, checked with one request) and never starts a server or takes a port: if nothing answers, it gives the project's dev command and ends. The browser is the first available tool: Playwright CLI (`--headed` to watch), a Chrome DevTools MCP server, or the agent's browser extension; with none, it returns a manual checklist and ends. Walks every screen and state of the Interface on mobile 390×844 and desktop 1440×900 (unless `DESIGN.md` defines breakpoints), operating it by mouse/touch and keyboard, including edge states, and compares against spec → `DESIGN.md` → visual reference (the prototype, or the Interface's **Copied from** screen when there is none; both optional) → the usability baseline in `skills/engineering/spec-ui-review/heuristics.md`. Reports findings by severity (blocks use / confusing / polish), each with a screenshot path (temp folder, never the project) and the source of the expectation, plus matches and states not reached, and ends with direct next steps (a recommended option for each decision where the spec or `DESIGN.md` is the problem, the exact `/spec-edit` command, one paste-ready fix block, the re-run command). Never edits anything, never changes real data (no submitting, real logins, or external links), never installs tools.

`/spec-verify <NN-slug>` — read-only two-axis audit of an implementation against its spec, re-runnable at any time (before merging, after refactors, or later for drift). Runs **Axis 1 (Spec)** (completeness, correctness + adversarial pass, scope creep, coherence) and **Axis 2 (Standards & Smells)** (repo `CODING_STANDARDS.md` + Fowler smells + OWASP-aligned security baseline in `skills/engineering/spec-verify/standards.md`) separately without re-ranking, and closes with a per-axis summary and mismatch-direction verdict: spec stale → `/spec-edit`; code drifted → fix the code. Never edits code, checkboxes, or `Estado`. Runs as a forked subagent (`context: fork`, kept with `disable-model-invocation: true`) so it never sees the conversation that wrote the code; it cannot ask questions mid-run, so a missing or unknown argument lists the specs and ends, and it returns the full report verbatim for the main session to fix from, ending with direct next steps (a recommended option for each decision, the exact `/spec-edit` command, then `/spec-impl` when that edit adds plan steps or one paste-ready fix block when the spec does not change, the re-run command). When the audit is clean, the next step is `/spec-close`.

`/spec-retro [focus or NN-slug]` — optional post-spec retrospective on the agent's environment. Audits real session friction against 7 levers (automated checks, navigation, coding standards, steering-file bloat, tool economy, information access, domain vocabulary), enforcing the rule: mechanical errors → deterministic checks, judgement calls → `CODING_STANDARDS.md`, keeping `CLAUDE.md`/`AGENTS.md` thin. Proposes up to 5 ranked fixes and applies only what the human approves.

### Tickets bridge (optional)

A spec can be split into tracker tickets — one per implementation-plan group — before implementation. The ticket description carries `Spec: specs/NN-slug.md`, and the board tracks state and time while the spec remains the source of truth for scope. Working a ticket runs on a ticket work branch named by the project's convention (`feat/<slug>`, `feature/{id}-<slug>`, …); when `/spec-impl` finds that branch active, Phase 3 reuses it instead of creating a new one. The spec's optional `**Ticket:**` header line carries the task id used for branch and commit-scope naming. The order is: approve the spec → create the tickets → work each ticket with the ticket skill → merge per ticket. This keeps the board honest without duplicating the plan; for projects using OpenSpec the same bridge works with `Change: openspec/changes/<name>` and one ticket per `tasks.md` section.

## Distribution

The repo is consumed by users in two ways:

1. **skills.sh** (`npx skills@latest add elmerjacobo97/spec-flow-skills`) — auto-discovers public GitHub repos with `skills/**/SKILL.md`. Just push to GitHub.
2. **Multi-agent installer** (`scripts/install-to-agent.sh <agent>`) — translates skills for Cursor (`.cursor/rules/*.mdc`), Codex (`AGENTS.md` block + `.codex/skills/`), Antigravity (`.antigravity/skills/`), and opencode (`.opencode/commands/*.md`). Run from the _target_ repo, not this one.

`scripts/link-skills.sh` symlinks every skill into `~/.claude/skills` for local development.

## Git workflow

Git workflow: direct
Git host: github
Base branch: main

## No build or test commands

There is no package manager, build step, or test suite. All skills are plain Markdown files.
