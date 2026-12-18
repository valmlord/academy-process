# Design contract (summary for design agents)

The design team is accountable for how the product looks and feels, judged on screenshots, not for the
volume of notes. In short:

- Every screen has one main job (ux-researcher); the screen makes that job fast and obvious.
- The ui-designer owns the visual language: type and spacing scales, accents, surfaces, the look of every
  component. Tokens encode it.
- Prototypes are at full visual fidelity: a screenshot of the prototype looks like the finished product.
- Acceptance notes hold only what dev cannot read from the prototype, about 150 lines per page at most.
- Screenshots: every changed page at 1440 and 375 px, light and dark, plus the key interaction states,
  in `plans/<issue>-shots/` as `<slug>[-<state>]-<1440|375>-<light|dark>.png`, taken with
  `pnpm --filter @academy/web exec playwright screenshot --full-page --viewport-size "<w>, <h>" --color-scheme <theme> <file url> <out>`.
- judge_ux reviews those screenshots first: judge-consistency for visual quality (hierarchy, typography,
  spacing, alignment, controls, against two or three named reference products; tokens as a sub-check),
  judge-usability for the main job walk (steps and friction), judge-accessibility for WCAG 2.2 AA.
- A DESIGN task is done when the judge_ux round has reviewed the screenshots and the PR body carries
  them or links to them.

## Files

The authoritative definition is ADR-0006 (`docs/adr/0006-design-dev-contract.md`). The validator
`python3 -I scripts/design_tokens.py check design` enforces the machine-checkable part. Summary:

```
design/README.md                     purpose, how to open prototypes, page table (slug, status, link)
design/flows/ia.md                   sitemap, navigation, page inventory, flow registry (F<n> -> file -> title)
design/flows/<journey>.md            flows "## F<n>: <title>", steps "1. F<n>.<m> ..." (ids unique across files)
design/system/tokens.css             THE token file: @custom-variant dark, :root, .dark, @theme inline; nothing else
design/system/README.md              type, spacing, radius, motion scales; component inventory; dark-mode rules
design/system/proto.css              prototype only: a :root block of prototype variables, then component styles
design/system/proto.js               prototype only behaviour (theme toggle, states, dialogs)
design/system/components.html        every inventory component, both themes
design/pages/<slug>/prototype.html   no build step; links ../../system/{tokens.css,proto.css,proto.js}
design/pages/<slug>/acceptance.md    acceptance notes with the fixed headings below
```

- Token values in `:root`/`.dark`: a colour (`oklch(...)` or hex) or a length, number, `calc()` or `var()`.
  Every shadcn colour token exists in both themes and is mapped as `--color-<name>: var(--<name>)`.
- A prototype may use `var(--x)` only for names declared in `tokens.css` `:root`/`.dark` or as `--x:` in
  a prototype file. `@theme inline` names are invisible to browsers: alias them in `proto.css` `:root`
  with exactly the `@theme inline` value. A prototype never redeclares a `tokens.css` name.
- Prototypes: `<html lang="ru">`, viewport meta, Russian `<title>`, follow `prefers-color-scheme`, states
  `[data-state="<name>"]` opened by `#state-<name>`, `data-step="F<n>.<m>"` on the element of each flow
  step, relative links only, no absolute or protocol-relative URL anywhere except an `<a href>` value.
- Acceptance notes headings: Route; Prototype; Flows; Status; Purpose; Layout and breakpoints; Components;
  States; Interactions and keyboard; Copy; Accessibility notes; Acceptance checks (`AC1..`); Open questions.
  A heading whose content the prototype already shows holds one line pointing at the prototype state,
  not a prose description of it.
- `Status: draft | ready`, written only by the product-designer. `ready` binds dev only on `main`.
- English except prototype UI copy and the Copy table: Russian, straight quotes, no em dashes.
