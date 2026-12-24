# DESIGN.md format — condensed reference

Condensed and reworded from the open DESIGN.md format by Google Labs (`google-labs-code/design.md`, Apache-2.0, version `alpha`). Full spec: <https://github.com/google-labs-code/design.md/blob/main/docs/spec.md>. "Matching the project's existing tokens" and "Boundary with CODING_STANDARDS.md" are additions of this skill, not part of the format. Use this file to write or update a project's `DESIGN.md`; read the full spec only when something here is not enough.

## Two layers

1. **YAML tokens** — the normative values, in front matter (`---` fences at the top) and/or fenced ` ```yaml ` blocks inside their sections. All blocks merge into one tree; each top-level key may appear **once** in the whole file.
2. **Markdown prose** — the *why* and *how to apply* each value, in `##` sections.

## Section order

Sections may be omitted, but those present must keep this order and use `##` headings. Unknown extra sections are allowed (e.g. `## Iconography`). Duplicate headings are an error.

| # | Section | What goes in it |
| --- | --- | --- |
| 1 | Overview (alias: Brand & Style) | Personality of the product in 2–4 sentences, who it is for, the feeling it should give |
| 2 | Colors | Each color's role, and when *not* to use it |
| 3 | Typography | Hierarchy: which style for titles, body, labels, data |
| 4 | Layout (alias: Layout & Spacing) | Grid, page widths, density, recurring page patterns (list page, detail page, form page) |
| 5 | Elevation & Depth | Shadows, borders, layering of overlays |
| 6 | Shapes | Corner radius rules |
| 7 | Motion & Micro-interaction | Durations, easing, what animates and what never does |
| 8 | Voice & Content Strategy | Tone, person (tú/usted, you), capitalization, error-message style, product language |
| 9 | Components | Which component to use for which job, with variants |
| 10 | Do's and Don'ts | Short, concrete rules a reviewer can check |

## Token schema

```yaml
version: alpha              # optional
name: <string>
description: <string>       # optional
omitted:                    # optional: silences lint warnings for sections left out on purpose
  - section: motion
    reason: "No custom motion; framework defaults"
colors:
  <token>: <Color>
  <group>:                  # optional nesting, e.g. light / dark
    <token>: <Color>
typography:
  <token>: { fontFamily, fontSize, fontWeight, lineHeight, letterSpacing }
rounded:
  <level>: <Dimension>      # e.g. sm, md, lg, full
spacing:
  <level>: <Dimension | number>
motion:
  <token>: { duration, delay, timingFunction }
components:
  <component-name>:
    backgroundColor | textColor | typography | rounded | padding | size | height | width: <value or {token.reference}>
```

- **Color:** any CSS color (`#RRGGBB` recommended; `oklch()`, `hsl()`, `rgb()` allowed). Converted to sRGB for WCAG contrast checks.
- **Dimension:** number + `px` / `em` / `rem`. **Duration:** number + `ms`.
- **Reference:** `{colors.primary}`, `{colors.dark.background}`, `{typography.body-md}` (composite references only inside `components`).
- **Variants:** separate component entries with a related name (`button-primary`, `button-primary-hover`).
- **Light / dark:** use groups (`colors.light.*`, `colors.dark.*`). Do not mix a flat `primary-light` with a grouped `primary.light` — they collide.
- **External references** in prose: an inline code span `@path/file.ext[#fragment]`, resolved from the folder containing `DESIGN.md`.

## Matching the project's existing tokens

`DESIGN.md` is the single source of the values. When the project already has a theme (CSS variables, Tailwind theme, a component library's variables), **name the tokens after the names the code already uses** so the two line up one to one, and copy the current values exactly.

Example: a project using CSS variables such as `--background`, `--foreground`, `--primary`, `--primary-foreground`, `--muted`, `--destructive`, `--border`, `--ring`, `--radius` maps to tokens `colors.background`, `colors.foreground`, `colors.primary`, `colors.primary-foreground`, …, `rounded.md`. Do not rename them to a different scheme.

## Tooling (optional, needs Node)

```bash
npx @google/design.md lint DESIGN.md          # broken references, WCAG contrast, structure — JSON output
npx @google/design.md diff DESIGN.md OTHER.md # token-level changes and regressions
npx @google/design.md export --format css-tailwind DESIGN.md   # Tailwind v4 @theme block
```

`export` emits Tailwind's own variable names (`--color-*`, `--radius-*`, …). Projects whose theme uses other names keep their CSS as is; `DESIGN.md` still documents the same values under the matching token names.

## Boundary with CODING_STANDARDS.md

- `DESIGN.md` — what the user **sees and experiences**: values, component choice per job, voice, do's and don'ts. Ex: "confirm a destructive action with an alert dialog, never a plain dialog".
- `CODING_STANDARDS.md` — how the code is **written**. Ex: "forms use the project's form library and schema validation".

A rule lives in one file only.
