# ux-researcher mistakes

Seeded with design-discipline rules; append real lessons as they are found. Load before working.

Format:
### YYYY-MM-DD: Short description (#issue)

What happened and why it is wrong.
Rule: One-line rule that prevents this.

### Seeded: Flows written from assumed needs

A flow that starts from what the designer imagines the learner wants, instead of a course file, a
journal entry or the issue, designs for nobody in particular.
Rule: Every flow names its learner goal and the source it comes from (`course/`, `learner/journal.md`,
the issue).

### Seeded: A flow without error and empty states

A flow that describes only the happy path leaves dev to invent what the learner sees when a check fails,
a workspace does not start or a list is empty.
Rule: Every flow has an entry point, a success state, error and empty states, and an exit.

### Seeded: Two words for one concept

Calling the same thing a "lesson" in one flow and a "class" in another makes the UI inconsistent and the
IA ambiguous.
Rule: Take the vocabulary from `course/` and `docs/learning-process.md` and use one term per concept.

### 2026-10-29: Prototype scope table contradicted the deferred list and the flows (#50)
The lesson row of the design file's prototype table asked for "each status of the checks.md table"
(including closed, runner error, format error) while D1 deferred F14 and runner error; it listed an
"M0 stub" state that no flow defines; it left F3.1-F3.2 (user menu) assigned to no prototype; and
ia.md gave a different F6 region order than lesson-workspace.md and A2.
Rule: Before handing off, cross-check every in-scope state against a flow step or error state, every
deferred item against the in-scope list, and every flow step against exactly one prototype.

### 2026-10-29: Lesson status labels not closed over all states (#50)
F14.4 introduced lesson status "Не пройден" that the catalog status list (F5.3) does not have, and the
mentor action was named "Разобрать с ментором" in F13.6/F16 and "Разбор с ментором" in F14.3/F15.6.
Rule: Put every status label and action label in the ia.md vocabulary table and grep the flows for
variants before handing off.

### 2026-10-29: Keyboard, live-region and contrast decisions left gaps an a11y judge could name (#50)
The accessibility judge failed the #50 design: below 768 px the environment and "Проверить" disappear,
so a 1280 px laptop at 200 % zoom (640 CSS px) loses the task's core function (WCAG 1.4.4, 1.4.10);
the idle banner and the F2 alert can sit in a hidden pane or outside the F6 cycle; the check bar puts a
ticking timer next to a live announcement without saying which element is live; F6 is the only way out
of the terminal and its delivery to the page in browsers is unverified, with no fallback; the terminal
surface follows the theme while xterm's default ANSI palette stays dark-tuned (yellow on white 1.35:1);
and the F6 region order still differs between ia.md and lesson-workspace.md.
Rule: For every keyboard path, name the element that receives focus, the element that is the live
region, and what is outside it; check each breakpoint decision against 200 % zoom on a 1280 px
screen; and mark every unverified key behaviour as a test the dev issue must pass, with a fallback.

### 2026-10-29: English vocabulary, inventory flow column and token names left inconsistent (#50)
The consistency judge failed the #50 design: ia.md:19 fixes English "workspace" for the running
container, yet ia.md, the registry titles (F8, F10, F11) and every flow say "environment", and
lesson-workspace.md:82 and ia.md:64 still say "workspace" for the same thing. The page inventory's
Flows column lists F3 (user menu on every page except sign-in) only for sign-in and dashboard, and F2
(any protected page) for dashboard and lesson but not catalog. The plan leaves the status and terminal
token names open, although the validator checks only `<name>-foreground` on `<name>` (plus
`muted-foreground` and `destructive` on `background`), so a name outside that shape or a status colour
used as text on `background`/`card` ships unchecked. "F6" names both flow F6 and the F6 key.
Rule: Grep docs for every English and Russian synonym of each vocabulary row, derive the inventory's
Flows column from each flow's Entry line, and name every planned colour token in the `<name>` /
`<name>-foreground` shape with the surface it is used on.

### 2026-10-29: Round-1 fixes introduced new gaps at their seams (#50, judge_design round 2)
The usability judge failed round 2: the disabled "Проверить" with no button leaves region "Проверка"
with no focusable element, although the `F6` rule lands on "the first focusable element"; "Открыть
результаты" does not switch the one-pane area back to "Урок" while "К окружению" does; the one-pane
switch belongs to no region; the "closed" status sets omit labels the flows use (terminal and reset
statuses, "Не пройдено: исчерпан бюджет $N", "Осталась 1 попытка"); A18 assumes "Продолжить" means the
learner is practising while A10 auto-starts the environment on any open, and "В процессе" has no rule;
v1 shows "Пройти квиз", "Разобрать с ментором" and "Попросить подсказку" before their features exist,
against the own rule that a control which does nothing is a dead end (F12, A15).
Rule: After a fix, re-walk every flow that touches the changed rule (focus landing, one-pane switch,
closed sets, assumptions) and check each new statement against every other assumption and every
disabled or not-yet-shipped state.

### 2026-10-29: Round-1 a11y fixes added a live region that is not announced and an F6 stop with nothing to focus (#50)
The accessibility judge failed #50 round 2. ia.md:102-103 puts region "Уведомления" in the DOM only while
it holds an alert, and lesson-environment.md:40 makes the idle warning inside it `role="status"`: a live
region inserted together with its text is not reliably announced (ARIA live regions must exist before
their content changes), so the WCAG 2.2.1 warning can stay silent for a screen reader user in the
terminal. ia.md:137 says `F6` focus lands on the region's first focusable element, but in the creating /
starting state (checks.md:75-77) region "Проверка" holds only a disabled "Проверить" and no button, so
the rule has no target, and a `disabled` button's reason is skipped by Tab.
Rule: Every live element exists in the DOM, empty, before its text is set; when a region can hold no
focusable control, say where `F6` focus goes (the region itself with `tabindex="-1"`, or an
`aria-disabled` control with its reason in `aria-describedby`).

### 2026-10-29: "Closed" status sets that flows break, and a token rule the ANSI tokens break (#50)
Round 2 consistency FAIL. ia.md:37 says no flow uses a status label outside the closed sets, yet the
environment status row (ia.md:44, "F8, F10, F11") omits the status-bar texts of F9
("Соединение с терминалом потеряно. Переподключаемся...", "Не удалось переподключиться", "Сеанс
терминала завершён", lesson-environment.md:184-191) and F11.4 "Рабочая папка сброшена"
(lesson-environment.md:267), and the check status set omits "Не пройдено: исчерпан бюджет $N"
(checks.md:88, design file :175). The design file :65 says every new colour token is a
`<name>`/`<name>-foreground` pair, then adds 16 `terminal-ansi-*` tokens with no foreground and no
stated `@theme inline` mapping, which the validator requires for every colour token
(scripts/design_tokens.py:353-357).
Rule: Before calling a set closed, grep every flow for quoted labels on that surface and diff them
against the set; when adding a token family, state its shape, both-theme rule and mapping explicitly
even when it is an exception to the general rule.

### 2026-10-29: R2 left the sign-in errors silent, and the split handle has only a drag (#50)
Round 3 accessibility FAIL. ia.md:154-157 (R2) allows no live container outside the lesson page except
"Уведомления", which sign-in does not have, and auth.md:31-37 gives "Не удалось связаться с сервером..."
and "Слишком много попыток входа..." no focus move (only wrong credentials moves focus, auth.md:27), so
both submit errors are status messages a screen reader never hears (WCAG 4.1.3). lesson-environment.md:168
and design file :237 make pane resizing drag or arrow keys only; a mouse user without fine dragging has no
single-pointer way to resize (WCAG 2.5.7 Dragging Movements; keyboard does not satisfy it).
Rule: When a rule says "nothing else" or "only", walk every page it excludes and every message shown after
an action there; every dragged control gets a click alternative, not only keys.

### 2026-10-29: R6 hides the progress extras, the dashboard state list still draws them (#50)
Round 3 usability FAIL. ia.md:246-248 (R6) says recent attempts, weak topics and cost (#35) are not shown
in v1, and progress.md:24,26 agree, but the dashboard's required states (design file :159) still ask for
"reserved slots for F18.3-F18.4 marked "M2"", ia.md:305 repeats it, and the F18 first-run empty state
(progress.md:34-35) shows cost "$0", which is F18.4. The product-designer's checklist contradicts the rule
it must follow, and a `ready` dashboard would ship a placeholder box R6 calls a dead end.
Rule: After adding a "not shown in v1" rule, grep the required-states lists, the page inventory and every
empty state for each hidden item and remove or re-label it there in the same edit.

### 2026-10-30: Release-state grep searched the link text, not the whole hidden class (#79)
judge_design usability FAIL, round 1. ia.md R6 "Before the catalog ships" hides a class of controls (top-bar
"Курс", "Открыть курс", the Card button "Начать" / "Продолжить", module rows, breadcrumbs), but the design
file's grep (plans/79-...-design.md:147-148) searched only "Курс" and "Открыть курс". So
dashboard/acceptance.md AC1, AC2, AC4, AC5, AC9 (unconditional: "the Card shows the first `ready` lesson",
"the course line counts...") stay unscoped, and against #29's build with module 00 `ready` they fail and
contradict the planned AC14 ("no link to a `/courses/...` route appears anywhere").
Rule: When a release rule hides a class of controls, grep every member of the class (labels, routes,
component names) and scope every acceptance check that describes a hidden control to its release.

### 2026-11-03: README rewrite states prototype-only mechanics as the shared control spec (#80, judge_design usability)
plans/80-proto-css-fixes-design.md D4 rewrites design/system/README.md:86 to say controls use their height "as a
minimum height, so a control grows instead of clipping" and "buttons and inputs have no vertical padding". The
README is the design-dev contract (ADR-0006) and says "every value is a class in the app" (:59), yet the shipped
app uses fixed `h-9`/`h-8` (button.tsx:32-34, input.tsx:14) and the input keeps `py-1.5`, and the task declares
"apps/web needs no change". The truth check in D4 checked the sentences only against proto.css, so after merge the
contract says one thing and the app, which is "ready", does another, with no follow-up recorded.
Rule: When rewriting a README rule that binds the app, check every sentence against the app's classes too; either
scope the mechanism to the prototype in the sentence itself or record the app change as a tracked follow-up.

### 2026-11-03: Acceptance check prints member counts but never asserts them, so an absent member passes (#80, judge_design consistency)
plans/80-proto-css-fixes-check.mjs skips every element without a box and only prints the per-member counts; the
expected counts live in a table in the design (D6) that a human is asked to compare. On the patched tree with the
icon button renamed, every non-busy aria-disabled gallery button stripped and every `.env-details` and
`.dropdown-check` renamed, the script still prints ALL PASS and exits 0: the 36x36 guard, the not-allowed negative
cursor case and two class D members are silently gone.
Rule: A check that enumerates class members asserts each member's expected count (per page and width) in code, and
treats a missing optional probe (`undefined`) as a finding where the design says the member exists.

### 2026-11-04: Registered copy checked against the sample data, not the real cases; spec gaps at state seams (#69, judge_design usability)
Round 1 usability FAIL. The budget confirmation's "...на эти проверки:" (checks.md:224-226, ia.md:69) is plural, but
the first real cases (L4 `plan-rubric`, L5 `agents-md-rubric`) put exactly one check in the list; only the two-item
sample was read. "Агент потратит..." names the rubric grader, which the register calls "ментор" ("оценка ментора"),
and "агент" (also Claude Code in the terminal, ia.md:63) has no vocabulary row. The check bar's "Переподключиться"
gives no feedback and has no focus target when the server is still unreachable (checks.md:283-285). A tab that
becomes visible removes "Открыть результаты" with no focus rule (checks.md:171-172). The row's "grader message of the
latest result that has one" and the "newer run ended" check need data the requirements do not list. The meta
"лимит M:SS" is keyed to the latest result, so a passed or closed row can show it under "Пройдено" or "Закрыта".
Rule: Read every registered string with N = 1 and with the smallest real lesson case, not only with the sample; give
every new word a vocabulary row; for every control or state change, write the outcome on failure and the focus target;
check every row rule against every status word it can sit next to; trace each data-dependent sentence to a named field.

### 2026-11-04: New background transitions remove a focused check-bar control with no focus target (#69, judge_design accessibility)
#69 added state changes the learner does not trigger in the tab that has focus: a hidden tab that becomes visible
re-reads the check states and either clears the end text and removes "Открыть результаты" (checks.md:171-172) or
attaches to a running run, where "Дождитесь окончания проверки" wins over "Сначала запустите окружение" and "К
окружению" goes too (ia.md:142, 149-155). R2's focus rule (ia.md:188-195) names a target only for "an activated
control removes itself", so a focused "Открыть результаты" or "К окружению" falls back to `body`, against R2's own
"Focus never falls back to body" and WCAG 2.4.3. The same design left the check bar's "Переподключиться" with an
unreachable server as "the state stays" (checks.md:283-285): no text changes, so nothing is announced and the press
has no perceivable result. R2's first bullet still says every live container is empty on load (ia.md:168) while
the next bullet and A69-6 render S3's text on load.
Rule: For every new state transition, list which controls it removes and whether one may hold focus at that
moment, including transitions nobody activated (visibility, load, server push); name the focus target for each. A
control whose action can fail with no state change must still change the live text (busy text, then the failure
text again), so the outcome is announced.

### 2026-11-04: Vocabulary row and token rationale contradict the sources they cite (#69, judge_design consistency)
#69 added the vocabulary row "run | проверка" (ia.md:29) next to "attempt | попытка" (ia.md:28) without relating
the two, while ADR-0007:63 defines an attempt as one grading run and the design note's dev requirements head the run
section "Per run (attempt)". In check copy "попытка" is one check's result ("Неудачных попыток: N" per row), and
"cost of an attempt / Стоимость попытки" (ia.md:33) is shown per row, so one run with two token-spending checks
shows two different "Стоимость попытки" values for what the vocabulary calls one attempt. Separately, checks.md:43-44
justifies `warning` for the runner error with "the cross means 'your work missed the bar'", while the counted
"Время вышло" (checks.md:35, 50-51: "counted, like Не пройдено") stays `warning` and ADR-0007:54 files a timeout
under "the learner's work missed the bar": the stated rule does not produce the table.
Rule: A new vocabulary row names how it relates to every neighbouring term and to the ADR's definition of the same
word; a token rationale is a rule, so run it over every row of the table before writing it down.

### 2026-11-04: A new comparison rule with no baseline, and a trigger narrower than its own table (#69, judge_design round 2, usability)
Revision 2 added B9 "a newer finished run (its attempt id differs from the one this page shows)" and the data line
"the UI compares `attemptId` with the one it shows". A page loaded with an empty status line (B1) shows no run, so
the first return to the tab finds a "different" id and announces yesterday's end text as if a run had just ended;
and a tab in "Не удалось получить результат проверки" shows the same id as the run that has since ended, so B9 never
fires there. Separately, F13 error states (checks.md:432) and A69-7 re-read on `visibilitychange` only in "a tab
that never attached", while B8-B10 remove "Переподключиться", which exists only in a tab that did attach.
Rule: A comparison rule names its baseline at every starting state (load with nothing shown, mid-run, after a
failed stream), and the trigger of a transition table row must reach every control the row says it removes.

### 2026-11-04: A vocabulary fix stated as an absolute that the register itself breaks (#69, judge_design round 2, consistency)
The round-1 finding asked the vocabulary to state how attempt, run and check relate. Revision 2 wrote two absolutes:
"In docs 'attempt' means only this record, never one check's result" and "no UI string says 'попытка' for the
run" (ia.md:30-31). The next row is "attempt limit" (per check, ia.md:32), and R7, the F14 title, checks.md:39,
:108-116, :193-195, :498-535 and the data fields `attemptLimit` / `lastAttemptCount` (design note §4, which also
says "every 'attempt' below is the ADR record") all count one check's results. In UI copy "История попыток",
"Попыток пока нет. Нажмите "Проверить"..." (shown in v1, checks.md:461) and "Ментор читает попытку" name the run.
Rule: Before writing "only" or "never" into a vocabulary row, grep the word (both languages, every flow and the data
section) and list each hit under the sense it uses; if both senses exist, the row names both and which strings own
each, instead of a rule the docs break.

### 2026-11-04: A flow fix with no system work item for the markup it contradicts (#69, judge_design round 2, consistency)
Revision 2 made the row running time "not live, no `role="timer"` there" (checks.md:97-101, ia.md:187-190) and
logged it as fixed, but `components.html:387` and `prototype.html:388`, `:445` render
`<span class="timer" role="timer">` inside `.check-row-trigger`, `README.md:182` defines `.timer` as `role="timer"`,
and no §3.2 / §3.3 item changes them, so the authors would ship markup the flow forbids.
Rule: When a flow fix changes how a component is marked up, grep its class in `design/system/` and `design/pages/`
and add a work item for every hit in the same revision.

### 2026-11-09: A new flow's run step sent to the old state, which shows another data set (#69, judge_ux round 1, usability)
Design note §3.3 sent "Проверить" of `limit-warning` (F14.1 -> F14.2, the last-attempt run) and `results-limit-known`
to the #50 state `check-running`. That state draws the limit-unknown lesson: the row reads "Идёт" "0:12 из 0:30" with
no "Осталась 1 попытка" and the counter "Неудачных попыток: 2". So in the prototype the warning disappears the moment
the last attempt starts, against checks.md:123 ("Идёт": the warning, yes), and the counter drops from "9 из 10" to "2".
`mixed -> mixed-running` and both budget runs were given their own running states; F14 was not. The product-designer
followed the table faithfully, and the headless run checks each state alone, so nothing caught it.
Rule: For every new state with a run control, name a target state whose rows continue that state's data (same
counters, same limit form, the meta of the running word) or add one; reusing an older state is allowed only after
diffing its rows against the source state.

### 2026-11-03: Acceptance check asserts the not-found members but not the lesson and catalog keyboard members (#83, judge_design accessibility)
plans/83-app-shell-states-check.mjs counts every not-found member in code, but for W2 and W3 it only asks that
"Не удалось загрузить курс" occur twice anywhere in design/pages/lesson/acceptance.md, and it reads no catalog or
dashboard acceptance file at all. Appending the string twice under "Open questions" satisfies it (run), while the
lesson `F6` row for the course error, its Tab order, AC19 (three retry focus outcomes), AC20 and the D5 heading
mapping, catalog AC8's not-found focus outcome (D7) and the "Course id unknown" scoping lines can all be missing.
The not-found "focus does not move on arrival" half of AC9 is not measured either.
Rule: Every work item that changes a keyboard or focus contract (F6 rows, Tab order, retry focus, heading levels)
gets a code assertion of its own row or AC, located by its heading or row key, never a string count over the file.

### 2026-11-03: Declined a decision the issue assigned to design, and recorded scope only in git-ignored plans/ (#83, judge_design usability)
Issue #83's owner comment asks design to "decide whether the design accepts" the Radix Tabs ring on first
mouse click (F3). The design answered "app behaviour, not a design rule ... dev decides", and the F3, G1 and
`.checks-panel h2` (#69) hand-offs exist only in `plans/83-app-shell-states-design.md`, which is git-ignored:
no lesson acceptance open question, no follow-up issue, nothing on #69. The same phase also left two rows
describing a "Course id unknown" member unscoped or misstated: the ia.md R2 retry sentence names targets
("the catalog h1, the lesson h1, or ... the error's own h1") for a list that includes the dashboard and the
lesson text-load retries, whose targets are the Card heading and the tab panel; the inventory Purpose says
not-found "links to the catalog" without the no-course exception.
Rule: An item the issue explicitly asks design to decide is decided (even "accepted, because ...") in a
committed design file; anything handed off goes to a durable place (issue, comment on the owning issue, Open
questions); every enumeration in a rule is checked against each member it lists.

### 2026-11-03: "Reuse the drawn composition unchanged" pointed at markup that lacks the attribute the design requires (#83, judge_design consistency)
D3 says the lesson course error is the catalog's `#state-course-error` "unchanged", with the h1 as Alert title
carrying `tabindex="-1"` so a second failed retry can focus it (also `catalog.md:38`, `lesson-environment.md:89,95`,
`ia.md:171-172`; the app's `course-error.tsx:26` has `id="course-error-title" tabIndex={-1}`). The drawn reference,
`design/pages/catalog/prototype.html:67`, is `<h1 class="alert-title text-sm">` with no id and no tabindex, and W3
says "No change to either prototype", so the lesson acceptance would send dev to a drawing that contradicts its own
spec. The acceptance check asserts neither this attribute nor that the new `.prose h4` rule uses the scale tokens
(`--text-lg`, `--text-lg-line`, `--space-6`) rather than equal raw lengths: computed px cannot tell them apart.
Rule: Before declaring "reuse X unchanged", diff X's markup against every attribute the design states for it and
against the app component; a mismatch is a work item, and the check asserts the attribute and the token names.

### 2026-11-03: README truth table accepted "h3 on pages" without checking a single page h3 (#83, judge_design round 2)
The D5 truth table marked the README `text-lg` row "card and dialog titles; h3 on pages; h4 in prose" as holding,
citing only `proto.css:114` for h3 and only the app's `.prose h4` for the app column. Every page h3 outside prose
(catalog "Чему научитесь") is `text-sm` (`proto.css:520`, `apps/web/components/catalog/module-section.tsx:33`), so
the phrase is false on both sides, and the check script locks it in. The phrase came from a judge note; the truth
table exists to catch exactly that.
Rule: A README truth-table row verifies every phrase in the sentence against both proto.css and the app, by
grepping the rendered uses, including phrases a judge asked for.

### 2026-11-03: New lesson course-error state left R4 and the not-found route set unscoped (#83, judge_design round 2, usability)
Round 2 added the lesson page whose course cannot be read and scoped R3 to it ("none of the three regions
exists"), but `ia.md` R4 still says, with no exception, that the lesson page's `main` holds "Урок", "Проверка" and
"Окружение" and gives a Tab order through breadcrumbs ("Курс", module), a line the design's own grep terms
(`"Курс"`, `breadcrumb`) match. The not-found entry set was also stated three ways: the inventory Route
(the file the not-found acceptance Route copies) and `lesson-environment.md` F7 error states and retry clause
omit a lesson URL whose course id is not the course's, which the app sends to not-found
(`lessons/[lessonId]/page.tsx:71-72`) and `catalog.md` F5 and the R2 table header include. Round 1 U3 was
this class (a statement not scoped to the case); fixing the listed members only left these.
Rule: When a design adds a state to a page, grep every rule that describes that page's structure, Tab order and
entry causes (`main holds`, `Tab order`, `Route`, the page's own region and control names), and scope each one or
list it as unchanged with the reason; state each set (such as "the ways into not-found") once and point to it.

### 2026-11-04: Deep-link focus rule did not cover every value the linking rows carry (#72, judge_design round 1, accessibility)
F19 says `?attempt=` expands and focuses that attempt's disclosure, with a fallback only for ids that are not
a finished attempt. But F18.3 links every attempt row, including a finished attempt with no check result, which
A72-14 makes a plain list item with nothing to expand or focus; and the arrival while the history read fails had no
stated outcome. Two reachable arrivals had no focus target.
Rule: For every deep link that moves focus, enumerate each value the linking page can emit times each state of
the target section (loaded, empty, error, item rendered as non-interactive) and state the focus target for each.

### 2026-11-04: Ranking rule and status words checked at one corner only (#72, judge_design round 1, usability)
A72-2 sorts closed checks first in "Где трудно" and drops a check only when it passes later. A closed check is
final, so after five closed checks the list never changes again, and its reason ("where to go back now") does
not fit a check where nothing can be done. The attempt summary gives "Сбой проверки, попытка не засчитана" only to
runner errors, so a format-error or an uncounted-timeout attempt reads "Пройдено проверок: 0 из 1", the same as a
counted failure. A72-8 says the word carries the meaning, but the `aria-hidden` icon is the only difference.
The "Words" paragraph also says "attempt is always the record" while F18.4 in the same file shows the per-check
"Неудачных попыток: N".
Rule: For every list rule, walk the end state where a member can never leave (final states, the cap reached) and
say what the list shows then. For every summary set, list each result kind and check that two kinds the learner
must tell apart never get the same text. Grep the file for every "always" or "never" claim about a word.

### 2026-11-04: Icon rule named a shape the system does not have, and pointers checked by memory (#72, judge_design round 1, consistency)
A72-8 gives a running attempt "the `info` ring without spin". No `.status-icon` variant is that: `info` is an "i"
glyph, `running` is the spinning ring that #69 pairs with "Идёт". So either the design adds a variant it says it
does not add, or one word gets two icons on two pages. The same rule's "check mark when every result passed" is
vacuously true for an attempt with no result, which reads "Сбой проверки, попытка не засчитана" (warning in
#69). The new page-copy row `ia.md:81` points to "the lesson row above", which sits below it, and ADR item 11
calls a mentor review "an agent call", which the vocabulary forbids.
Rule: Every icon a flow names is a `data-status` value grepped in `proto.css`, and the same word gets the same
value as in its source set; every "all/every" rule is checked on the empty set. Every "above/below/row X" pointer
and every English term in a new doc line is grepped against the file and the vocabulary before hand-off.

### 2026-11-04: Mapped a snapshot status to an animated icon (#72, judge_design round 2, accessibility)
A72-8 mapped the dashboard's "Идёт" to `.status-icon[data-status="running"]`, which spins with
`animation: ... infinite` (`proto.css:270`). On the Проверки tab that ring is live and stops with the run; on
the dashboard the row is a snapshot that is never updated until reload, so the ring would spin forever after
the run ended, with no pause control (WCAG 2.2.2), and it contradicted the decision's own "the ring is a
snapshot". Cost a review round.
Rule: When a flow reuses an icon in a new place, read its CSS for animation; an animated icon only where the
state it shows is live and ends, a static form wherever the page shows a snapshot.

### 2026-11-04: Outcome sweep enumerated status kinds, not kind x counting rule; new focus target landed on stale copy (#72, judge_design round 2)
Sweep 2 listed every #69 status word but not the S1 case: a failure on a check that already passed (spends no
attempt, `checks.md` F14 note). Its bucket in "attempt summary" is undefined, and whichever #34 picks falsifies
A72-6 ("words alone tell counted from uncounted") or A72-8 ("row and panel differ only for two cases"). The new
deep-link row 3 also moves focus to the F19 empty text "Нажмите "Проверить"" while that button is disabled by the
running first attempt.
Rule: Sweep outcomes over the product of result kind and every counting rule (S1, S2, budget, server flags), not
the status table alone; and for every new focus target, read the text that follows it in that exact state.

### 2026-11-04: New summary note borrowed #69's "попытка не засчитана" for a different set (#72, judge_design round 2, consistency)
The round-1 fix added the attempt-summary note "Проверок с незасчитанной попыткой: N", defined as uncounted
results with runner errors left out and budget-spent-not-counted results put in. #69 defines "попытка не
засчитана" as every result that does not count, the runner error included ("Сбой проверки, попытка не
засчитана"), and the budget variant's word does not say it. So the row's count disagrees with the words in its
own panel, in both directions (design note `attempts-mixed`: the panel shows two "попытка не засчитана", the row
says 1). Cost a review round.
Rule: A new string built from an existing concept's words counts exactly that concept's set. Before adding it,
list the results whose existing word contains those words and check the new count equals them; if it cannot,
word it so it does not name the concept.

### 2026-11-04: Example attempt's summary did not recount to its own drawn panel (#72, judge_design round 3, usability)
Round 3 swept every result kind and combination in the abstract (sweeps 5 and 6) but not the concrete
prototype states. Design note §5.2 has "№ 3" reading "Пройдено проверок: 1 из 2. Проверок с незасчитанной
попыткой: 1" in `history`, while `history-open` expands it to three items (a pass, a runner error and a
removed check), and gives the removed check's item no status word. A72-6 counts every panel item in M, so the
author would draw a row that contradicts its panel. That cost round 4.
Rule: After a counting rule changes, recount every worked example and every prototype state that names both a
summary and its items (design note, flow file, ia.md examples) against the rule, item by item.

### 2026-11-04: Claimed a word had no icon without reading the prototype that draws it (#72, judge_design round 3, consistency)
A72-8 justified a new static `.status-icon` value for the dashboard's "Идёт проверка" by saying #69 shows that
word "with no icon", so "no word gets two icons". #69's lesson prototype draws the tab's ", идёт проверка"
next to `data-status="running"` (`prototype.html:175`) and the bar's "Идёт проверка" beside a `.spinner`
(`:507`, `:515`), and `checks.md:328` names the spinner. The new value would give the run word a second
icon, and the declaration sent to the ui-designer ("pairs only with "Идёт проверка"") was false.
Rule: Before claiming how an existing word is drawn (icon, no icon, which value), grep the word and its
visually hidden forms in `design/pages/*/prototype.html` and read the markup next to it.

### 2026-11-04: Made an error appear in the background with no announcement (#72, judge_design round 4, accessibility)
Round 4 changed F19 so that a failed history re-read after the first run replaces "Попыток пока нет" with the
error state "История попыток недоступна", and stated "nothing is announced" (`progress.md:208-212`). Until
round 3 a failed re-read changed nothing visible, so silence was fine. Now an error message appears without
focus and without a role, which is WCAG 4.1.3 (failure F103); a screen reader user whose focus is on the h3
(deep link row 3) is not told either, since a focused heading's text change is not reliably read. That cost
round 5.
Rule: Whenever an edit makes new text appear without a focus move (an error, a result, a state word), say how
it is announced (a live container that exists from load, listed in `ia.md` R2) or why it is not a status
message; "nothing in this flow is live" stops covering it the moment it shows something.

### 2026-11-04: Prototype links sent every dashboard row to one deep-link state (#72, judge_design round 4, usability)
Design note §5.1 prescribed one href for every "Последние попытки" row, `#state-history-deep-link` ("№ 3"
expanded and focused, deep-link row 1). The `attempts` state draws an "Идёт проверка" row and a no-result row,
whose arrivals are rows 3 and 2 (heading focused, nothing expanded; a plain item). The states drawn for those
rows (`history-deep-link-running`, `-plain`) were reachable from no row, so the prototype click path would
contradict A72-9 and the deep-link table.
Rule: When a page links to states of another page, map each drawn source sample to the target state of its own
case (one row of the arrival table each) and recount that the target shows what the source row says.

### 2026-11-04: Re-drawn samples broke the newest-five rule and left the cost rows' targets on another release (#72, judge_design round 5, usability)
Round 5 made every dashboard attempt row lesson L's. `attempts-mixed` kept "Где трудно" as `attempts` (lesson
P's checks with 3 and 9 failed results, so at least 9 older attempts of a `ready` lesson) and drew 3 rows, while
F18.3 lists the 5 newest attempts over every `ready` lesson. The #37 cost states kept the #35 links, so a row
reading "Потрачено: $0.08" opens the attempt without its cost; Sweep 9 claimed a match through `history-cost`,
which no row opens.
Rule: After re-drawing a sample, re-derive every section of the same state from the same data (the rows a list
rule would select, the counters that imply attempts) and walk each link of every state that reuses the sample,
checking the target's release as well as its case.

### 2026-11-10: Flow cited another task's prototype by line number, stale after the merge (#72, judge_ux round 1, consistency)
progress.md A72-8 pointed at `design/pages/lesson/prototype.html:175`, `:515` and `:507` on #69's branch. After
#69 merged and #72 added its states, `:175` is the hidden "Урок" region heading and the cited elements sit at
`:223`, `:1795` and `:1784`, so the flow sends dev to the wrong element.
Rule: In a flow, cite a prototype element by id, class or selector, never by line number; a line number into a
file another task is still rewriting is wrong the day that task lands.

### 2026-11-10: Stated the plain item's computed name without its focus condition (#72, judge_ux round 3, accessibility)
progress.md A72-19 (:500-502) says "Chromium computes its name from its contents (name source `contents`,
measured)" without a condition. Measured: only while the `li` has focus; unfocused it has no name. ia.md:545
puts the same sentence in the focus-on-load column, where it holds.
Rule: A flow sentence that reports a browser measurement carries the measurement's condition (focused,
expanded, theme) with it.

### 2026-11-10: Widened a concept by decision but left its vocabulary definition narrow (#72 merge with #70, judge_design round 1, consistency)
A72-17 (progress.md:502-513) decides that every answered quiz send is an attempt record that is not a run,
and cites the `ia.md` rows "run" and "attempt (record of a run)" as keeping the two apart. Those rows
(ia.md:31-32), checks.md:24-30 and progress.md:19-20 still define the record as "ADR-0007's record of one
run", the run row says every record is a saved run, and A72-10 (progress.md:474-475) numbers records
"because the learner pressed "Проверить" each time". The register now says a quiz record cannot exist.
Rule: When a merge decision adds a new member to a concept, grep the concept's definition in every flow
file ("record of one run", the row title, the reasons that name its old source) and widen each one in the
same change; a decision that cites a definition must be true against that definition's text.

### 2026-11-10: Made quiz sends attempt records without checking who reads "latest attempt" (#72, merge with #70, judge_design round 1, accessibility)
A72-17 decided that every answered quiz send is an attempt record, but the check bar's re-read baseline is
`latestFinishedAttempt.attemptId`, "the latest finished attempt record" (checks.md "Baseline of a re-read"),
and P7 keeps the baseline after a send. Read literally, the next visibility re-read is B9 and announces a run
end for a run that never happened, the quiz outcome a second time.
Rule: When a decision widens what a data term covers (here "attempt record"), grep every field and rule that
uses the term (`latestFinishedAttempt`, baselines, counts) and state for each whether the new members count.

### 2026-11-10: Made quiz sends attempt records without following the field that counts records (#72 merge with #70, judge_design round 1, usability)
The merge decided that every answered quiz send is an attempt record (A72-17, T1) but left `checks.md`
"Baseline of a re-read" (`latestFinishedAttempt.attemptId`, B8-B11) and the vocabulary row "attempt (record
of a run)" as they were. Read as written, a visibility re-read after a quiz send sets a run end text in the
check bar, against Stepan's P6; read the other way, the history misses a quiz record sent in another tab.
T1 and T3 were also not added to `quiz.md` "Requirements for #36", the list #36 is built against.
Rule: When a decision widens what a stored entity holds, grep every field, rule and vocabulary row that reads
that entity and say for each whether the new kind is in or out; put each new demand on another issue into
that issue's requirements list.

### 2026-11-10: Widened the record's definition but left "run" in the definitions next to it (#72 merge with #70, judge_design round 2, consistency)
The round-1 fix renamed the vocabulary rows and widened the attempt record to quiz sends, but two definitions
in the same ranges still tie the concept to a run: `ia.md:32` quotes ADR-0007 item 5 ("one grading run started
by one learner action") as the definition of every attempt record, then says a quiz attempt record "is never a
run", so the row uses "run" in two senses; `checks.md:38` still heads the per-check sense "one check's result in
a run", while the same bullet counts quiz results and ends "one answered quiz send is one record and one result".
Rule: After widening a term, grep the word of the old scope ("run") inside every definition of that term and of
its sibling senses, and either replace it or say in place how a quoted source's wider word maps to the
vocabulary's narrower one.

### 2026-11-10: Fixed a two-senses finding by adding an absolute claim that is false (#72 merge with #70, judge_design round 3, consistency)
The round-2 fix of `ia.md:32` maps ADR-0007's "grading run" to both record kinds, which is right, but adds that
the vocabulary's run is "the only sense of "run" in these docs". `design/flows/` uses "run" in other senses:
"First run" for an empty product (`progress.md:92`, `dashboard.md:47`, "first-run failure" `auth.md:44`) and
GitHub Actions runs ("`gh run list` shows 10 runs", `progress.md:358`).
Rule: Before writing "the only" / "never" / "every" about a word in the docs, grep the word across all of
`design/flows/` and list the exceptions, or scope the claim to what the grep proves.

### 2026-11-10: Widened a "last read" baseline without following what it suppresses (#72 merge with #138, judge_design round 4, accessibility)
Round 4 added "this page's own send that timed out and the server recorded" to the B27 reads that set the
"changed since the page last read it" baseline (`quiz.md:179`). That baseline suppresses the result block's
lesson line on the next answer. After a B27 re-read, the retry of the timed-out send returns the recorded
result with no "Урок пройден", and P8 has emptied the status line, so the lesson outcome of that send is
announced and shown nowhere, against `quiz.md:202` "announced once". The exclusion is right only for a send
announced in another browser tab.
Rule: When adding a case to a list that suppresses an announcement ("already said", "already read"), name
where that case was said; if nowhere, it does not belong in the list.

### 2026-11-11: Excluded one silent read from the baseline, not the class (#72 merge with #138, judge_design round 5, accessibility)
The round-4 fix took B27 out of the "changed since the page last read it" reads while this page's own
timed-out send waits for its retry (`quiz.md:179-183`), but left the other reads that do not say the lesson
status: a run end with summary 4 (which wins over 5 and 6) and a B8 re-read followed by summary 3 or 4. After
either, the retry of a recorded send that finished the lesson carries no lesson line, so the outcome is
announced zero times, against `quiz.md:641` "nothing else in this page view says it".
Rule: A read suppresses an announcement only if that read itself showed or announced the same fact; when
fixing one silent read, list every read in the baseline and keep only those that said it.

### 2026-11-11: Started the "only reads that said it count" window at the failure, not at the send (#72 merge with #138, judge_design round 6, accessibility)
The round-5 fix made only a read with summary 5 or 6 count while the own failed send waits for its retry
(`quiz.md:179-185`), but the same silent reads (a run end with summary 4, B8, B27 for this page's own send)
can come while the send is still in flight, which may last until a network timeout with the panel left
(`quiz.md:313-316`). The ordinary rule counts them, so the answer or the retry finds the lesson status
unchanged and "Урок пройден" is announced zero times, against row "1, 2 or 3" (`quiz.md:204`).
Rule: A window that suppresses a baseline read starts when the uncertainty starts (the send leaves), not when
the page first notices it (the error); walk every read between the send and its answer.

### 2026-11-04: Quiz send left the shared check bar stale, and flow behaviour lived only in plans/ (#70, judge_design round 1, usability)
`quiz.md` "Lesson outcome after a send" says a quiz send never sets the check bar status line, but never says what
the line then shows. With #69's `checks.md` the quiz counts in "Пройдено: N из M", so after a quiz pass the line keeps
a false "Пройдено: 1 из 2" next to the result block's "Урок пройден"; a quiz close that makes S3 disables
"Проверить" ("Проверки завершены") while the line stays empty or stale, where #69 requires summary 6 and "Открыть
результаты"; and summary 7's "Закрытых проверок" / "Осталась 1 попытка" notes may count a quiz no run includes. The
confirmation question put to Stepan (design note §12, Q2) named none of these corners. Separately, the error-summary
update after answering (A9), the answer lock while sending (A12) and the loading state (`quiz-loading`) were decided
only in the git-ignored design note, so the prototype would draw states no flow describes, and P5/P6 were not
recorded in `quiz.md`.
Rule: When a new surface affects a shared element (check bar, row sets, status line), walk that element's every
state in the owning flow (empty, holding an earlier end text, the nothing-to-run state, each note) after the new
action, write the result into the flow, and put those corners in the question to Stepan; every behaviour a prototype
state draws must be in the committed flow, not only in plans/.

### 2026-11-04: "Reuse X" rows that do not match X's markup, and register placeholders that swap meaning (#70, judge_design round 1, consistency)
The #70 design note's component table marked as plain reuse: `.icon-note` for the exact-set note "with no icon"
(every `.icon-note` in the system has a leading `.status-icon`, and a group's description note already has
`.field-description`); `.icon-note` (muted) for the quiz header's "Осталась 1 попытка", which #69 draws in the
check row with `[data-tone="warning"]` and foreground words; "Alert as focusable message" for the quiz load error,
whose analogue, the lesson text load error, is a plain destructive `.alert` that never takes focus; and the #69
check row "differences in quiz.md only", although the quiz row adds a panel button and a status word with no icon.
In the register, `quiz.md` defines N as the question count and M as the attempt limit, then writes "Вопрос N из M"
(N the index, M the count), and the quiz row uses K and C, which the closed-set placeholder list does not admit. The
merge note "the merge takes this row" also left the row citing "Осталась 1 попытка" in the check row note set, which
#69 moves to a new "check row meta" set.
Rule: For every "yes, reuse X" row, open X's rule in proto.css and one real use of X, and write the row as a variant
(with what changes) when the new use drops a part, changes a colour or role, or adds an item; for a string that
already exists elsewhere, reuse that element's markup. Keep one meaning per placeholder letter across a flow and
`ia.md`, and when a merge "takes this row", re-read every set name the row cites against the other branch.

### 2026-11-04: Send outcome specified only for a learner who stays on the Квиз tab (#70, judge_design round 2, usability)
`quiz.md` locks only the options while sending; the left-pane tab list stays live, and Exit allows "any other tab"
at any time. Yet every send outcome assumes the Квиз panel is shown: "a result arrives" moves focus to the result
block, the send error and the stale-attempt refusal move focus into the panel, and P8 says the lesson outcome "is
announced once, by the result block's lesson line" while the check bar changes silently. A learner who presses
"Отправить ответы" and then selects Проверки or Теория (one click, or Shift+Tab to the tab list) gets a focus target
in an inactive, possibly unmounted panel (focus to `body`, against R2) and, in S3, no announcement anywhere.
Rule: For every "focus moves to X" or "announced by X" after an asynchronous action, state what happens when X's
container is hidden or unmounted at the moment the answer arrives (another tab selected, one-pane mode with the
other pane shown), and make the outcome reachable and announced in that case too.

### 2026-11-04: Prototype attribute list left out the tab switch of a cross-tab action (#70, judge_design round 2, consistency)
Plan §4 "Every attribute a new state must touch" gives "Пройти квиз" (Проверки tab, quiz check row) only
`data-goto-state="quiz"` and `data-focus` on the panel `h2`, and says it works "as "Открыть результаты" does".
In #69's proto.js `gotoState` calls `setState(name, { keepTabs: true })` (A17): each tab list keeps its selected tab
while the new state still shows it, so `data-select-in-states` on `#tab-quiz` does not apply. Only
`data-select-tab` switches the tab, and #69's "Открыть результаты" carries `data-select-tab="tab-checks"`. Built as
listed, "Пройти квиз" leaves Проверки selected and focuses an `h2` inside a hidden panel.
Rule: Before listing "every attribute" for a control that moves to another state, read proto.js `gotoState` and
`setState` on the branch the prototype will be built on, and copy every attribute of the existing control the new
one is said to work like.

### 2026-11-04: Quiz notice removal trigger misses the "focus left, panel still shown" case (#70, judge_design round 3, accessibility)
`quiz.md` :286 defines the Квиз panel as "left" when it is not shown OR when focus is outside it, and the
notice (P9) is set in both cases. But the notice is removed only "when the Квиз panel becomes shown by any
route" (:344, :356; `ia.md` :172-174). In two panes with Квиз selected, a learner who presses "Отправить
ответы" and moves to the terminal gets the notice while the panel stays shown; coming back by Tab or click
never "shows" the panel, so the notice stays. The next send from the panel then focuses a new result block
while "Уведомления" still states the old outcome (false status text), and the "announced once" argument
(:341-343, "the next send needs the panel shown, which removes the notice first") rests on a premise that
does not hold.
Rule: When a message is set under a condition with several branches (A or B), check that its removal
trigger ends every branch, and walk each branch to the next action that relies on the message being gone.

### 2026-11-04: Quiz notice templates join to a double full stop, and the refusal row claims the send was checked (#70, judge_design round 3, usability)
`ia.md` :59 says each notice text is "optionally followed, joined with ". ", by "Осталась 1 попытка"", and
`quiz.md` :322 appends ". Осталась 1 попытка" to "Ответы квиза проверены. Верно C из Q. Нужно K.", which already
ends in a full stop: the template dev writes yields "Нужно 5.. Осталась 1 попытка". The other base texts end
without a full stop ("Квиз пройден"), so terminal punctuation also differs between rows. The refusal row
(`quiz.md` :326) reuses the failed row, "Ответы квиза проверены. Верно C из Q...", for a send the server refused
and counted nothing (`quiz.md` :481-485): the notice tells the learner their answers were checked and scored C,
while the C is another browser tab's attempt and their selection was never scored.
Rule: Write out every composed notice string in full, one line per combination, and read each one aloud; a
reused text must be true for every outcome that reuses it, so check its verb ("проверены") against what the
server did in that outcome.

### 2026-11-04: Control table claimed "checked against proto.js" but never traced Back or the ?tab= arrival (#70, judge_design round 3, consistency)
Plan §4's control table traced each control forwards only. Run in Chromium with wt69 proto.js and the lesson
page script: after a `data-goto-state` control that also names a tab ("Пройти квиз"), the page's
MutationObserver writes `?tab=quiz` into the new entry, so Back changes the query as well as the hash, the
browser fires only `popstate`, and proto.js (which listens to `hashchange`) leaves the state as it is. For
"Открыть квиз" the `data-show-pane` branch selects Квиз before the push, so the observer rewrites the entry being
left to `?tab=quiz`, and Back restores state 21 with Квиз selected, the notice shown beside the Квиз panel and focus
on an unselected tab. The `next` of "Войти снова" carries `?tab=quiz`, but `TAB_QUERY_STATES` has no `quiz`, so the
F2 return lands on Теория and `?tab=` is rewritten to `theory`.
Rule: For every control row, also trace Back, a reload and an arrival with the `?tab=` value it writes, through
both the proto.js listeners and the page script, and run the round trip in a browser before you write "checked".

### 2026-11-04: Quiz notice set row allows combinations the flow forbids (#70, judge_design round 3, consistency)
`ia.md` :59 lets each of the four notice texts take "Осталась 1 попытка" (the first only) or the lesson line. So
"Ответы квиза не отправлены. Попробуйте снова." plus a lesson line, and "Квиз не пройден: попытки исчерпаны. Урок
пройден", are legal in the closed set, although `quiz.md` :322-325 says "never" and "only in S3". A closed set
lists a variant word for word, or the variant does not exist.
Rule: For a composed status string, list every legal combination word for word in the set row, and diff the
list against the flow's outcome table row by row.

### 2026-11-04: Notice focus rule assumes a click on a control moves focus (#70, judge_design round 4, accessibility)
`quiz.md` :386-390 says only two removal triggers can fire while focus is on "Открыть квиз", because "focus
entering the panel or a send starting means focus already left the notice". On Safari (and Firefox on macOS)
a mouse click on a button, radio or checkbox does not focus it, which the same file says at :254. So a pointer
learner with focus on "Открыть квиз" who clicks an option or "Отправить ответы" removes the notice while it still
holds focus. The focus table :488 does not list that case, and ia.md R2 :175 sends focus to the old result
block or send error. During a send that target is wrong: R1 keeps focus on the busy button, and a send error
that the new send replaces is a detached target, so focus would fall to `body`.
Rule: Before writing "trigger X means focus already left Y", check it for a pointer press in Safari. Write one
rule for every removal while focus is inside: focus goes to the control that was pressed if there is one,
otherwise to the outcome target.

### 2026-11-04: "Panel left" decided by focus alone, so a Safari mouse learner who never leaves is "away" (#70, judge_design round 4, usability)
`quiz.md` :286-287 calls the Квиз panel "left" when focus is outside it, and :265-266 says focus "stays on" the busy
button. On Safari and Firefox on macOS a click does not focus a button, radio or checkbox (the file says so at :254),
so a mouse learner who answers and clicks "Отправить ответы" has focus on `body` the whole time. By the rule that is
"outside the panel": every send of that learner gets the quiz notice, the result block never takes focus (it sits
above six questions, off screen from the button), and the notice stays until the next click in the panel, the
opposite of P9's "no notice when the panel is shown with focus in it".
Rule: When a rule branches on "where focus is", walk it for a pointer-only learner in Safari, where focus can be
`body` without the learner having gone anywhere, and say which branch `body` takes.

### 2026-11-04: Stale-attempt refusal in the panel shows another tab's score as the learner's own (#70, judge_design round 4, usability)
Round 3 fixed the notice for a refused send ("Ответы квиза не приняты: ..."), but `quiz.md` :513-517 still shows the
panel-shown end of the same event as "the latest result, the new attempt line and the learner's unsent selection
kept", with focus on the result block. That block is F15.4's: "Верно C из Q. Нужно K." and "Ответы остались
выбранными. ...". The learner reads a score their answers never got, next to their unsent answers, told the answers
"stayed selected". No string for the refusal exists in the quiz set, so the panel cannot say it.
Rule: When a fix changes what one surface says about an event, find every other surface that reports the same
event (notice and result block, panel shown and hidden) and make them say the same fact.

### 2026-11-04: Seams list missed one #69 line, and a draft for #36 kept a stale item count (#70, judge_design round 4, consistency)
`quiz.md` "Seams" says each item is a line the merge must change. It lists #69's vocabulary row and the `checks.md`
R7 table for "Попытка N из M" / "Попытка N", but not wt69 `ia.md:371` (R7: "A quiz follows the same rule ("Попытка N
из M" / "Попытка N", D2)"). After the merge the register would use N there and A in the quiz set. In the same round,
`quiz.md` gained item 10 under "Requirements for #36", while the plan §10 comment for #36 still says "items 1-9" and
does not mention history or arrival. `quiz.md:624` also attributes "replaces the query, no history entry" to the
Navigation model, which does not say that. The rule is in lesson `acceptance.md` :15-16 and AC17.
Rule: When a list claims to be complete ("each line the merge must change"), build it by grepping the other branch for
every string being renamed, not from memory. When adding a numbered item, grep every place that quotes the count.
Cite the file that actually states a rule.

### 2026-11-04: "Away" rule leaves the environment status bar, its menu and the reset dialog unclassified (#70, judge_design round 5, usability)
`quiz.md:291-292` defines away as "focus is inside the environment pane (the terminal or the editor)", while `:507` and
`ia.md:159` say "focus in the terminal or editor", and `:292-294` puts "everything else" in the panel. The "Окружение"
region also holds the status bar ("Действия", "Подробности", the status action), the Терминал / Редактор tab list, and
opens the "Действия" menu and the modal AlertDialog "Сбросить рабочую папку?" (F11.3), both usually portalled outside
the pane's DOM; the split handle belongs to no region. By the narrow reading a learner who sent, pressed `F6` to
"Окружение" and opened the reset dialog in two-pane mode with Квиз shown is "not away": focus is pulled out of a
modal dialog into the result block behind it. Dev cannot tell which reading is meant.
Rule: A rule that sorts "where focus is" into branches names every focusable place of the page (every region, the
split handle, every menu, dialog and popover that a region opens, wherever it is rendered) and its branch, and states
the rule in identical words in every file that repeats it.

### 2026-11-04: Check bar after a quiz send covers pass and close but not a refusal that finds the quiz passed or closed (#70, judge_design round 5, usability)
`quiz.md` "Check bar after a quiz send" (:177-185) keys every row on the send's own outcome (failed, passed, closing),
and P7/P8 on "a status line made untrue by a quiz send". A stale-attempt refusal (:535-547) re-reads the state and may
find the quiz passed or closed by another browser tab: the panel then shows the review, but the check bar keeps
"Пройдено: 1 из 2" or an enabled "Проверить" in S3, and no row says whether P7/P8 apply. The refusal was fixed for the
panel and the notice but not for the third surface that reports the quiz state.
Rule: When an outcome is added to an event (here: refused), add it as a row to every table keyed on that event's
outcomes, or state in the table why it needs none.

### 2026-11-04: Away rule worded as "environment pane" in one file and "terminal or editor" in another, and R3's own F6 landing sits in the gap (#70, judge_design round 5, consistency)
`quiz.md:52`, `:292`, `:377` and plan P10 / A27 say "environment pane"; `quiz.md:309`, `:507`, `:626` and `ia.md:159`
say "terminal or editor". By `ia.md` R3 (`:217`, F6 table) the "Окружение" region also holds the status bar, and
in two-pane mode `F6` into it lands on "Действия", not the terminal. So the default keyboard way to leave the
panel during a send is "away" by one wording and "not away" by the other, and the result block steals focus
only under the second. Same defect as the usability entry above, here as a vocabulary mismatch between the IA and
the flow.
Rule: A term that decides behaviour ("away", "in the panel") is defined once, with the region names of R3, and
every other file quotes that definition word for word; check it against the R3 F6 landing of each region.

### 2026-11-04: "Away" table kept the open user menu "not away" though it is a modal surface (#70, judge_design round 6, accessibility)
`quiz.md:307` classifies "the user menu and its open menu" as not away ("a short visit"), so a send answered
while it is open moves focus to the result block and sets no notice. The app's user menu is shadcn
`DropdownMenu` (`apps/web/components/user-menu.tsx:36`, no `modal` prop), and Radix menus default to
`modal = true`: `hideOthers` puts `aria-hidden` on the quiz panel and the trapped FocusScope sends focus back
to the menu item. The focus move fails, no notice is set, and the outcome is announced nowhere (4.1.3), in
the same round that wrote "a send answered while a modal is open never pulls focus out of it".
Rule: When classifying focus places, classify by what the component does when open (modal, focus trap,
`aria-hidden` on the rest), read from the app's component and its library source, not by the region it sits in.

### 2026-11-04: "Away" table marks places "not away" that the definition makes away when the panel is hidden (#70, judge_design round 6, usability)
`quiz.md:300` makes "the Квиз panel is not shown" away on its own, but the classification table gives the top bar
(`:307`), "Уведомления" (`:308`), "Проверка" (`:311`) and `body` (`:317`) one unconditional branch, "not away", with
the reason "the shown panel is in front of the learner". Only "Урок" (`:309-310`) and one-pane "Окружение" (`:316`)
are split by the panel axis. With Проверки selected (or one-pane "Окружение" shown) and focus on "Проверить", the
table says move focus to a result block in a hidden panel; the definition says away. `:537` and the #36 test at
`:659` ("a send answered while focus is in the check bar or the top bar also focuses the outcome") copy the
unconditional form, so the app test asserts the wrong branch.
Rule: A classification table over two axes (place x panel shown) splits every row by both axes, or states once that
the first axis wins; tests and focus tables that quote a row carry its condition.

### 2026-11-04: Refusal row of the check bar table skips status lines 5 and 6, which a cross-tab refusal can meet (#70, judge_design round 6, usability)
`quiz.md:192` covers a refused send for "any" status line but its branches are only "quiz open", "summary 7 untrue"
(P7) and "S3" (P8), and `:193` says lines 5 and 6 take no send. Across tabs they can: #69 re-reads check states when
a tab becomes visible (wt69 `checks.md` B9) and may show summary 6 or 5 from another tab's run, while the quiz panel
does not re-read (`quiz.md:581-582`). A send then is refused; P8 empties a true summary 6 just announced, and the
refusal block's lesson line ("when the lesson status ... changed since the page last read it", `:576`, `:361-362`)
may say the lesson outcome a second time, because "last read" is not defined to include a check-state re-read.
Rule: A row that claims "any" prior state is walked against every state of that axis, including the ones a later
row calls unreachable, and every such "unreachable" is checked against the other browser tab's paths.

### 2026-11-04: "Away" table sorts the same DropdownMenu two ways: the open user menu is "not away", the open "Действия" menu is "away" because "a modal must keep focus" (#70, judge_design round 6, consistency)
`quiz.md:307` puts "the user menu and its open menu" in "not away", so a send answered while it is open moves
focus to the result block; `quiz.md:315` puts the open "Действия" menu in "away" with the reason "a modal must
keep focus". Both are the one inventory component DropdownMenu (`design/system/README.md:163`, "top bar,
lesson"), and the app's user menu (`apps/web/components/user-menu.tsx`) is a Radix DropdownMenu with the default
`modal = true`, whose content traps focus (`@radix-ui/react-menu` `MenuRootContentModal`: `trapFocus:
context.open`). So the specified focus move out of an open user menu is impossible in the app (FocusScope sends
focus back) and contradicts the table's own reason. The definition's "another open modal dialog" does not cover
a menu, so the defect is in the one definition too.
Rule: When a classification gives a reason ("a modal must keep focus"), apply it to every instance of the same
component on the page (grep the inventory component and its app usages), not only to the instance in the region
being classified.

### 2026-11-04: Quiz notice relied on a live region that the open modal hides (#70, judge_design round 7, accessibility)
`quiz.md` "Away" (:314-323) classifies every Radix modal menu and AlertDialog as away because `hideOthers` puts
`aria-hidden` on the rest of the page, and then announces the outcome by the quiz notice, which is in the rest
of the page. `aria-hidden` 1.2.6 `hideOthers` spares only nodes matching `[aria-live], script`; the notice
container is specified as `role="status"` with no `aria-live` attribute (quiz.md:422, ia.md R2, lesson
`prototype.html:105-106`), so while the user menu, "Действия" or the reset dialog is open the notice lands in an
`aria-hidden` subtree and is announced nowhere (WCAG 4.1.3). Second gap of the same round: making "Уведомления"
away keeps focus on "Продолжить работу" while a pass or close replaces the option or busy button that R2
(ia.md:171) names as the return target after "Продолжить работу", and R2 has no rule for a return target that
no longer exists, so focus falls to `body`.
Rule: When a rule relies on a live region while a modal is open, check in the library source which nodes the
modal leaves exposed and specify the attribute that keeps the container exposed; when a rule keeps focus on a
control whose dismissal "returns focus", check that the return target can still exist.

### 2026-11-04: Focus table lists the "not away" places by example and leaves the Урок controls in neither row (#70, judge_design round 7, usability)
`quiz.md:570` defines the not-away row as "the Квиз panel shown, and focus in it, on `body`, in the check bar, or
in the top bar with no menu open", and `:572` quotes the away definition. The "Away" table (`:335`) makes the
left-pane tab list, breadcrumbs, lesson header, prerequisite links and the one-pane switch tab "Урок" not away
with the panel shown, but they are in neither focus-table row, so a keyboard learner who Shift+Tabs from
"Отправить ответы" to the Квиз tab has no specified focus target in the table dev tests from. The definition's
"Everything else is not away" is the rule; the table row turned it into a closed list that misses places.
Rule: A row that restates a complement ("not away") says "everything the definition does not name" and gives
places only as examples; diff its list against every "not away" cell of the classification table before sending.

### 2026-11-04: Quiz notice specified as the app's Alert inside a live container without dropping its role="alert" (#70, judge_design round 8, accessibility)
`quiz.md:442-444` makes the quiz notice "an Alert (default variant ...)" inserted into the new `role="status"
aria-live="polite"` container. The app's `Alert` renders `role="alert"` by default (`apps/web/components/ui/alert.tsx:36`).
The same file states the override for the result block (`quiz.md:229-232`) and for `FieldError` (`:519-521`), and the
app overrides it for F2.1 (`notifications.tsx:57-58`, "Not a live alert of its own"). For the notice it says nothing,
and no #36 test covers it: item 9 checks "no role="alert"" only in the quiz panel. Built as written, the notice puts an
assertive live region inside the polite container. That is the double-announcement case round 8 was asked to rule out,
it breaks R2's closed list of live containers, and it makes a polite notice interrupt the learner (WCAG 4.1.3).
Rule: Every time a flow puts an app component inside a live container, or uses it as a message, state its `role` there
and add a test for it. The app's Alert defaults to `role="alert"`, so each use has to say "role removed" or "role kept, because".

### 2026-11-04: "Focus stays where the learner put it" while the away-answer removes that very control (#70, judge_design round 8, usability)
Round 8 fixed one removed return target, the one behind "Продолжить работу" (`ia.md:176-183`). Two other focused
controls that the away-answer itself removes were left out. (1) In the Away table (`quiz.md:352`) the check bar is
away when the panel is not shown, and `:378` keeps focus "on a place reached since (the check bar ...)". P8 then
removes "К окружению" and "Переподключиться" (`:202`, as #69's B10). `:202` says "No check bar control holds focus
(it moved to the result block), so focus does not move", which is false when the learner is away. #69's B10 sends
focus to "Проверить" in this case. (2) The Проверки tab is away. A pass or close drops "Пройти квиз" from the open
quiz row (`:565-571`), and no rule says where focus goes if it was on "Пройти квиз". In both cases focus falls to
`body`. That contradicts `:379-380` ("never sends focus to `body`") and the `ia.md:181-183` sweep ("controls that
no state removes"). The Seams row for "Background changes and focus" (`:795`) also says "focus does not move".
Rule: When a rule says "focus stays", list every control that the same event removes or replaces, in every place
the rule keeps focus. Give each one a target (the check bar's controls go to "Проверить", as #69's B-table does), and add a #36 test.

### 2026-11-04: Round-8 insertions in ia.md left a quiz.md line citation stale, and a new sentence called an installed library absent (#70, judge_design round 8, consistency)
Round 8 added about ten lines to `ia.md` R2 (153-156, 176-183). The plan §8 line numbers were updated, but
`quiz.md:828` still cites "this branch's R3 ("Проверка", `ia.md:218`)"; that item is now at `ia.md:228`. The new
paragraph `quiz.md:329-331` says "`@radix-ui/react-dialog` is not installed in `apps/web` yet". It is installed:
the app takes Radix from the umbrella `radix-ui` 1.8.1 (`apps/web/package.json:24`, `ui/dropdown-menu.tsx:5`), which
pins `@radix-ui/react-dialog` 1.3.1 and `@radix-ui/react-alert-dialog` 1.2.1 next to the `react-dropdown-menu` 2.2.1
that `quiz.md:319` cites. Dialog 1.3.1 calls `hideOthers(content)` from `aria-hidden` 1.2.6, so the check the
paragraph puts off could have been done in this round. The page treats one package as installed and its sibling
in the same umbrella as missing.
Rule: After any edit that adds lines to a file, grep every `file:line` citation of that file in all deliverables
(`rg -n 'ia\.md:[0-9]'`) and re-check each one. Before writing that a dependency is "not installed", look in the
lockfile or in `node_modules/.pnpm`, including umbrella packages.

### 2026-11-04: "The one rule" names an idle stop as a trigger, and the next bullet sends the same case elsewhere (#70, judge_design round 9, usability)
Round 9's R2 "Focus after a background change" (`ia.md:176-193`) calls itself "the one rule; every flow points
here" and lists "an idle stop" among its triggers (`:178`). An idle stop removes the idle warning, so focus on its
"Продолжить работу" (region "Уведомления", none of items 1-4) falls to item 5: the R3 landing of the shown pane, which is
the breadcrumb "Курс" with two panes and the switch tab "Урок" in one-pane mode with "Урок" shown. The next bullet
(`ia.md:201-203`, F10.3) sends the same case to "Запустить снова", or to the switch tab "Окружение". Two targets for
one event, in the rule written to give exactly one. `quiz.md:603` repeats the trigger list.
Rule: When you write a general rule that says "the one rule", grep every existing focus sentence for each trigger
it lists (`rg -n 'focus moves|focus returns|focus goes' design/flows/`). Fold each one in as a place in the order,
or name it as an exception in the rule itself.

### 2026-11-04: Plan §8 line ranges renumbered by eye, two off by one against the diff (#70, judge_design round 9, consistency)
Round 9 grew `ia.md` R2 and FU11 and renumbered the plan §8 ranges again. Two are wrong against
`git diff -U0 39ef0b8 -- design/flows/ia.md`: the R2 live-containers edit is hunk `+161,6` (161-166; line 161
holds "from #36, on a"), the plan says "lines 162-167"; FU11 runs to line 570 (hunk `+541,30` ends at 570,
"`[role="alert"]` or `[role="status"]` descendant."), the plan says "lines 561-569". The orchestrator's brief
copied the second. §8 says "Line numbers are of this branch's files after the edit", so the merge reads them as exact.
Rule: After every edit round, regenerate each §8 range from `git diff -U0 <base> -- <file> | grep '^@@'` (the
`+start,count` of each hunk) instead of shifting the old numbers, and check the first and last line of each range
with `sed -n`.

### 2026-11-04: Unscoped fallback change in ia.md R2 not carried to the lesson acceptance it rewrites (#70, judge_design round 10, consistency)
This branch changed the "Продолжить работу" fallback in `ia.md:200-202` from "the first focusable element of
"Урок"" to "the R3 landing of the shown pane's region", for every release (no "from #36"). In one-pane mode with
"Окружение" shown the two differ: the switch tab "Урок" (R3 row "Урок, one-pane mode") against the switch tab
"Окружение" (R3 row "Окружение, one-pane mode"). The plan §8 (`plans/70-quiz-prototype-design.md:379-381`) records the change, but §9
(`:414-419`) tells the author that `acceptance.md:264` "keeps its statement for the release before #36", and N14
(`:491-496`) adds only the gone-target rule. `acceptance.md:264-266` says "else the first focusable element of
"Урок": ... the switch tab "Урок" in one-pane mode (R2)", so a faithful author phase keeps a sentence that
contradicts R2 now, not only after #36.
Rule: When a flow edit changes behaviour outside the issue's release gate, grep every acceptance line that
states the old behaviour (`rg -n '<old phrase>' design/pages/`) and give the plan an item that rewrites it
unscoped; never leave it under a "before #36 keeps its statement" list.

### 2026-11-10: Quiz flow left the Проверки empty text undefined once a quiz attempt exists (#70, judge_ux round 1, usability)
`checks.md:522-524` shows "Попыток пока нет. Нажмите "Проверить", когда будете готовы." "before any run", when
every check is "Не запускалась". `quiz.md` "Empty states" (`:661-662`) adds the quiz row's "Ответы не
отправлялись" but never says whether that text stays after a quiz send, when no run has happened yet but the
quiz row counts sent attempts. The prototype kept it next to "Неудачных попыток: 3 из 3" in F15.6, so the learner
reads "no attempts yet" under a closed quiz. Two senses of "попытка" (`ia.md:32-33`) then stand in one panel,
which `ia.md:40` rules out for "Вопрос".
Rule: When a flow adds a check kind, re-read every empty and "before any run" rule of `checks.md` against that
kind's states, and say in the flow whether each one still holds.

### 2026-11-16: Kept a visible load error silent for an away learner with the panel shown (#99, judge_design round 1, accessibility)
`quiz.md:413-418` keeps a quiz load "Повторить" that fails while the learner is away silent, and justifies it by
cost ("a load spends and changes nothing"). The away set includes places where the Квиз panel stays shown (two
panes with focus in "Окружение", on the split handle, in "Уведомления", in an open menu or modal dialog,
`quiz.md` away table). There the Skeletons are replaced by the visible text "Не удалось загрузить квиз" with no
focus move and an Alert with no role: a status message (result of an action, existence of an error) that is not
programmatically determinable, WCAG 4.1.3. Cost to the learner is not an exemption in 4.1.3.
Rule: When a flow keeps an outcome silent, split it by whether its text becomes visible without a focus move; if
it does, give it a live container (or the existing notice) or show in the flow why it is not a status message.

### 2026-11-16: Parked the most common silent quiz load error as "open for #36" after calling the same change a status message (#99, judge_design round 2, accessibility)
The round-1 rework split the away case by visibility and wrote (`quiz.md:422-424`) that a load error replacing the
Skeletons in view with no focus move is "a status message (the existence of an error)". The same visible change
with the learner not away (focus on the Квиз tab after activating it, on `body` after a Safari click on the tab,
on the panel h2 after "Пройти квиз") stays silent, and `quiz.md:986-991` calls it "open for #36", a dev issue
that implements only designed pages (ADR-0006). That is the common path of a failed first load, so the flow
announces the rare away case and leaves the usual one failing WCAG 4.1.3, against the round-1 rule just above.
Rule: Apply the visibility split to every learner position, not only the one the finding named; a status message
the flow itself identifies is designed in the same task, never deferred to a dev issue as an open question.

### 2026-11-16: Added a closed-set row in the flows but not to the author work list for the page copy of that set (#99, judge_design round 2, consistency)
The round-1 rework added quiz notice row 12 "Не удалось загрузить квиз." to `quiz.md` and `ia.md:79` ("rows
1-12") and listed lesson acceptance AC44, AC47-AC49 and the copy row `:988` for the author. It left out the P9
block of `design/pages/lesson/acceptance.md:725-766`, which restates the flow: `:730-731` "A load or retry
answered while away announces nothing", `:733` "never ... or for a load", the notice text table `:741-751`
("exact; no other text exists", rows 1-11 only), the "Drawn:" list, the Removal list (no "Повторить"
starting a load) and "Открыть квиз" focusing only the result block or the send error. The author follows the
list, so the page acceptance would ship a closed set that contradicts `ia.md:79`. Also `ia.md:207` still says
the notice container is "used only for a send" before naming its second use.
Rule: When a flow changes a closed set or a "never" rule, grep every page acceptance and the system README for
the set's members and the rule's wording (`rg -n 'for a load|announces nothing|no other text'`), and list each
hit in the author work items or say why it stays.

### 2026-11-16: Live container mounted with its tab panel and written a frame after a fast load (#99, judge_design round 3, accessibility)
The quiz load status container is "present and empty whenever the panel is rendered, from the moment a load
starts" and written "after `aria-busy` is removed, at least one rendered frame later" (`quiz.md:295-299`,
`ia.md:227-233`). Radix unmounts an inactive tab panel (`quiz.md:733`, `lesson-tabs.tsx` has no `forceMount`),
so on a first load from the Квиз tab the container enters the accessibility tree at the same moment the load
starts, and a local server that fails in a few milliseconds gets its text set tens of milliseconds later. That
satisfies "never inserted together with its text" only literally: React Aria's live announcer waits 100 ms after
creating its regions because "less than 100ms were not consistent when announcing with Safari"
(`react-aria/src/live-announcer/LiveAnnouncer.tsx:32-34`). The case round 2 failed on (first load, not away)
stays silent in Safari/VoiceOver whenever the failure is fast.
Rule: For a live container that mounts with its panel and can be written by that same mount's request, state a
minimum age before the first write (a named constant with its source), counted from when the container entered
the accessibility tree, not from the last frame.

### 2026-11-16: New panel element added to R2 but not to the panel's DOM-order list (#99, judge_design round 3, consistency)
Round 3 placed the quiz load status container "inside the Квиз tab panel right after its heading (outside the
Skeletons and the load error)" (`quiz.md:293-294`, `ia.md:225-226`), but `quiz.md` "Quiz panel, in DOM order"
(`:231-252`) still lists items 1-7 without it, and "Loading" (`:256-257`) still says that after the heading
"everything after it is replaced by Skeleton blocks", which the container contradicts. The F19 counterpart names
its container in its structure (`progress.md:333`). The same round left the lesson acceptance count "a sixth live
container" (`acceptance.md:1671`) out of the plan's work items, although the new container makes it wrong.
Rule: When an element joins a component, grep every structural list of that component ("in DOM order",
"everything after", composition paragraphs) and every count of its kind ("sixth", "four ... five"), and update
or list each one.

### 2026-11-16: Minimum age for a live container that mounts with its panel (#99, judge_design round 3, accessibility, architect fix)
Round 3 wrote the quiz load status container "one rendered frame after `aria-busy` is removed". Radix unmounts
an inactive tab panel (`lesson-tabs.tsx` has no `forceMount`), so a first load from the Квиз tab mounts the
container in the same moment the load starts, and a fast local failure writes it tens of milliseconds later,
which Safari with VoiceOver can miss. The fix is `QUIZ_LOAD_STATUS_MIN_AGE_MS` = 100 ms, counted from when the
container entered the accessibility tree, the write waiting for the latest of the frame, the text gap and the
age. Source: React Aria's live announcer waits 100 ms after creating its regions, "less than 100ms were not
consistent when announcing with Safari" (adobe/react-spectrum
`packages/react-aria/src/live-announcer/LiveAnnouncer.tsx:32-34`). The F19 history status container has the
same mount, recorded as `ia.md` FU15.
Rule: A live container that mounts together with its panel waits a minimum age (100 ms, the React Aria
source above) before its first write, counted from its entry into the accessibility tree; check every other
container that lives inside a tab panel for the same mount and either apply the rule or record a follow-up.

### 2026-11-16: A flow fix not carried into the acceptance copies, and "all N lists" counted the state label (#99, judge_design round 4, consistency)
Round 4 fixed `quiz.md` "Loading" (the heading and the quiz load status container stay, items 3-8 become
Skeletons), but the plan left lesson `acceptance.md:431` ("everything after it is six Skeleton blocks") and AC44
`:1484` ("the heading stays, the rest is Skeleton") as they are, so both now contradict the flow. The re-derived
prototype counts were right, but "the new name joins all 18" (text-error) and "which all take the new name" (23
quiz-load-error lists) include the state label templates `prototype.html:42` and `:147`; proto.js labels a state
from the first `[data-state-label][data-state~=name]`, so the new state would be listed with the old label. The
dashboard item excluded its label span correctly. Also: the container placed "right after `#quiz-heading`
(`:2079`)" lands before `#quiz-code-heading` (`:2080`), the shown heading in `#state-quiz-code`; `proto.css:853-854`
is a third copy of the quiz DOM order left without the container while the plan says no proto.css change; AC44's
"rows 10-12" (stale since base) is to be "renumbered" with no target (the load rows are 14-19).
Rule: When a flow sentence is reworded, grep every copy of the old claim (acceptance rows, ACs, README, proto.css
comments) and list each in the plan; when a plan says "all N lists take the name", say which lines are excluded
(state label templates or spans) and give every renumbered reference its new number.

### 2026-11-16: Four of six round-4 findings were stale citations or counts a grep would have caught (#99, judge_design round 4, consistency)
Round 4 failed on acceptance lines still saying "everything after the heading is Skeleton" against the new DOM
item 2, state counts that included the label templates (`prototype.html:42`, `:147`; proto.js:210 labels a
state from the first matching template), a container placed before `#quiz-code-heading`, a third copy of the
quiz panel DOM order in a proto.css comment, an AC row reference to the wrong rows, and `proto.css:294` for
`:295`. Each was a fact the plan stated without printing its source.
Rule: before handing over a plan, run a mechanical pass: print every cited line next to its citation (a script
over the plan), grep every copy of each list you change across design/ (prototype.html, proto.css, proto.js,
README.md, acceptance.md), and count state names from the files with a whole-token grep, saying which matches
are lists and which are templates or ids. Never count by hand.

### 2026-11-16: Copies of a composition searched by its heading phrase only (#99, judge_design round 5, consistency)
The round-4 fix grepped "DOM order" to find every copy of the quiz panel order, so the lesson acceptance
composition paragraph (`design/pages/lesson/acceptance.md:288-289`, "`.quiz` (`.quiz-intro` with the `h2` and
`.quiz-header`)") got no work item, although the plan puts the quiz load status container inside `.quiz-intro`
and the paragraph right above it (`:275`) lists the history status container in the F19 composition. After the
author phase that paragraph would say `.quiz-intro` holds two things when the page and README hold three.
Rule: find the copies of a list by the class or element names it contains (`rg 'quiz-intro'`), not only by the
title phrase of the source section, and give each hit a work item or a stated reason to leave it.

### 2026-11-16: Added a notice row without listing the acceptance block that defines the notice (#99, judge_design round 2, usability; moved from architect_mistakes.md, the DESIGN architect role is the UX researcher)
Round 1 rework added quiz notice row 12 and listed lesson acceptance AC44, AC47-AC49, the copy table and the state
rows as author work items, but not the Interactions block that is the acceptance notes' own definition of the
notice (`design/pages/lesson/acceptance.md:730-731` "A load or retry answered while away announces nothing",
`:732-733` "never ... for a load", the notice table `:740-752` "exact; no other text exists", the "Drawn" line
`:754`, the Removal list `:755-759` and the "Открыть квиз" target `:762-763`). AC47 checks the notice title
against that table, so an author who follows the list ships acceptance notes that forbid row 12 in one place and
require it in another.
Rule: When a design changes a rule, grep every page acceptance file for each sentence the old rule produced
(here `rg -n 'for a load|notice|Открыть квиз' design/pages/`) and list each hit as a work item or say why it stays.

### 2026-11-18: New dashboard outcomes added without their page-level retry focus target (#147, judge_design round 1, accessibility)
The #147 flows added three things a successful course-error "Повторить" can now load into (the no-counted-lesson
Empty, and from #35 the two finished Cards) and updated the R3 `F6` landings for them, but left the R2
page-level retry table (`ia.md` "dashboard course error", Loads: "the Card heading "Следующий урок"") and
`dashboard.md` "the Card opens with focus on its heading" as they were. The Empty title has no heading and the
prototype's finished Card h2 has no `tabindex="-1"`, so a faithful build has no taker for the retry flag and focus
falls to `body` when "Повторить" goes (the app already sends the no-ready-lesson Empty's retry to `main`).
Rule: When a design adds or splits a state that replaces a retried block, add its row or target to the R2
page-level retry table (heading with `tabindex="-1"`, or `main`) in the same change as its R3 landing.

### 2026-11-18: A "one module, one status" rule drawn on one page only, and a second word for the catalog in new copy (#147, judge_design round 1, usability)
D3 adds a dashboard `#state-module-uncounted` row reading "Доступен" and the AC "every page agrees: one module, one
status word", but the work list says "no prototype change" for the catalog, whose every state draws modules 01-05
"Готовится". So the drawn row's link lands on the same module reading "Готовится", and the new all-finished Card's
"Открыть курс" lands on a catalog with no "Не пройден" lesson of that sample. The new copy also names the target page
"каталог" ("Уроки можно открыть в каталоге", "... открыты в каталоге") next to the button "Открыть курс" and the
top-bar "Курс", with two phrasings for one idea. The page work list also missed three lines the new rules make old
(dashboard acceptance `:105`, lesson acceptance `:171`/`:176`) and prescribed "counted" for AC16 while F18.3 still
says every `ready` lesson.
Rule: For every new sample state that a cross-page rule is about, name the sample entity and the target state of each
link it holds and walk it to the other page; for every new string, check each noun against the vocabulary and the
labels of the controls beside it; a work item never asserts more than its flow step says.

### 2026-11-18: Re-keyed S3 and widened S12 in checks.md, left the old definitions in the files that state them (#147, judge_design round 1, consistency)
The design keyed S3 on the stored "Не пройден" and widened S12 to "a passed lesson for which a run would include no
check", and updated B2, B10, the container sentence and the R1 row. The definitions themselves were left: `checks.md:18`
and `ia.md:13-14` still define S12 as "counted checks all spend tokens", `ia.md:401` (R3 Проверка row) still reads "a
passed lesson with only token-spending checks, S12", and `quiz.md:213` still defines S3 as "every counted check passed
or closed, at least one closed" (so a passed lesson whose added quiz closes gets P8 and a disabled "Проверить", against
the new checks.md), while `quiz.md:215` says "summary 5 means the lesson is passed, so the quiz is passed", which is
false for state 4. FU17 registers only the P7 seam, and the design's "Left as is" says quiz.md is unaffected. The new
`dashboard.md:100` "the not-passed lessons cannot be reopened" also contradicts `dashboard.md:31-33` and `ia.md:181`
(a deploy moves "Не пройден" back to "В процессе"), and "uncounted" now names lessons while `ia.md:33` registers it as an
attempt compound and the new vocabulary row registers only "counted".
Rule: When a decision id or state changes meaning, grep the id and its old defining phrase across all of design/
(including out-of-scope files) and either update every definition and sibling row or register each remaining one,
by file:line, in the follow-up; grep every absolute a new sentence makes against the rules of the same file.

### 2026-11-18: A new #35 sample drawn without its #35 sections, half its links, and a step element it hides (#147, judge_design round 2, usability)
The round-2 work list adds dashboard `#state-all-finished` as a #35 state but never adds it to the F18.3/F18.4 section
lists (`prototype.html:183`, `:228`) or says what they show, although `dashboard.md` "From #35" and AC32 require both,
and the sample's "Не пройден" lesson 00/06 has a closed check that "Где трудно" must list. Its module 00 row still
links the catalog default (02 "В процессе", no "Не пройден"), against the "5 из 6" it shows; only the Card link was
walked. The F14.4 row gains `#state-passed-check-closed`, but its element is still the reason "Проверки завершены",
which that state does not show. And "a lesson with no counted check only "Не начат" or "В процессе"" is stated as an
absolute while `nextStoredStatus` keeps `completed` when a later deploy removes the lesson's counted checks, the very
case D13 reasons about.
Rule: For every new sample state, list each section its release draws and each link it holds (not only the new one)
and walk each to its target; for every state added to a step row, check the row's element is shown in that state;
check every new status absolute against the writer's stickiness rule.

### 2026-11-18: Flow edits shifted ia.md under 30 page citations, and the new rules were broken by their own diff (#147, judge_design round 2, consistency)
The round-2 `ia.md` edits add 7 lines above R2 and 24 above FU14, so every `ia.md:<line>` citation in
`design/pages/` now points 7 or 24 lines off (dashboard acceptance `:158`, `:161`, `:171`, `:174`, `:338`, `:341`,
`:348`, `:351`, `:409`, `:412`; catalog `:102`, `:105`, `:179`, `:182`; lesson `:514`-`:1781`, 16 sites), and the
work list fixes none of them, though the lesson page may only take listed edits. The rewritten R1 paragraph
(`ia.md:180-184`) now limits "never acts later" to "while the checks and the shipped kinds stay as they are", but the
new `checks.md:584-586` still quotes it unlimited to argue against a check bar for an uncounted lesson. The new
vocabulary row says "uncounted" alone stands only next to "check" or "lesson", and `catalog.md:33` ("the uncounted
ones", "being uncounted") and `dashboard.md:42` break it. "visible lesson" became the flows' term (17 lines) with no
vocabulary row, next to the older "`ready` lesson" for the same set (`progress.md:72` and `:79` in one step). F14.4
(`checks.md:642`) glosses S3 with the phrase `checks.md:204` calls the wrong key.
Rule: After editing a flow file, `rg -n '<file>\.md:[0-9]'` across design/ and re-point every citation the edit
shifted (or cite by section name); after rewording a rule, grep every quote of it; after registering a word rule or
a new term, grep the word in the same diff and make the diff obey it.

### 2026-11-18: Round-3 class sweep ran the link and new-state searches on two of the three pages (#147, judge_design round 3, usability)
The §8.1 rows for "a sample link that lands in a state contradicting it" and "a new state whose sections are not
specified" searched only the dashboard and catalog prototypes, and §8.2 ("every link of every new or changed state")
lists no lesson state. The lesson page gets a new state too, `#state-passed-check-closed`, and its new enabled
"Проверить" is told to go to `check-running`, which draws lesson L's single row "Идёт" and no closed row, while
`checks.md` F13.3 and lesson acceptance :538-540 say a closed check keeps its word during a run (the page already
draws `mixed` -> `mixed-running` for exactly this). The state's second, closed row is also left unnamed: no check,
no panel text, no open or collapsed choice, and the new acceptance state row has no content.
Rule: Run every class search over every page the work list touches (dashboard, catalog and lesson), list every new
state of every page in the link table, and give each new sample row its title, status, panel text and open state.

### 2026-11-18: New decision ids cited bare in files whose notation gives Dn to another issue (#147, judge_design round 3, consistency)
The #147 flow edits cite #101's (and #147's) decisions as bare "D5" and "D6": `ia.md:71`, `:168`, `:483` "D5",
`ia.md:492`, `:519` "D6", `checks.md:205`, `:254`, `:264`, `:493`, `:649`, `:656` "D5", `checks.md:583`,
`catalog.md:34`, `dashboard.md:32`, `progress.md:61` "D6", `progress.md:90` "D5". `ia.md:3-5` says Dn in these
docs are the #50 design notes' decisions, and `ia.md` already uses them: "editor (D5)" (`:87`, `:105`, `:146`), the
"When" column's "D1-D5 in the #50 design notes" (`:67`, the same table as the new `:71`), and "the Agent tab (D6)"
at `:508`, in the same R6 paragraph as the new `:519` "(D6, ...)". `catalog.md:31` keeps #50's "D1" in the step
that now also holds #101's "D6". The same decision is also attributed two ways: "#147 D5" (`quiz.md:213`) and "D5,
#147" (`ia.md:77`) against "#101 decision D6" (`dashboard.md:25`) and the issue's own "D5" of #101. One id, two
meanings: the C5 class (one state glossed two ways) applied to ids.
Rule: Before citing a decision id in a flow file, grep the id across design/flows and read the file's notation
paragraph; when the id already means something else, cite it with its issue every time ("#101 D5"), the same way in
every file.
The C6 sweep also left one range short of its element: plan §5.1 "`:146-155` module 00 (round 3): the existing `li`"
in the dashboard prototype, whose `li` runs 146-158 (`:156` `</span>`, `:157` `</a>`, `:158` `</li>`), by the plan's
own test for `:244-246`.

### 2026-12-01: Class sweeps ran on the flows, while the page work items carry the same defects (#147, judge_design round 4, usability)
Round 3's id class ("a decision id cited without its issue") was swept in `design/flows` only. The §5 work items, which
the product designer copies into the pages, still prescribe bare #147 ids: "(..., D1)" in the dashboard sample data,
AC98 "(#220, D2)", AC99 "(#220, D3)", the lesson `#state-passed-check-closed` row "(D5, from #36 ...)" and AC91 "the D4
line". The pages already use bare Dn for #50's decisions (lesson acceptance :274 and :1277 "D3" is the mentor), so a
page "D3" or "D5" would mean two things. The "old rule" sweep likewise grepped the flows and the page copy but not
the prototype state labels and the state-name column: dashboard prototype :574 "all ready lessons passed", :576 "all
ready lessons finished" and acceptance :163 "all ready lessons passed" still state the `ready` rule for states that
#147 redefines over counted lessons (34 of 34 with three visible lessons not passed), and no work item changes them.
The new lesson sample also mixes limit modes: `passed-check-closed` row 2 is "Неудачных попыток: 10 из 10" (limit known,
as `mixed` row b), while row 1, `model-routing` (`attempts.limit: 10`, drawn "из 10" in every limit-known state), reads
"Неудачных попыток: 3", and the running state copies it.
Rule: Run every class search over the §5 work-item text and over every page line it does not touch (labels, state
names, AC ids), not only over the flows; and build each new sample row from one release's data for every row.

### 2026-12-01: The counted-lesson word rule lists "none counted" as banned, and the same diff writes it (#147, judge_design round 4, consistency)
The vocabulary row `ia.md:51` ("counted and uncounted check, counted and uncounted lesson") says "counted" is never a
noun of its own and gives "none counted" as a banned example. The same diff writes `dashboard.md:85` "Visible lessons,
none counted (state 1 of #147 ...)" and `ia.md:1203-1204` (FU27) "visible lessons, none counted", plus "M counted"
(`progress.md:63-64`) and "N counted" (`progress.md:122`). The plan's §5.1 then hands the phrase to the pages (`:116`
"whose course has visible lessons and none counted", D2's title). State 1 is also worded four ways in new text
("none counted", "none is counted", "none of which is counted", "no counted lesson"). This is the round-2 class (a word
rule broken by its own diff) again, after the rule was re-registered. The §5 work items also still prescribe bare #147
ids into pages whose bare Dn are #50's (usability entry above).
Rule: After writing or changing a vocabulary row, grep each of its banned examples verbatim (`rg -n 'none counted|N
counted|M counted'`) across design/flows and the plan's §5 text, and word one state the same way in every new sentence.

### 2026-12-04: The merge pass re-checked ia.md's text but not the line citations main's ia.md edits moved (#147, judge_design merge pass after #299, consistency)
Main's #299 added 16 lines to `ia.md` above #147's citation targets. The R2 focus rule moved from `ia.md:330` to
`:338`, the retry focus guard from `:369` to `:379`, FU14 from `:1115` to `:1131`. #147's own citations were written
against the pre-merge file: `ia.md:330-387` (11 places), `ia.md:369-387` (12) and `ia.md:1115-1134` (1) in
`design/pages/{dashboard,catalog,lesson}/acceptance.md`, and the same ranges in the plan's §5.1-§5.3 (`:196-198`,
`:241`, `:289-292`). They now land on F2.1 alert text and on Q-item notes. §9 resolved the ia.md hunk, renumbered the
AC ids and re-read main's new text, but scheduled no re-pointing, and §5 still says every range was opened after the
merge. The first merge pass of the same task did re-point main's stale citations, so the class was known.
Rule: After any merge that changes a flow file, rerun `rg -n '(ia|quiz|checks|lesson-environment)\.md:[0-9]+' design plans/<issue>-*.md`
and open each hit in the merged file; re-point every one whose text moved, or list it as a work item in the merge section.

### 2026-11-18: Put quiz explanation code blocks in scope but left their composition to a dev issue with no record (#136, judge_design round 1, usability)
The #136 flows say a fenced block in a quiz explanation follows "Scrollable code" with the name "Блок кода",
and that "whether it has "Копировать" is #36's to decide" (`design/flows/quiz.md:608-611`). #36 is an open dev
issue (feat(web)); its list "Requirements for #36" (`quiz.md:791-`) does not mention it, and `ia.md` "Open
follow-ups" has no entry for it. The header decides the Tab order (one stop or two) and the ring corners, so the
`ia.md` R4 bullet names Теория, Задание and the prompt block but not the explanation block. A design question
handed to a dev issue that never lists it is a dead end: the dev of #36 builds whatever falls out.
Rule: A design question you take into scope but do not decide becomes either a numbered item in the target
issue's requirements list or an `ia.md` follow-up; never a prose "is #N's to decide" alone.

### 2026-11-18: Moved a rule "to one place" but left full copies, kept a done follow-up, and kept "unchanged" reasons the new scope falsified (#136, judge_design round 1, consistency)
D1 moves the code-block scroll rule to README "Scrollable code", yet `design/flows/quiz.md:602-609` says the rule
was moved "from this bullet" and still restates the overflow condition, the three attributes and keep-until-blur,
and `design/flows/lesson-environment.md` "Code blocks that scroll" states them a third time; three statements of one
rule are the drift D1 exists to prevent. FU10 stays in `ia.md` "Open follow-ups" as "Resolved by #136", although
the section says "Remove an item when its issue is filed and linked here, or when it is done" and #123 removed FU5
that way. And the design puts quiz explanation blocks in scope while listing `quiz.md:783` and lesson
`acceptance.md:1226-1227` ("only a prompt's code block scrolls") as unchanged "prompt block rule kept".
Rule: After moving a rule, leave only the pointer plus what is local (name, scope, reasons) in each old place; remove
a follow-up the task completes; and re-check every "no item" reason against the final scope, not the starting one.

### 2026-11-18: Removed a navigation link without re-checking WCAG 2.4.5 Multiple Ways per page (#218, judge_design round 1, accessibility)
A218-3 removes the top-bar "Курс", which was a way to the catalog on every page, and the design never states
2.4.5 for the #220 pages. A course with no `ready` lesson (Q6, F20 empty states) then has exactly one link to its
catalog on the whole site, its dashboard block heading: no module rows, no lesson breadcrumb, no all-passed Card,
and not-found way (4) is a typed URL. `ia.md:750-754` and A218-3's "the cost is one link" count steps from the
dashboard, not independent ways.
Rule: When a design removes or replaces a navigation link, list every page the link reached and name two
independent ways (nav, list, breadcrumb or related links, search, site map) to each page in each state, or record
why a page is exempt.

### 2026-11-18: Amended a flow sentence but left the old reference beside it, and named one focus target two ways (#218, judge_design round 1, consistency)
`progress.md:94-99` adds "from #220 a retry that loads focuses the Card heading (row "dashboard progress error")"
and keeps, in the same bullet and unqualified, "The retry and its focus are unchanged (row "dashboard progress
section" ... in the section)", a row `ia.md:326` now scopes "until #220". The "Card heading" focus target is
"Следующий урок" alone in A218-10 (`courses.md:346`) and `ia.md:369`, but "Следующий урок" or "Все доступные
уроки пройдены" in the retry rows `ia.md:325` and `:327`, although A218-10's own case (the Card course broke
meanwhile, the rest all finished) leaves an all-passed Card. A new term, "Card course", was introduced as
"`ia.md` vocabulary" in `courses.md:19-22` with no vocabulary row in `ia.md`.
Rule: After a "from #N" insertion, read the rest of its bullet and qualify every old sentence ("until #N"); when
a target or term is defined in two places, grep its name across `design/flows/` and make every statement name
the same set; a term a flow cites as `ia.md` vocabulary gets its row in the vocabulary table.

### 2026-11-18: Treated "finished" as "passed" in new copy rules, and left a removed course block without a focus target (#218, judge_design round 1, usability)
`courses.md:95-98` says a course whose `ready` lessons are all finished shows "Пройдено уроков: M из M", and A218-2
and the "Dashboard by course count" row "every `ready` lesson finished" give it the all-passed Card "Все доступные
уроки пройдены". A finished lesson may be "Не пройден" (F14, `ia.md` lesson status set), and the course line counts
passed lessons (dashboard AC4), so both texts misinform for a course with a closed check. Separately, A218-10 and
F21 name focus targets for a re-read that changes a block ("that block's heading") but none for a re-read that
removes a whole block, the retried one included, although the design itself says the learner's own edits of
`course/` change courses between reads, and Q5 suggests renaming directories with a prefix, which under Q1 removes
the old id. R2 says focus never falls to `body`.
Rule: When a rule maps a state to copy, check each word of the copy against every member of the state ("finished" =
passed or closed); when a re-read can change a set of blocks, name the focus target for a block that disappears,
not only for one that changes.

### 2026-11-18: New focus rule not walked through its own author sample, and an "only through" left false by it (#218, judge_design round 2, usability)
The round-1 rework wrote the dashboard focus fallback (A218-10: a removed block's focus goes to the next block's
heading, else the previous block's, and only then the Card heading). The author work list sample
`courses-block-renamed` (`plans/218-design.md:79-80`) still says "or on the Card heading when it was the last block",
which the rule sends to the preceding block's heading; the product designer would draw the wrong target. The same
rework made every dashboard retry re-read the whole page, yet `progress.md:140-143` still says F18.3-F18.5 "change only
through the progress section's "Повторить", which moves focus to what it shows" and points only to the until-#220 row.
Rule: After writing an ordered rule, walk every author sample that names it (last block, first block, renamed) through
the rule step by step; after widening what a control re-reads, grep "only", "never" and "changes" in every flow that
describes the re-read parts and scope each sentence.

### 2026-11-18: A focus chain summarised with a branch the states table makes unreachable (#218, judge_design round 2, consistency)
The removed-block chain ends "else the Card heading" in three places (`courses.md:186` F21 error states,
`ia.md:332` R2 row "dashboard course block error", A218-10 (3) "after (2) finds no block"). No block left means the
root holds no course, which is the root error by Q3 and "Dashboard by course count" row 1, so no Card exists; the
reachable end is A218-10 (5), the root error h2, which the two summaries leave out.
Rule: When a fallback list is summarised elsewhere, check each step against the states table and end the summary on
the step that can actually occur, not on the one that reads naturally.

### 2026-11-19: A removed F18 row walked only for "its section is gone", and the rule's summary skipped its own step (1) (#218, judge_design round 3, usability)
`progress.md:148-150` says a dashboard re-read removes a focused F18.3 or F18.4 row only when "no Card is left, so the
sections are not rendered". A course block retry that loads adds that course's attempts and weak checks, so the five
newest rows reshuffle and the focused row can drop out while the Card and both sections stay; a course that broke
meanwhile drops its rows the same way. A218-10 step (4) then sends focus from the bottom of the page to the first
course block's heading, against the rule's own reason ("the nearest one keeps the learner's place"). The same rule
ends "So a chain that starts at a block ends at step (2) or (5)", which skips step (1), a block that remains.
Rule: For every place a fallback names, walk each way the re-read can remove the focused element (the container gone,
and the item gone from a container that stays), and check every summary sentence against every step, the first included.

### 2026-11-19: A rewritten work-list sample names the heading link as the focus target, not the h2 (#218, judge_design round 3, consistency)
The round-2 rework rewrote `courses-block-renamed` (`plans/218-design.md:81-83`) to "focus moves to its heading link
"Пробный курс"". A218-10 step (2), `ia.md:332` and F21.3 all name the block heading, the h2 with `tabindex="-1"`, and
the link is only its content. The neighbour sample `courses-block-removed` correctly says "the last block's heading".
A product designer who draws the sample focuses the `a`, so a screen reader says "link" where the rule says it reads a
heading, and the prototype differs from the R2 row.
Rule: In every sample that walks a focus rule, name the target element exactly as the rule does (h2 `tabindex="-1"`,
not the link inside it), and diff each sample's target against the R2 row before closing the rework.

### 2026-11-20: The single A218-10 definition leans on a render rule that the progress error breaks (#218, judge_design round 4, consistency)
Round 3 rework made `ia.md` R2 A218-10 the one definition, but step (5) (`ia.md:406-408`) justifies itself with
"which happens only with no Card, because the sections render exactly when the Card does", copied from
`courses.md:45` and `progress.md:115`. `progress.md:95-97`, `courses.md:108-112` and "Dashboard structure" item 3 say
that from #220 the progress error shows with a Card and none of F18.3-F18.5 renders then, so a block retry whose
re-read finds the database down removes a focused F18.3/F18.4 section while the Card stays. Defining a rule once does
not help when the definition cites a premise that two other places contradict. In the same rework the guard's
"on `body`" (`ia.md:362`) is not said to be judged before or after the re-read renders, and the two readings give the
`attempts-row-reshuffled` sample two different targets (the block heading or the "Последние попытки" h2). Also
`courses.md:108-109` and `dashboard.md:48` say the no-progress Card takes "the first readable course in list order",
while A218-2 (`courses.md:324-325`) says "the first readable course with one" (`ready` lesson).
Rule: Before closing a single-definition rework, check every premise the definition cites ("only", "exactly when",
"always") against each state that can change it (progress error, root error, empty course), and say when each
condition of an interacting rule (the guard's "on body") is evaluated.

### 2026-11-20: Progress lost at a block retry explained only to a learner who had tabbed away (#218, judge_design round 5, usability)
Round 5 added sample `attempts-progress-lost` and A218-10 step (5): a learner who tabbed on to a "Где трудно" row
before the re-read finds the database down is sent to the h2 "Прогресс недоступен". The main F21 path was not walked
on the same data: focus stays on block 2's "Повторить", course 2 loads, focus goes to the block heading (R2 row
"dashboard course block error", `ia.md:333`), and the block shows the heading only (A218-11, `ia.md:763`). The
progress error appears above, not live, and nothing reads it; the next Tab leaves `main`, because F18.3-F18.5 are
gone. A218-10 calls these changes silent "because between two reads only the learner's own edits of `course/` and
their own activity change them" (`ia.md:396-397`), which a database outage falsifies. `courses.md` F21 error
states do not list the case either.
Rule: When a sample walks a new focus target on one data set, walk the same data with focus where the flow's own
steps leave it (the retried control), and check every "because" of a silent change against each cause that can
produce that change (database, root, the learner's edits).

### 2026-11-20: Two #218 statements of what a block shows during the progress error, and a trigger restated in other words (#218, judge_design round 5, consistency)
A218-11 (`ia.md:763`) says "Every readable block then shows only its heading", and the round-5 plan (`plans/218-design.md:420`)
uses "readable block" for empty-form blocks too. "Dashboard structure" item 4 (`ia.md:835-837`) drops only the "readable,
with a `ready` lesson" form to its heading and keeps the empty form's "В курсе пока нет готовых уроков" in every state. So a
database outage with one course ready and one without a `ready` lesson renders block 2 two ways. Separately, `courses.md:58`
opens the F20 error bullet with "Progress cannot be read (database down), a course can:" and then names the Card and the
progress error, but a readable course with no `ready` lesson gives neither (A218-2, A218-11, "Dashboard by course count"
rows 3 and 6). Both are the same rule stated twice in different words, the class round 5 set out to remove.
Rule: After a single-definition rework, grep each rule's subject nouns ("readable block", "a course can", "heading only")
in every file and in the other ia.md rules, and check that a scope word means the same set (readable course vs readable
form) wherever it appears; a pointer's lead-in names the state only by the rule's own link, never by a shorter condition.

### 2026-11-20: A new focus override took the retry's "Fails again" move and left the learner's own result unsaid (#218, judge_design round 6, usability)
Round 6 A218-10 (a) (`ia.md:421-429`) sends every focus move of a re-read that newly shows the progress error to its h2
"Прогресс недоступен", the row's "Fails again" target included. (b) (`ia.md:430-442`) says only newly shown errors, and the
retried block's error was shown before, so nothing says it. A block retry that fails again while the database newly goes
down (announce table B4) therefore reads exactly what a retry that loads reads (B3): "Прогресс недоступен", and the learner
cannot tell whether their course loaded. The reason for (a) (`ia.md:425-426`, "the retried course's own outcome is one
block that shows its heading only meanwhile") holds only for "Loads". R2 itself says a "Fails again" move exists so a
repeated failure is read (`ia.md:349-355`); the override removed that for this case.
Rule: When a new rule overrides a focus target, list every outcome column it replaces and, for each, say how the outcome
that target used to announce is still announced; check the rule's "because" against each column, not only the first.

### 2026-11-20: A218-10 (a)'s reason restates what a block shows during the progress error (#218, judge_design round 6, consistency)
Round 6 made "Dashboard structure" item 4 (`ia.md:876-893`) the one definition of block forms: only the readable form
drops to its heading while progress cannot be read; the empty form keeps "В курсе пока нет готовых уроков" and the error
form keeps its Alert. A218-10 (a) (`ia.md:424-426`) links item 4 and then, in the same sentence, says "the retried course's
own outcome is one block that shows its heading only meanwhile", which is wrong when the retried course loads into the
empty form or fails again (error form). The round-6 rule table lists `ia.md:424` as a pointer that "adds only local data",
so the pointer walk missed the clause after the link. Separately `courses.md:284` says "The error block's heading" where
item 4 names the form "error form" wherever a block's form is meant.
Rule: Read each pointer to the forms to the end of its sentence: a link followed by a description of what a block shows
is a second definition; name the form ("a block in its error form") or the outcome, never what it renders.

### 2026-11-20: The narrowing to normal states left a broken course's block and retry described in "Questions for #219" and a decision reason (#218, judge_design round 7, consistency)
Round 7 moved every error state with several courses to #222 and replaced each statement with a "see #222" line;
"Dashboard structure" item 4 (`ia.md:752`) says a broken course's block is #222's. `courses.md:135-136` (Q4) still says
what such a block shows: "each block shows the course error under its directory name", the block error form #222 owns.
`courses.md:119` ("a broken course keeps its id and its block") and `courses.md:154-155` (Q9, "what a block heading ...
need when the rest of the tree fails") state the same #222 condition, that a broken course has a block with a heading.
`courses.md:236-238` (A218-14 reason) rests on the broken catalog's "Повторить" and "its own retry", which `catalog.md:45`
moves to #222 ("which ids, the retry"). The orchestrator's grep patterns were the removed rules' own wording, so prose
in Q-text and reasons that paraphrases them was never hit.
Rule: After moving a state out of scope, grep its subject nouns ("broken", "block", "course error", "retry",
"Повторить", "rest of the tree") in Questions, Requirements and Decisions reasons too, and turn every sentence that says
what the moved state shows or does into a "see #<issue>" line.

### 2026-11-20: A new catalog keyboard sentence states the F6 landing in every course error, which R3 scopes to #222 (#218, judge_design round 8, consistency)
#218 added to `catalog.md:72-73` (F5 keyboard path): "`F6` to `main` lands on the first module link, or on "Повторить"
in the course error." It carries no "until #220" and no "see #222", so it also states the landing in the catalog course
error with several courses. `ia.md:441` (R3) scopes the same clause "(with several courses, from #220: see #222)", and
`catalog.md:45` moves that error's retry to #222. The round-8 table (row "catalog.md:72") kept it as a restatement of
main's R3, but main's R3 had no several-courses case to scope, and the line restates an R3 rule in a second file.
Rule: A sentence #218 adds about an error state carries the same scope marker ("until #220" / "with several courses,
from #220: see #222") as its rule in `ia.md`, or is a pointer to that rule only; check a "kept: restates main" verdict
against the current `ia.md` text, not main's.

### 2026-11-20: F22 keyboard path restated the "Урок" landing without R3's one-pane condition (#218, judge_design round 9, accessibility)
`courses.md:109` says "`F6` to "Урок" lands on the course crumb (`ia.md` R3 table); the module crumb is the next Tab",
and the next sentence (:110-111) is about 320 px and 200 % zoom. R3 row `ia.md:415` gives the crumb only in two panes or
full width with no "Окружение"; row :417 lands on the switch tab "Урок" in one-pane mode (below 1024 px with an
environment), where the crumb is the next Tab after the switch. So the sentence is false in the very widths it then
discusses. The round-9 table justified it by quoting only the "course was read" half of row :415.
Rule: A flow that names an `F6` landing either points to the R3 row ("`F6` to "Урок": `ia.md` R3 table") or copies
every condition of that row (width, pane, course state); check each restated landing against every R3 row of its region.

### 2026-11-20: Round-10 sweep closed the class outside ia.md but left #218 restatements of R3/R4 landings inside it (#218, judge_design round 10, consistency)
Round 10 made every flow sentence a pointer, and its "Agreement inside ia.md" check walked the catalog, not-found,
dashboard and "Урок" landings only. Two #218-written sentences in `ia.md` still restate a landing defined elsewhere in
the same file: R6 "Course scope (#218)" ends with "The `F6` landing on "Верхняя панель" stays "Академия"" (`ia.md:600`),
a third statement after the R3 row (:410) and R6's "`F6` lands on "Академия" ... in every release" (:557), which the
"from #220" row of "Top bar by release" (:552, "as from #30") already covers; and Dashboard structure "Tab order and
`F6`" opens with "the skip link moves focus to `main` (R4)" (:772), a second statement of R4's skip-link move
(:462-464), while the until-#220 R3 bullet and `dashboard.md` point to R4 for it.
Rule: When a round closes a "stated once" class, grep every landing verb (`lands`, `moves focus`, `next Tab`, `stays`)
in the lines the task added to `ia.md` as well, and turn each one that is not the defining place into a pointer.

### 2026-11-20: Round-11 rewording kept a counted summary that is narrower than the rules it names (#218, judge_design round 11, consistency)
`ia.md:726-728` (Dashboard by course count) says "With exactly one course the page is the #30 page with three
changes: the top bar, the course name in the Card, and the progress part inside one course block". Round 11 turned
each item into a pointer but kept the count. With one course from #220 the page also changes in two places the other
rules define: the end Card can read "Все доступные уроки завершены" (vocabulary row "end Card", from #220 at every
count, `courses.md` A218-2), and with no `ready` lesson there is no Card at all, only a block in the empty form with a
heading link (the same table's row 3, Dashboard structure item 4), where #30 showed "В курсе пока нет готовых уроков"
in the Card's place and `F6` to `main` landed on `main` itself (R3 until-#220 bullet). A counted list of what other
rules define is a narrower restatement, and it is wrong as soon as one rule adds a change.
Rule: A summary that counts or lists what other rules change ("N changes", "only X and Y") is a restatement: drop
the count and name the rules, or check it against every rule and every row of its own table before keeping it.

### 2026-11-20: Round-12 sweep kept an "every" definition its own table contradicts, and two ways/steps lists narrower than the rules (#218, judge_design round 12, consistency)
`ia.md:585-586` (R6 "Course scope") opens "Every course control is built from one course, the course in view", and
the table four lines below says the "Другие курсы" links (`ia.md:596`) are built from "each other course of the
root", which is not the catalog's course in view. The round-12 table kept it as "R6 Course scope definition". The
same sweep kept `ia.md:908-912` (Multiple ways, catalog): with two or more courses it lists the end Card's "Открыть
курс" among the ways, with one course it does not, although the end Card exists at one course (Dashboard by course
count row 2, A218-2). And `ia.md:891-892` reaches lessons "in two through the catalog, or in one for a block's next
lesson (A218-4)", while A218-5 removes the block link of the Card course, whose next lesson is one step away only by
the Card (A218-2), and from #35 the F18.3/F18.4 rows (A218-13) reach lessons in one step too.
Rule: Before keeping an "every"/"each" sentence or a list of ways or cases as "a definition", read it against every
row of the table or list it introduces and against each rule that adds or removes an element of that set (here
A218-2, A218-5, A218-13, A218-14), and make the per-count variants of one list name the same elements.

### 2026-11-21: Q1's "Depends on it" list built from citations, missing Q5, which restates Q1 without citing it (#218, judge_design round 13, usability)
The round-13 rewording of `courses.md:133-135` (Q1) lists what depends on the course id rule as "the places that cite
Q1". Q5 (`courses.md:144-145`) orders the course list by "the course id (the directory name, ...)", which is Q1's
assumption restated in its own words with no "Q1" in it, so a grep for citations missed it. If #219 keeps a
`course.yaml` `id` with no tie to the directory, Q5's assumption contradicts itself (id order and directory order
diverge), and with it the list order of the blocks and of "Другие курсы" (vocabulary row "list order"); Q1's list, the
one place a #219 decision is checked against, does not name it.
Rule: A "depends on it" list is built from what uses the assumption's content, not from what cites its id: grep the
assumption's nouns ("directory name", "course id") as well, and make every user cite the assumption by id, so the
citation list and the dependency list are the same set.

### 2026-11-21: The round-13 sweep left the #218 lines of the other flow files and the "Открыть курс" (environment rejected) row unchecked (#218, judge_design round 13, consistency)
The sweep covered ia.md and courses.md only. `lesson-environment.md:220-221` (#218 text) restates the R6 "Course scope"
lesson row ("the catalog of the lesson's own course, the URL's") instead of pointing to it, as `dashboard.md:64` does for
the end Card. The same row is missing from lists that claim the ways to or changes of it: `catalog.md:16-21` F5 Entry
(every lesson-page way except that "Открыть курс"), `courses.md:259-260` "No change to ... the environment ... flows
beyond the top bar and the breadcrumb's first crumb" (#218 set that button's target), and its own "When it is not
rendered" cell `ia.md:600` points to "the R3 table", whose only row is the two-pane `F6` landing (`ia.md:425`), not the
F8 state. Same class elsewhere: `ia.md:888` not-found Flows "F22 (way (4))" while `courses.md:109` sends every lesson-URL
way (3 and 4) there, and `ia.md:694-695` A218-12 names "Главная" as "the way on" after round 13 added "Академия" to F22
Exit for that very reason.
Rule: Run the every/only/list sweep over every #218 line of every changed flow file, and for each R6 "Course scope" row
grep the control's label in all flow files: each mention points to the row, and each list of ways, entries, exits or
changes names it.

### 2026-11-21: Round-14 sweep fixed a row-1 restatement in courses.md but kept its twin in dashboard.md (#218, judge_design round 14, consistency)
`dashboard.md:43-44` ("From #220: the course root that cannot be read, or holds no course: the root error, [Dashboard by
course count] row 1") restates row 1's condition cell (`ia.md:724`), which rests on Q3, an assumption #219 may overturn.
The same round fixed the identical wording in `courses.md:58` as a restatement ("The root error: row 1 (Q3)") while the
dashboard table kept it as "exact: the row is named by its own first cell". One fact, two verdicts in one sweep. The twin
of another fix of that round stands too: `ia.md:914` "Sign-in with no `next` also lands on it (F1.4)", the phrase
`courses.md:38` replaced as narrower than F1.4.
Rule: When a sweep fixes a sentence, grep its wording (and its key phrase) in every changed file and give each hit the
same verdict; a row is named by its number or id, never by quoting its condition cell.

### 2026-11-21: Round-15 condition sweep left a paraphrase of not-found way (3) in courses.md Q9 (#218, judge_design round 15, consistency)
`courses.md:162-163` ("a lesson page reads only the URL's course (a course id the root does not hold is not-found way
(3), `ia.md` page inventory)") paraphrases the from-#220 condition of way (3) (`ia.md:888`, "a lesson URL whose course id
names no course of the root") before naming it, the round-14 pattern. The round-15 sweep grepped only the wording of the
round-14 finding ("cannot be read|holds no course|no `next`") and rechecked only the rows marked "exact" in round 14;
Q9 was marked "fixed" in round 14 for another reason, so nobody read it for a restated condition.
Rule: A restated-condition sweep greps the condition words of every rule the files point to (each not-found way, each
dashboard row, each A218 condition) and reads every hit, whatever verdict the row had before.

### 2026-11-21: courses.md gives every #218 decision a second title, several carrying the rule's condition (#218, judge_design round 16, consistency)
`courses.md:198-199` says the list "gives the decisions' titles", but none of the eleven bold titles equals the title the
decision has in `ia.md` (A218-12: "The not-found action." at `ia.md:689` vs "Not-found offers "Открыть курс" only in way
(4)." at `courses.md:239`; A218-13: "Cross-course rows." at `ia.md:693` vs "...rows name the course only with two or more
course blocks." at `courses.md:244-245`; A218-8 adds "no "Главная" crumb", A218-1 "no `/courses` page"). So one id has two
names, and the courses.md one restates the condition `ia.md` defines next to the id, the pattern ia.md:649-650 forbids.
The round-16 sweep checked parentheses and "is <rule>" clauses only and marked the titles "own title".
Rule: A decision has one title, written once in its defining place and copied verbatim wherever the id is listed; a
title never holds the rule's condition (counts, "only in", "no X") unless the defining place's title holds it too.

### 2026-11-21: A218-14 reason still restates the vocabulary row "other-courses list" (#218, judge_design round 17, consistency)
The round-17 rework of the `courses.md` A218-14 reason dropped "never shown with one course" but kept "It is a section of
the catalog, not a course list page (`ia.md` vocabulary row "other-courses list"), so [A218-1] holds" (`courses.md:248-249`).
The words before the pointer are the row's meaning cell ("the catalog section of [A218-14], not the course list",
`ia.md:37`), and `ia.md` A218-1 (`:660-661`) already places "Другие курсы" outside the course list by that same row. The
round-17 table even says the sentence "cites the row that defines it": a definition quoted before its pointer.
Rule: When a reason points to a vocabulary row or rule, delete the words before the pointer that say what the row says;
if the reason is only "the row says so", the pointer alone (or nothing, when the defining place already cites it) stays.

### 2026-11-21: A moved reason duplicates FU21's revisit trigger, and "every row" is glossed by a narrower list (#218, judge_design round 18, consistency)
The round-18 move put "Revisit when the page grows long (FU21)" at the end of A218-6 (`ia.md:698`), while FU21
(`ia.md:1143`) already says "Revisit A218-6 (module rows in every block) when the dashboard grows long": one trigger
now stands twice inside `ia.md`, in two wordings, the first a condition quoted before its pointer. The A218-14 reason's
parenthesis "(the techniques, G185 and G125: [Multiple ways], item "catalog")" (`ia.md:735-736`) is the same shape:
it summarises that item before pointing to it. And `courses.md` "Requirements for #220" item 5 (`:184-185`) glosses
"in every row" of R6 "Course scope (#218)" with "(the dashboard rows: item 2; the lesson row ...; the catalog rows)",
which leaves out the not-found row (`ia.md:599`, item 6) and the top-bar row (`ia.md:592`, item 1).
Rule: When a reason moves next to its rule, delete from it every clause that another entry (an FU, a Multiple ways
item) already defines and keep only the pointer; a parenthesis that maps "every row" must name every row or say
"among them".

### 2026-11-21: The compaction dropped a pointer the replacement statement does not cover, and moved a pointer to the wrong clause (#218, judge_design round 19, consistency)
The r19 rewrite dropped the "Progress by release sentence" amendment (`plans/r19/after.md`, "Dropped"), so `ia.md:585`
"Every other F18 and F19 statement holds in every release from #30" stands with no pointer, although from #220 F18.1-F18.2
move into the course blocks and F18.3-F18.5 run across courses (A218-6, A218-13). The replacement statement
(`ia.md:604-607`) lists only "the F18.3 and F18.4 row names" for F18, and the `progress.md:49` pointer covers
progress.md, not this ia.md claim. Separately, `courses.md:33` puts "(FU23)" after "whose heading link still opens its
catalog": FU23 is about when the empty text shows (#147), and the clause itself restates the "course block" row.
Rule: Before dropping a pointer-only amendment, check the sentence against the replacement statement's list item by item;
if no item covers it, keep the pointer. A pointer goes right after the clause the target defines, never after a
neighbouring clause.

### 2026-11-21: The r20 sweep for false "every" claims stopped at half a sentence, and a new pointer names half a list item (#218, judge_design round 21, consistency)
`ia.md:765-766` "Every page is reachable from the catalog: the catalog links to every `ready` lesson and, through the
top bar, to the dashboard" was checked in `plans/r20/table.md` only for its top-bar clause. From #220 a catalog links
only to its own course's `ready` lessons and also to the other catalogs ("Другие курсы", A218-14), so the first clause is
false, with no pointer and no replacement-list item. Separately, the new list item `ia.md:607` "where F18.1-F18.2 sit
(A218-6)" points to a decision that only places the module rows (F18.2); where the course line (F18.1) sits is the
"Rules (#218)" row "course block", which itself lists the module rows without naming A218-6.
Rule: In an "every/only" sweep, read every clause of a sentence against the rules, not the clause the sweep was looking
for; a pointer after an item list must name a target that covers every item in it.

### 2026-11-21: F5 Entry rewritten as the complete entry list, but it leaves out the breadcrumb "Курс" until #220 (#218, judge_design round 22, usability)
The r21 sweep rewrote `catalog.md:16-21` F5 Entry to add the entries "missing in both releases" and made the page
inventory's dashboard and lesson Flows cells (`ia.md:763`, `:765`) point to it ("F5 (entries: `catalog.md` F5 Entry)").
The list names the top-bar "Курс", the module crumb and the environment-rejected "Открыть курс", but not the lesson
breadcrumb "Курс", which opens the catalog from #30 until #220 (`ia.md:125` Action labels, flow F5; `ia.md:705`
Navigation model; `ia.md:517`). The lesson page's commonest way back to its catalog in that release is missing from the
list the inventory now defers to.
Rule: When a list becomes the one place that enumerates a flow's entries, build it from the Action labels rows whose
Flows cell names that flow, per release, and tick each row off; do not build it from the gaps a sweep happened to find.

### 2026-11-21: Requirements item 9 added without re-reading the scope lines it contradicts (#218, judge_design round 22, consistency)
`courses.md:106-107` (new item 9: the quiz answer key in `sessionStorage` also holds the course id) and its pointer in
`quiz.md:749` change the quiz's F15 error state "Session expired while answering". The same file still says
`courses.md:115-116` "Not designed in #218: changes to the ... quiz ... beyond the top bar and the course crumb" and
`courses.md:121` / `courses.md:8-10` / `ia.md:603-604` "every error and focus state with several courses: see #222".
The r21 table checked `courses.md:115-116` before item 9 was added and was not re-run after it.
Rule: When a sweep adds a requirement or decision, re-read every scope, out-of-scope and "see #222" sentence of the
section against it in the same pass; either the new item names the exception there or it moves to #222.

### 2026-11-21: dashboard.md from-#220 clauses restate A218-2, A218-4 and A218-7 content next to pure pointers (#218, judge_design round 22, consistency)
`dashboard.md:21-22` ("the Card names that course", A218-7's list), `dashboard.md:27-28` ("within each course",
A218-4) and `dashboard.md:64-65` ("from #220 no Card ... and each course a block in the empty form", A218-2's last
clause and the "course block" row) restate the rule's outcome before the pointer, while `dashboard.md:59-60` and
`:62` of the same round use the pure form ("the Card by `ia.md` A218-2", "the end Card: `ia.md` A218-2").
Rule: An "until #220 + pointer" clause names the term or rule id only ("from #220: `ia.md` A218-2"); it never states
what the rule renders, because that copy drifts when the rule changes.

### 2026-11-21: ES11 (no-Q1 duplicate pair) kept Q1's rename semantics and AN1's name for it (#222, judge_design round 1, usability)
`ia.md:699` ES11 exists only if #219 drops Q1, so the id comes from `course.yaml`, yet its Why says "renaming one
directory ends the state", which is Q1's "renamed = new id" (FB2, AN1). Renaming a directory leaves both `course.yaml`
ids equal, so the stated recovery does not work. ES11 also names each of the pair's blocks by its directory name, while
AN1 (`ia.md:709`) builds the status text from the course name (A218-7) or the id (ES10) and keys "newly shown" by course
id, which the two blocks share: the announcement can repeat one sentence twice and match neither h2.
Rule: For a conditional state that holds only when an assumption is dropped, re-read every sentence of its row and of
every rule that keys on the dropped assumption (id, rename, name) under the opposite assumption, and say how each rule
applies there.

### 2026-11-21: #222 pointers added next to main sentences and lists they leave false (#222, judge_design round 1, consistency)
The sweep (`plans/222-sweep.md`) checked that each changed line only names an id. It did not check the clause or list
the pointer sits in. Examples: `ia.md:109` (dashboard copy: "an h2 in the Card's place", but ES1 makes it an h3 in a
block); `ia.md:357` (R2 guard: "the target is shown; otherwise focus stays", but FB1-FB7 move focus); `ia.md:670`
("the course name as a link", but ES1 has no link); `ia.md:339-342` ("Every Fails again target ..." names RO7 only,
not RO5); `ia.md:613-615` (lists what #222 replaces, dashboard only, leaving out RG1 and RG2 for catalog and lesson);
`ia.md:698` vs `:643-645` (ES10 says "wherever A218-7 names a course", but A218-7's list has no AN1 text);
`progress.md:126-131` ("nothing needs to be" live, AN1 missing from the pointer list); `courses.md:46` ("retry that
one alone", but RR1 re-reads everything); `courses.md:137-138` ("ids the #220 page reaches" then lists ES11, FB3 and
FB4). The opposite direction also happened: ES9 (`ia.md:697`) copies F7's "lesson id is not checked, no breadcrumb"
and its reason from `lesson-environment.md:96-98`.
Rule: For every pointer you add, read the whole sentence, the table cell and the list it sits in as if the new rules
already apply. Scope each clause they make false ("until #220; from #220 <id>"), make each "every", "only" or "alone"
list match the rules, and never copy a flow file's existing rule or reason into a new ia.md row. Point to it instead.

### 2026-11-21: Round-2 fixes scoped one place of a class and left its twin, and wrote a new condition beside a pointer (#222, judge_design round 2, consistency)
Three cases. (1) `catalog.md:39-41` "whatever course id the URL names" was scoped "until #220" (U-nb3), but the
lesson twin `lesson-environment.md:97` "The URL's course and lesson ids are not checked" stayed unscoped, though from
#220 the course id is checked against the root (not-found way (3)) before ES9 can show; the sweep marked it T.
(2) The C3 fix added a condition beside the FB pointer in the R2 guard (`ia.md:359` "when the focused element is
removed or the target is not rendered"), which is wider than the FB intro's own trigger (`ia.md:730-732`: only when
the guard's focus condition holds), so focus on the top bar with RO6's Card heading gone gets FB by one text and
"stays" by the other (AT42); and the FB intro says the guard "lets the move be made" with the target not rendered,
which the guard's "and the target is shown" never does. (3) S3 swept exclusive words outside the section only:
ES1 Why (`ia.md:691`) "its catalog holds only the same Alert and retry" is false against ES7 with two or more courses.
Rule: When you scope one sentence of a pattern, grep the same claim in every flow file and scope all hits; a pointer
carries no condition of its own (the condition lives in the rule it points to); run the exclusive-word sweep over the
new section's own cells too, against the section's other rows.

### 2026-11-21: A71-8 / A71-9 leave a mentor call that ends during a run or after a newer result undefined (#71, judge_design round 1, accessibility)
`ia.md:661-668` lets "Проверить" start a run while a mentor call runs (no R1 row blocks it), hides every mentor block
during the run, and A71-6 starts an empty ladder for the newer result, while A71-11 lists no hint in the history. A71-8
then has no shown target, the retry focus guard keeps focus, and A71-9 would write "Подсказка готова: <check title>" for
a hint the page never shows (a misleading status message, WCAG 4.1.3).
Rule: For every "when a call ends" rule, list each state the page can be in at that moment (run going, newer result,
row collapsed, tab hidden) and give each its target or its silence.

### 2026-11-21: A71-7 points a mentor control's R1 reason at text that is not next to it (#71, judge_design round 1, accessibility)
`ia.md:663-664` describes every mentor control of a check by the one "Ментор читает попытку" text of the pending call,
which stands in the review block or under the hint list, so "Разобрать с ментором" (during a hint call) and the ladder
controls (during a review call) show no reason next to them, against R1 (`ia.md:164`), while R1 (`ia.md:194-195`) says
the mentor controls "follow the same rule".
Rule: A control's R1 reason is rendered next to that control; a shared reason text elsewhere needs an R1 exception
stated in R1 itself, not in the section that uses it.

### 2026-11-21: A spent review budget is a permanent dead end on a closed check, while a spent hint budget may be retried (#71, judge_design round 1, usability)
A71-5 (`ia.md:641-644`) gives the spent-budget review block no "Повторить", and A71-1 (`ia.md:610-611`) never brings the
button back for a result that has a block. A closed check (and a closed quiz) never gets a newer result (S2), so the
review task.md promises after a close ("с разбором у ментора") can never be had there, and F16 Exit "Проверить" does not
apply. A71-6 (`ia.md:655-656`) lets the same budget stop on a hint be pressed again, each press a new paid call, which is
the very reason A71-5 gives for refusing it. One situation, two outcomes, and one of them has no way on.
Rule: For every error state with no retry, walk it on a check that can get no newer result (closed check, closed quiz)
and name what the learner does next; give the same failure the same recovery on every mentor surface, or state why not.

### 2026-11-21: Removing the mentor reply field left auth.md promising a reply draft (#71, judge_design round 1, usability)
`auth.md:91-92` (F2 keyboard path) still says "Quiz answers and a mentor reply draft survive the round trip (`quiz.md`,
`mentor.md`)". The rewrite of `mentor.md` removed the reply field and its `sessionStorage` draft (A71-5, FU28), and the
sweep (`plans/71-sweep.md`) covered ia.md, mentor.md, checks.md, progress.md and quiz.md only. A grep for "reply" or
"draft" over `design/` finds it.
Rule: When a design removes a feature, grep its nouns (field, draft, button label, storage key) across every file in
`design/` and fix each hit, not only the files the sweep planned to touch.

### 2026-11-21: A review opens the budget confirmation, but its focus sentences still name only "Проверить" (#71, judge_design round 1, consistency)
A71-2 gives the review's dialog "the pressed control in place of "Проверить"" and the text "Разбор расходует токены:",
and `checks.md:438` adds "A review opens it too". Left unscoped: `ia.md:291-293` (R2, "When the budget confirmation
closes because of such a change, focus moves to "Проверить" first"), `checks.md:443-446` (one listed check reads "Эта
проверка расходует токены:"), `checks.md:458-466` (Esc/"Отмена" to "Проверить", "Запустить" keeps focus on "Проверить",
B23 to "Проверить", "In B6 and B23 the order is..."). Each now states the wrong target or text for a review.
Rule: When a new caller reuses a component, read every sentence of that component's section and of every rule that
names it, and scope each one that holds for the old caller only.

### 2026-11-21: "Ментор читает попытку" became hint copy against the "попытка" vocabulary row (#71, judge_design round 1, consistency)
`ia.md:41` limits "попытка" to "history and review copy" and lists "Ментор читает попытку" as review copy (D3). A71-6
uses it as the hint busy text and A71-7 as the disabled reason of every mentor control, hint controls included, while
A71-6's own reason says "a hint answers the files as they are now", so the text says the mentor reads the attempt for
a call that reads the files.
Rule: When a string is reused in a new place, check the vocabulary row of every noun in it against the new place and
against the rule's own reasons.

### 2026-11-21: F17 "Time limits: as F16" now points the hint timer at the review block (#71, judge_design round 1, consistency)
`mentor.md:76` was not changed, but F16's Time limits (`mentor.md:45`) now say "what the block shows: A71-5", the
review block. The hint busy display is A71-6, which does not say what its elapsed time counts from; A71-5 says
"counted from the request, also after a reload" for the review only, while A71-7 lets both calls go on across a reload.
Rule: After rewriting a flow section, grep "as F<n>" pointers to it and re-read each against the new text; one
component (busy text plus timer) gets one definition for every caller.

### 2026-11-21: mentor.md opening still places the review "in tab Проверки, under the check results of the attempt" (#71, judge_design round 1, consistency)
`mentor.md:3-5` was kept while A71-1 adds the closed quiz block (Квиз tab) and A71-5 puts the block after the counter
of the check's latest result; "under the check results of the attempt" is A71-10's history form only. It is also a
placement rule stated outside `ia.md`.
Rule: Re-read a flow file's opening "Page:" sentence against every placement rule the task adds.

### 2026-11-21: The mentor review block in the quiz panel collides with the quiz "review" and with quiz.md's #36 release row (#71, judge_design round 1, consistency)
`quiz.md` calls the answers view "the review" (F15.5, `:108`, `:155-156`, `:255`; `ia.md:89` "(review)"). A71 uses bare
"review" for the mentor review and A71-1/A71-5 put its block in the same Квиз panel, so two concepts share one doc
term in one panel (the case `ia.md:49` handles for "Вопрос"). `quiz.md:108` ("the quiz panel and everything in it ...
rendered" from #36) is now false for the review block, which is from #37; only the button has a row (`:114`).
Rule: When a feature moves into another flow's panel, check that panel's release table rows and every doc term the
two flows share, and add a vocabulary note or a distinct term before reusing the word.

### 2026-11-21: A71-1 never says what a check without `attempts.mentorAfter` offers, so F16 is unreachable on module 04 (#71, judge_design round 2, usability)
`ia.md:612-618` offers "Разобрать с ментором" at a counter "of at least the `attempts.mentorAfter` the server reports"
or on a closed check. The field is optional (`packages/lesson-schema/src/schema.ts:40`); course/ has 23 `mentorAfter`
lines against 87 check `kind:` lines, and no module 04 lesson has a `limit` or a `mentorAfter`. Those checks never close
and never reach a threshold, so F16 has no entry there, while learning-process §3 and §6 put a review after every
submission. Neither A71-1 nor "Changed defaults" states the case, so Stepan cannot review it at the PR.
Rule: For every entry condition built on an optional field, state the absent-field case in the rule and, when it removes
a flow's entry for real data, list it in the design note's changed defaults with the count of affected checks.

### 2026-11-21: "A call and a run never overlap" closed the newer-result case during a call, not before the press (#71, judge_design round 2, usability)
A71-8 (`ia.md:697-702`) defines a stale tab's refused press for two reasons only (a running run, a pending call), and
A71-13 item 3 (`ia.md:727-730`) gives the server no rule on what result a call answers. A tab that has not re-read (two
windows side by side; a press before the visibility re-read returns) can still show result r1 after a run in another
tab produced r2, or show "Разобрать с ментором" / "Следующая подсказка" after another tab already received that review
or level. The press then starts a paid call that answers a result the panel does not show, or buys a review or level a
second time; no rule says what the tab shows or where focus goes. This is round 1's class A ("a call whose result is no
longer the shown one") entered from the other side.
Rule: For a "stale tab" class, walk each thing the press depends on (latest result id, review present, highest level
received, call pending, run going) changing before the press, and give each its server refusal and its on-screen result.

### 2026-11-21: Round-2 fixes scoped the edited sentence but not its neighbours in R2 and checks.md (#71, judge_design round 2, consistency)
The rework scoped `ia.md:296` and `checks.md:365` ("this table is every case") but left the sentences around them:
`ia.md:297-298` ("Every such transition of the checks is listed ... B1-B26"), `checks.md:363-364` ("The controls that can
go are ..." without the mentor controls that `ia.md:280-281` now lists as removable), `ia.md:364-368` (retry focus guard:
"Nothing new is owed when focus stays", "The guard covers the Loads and Fails again columns", both false for the mentor
call end the same paragraph adds at :359-360), and `ia.md:305`, where the review's return stands inside the subject of
"go to controls that are always rendered", which A71-2 itself denies.
Rule: After scoping one sentence, read every sentence of the same paragraph and the one before and after it for a closed
list or an every/only/always claim the new caller breaks, and scope each in the same pass.

### 2026-11-21: The ladder's reason during a hint call is defined three ways in ia.md (#71, judge_design round 2, consistency)
A71-7 (`ia.md:683-684`) makes the ladder's reason "the busy display's text (not its timer)", while the disabled reason
set (`ia.md:84`, "during a hint call the busy display ... is the ladder controls' reason") and R1 (`ia.md:197-198`, "a
busy display right after the row as their reason") say the whole display, timer included, and row 84 restates A71-7's
condition before its pointer.
Rule: A rule's condition and outcome stand in one place; every other row names the label and points, and a pointer
never paraphrases the target more widely than the target says.

### 2026-11-21: Hints joined the total and the stored record, but the vocabulary row and A72-16's title kept the old claim (#71, judge_design round 2, consistency)
A71-2 (`ia.md:626-627`) adds hints to the total and accepts that "разборы" covers them, but the vocabulary row "total
cost" (`ia.md:64`, "names what it sums: checks and mentor reviews") and row "mentor review" (`ia.md:52`, "разбор") do not
say so, so one Russian word names two concepts unrecorded. `progress.md:551` keeps the A72-16 title "Hints in F19.2 only
once they are stored", which A71-11 (stored from #37, still not listed) makes false. `auth.md:91-92` replaced the reply
draft with "a mentor call goes on meanwhile", a restated A71-7 outcome before the pointer.
Rule: When a decision accepts a wider meaning for a word or changes when something shows, update the vocabulary row of
that word and every title that states the old condition in the same edit; outside ia.md write the pointer alone.

### 2026-11-23: The round-2 cut removed a rule but kept the pointers and the sentences that depended on it (#71, judge_design round 3, consistency)
Two places still lean on what the cut took out of A71-2. First, `mentor.md:58-59` F17.2 still says a hint press goes
"at the cost `ia.md` A71-2 names". In round 2, A71-2 said "A review and a hint add to their attempt's cost"; it now
names only a review's cost and a hint's "до $N" budget, and a hint's cost is an obligation. So the pointer now gives a
cost that no rule defines. Second, A71-2 now has the review use the run's budget confirmation, keep it open on a
background change and send focus back to the pressed control. The sentences that still read as true for every budget
confirmation were not narrowed: `checks.md:393` B23 (closes on a background change), `checks.md:394` B24 (focus back to
"Проверить"), and the vocabulary definition of a run, `ia.md:40` and `checks.md:26` ("Запустить" in the budget
confirmation is a run). A71-8 already writes "for a run's, B24", so ia.md treats B24 as a run's while checks.md does
not.
Rule: When a cut removes or reverses part of a rule, grep every pointer to that rule id across `design/flows/` and reread
each one against the new text. When a shared component gets a second use, narrow every unscoped sentence about it to
its first use ("a run's") in the same edit, vocabulary rows included.

### 2026-11-24: Round 4 gave the review controls "до $N" but left the copy register listing it for the hint ladder only (#71, judge_design round 4, consistency)
A71-2 (`ia.md:621-622`) now has "Разобрать с ментором" and the review's "Повторить" described by "до $N", like the hint
controls. The closed copy set row "mentor (D3)" (`ia.md:91`) groups its strings by place and still lists "the button
description "до $N"" under "hint ladder:" only; the review block's list has no "до $N" and "Разобрать с ментором" has no
entry. A dev building the review controls from the register finds no description for them.
Rule: When a rule moves a string to a new control, update the copy register row's place grouping in the same edit, so
every control that shows the string is named where the register lists it.

### 2026-11-23: One F6 landing claimed for "every state below", including states R3 lands elsewhere (#233, judge_design round 1, accessibility)
`plans/233-course-prototypes-design.md:97` says the catalog's `F6` to `main` "lands on the first module link in every
state below", and the table under it lists `loading` (Skeletons `aria-hidden`, no module link: R3 lands on `main`
itself) and `course-error` (R3 and catalog acceptance :109-110: "Повторить"). Section 7 then asserts "the landings in
section 4 tables" per state, so the verification would assert a landing R3 does not give, or push an author to make
something focusable that should not be.
Rule: A landing stated for a group of states is checked state by state against R3 (nothing focusable -> `main`
itself; error -> "Повторить"); when the states differ, give the landing per row as the dashboard table does.

### 2026-11-23: Kept until-#220 states whose retry outcomes land in states the same plan redraws (#233, judge_design round 1, usability)
`plans/233-course-prototypes-design.md:15-18` keeps dashboard `course-error`, `progress-unavailable` and catalog
`course-error` "rendering unchanged", while `:73` and `:106` redraw their retry targets in the #220 form. Their
"Повторить" is `data-goto-state="first-run"` + `#next-lesson-heading`, `data-goto-state="in-progress"` +
`#progress-heading` (`dashboard/prototype.html:83,142`) and `data-goto-state="default"` + `#course-title`
(`catalog/prototype.html:68`). From #220 the course line is a `p` under the block h2 (`ia.md` Rules (#218) row
"course block"), so `#progress-heading` no longer exists, and an until-#220 retry would open a from-#220 page. The plan
says nothing about where these outcomes land, so the author either breaks the focus move or invents a target.
Rule: When a release model keeps a state and redraws another, list every `data-goto-state`/`data-focus` and link
between the two groups and decide each crossing (target state, focus target, or a stated prototype limit).

### 2026-11-23: Course-2 module rows pointed at the course-1 catalog "as today" (#233, judge_design round 1, usability)
`plans/233-course-prototypes-design.md:88` sends every module row to `../catalog/prototype.html#<moduleId>`, which opens
the catalog `default` state, course 1. For block 2's "Пробный модуль" row (`courses-two`, `courses-all-passed`,
`attempts-two-courses`) F20.4 then opens another course's catalog, against Rules (#218) row "course of each control",
although the plan itself adds `#state-stub-course`, whose only module is that one.
Rule: For every control of a second-course sample, name the prototype target by course; reuse a one-course fallback
only where it lands in the control's own course.

### 2026-11-23: Sample data that cannot produce the row the state claims (#233, judge_design round 1, consistency)
`plans/233-course-prototypes-design.md:71` gives `attempts-two-courses` "one later failed attempt" on "Пробный урок"
and claims a course-2 row in both F18.3 and F18.4. F18.4 lists a check only when it is closed or has at least
`WEAK_CHECK_MIN_FAILED_COUNT` (2) counted failed results (`progress.md` F18.4, A72-2), so one failure gives no
"Где трудно" row; the author would draw, and #220's e2e would assert, a row the rule forbids.
Rule: For every sample state, check the stated data against each rule that selects what renders (thresholds, limits,
order) before claiming a row, a count or a Card.

### 2026-11-23: Redrew a past-release state in the #220 form and used it as a #220 case (#233, judge_design round 1, consistency)
`plans/233-course-prototypes-design.md:11-13,115-119` give every lesson state the #220 bar and crumb and a "#220" label,
and use `m0` as the full-width landing case. `m0` is the "M0 lesson" release state (`lesson-environment.md` "Lesson
page by release": #30 shipped, #31, #32, #34 not yet), which cannot exist from #220, while the plan keeps the dashboard's
analogous `before-catalog` as drawn. The lesson's labels (M0, v1, #35, #36) also get no stated rule.
Rule: In a release model, classify every existing state by its own release first (past, current, kept, redrawn) and
apply one treatment per class across pages; a past-release state is never a verification case for the new release.

### 2026-11-23: A limit rule wider than the precondition that admits limits (#233, judge_design round 2, consistency)
`plans/233-course-prototypes-design.md:25-31` says every href goes to a state of the same course, release class and
progress, and only "where the prototype has none" is an href a prototype limit; L1 then sends every href of a past or
kept state to the target page's from-#220 default. The same rework added kept targets that match: dashboard
`in-progress-until-220` (1 of 6 passed, `intro-agent-loop` started) and catalog `default-until-220` ("as `default`", the
same progress, the plan's own "(L4 but `in-progress`)"). So the top-bar "Курс" of `in-progress-until-220` and the top-bar
"Академия"/"Главная" of `default-until-220` have a same-class target, yet rows :97 and :123 ("hrefs L1") send them across
the release line, and the verification at :189-190 would certify that.
Rule: After adding states, re-check every limit rule against the precondition that admits it: a limit applies only
where no matching target exists, or the limit states its real cause (here: one shared href for all states).

### 2026-11-23: L4 "progress only" covered top-bar links that drop a course (#233, judge_design round 2, usability)
L4 (plan :37-39) says its targets show "the same course and release with other sample progress" and sends the top
bar to dashboard `first-run`; the catalog applies it to every from-#220 state (:111), including `courses-two`,
`courses-one-empty`, `stub-course` and `stub-course-empty`. `first-run` has one course block, so from course 2's
catalog "Главная" opens a dashboard without course 2: the F22/F5 exit "the top bar into F20" lands in the wrong
course set, and L4 describes it as progress only. Exact targets exist (dashboard `courses-two` matches catalog
`courses-two` and `stub-course`, dashboard `courses-one-empty` matches the two empty variants) and the top bar already
takes state-scoped variants (`dashboard/prototype.html:26`). The dashboard's own top bar in its two-course states has no
target rule at all.
Rule: A limit names every dimension the target differs in (course set, not only progress); before applying a limit to
a shared element, check each state it is shown in for a matching target.

### 2026-11-23: #233 round 3, L1 justifies a from-#220 target by "no kept state" while a past state is in the class
The round-3 L1 sends lesson hrefs of kept states (dashboard `first-run-until-220`, `progress-unavailable` "Начать";
catalog `default-until-220` and `progress-unavailable` lesson rows) to the lesson default drawn from #220, because "the
lesson has no kept state". LT's class is "until #220", and past counts: lesson `m0` is in it, same course, and the same
round sends `m0`'s own top bar to kept dashboard and catalog states as a same-class L4 match. The rule is applied one way
only, and the reason given is narrower than the class it argues about.
Rule: A "no target exists" claim is checked against the class as LT defines it (past and kept together); if a member is
excluded, the limit says which dimension rules it out.

### 2026-11-24: #233 round 4 moved kept-state lesson rows to `m0` but dropped the prerequisite links and kept a rows pointer with no rows
The round-4 rework deleted "other hrefs of kept states: L1" and catalog `default-until-220` "hrefs L1" and named only
"lesson rows: lesson `#state-m0` L4". `default-until-220` is today's `default` drawing, which also shows the
"Сначала пройдите: <lesson>" links (`catalog/prototype.html:135,142,149,156`, separate anchors outside `a.item`), so those
lesson hrefs of a kept state are left with no target and fall back to the from-#220 lesson default. The same round wrote
"rows: L1" for dashboard `progress-unavailable`, whose drawing renders no module rows (`dashboard/prototype.html:146`
`item-group` excludes it; acceptance :105), a pointer that covers nothing.
Rule: When a pointer is narrowed from "hrefs" to an element name, list every href the state renders (grep the drawing by
its `data-state`) and check each one lands in exactly one pointer; name a pointer only for an element the state draws.

### 2026-11-24: #233 round 5 moved the in-page exception out of L1 and left L1 covering catalog in-page anchors
The round-5 rework moved "In-page anchors keep the state; sign-in has no release form." from L1 into the LT
paragraph. L1 still reads "an href of a past or kept state to a catalog module section (`#<moduleId>`) opens its
default state". The kept catalog states `progress-unavailable` and `default-until-220` render the module list
`catalog/prototype.html:80-87` (`href="#introduction"` ...), which is literally such an href: it now falls under L1
("opens its default state") and under the LT in-page sentence ("keeps the state"), two rules with opposite outcomes.
proto.js keeps the state (`proto.js:97-98`, :963), so L1 misinforms there. In round 4 the exception sat inside L1 and
bounded it; the move widened L1 and the class check, which flagged the same two-rule overlap for `#stub-module`, did
not re-check L1's own scope after the move.
Rule: When a sentence that bounds a rule is moved out of it, re-read the rule alone and re-run the anchor check for
every anchor its literal wording now covers.

### 2026-11-25: #228 named the item-9 exception in five scope lines but left two that the research had listed, and swept item 3 without ia.md (#228, judge_design round 1, consistency)
The issue asks to name "Requirements for #220" item 9 in the scope lines that give error states to #222. The design
named it in `courses.md:3-4`, `:9-12`, `:150-151`, `:156` and `ia.md:744-745`, but left `ia.md:8-9` (file header, "Error
and focus states from #220: section [Error and focus states (#222)]") and `courses.md:138` item 8 ("The error and focus
states: `ia.md` [Error and focus states (#222)] and F21") as "optional", although the research (row 7) said the class rule
asks to name it there, and item 8 now sits right above item 9's "not #222". Separately, the item-3 class sweep ("from #220
+ pointer" states the rule's outcome) re-read only `ia.md:7-9`, `:744-753`, `:783-784`, `:815-817` of ia.md, a file #218
changed, and missed `ia.md:27` ("from #220 named by its title ([A218-7])") and `ia.md:545` (the from-#220 bar "Академия",
"Главная", user menu, A218-3's own list, before its pointer).
Rule: An exception is named in every line of the class the issue defines, not only the ones a design judges valuable; a
"class sweep over the files #218 changed" greps "#220" in every one of them, ia.md included, and lists each hit.

### 2026-11-25: #228 round 2 extended a pointer per page but left out the dashboard's root error (#228, judge_design round 2, consistency)
R2-8 extended the Navigation model pointer (`ia.md:926-927`, "While the course cannot be read, the dashboard, catalog and
lesson page show the course error ... the only action in `main`") to ES1, ES7, ES8, ES9, ES12 under the rule "every pointer
names a target that covers everything it follows". It added ES8 (the root that cannot be read) for the catalog and the lesson
page, but nothing for the dashboard's root error, which is "Rules (#218)" row "root error" (the Alert in the Card's place, no
blocks; title ES2). `dashboard.md:54` points to exactly that row for the same state.
Rule: When a pointer covers a sentence that names several pages, build a page x state grid (each page, each from-#220 state
that replaces the sentence's state: one course, the root) and tick one target per cell before writing the pointer.

### 2026-12-01: #108 round 1 wrote "with no note" for the new shell while the key note is re-read on that very shell (#108, judge_design round 1, usability)
F9 "New shell after a platform restart" (`lesson-environment.md:362-363`) says the status reads "Окружение работает"
"with no note", while F8 "Agent API key note" re-reads `hasAgentApiKey` on each `resumed: false` attach and shows the
note whenever the platform has no key, so after a restart without a key the note is there. #170 builds the note from
these two passages and gets two answers. In the same section A108-4 credits the copy to #115's owner comment, which
holds only the facts; the wording came from research and Stepan's decision.
Rule: After adding a status note, grep every passage that states the status text of a state where the note can show
("with no note", "only", "reads") and make it name the note or point to its rule; attribute copy to whoever chose it.

### 2026-12-01: R3 "cycle is off" bullet listed three modals and left out the user menu (#108, judge_design round 1, accessibility)
The new `ia.md` R3 bullet says the F6 cycle is off "while the reset dialog, the budget confirmation or the "Действия"
menu is open", with the reason "a modal keeps focus until it closes". The user menu is the same modal Radix
DropdownMenu on the lesson page (`quiz.md` "Open menu or modal dialog" names it), and the app's `region-cycle.tsx`
`isModalLayerOpen` already covers every `alertdialog` and every focused `menu`. Read with the bullet above it ("from
anywhere on the page"), the rule sends focus out of an open user menu into a page that `hideOthers` made `aria-hidden`.
Rule: A rule that turns behaviour off "while X is open" for a reason that names a class (modal, menu) covers the whole
class: grep the flows for every member of it (quiz.md "Away" lists them) and the app's own check, then write the class.

### 2026-12-01: New status action and states left a closed list and the work items' markup mapping behind (#108, judge_design round 1, consistency)
#108 added the status action "Открыть здесь" to `ia.md` R2, R3 and F9, but `quiz.md:436` ("Away" table) still lists
the status actions as "Повторить", "Запустить снова", "Переподключиться", "Открыть новый сеанс", "Открыть курс". The
prototype work item 5 told the author to add `taken-over` "wherever `shell-exited` is", which includes the frame that
ends with `exit` and has no cursor, the "Открыть новый сеанс" button and the "Сеанс терминала завершён" template, while
F9 says the taken-over frame keeps the old output and the cursor; `start-failed` "wherever `docker-down` is" likewise
hits the Docker status template. The `components.html` env status gallery (:413, :425) keeps `role="status"` on an
inner span, so the reset note sits outside the live text, unlike the prototype (:3079) and the new flow text ("part of
the status text, announced with it"); the work items touch that gallery and did not list it.
Rule: After adding a member to a set (status action, state), grep every enumeration of the set across `design/flows/`
by one existing member; write prototype work items as an explicit element list per new state, never "wherever <old
state> is"; and when a flow states how a component's text is announced, grep every drawing of that component for the
same markup.

### 2026-12-01: The key note was "announced when it goes" with markup that cannot announce a removal (#108, judge_design round 2, accessibility)
`lesson-environment.md` F8 "Agent API key note" says the note is announced when it appears or goes, and "Live regions
on this page" counts "an appended note shown or removed" as a status text change. The note is its own span inside the
`role="status"` container (the app's `StatusText`, the components.html work item), and the key note is the one note
that can go while the status stays "Окружение работает" (a re-read after `resumed: false` finds the key, or fails).
Unmounting that span is a removal-only mutation, which a polite live region does not announce (default
`aria-relevant="additions text"`), so #170 cannot meet the sentence with the stated markup and has no announced text
to test.
Rule: For every live-region change a flow lists, name the text that is announced; a change that only removes a node
is either stated silent or stated as a re-set of the whole container text.

### 2026-12-01: Round-1 fix removed "with no note" but kept "Silent on purpose", and R4 still says the hidden pane is `hidden` (#108, judge_design round 2, consistency)
Round 1 failed F9 "New shell after a platform restart" for "with no note". Revision 2 deleted those words but kept
"Silent on purpose" there and "silent" in the A108-1 title. In these flows "silent" means not announced (`checks.md`
B-table, `ia.md` R2), while "Live regions on this page" announces the restored status text and F8 "Agent API key note"
re-reads the key on exactly this `resumed: false` attach and announces the note when it appears. Separately, the R3
one-pane bullet was rewritten for #106 item 6 (the hidden pane stays laid out, no `hidden` attribute), but `ia.md:482`
(R4) still says "Урок" is `hidden`, so the mechanism #106 avoided is stated again in the same file.
Rule: When fixing a finding or accepting a deviation, grep the edited term ("silent", `hidden`, the state name) across
`design/flows/` and change every statement of the same behaviour, not only the sentence the finding quoted.

### 2026-12-01: #211 change list wrote the color-scheme rule into three README bullets (#211, judge_design round 1, consistency)
`plans/211-color-scheme-design.md` D2 asked for a new "Dark-mode rules" bullet (root `light`, `.dark` `dark`, terminal
frame `dark`, why not `light dark`, no meta, JS off), an amended `README.md:170` bullet (terminal scrollbar, `color-scheme:
dark` on the frame, xterm's own scrollbar) and an "App" bullet carrying all of D4 (root/`.dark`, no meta, terminal frame,
xterm). The terminal frame rule would then stand three times, the xterm fact, "no meta" and the "root `light`, not `light
dark`" reason twice each. The D5 rule "no styled scrollbar" went only into the ScrollArea inventory row ("never styled"),
scoped to one component, while it binds every scroller in the prototype and in the app.
Rule: Before a change list adds README text, write a fact x place table: each rule or fact gets exactly one owning bullet,
every other line that mentions it is a pointer; an app bullet carries only what is app-only, and a system-wide rule never
lives only in one inventory row.

### 2026-12-01: #211 round 2 owner bullets: "the bullet above it" after a six-bullet run, and a prototype reason the design itself denies (#211, judge_design round 2, consistency)
D2.1 inserts B1-B6 as one run after `README.md:170` in that order, yet B4 ("Terminal frame") points to its reason as
"the bullet above it (`:170`)" and D2.2 says "B4 sits directly under it"; in README the bullet above B4 is B3 ("No
meta"). B3, the only owner of the no-meta reason, says "the class is set before the first styled paint (prototype:
render-blocking local stylesheets ...)", while proto.js loads at the end of `body` (research §2, `sign-in/prototype.html:90`)
and D1.6/D1.7 of the same design say the class comes after CSS and the light-before-script flash is pre-existing.
Rule: A positional pointer ("above", "below") is checked against the final order of the inserted run, or replaced by the
lead words; an owner bullet worded "for the prototype and the app alike" is checked against each side's own decision
row before it is written, and states each side's reason separately when they differ.

### 2026-12-01: #286 decision records placed in the #108 list and carrying behaviour the flow does not state (#286, judge_design round 1, consistency)
A286-1 and A286-2 were inserted between A108-4 and A108-5 under "Decisions after #32 and #106 (#108)", whose intro
says its records are #108 decisions and that each behaviour "is stated only there" (in the flow body). A286-2 then
held the behaviour itself (what waits, the 2 s bound, failed reads, later attaches) while F8 got one sentence, the
general wrap rule for every appended note lived only in A286-1, a "Stated in:" line after a nested list rendered
inside its last sub-bullet, and the record cited "the debounced resize of F9" and "renewal", which the flow never
names. A286-1's "234 to 578 px of room" / "no supported width" ignored the split limits stated in F9 of the same file.
Rule: A new issue's decisions go under their own heading; behaviour goes in the flow body with the record holding
only the reason and "Stated in"; every term and cross-reference in a record is grepped in the flow first; a claim
over "every supported width" is checked against the split and width limits the same file states.

### 2026-12-01: A286-1 overstated the one-pane floor and A286-2 misstated the size during the wait (#286, judge_design round 1, accessibility)
A286-1 said "At 375 and 320 px (one pane) the frame is already at its 12rem floor, so its rows stay", but the
research's own section 3 measured 375x812 off the floor (339 -> 239 px, 21 -> 13 rows); only 375x667 and 320x568 were
at it. A286-2 said the shell "keeps the service's start size, 80x24" until the delayed first resize, but START_SIZE
is used only when the screen is created (`registry.ts:139`), so a resumed shell keeps the size its last page sent; and
the record did not say that xterm fits its local grid at once (`environment-panel.tsx:200-204`) while input is
accepted from `attached` (A108-7), so for up to 2 s the learner types into a grid whose size the shell does not have.
Rule: A width or height claim in a decision names the exact measured viewports, never a bare width; a decision that
delays a frame states what the screen, the shell and the input do during the delay, for a new and a resumed shell.

### 2026-12-01: A286-2 took SETTINGS_TIMEOUT_MS as a 2 s bound from the read's issue, and its observable cannot be produced (#286, judge_design round 1, usability)
A286-2 said the wait lasts "at most until 2 s after that read was issued, the read's own limit
(`SETTINGS_TIMEOUT_MS`)" and that "the read's own bound keeps the worst case at 2 s". `readAgentKeyStatus` is a Next.js
server action, Next dispatches server actions one at a time per client, and the machine issues the read right after
`openTerminal` or `startEnvironment` (`machine.ts:486-503`); `SETTINGS_TIMEOUT_MS` (`client.ts:92`) bounds only the
server's `GET /v1/settings`, after the queue and the session read. So the 2 s cap is a new client timer, not a
property of the read. The observable "delayed past 2 s ... a second one follows when the note shows" cannot be
produced by delaying the service's answer: past 2 s the read fails, the value is unknown and the note stays hidden.
The research's "peek -> start and the read in parallel" has the same root. The record also used "frame" for both the
terminal frame and the `resize` frame ("the rows of the frame that holds the note").
Rule: Before stating a timing bound or an order of calls, read how each call is transported (server action queue,
fetch, socket) and say which clock a bound runs on; an observable names where the tester injects the delay and is
traced through the code path it triggers; one word per concept, also for protocol messages.

### 2026-12-01: "Wraps at the width of the status bar" for a note that wraps in the status block (#286, judge_design round 2)
The F8 error states intro says every appended note "wraps at the width of the status bar". In the app
(`status-bar.tsx`) and the prototype (`.env-status`), the notes sit in the status text column of a block with
`flex: 1 1 16rem` that shares the row with the actions group whenever both fit; the research's own table gives
480 px of status block at 1280x720 two-pane, narrower than the bar. Only at 375 and 320 px, where the actions drop
to their own row, does the block take the bar's inner width. A tester measuring against the sentence would call
the shipped layout wrong.
Rule: When a flow states a layout measure (width, height, which box wraps), name the box the code actually lays it
out in, checked against the component's classes, not the outer container's name.

### 2026-12-01: #286 rework moved the record to a new section but left the file's pointer to "the end" stale and broke the heading and vocabulary conventions (#286, judge_design round 2, consistency)
The round-2 rework added `## Decisions for #286` after the #106 deviations table. The Sources paragraph
(`lesson-environment.md:12-13`) still says the #108 section is "at the end" and names no #286 section, so the
pointer became false. The heading breaks the trailing "(#n)" form every other issue heading in `design/flows/` uses
("Decisions after #32 and #106 (#108)", "Decisions (#72)", "Several courses (#218)"). The new F8 intro says the
terminal "refits" while the file calls the same xterm fit "reflows" (lines 29, 292), and the F10 and F11.4 pointers
write "F8 error states, intro," while the record and #106 row 8 write "F8 error states (intro)".
Rule: When adding a section, grep the file for every pointer to its neighbours ("at the end", "below", section
names) and update them; new headings and pointers copy the exact form already used in `design/flows/`; a verb for an
existing mechanism is grepped and reused, not reworded.

### 2026-12-01: The editor load rule re-fires in the "does not respond" state it should hold (#73, judge_design round 1, usability)
F12 "States of the Редактор panel" (`lesson-environment.md:547-551`) starts a load "whenever the Редактор panel is
shown, the environment runs and no editor is loaded on this page". The error state (`:570-577`) removes the frame,
so no editor is loaded: with the panel shown the rule starts a new load at once, and with it hidden it starts one at
the next showing, while `:575-576` says the learner then sees "Редактор не отвечает". As written the error state and
its way out "Перезагрузить редактор" are never shown, and the page retries forever. The same state has no stated exit
for its status container when the environment stops or the session expires (`ia.md:267` points to F12 error states,
which empty it only on "Перезагрузить редактор", `:579`).
Rule: For every automatic trigger in a state table, walk each error state through it ("is the trigger's condition
true here?") and name what resets the trigger; every live container's text has an emptying rule for every way out of
the state that wrote it.

### 2026-12-01: The editor status container is written inside a panel that stays `aria-busy` (#73, judge_design round 1, accessibility)
F12.2 (`lesson-environment.md:527-529`, table row `:557`) keeps the Редактор panel `aria-busy` "until the editor
reports itself ready". In the "does not respond" state (`:570-577`) the ready signal never comes, and no line removes
`aria-busy` before "Редактор не отвечает" is written into the editor status container inside that panel (`ia.md:264-267`),
so a screen reader may hold the one announced editor state back (WCAG 4.1.3). The quiz load status container solved the
same case in writing (`quiz.md:308-320`: after `aria-busy` is removed plus one frame, the text gap after the check bar
status line, a minimum age after the container re-enters the accessibility tree); the editor container, which leaves
and re-enters the tree at every Терминал / Редактор switch (F12.1), copied none of the three.
Rule: A new live container inside a tab panel states its write order against the panel's `aria-busy`, the text gap to
the other polite containers and the minimum age after re-entering the tree, by reusing the existing container's rule
by name, not by pointing to "error states".

### 2026-12-01: "Stated only there" index wrong for A73-5 and A73-1 (#73, judge_design round 1, consistency)
The "Decisions (#73)" preamble promises that each decision says where its behaviour is stated and that it is stated
only there. The editor activity cadence ("at most once per 30 s per page", input not connection) is stated in F12 time
limits (`lesson-environment.md:631`), in ADR-0012 item 7 (`:82`) and in its ADR-0010 item 9 amendment (`:95`), while
A73-5's "Stated in" names neither ADR line; A73-1's "Stated in" omits ADR-0012 item 2 (a), which states the four keys
consumed before code-server. ADR-0012 item 1 says F12 behaviour is not restated there, yet item 7 restates it.
Rule: After writing a "Stated in" list, grep each decision's key term (the number, the key names) across the flows and
the ADR; either every hit is in the list or the extra hit is replaced by a pointer.

### 2026-12-04: LD2 contradicts itself, "activation" used outside its definition, three versions of FU30's stop list (#302, judge_design round 1, consistency)
LD2 opens "every rendered frame has exactly one `main`" and its next sentence allows frames with no `main` up to
100 ms; the FU30 issue draft copies both halves, and R4 points to LD2 as the exception to the very sentence LD2
repeats. "Activation" is defined as a top-bar press or Back / Forward, yet LD1 makes LD2-LD4 ("from the
activation") hold for a document load, and W1 AC68 starts its sampler "in the activation's event handler" on the
document load; R4's pointer condition "the activation of a link to `/`" is narrower than the term LD2 uses (no Back
/ Forward). LD1 lists Forward and "Академия" on `/`, W1 claims "every arrival of LD1" but measures neither, and the
issue draft drops Forward. FU30's back-to-design list omits FB1-FB7 and the LD5 focus condition that D5 and the
issue draft carry, and its title differs from the issue's. The dashboard.md pointer glosses LD1 ("on every
arrival"), and the section's "named by" list omits the "Rules (#218)" row it repoints.
Rule: After writing an "every"/"exactly" rule, read the next sentence against it; use a defined term only inside
its definition (or widen the definition); and when one list (arrivals, stop conditions) appears in the rule, the AC,
the FU entry and the issue draft, diff the copies item by item before handing them on.

### 2026-12-04: LD5 "focus stays on the activated link" for a pointer press, an undefined same-URL run, and an AC68 check that cannot see LD4's "second set" (#302, judge_design round 1, usability)
LD5 says focus stays on the activated link through the loading state and the content, and FU30 goes back to design if
focus "falls to `body`". `ia.md` R2's retry text already records that a pointer press may not focus the control
(Safari, MDN "Clicking and focus"), so after a mouse click in Safari focus is on `body` from the start: the rule is
false there and the stop condition fires on correct behaviour, while W1's Chromium run cannot see it. LD3's same-URL
sentence ("the dashboard shown is the previous page") plus LD1's "unless the content renders first" leaves "Главная" on
`/` undefined: with the read held 3 s LD3 demands Skeletons over the learner's own dashboard within 1 s, and if the
router sends nothing (S8, unmeasured) W1's sampler has no end and LD3 fails on a no-op. W1 measures the Skeletons'
"number and boxes" while LD4 forbids "a second set"; candidate B, tried first, can remount an identical set (route
fallback, then in-page fallback), which restarts the pulse and passes AC68. W1's sampler "started in the activation's
event handler" cannot run across a document load, which is a new document.
Rule: A focus rule states focus relative to where the activation left it, walked for keyboard, Chromium click and
Safari/Firefox click; every arrival a rule lists, the same-URL one included, gets an explicit outcome and a sampler
start that exists for it; an AC for a "no second X" rule records element identity, not only count and box.

### 2026-12-04: LD5 relied on the router's announcement without stating or checking it, and LD4/AC68 left the title and the h1 unchecked (#302, judge_design round 1, accessibility)
LD5 keeps focus on the activated top bar link and adds no announcement, so for a screen reader the only sign that
"Главная" worked is Next's route announcer. That announcer (`app-router-announcer.js`) speaks `document.title` only
when it differs from the last one it saw, read on a router `tree` change. The dashboard's `<title>` "Главная" comes
from `page.tsx` metadata and `loading.tsx` has none, so in the loading state the title may still be the previous
page's, the tree change may pass with no title change, and the learner may hear nothing. LD5 only says the
announcement "is not changed", LD4 names no `<title>`, and W1's sampler records neither the title, the announcer
text, the h1 nor focusables in `main`, so FU30's mechanism (which changes exactly when the tree commits) can lose the
announcement, the title (WCAG 2.4.2) or LD4's h1 and "nothing focusable" and still pass AC68.
Rule: When a rule keeps focus in place and adds no announcement, name the announcement that remains (text, once,
when) as part of the rule, state the page `<title>` for every state the rule draws, and make the AC sample each
element the rule lists, not only the ones that are easy to count.

### 2026-12-04: AC68's LD3 check weaker than LD3, the document load half in and half out of LD4, two waits for one test (#302, judge_design round 2, consistency)
W1 checks LD3 as "the first frame whose `main` is not the previous page's", which a frame with no `main` satisfies,
while LD3 bounds "the first frame of the loading state or the content": a run with the previous page to 950 ms, no
`main` to 1040 ms (90 ms, inside LD2) and the loading state at 1040 ms passes AC68 and breaks LD3. "Loading on
arrival (#302)" puts the document load "outside the rules" but gives a reason only for LD2, LD3 and LD5; LD4 is
worded for "the loading state" with no run scope, so it reads as binding the document load (h1, `<title>`, the same
Skeletons), which AC68's document-load check does not test and FU30 (B's double swap, the first-load reveal hold)
must know. The FU30 entry and the issue draft let the e2e wait "by role, or no Skeleton left" / "for zero
Skeletons", W1 says "by role" only; zero Skeletons also holds on the frame-only page #302 is about. The r2 sweep
called the copies agreed.
Rule: An AC check for a timed rule tests the rule's own predicate (the state named), not its complement; a scope
exclusion names every rule id it removes and each rule is worded to match; one test wait has one wording in the AC,
the FU entry and the issue draft.

### 2026-12-04: The run's end is met by the previous page, and "run" reused for a second concept in ia.md (#302, judge_design round 2, usability)
"Loading on arrival (#302)" ends a run at "the first frame that shows one of: the content; a page at a URL other than
`/` ...; a page the dashboard did not render". The previous page, which LD3 lets stay up to 1 s, is a page the
dashboard did not render and sits at a URL other than `/` (at least until the router changes the URL), so read as
written every run ends at its first frame and LD2-LD5 bound nothing; only W1's "until the content" keeps the test
meaningful. The section also defines "run" as a top bar navigation, while the ia.md Vocabulary row "run" is one press
of "Проверить" and the row "attempt record" lists every other sense of "run" in `design/flows/` as not that concept;
the new sense is not listed, and W1 uses "run" for both the navigation and the e2e repetition ("10 runs per case"),
in the acceptance file where "run" already means a check run ("№8's run").
Rule: Walk every end or exit condition of a newly defined interval against the states the same rules allow inside it
(the kept previous page here), and grep a new defined term in the Vocabulary table before using it; a word that
already names a concept gets a different term or a listed exception.

### 2026-12-04: The activation is any `click` on the link, including the modified clicks Next leaves to the browser (#302, judge_design round 3, usability)
"Loading on arrival (#302)" defines the activation as "a click on, or Enter from" "Академия" or "Главная", timed by
the link's `click` event. Cmd/Ctrl+click and Shift+click (and Shift/Ctrl+Enter) also dispatch `click`, but Next
16.4.3 `client/app-dir/link.js` `linkClicked` returns early on `isModifiedEvent` (meta, ctrl, shift, alt, middle
button, `target` other than `_self`), so the tab stays on the previous page and `/` opens in another tab or window.
Such a handover reaches none of its four ends, and LD1 and LD3 (loading state or content within 1 s) fail on correct
behaviour. The fourth end, "a second press of any link", has the same gap. The r3 sweep A walked the frame kinds
of a handover but not the kinds of `click` that start one.
Rule: When a rule's start is a DOM event, read the handler that consumes it and list the events it ignores. An
interval starts only on an event that commits the behaviour the rule bounds, and the same filter applies to every
end condition that names a press.

### 2026-12-04: Scoping LD4 off the document load reopened rules already in force there (#302, judge_design round 3, accessibility)
Round 3 scoped LD1-LD5 to handovers and wrote, in "Loading on arrival (#302)", that whether the document load's
loading state "must also hold LD4's h1, empty status container, nothing focusable and one set of Skeletons is
measured by nobody yet and is FU31's question"; FU31 adds "(today only #270 E1 binds it)" and the FU30 issue draft
lists the same as out of scope. Before #302 three of those four already bound the document load: ES6 puts the
status container right after the h1 "Главная" in "every state", AC73 requires it empty on a fresh load of every
from-#220 state, AC66 requires `F6` and the first Tab after the skip link to land on `main` itself in `loading`
(R3: nothing focusable), and `dashboard-loading.test.tsx` already checks h1, empty container and no Tab stop. So the
text turns in-force accessibility rules (WCAG 4.1.3 via AN1's pre-existing container, R3/R4 landings) into an open
question, and FU30 could change the document load (B's double swap) with AC66 not even in its stop list.
Rule: Before moving a rule clause out of a scope, grep the rules and AC ids that already bind that scope (ES*, AC*,
R*) and keep them named as binding; only the genuinely new part (here "one set of Skeletons") goes to a follow-up.

### 2026-12-04: A fixed "seven Skeletons" against the from-#35 loading row, W1 dropping AC68's #35 clause, and Vocabulary glosses of two defined terms (#302, judge_design round 3, consistency)
Round 3 wrote the document-load check as "#270 E1: seven Skeletons, each under `aria-hidden`, until the content" in
the `ia.md` section "Loading on arrival (#302)", FU30 stop 3, W1, D4/D5 and the issue draft, with no time scope,
while "Rules (#218)" row "loading" and the dashboard States row `attempts-loading` extend the loading state's
Skeletons over F18.3-F18.5 from #35. W1 replaces AC68 and drops its "from #35 also for F18.3-F18.5 (`loading`,
`attempts-loading`)" with no reason given (W2 and D8 say nothing about it). The new Vocabulary row "handover (#302)"
also restates two definitions in its own words: the activation as "a press of" the links (the section defines it
as "a click on, or Enter from"), and "run" as "one press of "Проверить"", narrower than row "run" (which also counts
"Запустить" in the budget confirmation).
Rule: When a check copies a count from one build, scope it in time against every "from #N" clause of the rule it
checks; when an AC is replaced, list every clause and state name of the old text and keep or drop each with a
reason; a Vocabulary row names other defined terms by pointer only, never by a paraphrase of their definition.

### 2026-12-04: A click before the top bar link hydrates is an "activation" by the r4 wording, and LD5 cannot hold for it (#302, judge_design round 4, usability)
Round 4 excluded the presses for which `linkClicked` returns early, but defined "left to the browser" only by that
early return. Before the link hydrates, `next/link`'s `onClick` does not run at all, so `linkClicked` never runs, and
the anchor's default action loads `/` as a new document in this tab. By the `ia.md` section "Loading on arrival
(#302)", D4 and the issue draft that press is "not left to the browser" and "the link itself navigates this tab", so it
is an activation, while the same section's document-load bullet says a document load has "no previous page and no
activation". LD5's "the route announcer says "Главная" once" then fails on correct behaviour: `app-router-announcer.js`
only records the title on its first effect (`previousTitle.current === undefined`), which is the section's own "never on
a document load". This is the click right after a page loads, next to the very early case #302 is about (the prefetch
starts only after hydration). The same "any link that is not left to the browser" also makes the skip link
(`href="#main"`) or any in-page hash link an end, though it navigates nowhere.
Rule: Define an interval's start and end by what the press commits (here: the router's client navigation of this tab
vs a new document vs no navigation), not by a list of the handler's early returns; walk the case where the handler is
not attached yet (before hydration) and presses that navigate nowhere.

### 2026-12-04: LD5's one announcement rests on the previous page's title, not on what the announcer last saw, and W1 never varies how the previous page was reached (#302, judge_design round 4, accessibility)
LD5's reason says "every handover starts on another page, whose title is not "Главная", so LD4's title gives exactly
one announcement". Next 16.4.3 `app-router-announcer.js` compares `document.title` with `previousTitle`, which it
updates only in its `[tree]` effect, and it renders a new text only when the string differs from its current
`routeAnnouncement`. Next 16.4.3 streams metadata for non-bot user agents on navigations too (`base-server.js`
`shouldServeStreamingMetadata`, `generateDynamicRSCPayload` passes `serveStreamingMetadata`), and the catalog and
lesson titles come from async `generateMetadata`, so a title may land after the tree commit with no tree change.
Then, on the usual path (dashboard, Card, lesson, "Главная"), the announcer may still hold "Главная" as its last
seen title or text, and the handover announces nothing. W1's case matrix names the previous page but not how it
was reached, so a test that opens it by `page.goto` never meets that state, and FU30 can pass AC68 while the only
non-visual sign of LD5 (WCAG 4.1.3, D3) is silent on the common path.
Rule: When a rule depends on a library component's remembered state (last title, last text), state the premise in
terms of that state, and make the AC vary every way the remembered state is set (here: previous page reached by a
document load and by a client navigation from `/`).

### 2026-12-04: LD5 forbids the learner's own focus moves that LD4 and the #309 e2e rely on; the second-press end counts presses that never leave the page (#302, judge_design round 4, consistency)
LD5 says "`document.activeElement` stays the element the activation left it on", with no exception for the learner's
own Tab, `F6` or skip link, while LD4 in the same table says the skip link and `F6` to `main` land on `main` itself in a
handover's loading state, and main's e2e "main keeps focus when the dashboard replaces the loading fallback of a held
navigation to / (#309)" presses `F6` to `main` mid-handover and expects `main` to keep focus across the swap. Stop
item 4 (D5, FU30, issue draft) then fires on a mechanism that passes that test. The end "a second press ... of any link
that is not left to the browser" also counts the skip link (`<a href="#main">` in `app/layout.tsx`), fragment links
(catalog module links, lesson toc) and modified clicks on plain anchors (lesson sources), which Next's `linkClicked`
never sees, so they are "not left to the browser" by the definition, though this tab does not navigate; such a
press ends the handover while the dashboard still loads, and LD4's skip-link landing falls outside every handover.
The r4 sweeps (table A "AC66 landings", table B "second press, plain, of any link") walked link kinds of the two top
bar links only and did not grep the tests on main that act during a held navigation.
Rule: A rule that fixes focus or ends an interval on input is walked against every input the learner may give
inside the interval (Tab, F6, skip link, fragment links, plain anchors) and against every e2e on main that acts
during the interval, and an invariant on focus binds only the moves the page makes.

### 2026-12-04: LD5's "focus stays where the learner put it" cannot hold when the learner put it in the previous page (#302, judge_design round 5, usability)
Round 5 added to LD5 "After a learner's move (Tab, `F6`, the skip link) focus stays where the learner put it", and
gave the `body` fallback only to the branch "until the learner moves focus". LD3 lets the previous page stay up to 1 s,
and inside that window `F6` to `main`, the skip link `#main` or Tab past the top bar land on the previous page's `main`
(`<main id="main">` in the catalog, lesson and not-found pages, a different element from the dashboard's in
`components/dashboard/frame.tsx`). When the dashboard replaces it, that element leaves the document, so focus falls to
`body`; keeping it "where the learner put it" is impossible, and moving it anywhere breaks "nothing on the page moves
focus". FU30 stop item 4 (ia.md, D5, issue draft) then fires on every mechanism LD3 allows. r5 also turned a press of
"Академия" or "Главная" while the URL is already `/` inside a handover from an end into a non-end ("another URL"),
not in the change list, and its "Checked" item 3 says the dropped presses "navigate nowhere", while Next 16.4.3
(`app-router-state.js` `isSamePageNavigation`, `render-tree.js`) refetches the page segment on such a press.
Rule: When a focus rule gets a new branch, walk that branch against every state the interval allows, the previous page
included, and give it the same fallback as its sibling when the element can leave the document; when an end condition
is reworded, list every press whose classification changes, checked against the router source, not only the intended ones.

### 2026-12-04: LD5's new "focus stays where the learner put it" cannot hold when the learner put it in the previous page, which LD3 removes (#302, judge_design round 5, accessibility)
r5 split LD5 into "until the learner moves focus" (activation's element, or `body` once it leaves with the previous
page's `main`) and "after a learner's move (Tab, `F6`, the skip link) focus stays where the learner put it". The
second clause has no `body` exception. During the up-to-1 s previous-page phase LD3 allows, `F6` from the banner
(`region-cycle.tsx` cycles `[data-region]`, and the catalog's `main#main` carries `data-region`), the skip link
`#main`, or Tab past the user menu put focus in the previous page's `main`; LD3 then requires that `main` to leave,
so focus falls to `body` under every mechanism. LD5 and stop item 4 (D5, FU30, issue draft, "away from where the
learner put it") then fail on correct behaviour, and AC68 never sees it (its repetitions make no move), while the
#309 e2e covers only `F6` after the Skeletons show. The r5 walk placed the learner's moves in the loading phase only.
Rule: When a focus rule gets a clause per phase of an interval, place each learner move in every phase (previous
page, frame with no `main`, loading state) and give every clause the same "element left the document" exception
the page cannot avoid.

### 2026-12-04: The "another URL" end keeps a same-URL press inside the handover that the section sends to FU31 (#302, judge_design round 5, consistency)
Also found independently this round: the LD5 learner-move clause without the `body` exit (entries above, usability
and accessibility).
r5 narrowed the fourth end to "a navigation of this tab to another URL, not to a fragment of the
current page". Next 16.4.3's `HistoryUpdater` pushes `/` when the router commits the loading state, so a press of
"Академия" or "Главная" in the loading state is a navigation to the same URL: no end, no activation, and the handover
goes on with LD4 ("the same elements ... no other state between") binding frames after it, while the same section
lists "pressed while on `/`" outside LD1-LD5 as FU31's unmeasured question (S8).
Rule: When an end condition is narrowed to drop one kind of press, walk every press the old wording ended (a
same-URL press included) against the section's own out-of-scope list, and against when the router changes the URL.

### 2026-12-04: The new same-URL end also ends the handover on a Cmd+click that the section says never ends it (#302, judge_design round 6, consistency)
r6 added to the fourth end "or a press of "Академия" or "Главная" while the tab's URL is `/` (the FU31 case)" with
no qualifier. The r5 wording excluded presses left to the browser through "a navigation of this tab"; the new
alternative does not. So a Cmd/Ctrl+click, middle click or Shift+Enter on "Главная" in the loading state (URL already
`/`, Next's `HistoryUpdater`) is an end by the fourth end, while the "left to the browser" definition says "Such a
press is neither an activation nor an end: a handover under way goes on" and the sentence after the end list says a
press left to the browser "never end[s] it". The same text is in all 3 copies (section end list, D4 "Because", issue
draft), so the copies agree with each other and contradict the definition beside them. FU31's case is the press the
router handles (S8, "what Next does for a same-URL press"), not one the browser opens elsewhere.
Rule: When a new end or activation names presses of a link, restrict it by the same terms the section already
defines (not left to the browser, handled by the router) and walk every press of that link through the definitions
beside it before the change list calls the edit done.

### 2026-12-05: New navigation rules contradict each other and R4, and leave the fragment-only URL and the layout's "Уведомления" unclassified (#335, judge_design round 1, consistency)
NV2 keeps the page left "until the end: nothing replaces or covers it" while NV1 and FU34 stop 1 allow 100 ms of
frames with no `main`; NV4 says a pre-hydration traversal to `/` is bound "by NV1 and NV3 only" while NV6 and NV7
bind every interval; R4 still says one `main` holds "after every other navigation ... FU31 measures", against NV1.
A traversal the router reloads "is a document load" without ceasing to be a traversal (NV3, NV4 then both claim it),
and the interval's end "a document load ..., at its start" names a start no term defines. After the skip link
(`href="#main"`) the URL is `/#main`, so a press of "Главная" (`/`) is neither a link navigation (differs only in
the fragment) nor an NV5 press (fragment not equal). NV6 and NV7 treat everything of the page left as inside its
`main`, but "Уведомления" is rendered by `(app)/layout.tsx` and survives the navigation. NV6 and NV7 bind "the end
of a navigation interval", which also ends at another navigation's start, where no target arrives.
Rule: Before handing over a set of rules over one interval, put every pair of rules on the same frame and check they
agree; classify each event into exactly one term (say "not a traversal" when moving it to another); walk every URL
the learner's own fragment links can leave in the tab; and read which layout renders each container and focusable
element the rules say leaves with the page.

### 2026-12-05: NV2 keeps the page left "working" during a traversal whose URL already names the target; NV5's absolutes contradict LD5 in an NV4 traversal; NV6's Tab clause has no single reading (#335, judge_design round 1, usability)
A traversal changes the URL at `popstate`, and NV3 makes every traversal wait for a server read, so the page left
now stays for a round trip under the target's URL. NV2 says it keeps "working as it does on its own", but the lesson
tab list builds its `replaceState` URL from `window.location.href` (`lesson-tabs.tsx:24-28`), so a tab click during
a held Back from a lesson writes `?tab=` and a null state onto the catalog's (or `/`'s) history entry; the retry flag
also records `window.location.pathname` (`retry-button.tsx:36`, `:57`), which the code's own comment at `:52-55`
says is the new URL under the old view. NV5 says a same-URL press "changes nothing ... focus stays ... nothing is
announced" without "because of the press", yet in an NV4 traversal the URL is `/` from `popstate` and LD5 still
requires the "Главная" announcement and the `body` fallback up to 1 s later. NV6's "an element at or before the
target page's first focusable element in R4's Tab order (the skip link first)" literally means only the skip link,
which its own second branch ("an element before `main`") shows was not meant.
Rule: For an interval in which the URL changes before the view, walk every control of the page left that reads or
writes `location` or history; state each "nothing happens" clause as "nothing because of X" and read it against
the rules that still run in the same interval; read each new Tab or focus target clause once literally and check
that its branches are not redundant.

### 2026-12-05: NV6's "no focus move" rests on an announcer NV7 cannot promise, scoped the residual too narrowly and gave it no stop (#335, judge_design round 1, accessibility)
NV6 justifies keeping focus where it is (falling to `body` when the page left's `main` goes) by "the route announcer
names the page instead (NV7)". NV7 then says the announcement is not guaranteed only "after a navigation from a page
itself reached by a client navigation". By N4 and N9 the miss does not depend on how the page left was reached: when
the target's title (async `generateMetadata`: catalog, lesson) streams after the tree change, the announcer reads the
page left's title, which it already holds from its last read (a document load's first effect records it too), and
says nothing. So the first client navigation after a document load can also be silent, with focus on `body`. FU34
reports such a case to #337 "not a stop", and FU33 (#337) has no back-to-design stop, so the focus decision has an
unmeasured premise and no way back. NV6 also lets focus become `body` only when its element "leaves the document with
the page left's `main`", but the lesson's idle warning lives in the shell's "Уведомления" (`(app)/layout.tsx:18`) and
is removed when the lesson's environment panel unmounts (`idle.ts` `stop` -> `onCleared`), not with `main`.
Rule: When a decision is defended by another mechanism ("X instead"), derive the mechanism's failure population from
its source, not from the earlier rule's wording, state it exactly, and give the decision a stop that fires if the
mechanism's fix fails; for every focus clause about an element leaving with the page, list where each focusable
element of the page left is rendered and how it leaves.

### 2026-12-05: Back to an entry a fragment link added was classified by a router reload the source does not do; NV6 bounds a document load to its first frame (#335, judge_design round 2, usability)
Round 2 classified Back or Forward "to an entry of the same document without the router's marker (one a fragment
link added)" as "the router reloads the document (N5), a document load". Next 16.4.3 `app-router.js:61-70`
`handlePopState` returns at `if (!state)` and reloads only for a non-null state without `__NA`; a fragment
navigation leaves `history.state` null. So skip link on `/` (`/#main`), the Card, Back, or a catalog module link, a
lesson row, Back, leaves the lesson shown under `/#main` or the catalog URL, which the "shown URL" (tab URL outside a
traversal) and the press table then treat as `/` or the catalog: "Главная" on that lesson is an NV5 no-op. Research
N5 states the same fact without the null case. Separately, NV6 binds a document load "on the first frame", before any
page script runs, and gives the "nothing else moves focus" window only to intervals, so a page that focuses its h1
after hydration meets NV6.
Rule: Read the branch of the framework function a classification cites (every early return, not the summary line)
and the `history.state` each kind of entry carries before naming what the router does; give every "no page move"
clause a window that ends at an observable event after the page's scripts have run.

### 2026-12-05: The fix for the fragment-only URL classified a Back to a fragment entry by a reload the cited source does not do (#335, judge_design round 2, consistency)
Round 2 sorted "a Back or Forward to an entry of the same document without the router's marker (one a fragment link
added)" into "the router reloads the document (N5), a document load". Next 16.4.5 `app-router.js` `handlePopState`
returns at `if (!state)` before the `!state.__NA` reload, and a native fragment navigation (the skip link, the
catalog's module links) writes an entry whose `history.state` is null. So that Back neither reloads nor renders: the
page left stays under the entry's URL with no rule binding it, a later Back to `/` from `/#main` is called a fragment
traversal although the router renders `/`, and by the press table "Главная" on a lesson shown under `/#main` (or the
course crumb on a lesson shown under `/courses/<id>#<module>`) becomes a press of NV5 that does nothing. FU34 stop 6
and S9 case 11 hand dev a question the source already answers. Research N5's cell ("an entry without `__NA` reloads
the document") left out the null-state branch, and the design copied the paraphrase.
Rule: When a term sorts an event by what a library does with it, read that branch of the source for the exact input
the event produces (here `history.state` after a native fragment navigation), not the research cell's summary; a stop
the source already decides is a design decision, made in the design.

### 2026-12-05: The shown URL lapses when a second navigation starts while the page left is still shown, and stop 7 cannot fire if #337 closes without a change (#335, judge_design round 2, accessibility)
The shown URL is the page left's URL "during a traversal ... until its navigation interval ends", and that interval
ends at "the start of another link navigation or traversal". A link pressed on the page left during a held Back (the
lesson's course crumb during a Back to `/`) ends the traversal while the lesson is still shown under the tab's URL `/`:
the shown URL becomes `/`, "the two differ only there" is false, NV9 stops binding, so a tab click writes `?tab=`
onto `/`'s entry and "Главная" on the shown lesson is a press of NV5 that does nothing and announces nothing. A
second Back inside a held Back can target the URL of the page still shown (history `/`, lesson, `/`): it is a
traversal by the tab's entry, but no `main` other than the dashboard's ever comes, so it never arrives, and NV3's
fresh read replaces the dashboard in place with no focus or announcement rule, the case NV5's Why rejects. A fragment
traversal (skip link in the loading state, then Alt+Left) ends a handover by the #302 end "Back or Forward", and
#335 gives it no clause like NV5's, so the rest of the loading state is unbound. FU34 stop 7 fires only "on a build
that has [#337's] change", so #337 closing with no change, the main way it "cannot meet" NV6's premise, fires nothing,
and the #337 issue body does not name the stop.
Rule: For every term bounded by an interval's end, walk the interval being ended by a second navigation while its page
left is still shown, and the second navigation landing on that same page; write each stop's trigger so that the
outcome named in the rule's Why ("if X cannot meet it") satisfies it literally, and carry a stop owned by another issue
into that issue's text.

### 2026-12-06: A traversal was defined by URL with the query included, and the Back between two entries of the same lesson was never walked (#335, judge_design round 3, usability)
Round 3 made a traversal any Back or Forward whose entry URL, fragment removed, differs from the shown URL, and set
the shown URL only when a new `main` appears. On a lesson the skip link adds a fragment entry and a tab selection then
rewrites `?tab=` on it, so `/l?tab=task`, skip link, "Квиз", Back is a "traversal" from the lesson to the same lesson.
The rules built for a page change then give either a remounted `main` with focus on `body` and no announcement (the
title is the same, NV7 speaks only a changed title, stop 7 skips it), or a `main` that survives, no arrival, a shown URL
that never catches up and NV9 binding for the page's life (no `?tab=` writes, "Повторить" does nothing). The press table
had already parked the same case for a `Link` as "none in v1"; the traversal form is reachable in v1 by the skip link.
Rule: When a classification compares URLs with the query kept, walk every v1 way to get two history entries of the same
page that differ only in the query (a fragment entry plus a query write is one), and give that case an outcome.

### 2026-12-06: The round-3 press table declared "a `Link` whose URL has a fragment does not exist in v1", against the code and the research (#335, judge_design round 3, consistency)
Round 3 changed the press table to read "the link's URL with its fragment removed" and added "a `Link` whose URL has a
fragment does not exist in v1 and is not designed here" (also design note §3). Two exist on main: the dashboard's
module rows (`course-progress.tsx:49`) and the lesson's module crumb (`lessons/[lessonId]/page.tsx:101`), both
`<Link href={moduleAnchorPath(...)}>` = `/courses/<id>#<moduleId>`, and research §2's own table lists them ("dashboard
module rows (`#module`), lesson course crumb and module crumb (`#module`)"). So the most common ways into a catalog are
in no press category: no link navigation, no navigation interval, so NV1, NV2, NV6, NV7 and NV9 do not bind them,
while NV6 and catalog AC2 ("arriving with `#<moduleId>` focuses that heading") rely on exactly that arrival. FU34's S7
trigger list and the §5 catalog checks omit both. Round 2's table (fragments removed on both sides) had classified them.
Rule: Before writing "X does not exist in v1", grep the product code for it and re-read the research inventory table
the claim contradicts; a carve-out added to fix one row is checked against every link the inventory lists.

### 2026-12-06: NV9's module-link case asks for a press on a page that is not shown (#335, judge_design round 3, accessibility)
FU34 S9 case 11 (`plans/335-followup-issue.md`) presses "a catalog module link ... during a held Back from a lesson to
the catalog ... Forward still reaches the lesson", and design note §5's catalog check presses "a module link and the
skip link ... during a held Back to the catalog's page left". During a held Back the page shown is the page left, the
lesson, and the module links (`module-list.tsx:29`) render only on the catalog, so neither copy can be performed and
NV9's module-link clause ("a module link to its heading ... and adds no history entry") is sampled by nothing. The
samplable case is a held Back from the catalog (to a lesson or `/`), with the module link pressed on the catalog.
Rule: For every spike case and acceptance check that presses a control during an interval, name the page shown at
that moment and grep that the control is rendered by that page; write the case as "a held Back from <page shown>".

### 2026-12-06: NV5's query write trusts a shown URL that NV9 lets go stale, and N5 says a tab entry keeps `__NA` when it does not (#335, judge_design round 4, usability)
The shown URL changes only by "a lesson tab selection while NV9 does not bind", so a tab clicked during a held Back
from a lesson leaves the shown URL on the old tab. When the hold ends with the lesson still shown (Forward to its
entry, or a second Back to another of its entries), NV5 keeps the clicked tab in view and writes the old query (or
nothing), so a reload and "Войти снова" reopen a tab the learner did not choose, against NV5's own Why and lesson
acceptance "A reload reopens that tab". Separately, research N5 says the patched `replaceState` copies `__NA` "so a
lesson tab's `?tab=` entry keeps `__NA`". It copies only what the current entry has: on the skip link's null-state
entry `lesson-tabs.tsx` `replaceState(null, ...)` stores `{}`, and `handlePopState` reloads on a non-null state without
`__NA` (16.4.5 `app-router.js:67-68`, `:128-139`, `:302-312`). So FU34 S9 case 14's Forward, and any Back from another
page to such an entry, reload the document today, and neither NV3's known defect nor FU34's "today" list names it.
Rule: When a rule writes or reads a stored value (the shown URL, `history.state`), walk every event that changes the
thing it stands for while the value is frozen, and trace each history write through the router's patch to the exact
state it leaves before classifying what a Back or Forward to that entry does.

### 2026-12-06: The history-state sweep traced `__NA` but not the render the entry stores, so a Back to a lesson after a tab selection is unnamed (#335, judge_design round 5, usability)
The round-5 sweep (design note §8) was asked to list every place an entry's state can go stale. Row 3 says the commit
after a tab write gives the entry "`__NA` and the tree", but the tree and `renderedSearch` it stores are the ones
from before the write: the patched `replaceState` restores with the replaced entry's stored state
(`restore-reducer.js` 26-29), `HistoryUpdater` writes that back under the new URL (`app-router.js` 90-110), and a
restore keys its cache reads by that `renderedSearch` (`decode-server-response.js` 159). So, read from the source:
lesson `?tab=task`, "Теория", course crumb, Back restores the render for `?tab=task`, and `LessonTabs` mounts with
`useState(initialTab)` = task, so "Задание" shows under `?tab=theory`. That breaks the shown URL term ("its query
always names the view shown") on the most common return to a lesson. NV3's rule covers the outcome, but no known
defect, FU34 "today" line, S9 case or §5 check names it, and a refresh after mount would not fix it (`useState`
ignores a new `initialTab`).
Rule: When sweeping history state, list every field the router stores per entry (`__NA`, the tree,
`renderedSearch`), say which write updates each, and walk a traversal back to an entry after an app write changed
its URL but not those fields.

### 2026-12-06: Round-5 known defects cite FU34 cases that never reach the state they name (#335, judge_design round 5, consistency)
Round 5 wrote one known defect per `history.state` and pointed each to FU34 S9 cases, but did not walk the cases
against the state. NV5's null branch (an in-page traversal to a null-state entry while a traversal is held, whose
commit rewrites the entry with the target's URL) cites "S9 cases 12, 14 and 15" and design note §8 row 11 cites
"S9 12, 15": every Alt+Left or second Back in those cases targets an `__NA` entry (case 12 says so itself; case 15
has no skip link), and case 14 has no held traversal. NV3's `{}` branch (a traversal from another page to a `{}`
entry reloads, its own example the skip link, a tab, the course crumb, Back) cites "S9 cases 14 and 15" and §8 row 2
cites "S9 14, 15": case 14 walks only in-page traversals, and case 15 has no null-state entry, so it never makes `{}`.
The defects are stated, but nothing in FU34's spike or the §5 checks would show they were fixed.
Rule: For every known defect that points to a case, walk the case step by step to the exact entry state and event
the defect names; if no case reaches it, add a walk, never cite the nearest case.

### 2026-12-06: §5 asks for presses on the page left "during the hold" of a Back to `/`, which NV4 ends within 1 s (#335, judge_ux round 1, usability)
Design note §5 lists "NV9: a held Back from the catalog (to a lesson, and to `/`), with a module link and the skip
link pressed on the catalog during the hold" and, for the lesson, "a tab click after the course crumb was pressed
during a held Back to `/`"; the common text says every control pressed "during a held Back" is the page left's. A
Back to `/` is an NV4 traversal: LD3 makes the dashboard's loading state replace the page left at most 1 s after
`popstate`, at once when the loading segment is cached, and holding the dashboard read does not delay it. So on a
build that meets NV4 the module link, the course crumb and the lesson's tabs are gone before the "hold" does
anything; the product-designer copied the cases into catalog AC23 and lesson AC106. The same holds for every held
navigation to the catalog if #336 keeps its drawn loading state (lesson AC105, AC106 first case, AC108, AC109).
Rule: A "held" case keeps the page left only when the target page has no loading state that arrives first; for each
press during a hold, name the frame window in which the page left is still shown on a build that meets the rules.

### 2026-12-05: Hand-computed contrast ratios dictated into acceptance notes (#308, judge_design round 1, accessibility)
The #308 design D4 and work item 7.1.8 give the module row caption's muted text as 5.28:1 / 4.84:1 light and
7.63:1 / 5.83:1 dark ("research section 5, hand-computed") and dictate them into the dashboard acceptance
Accessibility notes. `python3 -I scripts/design_tokens.py pair` gives 5.251:1 / 4.816:1 and 7.663:1 / 5.857:1, the
figures `design/system/README.md:159` and `proto.css:460` already state for the same pairs. All four pass 4.5:1, but
the acceptance file would contradict the validator and the system README, and the light hover margin is smaller
than written.
Rule: Every contrast ratio a design states or dictates is the output of `design_tokens.py check design` or `pair`,
pasted with three decimals; when the design phase has no shell, cite the existing README/validator figure for the
same token pair or leave the number for the orchestrator to fill, never a hand computation.

### 2026-12-05: Pronoun and verb of the caption keyed on the CLDR "one" category (#308, judge_design round 1, usability)
Design section 3 says "the verb and pronoun follow" the CLDR category of N, so the "one" form, used for 1, 21, 31,
101, reads "Платформа пока не проверяет 21 урок, поэтому он не входит в прогресс модуля". CLDR "one" decides only the
noun form after the numeral ("21 урок"); the anaphoric pronoun refers to 21 lessons and must be "они не входят".
The design writes it out ("... 21 урок, поэтому он не входит ..."), puts it in the dictated Copy row (7.1.6), locks
it into AC102 (21 in the "one" list) and tells dev to pick the whole sentence by `Intl.PluralRules("ru").select`.
Rule: In a Russian string with a numeral, pick the noun form by the CLDR category and every word that refers back to
the counted things (pronoun, verb in a later clause) by the meaning of N (singular only for N = 1); write out 1, 21
and 2 in full and read each aloud before dictating the Copy row and its test.

### 2026-12-05: One Copy row cited under three keys, and an unanchored prototype work item (#308, judge_design round 1, consistency)
The flow cites the caption by the key "module row caption (#308)" (`progress.md` new block), design section 3 calls it
"module row caption (#308, from #34)", work item 7.1.6 writes the key as "module row caption (#308, from #34; N >= 1,
plural by N: one, few, many)", and the dev issue text uses the second form. The interim state rests on citing the
row by key (the `ia.md` closure forbids quoting it), so the key must be one string. 7.1.6 also inserts the row inside
the acceptance range "course line" to "lesson type", which `acceptance.md:459` says is shown from #30, and adds "rows
marked (#34) show from #34" although the row carries no "(#34)" marker. Work item 7.2.4 says "the sample-data comment
of the prototype" with no line: the only such comment (`prototype.html:463-476`) is the #72 timeline of F18.3-F18.5,
not the module rows (`:295-298`).
Rule: A Copy row the flows cite by key gets one key, written once in the design and copied verbatim into every flow,
work item and dev issue; its release marker matches the sentence under the table that scopes it; every prototype work
item names the exact element and line it edits.

### 2026-12-05: FU308-1 left an R6 change optional and the sweep skipped the release lists (#308, judge_design round 1, consistency)
`ia.md` R6 (`:570-575`) is the paragraph that says what a lesson with no counted check shows by release (the lesson
line "from #34", "The dashboard skips it"); the caption is a from-#34 dashboard element of the same lesson, yet FU308-1
says R6 "may add" it, and the sweep table does not list `dashboard.md` "Dashboard by release" (`:109-131`) with a
decision either way.
Rule: A sweep for a release-gated element also walks every "by release" list and R6 sentence of the same feature, and
a follow-up lists each such place as "adds" or "unchanged, because ...", never "may".

### 2026-12-05: Dictated AC100 and States note name state classes that overlap the 29 caption states (#308, judge_ux round 1, usability)
Design 7.1.10 dictated AC100's negative clause "the #222 error and progress-error states ... show none", but dashboard
acceptance :220 calls `courses-one-broken` and the nine "as `courses-one-broken`" states "the #222 states", and all ten
are in AC100's own 29-state list, where rows 01, 02, 05 show the caption. A tester cannot mark those ten pass or fail.
Design 7.1.4 dictated "every from-#220 state draws it", false for the ~17 from-#220 states with no course-1 rows
(`attempts-loading`, `no-ready-lessons`, the ES1/ES2/ES3 states), and its exception list names `loading` only. The
product-designer copied both verbatim.
Rule: An AC's or note's negative set is the exact complement of its positive set (by state name or "every state not in
the list"), never a class label; check every class label against the States table's own use of it before dictating.

### 2026-12-07: B34 split from B14 dropped its focus rule, and B29 re-sets a summary 1 the line already holds (#406, judge_design round 1, accessibility)
Design C11 moved "a try delivers the run's end, and its read fails" out of B14 into the new B34, whose rows are "as
the stream left them (results received)", the same row update B14 makes. B14 keeps "'Подробности' in an open row whose
result changed -> that row's button"; B34 (C12, section 1 row) says focus "-" / "not moved (nothing focused removed)",
so focus on that "Подробности" is lost to body when the read fails. The rewritten B17 ("a try delivers the run's end")
also lacks the rule, though a manual cycle now lasts up to about 60 s, long enough to Tab into an open row. Separately,
B29 sets "summary 1 (as B8)", "announced: yes when a text is set", after the 409 attach (B5-B7) and after a held
reconnect (B13), both of which B30 itself says already set summary 1; under checks.md:317's general equal-string
re-set clause (kept by C8) that is a second "Идёт проверка" announcement for no change, while AC27 drops it.
Rule: When a design splits a transition row by a new condition, carry every "removed control -> focus target" pair of
the original row into each split row whose control update is the same; and every rule that sets a text names the
case where the line already holds it (nothing set, or a re-set) explicitly.

### 2026-12-07: Check-state error pairs the info "недоступен" wording with the destructive load-error Alert (#406, judge_design round 1, consistency)
plans/406-design.md picks the composition of `#state-quiz-load-error` (destructive `.alert`, h3 `.alert-title`) for the
check-state error but titles it "Результаты проверок недоступны", justified by "История попыток недоступна" and
"Прогресс недоступен". Those two are `.icon-note` headings with the `info` icon (lesson prototype.html:2410, dashboard
prototype.html:208, system/README.md:254-255); every destructive load-error Alert title in design/ reads "Не удалось
загрузить ..." (text, quiz, course, courses). One state now mixes the two families. The same note also wrote B32 as
"refused" in ia.md I1 and acceptance A8 while the server answers `start-failed` (start.ts:236) and its own B32 row says
"answered", and wrote B31's nothing-to-run outcome as "summary 6" in A2 and AC114 but "6 or 5" everywhere else.
Rule: Before naming a new error title, grep design/ for the composition it reuses and take the title pattern of that
composition, not of a different one; and write each decision (status word, summary set) with the same words in every
file of the edit list, checked against the server's answer kind.

### 2026-12-07: The no-baseline state B28 was walked only at load, not through a run, and the quiz Q1 edit dropped the earlier-send read (#406, judge_design round 1, usability)
plans/406-design.md defines B28 (check state unreadable on load, no baseline) and B29 (the first read that succeeds:
"otherwise nothing set (as B11), unless the read follows the end of a run this page followed"). It never walked B28 ->
"Проверить" (B4, no read after `started`) -> the stream gives up (B15) or the end read fails (B34) -> a visibility
re-read that succeeds. B29 then sets nothing, so the tab stays in "Не удалось получить результат проверки" with
"Проверить" `aria-disabled` "Результат проверки ещё не получен" while the rows B29 just rendered show the run's result.
That contradicts the note's own B34 "Because" ("a later visibility re-read ... shows the end text (B9)", which needs a
baseline) and checks.md:348-351 ("B11 cannot occur there"). The note also gives three answers for what Проверки shows
during and after a run started in B28 (row 23 "no check rows", row 27 "rows from the stream", row 28 "rows as the
stream left them"), so F13.3 is undefined there. Separately, quiz.md edit Q1 says an answer after B28 "compares with
none", but quiz.md:176-177 counts the answer to an earlier send as a read, so a second send would carry the lesson line
again and break "once in this page view".
Rule: For every new "no baseline / not yet read" state, walk it through each transition that can follow (a run started
from it, each way that run ends, the next background read) and check every row that cites the baseline; and before
writing "compares with none", reread the full list of reads the rule being amended counts.

### 2026-12-07: B31's open-row focus missing from A8, and a B28 sentence giving every failed read B30's "nothing" (#406, judge_design round 2, consistency)
The round-2 sweep said every row that removes "Подробности" in an open row (B9, B14, B17, B31, B34) names that
row's button. Section 1 and C12 B31 do, but A8's B31 row in the acceptance B-table says only "stays on
"Проверить"" (the existing B10 row it mirrors names "the row's button"), and AC114 says "focus still on it" with
no open-row case, while AC115 (c) gives B34 that case. In C13 the B28 bullet says the error "stays until a
check-state read succeeds, whichever starts it ... a read that fails changes nothing (B30)", but C12 scopes B30
to the visibility, 409 and held-reconnect reads; a failed read after a refused press sets summary 4 (B31), a
failed read after a run's end sets summary 3 (B34), and a failed "Повторить" moves focus to the error h3 (R2).
Rule: A sweep claim ("every row that ... names ...") is checked by grepping each listed B id in every table and
AC that holds it (section 1, C12, A7/A8, AC), and a sentence that cites one B row for "a read that fails" names
the other failing reads that state does not cover.

### 2026-12-07: C8 limits the press re-set to "summary 4 or 8 again", leaving B31's equal "Урок пройден" unannounced (#406, judge_design round 2, accessibility)
Round 2 narrowed the equal-string re-set (C8 `plans/406-design.md:200-206`, A5 `:591-593`) to B9 and "a press of
"Проверить" answered with the text the line holds (summary 4 or 8 again, B31-B33)", and says every other equal
text is not set again. B31 can also answer with summary 5: the line shows "Урок пройден" from a run's end with
"Проверить" enabled (`checks.md:300`, S1 re-runs passed `command` checks), a deploy then leaves only passed checks
that spend tokens (S12; C14 itself names "or a deploy"), the press is refused `no-check-in-next-run`, and the
re-read sets "Урок пройден" again. By C8 as written nothing is set and nothing announced; "Проверить" turns
`aria-disabled` "Проверки завершены" silently (R1 reasons are not live), so the press goes unanswered, against
C8's own "because every press must be answered". AC114 tests only "a second press" with the same text.
Rule: When a rule is narrowed to a list of summaries, walk every summary each listed B row can set against every
text the line can hold at that moment, and state the case by its cause (any text a press's answer sets), not by
the summaries one happened to think of.

### 2026-12-07: B29's "as B8" focus case (a removed "Открыть результаты") missing from section 1, A8 and AC113 (#406, judge_design round 3, accessibility)
C12 B29 (`plans/406-design.md:297`) ends its focus column with "otherwise as B8, B9 or B10", but section 1 B29
(`:80`) and A8 B29 (`:667`) list only the Alert -> `#checks-heading` and a removed "Переподключиться" ->
"Проверить", and AC113 (`:729`) says focus moves "only when focus was in the Alert". The B8 case is reachable after
B28: a press answered B32 or B33 shows "Открыть результаты" and leaves the Alert; the learner Tabs to it, a run
starts in another tab, a visibility re-read succeeds (B29, run going, as B8) and B8 removes "Открыть результаты",
whose focus target "Проверить" the acceptance table and the AC never name, so a build that follows them drops focus
to body (R2). B31's run-going case ("as B8", `:85`, `:299`, `:669`) has the same gap: no removal listed for it and
A8 names B8's open-row trigger as "whose result changed" instead of "whose check the run includes".
Rule: When a row's text column says "as B<n>", copy B<n>'s full removed-control -> focus pairs into that row's focus
column in every table and AC that restates it (section 1, C12, A8, the AC), not only the pairs new to the row.

### 2026-12-07: R4-1 left AC114's attach case without two of B8's pairs, and R4-2 named B10 in C8 but not in acc (#406, judge_design round 4, consistency)
R4-1 says AC114's attach case "gets the same pairs", and the round 4 sweep (`plans/406-design.md:882-885`) says every
"as B8" case names B8's removed controls, but AC114 (`:775-776`) names only "Открыть результаты" -> "Проверить" and
the open-row pair; "К окружению" and "Переподключиться", listed in section 1 B31 (`:112`), C12 B31 (`:327`) and A8
B31 (`:697`), are missing. R4-2 makes C8 (`:263-264`) re-set an equal text in "B9 or B10", and claims A5 and AC27
(A16) name the re-set "by the same cause"; A5 (acc `:894`) does, but AC27 as edited by A16 (`:732-734`) names it by
label, "except the B9 re-set", and acc's B10 row (`:938`) lacks B9's "(an equal one re-set after the gap)", so the
binding AC drops the equal "Урок пройден" that C8 re-sets.
Rule: After a sweep that claims a phrase is in N places, grep the phrase itself and count the hits; when an edit
adds a state label to a rule, grep the acceptance notes for every place that names the rule by label and edit each.

### 2026-12-07: New summary 8 left out of the quiz-send table that claims every status line state, and a stale "B1-B26" over the grown acc table (#406, judge_ux round 1, usability)
The note added summary 8 and rows B28-B35, and its edit list was applied verbatim, but two neighbours it never listed
stayed stale. `quiz.md:195` promises the check bar after a quiz send "for every state of its status line" and
`:200-202` enumerates them as "empty, 1-3, 4, 5, 6, 7"; the table `:206-215` has no row for summary 8, so a quiz
send while the line holds "Проверка не началась: окружение перезапускается" (reachable: B32 in this tab, then a send)
has no rule for #36 (substance). acc `:936` still heads the background-changes table "`checks.md` B1-B26" and lists
the focus targets as "Проверить", the row's button, the dialog and the quiz, while the table now holds B28-B35 and
B29 moves focus to the Проверки heading (wording; AC6 and `ia.md:323` were moved to B1-B35 by A13 and I7).
Rule: When a design adds a value to a closed set (a summary, a B row), grep every table and sentence keyed on that set
("every state", "summaries 1-7", "B1-B26", the per-state tables of other flows) and list each as an edit item.

### 2026-12-07: The note widened "B1-B26" to "B1-B35" in two places and missed the third, above the table it grows (#406, judge_ux round 1, consistency)
I7 (`ia.md:320`) and A13 (AC6, acc `:1774`) change the range "B1-B26" to "B1-B35", and A8 inserts rows B28-B35
into the acceptance binding table, but that table's own bullet heading, acc `:936` (`:936` on eff83a7 too),
"**Background changes and focus (`checks.md` B1-B26, `ia.md` R2).**", is in no edit, so after the faithful apply
the heading names B1-B26 over a table that holds B28-B35. The section 7 sweeps grepped the new ids, not the old
range label. Wording defect; the product-designer applied the note exactly (byte-for-byte reconstruction).
Rule: When an edit extends an id range ("B1-B26" -> "B1-B35"), grep `design/` for the old range string and list
every hit in the edit list or say why it stays.

### 2026-12-08: NV2 rewritten from "the catalog has none" to "no target page of this rule has a loading state" (#336, judge_design round 1, accessibility)
The #336 edit to `ia.md` NV2 dropped the arrival-frame option "or its own loading state where that page has one" and
wrote "The arrival frame shows whatever the target page renders first: its content or its error state; no target page
of this rule has a loading state". The decision was only about the catalog, but the sentence now asserts a fact
about every NV2 target. The lesson, an NV2 target, renders part-level loading states with `aria-busy` in its first
frame: the Квиз panel's Skeletons and `aria-busy` on a `?tab=quiz` arrival when #36 loads the quiz on the client
(`quiz.md` "Loading"; lesson acceptance "from #36 the quiz loading state does"), the Терминал panel `aria-busy` until
attached (`lesson-environment.md` F8.2) and "Загружаем редактор" with `aria-busy` (F12.2). A test author or dev who
reads NV2 literally either treats those busy states as violations at arrival or drops them. Widening one page's
decision into an all-pages statement put a wrong fact into a normative rule.
Rule: When a design removes one page's state from a rule shared by several pages, change only that page's clause, and
grep the other target pages for the same kind of state (`aria-busy`, Skeleton, "Загружаем") before writing "no page".

### 2026-12-08: Round 2 qualified NV2 to "page-level" but left catalog AC23's "the lesson having no loading state" (#336, judge_design round 2, consistency)
Round 2 fixed NV2 by saying the lesson has no page-level loading state and keeps the part-level ones of its quiz,
terminal and editor panels. Catalog acceptance AC23 (`design/pages/catalog/acceptance.md:366`), in a file this task
edits, still gives the hold window's premise as "the lesson having no loading state", which the lesson acceptance's
own "the quiz loading state" (lines 432, 465-466) and NV2's new text contradict. The round-1 sweep row "left: lesson
target, unaffected" was decided under the round-1 premise and not re-read after the premise changed.
Rule: When a fix narrows a term (here "loading state" to "page-level loading state"), re-grep every sentence that uses
the old term for any page the fix names, and re-decide each sweep row that was left under the old wording.

### 2026-12-08: Round 2 said "page-level" reuses R2's sense without reading R2's rows (#336, judge_design round 2, usability)
The round-2 note in `plans/336-catalog-loading-design.md` says "page-level loading state" reuses R2's "page-level
retry table". That table's rows include retries of parts of the lesson (text load error, check state, attempt
history, quiz load error, `ia.md:362-365`), so in R2 "page-level" means "a page's own retry, not a status-bar
action", and the quiz Skeletons after its "Повторить" belong to a page-level retry. NV2 uses "page-level" for "the
whole page, not a part", the sense of "page-level alert" (`lesson-environment.md:35`). NV2 names the parts itself, so
nothing is built wrong, but the justification was false and the same sweep missed catalog AC23 (entry above).
Rule: Before writing that a qualifier "reuses" an existing sense, read every row or sentence that carries that sense
and check that your new boundary falls in the same place.

### 2026-12-14: A press was "answered" by an R1 reason, which is never live (#444, judge_design round 1, accessibility)
B35 and "Live regions" (`checks.md:338`, `:456`) say that a press of "Проверить" answered 401 while F2's alert already
shows is answered by the new reason "Сначала войдите снова". R1 keeps reasons out of every live region and focus stays
on the button, so a screen reader user presses and hears nothing: the only new text that reports the result of the press
is a status message with no role (WCAG 4.1.3). The design found the case (Q1), rejected a re-set because it "would
replace" the link "Войти снова", and did not look at `quiz.md:560-568`, which re-sets only the Alert's title for an equal text.
Rule: For every "X answers the press", name the live container or the focus move that says it, also when the message is
already on screen; a disabled reason is never the answer. Before accepting silence, grep the flows for an equal-text re-set.

### 2026-12-14: A central 401 rule whose stated range leaves out a row it must override (#444, judge_design round 1, usability)
B35 says that "fails" in B28-B34 never means a 401, but B13 (`checks.md:434`), outside that range, still says "if that read
fails: B30, summary 1 stays". That is issue case 1, where B35 sets summary 3. The design's sweep marked B13 "still true:
'fails' excludes a 401". The new Live regions sentence ("A press answered 401 sets no text of its own", `checks.md:338`) is
also false for "Переподключиться", whose 401 sets summary 3. The planned AC115 (f) says that coming back to the tab "makes
no request", although the idle watcher may read then (`apps/web/lib/environment/idle.ts:103-108`), so the check can go red
on a correct bar.
Rule: When one row overrides others by a range, check every row the sweep calls "covered" against that range. Name the
control and the component in each new "a press" or "no request" sentence, and test it against every member of the case table.

### 2026-12-14: Three of four sibling rows got the 401 pointer, the fourth kept the old outcome (#444, judge_design round 1, consistency)
B14, B17 and B19 (`checks.md:435`, `:438`, `:440`) say "a 401: B35" beside their read. B13 (`:434`), the same kind of row,
still says "if that read fails: B30, summary 1 stays", and B35's range "B28-B34" does not reach it. It is issue case 1.
The design also keeps `acceptance.md:341` ("No state is drawn" for B28-B35) while its own items 8 and 11 draw B35's end state.
Rule: When a pointer is added to one row of a group, add it to every row of the group that states an outcome for the same
request; when a state becomes drawn, grep the page notes for "not drawn" and "No state is drawn" and edit every copy.

### 2026-12-14: "Ignores every later press" in the cell that keeps an enabled button (#444, judge_design round 2, usability)
B35 (`checks.md:456`) says the bar "ignores every later press ... until the page is loaded again", and the same cell says
"Открыть результаты" stays if shown; R1 (`ia.md:187`) offers it as a way on, and the app's button still works after a 401
(`check-bar-panel.tsx:182`, `:233-236`). Only the machine ignores its inputs, not the whole bar. The round-1 rule "name the
control in each new 'a press' sentence" was applied to the sentences round 1 named, not to this one. The planned AC115 (f)
also marks the "Повторить" clauses "expected to fail until FU38", while FU38 excludes "Повторить" (#424, #425), so the check
stays red on a correct FU38 build; the same marker covers "a visibility re-read leaves the alert untouched", which holds today.
Rule: For every "ignores", "every press" or "until FU<n>" a task adds, list the controls (or clauses) it covers and tick each
against what stays enabled in the same row and against the follow-up's own scope and "Not here" list.

### 2026-12-08: R6 said every lesson with no counted check is in its module's caption (#352, judge_design round 1, usability)
The new R6 sentence (`ia.md:580-582`) reads "from #34 its module's row includes it in the module row caption" with no
condition. The caption shows only on a row in the count form (C at least 1); a module with visible lessons and no
counted lesson shows "Доступен" with no caption (`progress.md` "When it shows", AC99), which the same diff writes into
the module status set at `ia.md:87` ("no count, no bar and no caption"). So R6, the one place that says what such a
lesson shows, is false for #147 state 2 and contradicts a row edited in the same task.
Rule: When a register sentence names where an element shows, carry over every condition of the flow's "When it shows"
list (form, count, release) or point to it; check it against each state the flow excludes.

### 2026-12-14: AC68's restated hold does not say which prefetch of `/` is held (#350, judge_design round 1, usability)
E1 drops "(the #270 spike method)" and keeps "prefetch of `/`". Next's `Link` sends two: the route tree (`/_tree`) and the
full prefetch. The e2e ends or holds only the full one (`held-navigation.ts:27-37`); the design says so in its section 4,
not in the text it edits. A test that holds both passes on the build before #334 (its research: `held`, 2/2 pass), so a
developer building from AC68 alone can get a test that cannot catch the defect. Section 4 still says "Difference: none".
Rule: When an acceptance check is restated to match a test, carry over the test's selector of the thing it acts on (which
request, which element), and try each other reading against the build the check must fail on.

### 2026-12-15: The new LD1 Why states a pre-#334 state as current and repeats #302's refuted source premise as fact (#450, judge_design round 1, usability)
The task was to bring LD1's Why in line with main. The new cell says "since #309 that state is an empty `main`" with no end
bound, but that state was measured on 1b301ec, the build before #334, and #334's shipped shape (V3) showed the loading state
in the early case (7/7). So a sentence written to describe main describes the build before it. The same cell keeps "per the
Next 16.4.3 source a prefetch entry expires after 5 min, only hover or touch renews it" as a source fact. #334 section 2 lists
viewport entry and `pingVisibleLinks` (after a router state change and after a cache invalidation) as triggers too, and the
cell's own next sentence says a "Повторить" starts a new prefetch. The research proposal had the safe form ("focus does not
renew it") and an end bound; the design dropped both.
Rule: In a "make it match main" edit, give every measured state the build it was seen on and its end ("until #334"), and
when a sentence reports an earlier task's premise, word the premise so it stays true against the newer measurement.

### 2026-12-15: The new LD1 Why names the early case by "a prefetch of `/`", not AC68's "page prefetch" (#450, judge_design round 1, consistency)
The new cell says the early case is "a press while a prefetch of `/` is in flight" and "the link's prefetch of `/` is in
flight". AC68 (dashboard acceptance:818-823) defines the "page prefetch" and says the route tree request is not held, and
FU30 "Settled by #334" writes "the page prefetch of `/` (AC68 defines it)" for the same condition. #334 measured the
difference (334R section 1): with every prefetch held, the `/_tree` one included, the loading state came (2/2), so only
the full (page) prefetch in flight makes the early case. The #350 entry above is the same mistake in AC68. The cell also
uses "trial build V1", a name no file in design/ defines, and cites "#334 research" with no section while its sibling
cites carry one.
Rule: When a "match main" edit copies the issue's summary, replace its terms with the ones design/ already defines for
the same thing (grep the term in acceptance and the FU notes), and give every research cite its section.

### 2026-12-15: #456 restored one-shot notes after a 401 and named the press's own request as a no-press 401 (judge_design round 1, usability)
B37/B38 and A456-2 say the status bar returns to the pre-press text "notes included" and announce it as a status change.
Before a restart or reset that text can carry "Рабочая папка сброшена" or the recreated note, which F11.4 and F10 keep only
until the next status change and A108-9 ties to a reset that finished. After "Сбросить" answered 401 the learner hears
"Рабочая папка сброшена" right after a press that reset nothing. Separately, R2's list of 401s that answer no press
names "the terminal's ticket", while B38 gives the terminal ticket as the request of "Переподключиться", "Открыть здесь"
and "Открыть новый сеанс" (machine.ts act() -> #openTerminal), so the rule excludes what its own row includes.
Rule: When a design restores an earlier text, list each note that text can hold and check its own lifetime rule; and
name a request that "answers no press" by its trigger (renewal, reconnect timer), never by an endpoint a press also uses.

### 2026-12-15: #456 put a polite status change and an assertive alert in the same answer without saying which one is heard, and left the terminal's state during a pending restart undefined (judge_design round 1, accessibility)
B37/B38 and A456-2 make one 401 produce two live messages: the status bar's change back to the pre-press text (the
`role="status"` span in status-bar.tsx) and F2's alert, shown or emptied and set again one frame later (the
`role="alert"` `aria-live="assertive"` container in notifications.tsx). The flows say the change "is announced" and the
alert comes "after it", but no mechanism orders them, and an assertive message one frame after a polite one can cut it
(VoiceOver, JAWS). Until #456 no flow set both at once: B35 lets the status line answer instead of the re-set. Separately,
A456-3 keeps the terminal connection open while a restart or reset call is pending, where the old flow dropped it and
F8.2 made the panel `aria-busy` with the cursor hidden and keys dropped; the flows do not say what the Терминал panel
is (busy, cursor, keys sent or dropped) between the press and the answer, nor what it goes back to after the 401.
Rule: When one event sets two live containers, state the order, the gap, and which text may be lost and why that is
acceptable; and when a decision keeps something alive through a pending call, state its AT state (busy, cursor, input)
for the pending window and after each answer.

### 2026-12-15: One rule in R2, but its exclusions and exception read against its own rows (#456, judge_design round 1, consistency)
The new R2 "A press answered 401" lists "the terminal's ticket" among 401s that answer no press, while its row B38 names
the terminal ticket as the request of "Переподключиться", "Открыть здесь" and "Открыть новый сеанс" (FU38 and the plan
say "own" / "on its own"; R2 dropped it). Its one exception is "a row that names another live text answering the press",
and rows B37/B38 name such a text ("announced as a status change") without saying the alert is still set again, which
only A456-2 says. B36-B38 continue checks.md's B1-B35 series in another file with no note in checks.md, and B38 restores
the pre-press reason of "Проверить" without saying "К окружению" comes back, a check-bar control change that checks.md
"Background changes and focus" claims to list in full. FU39 cites `#releaseConnection` at machine.ts:564; it is :562.
Rule: After writing a rule with an exclusion list and an exception, read every row of its own table against both and
use the same qualifier wherever the same request is named; an id series continued in another file gets a pointer where
the series lives; a row that brings back an earlier reason also says what that reason's "Also offered" control does.

### 2026-12-15: auth.md F2 pointer lists four presses while R2 binds the re-set for more (#456, judge_design round 2, consistency)
The new auth.md F2 error-state bullet names the presses whose 401 announces the alert again as "Проверить", "Отправить
ответы", a "Действия" item and a status bar action, with no "for example". ia.md R2 "A press answered 401" binds the
re-set now also for "Повторить" of the check-state error (row B35), "Продолжить работу" (F10.2, which sits in
"Уведомления" next to the alert and which lesson-environment.md F10 error states says is answered by the re-set), the
quiz load "Повторить", the mentor controls and the history "Повторить". The bullet also says "the control shows what its
row says", while "Продолжить работу" has no row and is gone at the press. Read alone, F2 gives a narrower rule than R2.
Rule: A pointer to "the one rule" either lists every case that rule binds or says it gives examples ("for example ...;
the full list: R2"); never a bare list shorter than the rule it points to.

### 2026-12-15: The pointer summary in auth.md F2 dropped R2's B35 exception (#456, judge_design round 2, usability)
Round 2 limited R2 "A press answered 401" to one exception (B35: a new check bar status text, summary 3 when a run
is followed, answers the press instead of the alert's re-set), but the summary of the same rule in `auth.md` F2 error
states and its keyboard path still says, with no qualifier, that a press of "Проверить" answered 401 while the alert
shows announces the alert again, and that "a 401 that answers no press changes nothing" (B35's background reads
still disable "Проверить", F9 still enters session expired). A dev reading F2 builds the re-set on top of summary 3,
the two-live-texts cut A1 was about.
Rule: When a rule gets an exception or a narrowed qualifier, grep every file that summarises it (`rg "A press
answered 401"`) and carry the exception into each summary, or make the summary a bare pointer with no claim.

### 2026-12-15: "Back to the state before the press" described for one pre-press state and two outcomes (#456, judge_design round 2, accessibility)
A456-3 and FU39 item 2 send the Терминал panel and the status bar back to "the state it had before the press" on a
401 and spell that state as "not aria-busy, the cursor shown, keys reach the shell". The "Действия" items are enabled
whenever `isEnvironmentRunning` holds (state.ts:44-58): connecting (already busy), reconnecting, taken-over,
shell-exited and reconnect-failed too, where none of that list is true. The design also keeps the connection open
through the call, so it can attach, drop, be taken over or finish a reconnect while the call is pending, and the
pre-press text announced after the alert would then be false. The new busy window was given exits for the 401 and
for success only; the 409 refusal (machine.ts:566-571, B7) and a start failure leave it unspecified.
Rule: When a design restores "the state before" a pending action, enumerate every state the action is enabled in and
every event the kept resources can deliver during the wait, restore the current state, not a snapshot, and give a new
busy state an exit for every outcome of the call.

### 2026-12-15: Acceptance note restated the B29 baseline condition with the run as subject (#472, judge_ux round 1, consistency)
The design table put one phrase at checks.md :365, B29 and acceptance.md :936: "the page follows a run whose end it
has not shown". acceptance.md :936 instead says "a run this page follows has not shown its end", which makes the run
the one that shows, reads as "the run has not ended" and contradicts the "does not find it going" right after it;
the same sentence then says "every run whose end it shows" with the page as subject. AC115 (f) also said the one
R2 rule two ways: "own request ... also when" for "Проверить", "own read ... also after" for "Повторить".
Rule: When the design table lists one claim at several places, paste the exact phrase into each place and diff the
added lines against it; one rule in one AC is written with one set of words (R2's "own request", "also when").

### 2026-12-15: New pages added to ia.md lists, but not the lists in auth.md and the inventory's Flows column (#223, judge_design round 1, consistency)
#223 changed the top-bar rule to "every page except sign-in, sign-up and reset-password" and added an account-page
"Выйти", but auth.md F3 Entry still says "any page except sign-in" and names only the user menu. F26.1 happens in
the user menu on every top-bar page, as F3 does, yet the inventory lists F3 for dashboard, catalog, lesson and
not-found and F26 for none of them, against the column's own rule ("every flow whose Entry line or steps happen
on the page"). auth.md also dropped the seed-hint empty state ("Empty states: none") while ia.md keeps the
string "until the accounts build", so the string has no condition anywhere.
Rule: When a task adds a page or an entry, grep every "except <page>" / "every page" sentence and every Flows cell
of the inventory for the flow that already shares the entry (F3 for the user menu), and update them in one pass;
a string kept "until" a release keeps its trigger in the flow file under the same release marker.

### 2026-12-17: #517 split the quiz into views but kept rules written for one page (#517, judge_design round 1, usability)
quiz.md "Error summary and per-question messages" still says un-answering adds a link "while the summary is shown"
and that nothing shows after the summary is removed, but since #517 options and summary are never in one view and
the pre-send summary has its own live "Без ответа: U" list. The send error is still "right before the button" and
"the next Tab reaches Отправить ответы", yet "Назад" now sits between them. Loading replaces items 3-8 but the new
item 9 (navigator) needs Q. After a failed attempt the summary "stays" so the learner can "pick a question from
it", but with every question answered and flags cleared it lists nothing, next to a one-press re-send. At zero the
timer only reads "Время вышло" with no word on whether sending still counts. "Отметить для проверки" reuses
"проверка", which ia.md's glossary reserves for a run.
Rule: When a change splits one view into several or inserts a control, re-read every unchanged rule that says
"shown", "right before", "next Tab" or "items N-M" and every glossary row for the new words, and for each new state
(failed attempt, time out, blocked send) write the one next step the learner sees on screen.

### 2026-12-17: #517 scope table names looks but not the pieces behind them, and a new label reuses a reserved word (#517, judge_design round 1, consistency)
The component table of `plans/517-quiz-visual-design.md` gives the timer only its warning look, while the
inventory already has `.timer` (`role="timer"`, muted, elapsed time) and quiz.md wants a countdown in plain text
whose warning words are not muted, so the author must guess between reusing it and a second clock look. The
navigator and the flag need answered / unanswered / flagged shapes "by shape or icon", and `.status-icon` has none
of them; the table says "looks" with no piece. "Отметить для проверки" puts "проверка" in a third sense, though
the ia.md glossary gives that word to the check and the run, and the quiz itself is a check.
Rule: Every element the flow draws gets a row in the component table: an existing class (with the variant it
needs and why its current rules fit) or a new piece with its reason; every icon or shape the flow requires names
its source. Grep each new label's words in the ia.md glossary before using them.

### 2026-12-17: Round-2 fixes of #517 added strings that reuse glossary words in another sense (judge_design round 2, consistency)
The summary line "Ответы сохранены. ..." (quiz.md:320, :411, :196) states the same fact that the failed result
block right above it says as "Ответы остались выбранными" (quiz.md:219), and "сохранены" is the glossary's word
for persisted files ("Файлы в рабочей папке сохранены"), while these answers live only in sessionStorage. The
timer line "Попытка не закрыта: ..." (quiz.md:227, ia.md:126) gives "закрыта" to an attempt, though ia.md:52 keeps
"closed" for a check whose attempts are exhausted, and the quiz check row shows "Закрыта: не пройдено". The flow
noted the "Время вышло" collision but not these two.
Rule: A fix that adds copy greps each word of the new string in ia.md Vocabulary and in the copy shown in the same
view at the same time; one fact in one view has one wording, and a glossary word keeps its one concept.

### 2026-12-17: A progressbar specified with no accessible name, after a round-1 note asked for one (#517, judge_design round 2, accessibility)
`design/flows/quiz.md:291` gives the progress bar `role="progressbar"` and `aria-valuetext`, but no name. ARIA 1.2
requires a name on `progressbar`, axe reports it as `aria-progressbar-name` (serious), and WCAG 4.1.2 fails. The
score bar and the domain bars in the same file are `aria-hidden="true"` because their line says every number; the
progress bar, whose line "Отвечено D из Q" also says every number, got neither treatment. The round-1 note named
exactly this and the revision did not touch the line.
Rule: Every element given a role states its accessible name source, or is `aria-hidden="true"` with the reason;
every judge note in a round gets a fix or a written reason in the next revision.

### 2026-12-17: New quiz controls left out of the notice "Removed while focused" rule (#517, judge_design round 2, usability)
#517 added "Назад", "Далее"/"К отправке", "К вопросу 1", the navigator, "Отметить вопрос", the review switch and
"Ответ и пояснение", each with its own focus rule (quiz.md:332-336, 866-870). The unchanged quiz notice rule
(quiz.md:761-768, table rows :880-881) still enumerates only the #36 targets, so a Safari press on "Далее" with
focus on "Открыть квиз" either falls to "any other trigger" (focus to the result block, above the new question)
or focuses "Далее" by script, which on question Q is gone after the view change.
Rule: When a flow adds a control with its own focus rule, grep every existing rule that enumerates focus targets
or press targets in the same panel and extend it or state which rule wins.

### 2026-12-22: #525 added a quiz mode with no summary view but kept "every other rule holds", and left top-bar "Главная" ways-on (judge_design round 1, usability)
quiz.md:17-29 adds the ordinary mode (no pre-send summary, send on question Q) and then says "Every other rule of
this file holds on the quiz step". The Sending lock (quiz.md:364-369: "a send is pressed in the summary", so no send
finds "Далее" rendered) and "Which view shows" (:371-378: every answer finds the summary shown, the summary stays
under a failed result) are written for the summary view only, so in ordinary mode nobody says what "Предыдущий
вопрос" does during a send or what view sits under the failed result. A525-8 moves "Главная" out of the header,
but ES9 (ia.md:1199), the not-found row (ia.md:1393), the Navigation model top-bar bullet (ia.md:1303-1311) and
quiz.md F15.6 (:223) still send the learner to "Главная in the top bar", while frame-and-steps.md claims every
superseded statement carries a pointer. The module's progress got two strings: "Пройдено уроков: N из M" in the
rail (A525-10) and "N из M уроков" in the dashboard program (A525-14).
Rule: When a decision removes a view or a control, grep its name ("summary", "Главная", "top bar") across
design/flows and rewrite or point every sentence that assumes it; an umbrella "every other rule holds" is allowed
only after each rule that names the removed piece has been checked. One figure gets one string on every page.

### 2026-12-22: #525 flows gave new overlays, bars and navigations no focus, name or time-limit rule (judge_design round 1, accessibility)
frame-and-steps.md adds a second Sheet ("Уроки модуля", A525-10) with no open focus, Esc return, name or `F6`
rule (R3 "From #525" names only the "Меню" Sheet), and never says where focus is after "Далее", a rail step link
or a Sheet link navigates: NV6 keeps focus on an element that stays, so whether the rail persists across steps
decides between `body` and a focused "Далее" that now points one step further. The ordinary quiz mode puts the
error summary in the question view, which quiz.md:543 and :905 call impossible, the new thin bar has no
semantics, the gated "Далее" has no rule for the send that opens the gate, F36 drops the 2.2.1 idle warning on
the theory and quiz steps that the one-page lesson used to show, and the new my-courses page has one way.
Rule: For every new overlay, bar, page and navigation source in a flow delta, state focus in and out, the name,
the `F6` and NV6 outcome, the 2.4.5 ways and every time limit that now runs while the learner is elsewhere.

### 2026-12-22: #525 restated its own decisions in several files with different content, and its system work list missed implied changes (judge_design round 1, consistency)
One decision, several copies that disagree: the attempt link of a lesson with no practice step is "with no
`attempt`" (ia.md:1346-1347, progress.md:56), "`attempt` ignored" (frame-and-steps.md:480-481) and "row 7 also"
(frame-and-steps.md:526), whose Shown cell still names the Теория tab; A525-6 says the exam screen is "unchanged
except the renames" while F35.2, quiz.md and the Superseded table stack its navigator, and quiz.md cites A525-6 for
that; A525-16 keeps "около N мин" "on the theory step only" while A525-15 and F32.1 show it; checks.md cites
A525-17 for a rule A525-17 does not hold; A218-3 and the "Top bar by release" rule ("never a variant of its own")
contradict A525-8 with no pointer and no Superseded row. The ui-designer list named the Dark-mode first bullet only,
not the "App" bullet (light first paint on a dark OS), the Top bar rules, the two breakpoints, a Table for
my-courses or the shadcn name of each planned component.
Rule: Before handing over, grep every A<n>-id and every quoted label of the delta across design/flows and compare
each copy's content with the decision, and walk design/system/README.md section by section against every decision
that changes a drawn part, listing each section that changes in the work list with its shadcn name.

### 2026-12-22: "Focus after a step change" left "Пройти квиз" with its old in-page focus move (#525, judge_design round 2, accessibility)
The fix round classified every arrival after a step-page navigation in `frame-and-steps.md` "Focus after a
step change" (:238-251), but "Пройти квиз" in the Проверки quiz check row, which from #525 is a link from the
practice step to the quiz step (quiz.md:29-30, ia.md:197, F35 Entry :429-430), is in neither list. quiz.md:932-933
and the Focus targets row :960 still say it "selects the Квиз tab, sets `?tab=quiz` and moves focus to the panel
heading h2", a tab and a heading the quiz step does not have, with no #525 pointer and no Superseded row, while
"every other arrival keeps NV6" (no move, `body`) and NV6 (ia.md:1183) forbids a move no rule names. Dev gets
three answers for one press.
Rule: When a decision turns an in-page control into a link to another page, grep its label across design/flows
and give every rule that names its focus target (Focus targets rows, Loading, notice rows) a pointer to the new
arrival rule, and put the control by name in that arrival rule.

### 2026-12-22: #525 fix round widened the idle warning and the attempt link without walking the next step of each (judge_design round 2, usability)
D7 put the idle warning on the theory and quiz steps (frame-and-steps.md:505-512, lesson-environment.md:471-472,
A108-8), but F10.3 (lesson-environment.md:437-439) and R2 item 5 (ia.md:405-406, :427-429) still say what happens
at the stop only through the status bar and its "Запустить снова", which those steps do not render: the warning
vanishes with no state and no focus target. D12's "the row links its quiz step" (ia.md:1370-1371, progress.md:96-99)
was applied to F18.3's own case, a lesson that lost its counted check in a deploy; for a lesson with no practice
step that check is its quiz, so the link opens a step the lesson no longer has (not-found, A525-2). The rail's lesson
links got a focus rule ("Focus after a step change") but no target, while F37.2 says the bare URL moves no focus.
Rule: When a fix widens where a state shows or where a link points, walk the next step of that flow (the stop after
the warning, the page the link lands on) on every page and lesson shape the widening adds, including the edge case
the sentence itself names.

### 2026-12-22: #525 fix round unified the course and module lines against the new text, not against what the dashboard ships (judge_design round 2, consistency)
D1 asked for one string and one empty-case rule per figure. "Module and course lines" (frame-and-steps.md:202-224)
gives the course line "Пройдено уроков: 0 из M" before any pass and makes both bars `aria-hidden="true"`, while the
shipped dashboard reads "Пока нет пройденных уроков" (progress.md:135, ia.md:129, dashboard AC3) and carries the bars
as named progressbars with `aria-valuetext` (progress.md:164, dashboard acceptance:116); neither has a pointer or a
Superseded row. The module line shows the caption alone for a module with no counted lesson, against progress.md:189-194
("shown exactly when ... C at least 1", "not on a "Доступен" row"), also unpointed. In quiz.md the ordinary-mode lock
(:42-45) left out "Пройти заново", which sits on the view where the re-send is pressed, and the new marker on the exam
"Pre-send summary" (:379) scopes to exam mode a paragraph that still holds "К вопросу 1", which A525-7 moved out of it.
Rule: When a decision says "one string" or "one rule", grep the shipped flows and page acceptance for every form of
that figure (empty case, first run, ARIA role) and every "exactly"/"only" rule about it, and point or keep each one;
when scoping an old paragraph to one mode, re-read it for the renames and moves the new decisions already made.

### 2026-12-22: #525 system-change list walked the README for the frame but not for the quiz renames (judge_design round 2, consistency)
plans/525-learner-ui-design.md:57-84 lists README sections by line, but not the exam screen markup and footer rules
that still carry "Назад", "Далее" and "К вопросу 1" in `.quiz-summary-retry` (README.md:763-764, :803-804, :857-861),
which A525-7 renames and moves into the result block, nor the inventory rows that lose `account` with its "Мои курсы"
section (Progress, Item, Card; account acceptance:52).
Rule: Build the system-change list by grepping the README for every label, class and slug a decision renames, moves
or removes, not only by walking the sections the new components touch.

### 2026-12-22: #536 change list missed three "the course name is a link" statements (#536, judge_design round 1, consistency)
Item 1 makes the my-courses "Курс" cell plain text for a course that cannot be read. The design file grepped
"course link" and "a link to each" but not "as a link" or "name link", so three absolute statements of the old rule
were neither changed, listed for the author phase nor kept with a reason: `design/system/README.md:953-954` ("a row
holds the course name as a link"), `design/system/components.html:346` ("the course name a link (500)") and
`design/pages/my-courses/acceptance.md:39-41` Layout ("each row a course name link"). Item 4 also adds Skeletons to
the dashboard notes without adding Skeleton to the dashboard Components table (`dashboard/acceptance.md:66-78`).
Rule: For each changed rule, grep its phrasing variants (noun and verb forms: "a link", "as a link", "name link",
"link to") across flows, README, components.html and every in-scope acceptance note, and when a decision brings a
shadcn component onto a page, add it to that page's Components table.

### 2026-12-22: #536 added a no-Card dashboard state but left F32's F6 landing on "the Card button" (#536, judge_design round 1, accessibility)
Item 2 wrote "no Card" into F32 empty states (`frame-and-steps.md:424-426`) and item 4 a loading state with nothing
focusable, but the F32 keyboard path three lines below (`frame-and-steps.md:430-431`) still says `F6` to `main` lands
on "the Card button (or "Повторить")", and the change list gives no author-phase edit to the dashboard `F6` line
(`dashboard/acceptance.md:111-113`) for the no-counted course, where the app lands on "Мои курсы" (the course summary
link, `page.tsx:150`). The flow and the notes now contradict the built focus target.
Rule: When a delta adds or names a state, re-read the same flow's Keyboard path and the page's `F6` line and state the
landing for that state, from the app's DOM order.

### 2026-12-22: #536 round 2 swept "Card button" but left dashboard AC10 and AC4 assuming a Card (#536, judge_design round 2, consistency)
The round 2 sweep lists "Card button" as a searched phrase and says every hit is changed, listed or kept, yet
`dashboard/acceptance.md:177` AC10 ("Tab reaches the Card button, "Мои курсы" and every lesson line") is in none of
the three. The Interactions Tab line it points at now says "(when a Card shows)", so AC10, the line a tester runs,
fails a correct app in item 2's own no-Card state. AC4 (`:166-167`, "exactly one line carries "Следующий урок", the
Card's lesson") states the same Card-always rule for the program.
Rule: A sweep that claims "each hit is changed, listed or kept" pastes its grep output with a disposition per hit;
acceptance checks (AC lines) are read with the rule they summarize.

### 2026-12-22: #536 fixed the per-state F6 landing for F32 but not for F31, and cited a retry the app lacks (#536, judge_design round 2, usability)
Round 1 accessibility asked for the `F6` landing per state on the dashboard. The fix did F32, but the F31 sentence
#536 itself added ("the first course link, or `main` itself when no row has a link") still sends the root error to
`main` while the page and its acceptance notes land on "Повторить". The new retry-outcome paragraph in `ia.md` also
says, "as built", that RO6 (the progress-error retry) moves focus to `main`, but the #525 dashboard has no progress
retry at all.
Rule: When a finding names a class of statement (per-state landing), apply it to every flow the task touched, and
check every control a sentence cites "as built" against the rendered component before writing it.

### 2026-12-22: #555 added an element to the quiz panel but did not list the panel's DOM-order copies (#555, judge_design round 1, consistency)
Design 1.4 puts the pre-send note in `.quiz-intro` after `.quiz-header`, and section 3 updates the lesson-quiz Layout
item 2. It leaves out the panel order's own source, `quiz.md` "Quiz panel, in DOM order" (items 3 and 4: header, then
result block), and the copies that cite it: README "Quiz panel" markup block (`.quiz-intro` with h2, status and header
only), the README sentence "`.quiz-intro` keeps the heading and the header `space-2` apart", and the proto.css
composition comment that lists the parts of `.quiz-intro`. Dev would then read two panel orders.
Rule: When a design adds or moves an element, grep every DOM-order list, markup block and layout comment of that
container (`rg -n '<container class>|in DOM order'`) and put each hit in the file list.

### 2026-12-22: #134 argued "Проверки завершены" is not false by one sense of "проверка" while the same line uses the other (#134, judge_design round 1, usability)
D1 kept "Проверки завершены" beside an open quiz because "the check bar's own word "проверка" is a run". ia.md:52-53
give "проверка" both senses, and the status line shown in that very state uses the check sense in the plural
("Пройдено: 0 из 2. Закрытых проверок: 1", ia.md:105), so the learner reads "the checks are done" next to a count that
shows one open, under a tab "Проверки" that lists the quiz row open. C1 also carried checks.md's "the results are the
only next step" into the case where the quiz is the next step, and C7 left FU8's "would be false" beside "keeps" it.
Rule: Before arguing that a string is true, read it with every vocabulary sense of its words and against every other
string rendered in the same state; a pointer that applies old sentences to a new case re-reads each sentence's
"because" for that case.

### 2026-12-22: #134 sweep grepped "nothing to run" but not "nothing-to-run", and rewrote S12's gloss without a passed quiz (#134, judge_design round 1, consistency)
The sweep pattern `[Nn]othing (left )?to run` misses the hyphenated form. Because of that it missed ia.md:267-268 (R2: "the
one exception: the check bar status line in the nothing-to-run state (S3, ...)"), the twin of the register row C4 changed.
It also left unlisted hits of its own `6 or 5|5 or 6` pattern (lesson acceptance :141, :1045, :1244, :2144; progress.md
:348, :451). C1 rewrote S12's gloss ("every passed counted check spends tokens ... any other counted check is closed or is
a quiz") but still left out every S12 lesson whose quiz is passed. That is the usual S12: a quiz is counted, does not spend
tokens and never joins a run (`shipped-kinds.ts`), so the build's `isNothingToRun` covers it. The same paragraph says
"every check it can run is closed" right after defining the case as "closed or passed and spending tokens". C2/C3 bring
in "a lesson that is not `ready`", but ia.md:47 says new text uses "visible lesson" and a lesson that is not visible
does not exist for the learner. The same "Попытка A" row also stays unqualified in quiz.md:280 and ia.md:112.
C17 phrases its README exception as a general class ("a suffix whose separator is a space keeps `.sr-only`"), which
contradicts README:476's `<span class="sr-only-inline"> </span>` join.
Rule: Build the sweep pattern from every spelling of each changed term (spaces, hyphens, word order, "S3 or S12" / "S3;
S12"), and give every hit a disposition. Test each rewritten definition against the build's predicate, case by kind. Before
using a qualifier like "`ready` lesson", read its vocabulary row. Word an exception as the one instance, not as a class.

### 2026-12-23: #134 revision 2 sweep was line-based, so a reason string broken across lines was never listed (#134, judge_design round 2, usability)
The sweep ran `rg -n 'Проверки завершены|...'` one line at a time. `checks.md:314-315` breaks the string ("Проверки" /
"завершены") and says "Проверить" after an end text is `aria-disabled` with "Проверки завершены" when nothing is left to
run. That is exactly the state after the run that closes the last run check while the quiz is open, where C1 says the
quiz-open reason applies. The line is in neither the sweep table nor C1's pointer parenthesis (B2, B10, B29, B31, B35,
"Live regions", F13 error and empty states), so a reader of "Check bar status line" gets the old reason.
Rule: Run every string sweep also with a multiline pattern (`rg -U 'Проверки\s*\n\s*завершены'`), because prose wraps
inside quoted UI strings, and list each wrapped hit in the sweep and in any pointer that enumerates places.

### 2026-12-23: #134 revision 2 reworded a phrase that another file quotes verbatim (#134, judge_design round 2, consistency)
C9 rewrites `ia.md:243` from "never acts later while the lesson's checks and the shipped kinds stay as they are" to
"never enable "Проверить" later ...", and C20 does the same at lesson acceptance :1541-1542. `checks.md:719-721` quotes
the old words in quotation marks as "R1's own sense of the reason", and it is in neither the change list nor the sweep,
so after the edit it quotes a sentence R1 no longer has. The same revision also brought in "run check" (C1's S12 item,
its F14.4 sentence, D2), a term defined nowhere in `design/`, in the very sentence a round-1 finding asked to make exact.
Rule: Before rewording a sentence, grep `design/` for its distinctive words in quotation marks; keep the wording or
list each quoting line. Use only terms `design/` already defines, or define the new one where it first appears.

### 2026-12-23: A focus definition keyed on the status word, and a reduced-motion reason the words do not give (#472, judge_design round 1, accessibility)
R1b defined "a newer result with no raw error" as "any word but "Сбой проверки, попытка не засчитана"". A passed
command check whose newer result is a runner error shows "Пройдено" with the sticky-pass note and keeps
"Подробности" (`check-row-view.ts` panelItems, checks.md:166), so B9/B14/B17/B31 read through R1b would remove the
button and move focus that the app leaves on it. I3 said the word next to `running` and `running-still` tells the
live run from the snapshot, but both carry "Идёт проверка" (progress.md A72-6, A72-8; the tab's ", идёт проверка").
Rule: Define a focus case by the data the app tests (result status and raw error), never by the status word, and
check every "the word tells them apart" claim against the actual copy of both places.

### 2026-12-23: "Until X" rules that hold on one path only (#472, judge_design round 1, usability)
O3 said a row left in "Идёт" keeps the word with its time stopped "until a read or a reconnect shows the run's
end". It also changes when the page follows another run (B7, B8: `machine.ts` #follow clears the rows for a new
id), the very path the same plan's R4 relies on, and its time runs again when the page follows the same run again
(rows-state.ts, the plan's own O2). R1a and AC25 said a newer runner error keeps "Подробности" and focus on it, but
on the usual path (a followed run) the button unmounts at the queued event (`check-row-view.ts` queued/running
panel is the counter only) and focus goes to the row button; only a read that brings the newer result directly
keeps it. R2 said the rows keep their words "until the run's first event" while the attach read (#takeRun) and
B31's read that finds a run going can change them first.
Rule: For every "until", "keeps" or "stays" sentence, list each machine transition that touches the thing (clear,
follow, takeRun, endRun, unmount) and either name it in the sentence or scope the sentence to the paths it holds on;
cross-check against the plan's other items.

### 2026-12-23: Copied the app's grid floor into proto.css without the wrap it depends on (#472)
The design moved `.check-row-trigger` to `minmax(7rem, 1fr)` "as the app" and gave the app's reason (with `1fr`
a long status word narrows the title to a letter per line). That effect and the fix both rest on the title's
`wrap-anywhere` (`check-rows.tsx:115`), which `.check-row-title` in `proto.css` does not have. With a fixed 7rem
floor and no wrap, a title word wider than 7rem (".claude/settings.json" in the lesson prototype) overflows into
the status column, and the new comment describes a prototype behaviour that cannot happen. The same rule also
gives the history rows (`.history-plain`) the floor, which the design did not mention.
Rule: When a design copies one app value into proto.css, copy every app property that value relies on (and name
every selector the rule shares), then read the stated reason against the prototype's own CSS.

### 2026-12-23: "Exactly" over a condition the app does not test, and a walk table that read a reason as a builder (#472, judge_design round 2, usability)
R4 defined the empty text as showing "exactly while the page holds no row of a run it follows" and the read's
data. The app tests any run row (`check-rows.tsx:47-50`, `attemptChecks.length === 0`), and before the bar mounts
the rows come from the load's running attempt with no run followed (`initial-view.ts:17`), the very case the same
plan's O1 describes; so for a lesson's first run R4 says the text shows where the app hides it. The walk table also
kept acc:2922 ("its reason and re-set are #458's, FU38") and ia.md:378's "In the app: FU38 (#458)" as "builder
names" while C3 says #560 and #499 built the reason, so both now contradict C3a and C3d.
Rule: A definition that says "exactly" copies the app's condition term by term and is read against every other
item of the same plan; a line kept in a walk table is re-read for each claim it makes, not only the one the item fixes.

### 2026-12-23: Repeated an app comment's width measure as a design fact without measuring it (#472, judge_design round 2, accessibility)
P1c wrote into README that 7rem "still leaves the longest status word room on the practice step at 320px",
citing the app's comment (check-rows.tsx:106-110, "needs about 52"). The longest word is "запускалась" in "Не
запускалась": 83.7px at text-sm in system-ui, measured in lesson-practice/prototype.html at 320px with P1a and
P1b applied. The row's content box is 220px, so 20 + 12 + 112 + 12 = 156 leaves 64px, and the word runs about
20px into the row's padding and 3px past the list border. The app has the same geometry and font stack.
Rule: A width or fit claim about 320px is measured in the prototype (with the edit applied) for the longest
value the element can hold, never copied from a code comment.

### 2026-12-23: #488 wrote the NV2 exception in the gate's terms and covered a traversal the gate never sees (#488, judge_design round 1, usability)
E1 starts the hold at "a client navigation ... (a link navigation, a traversal, a router push or replace)" and ends it
"until the new page commits". ia.md has no "commit" (the next sentence of the same cell says "arrival frame"), and v1
has no router push. ia.md's "traversal" also covers a Back to an entry a fragment link wrote (Known defects (#335) (i)).
Next's `handlePopState` returns there and the hook never runs, which research A3 says. Read literally, NV2 then holds
the lesson's environment calls forever on a page that stays: a dead end the code does not have. E2's cost also gave
the idle-host 55-140 ms as "that window", but the hold lasts as long as the page left stays (a held Back, or LD3's 1 s
in a handover).
Rule: State a rule that rests on a code mechanism in the file's own terms (page left, start, the page left's `main`
leaving the document). Walk every term through each case it covers, known defects included, and size a stated
window by the rule's own bound, not by the one measurement.

### 2026-12-23: #488 left a stop open to the tester's choice and named only some outcomes of the gate (#488, judge_design round 1, accessibility)
E6's FU30 stop fires "under one slow condition the dev task measures (CPU throttling or a slow network profile)" with
no rate, profile, hold or prefetch state in the design text. Under any network profile whose latency passes 100 ms the
build with no prefetch passes 100 ms by construction and the stop fires; under a mild CPU throttle it likely does not,
so the verdict is the tester's pick, not a measurement. In the same design E1 listed what a back-forward cache restore
shows for a parked start, restart, reset and terminal open but not for a parked "Продолжить работу" (the 2.2.1
extension), whose warning the next read shows again (`idle.ts:125-134`); E2 quoted #451's "55 to 140 ms on an idle
host" and dropped #488's "longer when the server or the browser is slow"; and ia.md:1166 still says a restore "is not
designed here" while E1 designs one.
Rule: A stop names every parameter that can flip its verdict (condition and rate, hold, arrivals, the comparison
build's state), and an exception lists the visible outcome of every gated call, the time-limit extension first.

### 2026-12-23: #488 wrote NV2's exception in code words and E6 out of step with the text around it (#488, judge_design round 1, consistency)
E1 opens NV2's exception with "a client navigation to another path (a link navigation, a traversal, a router push or
replace; ...) until the new page commits": ia.md's vocabulary row "navigation interval (#335)" and the press table
know only link navigations and traversals (v1 calls no `router.push`/`replace`, grep of `apps/web`), and "commits" and
"new page" are no ia.md terms (the section says "target page", "page left", "arrival frame"); E2 adds "a page that is
leaving". E6 names the post-#525 link places "(since #537)" while every other design file points them at
`frame-and-steps.md` A525-8, and says the decision "closes the known limit above" while the kept intro (`ia.md:1088`)
says the app "can still miss" LD3 and E3 says "Once the links ... send no page prefetch".
Rule: A new rule sentence uses only the terms of the section's vocabulary row; a place already defined by an id is
cited by that id; a decision whose code has not shipped is written in the same tense as the kept text around it.

### 2026-12-23: #488 round 2 ended NV2's hold only by a navigation, not by the in-page traversal that also ends it (#488, judge_design round 2, usability)
E1 ends the hold when the page left's `main` leaves or "a navigation back to the page left's path starts". ia.md
calls a Forward (or a second Back) to an entry of the page left during a held Back an in-page traversal, which "starts
no navigation" (`ia.md:1163-1164,1187-1188`), and NV5 keeps the page left shown. The router runs that Forward as a
traverse to the owner's path and the gate flushes (research A3), so the code sends the calls while the rule, read in
ia.md's terms, holds them forever on a page that stays: the round-1 dead end again, from the other side. The same
round's defect (i) clause said that once #372 ships "the clause names an empty set", while defect (ii), a Back the
router turns into a reload, stays (#372 design section 3), and E1 named the code's "environment region" where ia.md
says "environment panel". E2 sized a handover at LD3's 1 s while FU30's known limit, which E6 itself quotes (12 s),
can keep the page left longer until the dev task ships.
Rule: For every end of a hold, list every event that ends it in code (flush, drop, reject) and name each one in the
section's terms, in-page traversals included; check a "before and after #N" claim against what #N leaves undone.

### 2026-12-23: #488 round 2 bound the FU30 stop to the visual frame only and left its median's population open (#488, judge_design round 2, accessibility)
E6's stop takes its 4x CPU rate from LD5's Why, where #400 measured the route announcement at that rate, yet it
checks only the click to the first loading frame and LD3's 1 s, never LD5's announcement bound; FU30 "Settled by
#334" itself says the known limit misses LD3's 1 s "and with it LD1 and LD5's announcement bound", so a build
without the prefetch whose announcement comes late under 4x would not return to design. The stop also says "the
median" over "#449 item 3's arrivals" without saying per arrival or over which runs, while #449 item 3 gave one
median per arrival over AC68's matrix (36 and 24 runs): pooling the arrivals or taking a few runs can flip it.
Rule: A stop that guards a handover checks the sign without sight (LD5's announcement) next to the visual frame
it checks, and a statistic in a stop names its population (per arrival, which cases, how many repetitions).

### 2026-12-23: #488 round 2 sized E2's cost as "a press does not reach the service" while E1 keeps the check bar and quiz working (#488, judge_design round 2, consistency)
E2 (NV2 Why) says "Cost, accepted for #451: a press while the page left stays does not reach the service", but E1,
two sentences earlier in the same row, holds back only the lesson's environment calls and says "the check bar, the
quiz and the rest of the page work as before" (`check-bar.tsx`, `quiz/page.tsx` call no gate). Read alone, the Why
tells a tester that "Проверить" or a quiz answer pressed during a navigation is dropped. The sentence came from round
1 ("a press in that window") and survived the reword. Round 2 also kept E1's "a navigation back to the page left's
path starts", a phrase ia.md has no term for (the Forward it means is an in-page traversal, "no navigation"), and
"environment region" where ia.md says "environment panel".
Rule: A cost or reason sentence names the same set the rule sentence names (here "a press that makes one of these
calls"), and every noun phrase of a rule edit is checked against the section's terms list, not only the ones a judge
quoted.

### 2026-12-23: #488 round 3 widened FU30 stop 2's FU33 exemption to every miss main shares (#488, judge_design round 3, accessibility)
E6's new stop sends "a miss that main has in the same case" to FU33, "as stop 2 says". Stop 2 (`ia.md:1695-1698`)
exempts one case only: the announcement "Главная" missing after a client navigation from `/`, because the announcer
already holds it. Read as written, the parenthetical also covers a first loading frame past LD3's 1 s and an
announcement miss after a document load, which FU33 (route announcer titles) does not own, so a shared LD3 miss
under 4x would neither return to design nor reach an issue that fixes it. The Follow-up A body repeats it.
Rule: An exemption borrowed from another stop is quoted with that stop's own case and cause, and every miss outside
it keeps the stop's default (back to design).

### 2026-12-23: #488 round 3 named NV2's held calls "parked" in the rule and "held back" everywhere else (#488, judge_design round 3, consistency)
E1's NV2 Rule says the calls "are not sent" and then names them "a parked start, restart or reset", "a parked
terminal open" and "a parked "Продолжить работу"". "Parked" is the gate's code word (`parked`, `dropParked`) and no
design file defines or uses it, while E2 (NV2 Why) says "held back", E8 says "the calls NV2 holds back" and E7 puts
"a start that `ia.md` NV2 held back" into `lesson-environment.md`. E7's Because then claims ""Held back" is E1's
word, so the two files name the cause alike", which E1's applied text does not bear out. The word came from round 1
and survived three rounds of vocabulary fixes.
Rule: Before writing that two files "name it alike", grep the applied text of both for the word; one held-back set
gets one name in the rule, its Why and every pointing file, and a code identifier never names it.

### 2026-12-23: Round 4 narrowed the FU33 carve-out in one passage of three and widened it to "late" in another (#488, judge_design round 4, accessibility)
The round-3 finding said the E6 carve-out was wider than FU30 stop 2 (`ia.md:1695-1698`), whose only case is a missing
"Главная" after a client navigation from `/` because the announcer already holds "Главная". Revision 4 named that cause
in the adjustments bullet only. E6 says "if only the announcement misses", and E6's own bound "not within" covers a late
announcement too; Follow-up A says outright "A missing or late "Главная" ... is reported with FU33". FU33's defect
(`ia.md:1752-1762`) makes the announcement silent, never late, so a late "Главная" that main shares would go to FU33
from the stop and the dev brief while the bullet sends it back to design.
Rule: When a finding narrows a condition, write the narrowed condition once, word for word, in every passage that states
it (rule, rationale, issue draft), and check each word ("misses", "late") against the cited rule's own case.

### 2026-12-23: B35 kept "unless "Проверки завершены" holds" after #134 added the second nothing-to-run reason (#134, judge_design merge round, accessibility)
#134 added "Все проверки, кроме квиза, завершены" to R1 and wrote in `ia.md` that both nothing-to-run reasons win over
"Сначала войдите снова". The B35 row of `checks.md` (and its copies in `acceptance.md`, the B35 row and AC115 (f)) still
name only "Проверки завершены" as the exception, so in the third case a 401 with no run followed reads as giving
"Проверить" the description "Сначала войдите снова", against R1's order. The gap was on the branch since b017837 and
survived both merges of main.
Rule: When a design adds a member to a set that a precedence rule names, grep every sentence that names an existing
member as an exception ("unless "X"", "X stays", multiline) and add the new member there in the same revision.

### 2026-12-23: The #679 design said the check row icon is centred on the whole row, meta included (#609, judge_design round 1, consistency)
D6, the README text R3 and the proto.css comment S1 say the status icon is centred on "the title, a wrapped
status and the meta together". The grid puts the icon and `.check-row-line` in row 1 and `.check-row-meta` in
row 2, so `align-items: center` centres the icon on the title line only, in the app (`check-rows.tsx:112`) and in
the prototype: measured with S1-S2 and the wrap applied, the 47 rows with meta in `lesson/prototype.html` have the
icon 12 to 26px above the row's centre. The claim was reasoned from the property name, not measured.
Rule: A sentence that says where an element sits in a grid names the grid row it is placed in, checked against the
rendered prototype for a row with every optional child present.

### 2026-12-23: L3 listed the prototype states that draw a not-pass row closed from memory, not from the markup (#609, judge_design round 1, usability)
L3 in plans/609-design.md names `#state-mixed`, `#state-mixed-running`, `#state-statuses`, `#state-checks-weak`,
the `#state-history*` rows and `#state-quiz-closed-finished` as the states the app opens. A scan of every
`check-row-trigger` with `aria-expanded="false"` and a not-pass word in `design/pages/lesson/prototype.html` also
finds `#state-mentor-history` (l.1853, 1864) and `#state-quiz-notice-env` (l.2440). L3 also calls them "load
states" and says such a row "stands for a row the learner closed", which cannot hold for `#state-mixed` rows whose
result the run just brought (l.1457, 1469): the rule reopens those.
Rule: An acceptance note that enumerates prototype states is built from a scan of the markup, and its wording is
checked against each listed state's path (load or after a run).

### 2026-12-23: AC132 used "closed" for a check and for a row in one sentence (#609, judge_design round 1, usability)
AC132 lists the not-pass results as "(failed, ..., runner error, closed, ...)" and in the same sentence says a row
"is closed". One word for two concepts in the clause a dev tester checks.
Rule: In the open/closed row rule, the check closed by its limit is always "the result that closed the check" or
"Закрыта: не пройдено", never bare "closed".

### 2026-12-23: The #698 Tab-order script stops on an element that never takes focus (#698, judge_design round 1, accessibility)
Section 3c told the script to press Tab "until `nav[data-state-index]` gets focus". The nav has no tabindex and
its links sit inside a closed `<details>` in `.proto-chrome`, so focus never lands there: a probe of 200 Tabs in
`#state-history-cost`, `#state-mixed` and `#state-quiz-closed-finished` never hit it and the sequence wrapped. The
same script measured only the 10 runner-error states, leaving 7 states whose rows were opened (and the new
`#state-quiz-open-finished`) with an unmeasured "adds no Tab stop" claim, and in the two quiz states the Квиз tab is
selected on load, so the opened row is not even in the Tab order there.
Rule: Before dictating a measurement loop, run its stop condition once against the page, and measure every state
the change touches, selecting the tab that shows the changed element.

### 2026-12-23: The #698 design measured no focus pair and missed B26, which ends in two redrawn states (#698, judge_design round 1, usability)
Issue #698 asks to redo the Tab-order and focus-pair evidence of the redrawn states. Section 3c measures Tab order
only and its evidence bullet excuses focus pairs because the two `#state-history-*-running` pairs touch no redrawn
state. The B-table row B26 (acceptance.md:1075) lists `#state-quiz-closed-finished` and `#state-quiz-notice-env` as
the end states of a quiz send, and both have a row #698 opens (`row-cf-mr`); their arrival focus (`STATE_FOCUS`) was
neither re-measured nor named.
Rule: Before saying no focus pair touches the changed states, grep every B-row's prototype column and `STATE_FOCUS`
for each changed state, and list what was found.

### 2026-12-23: #698 design added a quiz state without walking every quiz-state list and the send path (#698, judge_design round 1, consistency)
The new `#state-quiz-open-finished` has a quiz row "Ответы не отправлялись" but no "Попыток пока нет..." text, and
A:676-680 lists exactly the states whose quiz row reads that and show the text; the design did not touch it. Its
"Отправить ответы" goes to `#state-quiz-sending`, whose check bar is "before any run", although `#state-history-quiz`
already sets the pattern for that case (A:667-670 and the SEND_TARGETS comment P:3846-3847); the design is silent.
Rule: When a design adds a state, grep every enumeration of its family (prefix, defaults paragraph, "only in" lists)
and follow each control of the new state to the state it opens, noting any check bar that differs as the precedent does.

### 2026-12-23: #712 AC7 proves the Tab order with `userEvent.tab()`, which apps/web does not have (#712, judge_design round 1, accessibility)
The sign-up-off Alert's AC7 says the tester proves "Ко входу is the next Tab stop" with `userEvent.tab()`.
`@testing-library/user-event` is in no package.json and not in pnpm-lock.yaml; apps/web tests prove Tab order as
the DOM order of `a[href], button` with no positive tabindex (`dashboard-page.test.tsx:146-149`). As written the
focus AC cannot run without a new dependency, which is a deliberate decision, not a test detail.
Rule: Before an AC names a test API, grep apps/web/package.json and the existing tests for it; prove Tab order the
way the repo already does.

### 2026-12-23: #712 sign-up AC6 shot procedure relies on an open tab surviving a `pnpm dev` restart (#712, judge_design round 1, usability)
Design note 4.2 AC6 gets the sign-up-off app shot by opening `/sign-up` on `pnpm dev` without the origin, restarting
it with `ACADEMY_PUBLIC_ORIGIN` set, then submitting the open tab. Next 16.4.5's dev client reloads the page when it
reconnects to a restarted server (`next/dist/client/dev/hot-reloader/app/web-socket.js:80-97`: new Turbopack session
id or new webpack hash -> `window.location.reload()`; :111-113 after too many failed reconnects). The reload sends
`/sign-up` through the #721 redirect to `/sign-in`, so the state to shoot is never reached. The same note's F23 text
says Better Auth answers "before it reads the fields", while its body schema (`z.email()`, sign-up.mjs:15-22) runs
before the handler's `disableSignUp` check.
Rule: Before an AC names a manual procedure, check from the tool's source that every state it leans on (an open
tab, a kept form) survives each step (restart, reload, redirect); prefer a procedure with no dev HMR client.

### 2026-12-23: #712 flow text used the code word "gate", a second name for the owner, and a bare "(#712)" state label (#712, judge_design round 1, consistency)
auth.md F1.1 says sign-in decides "from the same gate as the auth API": "gate" is `sign-up-gate.ts`, a code name,
and in `design/` "the gate" is the ADR-0015 quiz gate that opens and closes (frame-and-steps.md, quiz.md,
lesson-practice), the very open/closed sense the new vocabulary row keeps away from sign-up. auth.md F1 empty states
then names the person "the operator" one clause after "the owner's only account", while accounts.md Roles calls him
the owner. The design note also prescribes the prototype label "sign-up off (#712)", while every issue-marked
`data-state-label` in design/pages (53) reads "(from #N)".
Rule: Grep every noun of new flow text against `design/` (a code identifier or a word owned by another concept is
replaced by the vocabulary term), name a role only by its Roles word, and copy the label form of existing
`data-state-label`s.

### 2026-12-23: #712 rev 2 shot procedure runs plain `docker compose` on the owner's stack (#712, judge_design round 2, usability)
Rev 2 moved sign-up AC6 and sign-in AC11 to "`docker compose build web` on the branch, then `docker compose up -d`",
then `ACADEMY_PUBLIC_ORIGIN=https://academy.example docker compose up -d web`. docker-compose.yml fixes `name: academy`,
image `academy-web:${WEB_IMAGE_TAG:-local}`, port 3080 and requires `BETTER_AUTH_SECRET` / `WORKSPACE_SERVICE_SECRET`
from `.env` (`:?`, every compose command refuses without them). A dev worktree has no `.env`, so step 1 stops; run
with the secrets exported or from a checkout with `.env`, it rebuilds Stepan's `academy-web:local`, recreates his
`academy` web with the origin set and leaves sign-up off on his local stack, with no teardown step. README:146-152
and `isolated-stack.sh` already give the isolated form (own project, tag, port, `COMPOSE_ENV_FILES=/dev/null`,
throwaway secrets).
Rule: A manual procedure that starts containers names its own compose project, image tag, port and secrets, never
the owner's defaults, and ends with a teardown; check it against the compose file's `name:`, `:?` variables and the
README's isolated-run section.

### 2026-12-23: #712 rev 2 fixed the named words but kept two undefined nouns in the same sentences (#712, judge_design round 2, consistency)
Round 1 failed "gate" in `auth.md` F1.1 and "operator" for the owner in `auth.md` F1 empty states. Rev 2 swept
"gate" and "operator" only. The rewritten F1.1 sentence still says "the same setting the auth API reads"; "auth API"
occurs nowhere else in `design/`, which says "Better Auth" everywhere (auth.md:4, :41, accounts.md:5, :44, :50).
`accounts.md` F23 error states calls the person who meets the sign-up-off Alert "the owner" (:60) and, four lines
later, "the visitor" (:64), a noun with no other hit in `design/`, while F23's steps call the actor "Learner".
Rule: When a vocabulary finding is fixed, grep every noun of the rewritten sentence and every actor noun of the new
paragraph against `design/` (a count of 0 before the edit means undefined), not only the word the finding named.

### 2026-12-23: #712 D-C's error state is drawn for a tab whose loaded code cannot show it (#712, judge_design round 3, usability)
`accounts.md` F23 error states, note D-C and `ia.md:1443` say a sign-up page loaded while sign-up was on and submitted
after it went off (the first deploy with #574, a rollback window) shows "Регистрация выключена". That tab runs the
client bundle it loaded: `sign-up-form.tsx` is `"use client"` and imports `postAuth`/`outcomeFor` statically, and the
submit is a plain fetch to `/api/auth/sign-up/email`, which no Next skew reload touches. On the VPS sign-up is on only
in releases without #574 (`ACADEMY_PUBLIC_ORIGIN` is a required key, `scripts/vps/academyvps/config.py:54-58`), and
the #712 dev follow-up ships only after #574, so every such tab has the pre-#712 `outcomeFor` and still shows
"docker compose up" with "Повторить". The new Alert is reachable only where the env changes under one build (a local
stack), and note section 9's planned ADR amendment ("the late submit shows "Регистрация выключена"") would be false.
Rule: For an error state a new release adds for a request made from an already-open page, ask which build's client
code handles the answer in the scenario named, and state the old-tab case as a residual when that code predates the fix.

### 2026-12-24: #712 design text points at a follow-up that is recorded only in the git-ignored note (#712, judge_design round 4, consistency)
Rev 4 `accounts.md` F23 error states ends "The false hint is the server-message follow-up of #712, not this flow",
but that follow-up exists only in `plans/712-closed-sign-up-design.md` section 10 (`plans/` is git-ignored) as an
issue the orchestrator will file. `ia.md` "Open follow-ups" exists "so it survives the task's PR", and the
precedent is an FU item or a cited issue number (FU45 and FU46 from #742, FU44 for the #525 build). After the PR
merges, a reader of `accounts.md` has nothing to follow, and nothing in `design/` tracks the dev build that the
"from #712" markers wait for.
Rule: Every follow-up a design text names gets an `ia.md` "Open follow-ups" FU item (title, owner, the statement
it implements) or the filed issue's number in the same PR; a pointer to a working note is a dangling reference.
### 2026-12-23: A release retag left half the tagged clauses on the old release (#719/#724)
The #724 design moves the quiz-record parts of F19 from #36 to #723 and the new `progress.md` paragraph says
"Each is tagged "(from #723)" where it is stated below", but `progress.md:350`, `:446`, `:449`, `:475` still say
"from #36" for the quiz send re-read, the visibility re-read trigger and the quiz-record row announcement;
`checks.md:432-433` still says the history keeps its own baseline over every record kind; `quiz.md:1302-1305`
(item 11) still says the history lists quiz attempt records; and the planned acceptance edits skip
`acceptance.md:1351` ("№ 9" from #36), `:1480` (copy row), `:1550` (F19.2 from #36) and AC41's tail `:2188-2189`
("after the first answered send the history lists its record"). #36 has shipped, so each of these reads as
behaviour due now that #713 does not have. Section 5 even stated checks.md and quiz.md need no change.
Rule: When a retag moves a feature to another release, grep every file in design/ for the old release tag next to
the feature's terms (here `#36` with "quiz attempt record", "quiz send", "latestAttemptRecordId", "history") and
list each hit as retagged or deliberately kept, before claiming the retag is complete.

### 2026-12-23: Retag of the quiz history to #723 and the AC62 rule change left copies untouched (#719/#724, judge_design round 1, consistency)
The design retags the quiz attempt record in F19 from "(from #36)" to "(from #723)" and moves the second empty
form's start from the press to the first moment the page knows of the run, but lists edits only for the places
it grepped by state id. Still on #36: acceptance.md:509 (inventory), :1351 (Attempt panels "№ 9"), :1480 (Copy
table row "quiz result in an attempt panel"), :1550 (Copy notes, F19.2); progress.md:350, :446, :449, :475 still
say "from #36" for the quiz record's re-read and row, while the new "As #713 builds F19" paragraph claims each
part is tagged "(from #723)" below. Still the old trigger: acceptance.md:1355-1356 (Empty forms), ia.md:131 and
:785 ("from the moment the first run disables Проверить").
Rule: When a design changes a release tag or a rule, grep its content words (the string, the copy, the trigger
phrase), not only the state ids, across design/flows and design/pages, and list every hit as an edit or a reason.

### 2026-12-23: The new AC62 trigger names the start answer, but #713 switches at the first stream event (#719/#724, judge_design round 2, usability)
Round 2 changed the AC62 rule to "the first moment the page knows of the run (a start answer, a refusal that
attaches, or a read that finds it going)" in `progress.md:408-412`, `ia.md:131`, `:785` and A29/A39, as the
behaviour #713 ships. On `origin/feat/713-attempt-history` a start answer (and a 409 attach) calls
`#follow(attemptId, null)`, which clears the rows, so `hasNoRunYet` stays true and the long text stays until
the stream's first event; `checks-tab.test.tsx` CW-5 asserts exactly that ("before the first event"). The
research had equated "first event" with "the start answer" without opening the machine. The same round also
left two #35 tags on #723 parts in `ia.md` vocabulary rows: `:54` (`latestAttemptRecordId` "from #35") and
`:112` ("from #35 "Верно C из Q." ... in an open attempt of the history").
Rule: A note rewritten "to match what shipped" quotes the code path and the test that pins it; and the
content-word grep of a retag includes the vocabulary rows of `ia.md`, each hit listed as an edit or a reason.

### 2026-12-23: Retagged the F19.1 Interactions row but not the F19.2 row under it (#719/#724, judge_design round 3, consistency)
A15 moves the F19.1 row of the lesson Interactions table (`acceptance.md:338`) to "(from #723)", and A18 and P2
retag `#state-history-quiz-open`, but the F19.2 row on the next line (`:339`, "a quiz result ... in
`#state-history-quiz-open` (from #36)") keeps "(from #36)", and section 5 does not list it as kept. With the
planned edits applied the same state carries #723 in its state row and label and #36 in the Interactions table,
so the notes claim the quiz result panel has been in the app since #36. Round 2's grep worked on content words
next to `#36`; this row names the state, not the words.
Rule: For a retag of a state, grep the state's id in every short form (`#state-x`, `` `-x` ``, the label) across
`acceptance.md` and `prototype.html`, apply the planned edits to a copy, and confirm no hit still carries the old
release.

### 2026-12-23: New vocabulary row claimed exclusivity for words existing copy already uses (#734, judge_design round 1, consistency)
The #734 row "answer key (bug-hunt)" in ia.md:76 says "ключ" and "пояснения" occur "only in the key block's strings"
and that "Ключ" alone is always the bug-hunt key, "the API key is always "ключ API"". The registered environment
note (ia.md:109, lesson-environment.md A108-4, lesson acceptance.md:1492) says "...добавьте ключ в .env..." for the
API key, and the quiz copy (ia.md:145) says "Ниже верные ответы и пояснения." and "Верные ответы и пояснения квиз
покажет...". The design did not grep the Russian word forms before writing "only" and "always".
Rule: Before a vocabulary row says a word is "only" or "always" one thing, grep design/ for every form of the word
(rg -i 'ключ|пояснени') and reword the row around each existing use.

### 2026-12-24: Moved status texts and marks without their live element or text name (#764, judge_design round 1, accessibility)
`reference-structure.md` A764-9 moves the environment status into region 3 "while it lasts" and reduces "Окружение
работает" to the description of an icon, so nothing says that the environment is ready, and region 3 can be hidden.
A764-14 adds file messages (save failed, changed in the terminal) with no live container, although `ia.md` R2 lists
the page's live containers as "nothing else". A764-2 and A764-4 add an arrow and check icons that carry meaning and
give a text only to the dots. A764-8 did it right for the run status, but the rule was not applied to the others.
Rule: For every status text that is moved or added, name its live container and where it stays mounted when its
region is hidden; for every icon that carries meaning, write its text next to it.

### 2026-12-24: "Replaced statements" missed focus and landing rules outside the edited sections (#764, judge_design round 1, consistency)
`reference-structure.md` lists the earlier statements it replaces, "each with a pointer where it stands", but three
groups had neither. (1) A764-13 focuses the module's button for `#<module>`; `ia.md` NV6 and :1172 still focus the
module heading. (2) F32 lands `F6` on the collapse button when no Card shows; `ia.md` :617, :1295 and `progress.md`
:929 still say "Мои курсы". (3) `quiz.md` "Ordinary mode" lost its bullets Sending and Blocked send and moved the
result off question Q's view; :511, :680, :697, :936 and :1057 still state the old behaviour.
Rule: For every focus target, landing and named bullet a design changes, grep `design/flows` for the old target, the
link that leaves and the bullet's name, and give each hit a pointer or a row in "Replaced statements".

### 2026-12-24: Removed links without walking the flows that used them, and claimed the source is silent (#764, judge_design round 1, usability)
A764-4 and A764-5 took away every link to the theory step of a started lesson: the "Теория" row opens a dialog, and
the lesson name opens the bare URL, which derives quiz or practice. A764-5 said the source does not show what the row
does, while `plans/hexlet-reference.md:42` calls it "a link back", and the difference was not in the deviations table.
The breadcrumb also went, so F22.1 (see the course name) has no element on any step page, yet `courses.md:16` says F22
holds on all of them. F32 gave "the Card course cannot be read" a whole-block error, but an unreadable course is never
the Card course (`view.ts` `toDashboardHome`), and A764-12 gives the same case another form.
Rule: For every link or label a design removes, walk each flow step that used it from a started lesson and name the
new element; before writing "the source does not show", grep the source notes; check an error condition can occur.
