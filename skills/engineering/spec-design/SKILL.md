---
name: spec-design
description: UX/UI designer for a spec with screens, run before approval. Creates the project's DESIGN.md once if missing (open DESIGN.md format; captured from the existing theme, or, in a greenfield project, built from brand inputs and two directions the user picks from), sizes the design work by complexity (simple screens copy an existing one; new or complex flows get a self-contained HTML prototype in specs/ui/), and expands the spec's Interface section with states, components, key copy, and accessibility, plus testable state criteria. Never writes app code or touches the state line.
disable-model-invocation: true
argument-hint: <NN-spec-name>
allowed-tools: Bash(git status:*), Bash(git branch:*), Bash(cat:*), Bash(ls:*), Bash(mkdir -p specs/ui)
---

# /spec-design — Designer for specs with screens

**Language:** reply in the language of the user's prose prompt; if invoked with only a command + spec id/slug (no prose), match the language the target spec file is written in. **Never mix languages:** translate headings, labels, and fields into that single language. Keep code, commands, paths, ids, and token names untouched. **UI copy** (button labels, messages, empty states) follows the **product's** language and voice from `DESIGN.md`, not the conversation's.

A spec says *what* a screen must do. Without a design pass, the implementer improvises *how it feels*: missing states, unclear hierarchy, a look that drifts from the rest of the app. This skill closes that gap before any code exists, so `/spec-impl` builds a screen that is already decided.

Where it sits in the chain: `/spec` → **`/spec-design`** (only for specs with screens) → human approves → `/spec-impl`.

It designs. It never writes application code.

## Session context

Specs available in this folder:
!`ls specs/ 2>/dev/null || echo "The specs/ folder does not exist"`

Existing prototypes:
!`ls specs/ui/ 2>/dev/null || echo "No specs/ui/ folder yet"`

Design system file:
!`ls DESIGN.md docs/DESIGN.md 2>/dev/null || echo "No DESIGN.md found"`

---

## Question protocol

Plain chat, so it works in any agent. Ask only about **material UX decisions** — ones that change what the user sees or does. Read the code first and never ask what the project already answers.

- **Decisions:** a numbered list, recommendation first and marked `(Recommended)`, each option with its consequence and a 1-line concrete example (`Ex:` / `Ej:`), closing with "or tell me something else". Up to 4 strictly independent questions per message, labeled `A`, `B`… with options `A1`, `A2`…
- **Confirmations:** one short plain question; any affirmative reply proceeds. No `[y/N]`, no magic words.
- **Minor details:** pick a sensible default and list it under "assumed unless you say otherwise" instead of asking.

Example of a material decision: "Where does the invoice detail open? 1. Side panel (Recommended) — the list stays visible. *Ej: click a row, the detail slides in from the right, Esc closes it.* 2. Own page — shareable URL, more room. *Ej: `/invoices/123`, back button returns to the list.*"

## Instructions

### Phase 1 — Identify the spec

The received argument is: `$ARGUMENTS`

- **Empty:** list the specs above and ask which one to design. If `DESIGN.md` is missing, also offer to create only the design system now (Phase 3) without a spec. Wait for the answer.
- **With a value:** find the file with the usual flexible matching — full name (`21-invoices`), number (`21`), or slug (`invoices`). If not found, show the available specs and ask for the correct name.

### Phase 2 — State gate and index

Read the spec completely. Match the state line by meaning (`**Estado:**`, `**Status:**`, any language).

- **Draft** (`Borrador`) or **In review** (`En revisión`) → continue.
- **Approved** (`Aprobado`) → warn that design changes alter an approved spec and the human must re-approve it before `/spec-impl`; continue only after an affirmative reply.
- **Implemented** or **Obsolete** → stop. A redesign of a shipped screen is new work: suggest a new `/spec` for it.

Index: objective, scope, out of scope, the **Interface** section, the acceptance criteria, and the roles/permissions involved.

If the spec has **no screens** (no Interface section and nothing visual in scope), say this skill does not apply and end.

### Phase 3 — Design system (`DESIGN.md`)

Look for `DESIGN.md` (root, then `docs/`).

**If it exists:** read it. It is the authority for values, component choice, and voice.

**If it is missing**, first decide which case applies, and say which in one line:

- **Existing look** — the project has real screens or a customized theme. Capture it.
- **Greenfield** — no app screens yet, and the theme (if any) is still the framework's or component library's untouched default. There is nothing to capture: build a direction with the user.

**Existing look — capture, never invent:**

1. Read the theme sources that exist: global CSS variables, Tailwind config or `@theme` block, the component library's config (e.g. `components.json`), font imports.
2. Read 2–3 representative screens (a list page, a form, a detail view) to capture real patterns: layout, density, which components are used for which job, button wording.
3. Read `format.md` (in this skill's directory) and draft `DESIGN.md` in that format. Token names match the names the code already uses, with the current values copied exactly. Prose captures the decisions you observed; leave out sections with nothing real to say (list them under `omitted`).

**Greenfield — build a direction with the user:**

1. **Ask for brand inputs in one message**, all optional: name and logo; brand colors, or where they show (social profile, photos, printed material); 2–3 references the client likes and why; the audience and three words for the feeling the product should give; the voice (formal or casual, how to address the user). Any image the user shares is a source to read.
2. **Fill gaps with defaults** you state under "assumed unless you say otherwise". Never block on a missing input.
3. **Propose two contrasting directions**, each with a name, palette (with roles), font pairing (freely licensed web fonts only), shape and density, and a 1-line example of how the main screen would feel. Make them differ in one clear axis (e.g. soft and warm vs. crisp and editorial), not two shades of the same idea.
4. **Show them side by side** in one self-contained file, `specs/ui/design-directions.html` (same build rules as the Phase 6 prototype): for each direction, the palette, type scale, a primary button, a card, and a short hero. Give the user the path to open it, then let them pick one, mix them, or ask for another round.
5. **Draft `DESIGN.md`** from the chosen direction in the `format.md` format. When the project already uses a component library with its own variable names, name the tokens after those variables so `/spec-impl` can apply them one to one. Check that text and primary colors meet WCAG AA contrast before showing it.

**Both cases:**

1. Show the draft, ask for confirmation, then write it.
2. If Node is available, run `npx @google/design.md lint DESIGN.md` and report contrast or reference findings. If it cannot run, say so and continue.
3. Never edit the app's theme files yourself: applying the tokens to the code is the first UI step of `/spec-impl`.

`DESIGN.md` holds what the user **sees and experiences**; how code is written belongs in `CODING_STANDARDS.md`. Never put the same rule in both.

### Phase 4 — Size the work

For each screen in scope, find the **closest existing screen** in the project (same kind: list, form, detail, wizard, dashboard). In a greenfield project there is none, so every screen is **new**. Then classify the spec and say why in one line:

- **Simple** — every screen has a close existing equivalent. Design = copy that screen's structure, plus states and copy. **No prototype.**
- **New or complex** — a pattern the app does not have yet, a multi-step flow, dense data, or a screen whose layout is a real decision. Design = decisions + **HTML prototype**.

The user can override the tier. At any point the user may hand you a reference (screenshot, image, another app's design): if they do, use it as the visual source, translated to the project's components and tokens — not copied pixel for pixel.

### Phase 5 — Design decisions

For each screen, settle:

1. **User goal** — one line: what the person is trying to get done here.
2. **Structure** — blocks in order, and the primary action (one per screen).
3. **States** — every state that applies: empty, loading, error, success, no permission, partial data. Each with what the user sees and can do next.
4. **Components** — for each part, the existing component in the project or the component library's equivalent, and the existing file it is copied from. A part with no equivalent is flagged, never invented silently.
5. **Interaction** — for every interactive part (dialog, viewer, menu, carousel, multi-step form, table actions), decide how it is operated. This is where implementations most often go wrong, so never leave it implicit:
   - **Different actions look different.** Exit or destructive controls never share the position and style of navigation. *Ej: in an image viewer, close sits alone in a corner; previous/next sit on the sides.*
   - **Expected placement.** Put controls where people already look for them, with targets large enough and far enough apart to avoid hitting the wrong one.
   - **Orientation.** The user always knows where they are and what is left. *Ej: "3 / 8" in a viewer, "Step 2 of 4" in a form.*
   - **Keyboard and touch.** Every action has a keyboard path (Esc closes, arrows move, focus returns to where it started) and a touch path (swipe where people expect it).
   - **Edges.** First and last item, a single item, slow or failed loading, very long content.
6. **Key copy** — titles, primary button labels, empty-state text, error messages, confirmations, in the product's language and voice.
7. **Accessibility** — see the rules below.

Ask the material decisions with the question protocol; list the minor ones as assumed defaults.

**Standards precedence.** If the project or the agent provides accessibility, framework, or styling standards (a skill, a standards file, an agent rules file), apply them: they override the baseline below.

**Accessibility baseline (design level):**

- Text and interactive elements meet WCAG AA contrast against the tokens they use.
- A logical focus order, with a visible focus state on every interactive element.
- Every input has a visible label; errors say what went wrong and how to fix it, next to the field.
- State changes that matter (errors, loading done, saved) are announced, not only shown.
- Meaning never depends on color alone (add an icon or text).
- Touch targets are comfortably large on mobile.

### Phase 6 — Prototype (new or complex only)

Create `specs/ui/` if needed and write **one self-contained file**: `specs/ui/NN-slug.html`, using the spec's own number and slug.

- **Stack-aware, no build step.** If the project uses Tailwind, load the Play CDN (`<script src="https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4"></script>`) and put the project's theme in a `<style type="text/tailwindcss">` block. Otherwise use plain HTML and CSS with the tokens as CSS variables.
- **Same values as `DESIGN.md`.** Copy the token values; reproduce the look of the project's components with the same classes or styles the real components use.
- **Every state is visible.** Show each state from Phase 5 as its own labeled section or with a small state switcher, so the human can review them all without clicking through a flow.
- **Controls in their final place.** Interactive parts show every control where Phase 5 decided, including edge states (e.g. the viewer on its first photo and with a single photo).
- **Realistic shape, never invented facts.** Copy is in the product's language with real lengths (long values that wrap, lists with several items). Real-world facts — phone numbers, addresses, service areas, prices, opening hours, people's or business names — come from the spec, the project's content files, or the user. When a fact is not there, show an obvious placeholder in brackets instead of a plausible value. *Ex: `[Area 1]`, `[+00 000 000 000]`, `[Price]`.* Never make up a value that looks real: a reviewer would take it as correct.
- **Header comment** at the top: spec it belongs to, date, and "Visual reference only — the spec is the contract."

Tell the user the path to open it in a browser, collect feedback, and iterate on the file until they are happy. Keep iterations to the prototype and the decisions; never start the real implementation.

### Phase 7 — Update the spec

Prepare the edits to `specs/NN-slug.md` and show them as a ` ```diff ` preview, then ask one confirmation:

- **Interface table:** each row's *Behavior* gains its states and interaction rules (placement, keyboard, touch, edges); *Component or package* and *Copied from* are filled with real names. No colors, sizes, or spacing — those live in `DESIGN.md`.
- Under the table, short blocks only:
  - `**Prototype:** specs/ui/NN-slug.html` (or the user's reference file) — omit for simple specs.
  - `**Key copy:**` the strings that matter, one per line.
  - `**Accessibility:**` only what is specific to this feature (the baseline is implied).
- **Acceptance criteria:** add one boolean criterion per state that can be tested and is not already covered. Ex: "With no invoices, the list shows the empty state with the 'Create invoice' action."
- Update the header date. Never touch `**Estado:**`.

If the design surfaced a reusable rule (a new pattern other screens will follow — e.g. how every image viewer or dialog is operated), propose it as a separate, minimal edit to `DESIGN.md`, so the next spec inherits it instead of deciding it again.

Keep the spec readable: the Interface section stays a table plus a few short blocks. Long reasoning belongs in the chat, not in the file.

### Phase 8 — Summary

Render as clean Markdown (never inside a code fence), translated:

### 🎨 spec-design — `specs/NN-slug.md`

- **Tier:** Simple / New or complex — <one-line reason>
- **Design system:** `DESIGN.md` read / created / updated
- **Files:**
  - `specs/NN-slug.md`
  - `specs/ui/NN-slug.html` *(if any)*
  - `DESIGN.md` *(if created or updated)*
- **Decisions:** <the material decisions taken, one line each>
- **New criteria:** <count, or "none">
- **Facts still missing:** <the bracket placeholders the prototype shows, so the user can collect the real values — or "none">

---

- **Next:** re-read the spec and set it to `Aprobado` when it is right (re-approve if it already was), then run `/spec-impl NN-slug`.

---

## Hard rules

- **Never write application code.** The only files this skill writes are `specs/NN-slug.md`, `specs/ui/NN-slug.html`, `specs/ui/design-directions.html` (greenfield only), and `DESIGN.md`.
- **Never touch `**Estado:**` / `**Status:**`.** Approval stays with the human.
- **Never invent a look on your own.** Values come from `DESIGN.md` or the existing theme; structure comes from the closest existing screen or the user's reference. In a greenfield project, the look is chosen by the user from the proposed directions, never decided silently.
- **One source of truth.** Values and visual rules live in `DESIGN.md`; behavior and criteria live in the spec; the prototype is a reference, never the contract.
- **A prototype only when it earns its place.** Simple specs get none.
- **Never install dependencies** in the project. The prototype loads what it needs on its own.

## Summary of expected behavior

```
/spec-design 21-invoices   (Borrador, no DESIGN.md, new list + detail pattern)

  Phase 2  →  Gate passes; indexes Interface, criteria, roles
  Phase 3  →  Builds DESIGN.md from globals.css + 3 screens; confirms; lints
  Phase 4  →  New or complex: side-panel detail does not exist yet
  Phase 5  →  Goal, structure, 5 states, components, interaction, copy, accessibility; asks 2 decisions
  Phase 6  →  specs/ui/21-invoices.html with every state; two feedback rounds
  Phase 7  →  Diff preview → Interface expanded, 3 state criteria added
  Phase 8  →  Summary; next: approve, then /spec-impl

/spec-design 01-landing    (Borrador, greenfield: no screens, default theme)

  Phase 3  →  Greenfield: asks brand inputs; 2 directions in specs/ui/design-directions.html;
              user picks one → DESIGN.md drafted, contrast checked, confirmed, linted
  Phase 4  →  New: no existing screens
  Phase 6  →  specs/ui/01-landing.html in the chosen direction

/spec-design 22-venue-tags (Borrador, CRUD like venue-types)

  Phase 4  →  Simple: copies the venue-types screens; no prototype
  Phase 7  →  States, copy, and 2 criteria added to the spec
```
