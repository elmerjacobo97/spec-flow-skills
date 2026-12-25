---
name: spec-ui-review
description: Visual and interaction review of the screens an implemented spec built. Opens the running app in a real browser (Playwright CLI, a Chrome DevTools MCP server, or the agent's browser extension), walks every screen and state from the spec's Interface on mobile and desktop, and compares what it sees against the spec, DESIGN.md, the prototype, and a usability baseline. Reports findings with screenshots. Never edits code, the spec, or DESIGN.md.
disable-model-invocation: true
argument-hint: "<NN-spec-name> [url] [--headed]"
context: fork
allowed-tools: Bash(git status:*), Bash(git branch:*), Bash(cat:*), Bash(ls:*), Bash(curl -sI:*), Bash(playwright-cli:*), Bash(mkdir -p:*)
---

# /spec-ui-review — Visual and interaction review of a spec's screens

**Language:** reply in the language of the user's prose prompt; if invoked with only a command + spec id/slug (no prose), match the language the target spec file is written in. **Never mix languages:** translate every heading, label, and severity tag (`Blocks use` / `Confusing` / `Polish` → e.g. `Bloquea` / `Confunde` / `Pulido` in Spanish). Keep code, commands, paths, and ids untouched.

`/spec-verify` reads code; `/spec-qa` checks behavior through tests. Neither looks at the screen. A feature can pass both and still confuse people: a close button that looks like "next", a viewer with no sense of position, a focus ring nobody can see. This skill is the person who opens the page and uses it.

It reviews. It never fixes what it finds.

**Runs isolated.** Where the agent supports it, this skill runs in a forked subagent that does not see the conversation that built the screens, and keeps its screenshots out of the main session. A forked run cannot wait for the user's reply, so every point below that would ask a question instead reports and ends.

Where it sits in the chain: `/spec-impl` → (`/spec-qa`) → **`/spec-ui-review`** → `/spec-verify` → `/spec-close`. Optional, only for specs with screens, and re-runnable.

## Session context

Current branch:
!`git branch --show-current`

Specs available in this folder:
!`ls specs/ 2>/dev/null || echo "The specs/ folder does not exist"`

Prototypes and design system:
!`ls specs/ui/ DESIGN.md docs/DESIGN.md 2>/dev/null || echo "No prototypes or DESIGN.md found"`

Playwright CLI:
!`playwright-cli --version 2>/dev/null || echo "Playwright CLI not available"`

---

## Instructions

### Phase 1 — Identify the spec and options

The received argument is: `$ARGUMENTS`

- **Spec** — first token. Empty → list the specs above, tell the user to re-run with one (`/spec-ui-review <NN-slug>`), and end. Find it with the usual flexible matching (full name, number, or slug); not found → list the specs and end.
- **URL** — optional, any token starting with `http`. The page or base URL to review.
- **`--headed`** — optional. The user wants to watch the browser while you work.

### Phase 2 — Gate and index

Read the spec completely. Match the state line by meaning (`**Estado:**`, `**Status:**`, any language).

- **Approved** with at least one plan step checked, or **Implemented** → continue.
- Anything else → say there is nothing built to review yet and end.
- No screens (no Interface section and nothing visual in scope) → say this skill does not apply and end.

Index the review targets:

- The **Interface** section: screens, states, components, interaction rules, key copy, accessibility notes.
- The **acceptance criteria** that describe something visible (states, messages, controls).
- The linked **prototype** (`specs/ui/NN-slug.html` or the user's reference), if any.
- The **Copied from** screens named in the Interface table. Simple specs have no prototype: the screen they copied is their visual reference.
- `DESIGN.md` (root, then `docs/`): tokens and visual rules.
- Read `heuristics.md` (in this skill's directory): the usability baseline.

### Phase 3 — Open the app

**URL** — the app must already be running. **Never start a dev server, a build, or a preview yourself**: the user owns the servers and the ports.

1. Take the expected URL, in this order: the argument; a local URL the project-memory file or README gives; the port in the framework's config, or the framework's default port.
2. Check it answers with one request (`curl -sI <url>`). Do not scan other ports.
3. **It answers** → continue.
4. **It does not answer** → stop before opening any browser. Tell the user the app is not running at that URL, give the project's own dev command from its manifest (e.g. `pnpm dev`) so they start it in their terminal, and tell them to re-run `/spec-ui-review NN-slug`, adding the URL if it runs somewhere else. End.

**Browser**, in this order, using the first one available:

1. **Playwright CLI** (`playwright-cli`). `playwright-cli open <url>`, adding `--headed` when the user asked for it. Then `snapshot` for element refs, `click <ref>`, `press <Key>`, `resize <w> <h>`, `screenshot --filename=<path>`.
2. **A Chrome DevTools MCP server**, if its tools are available (navigate, click, press key, resize or emulate, screenshot). Its browser window is visible to the user.
3. **The agent's own browser extension or built-in browser**, if available. It works in the user's browser, so it is visible too.
4. **None** → say the review needs a browser tool, name the three options above, give a short manual checklist built from Phase 4 for the user to walk through, and end.

Save screenshots under `${TMPDIR:-/tmp}/spec-ui-review/NN-slug/` with names like `mobile-viewer-first.png`. Never inside the project.

### Phase 4 — Walk every screen and state

Use two viewports unless `DESIGN.md` defines other breakpoints: **mobile 390×844** and **desktop 1440×900**.

For each screen in the Interface, and each state it lists:

1. **Reach the state** through the UI: navigate, click, type, press keys. Take a screenshot on each viewport.
2. **Operate it** the way a person would:
   - Mouse or touch: every control, in the order a person would use it.
   - Keyboard: Tab through it (visible focus, logical order), Esc, Enter, arrow keys where they make sense; check that focus returns where it started after closing something.
   - Edges: first and last item, a single item, long content, slow or failed loading — when the app can show them without changing data.
3. **Compare** what you see against, in this order: the spec's Interface and criteria, `DESIGN.md`, the visual reference — the prototype, or, when there is none, the **Copied from** screen opened in the app on the same viewport — and the `heuristics.md` baseline. The spec wins over the reference on behavior; `DESIGN.md` wins on values. With no prototype, no copied screen, and no `DESIGN.md`, the spec and the baseline are enough: say so in the report header.

A state the UI cannot reach safely is **Not reached**, with the way a human can check it. Never change data to reach it.

### Phase 5 — Report

When running as a forked subagent, this report is your final message and the main session fixes from it: return it **complete and verbatim**, never a summary. Render as clean Markdown (never inside a code fence), translated:

### 👁️ spec-ui-review — `specs/NN-slug.md`

- **App:** `<url>` · **Browser:** <tool> · **Viewports:** mobile 390×844, desktop 1440×900

**Findings** — most severe first:

| # | Severity | Screen · state · viewport | What is wrong | Expected (source) | Fix direction |
| --- | --- | --- | --- | --- | --- |
| 1 | Blocks use | Viewer · open · mobile | Close and next share style and corner; easy to close by mistake | Close alone in a corner, arrows on the sides (spec Interface; heuristics: distinct actions) | Move arrows to the sides, restyle close as a quiet icon button |

Severities: **Blocks use** (a person cannot finish the task or loses work), **Confusing** (they can, but hesitate or make mistakes), **Polish** (a visible detail that drifts from `DESIGN.md` or the prototype).

**Screenshots:** one path per finding, plus one per screen.

**Matches:** the screens and states that look and behave as specified, one line each.

**Not reached:** states the review could not open, each with how to check it by hand.

---

- **Verdict:** ready / fix first (<count> blocking or confusing findings)

**Decisions** — only when a finding contradicts the spec or `DESIGN.md` (the code does what was written, but what was written is the problem). Never leave it as "decide if…": for each one, give numbered options with the recommendation first and marked `(Recommended)`, each with its consequence. The steps below assume the recommendation; the user can answer with another option in the main session.

**Next steps** — numbered, in order, one action each, every one ready to copy:

1. **Spec** (only if a decision or finding changes what the spec says): the exact `/spec-edit NN-slug "<change>"` command, with the change written out. Add "re-approve the spec afterwards" if it was `Aprobado`.
2. **Fix** — pick one path and say which:
   - **Step 1 is present** → `/spec-edit` turns the change into new unchecked plan steps, so the fix is the exact `/spec-impl NN-slug` command. No paste block is needed: say so.
   - **No spec change** → one block to paste that lists every fix to make, one per line, with the file when known and the `DESIGN.md` rule to update when a decision changes one. Name where to paste it in plain words: "this same chat" (or `/spec-impl` during its pause) — never "the main session" alone.
3. **Check again**: the exact `/spec-ui-review NN-slug` command (with the URL and `--headed` if they were used).
4. **Then**: `/spec-verify NN-slug` once the review is clean.

When the verdict is **ready**, skip the decisions and go straight to step 4.

Before ending, close the browser session this skill opened.

---

## Hard rules

- **Never edit anything in the project.** No code, spec, checkboxes, `Estado`, `DESIGN.md`, or prototype. Screenshots go to the temp folder.
- **Never change real data.** Do not submit forms that create, send, pay, or delete; do not log in with real credentials; do not follow links that leave the app (check their target instead). A state that needs any of this is **Not reached**.
- **Never install anything.** A missing browser tool is reported with the options, never installed.
- **Evidence for every finding:** a screenshot path and the source of the expectation (spec, `DESIGN.md`, prototype, or a named heuristic). Taste without a source is not a finding.
- **The prototype is optional.** Its absence is never a finding and never a reason to stop.
- **Never start servers or take ports.** The app must be running already; if it is not, ask the user to start it and end.
- **Clean up:** close the browser session you opened, even when ending early.

## Summary of expected behavior

```
/spec-ui-review 04-gallery --headed   (Implemented; dev server running; Playwright CLI available)

  Phase 2  →  Gate passes; Interface: grid, viewer (open, first, last, single), 3 criteria
  Phase 3  →  Default port answers; playwright-cli open http://localhost:4321 --headed
  Phase 4  →  Mobile + desktop; opens the viewer, uses arrows, Esc, Tab, swipe
  Phase 5  →  2 findings: close looks like navigation (Blocks use), no position counter (Confusing);
              4 matches; "image fails to load" not reached
              → closes the browser

/spec-ui-review 05-profile           (dev server not running)

  Phase 3  →  http://localhost:3000 does not answer → "Start it with `npm run dev` and re-run"; ends

/spec-ui-review 07-settings          (no browser tool available)

  Phase 3  →  Lists the three browser options, gives a manual checklist, ends
```
