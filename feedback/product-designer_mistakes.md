# product-designer mistakes

Seeded with design-discipline rules; append real lessons as they are found. Load before working.

Format:
### YYYY-MM-DD: Short description (#issue)

What happened and why it is wrong.
Rule: One-line rule that prevents this.

### Seeded: A CDN script or web font in a prototype

A prototype that loads a script, stylesheet or font from the network breaks when opened offline by
double-click and pulls third-party code into a local file.
Rule: No absolute or protocol-relative URL anywhere in `design/` except an `<a href>` value; the
validator must exit 0.

### Seeded: A hex colour in a prototype bypassing tokens

A raw colour in a prototype drifts from the token file and from the app, and its contrast is never
computed.
Rule: Colours only as `var(--name)` with a name declared in `tokens.css` or `proto.css`.

### Seeded: A flow step with no `data-step` element

A step the prototype does not mark cannot be walked through by the usability judge or checked against the
flow.
Rule: Every flow step id of the page has exactly one element with `data-step="<id>"`.

### 2026-10-29: Cross-page links of the lesson prototype dropped the flow's state (#50)
The lesson prototype's "Войти снова" linked to `../sign-in/prototype.html` (no `next`, no `#state-with-next`),
"Выйти" to sign-in without `#state-signed-out`, the module crumb to `catalog#introduction` (the catalog's id is
`module-introduction`), and the page ignored `?tab=` although the dashboard's "Продолжить" and sign-in's `next`
both send `?tab=task`. So F2 ("Session expires during a lesson") ended on the dashboard instead of F2.4, F3.3
never showed "Вы вышли", F4.3 "Продолжить" opened Теория, and the crumb landed on the page top. The dashboard
and catalog had these links right; the lesson acceptance did not state the destinations at all.
Rule: Walk every flow across pages in a browser: click each cross-page link and confirm the target page opens
in the state the next step names (tab, `#state-`, anchor); state every control's destination in the
acceptance Interactions section, not only on another page's notes.

### 2026-10-29: An accessible name outside the copy register, and a second name for the same tablist (#50)
The lesson prototype names the left-pane tab list `aria-label="Разделы урока"` and the lesson acceptance Copy
table lists it as plain copy, but the string is in no `ia.md` set or page-copy row and is not among the names
Stepan exempted ("Навигация", "Область", flagged as Open questions). The gallery names the same tab list
"Урок". Dev copies the accessible name from the acceptance notes, so an unregistered string ships and the
gallery and the page disagree.
Rule: Run every Cyrillic text node and attribute value of the prototype through the `ia.md` register before
handing over; a string that is not there is either taken from the register or listed under Open questions as
"not yet in the register", and the gallery uses the same name.

### 2026-10-29: Acceptance notes gave two anchor schemes for the catalog module section (#50)
Dashboard acceptance says the module row links to `#module-<id>` (Interactions) and `/courses/<id>#<moduleId>`
(AC6); catalog acceptance says `#module-<id>` (Prototype) and `#<moduleId>` (Interactions, AC); the lesson
crumb uses `#introduction`, which matches no id on the catalog prototype. Dev implementing the dashboard
from its Interactions line would link to an id the catalog never renders.
Rule: An id or route that two pages share is written once, in the route form the IA fixes (`#[moduleId]`),
on every page that links to it; prototype-only ids are labelled as such and never appear as the app value.

### 2026-10-29: "Check bar never obscures focus" verified only at the extremes (#50, judge_ux round 1)
Lesson acceptance (Accessibility notes, 2.4.11; AC13) states the check bar "never overlays a pane", verified at
320x200. At 375x667 and 320x500 with "Окружение" shown, the environment pane's content paints over the check
bar and covers a focused "Проверить" in several states (session expired, API key, idle warning, after a run
with the environment stopped). Dev would ship the claim as an acceptance fact.
Rule: A "verified" layout claim names the sizes checked and includes at least one common phone height
(375x667) and one height just above each height breakpoint, with every pane shown.

### 2026-10-29: Lesson tabs never write `?tab=`, so F2.4 restores a stale tab (#50, judge_ux round 2)
The design's "Controls and their v1 destinations" says the left-pane tabs go to "that tab panel; `?tab=`
updated", and "Войти снова" sends `next=<current path with ?tab=>`. Lesson acceptance documents only the
arrival half (Route, AC4); Interactions and keyboard say nothing about writing the query, and the prototype
leaves `?tab=task` in the URL after the learner selects Теория or Проверки (clicked). Dev building shadcn
Tabs from the notes keeps the tab in component state, so a learner who came from "Продолжить", moved to
Проверки and then lost the session is returned to Задание, and a reload loses the tab.
Rule: For every row of the controls table, copy its full destination into Interactions and an AC, both the
read side and the write side of any URL state, and click the control in the prototype to see the URL change.

### 2026-10-29: A page rule overrode a promoted system component (#50, judge_ux round 3)
After `.outcomes` moved to `proto.css` ("set in text-sm", "pages define neither"), the catalog kept
`.module-section h3 { font-size: var(--text-base) }`. Same specificity as `.outcomes > :is(h2, h3, h4)` and
later in the cascade, so the catalog "Чему научитесь" renders 16px while the lesson and the gallery render
14px (measured live). Dev copying the ready catalog prototype ships a different heading size than the
README contract.
Rule: When a component moves into the system, grep every page `<style>` for selectors that still reach its
elements and measure the computed style on each page, not only that the old class rules are gone.

### 2026-10-29: Simulated actions reset the left-pane tab and rewrite `?tab=theory` (#50, judge_ux round 3)
Every `data-goto-state` transition re-applies `data-select-in-states`, so a state with no tab of its own
selects Теория. Measured headless at 1280 and 375 px: on Проверки or Задание, "Проверить" lands on
`#state-check-running` with Теория selected and the URL rewritten to `?tab=theory`; "Продолжить работу",
"Открыть новый сеанс", "Переподключиться" and "Запустить снова" do the same. That contradicts A17 ("no tab
switch"), AC7 ("A run does not switch the tab") and the new AC17, on the core path F13.1 -> F13.3, and the
`?tab=` writer then publishes the wrong tab ("Войти снова" carries theory).
Rule: After adding URL or selection state, run every simulated action from each tab and assert the tab and
the URL are unchanged unless the acceptance notes say the action switches them.

### 2026-11-09: A focused row button falls to `main` on a background change (#69, judge_ux round 1)
`data-focus-fallback` was put on the check bar and on every `.check-row-panel`, but not on anything that
contains the row button itself. The prototype draws each state's rows as separate markup, so a background
change hides the focused `.check-row-trigger` and the focus repair finds no ancestor fallback and focuses
`main`. Measured headless at 1280 and 375 px in 9 transitions each (for example `#state-results-limit-known`
-> `setState("check-running")`): focus lands on `main#main`. `checks.md` says the row buttons are never removed,
so in B8-B14 focus stays on that row's button. The 26 background pairs focused "Подробности", "Проверить",
"К окружению", "Переподключиться", "Открыть результаты" and "Отмена", never a row button, which is the
element most likely to have focus in Проверки. So the run could not catch this.
Rule: In a prototype that swaps markup per state, every element that "is never removed" in the flows needs
a fallback to its own counterpart in the next state (here `data-focus-fallback` on each row `li`). The
background focus pairs include focus on each kind of element that a background change can hide, not only
the controls the flows list as removed.

### 2026-11-03: Not-found Route reversed the "course id unknown" implication (#83, judge_ux round 1)
`design/pages/not-found/acceptance.md:13-14` says that while the course cannot be read only way (1) reaches
the page "and then the course id is unknown (`#state-no-course`)". The judged design (D2) and `ia.md` R6 say
the converse: the id is unknown only when `course.yaml` itself is unreadable; when it parsed and a later file
failed, the id is known and "Курс" stays. A dev following the note would hide "Курс" and "Открыть курс" on
not-found for every course read failure, so the top bar would differ between pages in the same request,
against R6. The check passed because it asserts only the quoted members, not the sentences around them.
Rule: When a note restates a condition from `ia.md`, copy its direction and its trigger ("`course.yaml`
unreadable"), and read every sentence of the note against the rule, not only the asserted phrases.

### 2026-11-03: Course-error `<title>` stated three ways across the catalog prototype and two notes (#83, judge_ux round 1, accessibility)
`design/pages/catalog/acceptance.md` Route (:6-7) and AC8 now say the catalog's `<title>` is "Не удалось
загрузить курс" while the course cannot be read, but `catalog/prototype.html#state-course-error` renders
`<title>` "ИИ для разработчиков" (measured at 320/375/1280, both themes) and the note gives no caveat, though it
gives one for the top bar and the retry in the same rows. `lesson/acceptance.md:159` then lists `<title>` "Не
удалось загрузить курс" as one of the "three things only" in which the lesson course error differs from the
catalog, which contradicts the catalog's own Route. A dev or tester checking 2.4.2 gets two answers.
Rule: When a note states a per-state `<title>` the static prototype cannot render, say so in that row, and
when another page's note lists differences from it, compare against that page's note, not its prototype.

### 2026-11-10: An app-test AC rewritten without its release scope (#72 judge_ux round 2)
AC44 in `lesson/acceptance.md:1014-1022` was rewritten from "run the design script" into app-test behaviour,
but it tells "the dev tester of #35" to assert it "in every #72 state of the States table". Nine of those states
(seven rows, `:319-325`) are tagged "(from #37)" or "(from #39)", the cost and budget states, so a #35 tester cannot pass the
AC, and the AC's own tag "(#72)" names the design issue, not a release, unlike AC30-AC43 next to it.
Rule: When an AC is rewritten to bind the app, give it a release tag like its neighbours and scope every
state list it names by release ("each state from the release its row is tagged with").

### 2026-11-10: Wrote a measured name for the plain item in a state where it has none (#72, judge_ux round 3, accessibility)
Lesson acceptance.md:795-797 says Chromium computes the plain item's name from contents "in
`#state-history-deep-link-plain` and `#state-history`", and AC31 (:953-954) asks `#state-history` for "seven
names, each the accessible name of its disclosure button". On a fresh load of `#state-history` the `li` is not
focused and Chromium gives it no name (name "", no source); it computes "№ 2. 4 ноября, 13:50. ..." only while
the item has focus. "№ 2" has no button either. A #35 tester asserting AC31 by accessible names gets six.
Rule: Before writing a measured name into acceptance notes, load each named state fresh (new context, no
carried focus) and record whether the element was focused; scope the claim to that condition.

### 2026-11-10: Restated an inherited accessible name as exact for new states without measuring it (#72, judge_ux round 4, accessibility)
Lesson acceptance.md:293, a line #72 added, defines "Check bar of №8's run" with tab name "Проверки, идёт
проверка". #72 also added its 14 running states to #69's `.sr-only` span (prototype.html:224), and in all 14
(both themes, fresh loads) Chromium computes "Проверки , идёт проверка": the span is a flex child of the tab, a
known #69 defect. The round-4 name sweep checked the plain item but not the tab name the same paragraph states.
Rule: Every quoted accessible name in a line you add is measured in the states it describes, including names
copied from another issue's state; if the prototype differs for a known upstream reason, refer to that state
instead of quoting the name, or say so next to it.

### 2026-11-10: Quiz states carried the v1 empty text and a first-attempt send state into later attempts (#70, judge_ux round 1, usability)
Three gaps of one kind: a v1 or first-attempt element reused in quiz states where its facts are false.
(1) `lesson/prototype.html:1192` shows "Попыток пока нет. Нажмите "Проверить", когда будете готовы." in
quiz-failed, -last-attempt, -closed, -row-closed, -limit-unknown, -answered-away, -notice-two-pane and -refused,
right under the quiz row's "Неудачных попыток: N из 3". `checks.md:522-524` ties that text to "every check as
"Не запускалась"", which no longer holds once the quiz row shows a sent attempt. In F15.6 (`#state-quiz-row-closed`)
the learner reads "Закрыта: не пройдено, Неудачных попыток: 3 из 3" and then "Попыток пока нет".
(2) `#quiz-send` (`:1464`) always goes to the one `quiz-sending` state, whose header is "Попытка 1 из 3"
(`:1208`) and whose quiz row is "Ответы не отправлялись, 0 из 3" (`:1007`). So a send from quiz-failed,
-last-attempt or -refused drops the attempt line and the "Осталась 1 попытка" warning. This is not in
"Prototype limitations", and quiz-run.js asserts H1 for every send, so the regression counts as expected.
(3) The refusal that finds the quiz passed or closed (`quiz.md:640-644`, AC43) is neither drawn nor listed as
not drawn. Its composition (refusal title, then "Квиз пройден" or the close line, icon) is left to dev.
AC56 also names only limitation 1 as an exception, though limitations 2-3 are Back and Forward cases its own sweep runs.
Rule: For every element shared across quiz states, check its facts against each state's attempt number and quiz
row, and do the same for every state a control leads to. Each quiz.md state is drawn or listed in "Prototype
limitations", and every limitation the headless AC runs into is named as an exception in that AC.

### 2026-11-24: New states joined a shared link but not the limit that names its states (#222, judge_ux round 1, usability)
#222 added nine two-course states with a readable block 1 to the dashboard (`courses-one-broken`,
`courses-block-error-fails-again`, `courses-broken-no-title`, the three `courses-progress-lost-*` retries,
`courses-other-broke-at-retry`, `courses-block-renamed`, `courses-block-removed`). Their six block-1 module rows
share the markup that links `../catalog/prototype.html#<moduleId>`, which opens catalog `default`: one course, no
"Другие курсы". `dashboard/acceptance.md` says every link opens a state with the same courses "except" L1-L8, but
L4 names "every two-course state" as four (`courses-two`, `courses-one-empty`, `courses-all-passed`,
`attempts-two-courses`), and L5 covers only the block heading links of the #222 states. So the limit list
claims an invariant the drawing breaks, and the A218-14 section is missing from the target with no word about it.
Rule: When new states are added to an element's `data-state`, grep every limit and "every"/"each" list that names
the states of that element, and add the new states to it (or write the list as a rule, "every two-course state
with a readable block 1"), in the same change.

### 2026-11-24: State renamed without its old pointers, and from-#220 sentences left unscoped (#222, judge_ux round 1, consistency)
To reuse `course-error`, `course-error-fails-again` and `progress-unavailable` for the new #220 one-course error
states, the dashboard's kept states were renamed `*-until-220`. Two pointers to the old ids were missed: dashboard
AC31 (an until-#220 AC) still names `progress-unavailable`, now the #220 state, and `ia.md:562` (R6 "Course id
unknown", the until-#220 "Курс" rule) still points to dashboard `#state-course-error`, which now draws the #220
block error with no "Курс". The catalog kept `course-error` as its until-#220 state, so one id now means opposite
releases on two pages. The sweep (`plans/222-author-sweep.md`) also marked catalog `:22-24` ("#220 states: ... the h1
is the course name") and AC13 ("h1 and `<title>` are the URL's course name") as untouched, though
`courses-course-error` and `root-error` are #220 states whose h1 is "Не удалось загрузить курс". AC77, the sample
"course 2 broken" and the R2 press-focus bullet copy the trigger of ES4, ES1 and R2 into the note.
Rule: Before renaming a state id, grep the old id in `design/` (flows included) and either keep it or update every
hit; for each new state, re-read every "from #220" or "#220 states" sentence of the page notes against it; an AC
points to a rule's trigger by id, never by quoting the trigger cell.

### 2026-11-24: Scripted id swap rewrote a kept-state pointer inside an HTML comment (#222, judge_ux round 2, consistency)
Restoring the #233 ids was a two-step scripted rename (`*-until-220` back to the kept ids, the old #220 ids to
`one-course-*`). The comment above the until-#220 Alert in `dashboard/prototype.html:138` named the kept
`#state-course-error-fails-again-until-220`; the swap turned it into `#state-one-course-error-fails-again`, the #220
block-error state, which does not show that Alert (its `data-state` is `course-error course-error-fails-again`). The
sweep repaired five kept-state lines of the notes by hand, but read only attributes in the prototypes, not comments.
Rule: After a scripted rename, list every hit of the new and old ids in prototype comments and prose too, and read
each against the element it describes; an id in a comment is a pointer like any href.

### 2026-11-24: A from-#37 live container drawn in every state, the v1 ones included (#71, judge_ux round 1, usability)
`lesson/prototype.html:3035` puts the mentor status container `#mentor-status` in "Проверка" with no `data-state`, so
all 124 states drawn before #71 (v1, #35, #36) now hold a from-#37 element. A71-12 lists the container among the things
not rendered before #37, AC86 says "before #37 no state shows ... mentor status container", and Status says what binds
#34-#36 is unchanged; yet AC84 says the prototype draws it in "every state that draws "Проверка"". The quiz notice
container (`:210`) and the history status container (inside the F19 section) were release-scoped by `data-state`; this
one broke that precedent, and Prototype limitation 6 (e) does not record it.
Rule: Every element a task adds is release-scoped like its siblings: give it the `data-state` list of the states of its
release, or record it as a prototype limitation; then grep the new element's id and check it against every AC that
names its release.

### 2026-11-24: AC83 restates R2's focus targets in other words and gets them wrong (#71, judge_ux round 1, consistency)
`lesson/acceptance.md:2066-2069` (AC83) says a focused control the refused press's re-read removes moves focus to "the
row's disclosure button, or "Проверить"". R2 "Focus after a background change" (`ia.md:272`) and the page's own
Interactions table (`acceptance.md:961`) give the closed quiz block's place 1 target, the quiz result block, and
"Проверить" is never removed (R2 place 3), so it is no target of this rule. A tester following AC83 would accept the
wrong landing for "Разобрать с ментором" in the closed quiz block.
Rule: An AC that names the targets of a rule either points to the rule (or to the page's table) without a gloss, or
lists every place of the rule that applies, checked line by line against the rule.

### 2026-11-24: AC80 narrows A71-6's ladder placement (#71, judge_ux round 1, consistency)
A71-6 (`ia.md:649-651`) puts the ladder "after the review block or its button, or after the counter when the panel
has neither". AC80 (`lesson/acceptance.md:2038-2039`) drops the last case. A71-1 offers no review on a runner error,
while A71-6 still draws the ladder there, so that row is exactly the case AC80 leaves without a placement.
Rule: When an AC restates a placement or entry rule, copy every alternative of the rule, and walk each case the
neighbouring rules exclude (here A71-1's runner error) against the AC text.

### 2026-11-24: Acceptance says the review's retry looks "as every other Повторить" while its own Button row draws one default (#71, judge_ux round 2, consistency)
`lesson/acceptance.md:357-358` ("a secondary sm Button, inside the destructive Alert's `.alert-actions`, as every other
"Повторить"") contradicts the same file's Button row (`:303`, "status actions (default sm)") and Copy row (`:1158`,
status actions "Повторить / ..."): the environment status bar's "Повторить" (`prototype.html:3082`) is default sm and in
no Alert. The prototype comment at `prototype.html:3034` ("present and empty in every #37 state") also still reads wider
than Prototype limitation 6 (e), which draws `#mentor-status` in the 20 `#state-mentor-*` states only.
Rule: When a note justifies markup by "every other X", grep X in this page's Components, Copy and prototype and make the
sentence true for each hit; re-read the HTML comment beside any element whose scope a round changed.

### 2026-11-24: A state glob kept its old meaning after a new state joined it (#233, judge_ux round 1, consistency)
Dashboard acceptance.md uses `attempts-*` for the one-course #35 states, and #233 added `attempts-two-courses`,
which the glob now matches. AC61 (:620) says the `attempts-*` states show one block, AC67 (:651) says no row in
the `attempts-*` states holds a course name, and L4 (:209) says the heading links of the `attempts-*` states
open catalog `default`: all three are false for `attempts-two-courses` (two blocks, course names in every F18
row, heading to `#state-courses-two`), and AC67 contradicts its own first sentence. The same L4 item also
leaves out the six block-1 module rows of `courses-all-passed`, which open catalog `default` with other
progress (design row: "block 1 rows: cat `#<moduleId>` L4"), so the opening "every link ... same sample
progress, except" claims they match.
Rule: When a new state id matches a glob or list the note already uses, grep every use of that glob and
either exclude the new state by name or confirm the claim holds for it; and check each L-rule enumeration
against the design table row by row, every state and every link kind.

### 2026-12-01: AC88 dropped the flow's "when that height changes" condition (#286, judge_ux round 1, usability)
The added AC88 case says the terminal reflows and sends its size again whenever the key note appears or goes while
attached. The flow (F8 error states intro) conditions it on the frame's height changing, and A286-1 itself says the
frame stays at its `12rem` floor at 375x667 and 320x568, where `environment-panel.tsx` (`min-h-48` frame,
ResizeObserver -> `fitChanged`) sees no change and sends no resize. A tester at those viewports would mark a true
app as failing.
Rule: When an acceptance case restates a flow sentence, keep every condition of that sentence ("when X changes",
"at width Y"); a dropped condition turns a true check into a false one.

### 2026-12-01: Tagged a Layout bullet "(from #286)" though #286 is a design issue (#286, judge_ux round 1, consistency)
The new Layout and breakpoints bullet "Status notes and the terminal frame (from #286)" uses the release tag with a
design issue. In every acceptance file each "from #n" names the dev issue that ships the behaviour (#30, #35-#37,
#39, #68, #170, #220); the #71 and #108 design changes tagged their rows with the dev release ("from #37", "from
#170"). The wrapping and the resize shipped with #170 (PR #280), and the Status section says #170 is the only new dev
work, so "(from #286)" reads as a pending release that does not exist.
Rule: "from #n" in acceptance notes names the dev issue that ships the behaviour, never the design issue that
records it; cite the design decision by its id (A286-1) instead.

### 2026-12-06: A file-wide test convention and a case-level "none" contradicted the case they cover (#335, judge_ux round 1, accessibility)
Lesson acceptance defines "Back is Alt+Left with focus in `main`" for all of AC104-AC112, but AC112 needs focus on
"Продолжить работу", which lives in "Уведомления", outside `main`, at the Back: run as written, the test moves focus
into `main` first and no longer samples NV6's fall to `body` from a notice of the page left, the case AC112 exists
for (FU34 S9 case 10 presses Alt+Left with focus on the button). Catalog AC21 says "in AC20's other cases the page
makes none", which includes AC20's Back to the catalog, whose entry is not pinned: when the catalog was opened by a
module row, that entry is `/courses/<id>#<moduleId>`, and NV6 names, AC2 requires, the heading focus on that arrival.
Rule: After writing a file-wide convention or a "none"/"only" clause, walk every case it covers, and pin any
precondition (focus at the press, the entry's URL) that would change which rule applies.

### 2026-12-06: A held-Back check presses a control its own earlier press hides, and a file-wide Back key needs a focus move no check names (#335, judge_ux round 1, consistency)
Lesson AC106 opens a lesson in the text load error, whose "Повторить" lives in the Теория panel (`#state-text-error`),
and during the held Back presses "a tab click, then the text error's "Повторить"" without naming the tab shown or the
tab clicked: from Теория any tab click that selects something hides that panel, so the second press hits a hidden
control, against the file's own sentence "every control a check presses ... is rendered by the page shown". The same
file says "Back is Alt+Left with focus in `main`", while AC106 (second case), AC109, AC110 and AC111 press Back right
after a link navigation that leaves focus on `body` (NV6), and AC112 after focusing "Продолжить работу" outside
`main`; each then needs a focus move into `main` that the check does not name and the sampler's "no input but the
presses the check names" forbids.
Rule: For every check, write the starting view (tab, state) and walk each press in order against what the previous
press leaves shown and focused; a file-wide key convention is checked against the focus each case leaves before the
key, not against the common case.

### 2026-12-06: Checks reuse AC68's checks across a learner's focus move, and drop the hydration precondition AC68 states (#335, judge_ux round 1, usability)
Dashboard AC109 (a) presses the skip link in a handover's loading state and AC108 (first case) clicks "Главная" in
a handover with no named activation, then each says "AC68's checks pass up to the content". AC68's LD5 check holds
`document.activeElement` to the element recorded at the activation "in a repetition, which makes no focus move of
its own"; after the skip link focus is the dashboard's `main` (LD5's learner-move clause, #309), so the check as
cited fails on correct behaviour. Separately, AC68, dashboard AC105 and AC107 press only after hydration, but catalog
AC20-AC23, lesson AC104-AC112 and not-found AC12 never say so: by the press table a `Link` pressed before hydration
is a document load, and NV9 binds only once the page shown has hydrated, so a correct build fails those checks when
the test presses early.
Rule: When a check reuses another check's assertions, list each assertion whose premise the new case breaks and
state its replacement; copy every precondition of the reused method (hydration, focus at the press) into each file.

### 2026-12-06: The hydration precondition went into three files but not the dashboard's, and AC112 names no entry for its Back (#335, judge_ux round 2, consistency)
After round 1, catalog, lesson and not-found each say "Every press, the first included, comes after the page shown has
hydrated"; the dashboard's #335 paragraph does not. Dashboard AC105 binds hydration only to the Back ("after the page
left has hydrated"), not to the link from `/` that builds the history; AC106's Card, AC108's block heading on `/` and
AC109 (b)'s lesson link have none. A `Link` pressed before hydration is a document load, so the Back that follows
crosses documents, fires no `popstate`, and AC105/AC106 fail on a correct build. Lesson AC112 ("a lesson with the idle
warning shown ..., Back") names no entry before the lesson: opened by `page.goto`, its Back leaves the app; from `/` it
is an NV4 traversal (LD5), from the catalog NV1/NV2, so the rule that applies is not fixed.
Rule: When a precondition is added to one file's common paragraph, add it to every file of the task in the same
round, and give every Back or Forward in a check the history entry it lands on.

### 2026-12-06: Three more traversals name no way their entries were made (#335, judge_ux round 2, usability)
Besides lesson AC112, dashboard AC105 "Forward to `/` after a Back from `/` to a lesson", dashboard AC108 "a held Back
from `/` to a lesson" and lesson AC104 "Back to a lesson from `/` and from the catalog" never say how the later entry was
reached from the earlier one. With `page.goto` for each, the two entries are in different documents: the Back or
Forward is a document load or a back-forward cache restore, no `popstate` fires, the sampler never starts, and AC108's
"within 1 s of `popstate`" has no time to count from, so a correct build fails. Catalog AC20/AC23, lesson AC106-AC111
and not-found AC12 already pin it ("opened by one of its rows", "its course crumb").
Rule: Every Back or Forward in a check names the press (after hydration) that made the entry it leaves and the entry it
lands on, so both are entries of one document.

### 2026-12-06: Checks press Back and Forward by a browser shortcut that Playwright cannot send (#335, judge_ux round 2, accessibility)
Lesson acceptance (common paragraph, lines 2445-2446) says "Back is Alt+Left, Forward Alt+Right" for AC104-AC112,
dashboard AC105 runs every case "by Alt+Left or Alt+Right" as well as `page.goBack()`, and dashboard AC109 runs its
in-page traversals "by Alt+Left". Alt+Left is a browser accelerator, handled by the browser UI, not by the page.
Playwright 1.64.1 (the repo's pin) `keyboard.press` sends it to the page only: on chromium_headless_shell-1248 (the
shell CI installs with `--only-shell`), on the new headless and on headed Chromium, `Alt+ArrowLeft`, `Meta+BracketLeft`
and `Meta+ArrowLeft` left `location.pathname` unchanged and fired no `popstate`, while `page.goBack()` fired it. So
every keyboard-Back case waits for a `popstate` that never comes and fails on a correct build.
Rule: Before naming a key or an input method in a check, confirm the test runner can produce its effect (run it once);
a browser-UI shortcut (Back, Forward, reload, new tab) is driven by `page.goBack()`/`page.goForward()`/`page.reload()`.

### 2026-12-06: The entry sweep named the wrong landing entry for lesson AC110's Back (#335, judge_ux round 3, usability)
Round 3 added landing entries to every Back. Lesson AC110 (acceptance.md:2503-2505) now reads "a lesson by the Card from
`/`, the skip link, "Задание", the course crumb ..., Back from the course crumb's entry to the Card's". The skip link adds
an entry (`ia.md` fragment-link term; the same file's AC107 and AC109 count it as an entry), so one Back from the catalog
lands on the skip link's entry `?tab=task#main`, the entry defect (ii) is about (`plans/335-followup-issue.md` case 17
(a): "then Back to the `#main` entry"), not on the Card's. Read literally, a tester runs two Backs, lands on an entry
the tab write never touched, and "Задание" shown is then the wrong expectation. Dashboard AC106, written in the same
sweep, gets the same history right ("Back from the Card's entry to the skip link's").
Rule: When naming the entry a Back lands on, list the check's history entries in order, the skip link's and module
links' fragment entries included, and take the one directly before the current entry.

### 2026-12-06: The entry sweep named the wrong target entry for a Back across a skip-link entry (#335, judge_ux round 3, accessibility)
Lesson AC110 (acceptance.md:2503-2505) builds `/`, the Card, the skip link, "Задание", the course crumb, and the
round-3 sweep wrote the Back as "from the course crumb's entry to the Card's". The skip link pushes its own entry
(AC107 and AC109 say so), so one Back from the crumb's entry lands on the skip link's entry, the one "Задание"
rewrote, which is known defect (ii) and the AC's own title. Read as written, the check asserts on the Card's entry,
which today's app reaches by a client navigation, so the "expected to fail until FU34" check passes on the defect. The
same rework added a dashboard "This covers the presses on `/` that build a check's history" list (acceptance.md:992)
that leaves out AC105's links from `/` and AC109 (a)'s skip link.
Rule: When naming the entry a Back or Forward reaches, write the history as a numbered list of entries, counting every
fragment link (skip link, module link) as an entry and no tab selection as one, and step through it one entry per
Back; and a list introduced by "this covers" is either complete, checked against every AC, or not written.

### 2026-12-06: The dashboard "builds a check's history" list also names a press that builds none (#335, judge_ux round 3, consistency)
Beyond the omissions in the entry above, dashboard acceptance.md:992-993 lists ""Главная" (AC108)" among "the presses
on `/` that build a check's history". AC108's "Главная" on `/` is the measured NV5 press, which by NV5 adds no entry;
AC108's "Главная" that does build history is pressed on the lesson, not on `/`. The list is wrong in both directions,
while the sentence before it ("Every press, the first included") already binds every press.
Rule: A sentence that classifies presses (builds history, measured, on which page) is checked press by press against
the AC it cites; when the general rule already binds them all, drop the enumeration instead of adding one.

### 2026-12-06: Lesson AC110 names defect (ii) only, while its walk is also defect (iii)'s (#335, judge_ux round 4, consistency)
The defect-landing sweep kept lesson AC110 (acceptance.md:2503-2507) as "known defect (ii)". Its history is a tab
selection ("Задание"), leaving by the course crumb and Back, which is defect (iii)'s walk word for word (`ia.md`
nav-335-defects), and its pass condition "Задание shown" is (iii)'s symptom. The FU34 draft's case 17 (a), the same
history, says today ends either in a reload (the entry still holds `{}`) or in a router restore after the commit gave
it `__NA`, "then case 18's outcome can apply" (`plans/335-followup-issue.md` 172-180, table row 3). With the crumb
pressed "at least 1 s later" the commit has run, so the source reading predicts the (iii) outcome: marker kept,
"Теория" shown under `?tab=task#main`. The check fails today, but not for the reason it names, and a FU34 build that
fixes (ii) alone would still fail it. AC109 in the same file names both defects its step walks.
Rule: For each "expected to fail (known defect X)", walk the check's history against every defect in the list, not
only the one its title is about, and name each defect the walk meets or exclude it in words (as AC105 does).

### 2026-12-15: AC121 set up a 409 with "a run started" and did not say where (#456, judge_ux round 1, usability)
AC121 checks a restart or reset refused because a run is going: "a run started, then "Перезапустить окружение"".
`lesson-environment.md` F11 error states and `ia.md` R1 give the 409 only for a run this page does not know of
(started in another tab, #34 lock); a run this page started makes both items `aria-disabled` "Дождитесь окончания
проверки", so the press does nothing and the check cannot be carried out. The AC's own "attaches as B7" only makes
sense for such a run, but the setup step never says so, while AC117 next to it spells out every precondition.
Rule: For an AC on a server refusal, name in the setup the precondition the flow gives for that refusal (here: the run
started in another browser tab of the same lesson) and check that the control is enabled on this page under it.

### 2026-12-15: AC121's fixture holds a "check-state push" the flows do not have (#456, judge_ux round 2, consistency)
The round-2 setup of AC121 keeps this page unaware of the other tab's run with "the fixture holding the check-state
push". No such push exists: `checks.md` "Which tabs re-read" says a tab with no live result stream learns of a run only
by its own check-state reads, and the visibility re-read is the one that would attach (B8) and disable both "Действия"
items before the press. The code has a per-run result stream only (`apps/web/lib/check-bar/machine.ts`). A tester
looking for the push finds nothing to hold, and a tab switch to start the run would trigger the re-read that the AC
needs not to happen.
Rule: A setup that holds or injects a mechanism names it in the flows' own words and with the flow row that defines
it; grep the flows for the term before writing it.

### 2026-12-15: AC121's second window of the same lesson takes over this page's terminal (#456, judge_ux round 3, consistency)
The round-3 setup starts the other run with "Проверить" in a second browser window of the same lesson. That window
mounts its own environment panel, whose terminal machine connects on mount (`apps/web/components/environment/environment-panel.tsx`
`machine.mount()`), and a lesson has one terminal session that the newest connection takes (`lesson-environment.md`
F9 "Taken over", ADR-0011 items 5 and 6; close code `takenOver` 4001 in `apps/web/lib/terminal/protocol.ts`). So
before the press this page is in "Терминал открыт в другой вкладке." with its socket closed, and the AC's own
expectations ("the terminal attached", the WebSocket object the same before and after, the status bar on
"Окружение работает" at the answer) cannot hold. AC120 (b) next to it uses exactly this takeover on purpose.
Rule: A setup step that opens the same lesson elsewhere also opens its terminal; trace every side effect of the
setup step (terminal, check bar, idle watcher, notifications) against the expected end state, not only the one
mechanism the previous finding was about.

### 2026-12-15: same AC121 takeover, found independently by usability (#456, judge_ux round 3, usability)
Usability reached the entry above on its own, through the reproducibility check: a tester following AC121 sees
"Терминал открыт в другой вкладке." before the press (F8.2 "the Терминал tab connects" on load of the second window;
`apps/web/lib/terminal/machine.ts` close code `takenOver` sets state TO), so the AC fails on a correct build.
Rule: Before handing over a setup, walk it once as the tester would, step by step, and write down the page state
after each step; the expected end state must follow from that walk, not from the mechanism being fixed.

### 2026-12-15: the account delete AlertDialog got its own markup and spacing (#223, judge_ux round 1, consistency)
`design/pages/account/prototype.html:154-169` wraps the dialog content in `form.account-form` (a page class with
`gap: var(--space-4)`) and the title and description in a `div`. `.alert-dialog-footer` keeps its own
`margin-top: var(--space-6)`, so the buttons sit `space-4 + space-6` (2.5rem) below the field, while every other
AlertDialog (lesson reset and budget, `components.html`) has `space-6` before the footer. The new variant (a password
Field inside the dialog) was also not added to the AlertDialog "Variants in v1" cell of `design/system/README.md`,
whose "Used on" cell was updated to name account.
Rule: When a page needs a new form of an inventory component, keep the parts and spacing of its existing markup
(no page layout class on the component's own children) and add the variant to the inventory row in the same change.

### 2026-12-17: The failed-attempt summary made "send again" the primary and the 375 view change hid the progress strip (#517, judge_ux round 1, usability)
After a failed attempt the pre-send summary keeps "Отправить ответы" in the default (filled) variant and draws
"К вопросу 1" as a small outline button, although quiz.md "Pre-send summary" adds "К вопросу 1" precisely because
the next press would re-send the same answers and spend an attempt. Separately, the `#state-quiz-exam` shots start
at the header strip, but a real "Далее" at 375 px scrolls the new heading to the top under the sticky
"Урок / Окружение" switch, so "Отвечено D из Q" and the clock are off screen on every question after the first.
Rule: Give the designed next step the primary variant on each screen, and check every view change by pressing it
at 1440 and 375, not only the hash state the script scrolls into place.

### 2026-12-17: Quiz-only lesson's other tabs show no check bar, against AC131 (#517, judge_ux round 2, usability)
AC131 and the new `quiz.md` rule say the check bar is gone only while Квиз is selected and shows "Пройти квиз" on
every other tab. In `#state-quiz-exam` pressing "Теория" or "Проверки" keeps the check bar hidden at 1440 and 375,
because `.check-bar` lists the exam states in its `data-state` exclusion regardless of the tab; the "Проверки" tab
also reads "Проверки, идёт проверка", taken from the L1 sample, on a lesson that has no running check.
Rule: When a rule depends on the selected tab, press each tab in the prototype and check the region it governs.

### 2026-12-17: The blocked send in the exam hides the error summary's title under the sticky strip at 375 px (#517, judge_ux round 3, usability)
The sticky strip came with a scroll-margin rule (README "a focused or linked target is never hidden under the
strip"), and view changes now scroll before focusing. The blocked send still calls a bare `summary.focus()`
(prototype.html:4114). In mock exam A with 22 questions unanswered the error summary is taller than the pane at
375x812, so the browser scrolls it the least distance: its top lands 300 px above the strip's bottom edge and the
learner sees a mid-list of links with no "Ответьте на все вопросы: осталось 22".
Rule: Every focus move under the sticky strip, not only view changes, scrolls its target's top to the start; test it with a target taller than the pane.

### 2026-12-22: The step prototypes break the "Далее" walk they exist to show (#525, judge_ux round 1, usability)
In lesson-theory `#state-default`, "Далее" on lesson 01 of "ИИ для разработчиков" (theory, quiz, practice) opens
lesson-quiz. That page draws only a quiz-only lesson of the other course, and its "Далее" goes back to lesson-theory
`#state-default`, which is lesson 01 again. The other links into lesson-quiz all show that unrelated lesson on
attempt 1 too: the rail's "Квиз, пройден", practice's rail "Квиз" and the gated "Открыть квиз". So the most common
lesson set's walk, theory, then quiz, then "Далее" to practice (row 3 of the "Далее" walk, the F36 entry), has no
element in any prototype and cannot be clicked. The cross-page smaller defects came from the same gap: the
my-courses table row "Пробный курс" opens the catalog default, while the sidebar opens `#state-no-lessons`.
Rule: Pick one sample lesson per step set and draw it on all three step pages, so every "Далее", rail and crumb link
lands on that same lesson in the state its status implies. Then click the full walk dashboard -> theory -> quiz ->
practice -> next lesson before you set Status: ready.

### 2026-12-22: Rewrote dashboard and catalog notes without fixing the inbound AC and state references (#525, judge_ux round 1, consistency)
The redraw cut dashboard to AC1-AC11 and states default/first-run/all-done/no-lessons/error, and catalog to AC1-AC10
and default/first-run/prerequisite/no-lessons/error. Other files still cite the old numbers and ids, which now land on
a different rule or on nothing: not-found acceptance:192 "dashboard AC11" (now horizontal scroll, not the user menu),
:195 "catalog AC18", :215 "catalog AC20"; ia.md:1115/1134/1186/1187/1190 "catalog AC2" (now the course line; the
hash-change focus is AC6), :1188 "dashboard AC10" (now F6 stops), :1668 "dashboard AC68", :1799 "dashboard AC100",
:471 catalog `#state-course-error`; lesson acceptance:96-97, 260-261, 406-407, 543, 832-833 (also "catalog AC19"),
1366 `#state-course-error`/`#state-root-error`, 2602/2666 "catalog AC20/AC21". The new lesson header line remaps
only dashboard `#state-default`/`#state-first-run` and catalog `#state-default`.
Rule: When you renumber a page's ACs or rename or drop its state ids, grep all of design/ for `<slug> AC<n>`,
`<slug> acceptance AC<n>` and `<slug>/prototype.html#state-` and the bare `#state-<old>`, and fix or remap every hit.

### 2026-12-22: Quiz-step links to the step already shown never move focus to the h1 (#525, judge_ux round 1, accessibility)
On lesson-quiz the current step's links, "Квиз" in the rail (prototype.html:280, :298, :316, :334, :350) and in the
"Уроки модуля" Sheet (:394, :408, :422, :436, :448), and the failed state's lesson crumb (:61) point to
`prototype.html?arrive=step#state-<x>`. A learner who arrives by a step link is on `?arrive=step`, so the press
changes only the fragment. That is a same-document navigation: proto.js `focusArrivalStepTitle` runs on load only,
and focus stays on the pressed link (1440) or returns to "Уроки модуля" (375). This breaks frame-and-steps.md "Focus
after a step change" and the page's own AC9, a requirement the plan carried by name. lesson-theory and
lesson-practice use hrefs with no fragment, which always reload, so they pass.
Rule: A link that stands for a step change must make the prototype run its arrival move on every route to it.
Open the page by a step link, press the link, and check document.activeElement is the h1, at the rail width and in
the Sheet.

### 2026-12-22: Lesson crumb and lesson rows ignore the bare-URL table in "Не начат" states (#525, judge_ux round 2, usability)
The rework to lesson 01 pointed every lesson crumb and lesson 01 row at the page shown. In lesson-quiz `question` and
`load-error` lesson 01 is "Не начат" (acceptance:23), so the bare URL opens theory (frame-and-steps.md "Which step
the bare URL opens" row 2), yet the crumb and rows (prototype.html:47, :89, :272, :335, :398, :449) reopen the quiz,
and acceptance:36-37 calls the quiz "the derived step" there. In lesson-practice `gated` the crumb and rows
(:260, :304, :373) and the current "Практика" (:308, :377) have no `#state-`, so proto.js arrives in place in
`default` (environment running, quiz passed): the learner presses the current step and the gate disappears; under a
gate the derived step is never practice, and acceptance:100-101 and AC7 say the crumb opens this page. The same round
left lesson-practice acceptance:62 and :147-148 calling the working-surface CSS "page CSS" and an open gap, though it is
in proto.css:1573-1595, the U3 finding's neighbour.
Rule: For every crumb and lesson row, run that state's lesson status and check state through the bare-URL table and
link to the row's step in the matching state; a same-page link keeps the current `#state-`. When a finding names one
file, grep the same claim in every sibling page's notes.

### 2026-12-22: C1 remap fixed the listed lines and left the same stale cites beside them (#525, judge_ux round 2, consistency)
Round 1 C1 asked to remap references to the rewritten dashboard (AC1-AC11) and catalog (AC1-AC10) notes. The fix
changed "catalog AC2" to AC6 in NV5 and NV9's first clause but left NV9's second clause "the catalog's module heading
focus (AC2)" (ia.md:1192), and catalog AC2 is now the course line. Bare "AC68" (and AC66, AC73) with no page and no
`5f52c87` pin stayed at ia.md:39, :1187, :1191 and :1719, outside the #302 section whose intro carries the pin; the
current dashboard notes have no AC68. not-found AC9 now cites "catalog AC8" for a retry that ends on the not-found
page, but catalog AC8 only covers the success focus; the not-found outcome is in the catalog's Interactions (:109-110).
Rule: After a renumbering, grep every `AC<n>` (bare and page-qualified) in design/ and open each target to confirm it
exists and says what the citing sentence claims; a bare AC number from a retired file gets the page and the pin.

### 2026-12-23: C9 applied with an unapproved, unreported word change (#134, judge_ux round 1, consistency)
The approved design (revision 3, judged 3/3) gives C9's New text as "A new deploy can change either (an added check,
...". The applied `design/flows/ia.md:249-250` reads "A new deploy can change either of the first two (an added
check, ...". The author's report listed the other deviations (the blank line after C1's list, two FU8 hits) but not
this one. The added words also change the sentence's reading: "either" pointed at "the lesson's checks and the
shipped kinds"; "the first two" now sits right after "replaces the second reason with the first" and reads as the two
reasons or the first two facts.
Rule: Apply every New text verbatim; any word you change, however small, is named in the hand-off with its reason, or
not made.

### 2026-12-24: "from #712" markers on a ready page with no definition and no dev issue in design/ (#712, judge_ux round 1, consistency)
The sign-in notes (acceptance.md:41, :51, :63-64, :77, :96, :101, :134, :179, :191, :195) and the prototype label
"sign-up off (from #712)" (prototype.html:113) mark pending behaviour with the design issue #712. This file's own
2026-12-01 rule says "from #n" in acceptance notes names the dev issue that ships the behaviour. The accepted
exceptions (#525, #764, #220) always come with a sentence in a normative file saying what the marker means: ia.md:11-12,
reference-structure.md:9, ia.md:1247. ia.md:11-12 covers "#525" only. Nothing in design/ defines "from #712" or names
#805, the dev issue that builds it. The PR closes #712 on merge, so "from #712" will read as shipped while the app
still shows "Зарегистрироваться" in every state until #805. A tester running AC16 on main before #805 would fail a
correct app. The author applied the design's marker without raising the conflict with the 2026-12-01 rule.
Rule: A "from #N" marker with a design issue N needs a sentence in design/ saying what it means and naming the dev
issue that builds it. If there is none, use the dev issue's number or raise the conflict in the hand-off.

### 2026-12-24: The new Status paragraph says "the rest holds now", and AC5 does not (#712, judge_ux round 2, usability)
The sign-in Status paragraph (acceptance.md:49-53) ends "AC11's sign-up-off part, AC13's ... condition and AC16 apply
from #805; the rest holds now." AC5 (acceptance.md:174-175, the seed hint "Пользователя создаёт скрипт seed, см.
README") is one of "the rest", but the same file's States row (:98) says the hint is "until #223 ... dropped by #223",
`auth.md` F1 empty states say "From #223 none", and `apps/web` has no such string (grep "seed" in `lib/copy.ts`: no
hit). A tester who trusts the Status line runs AC5 on main and fails a correct app, the same failure the round-1
finding was about. The paragraph's "every other check holds" was written without walking AC1-AC16 against the app.
Rule: A sentence that says which checks hold now is a claim about each check; walk every AC against the app on main
(or against the file's own "until"/"dropped by" rows) before writing it, or scope it to the checks it names.
### 2026-12-23: Release claims written against a main that had moved (#719/#724, judge_ux round 1, usability)
The A-items were applied as judged, but #718 (fe914e9, "count the status text gap from the alert's set time") merged
to origin/main at 20:51, after judge_design passed and before the author phase. The notes now tell dev that the gap
clause of AC117, AC120, AC123 and AC125 "is expected to fail in the re-set case until #718", that the app "counts the
gap from the event's dispatch" (ia.md FU39 item 1), lists #718 as open (ia.md FU39 "Open after it",
lesson-environment.md :534, :871), and cites environment-panel.tsx lines (:345-350, :410) that #718 moved. A tester
on main would read a passing check as an expected failure.
Rule: Before writing "until #N", "in the app since #N" or a code line reference, `git fetch` and check each named
issue's state and each cited line on the current origin/main; a claim the fetch contradicts goes back to the
orchestrator, not into the notes.

### 2026-12-23: New states left out of the R6 "drawn only in" list of Accessibility notes (#734, judge_ux round 1, consistency)
The nine `#state-key-*` states were added to the States table, the Prototype paragraph and line 69, but the R6
bullet of the lesson acceptance Accessibility notes (acceptance.md:1794-1799) still says the history is drawn only
in the `history-*` and `checks-weak` states and a quiz row only in `#state-quiz`, `#state-quiz-*` and the two
history quiz states. Seven key states draw the history and `#state-key-long-title` draws the quiz row
`analysis-quiz`, and the bullet names no "before #613 no key block" boundary, unlike #36, #37, #39 and #40.
Rule: For new states, grep every "only ... states" and "drawn only in" sentence of the page notes (the R6 bullet
first) and add the new states or the new release boundary there.

### 2026-12-24: The rail's disabled "Сбросить" on practice is not in the README's `.rail-reason` (#764, judge_ux round 2, consistency)
README "Frame, steps and workspace" says a disabled own control of the rail, "exam mode, practice while the environment
is down" by name, stands with its reason in `.rail-reason`, and the type scale gives that reason `text-xs`. lesson-quiz
`exam` does it; lesson-practice `starting` and `env-error` put `p.disabled-reason` straight into `.rail-own`. Measured at
1440px: 14px text 16px below the button on practice, 12px text 6px below it on quiz.
Rule: When the README names a wrapper for a control, grep that wrapper on every page the sentence names, in the state that
shows it, before setting `Status: ready`.

### 2026-12-24: "Повторить" of the theory error Alert became outline (#764, judge_ux round 3, consistency)
The redrawn lesson-theory `text-error` Alert has "Повторить" with `data-variant="outline"` (prototype.html:70). Before #764 the
same button was `secondary`, as it still is in the error Alert of dashboard, catalog, my-courses, account, sign-in and sign-up.
The notes state no reason, so a dev building the ready page would give one Alert a different button.
Rule: When a page is redrawn, copy a shared component's markup from another ready page and grep its `data-variant` and
`data-size` across `design/pages/` before setting `Status: ready`.

### 2026-12-24: The theory load error Alert lost its heading title (#764, judge_ux round 4, consistency)
The redrawn lesson-theory `text-error` Alert has `<p class="alert-title">` (prototype.html:69) with no `text-sm`, no `tabindex="-1"`
and no id. Before #764 it was `h2.alert-title.text-sm#text-error-title[tabindex="-1"]`, as README "Alert" (which names the lesson
text load error), `ia.md` R2 ("Fails again" focuses that h2) and the error Alerts of dashboard, catalog and my-courses still require.
A dev building the ready page would have nowhere to put focus after a failed retry.
Rule: When a page is redrawn, diff each shared component against the version on `main`, tag, id, tabindex and class included, not
only its variant; a load error title is always the heading README "Alert" describes.

### 2026-12-24: The exam scrolls its focused heading out of the window when the strip does not stick (#764, judge_ux round 4, accessibility)
`focusInView` in lesson-quiz (prototype.html:599-605) puts the target under the bottom edge of `.quiz-progress`, stuck or not. Since
the strip became `position: static` below 30rem of height (proto.css:1096), that edge is far above the window. At 320x256 and
1280x480 each "Следующий вопрос", "К отправке" and "Отправить ответы" leaves the focused element 299 to 1206 px above the window
(WCAG 2.4.7, 2.4.11). "К отправке" also fails at 375x667, where the strip has scrolled away with its card.
Rule: When a sticky element changes, grep every script that measures it; after each control that moves focus, measure the target's
box at 320x256, 375x667 and 1280x480: it must be inside the window.
