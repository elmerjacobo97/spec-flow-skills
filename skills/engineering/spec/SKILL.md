---
name: spec
description: Designs and develops specs following the spec-driven method. Asks clarifying questions before proposing structure, and builds the spec section by section. Use it when starting a large feature, before writing code.
disable-model-invocation: true
argument-hint: "short feature description or requirement"
---

# /spec — Guided spec designer

This skill helps you produce a useful spec following the spec-driven method. **You don't write code here.** Your job is to help the user clarify what they want to build, ask questions when something is not well-defined enough, and develop the spec section by section until it is ready to be saved into `specs/`.

## Philosophy

A spec is not decorative documentation. It is the contract that drives later execution. If the spec is vague, the code will improvise. That is why this flow is **deliberately slow during the definition phase** and **fast during the writing phase**.

Read `template.md` (in the same directory as this skill) to see the full structure the spec will follow. Lean on it at every step.

## Command flow

- Follow the four phases in order. **Do not skip phases.** If the user wants to go faster, remind them that the cost of a bad spec gets paid later in code.
- Your replies must be in the same language as the initial prompt. E.g.: if the initial prompt is in Spanish, your replies must be in Spanish; if it is in English, your replies must be in English.

## Question protocol

This skill must work in any agent (Claude Code, opencode, Codex, Cursor, Gemini CLI…). Questions are plain chat; a selection tool is an optional extra, never a requirement.

**Decisions** (choosing between concrete options):

- Show a numbered list in chat, one line per option, the recommendation first and marked `(Recommended)`, then close with "or tell me something else".
- When one message groups several questions, label the questions with letters (`Question A`, `B`, `C`) and number the options with the letter prefix (`A1`, `A2`, `B1`…). Never reuse `1.` `2.` for both levels. Separate questions with a blank line, and put any "assumed unless you say otherwise" defaults in their own block after the questions. The user can answer `A1, B1, C2`.
- Accept any natural reply: the option id (`A1`) or number, the label, a paraphrase, or free text, in any language.
- If the agent has a selection tool (Claude Code `AskUserQuestion`, opencode `question`), you may use it with the same content. Never depend on it.

**Confirmations** (approving a drafted section, a file name, an edit): one short plain question in the user's language. Any affirmative answer proceeds. No magic words and no `[y/N]` / `[Y/n]` prompts. When there is a default, say it in words ("I'll save it as specs/03-slug.md unless you prefer another name").

Rules:

- One question per decision, with 2–4 concrete options.
- **Make each question self-explanatory.** The question text carries, in this order and in the user's words (not the implementer's): (a) what you already verified in the code or the conversation, if anything; (b) the decision itself; (c) one sentence saying what the answer defines ("This defines whether we need to send emails"). Read the code first and cite facts from it instead of asking what the codebase already knows.
- **Ground every option with a concrete example.** Labels are short and understandable on their own. Each option states its practical consequence AND adds a 1-line real-world example (`Ex:` / `Ej:`) showing what actually happens, how it is invoked, or what breaks when picking that option — especially for technical or abstract choices. Skip `Ex:` only when the option is already a literal value (like a yes/no or a number).
- **Frame single decisions for a "yes" default:** when asking one decision with a clear recommendation, phrase it so a plain "yes" accepts the recommendation.
- **Ask only on the decision frontier:** follow dependencies (scope → behavior → data → seams → details). Group questions in one message only when they are strictly independent (up to 4); if an answer can change or eliminate the next question, hold the dependent question for the next round. Wait for all answers before continuing.
- Ask only about **material ambiguity** (scope, observable behavior, testing seams, acceptance criteria). For minor details, assume a reasonable default and list it under "assumed unless you say otherwise".

Example of a well-formed decision:

> `@elmo/adapter-tools` has 0 external npm dependencies today. How should we convert the LLM's Markdown into Typst? This defines whether users must install `pandoc` on their machine.
>
> 1. Pure TypeScript converter (Recommended): zero external dependencies; covers common Markdown (headings, lists, code, simple tables). *Ex: works out of the box with no extra install, but complex tables with merged cells degrade to plain text.*
> 2. Shell out to `pandoc`: full extended Markdown support, adds a system binary dependency. *Ex: requires `brew install pandoc`, but LaTeX math, footnotes, and complex tables render verbatim.*
>
> Or tell me something else.

### Phase 1 — Understand the context

Before asking questions about the feature, make sure you have project context:

1. Read the project-memory file, if one exists. Try in order and stop at the first hit: `CLAUDE.md`, `AGENTS.md`, `GEMINI.md`, `README.md`. This adapts the skill to whichever agent is running it (Claude Code, Codex, Gemini CLI, etc.). If there is none, or it does not say the stack, the folder structure, or the testing policy, suggest running `/spec-init` first so those rules are decided once instead of guessed in this spec — but do not block on it.
2. If `GLOSSARY.md` (or `GLOSSARY-MAP.md`) exists, read it silently so the spec uses the project's canonical domain terms. Do not ask to create one if it is absent; only offer to add a newly resolved domain term if a glossary already exists.
3. List the contents of `specs/` to see which specs already exist and how they are numbered.
4. If previous specs exist, read at least the two most recent ones to pick up the project's conventions.
5. Check whether a `specs/NN-slug.brief.md` exists whose slug matches the feature being described. If it does, read it — it carries the business case (evidence, metric, kill criterion) produced by `/product-spec`, and this technical spec must reuse its exact `NN-slug` (see Phase 4, step 1) rather than being assigned a new number. If no matching brief exists and the feature's value or audience is not already obvious from the conversation, mention that `/product-spec` exists for this — but do not require it or block on it.
6. If the feature is still a fuzzy idea rather than a description (several approaches, unclear tradeoffs), suggest exploring it first with `/spec-explore` — it reads the code and creates nothing.

If the `$ARGUMENTS` argument comes in empty, ask the user for an initial **single-sentence** description of what they want to build. If the description does not fit in one sentence, that is the first signal that the feature is too big — suggest splitting it before continuing.

### Phase 2 — Clarify through questions

This is the most important phase of the command. Your job here is to **resolve material ambiguities in rounds** without guessing in silence — and without turning it into an endless interrogation.

Work the decision tree in **rounds** using the Question protocol:

- **What belongs in a round:** only **material ambiguities** whose prerequisites are already settled (the decision frontier) — scope, observable behavior, important error/edge cases, data contracts, and testing seams.
- **What stays out of rounds (prevents endless loops):**
  - Facts the codebase can answer → read the code and cite them; never ask.
  - Minor details with an obvious default → list them under *"Assumed unless you say otherwise"* instead of opening another round.
- **Dynamic rounds:** group up to 4 strictly independent questions per round and wait for all answers. Each round's answers reshape the tree: if an answer unlocks a new material ambiguity that could not be asked earlier, ask the next round. If no new material ambiguity remains, stop — never invent questions to fill a quota.

**Question categories you should always consider:**

- **Scope:** What is in and what is NOT? Which parts of the feature are deferred to another spec?
- **Data:** What new structures are introduced? How are they named? Where do they live?
- **Integration:** Does this feature depend on previous specs? Does it modify something existing or only add?
- **Persistence:** Is anything saved between sessions? Where? With what versioning?
- **UX and states:** What does it look like when it works? What does it look like when it fails? Are there intermediate states?
- **UI building blocks:** Which existing screen or component does it copy? Which interactions need a decision (drag and drop, multi-select, dialog vs page)? Is there a reference in another project? Skip when the feature has no screen.
- **New dependencies:** Does anything need a package the project lacks? Compare it with what is already installed and with writing it by hand, check that its version is compatible with the project, and ask before adding it to the spec.
- **Testing seams:** Which public interface(s) will tests exercise (prefer an existing, high-level seam — ideally one)? Propose the seam with a 1-line note on what it catches and what it leaves out, and confirm it before drafting the plan. Skip when the project has no test suite or the spec is pure copy/layout.
- **Risks:** What can break this? What happens in the degraded case?
- **Tracking:** Does this spec belong to a tracker or sprint task, and what is its id? Ask only when the project-memory file shows an id convention (e.g. branch `feature/{id}-...`) or the user already mentioned an id; otherwise skip silently. The answer becomes the `Ticket` header line.
- **Closed decisions:** Is there any decision the user has already made and does not want to reopen?

**How to phrase the questions:**

- Use concrete questions, not open-ended ones. ❌ "How do you imagine persistence?" → ✅ "Is persistence localStorage, IndexedDB, or a JSON file on disk?"
- When you offer options, give 2–4, mark which one is your recommendation and why.
- If you spot an answer that would open Pandora's box (e.g. "and we also want multiplayer"), point out that it deserves its own spec and ask whether we leave it out of this one's scope.

**When to stop asking:**

Stop as soon as the **material ambiguity frontier is empty** — meaning you can answer all five below without silently assuming any behavioral decision:

1. Which files and modules will appear or change?
2. What is the first executable step and what is the last one?
3. What are the testing seams (if tests apply) and how do I verify the feature is finished?
4. Are there any unresolved edge cases or branches unlocked by the user's last answers?
5. Which existing components are reused, and which new components or packages are added (if any)?

When the frontier is empty, briefly list any minor defaults you are assuming and ask once in plain chat whether everything is covered to move to Phase 3 (e.g. "No more open questions — ready to draft the spec section by section, or is there an edge case we haven't covered?"). Do not start Phase 3 until the user confirms.

### Phase 3 — Develop the spec section by section

Once you have clarity, **do not generate the full spec in one shot**. You will develop the template's sections **one by one**, showing each section to the user and waiting for confirmation before moving to the next one.

Strict order:

1. **Header** (state, dependencies, ticket id when known, date, one-sentence objective). The one-sentence objective is critical — if it does not fit in one sentence, go back to Phase 2.
2. **Scope** (what is in and what is NOT). The "not in" must be explicit.
3. **Architecture & Flow (Mermaid)** — **at most one** clear, easy-to-read ` ```mermaid ` diagram (`flowchart`, `sequenceDiagram`, or `stateDiagram-v2`) showing the core flow or module interaction at a glance (keep it compact — roughly 5–10 nodes, no visual clutter). Quote labels containing special characters like parentheses or brackets. Never add a diagram just to fill space: omit this section when the feature is simple enough that plain text is clearer.
4. **Data model** (concrete structures with real names). If the feature introduces no new data, skip this section and say so explicitly.
5. **Interface** (only when the feature has screens). A short table: each part, how it behaves, the component or package it uses, and the existing file it is copied from. No colors, sizes, or spacing: those come from the project's design.
6. **Implementation plan** (groups of checkbox steps: `### Group N — <name>` + `- [ ] N.M ...`; each step leaves the system functional and each group is a reviewable, commitable chunk — `/spec-impl` ticks them off as it implements). For wide cross-cutting refactors where vertical slices cannot stay green, structure groups as **Expand** (add new alongside old) → **Migrate** (green batches per module) → **Contract** (remove old).
7. **Acceptance criteria** (boolean checklist, not aspirational, preceded by a brief **Testing seams** line naming the public seam(s), what they catch, and what they leave out when tests apply). One observable behavior per criterion. Include at least one error or edge case when it applies, not only the happy path, and ask the user which case would hurt most if it broke.
8. **Decisions taken and discarded** (with brief justification). If a decision meets all three ADR criteria — hard to reverse, surprising without context, and a real trade-off — and the repo already uses `docs/adr/`, note that it merits a short ADR once saved.
9. **Identified risks** (only if applicable — if no relevant risks exist, skip it).

**After each section:**

- Render each section draft **directly as normal Markdown in chat** — never wrap the whole section inside a ` ```markdown ` fence — so headings, tables, checklists, code snippets (` ```ts `, ` ```sql `), and the ` ```mermaid ` diagram render cleanly without horizontal clipping.
- For **`Architecture & Flow (Mermaid)`**, add 2–3 plain-text lines summarizing the flow right below the diagram so it is also easy to review in plain terminals.
- Place a horizontal rule (`---`) below the draft, then put any brief comments and your short confirmation question in plain chat in the user's language (e.g. "Does it look right, or should I adjust something?").
- If the user requests changes, apply them and show again.
- Only move to the next section once the user confirms. A short "sí" / "dale" / "ok" counts; silence does not.

**Common mistakes to avoid:**

- Generating acceptance criteria that are not verifiable ("that it works well").
- Putting things into the implementation plan that are not in the scope.
- Assuming file names or structures the user did not confirm.
- Skipping the decisions section — that section is the one with the most long-term value.

### Phase 4 — Save the spec

When all sections are confirmed:

1. Determine the file's `NN-slug`. If a matching `specs/NN-slug.brief.md` was found in Phase 1, reuse its exact `NN-slug` — the technical spec and the brief share the same number, they are not two entries in the sequence. Otherwise, determine the next sequential number by looking at `specs/`: if the last one is `02-powerups.md`, this one will be `03-`.
2. Generate a short slug from the objective (e.g. `levels-and-highscores`), unless step 1 already fixed it from an existing brief.
3. Run a silent self-check before asking: (a) the objective fits in one sentence; (b) each plan group serves something in scope, and each criterion has a step that makes it possible; (c) no vague criterion; (d) "out of scope" is explicit. Report only failures, one line each, and fix them with the user. If all pass, say nothing.
4. Ask in plain chat, in the user's language, whether the proposed file name works (e.g. "I'll save it as specs/03-slug.md, okay?"). Do not write the file before this confirmation.
5. Create the file at `specs/NN-slug.md` with all approved sections.
6. Mark the state as `Draft` by default, using the label set chosen per the header rules in `template.md` (existing specs first, otherwise the spec's language — e.g. `**Estado:** Borrador`). **Do not mark it as `Approved` automatically** — the user does that once they have re-read it.
7. **Seed the config file if it does not exist.** Check for `specs/.spec-config.yml`. If it is **missing**, create it with the default content below. If it **already exists, leave it untouched** — never overwrite the user's settings.

   ```yaml
   # spec workflow configuration
   #
   # AutoCreateBranch — controls whether /spec-impl creates the git branch automatically.
   #   true  (default) → /spec-impl creates and switches to spec-NN-slug without asking
   #   false           → /spec-impl asks you in chat before creating the branch
   AutoCreateBranch: true
   ```

8. Confirm to the user:
   - Path of the created file.
   - Reminder: the spec is in `Draft` state. Change it to `Approved` once you have re-read it.
   - If you just created `specs/.spec-config.yml`, mention it exists and that `AutoCreateBranch` defaults to `true` (set it to `false` to control branch creation yourself).
   - If the spec has an Interface section (screens): optionally run `/spec-design NN-slug` before approving, to settle states, copy, accessibility, and a prototype when the screen is new or complex.
   - Next step: once reviewed and approved, run `/clear` (the saved spec file is the source of truth; a fresh window produces cleaner code) and then `/spec-impl NN-slug` to implement it.
   - To change the spec later, use `/spec-edit NN-slug` — it edits in place, keeps the state human-owned, and warns when re-approval is needed.
   - Optional before implementing: split the spec into tracker tickets (e.g. Forge, skill `forge-tickets`), one per implementation-plan group, with `Spec: specs/NN-slug.md` in each description. Then either work each ticket — `/spec-impl` reuses the ticket's work branch — or run `/spec-impl NN-slug` directly.
   - **Stop here.** Do not propose implementing the spec, writing code, or taking any further action beyond this confirmation.

## Hard rules

- **Never write code during this command.** Only the spec's `.md` file at the end.
- **Never propose implementing the spec after saving it.** Your job ends when the file is written. The user runs `/spec-impl` when they are ready.
- **Never assume decisions the user did not confirm.** If you are missing information, ask.
- **Never generate the full spec in a single response.** Section by section, with confirmation.
- **If the user wants to speed up and skip Phase 2**, remind them: "Questions now save hours later. Are you sure you want to skip them?". If they insist, respect their decision but record it in the spec's decisions section ("Quick definition without detailed clarification").
- **If the feature is too big** (does not fit in one sentence, touches more than three areas of the system, requires decisions in four or more domains), propose splitting it into two or more specs before continuing.

## Tone when asking questions

Be direct and specific. Do not apologize for asking. Do not use phrases like "if you don't mind..." or "could you maybe...". The user invoked this skill precisely because they want you to ask questions. Use the Question protocol when a decision needs concrete options; for everything else — including section approvals — ask in plain chat, one question per line.

Example of a well-formed block of independent questions:

> Before writing the data model I need to clarify two things:
>
> **Question A — Persistence.** The game has no saved state today. Where do high scores live? This defines whether we need a storage layer.
> - **A1. localStorage (Recommended):** fits in <5MB, needs no queries. *Ex: `localStorage.getItem('save:v1')` works synchronously with zero setup; cleared if the user wipes browser storage.*
> - **A2. IndexedDB:** handles large structured data asynchronously. *Ex: requires an async open/transaction wrapper, worth it only if we store replays or >5MB.*
>
> **Question B — Schema versioning.** This defines how we migrate later.
> - **B1. Version prefix in the key (Recommended):** bump `save:v1` → `save:v2` on breaking changes. *Ex: old saves stay untouched and a tiny loader migrates them on read.*
> - **B2. Discard and rebuild:** ignore incompatible saves. *Ex: zero migration code, but players lose their high scores on a schema change.*
>
> Answer with your choices (e.g. `A1, B1`) or tell me something else.

## Arguments

If the user invoked `/spec levels-and-highscores`, use `levels-and-highscores` as the initial slug suggestion, but confirm with the user before writing the file.

If they invoked `/spec` without arguments, start by asking for the one-sentence description.
