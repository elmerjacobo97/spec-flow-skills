# Engineering Skills

| Skill | What it does |
| --- | --- |
| [`spec-init`](./spec-init/SKILL.md) | Project foundation, once before the first spec: reads what the code answers, sizes the project, asks only the gaps (product, architecture, testing policy, code rules), and writes a thin memory file plus only the docs with real content. Re-run to fix drift. |
| [`spec-explore`](./spec-explore/SKILL.md) | No-stakes thinking partner before a spec exists: reads the code, compares 2-3 options with tradeoffs (including Design It Twice for interfaces), creates nothing. |
| [`spec`](./spec/SKILL.md) | Guides you through a 4-phase spec-driven design session (frontier questions with concrete examples, testing seams, Expand–Contract for wide refactors) and saves to `specs/NN-slug.md`. |
| [`spec-design`](./spec-design/SKILL.md) | Designer for specs with screens, before approval: creates `DESIGN.md` once (open DESIGN.md format) from the existing theme, or from brand inputs and two directions you pick from in a new project, copies the closest screen for simple work or builds an HTML prototype in `specs/ui/` for new or complex flows, and expands Interface with states, copy, accessibility, and state criteria. |
| [`spec-edit`](./spec-edit/SKILL.md) | Edits an existing spec in place — guided and minimal: impact analysis across sections, one preview confirmation, coherence check, and it never touches the state line. |
| [`spec-impl`](./spec-impl/SKILL.md) | Implements an `Aprobado` spec group by group on a `spec-NN-slug` branch (or the ticket branch) using vertical-slice TDD at pre-agreed seams, pausing after each group for review and commit. `--one-shot` skips the pauses. |
| [`spec-qa`](./spec-qa/SKILL.md) | Black-box acceptance tests in a forked subagent: writes new tests from the spec's criteria with the project's own runner (e2e, component, or HTTP per criterion), runs them, and reports passed / failed / not verified. Never fixes code. |
| [`spec-status`](./spec-status/SKILL.md) | Read-only board of every spec: state, progress, dependencies, flags, and a suggested next action per spec. |
| [`spec-ui-review`](./spec-ui-review/SKILL.md) | Visual and interaction review in a forked subagent: opens the running app in a real browser, walks every screen and state of the spec on mobile and desktop, and reports findings with screenshots against the spec, `DESIGN.md`, and a usability baseline. Never fixes code. |
| [`spec-verify`](./spec-verify/SKILL.md) | Read-only two-axis audit — Axis 1 (Spec completeness, correctness, adversarial cases, scope creep, coherence) and Axis 2 (Repo standards + Fowler smell baseline) — with a mismatch-direction verdict. |
| [`spec-close`](./spec-close/SKILL.md) | Closes an approved or implemented spec: state gate to `Implementado` and minimal memory sync. Never commits, merges, pushes, or opens PRs; git stays with you. |
| [`spec-retro`](./spec-retro/SKILL.md) | Post-spec environment retrospective: turns mechanical friction into deterministic checks, routes judgement calls to `CODING_STANDARDS.md`, and prunes steering-file bloat. |
