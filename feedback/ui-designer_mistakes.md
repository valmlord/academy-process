# ui-designer mistakes

Seeded with design-discipline rules; append real lessons as they are found. Load before working.

Format:
### YYYY-MM-DD: Short description (#issue)

What happened and why it is wrong.
Rule: One-line rule that prevents this.

### Seeded: shadcn defaults copied without computing contrast

The shadcn light defaults for `--ring` and `--input` measure 2.584:1 and 1.260:1 on white, below the
3:1 that WCAG 1.4.11 requires for focus rings and control boundaries.
Rule: Re-measure every default you keep with `scripts/design_tokens.py`; never assume a library default
passes.

### Seeded: A token defined in `:root` only

A colour token missing from `.dark` falls back to its light value in dark mode, where its contrast was
never checked.
Rule: Every colour token is defined in both `:root` and `.dark`.

### Seeded: A radius step or font stack defined only in `@theme inline`

Browsers drop `@theme inline` as an unknown at-rule, so a prototype using `var(--radius-sm)` from there
renders without it.
Rule: Declare every variable a prototype needs in the `:root` block of `proto.css`, with exactly the
`@theme inline` value where the name exists there.

### Seeded: shadcn's stock destructive tokens are outside sRGB

The shadcn defaults `--destructive: oklch(0.577 0.245 27.325)` (light) and `oklch(0.704 0.191 22.216)`
(dark) lie outside the sRGB gamut, so browsers gamut-map them differently and the validator rejects them
as "out of sRGB gamut".
Rule: Pick in-gamut destructive values and measure them with `python3 -I scripts/design_tokens.py pair`
against every surface they sit on, in both themes.

### 2026-10-29: Gallery markup that differs from the pages it documents (#50)
The gallery's left-pane Tabs demo is labelled "Урок" while the lesson page uses "Разделы урока"; its top bar
has an `aria-haspopup="menu"` trigger with no menu, no `data-menu-trigger` and no `data-region`; its warning
Alert carries a description ("Урок можно читать и сейчас.") that is in no copy set and no page. Dev treats the
gallery as the component reference and copies these.
Rule: Diff each gallery composition against the page markup (classes, roles, accessible names) before
handing over; gallery copy is either register copy or obviously placeholder text.

### 2026-10-29: Menu item focus drawn only as a 1.09:1 background (#50, judge_ux round 1)
`proto.css` `.dropdown-item:focus-visible { background: var(--accent); outline: none; }` copies shadcn's
`focus:bg-accent outline-hidden`. `accent` on `popover` measures 1.090:1 light and 1.185:1 dark, so the item
focused with the arrow keys in "Действия" and the user menu is practically invisible (WCAG 2.4.7, 1.4.11).
Rule: Every element that removes the outline keeps a focus indicator measured at 3:1 against its adjacent
colours with a `pair` run; a background change alone counts only if that pair passes.

### 2026-10-29: Environment pane overflows onto the check bar in one-pane mode (#50, judge_ux round 1)
`.pane[data-pane="environment"]` has no overflow handling while `.terminal-frame` / `.terminal-placeholder`
keep `min-height: 12rem`; in one-pane mode at heights above the 30rem document-mode breakpoint (375x667,
320x500) the pane's content paints over the check bar row, and a focused "Проверить" is entirely covered
(WCAG 2.4.11, 1.4.10). The lesson pane was safe only because its body is a `.scroll-area`.
Rule: Every grid cell of a fixed-height layout either scrolls (`overflow: auto`) or provably fits; test
mid heights between the breakpoints, not only 320x200 and 1280x800.

### 2026-10-29: The gallery kept a second "Чему научитесь" markup after `.outcomes` (#50, judge_ux round 3)
The Collapsible section of `components.html` still draws outcomes as `div.stack > h4.text-sm + ul.text-sm`
without `.outcomes`, so its lists take the UA indent (40px) and 14px margins, off the spacing scale, while
the new `.outcomes` entry and both pages use `space-6` and no margin. The gallery is dev's reference: it now
shows two structures for one component.
Rule: When a component is promoted, replace every gallery example of the same content with the promoted
markup and grep the gallery for the old one.

### 2026-10-29: proto.js reached CI unformatted (#50)

`design/system/proto.js` is inside biome's scope (`biome.json` includes `**/*.js`), and nobody on the design team ran
biome before reporting, so PR #67 went red on `pnpm lint` and the pipeline had to be re-opened for a format pass.
Rule: run `node_modules/.bin/biome check design/` before reporting any change to a `.js` or `.json` file under
`design/`; it must report no error.

### 2026-11-10: New `window.proto` member left out of README's member list (#72, judge_ux round 1, consistency)
`statusTextGapMs` was added to `window.proto` (`proto.js:1014`) and mentioned in README "Attempt row" and the
status-text gap bullet, but the list "`window.proto` exposes ..." (README:442-445) still names only the five old
members, so the one list a dev reads as complete misses it.
Rule: When adding to an exported API (`window.proto`, a class list, a `data-status` set), grep README for every
enumeration of that API and update each one, not only the paragraph that motivates the addition.

### 2026-11-10: Gallery heading sizes "fixed" to sizes the pages do not use (#72 judge_ux round 2)
Round 1 noted that the demoted `h4` headings of "Composition: attempt rows" render at the UA size. The fix
(`components.html:24-27`) added `.gallery-h2` at `text-xl` for "Последние попытки" and "Где трудно", with the
comment "The page h2 and h3 sizes". The dashboard sizes those h2 at `text-lg` (`dashboard/prototype.html:15`,
`dashboard/acceptance.md:54`): measured 18px on the page and 20px in the gallery. The gallery also keeps the
plain `.stack` (16px heading-to-list gap) while both pages now use `.stack[data-gap="2"]` (8px). The sample
misinforms and its comment lies.
Rule: Before setting a size in a gallery sample, read the page's own rule for that element and measure both;
a sample matches the page it samples, not the global element default.

### 2026-11-10: RadioGroup and Checkbox listed two shadcn departures out of five (#70, judge_ux round 1)
README "Quiz panel" says the controls are "shadcn's size-4 controls drawn on native inputs" and names only
`dark:bg-input/30` and `disabled:opacity-50` (plus the focus ring) as not used. The cited `new-york-v4` sources
also differ from `proto.css` in three places: the checkbox is `rounded-[4px]` upstream and `--radius-sm` (6px)
here, which the Radius section's sm row ("controls inside menus, kbd") does not cover; the checked radio keeps
`border-input` upstream (only the `fill-primary` dot changes) and gets a `primary` border here; the check mark is
lucide `CheckIcon size-3.5` upstream and a `text-xs` glyph here, with no word on what the app draws. #36 will
vendor those files, so the undocumented ones ship as upstream and the app drifts from the prototype.
Rule: When a component is "shadcn's X", diff the whole upstream class string (radius, border per state, icon,
size, shadow) against the `proto.css` rule and list every departure in the README, and each scale step used
for it in that scale's row.

### 2026-11-10: "Changes exactly these classes, nothing else" left out upstream's `outline-none` (#70, judge_ux round 2)
The round-2 README RadioGroup/Checkbox bullet (`design/system/README.md:326`) calls its list of departures
complete, but upstream `radio-group.tsx` and `checkbox.tsx` both carry `outline-none`, and the list does not
mention it. The app's global ring is `:focus-visible { outline: ... }` in `@layer base`
(`apps/web/app/globals.css:222`), and a utility beats the base layer. So a dev who vendors the files and
"changes nothing else" ships both controls with no focus ring (WCAG 2.4.7). `ui/tabs.tsx:11` already records
the same removal for Tabs. The same parenthetical also gives both controls `text-primary`, which upstream sets
on the radio only.
Rule: Before calling a list of upstream class changes complete, go through the upstream class string token by
token, `outline-none` / `outline-hidden` included, and mark each one kept, changed or removed.

### 2026-11-18: A gallery demo box holding a bare .prose, flush against the frame
#136: the new narrow prose demo in `components.html` (`.demo-narrow > .prose`, :834-845) has no inner
padding (`.demo-narrow` and `.prose` are both 0), so at 320px "Как подключить:" sits 1px from the demo frame
and the code block's border runs along the frame's border, a double line. The other `.demo-narrow` demos hold
a component that carries its own padding (`.topbar` 8px 16px, `.quiz.page` 24px 16px), and on the lesson page
prose sits inside a padded pane, so the demo draws the composition as it never appears.
Rule: a gallery demo frame contains a padded container (the page's own, or a scale value), never bare
content; screenshot a new demo at 320px in both themes before handing it over.

### 2026-11-18: Gallery note states a fit margin measured with hidden scrollbars as fact (#136, judge_ux round 2, accessibility)
The round-2 refinement of the quiz demo note (`components.html:725`) says the first tree "fits (at 320px with about 9px to spare in Chromium, 4px in WebKit) and is no Tab stop". The 9px was measured in Chromium with Playwright's default hidden scrollbars. With classic scrollbars, the configuration the same round made the reference in acceptance AC75 and the Windows default, the page's vertical scrollbar takes 15px: at 320px that `pre` is `scrollWidth` 243 / `clientWidth` 237, overflows and is a Tab stop with `role="group"`. The rule handles it correctly, but the note tells the reader the opposite.
Rule: A fit or overflow claim in a note names the scrollbar mode it was measured in, and is re-measured with classic scrollbars before it is written; a margin under the page scrollbar width (15px) is not stated as "fits" for every engine.

### 2026-11-24: The mentor block's system section covers one of its three placements (#71, judge_ux round 1, consistency)
`system/README.md:198` lists the mentor composition as used on "lesson, Проверки", and `:358-360` says the block sits
"in a `.check-row-panel`" and "`space-4` below the panel item before it" (`proto.css:830`). A71-5 and A71-10, fixed
before the author phase, also put it in the closed quiz block (`lesson/prototype.html:2774-2775`, a child of `.quiz`,
so `gap: space-6`) and in an attempt panel (`:2517`, inside `.history-results > li`, so `space-2`). Two of the three
placements have a spacing and a parent the README does not name, the gallery draws neither, and the inventory row
omits the Квиз tab.
Rule: Before writing a composition's placement and spacing, list every place the flows put it (grep the rule ids that
name it) and state the parent and the gap for each, in the inventory row, the section and the gallery.

### 2026-11-24: The review's "Повторить" got a second look with no reason given (#71, judge_ux round 1, consistency)
Every other "Повторить" in the prototypes (catalog :68, dashboard :83 and :142, sign-in :44, lesson :321, :2341-2344,
:2743, gallery :824) is a secondary sm Button in the error Alert's `.alert-actions`. `system/README.md:380-386` makes
the review's "Повторить" an outline sm `.mentor-action` after the Alert, in the same Проверки tab as the history
error's secondary one. The stated reason ("Outline, as "Пройти квиз"") explains outline versus default, not the
departure from the secondary in-Alert retry, so one label has two looks with no written reason.
Rule: When a new composition reuses a label the system already draws, grep that label across every prototype and the
gallery, and either use the same variant and placement or write the reason for the departure in the README.

### 2026-11-24: The review's retry claims "every other Повторить" is secondary, but the status bar's is default (#71, judge_ux round 2, consistency)
`design/system/README.md:384-387` ("every other "Повторить" (catalog, dashboard, sign-in, the lesson's text and quiz
load errors and the history error) is a secondary sm Button ... one label, one look"), the `proto.css:848-849` comment
and the `components.html:939` gallery note say "as every other "Повторить"". The environment status bar's "Повторить"
(`components.html:423`, `lesson/prototype.html:3082`, a status action) is a default sm Button, so the system has two
looks for the label and the stated reason is false. The round-1 rule was followed for Alerts only.
Rule: Before writing "every"/"each" about a label or component, grep it in every prototype and the gallery and tick each
hit off against the sentence; scope the claim to what holds (e.g. "every error Alert's Повторить") or name the exception.

### 2026-12-17: Sticky strip leaves a band of cut content above it, rail grid off the heading edge (#517, judge_ux round 2, usability)
At 375 px the sticky `.quiz-progress` sticks at the scroll area's padding edge, 24-32 px below the scrollport, and
nothing paints that band: on every scroll or "Далее" a sliced line of an option card or of the result card shows
between the app header (or the "Урок / Окружение" switch) and the strip, in both themes. The prototype comment at
`prototype.html:46-48` says no line of the intro shows cut off, and it does. At 1440 px `.quiz[data-layout="rail"]
.quiz-body` uses `justify-content: center`, so the strip and question start at x 200 while the quiz heading and
meta line start at x 144.
Rule: Screenshot a sticky element while it is stuck (scroll the container by hand) and check that nothing shows
above it; in a grid that sits under a heading, check that the first track starts at the heading's left edge.

### 2026-12-17: Centred the rail quiz but left the lesson header on the pane edge (#517, judge_ux round 3, consistency)
The round-2 fix gave `.quiz[data-layout="rail"]` `margin-inline: auto` with a 65rem max width. In the exam lesson at
1440 the breadcrumb, h1, badge and tabs start at x=32 while the quiz block starts at x=200, so one screen has two left
edges and the quiz floats under the tabs. The same change also kept the space-8 pane padding on
`.lesson-layout:not(.is-one-pane)`, which matches a lesson with `data-environment="none"` at 375 too (proto.js never
marks it one-pane), so the exam lesson has a 32px mobile gutter where every other lesson has 16px, against the
comment that says space-8 is for the two-pane layout.
Rule: After moving one block's edge, measure every sibling block in the same scroll column at 375, 1024 and 1440.

### 2026-12-17: Moved the centring to the lesson column but left the gallery note saying the quiz is centred (#517, judge_ux round 4, consistency)
Round 4 centres the whole column of a no-environment lesson (scroll-area padding-inline, proto.css:745-747) and
the rail .quiz now starts at that column's left edge, as proto.css:1288 and README:838 say. The gallery note for
.quiz[data-layout="rail"] (components.html:1039) still says the .quiz is "centred as one block", which is the
round-3 behaviour that caused the x=32 vs x=200 split, so a dev reading the gallery would rebuild the defect.
Rule: When a layout rule moves, grep the old wording ("centred", the old selector) in README, proto.css comments and every components.html gallery-note, and fix them in the same change.

### 2026-12-22: README step-end rule says "not while a question is shown", the drawn failed state shows one (#525, judge_ux round 2, consistency)
design/system/README.md:919-920 places the quiz `.step-end-nav` "after the review list or the result, not while a
question is shown", but frame-and-steps.md A525-10, lesson-quiz notes and AC10, and the prototype's `failed` state
draw it after question 6's card when that view carries the result block. A dev following the README would drop the
step end in `failed`.
Rule: When a system rule restates a flow decision, copy its exact condition ("a question with no result block") and
check it against every drawn state that uses the component.

### 2026-12-24: The #764 redraw left README text and CSS classes of the old frame behind (#764, judge_ux round 1, consistency)
`.sidebar` lost its surface, border and `sidebar-*` colours in proto.css, but README line 38 still says it is coloured by
`sidebar`, `sidebar-foreground`, `sidebar-accent`, `sidebar-border`, and "Contrast runs" still measures that look, so a dev
following the README would build another sidebar. `.item-actions`, `.item-note` and `.topbar-label` lost their last user in
the same redraw; the CSS stayed and the README says "lesson" uses them, which no prototype does. Three pointers name the
removed section "Frame and step layout".
Rule: After a redraw, grep every class of proto.css in all prototypes, the gallery and proto.js (0 hits: delete it and its
README mentions), and grep the README for each changed selector, token and renamed section title in the same change.

### 2026-12-24: At 400 % zoom the new dialogs and the "Клавиши" panel cut their content off with no scroll (#764, judge_ux round 2, accessibility)
`dialog.dialog` is `overflow: hidden` with a fixed-height flex column: header and link keep their size, only `.dialog-text`
or `.dialog-body` scrolls. At 320x256 (1280x1024 at 400 %) the header of "Теория" takes 144px of 174px, so none of the lesson
text is visible and the wheel does nothing. The narrow `.popover` is `position: fixed` from 64px to 322px, so its last key is
below the window and no scroll reaches it. The renders were taken at normal heights only (WCAG 1.4.10).
Rule: Open every dialog, Sheet and popover at 320x256 and check that all its content can be reached by wheel and by
keyboard; below a height of 30rem the whole overlay scrolls, not a strip inside it.

### 2026-12-24: Tooltips in the Sheet "Файлы" are kept inside the window, not inside the Sheet that clips them (#764, judge_ux round 4, accessibility)
`keepInWindow` in `proto.js` limits a tip by the window's width. Below 64rem the tree's tools stand in `dialog.sheet`, which is
75 % of the window (at most 24rem) with `overflow-y: auto`, so it cuts everything past its own edge. At 320, 375, 427 and 768 px
the reason "Доступно, когда окружение работает" is cut on four of the five tools, "Обновить" is cut in `default` too at 320 and
427, and the Sheet gets a horizontal scroll (WCAG 1.4.10). The check covered the tool strip, not the moved toolbar.
Rule: Limit a tooltip by its nearest clipping ancestor (the open dialog or Sheet), not only by the window, and measure every
tooltip in each place its trigger can stand, with its longest text.

### 2026-12-24: README and gallery still put the exam's "Пройти заново" in the result block (#764, judge_ux round 4, consistency)
A764-17, `quiz.md` "Pre-send summary" and the drawn `exam` rail move the button to the rail in exam mode too, and `main` then has no
filled button. README "Exam screen" (:829, :1011-1013) and the gallery's result block (components.html:1863, note :1893, "in both
modes") still give it as the default Button in the result block's `.alert-actions`, so a dev would build a second, filled one.
Rule: When a control moves, grep its label in README and every gallery sample and note, and fix each hit in the same change.
