# Engineering Skills

| Skill | What it does |
| --- | --- |
| [`spec-explore`](./spec-explore/SKILL.md) | No-stakes thinking partner before a spec exists: reads the code, compares 2-3 options with tradeoffs (including Design It Twice for interfaces), creates nothing. |
| [`spec`](./spec/SKILL.md) | Guides you through a 4-phase spec-driven design session (frontier questions with concrete examples, testing seams, Expand–Contract for wide refactors) and saves to `specs/NN-slug.md`. |
| [`spec-edit`](./spec-edit/SKILL.md) | Edits an existing spec in place — guided and minimal: impact analysis across sections, one preview confirmation, coherence check, and it never touches the state line. |
| [`spec-impl`](./spec-impl/SKILL.md) | Implements an `Aprobado` spec group by group on a `spec-NN-slug` branch (or the ticket branch) using vertical-slice TDD at pre-agreed seams, pausing after each group for review and commit. `--one-shot` skips the pauses. |
| [`spec-status`](./spec-status/SKILL.md) | Read-only board of every spec: state, progress, dependencies, flags, and a suggested next action per spec. |
| [`spec-verify`](./spec-verify/SKILL.md) | Read-only two-axis audit — Axis 1 (Spec completeness, correctness, adversarial cases, scope creep, coherence) and Axis 2 (Repo standards + Fowler smell baseline) — with a mismatch-direction verdict. |
| [`spec-close`](./spec-close/SKILL.md) | Closes an approved or implemented spec: state gate to `Implementado`, minimal memory sync, merge-danger check, separate commits grouped by purpose, and optional local merge (or spec-only close for `/git-flow`). Never pushes or opens PRs. |
| [`spec-retro`](./spec-retro/SKILL.md) | Post-spec environment retrospective: turns mechanical friction into deterministic checks, routes judgement calls to `CODING_STANDARDS.md`, and prunes steering-file bloat. |
