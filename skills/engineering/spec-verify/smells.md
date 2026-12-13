# Standards & Smell Baseline for `/spec-verify`

Used by **Axis 2 (Standards & Smells)** of `/spec-verify`.

## Precedence rules

1. **Repo standards win:** if the repository has `CODING_STANDARDS.md`, `CONTRIBUTING.md`, or explicit coding rules in `CLAUDE.md`/`AGENTS.md`, those override this baseline.
2. **Smells are judgement calls, never hard violations:** tag smells as `SUGGESTION` (or `WARNING` only when they introduce clear maintenance or bug risk). Hard violations of explicit repo standards are `WARNING` or `CRITICAL` depending on impact.
3. **Skip what tooling already enforces:** never report formatting, unused imports, or lint/type errors that the project's linter, formatter, or typechecker already checks.

## Fowler Smell Baseline (what it is → how to fix it)

- **Mysterious Name:** identifier hides intent or contradicts `GLOSSARY.md` → rename to match the domain concept.
- **Duplicated Code:** same non-trivial logic repeated across hunks → extract into a shared helper/module once the shape is clear.
- **Feature Envy:** function reaches repeatedly into another module's internals → move the behavior onto the module that owns the data.
- **Data Clumps:** same 3+ parameters travel together across signatures → group into a named type/object.
- **Primitive Obsession:** raw strings/numbers carrying domain rules or invariants → introduce a narrow type or parser at the boundary.
- **Repeated Switches:** same tag/status discriminated in multiple places → centralize behind a single dispatch table or polymorphic seam.
- **Shotgun Surgery:** one small logical change forces edits across many unrelated files → deepen the module so the concern lives in one place.
- **Divergent Change:** one module changes for multiple unrelated reasons → split along responsibility seams.
- **Speculative Generality:** hooks, flags, or abstractions built for a single hypothetical caller → inline/delete until a second real caller exists.
- **Message Chains:** `a.b().c().d()` coupling caller to object graph → expose one direct method on the owning module.
- **Middle Man:** pass-through wrapper that adds no invariants or leverage → delete it and call the underlying module directly.
- **Refused Bequest:** subclass/adapter ignores or throws on part of the interface it implements → narrow the interface or prefer composition.
