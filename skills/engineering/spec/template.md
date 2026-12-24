# Template for a useful spec

This file is the reference the `/spec` skill consults when generating specs. Each section includes its purpose and a minimal example. **It is not text to be copied verbatim** — it is the shape the skill must respect.

---

## Header

Every spec starts with metadata in a blockquote (no tables, no blocks, simple as shown below) format:

```markdown
# SPEC NN — Short, descriptive title

> **Status:** Draft
> **Depends on:** SPEC 01, SPEC 02
> **Ticket:** S4-06
> **Date:** YYYY-MM-DD
> **Objective:** A single sentence. If you need two sentences, the feature is too big.
```

**Valid states:** `Draft`, `In review`, `Approved`, `Implemented`, `Obsolete`.

> The labels above are the English defaults. The skills also accept equivalents in any language. Choose the set this way:
>
> 1. **`specs/` already has specs** → copy their labels and state names exactly, whatever language they use.
> 2. **First spec in the repo** → use the language the spec is written in, so labels and content never mix. Spanish: `**Estado:**` · `**Depende de:**` · `**Ticket:**` · `**Fecha:**` · `**Objetivo:**`, with states `Borrador` / `En revisión` / `Aprobado` / `Implementado` / `Obsoleto`.

**Ticket (optional):** the id of the tracker or sprint task this spec belongs to. Omit the line when there is none. `/spec-impl` and `/spec-close` use it to name the branch and the commit scope when the project defines such a convention. Equivalent labels (`Tarea`, `Task`) are matched by meaning, like the state labels.

**Objective rule:** one sentence that a human reads in 5 seconds and understands what is going to be built. If it doesn't fit in one sentence, split the feature.

---

## Section 1 — Why this spec exists (optional)

For specs that take non-obvious decisions or break project patterns, a brief section explaining the **why** of the work. Not the what — the what comes later.

For simple specs, omit it.

---

## Section 2 — Scope

Two explicit sub-blocks. **Both are mandatory.**

```markdown
## Scope

**In:**

- Concrete thing one.
- Concrete thing two.

**Out of scope (for future specs):**

- Something that could be done but not now.
- Something that came up in the conversation but is not in.
```

**Why "out" matters:** it captures the things the user mentioned during the question phase but were decided to be deferred. Without that record, during implementation there will be a temptation to slip them in "while we're at it".

---

## Section 2b — Architecture & Flow (Mermaid)

Include **at most one** clear, easy-to-scan **Mermaid** diagram showing the main flow or how the key modules connect (aim for ~5–10 nodes so anyone understands it in 5 seconds). Use real file/module names from the project. Pick the single diagram type that explains the feature best:

- `flowchart LR` / `flowchart TD` — components, pipelines, module boundaries.
- `sequenceDiagram` — API calls, webhooks, multi-step interactions.
- `stateDiagram-v2` — lifecycles, UI/entity states and transitions.

````markdown
## Architecture & Flow

```mermaid
flowchart LR
  UI["src/ui/scores.js"] --> Svc["ScoreService.recordScore()"]
  Svc --> Store["src/persistence.js (save:v1)"]
  Store -->|private mode| Mem["In-memory fallback"]
```
````

Quote node labels that contain parentheses, brackets, or colons so GitHub and Markdown viewers render them cleanly. Never add a diagram just for decoration — omit this section if the feature is straightforward and a diagram adds no real clarity.

---

## Section 3 — Data model

The concrete structures that appear or change. Use real code, not abstract pseudocode.

```markdown
## Data model

\`\`\`js
// Game state
const state = {
level: 1,
score: 0,
highScores: [/* { score, level, date } */],
};
\`\`\`

Conventions:

- Coordinates: origin top-left.
- Velocities in pixels/frame.
```

If the feature introduces no new data, write it explicitly: _"This feature introduces no new data structures. It reuses the model from SPEC 01."_

---

## Section 3b — Interface (only when there are screens)

What the user sees and which pieces build it, so nobody picks a component or a package during implementation.

```markdown
## Interface

| Part                 | Behavior                               | Component or package | Copied from                 |
| -------------------- | -------------------------------------- | -------------------- | --------------------------- |
| <screen or element>  | <what it does, empty and error states> | <name in this stack> | <existing file, or "none">  |

**New dependencies:** <package and version, reason, compatibility> or "No new dependencies".
```

**Rules:**

- Replace the placeholders with real names from the project's own stack. If a part has no equivalent in the project, say so.
- Describe behavior, including the empty, loading, and error states that apply.
- Leave out colors, sizes, and spacing: they come from the project's design.
- List a new package only when the project really needs one.

Omit the section when the feature has no screen. A new package with no screen goes in the decisions section.

---

## Section 4 — Implementation plan

Grouped checkbox steps. Groups are the unit of review: `/spec-impl` implements one group, stops, and waits for you to review and commit before the next. Each step must leave the system in a **functional and runnable** state. No "implement half and continue tomorrow".

```markdown
## Implementation plan

### Group 1 — <coherent phase: schema, backend, UI, wiring…>

- [ ] 1.1 Create file X with an empty skeleton.
- [ ] 1.2 Implement function A in X. Manual test: run Y, see Z.

### Group 2 — <next phase>

- [ ] 2.1 Wire X to existing module W.
- [ ] 2.2 ...
```

**Rules:**

- Group the steps under `###` headings. A group is a coherent, independently reviewable chunk — 2–5 steps, ending in a state you can commit.
- Steps use `- [ ]` checkboxes; `/spec-impl` ticks each one off (`- [x]`) as it completes it, so the plan doubles as the implementation progress log.
- Never pre-tick a step. A checked step means "implemented", not "planned".
- Each step must be commitable on its own.
- If a step requires more than 30–50 lines of code, split it.
- **Wide refactors (Expand–Contract):** when a cross-cutting change (renaming a shared symbol, changing a column type) cannot stay green in vertical slices, organize groups as **Expand** (add new alongside old) → **Migrate** (green batches per package/module) → **Contract** (delete old).
- The last step of the plan is **not** "test everything" — that is the acceptance criteria.

---

## Section 5 — Acceptance criteria

Start with a brief **Testing seams** block (when the project has a test suite and the spec has testable behavior) naming the public interface(s) tests will exercise, what they catch, and what they leave out. Prefer an existing, high-level seam (ideally one). Then list a boolean checklist where each item can be verified with yes or no.

```markdown
## Acceptance criteria

**Testing seams:**
- `ScoreService.recordScore()` + `loadHighScores()` — catches scoring rules, persistence round-trips, and fallback on disabled storage; leaves out visual canvas rendering.

- [ ] The game loads without errors in the console.
- [ ] Breaking a brick adds exactly 10 points.
- [ ] Reloading the page preserves the high-scores.
- [ ] With localStorage disabled, the game still runs and shows a "scores not saved" notice.
```

Cover the error and edge cases that would hurt most if broken, not only the happy path. For a subtle case, an optional `WHEN <action> THEN <result>` phrasing keeps it unambiguous: "WHEN the high-score list is empty THEN the scores screen shows 'No scores yet'."

At the end of a run, `/spec-impl` verifies these one by one and marks `- [x]` only the ones it can prove with real evidence (test suite, build, linter, or the check described). Everything else stays unchecked for the human to verify.

**Anti-patterns to avoid:**

- ❌ "That it works well." → not verifiable.
- ❌ "Good UX." → subjective.
- ❌ "No bugs." → not operational.
- ✅ "Pressing Esc pauses the game and shows the menu." → verifiable, boolean.

---

## Section 6 — Decisions taken and discarded

The section that has the most value 3 months from now. Capture **what you considered**, not just what you chose.

```markdown
## Decisions

- **Yes:** localStorage for persistence. Fits in <5MB and we don't need queries.
- **No:** IndexedDB. Overengineering for this case.
- **Yes:** versioned key (`save:v1`). Lets us migrate the schema later without breaking.
- **No:** cloud sync. Goes in another spec if it ever lands.
```

Each decision ideally has a brief reason. Decisions without a reason are the first ones to be questioned later.

---

## Section 7 — Identified risks (optional)

Only when there are non-obvious risks. Simple table:

```markdown
## Risks

| Risk                                  | Mitigation                                                                  |
| ------------------------------------- | --------------------------------------------------------------------------- |
| localStorage disabled in private mode | Fallback to in-memory object. The game still runs, it just doesn't persist. |
| Future incompatible schema            | Key includes `:v1`. Migration documented in `persistence.js`.               |
```

For small specs or very contained features, omit it.

---

## Final section — What is NOT in (reinforcement)

Repeat explicitly at the end what **will not** be done in this spec. This repetition is deliberate — the Scope section already says it, but at the end of the document it serves as a reminder when someone reads only the last lines.

```markdown
## What is **not** in this spec

- Visual editor (another spec if it ever lands).
- Multiplayer.
- Mobile version.

Each one of those, if it lands, goes in its own spec.
```

---

## Global rules about the whole document

- **One sentence per idea.** If a sentence has two commas and a semicolon, split it.
- **Concrete names.** If you say "the levels module", say `src/levels.js`. If you say "a key", give the exact string.
- **No TODOs.** A TODO in a spec means the decision was not made. Make it or note it as a pending decision with a reason.
- **No long executable code.** The spec describes; the code is written afterwards. Short snippets to illustrate data structures are fine; full functions are not.
- **Standard markdown.** No weird extensions. It must render on GitHub without surprises.
