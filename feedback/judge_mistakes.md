# Judge Mistakes

Methodology lessons for reviewing. Seeded with review-discipline lessons; append new
project-specific ones as they are found.

### 2026-11-17: A judge's rough word-count estimate became the author's printed figure (#45)

Pedagogy round 1 estimated L3's "Как проверяется" at "3,500-4,000 words by line density"; the whole L3 task.md
is about 3,370. The author used the estimate as input and printed "около 4 300 слов", which cost a round.
Rule: A number a judge puts in a fix target is measured, not estimated (Grep `\S+` with `offset` counts words
without a shell); if it is only an estimate, the fix target says "count it" instead of giving the figure.

### Rubber-stamp PASS without reading the code

Returned PASS without actually reading the changed files; a resource leak shipped.
Rule: Always read the actual changed files. Check resource management explicitly. If you cannot
read the code (it lives on a remote host or an un-checked-out branch), FAIL / CANNOT-CERTIFY -
never PASS on the description.

### Wrong attribution - blamed the coder for the architect's flaw

The architect designed something unworkable; the coder implemented it faithfully; the judge
blamed the coder for the resulting workaround.
Rule: When you find a FAIL, trace design vs implementation. If the coder followed the design
correctly, it is an ARCHITECT mistake, not a coder mistake.

### Missed a broken import / missing file

A new package imported a module that was never added; every judge PASSed; the program would
have crashed on startup with an import error.
Rule: Every review includes a basic "do all imports resolve to real files?" check.

### Accepted a self-referential guardrail as proof of safety

A change validated its output by re-deriving it with the SAME code that produced it, and the
comment claimed this made an outage "impossible". PASS on that trust would have been wrong.
Rule: Do not accept a guardrail's self-comparison as a correctness guarantee. Independently
enumerate everything downstream re-derives from the changed data and confirm each is handled or
provably not affected - from the real consuming code, not the author's comment.

### A decision rule safe at one corner, harmful at another

A rule was correct at the single state the reviewers happened to walk, but harmful at the
opposite end of another axis.
Rule: For any decision/threshold rule, walk BOTH ends of every state axis it depends on before
PASS. Name the corners you checked. A PASS that only exercised one corner is incomplete.

### An acceptance test that cannot fail on the old behavior tests nothing

A test named to guard a fix passed on both the fixed AND the broken version - it started from a
state where correct and incorrect behavior coincide.
Rule: For every test that claims to verify a constraint, ask "can this fail on the OLD/broken
behavior?" Require a negative run: a starting state where correct and incorrect behavior
DIVERGE, so the assertion distinguishes them.

### Green tests + clean compile ≠ the program runs

A module with a module-level use-before-definition compiled and passed all unit tests, but
could not start - the tests never imported the whole module.
Rule: When the tests do not import the module as a whole, do not treat passing tests as proof
it runs. Require at least one whole-module import/self-check. If none exists, FAIL on acceptance
completeness regardless of how many unit tests pass.

### Asserted a mechanism/symptom not verified in the actual source

A round-1 FAIL described the wrong failure mechanism (a call that "raises" actually failed
silently on a background thread), which sent the next fix chasing the wrong layer - and told
reviewers to watch for a symptom that could never appear.
Rule: Before asserting HOW something fails, read the actual call and confirm the failure mode
(synchronous vs silent/threaded). A wrong symptom is a wrong detector.

### 2026-10-27: A judge condition listed an incomplete value set (#15)

Round-2 accuracy condition 1 gave the L5 `instructionFiles` values as three
(`claude-md-or-agents-md`, `claude-md-and-agents-md`, `managed-only`); the memory page lists four
(also `claude-md`). The architect copied the condition verbatim, so the omission reached the design.
Rule: When a condition dictates an enumeration (values, scopes, versions), copy the full table
from the source and say "complete list" only after counting its rows.

### 2026-10-28: A judge's prescribed fix wording was itself inaccurate (#15)

Round-4 accuracy FAIL on L6 theory.md:70 prescribed "no prompts; only deny rules, ask rules and the
few actions no mode auto-approves stop a call". The lesson-author copied it. permission-modes says
those actions "get a prompt or a denial" even in bypassPermissions, and the permissions mode table
says bypass "Skips permission prompts, except for the actions no mode auto-approves". So "запросов
нет" was false, and the round-5 text was wrong because of the judge.
Rule: A fix wording in a FAIL is a factual claim too. Check it against the source sentence by
sentence before writing it, and quote the source's own verb (prompt or deny, block, skip).

### FAILed a hunk on an unverifiable direction-of-drift claim

FAILed an out-of-scope edit as "pushes a new value onto a shared surface" when it was actually
reconciling a stale mirror toward the already-live value - reverting it would have re-introduced
the drift.
Rule: An edit to a shared surface is only a "live change" if it differs from what is ALREADY
there. Establish the direction of drift first. If you cannot check, state the conditional
instead of issuing a FAIL whose severity hinges on the unknown.

### 2026-10-28: PASSed a design whose post-merge step was impossible on the real repo (#23)
The operations judge passed #23's design, including "Stepan adds pipeline-types to required
checks", without checking that the private free-plan repo supports branch protection (it does
not: 403). The flaw surfaced only in code review.
Rule: For every "Stepan does X after merge" step, run the read-only check of X against the real
repo/host during design review.

### 2026-10-29: Accessibility judge missed 2.5.7 on the pane split in rounds 1-2 (#50)
F9.3 "drag, or focus the handle and use arrow keys" was in the design from round 1; the accessibility
judge reviewed keyboard paths only and did not check WCAG 2.2's new pointer criteria, so the gap surfaced
in round 3 and cost a review round.
Rule: In judge_design, check every WCAG 2.2 addition (2.4.11, 2.5.7, 2.5.8, 3.2.6, 3.3.7, 3.3.8) against
every flow in round 1, not only the checklist's design items.

### 2026-10-29: Usability judge checked `?tab=` on arrival only (#50, judge_ux round 1)
Round 1 U3 asked the lesson to honour `?tab=` on arrival but did not check the other half of the same
control row ("`?tab=` updated" when a tab is selected), which F2.4 depends on. It surfaced in round 2.
Rule: When a finding concerns URL state, check every control row that reads or writes it, and click the
control to see the URL change, in the same round.

### 2026-10-29: Usability judge never ran simulated actions from a non-default tab (#50, judge_ux rounds 1-2)
Rounds 1-2 clicked "Проверить" and the status actions only from the default Теория state, so nobody saw
that every `data-goto-state` transition resets the left tab to Теория, against A17 and AC7. It surfaced in
round 3, once `?tab=` made the reset visible in the URL.
Rule: In judge_ux, run each state-changing control from every left-pane tab and compare the selected tab
and URL before and after against the acceptance notes.

### 2026-10-30: Pedagogy judge diffed task text against checks but not against the outcome verb (#42)
In round 1 the pedagogy judge confirmed that L4's "Готово, когда" matched its check one to one and stopped there. It
did not ask whether that text, together with the check's per-rule file and field messages, already handed over the
answers the outcome "Находит" expects the learner to produce. The problem surfaced in round 2 and cost a round.
Rule: After the 2.6 diff, read the task text and the check's message on the untouched starter as the learner sees
them. For every outcome verb (find, choose, place), state what is still left to do. If the answer is "nothing", FAIL in
round 1.

### 2026-10-30: A prescribed fix modelled the tool's regex but not its input (#41)

Round-1 assessment FAIL on the L2 import resolver prescribed "tokenize exactly as Claude Code does:
the regex, cut at `#`, `\ ` to space". The same `strings` dump showed the regex runs on marked `text`
tokens and on HTML comments after stripping. The designer applied the prescription faithfully, and
eight glued forms (`**x:**@path`, `<!-- c -->@path`, ...) still passed in round 2.
Rule: When prescribing "do what the tool does", read the whole function around the regex: what it is
applied to, which tokens are skipped, what transformations happen first. Prefer prescribing a superset
that is stricter by construction, and give a corpus to compare against, not only the cases found.

### 2026-10-30: Round-1 fix targets prescribed forms, and round 2 found the neighbours (#42)

Round-1 assessment B4 prescribed "no new top-level module or package under `src/`", and B3 prescribed a list of
banned calls. The architect implemented both faithfully. A sourceless `.pyc`, a stub inside an existing module, a
`sys.modules` alias and `runpy.run_path` then passed in round 2.
Rule: A blocking item's fix target names the effect to observe: no stand-in for the package, no code of that
package executed. A list of forms is at most an example. Before writing the fix, try two neighbouring forms against
it. This applies the #41 lesson ("prefer a superset stricter by construction") to every evasion finding, not only
to parsers.

### 2026-10-30: Accepted a residual bound counted in lines without bounding line length or exempt line types (#42)

Round-2 assessment prescribed "the residual paraphrase is bounded by 3 untagged lines plus 10 words per memory line".
s4 counts untagged lines but neither their length nor `#` headings. So in round 3 one untagged line or one heading
held a paraphrase of all ten moved rules, and the bound in 12.2 was not a bound.
Rule: A bound stated in units (lines, files, calls) is a bound only when each unit is also bounded in size and no
unit type is exempt. Before prescribing or accepting it, fill one unit with the whole forbidden payload and run it.

### 2026-10-30: Round-1 variant list for `make check` named only one rule (#42, judge_content round 2, assessment)

Round-1 assessment B1 stated the right effect ("a target that does not run both cannot pass") but its example variant
set planted only A1 violations. The designer implemented it with three column-0 A1 lines, and in round 2 a target with
the real suite plus a one-line `grep` for `^(import|from) invoices` passed. The B2 prescription ("run the pristine starter
tests") likewise did not say "and nothing else in that process", and a new test file monkeypatching a starter class
passed.
Rule: When a prescription includes example variants or a construction, write the cheapest stand-in that would satisfy
exactly those examples (grep for the planted line, monkeypatch from a sibling file) and run it against the prescription
before sending the FAIL. If it passes, the examples are not the fix.

### 2026-10-30: Accepted on paper that a message-forging grep would fail, without running it (#42, judge_content round 3, assessment)

Round-2 C2 said a `grep -n | sed` stub that copies the learner's message "fails (2)/(3) unless it grows into an AST
linter", and prescribed "plant A1, A2 and A3" without saying "every form". The designer planted one drawn form per rule.
In round 3 a 12-line grep forger passed 10% of runs. The prescription was the gap, and so was the untested claim.
Rule: Every "this stand-in would fail" in a FAIL is a test to run before sending it, not a judgement. When the
construction samples from a set, state whether the whole set or one draw is required, and compute the stub's pass
rate per run from the per-member results.

### 2026-10-30: A non-blocking note diagnosed only one of the files its sentence covered (#42, judge_content round 3, accuracy)

Round-3 accuracy note 3 said that "Правка, пропуск или удаление стартового теста ничего не меняют" was untrue only for
`tests/test_late_fee.py`. It did not check `verify_pokayoke.STATIC_TEST_FILES`, which also lists `test_statement`.
The designer narrowed the sentence to `test_statement.py` and `test_api.py`, which made it false for the very file the
note had missed. That cost round 4.
Rule: A note that says a sentence is wrong "only for X" is a claim about every other case. Before writing it, grep the
constant or stage that decides each case, even when the note is non-blocking.

### 2026-10-30: Security judge prescribed a per-file allowlist and missed sign-out revocation in round 1 (#29)

Round 1 F6 prescribed a file-level allowlist for the DAL guard, which exempts every later export of an
allowlisted actions module; round 1 also never checked that any test proves sign-out deletes the server
session. Both surfaced in round 2 and cost a review round.
Rule: When prescribing an allowlist, key it by the smallest unit the check can see; for every auth flow,
check in round 1 that a test asserts the server-side state, not only the browser's.

### 2026-10-30: Architecture judge listed shadcn drift by example, missing font size and state styles (#29)
Round 1 named control heights, the card and the dark input fill as the radix-nova drift, from default-state
screenshots. The input's `md:text-sm`, the unstyled `aria-disabled` busy button and the translucent hover fills were
in the same class strings and surfaced only in round 2, costing a round.
Rule: When a finding is "vendored component differs from the design system", read the whole class string against
the matching proto.css rules, every state included, and list every item in round 1.

### 2026-10-31: Round-1 citation grep listed forms by example, missing "design N.N" and review ids (#86, architecture)
Round-1 F1 grepped "design file", "design Dn", "design section n" and "research §n" and listed 33 hits. The same class
in "design 4.Q5", "(Arch A4)", "O N2", "decision A8" outside `design/flows/`, "round-n advisory" was 37 more lines;
the architect fixed the 33 and round 2 was spent on the rest.
Rule: For a "class of references" finding, grep the class with several neighbouring forms (section numbers, decision
ids, review finding ids) before sending round 1, and state that the list is an example and the effect is the target.

### 2026-11-11: Six design rounds checked the call line's flags but not that the call carries the contract (#43, assessment)
Design-review assessment rounds 1-6 for #43 attacked every C3-C10 flag rule and passed, but none asked whether
`role-call` fails when `call_role` never gives the role its contract. It surfaced only in judge_content, where
removing `--append-system-prompt-file` from the reference still passed both L2 command checks.
Rule: For every learner artifact an outcome names, run in round 1 the variant where the graded code ignores
that artifact entirely, and require that some check goes red.

### 2026-11-04: Round-1 accuracy prescribed "earlier stage name (case-insensitive)" for FROM without reading BuildKit (#44)
Round-1 A3 listed "earlier stage name (case-insensitive)" among the FROM forms. The architect copied it as F2 [J-acc].
BuildKit lowercases the declared name (`parseBuildStageName`: `stageName = strings.ToLower(args[2])`) but looks up the
FROM base with the raw string (`addState`: `dss.statesByName[ds.stage.BaseName]`); only `COPY --from` lowercases the
query (`findStateByName`). So `FROM Build` after `AS build` is not a stage reference, and as an image name it is
invalid (path components are `[a-z0-9]+`). The case-insensitive lookup belongs to COPY --from, not FROM.
Rule: Every value in a prescribed closed set is a claim. Before sending it, quote the vendor source or doc line for
each member, and check which code path (FROM vs COPY --from) the behaviour belongs to.

### 2026-11-04: A round-1 prescription said two rules "separate" a race, and they were tested only against the named forms (#44, judge_design round 2, assessment)

Round-1 S3 prescribed rule a and rule b and said they "separate" sleep-first and check-write-sleep from the honest
forms. That was tested against exactly those two attack forms. In round 2, an unlocked check, then the delay, then an
unlocked recheck and write passed every rev-2 rule 30/30, and so did a racy pending set. The architect had deleted
the residual on the strength of the prescription.
Rule: Before writing that a prescribed rule closes an attack class, run it against the class's neighbours: the race
moved before or after the delay, each lock removed from each honest form, a fast-path precheck added. Name the forms
you ran it against. "Separates X and Y" should read "separates X and Y; neighbours Z not tested".

### 2026-11-09: Accepted a focus fallback placement without checking the element that is "never removed" (#69, accessibility)
In judge_design round 3 the accessibility judge accepted design note §3.2 "`.check-row-panel`: its row button"
as the prototype fallback, and checked only the controls B8-B14 list as removed. The row button itself is
swapped markup in the prototype, so a focused row button falls to `main`. This surfaced only in judge_ux.
Rule: When a design says "X is never removed, so focus stays", check how the prototype draws X across
states. If it is per-state markup, require a fallback that covers X itself, and a test pair that focuses X.

### 2026-11-03: Round-1 note asked the README to claim "h3 on pages" from the element rule alone (#83, judge_design round 2, consistency)
Round-1 consistency note said the README `text-lg` row "should mention page-level h3" because `proto.css:114`
sets `h3 { font-size: var(--text-lg) }`. No page renders that: the only page h3 outside prose is "Чему научитесь",
which `proto.css:520` (`.outcomes > h3`) and the app (`module-section.tsx:33`) draw at `text-sm`. The researcher
wrote the note in and the check now asserts the false text. That cost round 3.
Rule: Before a note asks a README "Used for" cell to name a use, grep the element on every page and in the app
and confirm at least one instance computes to that step; an element default that every use overrides is no use.

### 2026-11-02: Named KELVIN SIGN as the case that needs NFKC without checking `toLowerCase` (#31, security)
Round-2 N1 direction named `Checks` and KELVIN SIGN as the unit cases of the folded check. The architect wrote a
mutation row "lower-case without NFKC -> KELVIN SIGN red". In JS `"K".toLowerCase()` is already `"k"`, so that
case stays green under the mutation; only fullwidth (and LONG S, U+017F) need NFKC. Caught in round 3, non-blocking.
Rule: When a direction names example inputs for each step of a transformation, run each input through each step
alone (a one-line `node -e`) before sending, so every named case really depends on the step it is meant to test.

### 2026-11-02: Prescribed a compose guard on the source file's syntax, checked against rendered output (#31, operations)
Round-2 A2 asked the isolated-recipe guard for "no `name:` on networks and volumes". The guard parses
`docker compose config --format json`, which renders `name:` on every network and volume, so the faithfully applied
wording can never pass. Found in round 3; it fails closed, but it would have stalled S39.
Rule: When prescribing a check on rendered config, run the render once and phrase the property on what it actually
prints (here: every name starts with the project prefix, none external), not on the source file's syntax.

### 2026-11-02: Prescribed the protected set as the academy stack, not "everything this run did not create" (#31, security)
Round-6 blocking 1 told the architect to define the owner set as the academy objects (by label, name, image) and to
forbid effects on it. The architect applied it faithfully, so in round 7 Stepan's other projects' containers (env
secrets) and the images his stack runs but does not build (`postgres:17.6-alpine`) were still open to a bare inspect,
exec or retag. That cost a round.
Rule: When prescribing a protected set for an agent on a shared host, start from the complement ("everything this run
did not create") and name the owner's known objects as detection subsets. Before sending, ask what else on the host
holds secrets or feeds the owner's stack.

### 2026-11-04: Usability judge checked the summary rule but not the design note's drawn examples (#72, judge_design round 2)
Round 2 checked A72-6 and A72-8 against #69 at the rule level and did not recount the §5.2 states. In those
states, "№ 3" ("1 из 2") is expanded into a three-item panel. Found in round 3.
Rule: When a review checks a counting or summary rule, also recount each example state the design note names
for the author phase, not only the rule text.

### 2026-11-04: Walked only some prototype samples against the icon and count rule (#72, judge_design round 2, consistency)
Round 2 checked the dashboard `attempts-mixed` rows against A72-8 but not the lesson samples of the same
design note. `history` gave "№ 3" "1 из 2" while `history-open` expands it to three items; it surfaced in
round 3.
Rule: When a rule maps summaries to items or icons, recount every sample state in the design note that names
both, on every page, not one table of them.

### 2026-11-04: Recounted the samples but never followed the prescribed links between them (#72, judge_design rounds 1-3, usability)
The design note's single dashboard-row href (`#state-history-deep-link`) was there from round 1. Three rounds
checked the deep-link table and the sample summaries but not which lesson state each dashboard sample row
opens, so the running and no-result rows landing on an expanded attempt surfaced only in round 4.
Rule: In judge_design, for every cross-page link the design note prescribes, walk each source sample to its
target state and check it against the arrival table row for that sample's case.

### 2026-11-10: Round-2 measurement of a name carried focus from the previous state (#72, judge_ux round 2, accessibility)
Round-2 `plain.mjs` loaded `#state-history-deep-link-plain` and then `#state-history` in the same page by hash, so
focus on `#attempt-2` carried over and the report (and then acceptance.md:797) said Chromium names the plain item
in `#state-history`. A fresh load of `#state-history` gives the unfocused `li` no name. Found in round 3.
Rule: Measure each state in a new browser context and print the `focused` property with every computed name.

### 2026-11-04: Prescribed `data-select-tab` on a goto control without tracing Back (#70, judge_design round 2, consistency)
Round 2 asked "Пройти квиз" to carry `data-select-tab="tab-quiz"` after tracing only the forward path through
`gotoState`. Once the tab changes after the push, the page script writes the new `?tab=` into the new history entry.
Back then changes the query too, Chromium fires `popstate` with no `hashchange`, and proto.js leaves the state
unchanged. Round 3 found this by running it, and the round-2 prescription was part of the defect.
Rule: Before prescribing a prototype attribute, run the control in a browser: forward, Back, reload. Check that
the URL query and the hash both round-trip, and that the listener the code relies on actually fires.

### 2026-11-04: Usability round 3 fixed the refusal notice but not the refusal in the panel (#70, judge_design round 4, usability)
Round 3 item 3 flagged that the refused-send notice claimed the answers were checked, and stopped at the notice.
The panel-shown end of the same refusal (`quiz.md` Error states) still renders F15.4's result block, "Верно C из
Q. Нужно K. Ответы остались выбранными.", for another tab's attempt. The usability judge also walked "focus in/out"
in rounds 2-3 without the pointer-only Safari case, where focus is `body`. Both surfaced in round 4.
Rule: A finding about what one surface says of an event names every surface that reports that event in the same
round; and every "focus in/out" walk includes a Safari mouse learner whose focus is `body`.

### 2026-11-04: Usability round 4 named the refusal's panel and notice but not the check bar (#70, judge_design round 5, usability)
Round 4 item 2 asked the refusal to say the same fact in the panel and the notice, right after the lesson "name every
surface". The check bar is a third surface of the quiz state ("Check bar after a quiz send", P7/P8), and a refusal that
finds the quiz passed or closed is in none of its rows. It surfaced in round 5.
Rule: Before sending a "surfaces of an event" finding, grep every table and rule keyed on that event's outcomes (here
`quiz.md` P6-P8 table, notice table, focus table) and list each one in the finding.

### 2026-11-04: Accessibility judge passed round 5 with the open user menu implicitly "in the panel" (#70, judge_design round 6)
Round 5's away rule ("panel hidden or focus in terminal/editor") already made the open top-bar user menu "not
away", and the accessibility judge passed it. The menu is a Radix modal menu (focus trap, `aria-hidden` on the
rest), so the focus move to the result block cannot happen and the outcome goes unannounced. Found in round 6.
Rule: For any rule that moves focus on a background event, walk every open overlay on the page (menus,
dialogs, popovers) and check in the app's component source whether it traps focus before passing.

### 2026-11-04: Accessibility judge passed the notice behind modal menus without reading `hideOthers` (#70, judge_design round 7)
Round 6 classified the "Действия" menu and the reset AlertDialog as away with the outcome announced by the quiz
notice, and the accessibility judge accepted it. Both modals call `aria-hidden` `hideOthers`, which spares only
`[aria-live]` nodes, and the notice container is `role="status"` only, so the announcement is lost while the
modal is open. Found in round 7, a round later than it could have been.
Rule: For every live region that must announce while a modal is open, read the modal library's hide routine and
confirm the container matches what it spares (attribute, not role) before passing.

### 2026-11-04: Usability judge walked "focus stays" without the controls the same answer removes (#70, judge_design round 8)
P8's removal of "К окружению" / "Переподключиться" and the row's "Пройти квиз" after a pass or close were in the design
from rounds 4-6. "Focus stays where the learner put it" when away (check bar and Проверки away with the panel hidden)
came in round 6. Rounds 6-7 walked the away places but never asked whether the answer removes the focused control,
so focus could fall to `body` and nobody saw it until round 8.
Rule: For every "focus stays" rule, cross every place it keeps focus with every control the same event removes
(grep the "goes", "removed" and "no action" sentences and #69's B-table), before passing.

### 2026-11-04: Accessibility judges passed the quiz notice markup without checking the app Alert's default role (#70, judge_design round 8)
The notice composition ("an Alert ... inside a `role="status"` container", `quiz.md:442`) stood through several
accessibility rounds. In rounds 7 and 8 the container's own attributes were checked, but not the role of the component
put inside it. The app's `Alert` defaults to `role="alert"` (`alert.tsx:36`), so a faithful build nests an assertive
region inside the polite one. Found in round 8.
Rule: When reviewing a live container, also read the default ARIA role of every app component the spec puts inside it,
and confirm the spec removes it or justifies keeping it.

### 2026-11-10: Consistency round 1 listed three shadcn departures and missed `outline-none` (#70, judge_ux round 2)
Round 1 FAILed the RadioGroup/Checkbox bullet for three departures but did not walk the full upstream class
string. The designer then wrote "changes exactly these classes, nothing else", and upstream's `outline-none`,
which would hide the app's base-layer focus ring, was still missing. Round 2 found it. That is the #29 lesson
again.
Rule: When a FAIL concerns departures from a vendored component, list every upstream class token as kept,
changed or removed in the FAIL itself, so the fix cannot claim to be complete without covering all of them.

### 2026-11-04: Prescribed a string-length check before `timingSafeEqual` over UTF-8 bytes (#32, security round 1)
Round-1 S-N1 prescribed "compare the expected MAC's base64url string (length check, timingSafeEqual over string bytes)".
The architect applied it word for word. String length is not byte length: a percent-decoded non-ASCII character keeps
the string length at 43 and makes the UTF-8 buffer 44 bytes, so `timingSafeEqual` throws `RangeError` on a pre-auth
path. Round 1 also did not check that the new upgrade listener catches errors and adds a socket `error` listener.
Both surfaced in round 2.
Rule: Before prescribing a crypto comparison, state the input's charset and its byte-length check, and name what
the primitive throws on. For every new pre-auth socket handler, check error containment in round 1.

### 2026-11-04: Prescribed a standalone smoke inside the clone, where Node resolves the workspace's node_modules (#32, judge_design round 2, operations)
Round-1 O-B1 prescribed copying the built server into `<clone>/apps/web/.next/standalone/apps/web/server` and importing
it there. From that path Node walks up into `<clone>/apps/web/node_modules`, so `yaml`, `drizzle-orm`, `better-auth`
and `@academy/db` all resolve; only `zod` (not a web dependency) failed. The architect applied it, and design 3.1 then
claimed "a new npm import turns it red". Copied out of the clone, every untraced package fails.
Rule: A layout smoke runs in a copy outside the repository tree. Before prescribing it, try two neighbouring imports
(a direct dependency of the package, a workspace package) and confirm both fail there.

### 2026-11-04: A planted-object proof that the old behaviour also passes (#32, judge_design round 2, operations)
Round-1 S-N8 asked to prove "preflight before the trap" with a planted academy-t32-labelled object surviving the
refusal. The teardown never removes a label-only volume (it removes MANAGED objects, `academy-t32_db-data` by name and
`:t32` images; `down` has no `-v`), so in a simulation the trap-first order also prints STOP, exits 1 and keeps the
volume. R-PREFLIGHT could not fail.
Rule: For a "survives" proof, plant an object the old code path would actually remove (read its removal list first)
and also assert the old path's own output (here no TEARDOWN or RESULT line) is absent. Simulate both orders first.

### 2026-11-04: Three architecture rounds accepted `term.reset()` without reading xterm's own doc of it (#32, judge_design round 4, architecture)
"The client resets the terminal and writes the snapshot" was in the design from round 1. Rounds 1-3 walked the state
rows but never opened xterm 6.0.0's `reset()`, whose doc says it keeps queued input and the parser state
(`CoreBrowserTerminal.ts:1260-1267`). The source was in the scratch clone's `node_modules` all along. It surfaced only
in round 4, once the A3-B1 test made a queued write at the switch explicit.
Rule: For every library call a state row depends on (reset, dispose, close, pause), read its doc comment and body in
the installed version during round 1, and say what it does to queued work.

### 2026-11-04: Round-1 prescription for the "never counted" floor dropped #15's safety condition (#68, judge_design round 2, security)
Round-1 architecture finding 1 prescribed the ADR-0001 floor as a bare list ("format errors, stage-0 rejections,
platform `error` results") and the round-1 security review did not check it against #15 §2.5.6, which exempts a
format error only when the run is "rejected ... before any key comparison" (bug-hunt: "not scored"). The architect
applied the list faithfully, so the contract now makes any result an implementer labels "format error" a free,
uncounted probe of an enumeration-capped check. Found in round 2.
Rule: When a prescription moves an exemption from a security design into a contract, copy the condition that makes
the exemption safe (here: the uncounted result shows nothing derived from grader material), not only its name.

### 2026-11-04: Round-1 rollout prescription named a form (03/04 ready flips), not the effect (#68, operations)
Round-1 operations asked for "(a) any 03/04 lesson ready on main before #68 merges: rebase and migrate; (b) any
content PR flipping a lesson to ready rebases". The architect applied it faithfully, so round 2 found the
neighbours: main moving outside course/ (fixtures, schema), and content PRs that add a quiz to an already ready
lesson. It cost a round.
Rule: When the finding is "CI does not re-run when main moves", prescribe the effect for both sides (no PR that
touches the lesson contract or lesson YAML merges unless its head contains current main and CI ran on that head),
with the `merge-base --is-ancestor` test as the check; ready flips are one example.

### 2026-11-04: Round-2 note "run U1 on parse failure too" did not mention the raw input lacks zod defaults (#68, architecture)
Round-2 architecture note 1 offered "have U1 look the member up by the raw `kind` so it runs on parse failure too",
and security asked U1 to fail closed. Neither note said that raw YAML has not had `checks: ...default([])` applied.
The architect combined both and made a valid ready lesson without `checks:` a U1 issue. Found in round 3.
Rule: When suggesting that a check run on pre-parse data, name the parser defaults and optionals it will no longer
get and say how the check treats each.

### 2026-11-10: Round 1 compared layout rules with proto.css but never checked their cascade layer (#106, judge_design round 2, architecture)
Round 1 walked the `.lesson-layout` block against proto.css rule by rule and passed `.lesson-layout > .resizable-handle
{ display:none }`. That rule sits in `@layer components`, while the handle's class string (2.7) has the `flex`
utility, and Tailwind 4's `utilities` layer beats `components`. Round 1 also passed E-hint ("accessible description
still matches") without running the Kbd markup through Playwright's accname. Both surfaced in round 2 and cost a round.
Rule: For hand-written CSS in a Tailwind 4 app, read the layer of every rule and the full class list of each element
it targets in round 1. For every e2e assertion the design keeps, read the matcher's algorithm in the installed tool.

### 2026-11-10: Round-1 gate prescriptions were not run on a loaded host before sending (#106, judge_design round 2, operations)
Round-1 operations prescribed the per-commit loop as one `&&` chain ending in `|| echo "commit $c red"`, and the
flaky rule as "re-run alone, must be green alone". Round 1 had already seen that test go red in the full suite.
Neither prescription was run at base. In round 2 at base the chain stopped at the test step, so the build never
ran. The file alone was red twice and passed only with `--testTimeout=60000`.
Rule: Before prescribing a gate command, run it at base under the host's current load and check that each step it
lists actually ran (look for the step's output artefact). A known-flaky test's rerun rule must give green at base.

### 2026-11-10: Round-2 frame finding described `flex` as sizing the height, without checking the container's axis (#106, judge_design round 3, architecture)
Round-2 architecture blocker 1 said the frame's `flex-1` beats `flex:none` and that "with `flex-basis: 0%` the main size
comes from flex, not from `height`". The frame's container (TabsContent `flex flex-1`) is a row, so `flex` sets the
frame's width and `height` sets its cross size. The architect built revision 4's `flex:none` below 30rem on that
framing, which makes the frame as wide as xterm's own screen and lets FitAddon shrink the terminal on every refit. Found
in round 3.
Rule: Before stating what a flex declaration does to an element, read the parent's full class list for `flex-col` and
name the main axis in the finding.

### 2026-11-10: Round-3 operations prescribed a one-test flaky check from four logs, without repeated base runs (#106, judge_design round 4, operations)
Round-3 operations issue 2 gave command F, which accepts a red root test only when the lesson-markdown timeout is the
single failure. It was checked on four logs, two of them at base. In round 4, two of three fresh base runs had other
5 s timeouts (`starter-walk`, `sign-in-form`) as well, so command F said `not-met` and 8b stops the tester at base.
The architect applied the prescription word for word; it cost a round.
Rule: Before prescribing a flaky-test rule, run the full suite at base at least three times under current load and
list every test that timed out; prescribe for the class of failure seen, not for the one test seen first.

### 2026-11-09: Round-1 construction for blocker 1 contradicted blocker 2 of the same report (#101, judge_design round 2, security)
Round-1 security blocker 1 offered "the sweep and the deadline mark as `error` only the included checks that have no
committed result", while blocker 2 of the same report said a missing result after the grader started is counted. The
architect applied both; the deadline then labels a started check whose runner failed as an uncounted platform stop.
Found in round 2.
Rule: When one report carries two prescriptions over the same rows, run each prescribed construction against the other
finding's fix target before sending.

### 2026-11-09: Prescribed a per-commit code rollback without checking how PRs land on main (#101, operations)
Round-1 operations finding 3 prescribed "revert commits 4-9, keep commit 3". The architect copied it into 5.6. Main
is squash-merged (`git log --first-parent` has one commit per PR and no merge commits), so after the merge those
commits are not in main's history; the only revert available on main is the whole squash commit, which deletes 0002
and fails `check-append-only.sh`. Found in round 2, non-blocking because the append-only guard fails closed.
Rule: Before prescribing a rollback or any step that names commits of a PR, run `git log --first-parent` on main
and phrase the step for the merge method the repo actually uses (here: revert the squash commit, then restore
`packages/db` from it, as one PR).

### 2026-11-10: Counted a header line as a record in a read-only rehearsal (#113, judge_design round 1, operations)
Round 1 reported `docker buildx du --filter 'type!=exec.cachemount'` as "223 records selected"; the file had 223
lines including the `ID RECLAIMABLE SIZE LAST ACCESSED` header. The real count is 222 (194 regular + 27
source.local + 1 frontend, which the same report listed), 223 without the filter. The architect copied 223 into 2.4,
R-1 and R-U1, so the design's evidence does not add up.
Rule: Count records by a per-record key (`grep -c '^ID:'` on `--verbose`), never `wc -l` on a table, and check that
the parts sum to the total before reporting it.

### 2026-11-10: Judged the deploy store mount by the pnpm counter, not by the metric of the issue (#113, judge_code round 1, operations)
Round 1 passed 5c6880c and wrote that the workspace deploy step "is the same with and without the store mount",
because deploy printed `downloaded 0` and the image check exited 0. That counter reads the same in both variants,
so it could not show a difference. The issue is about build-cache growth, and the deploy record in
`docker buildx du --verbose` is about 117 MB with the mount and about 280 MB without it (architecture judge, then the
tester's M1/M2). The mount had to be restored in 1ac739d.
Rule: When a change is judged "no effect", measure it with the metric the issue is about (here the new build-cache
record of the step, matched by before/after ID diff), not with a proxy that prints the same value in both variants.

### 2026-11-11: Operations' own fault proxy buffered whole responses, and two rounds did not notice (#130, operations)
`fault_proxy.py` (ops r1) reads the whole upstream body before answering. That passed in rounds 1-2 because the
snapshot was fast then; on 2026-11-11 its 54.8 s index transfer turned every apt try into a 30 s no-data timeout,
so the harness the design reuses could fake a stall in a no-fault positive control. Found in round 3.
Rule: A judge's harness that sits between a client with a timeout and a real upstream streams its pass-through,
and its positive control is rerun whenever the measured case depends on upstream speed.

### 2026-11-12: Four design rounds measured the fetch stage only under faults on the whole source (#130, operations)
judge_design rounds 1-4 checked `--error-on=any` against the snapshot faults and the "unexpected size" case, but never
against a fault on one suite of the live archive that the fetch stage does not need. That case was green before and
gives up at 215 s now; it surfaced only in judge_code.
Rule: For a change that makes a partial failure strict, run the old and new command with only one non-essential part
failing (one suite, one host) in judge_design round 1, and compare the exit codes.

### 2026-11-10: Suggested fix wording carried an unchecked absolute (#72 merge, judge_design round 2, consistency)
The round-2 consistency report proposed ""run" in these docs is only the row above" as example wording for
`ia.md:32`; the fix adopted it, and round 3 found other senses of "run" in `design/flows/` (`progress.md:92`,
`:358`, `dashboard.md:47`, `auth.md:44`). The judge had grepped only the attempt vocabulary, not the word itself.
Rule: Grep every word a suggested fix makes a claim about before proposing the wording.

### 2026-11-16: Round-1 accuracy checked the Explore facts but not the outcome sentence that used them (#45, judge_design round 2, accuracy)
In round 1 I confirmed the sub-agents page ("Explore and Plan start without your CLAUDE.md files") and the quiz topics.
I did not read O2, which said each fact, F4 and F5 included, reaches Explore with the files of that fact, while the key
puts F4 and F5 at launch. The pedagogy and accuracy judges both found it in round 2. Round-1 issue 3 also prescribed
the superset by the sources it listed, so the architect left out root `.claude/AGENTS.md` and the load-changing
settings.
Rule: For every vendor fact a judge confirms, grep the design's outcome texts and keys for the feature's name and check
each sentence against the fact. A prescribed "superset" comes with the full table from the vendor page, files and
settings, counted, not with an example list.

### 2026-11-10: Design round passed a prescribed "the only way" header comment without a counter-example grep (#121, judge_design, architecture)
Design 1.1 dictated the log-fields.ts header "these four functions are the only way a field taken from a thrown value
reaches a log line"; all three design judges passed it. http/errors.ts:96, reconcile.ts:109 and main.ts:30 log fields
of our own error classes directly, so the coder shipped a false comment and judge_code had to FAIL it.
Rule: In judge_design, treat every comment text a design dictates as code: for an exclusivity claim, grep the
counter-examples before PASS.

### 2026-11-17: Round-2 ops prescribed array-form anchors without running the repo's formatter (#163, judge_design round 3, operations)
Round 2 operations prescribed the M23 array anchor `'kill -9 -1 2>/dev/null',` and counted it 1 by reasoning about the
cleanup's indented element. Biome (`quoteStyle: "double"`, enforced by `pnpm lint`) writes that element with double
quotes, so the prescribed anchor counts 0; the architect copied it and the M3 sibling into 13.3.
Rule: Before prescribing an anchor for a source form, generate that form, run the repo's formatter on it in a clone and
count the anchor in the formatted file.

### 2026-11-17: Prescribed a re-entrant trap after measuring only the leftover count (#163, judge_design round 6, operations)
Round 6 operations prescribed `trap 'kill 0' EXIT INT TERM` for the #187 helpers and checked only that no child was left.
`kill 0` signals the trapping shell too, so the TERM trap runs again: in round 7 the trap body ran 18,703 times in dash
(academy-workspace:dev) and about 6,235 times in busybox (node:22.23.4-alpine), each a SIGTERM to the whole group, until the
shell died by SIGSEGV (rc 139). No child was left, so the prescription's own check passed. The reset-first form
`trap 'trap - EXIT INT TERM; kill 0' EXIT INT TERM` runs once (rc 124 or 143, 0 left) on both images.
Rule: When prescribing a shell trap, measure how often its body runs and the shell's exit status, not only what it leaves.

### 2026-11-17: Cited tests as covering a code path they never call (#163, judge_design round 13, security)
Round 13's security note said the volume label path of `#checkedObjects` (`runtime.ts:196-197`) "is covered by existing tests
(adopt.test.ts:121, objects.int.test.ts:83-170)". Those test `objects.ts` (`createOrAdoptContainer`, `ensureNetwork`,
`ensureVolume`), not `#checkedObjects`; the architect copied the citation into RC11 and coverage T13, and round 14 had to FAIL it.
The real test of that path is `runtime-stop.int.test.ts:164-182`.
Rule: A "covered by file:line" in a judge report is read at that line first, and the line must call the function named.

### 2026-11-16: Pedagogy rounds 1-2 checked L2's overlap against 00 L5 only and missed 02 L1's placement ladder (#45, judge_design round 3, pedagogy)
In rounds 1 and 2 I checked L2 against 00 L5 and the research overlap table. I never ran the five team facts through
02 L1's ladder, which puts a "never run X" rule in a hook or `permissions.deny` and takes it out of memory. L2's key
requires F5 ("never run `make reset-spool`") in launch memory. So a learner who applies 02 L1 fails C2, and the hook
form is refused at stage 0. Round 3 found it, a round later than it could have.
Rule: For a lesson that keys where a rule or fact goes, run every keyed item through each earlier module's placement
or decision rule, not only the module the overlap table names, and read each earlier lesson's graded forms against
this lesson's stage-0 refusals.

### 2026-11-17: Pedagogy round 3 walked F2 by its prohibition and skipped its unbound first sentence (#45, judge_design round 4, pedagogy)
In round 3 I walked F2 as "converting the ini hour or quote.py's comparison to UTC needs a named file. Area." I did not
read the criterion's "или объясняет" against F2's first sentence, "Production servers run TZ `Europe/Moscow`". That
sentence bears on every use of local time, labels.py included, and labels.py is in F2's must-not set. I also passed
O2's "окружение продакшена" as an area example. Once revision 4 removed the prohibition, the sentence decided the
level alone. Round 4 found it, a round later than it could have.
Rule: When walking a note against a "forbids or explains" criterion, walk every sentence, not only the prohibition.
For every file a sentence plausibly concerns, check the note's must-not set, and check each example category in the
outcome text against the criterion.

### 2026-11-17: Round-3 static ban split string targets on `.` only; `mock.patch` also resolves `pkg:obj` (#45, judge_design round 4, assessment)
In round 3 I prescribed G-rule 3 as `stage0_g3.py`, which checks string constants by their `.`-segments. D10 adopted it
"exactly as stage0_g3 lists it". `unittest.mock` resolves targets with `pkgutil.resolve_name`, and that function also
accepts `pkg:obj.attr`. So `mock.patch("importlib:machinery.SourceFileLoader.get_data")` passes stage 0, and the
r3_getdata_stdlib oracle beats every mutant again (3/3). The same holds for `importlib:_bootstrap._find_spec`, a
loader's `get_code` run through `type(lambda: 0)`, and a bytes literal target. I had run the vocabulary against round-3
spellings only, never against the grammar of the resolver that consumes the strings.
Rule: When a static ban judges strings that some API resolves into names, read that API's parser and tokenize by its
grammar (separators, alternative forms, bytes), then run one neighbour per alternative form before calling the class
closed.

### 2026-11-17: Pedagogy rounds 1-4 walked the notes' levels but never what C2/C3 match on (#45, judge_design round 5, pedagogy)
In four rounds I walked every note against the criterion and the key's M/N sets. I never asked what the check
recognises as "the fact" (its term), or whether task.md prints it. A root index line naming `printerd-labels.md`, or
`@docs/team-notes.md`, fails C3 must-not, counted, for an honest learner. The cold reader's "does an extra copy break
it? not said" pointed at it in round 5.
Rule: For a placement check, name the token the grader matches and confirm that task.md prints it. Then walk the
honest by-products (index, pointer, import of the source document, starter files) against the must-not side in round 1.

### 2026-11-17: Round-4 tokenizer fix read one resolver's grammar; a second stdlib resolver takes `ext://` (#45, judge_design round 5, accuracy)
Round-4 assessment prescribed splitting string constants on `.` and `:`, from `pkgutil.resolve_name`, and D11 adopted it.
`logging.config.BaseConfigurator.convert()` also turns `"ext://importlib.abc.FileLoader"` into an object, and so does
the same string with a trailing `\n`. The `[.:]` split leaves `//importlib`, which is not an exact word. Test code can
reach `logging.config` through `mock.patch("logging.config.dictConfig").getter()`. The latin-1 bytes rule likewise
closes only ASCII-compatible decodes, not `.decode("utf-16-le")`. The run-time oracle was not run in round 5 (no shell);
the suite is in the judge-r5-accuracy scratchpad.
Rule: When a ban judges strings that APIs resolve into names, list every resolver reachable from the allowed imports
and from mock's own imports (pkgutil, logging.config, pickle-like loaders, codecs), not only the one in the attack at
hand. Prescribe the effect ("no literal any reachable resolver turns into a banned name") and test the construction
against a prefix form, a trailing-newline form and a non-ASCII codec before sending it.

### 2026-11-17: Round-4 fix tokenized strings by one resolver's grammar; the allowlist has Python-expression evaluators too (#45, judge_design round 5, assessment)
In round 4 I prescribed splitting string constants on `.` and `:` because `mock.patch` resolves targets with
`pkgutil.resolve_name`. D11 adopted it. I read the grammar of that one resolver only. Inside the T3 allowlist,
`typing.get_type_hints`, `functools.singledispatch(...).register` and `inspect` (reachable as `unittest.mock.inspect`)
evaluate a string as a Python expression. So a string annotation `"__import__('importlib.machinery', ...).SourceFileLoader"`
has no `.`/`:` segment equal to a listed word, and the round-3 oracle passed again at 3/3 (r5_typing_hints,
r5_singledispatch, r5_docstring_annotation). It cost a fifth round on the same class.
Rule: Before calling a string-token ban closed, scan every allowed module (to the depth the alias scan uses) for each
function that turns a string into a name or code (eval, exec, compile, __import__, resolve_name). Then run one
neighbour per evaluator found, not only for the resolver of the case at hand.

### 2026-11-16: Design rounds passed a dictated "single rounding" comment that the design's own 4.1 contradicts (#156, judge_design, architecture)
Design 4.6 dictated an unconditional "multiplying first leaves a single rounding (the division)" for split.ts; both design rounds passed it although 4.1 of the same design says the product and subtraction round on non-dyadic live inputs. The #121 lesson again; the false comment reached judge_code.
Rule: In judge_design, check every dictated comment against the design's own proof section and the live caller's inputs, and FAIL an absolute that the proof qualifies.

### 2026-11-17: Round 1 accepted the "no change" rows without walking them (#197, judge_design round 2, architecture)
In round 1 I checked the fix rows and the controls but took section 4's "native hrefs and Tab" for `:223` (E-ring) on
trust. Its Tab target depends on Radix RovingFocusGroup state set in a `useEffect`, so it races hydration like F6.
Run A pass 1 (`:223` red at `:232` on a lost chunk) pointed at it; it cost a round.
Rule: In a class-closure review, walk each "safe, no change" row against the mechanism of its first input as
carefully as the fix rows, and read any run log row that fails where the design calls it safe.

### 2026-11-18: Round-1 "unscoped old sentence" finding named one place in progress.md, not the class (#218, judge_design round 2, consistency)
Round 1 flagged `progress.md:94-99` (retry "unchanged") but not `progress.md:141-143`, which says F18.3-F18.5
"change only through the progress section's "Повторить"" and points only to the until-#220 row, while A218-10 makes
every dashboard retry re-read the whole page. The rework fixed the named place and round 2 found the neighbour.
Rule: For an unscoped-sentence finding, grep every sentence that points to the until-#220 R2 rows ("dashboard
progress section", "dashboard course error") and every "only" about how a dashboard part changes, and list them all.

### 2026-11-20: Accessibility rounds 2-8 passed F22's "Урок" landing without the one-pane row (#218, judge_design round 9, accessibility)
`courses.md:109` ("`F6` to "Урок" lands on the course crumb") stood from the first rounds; the accessibility judge checked
the dashboard landings per release but never read the lesson landing against R3's one-pane row (`ia.md:417`, the switch
tab), although the next sentence of the same paragraph is about 320 px. Found in round 9.
Rule: For every `F6` landing a flow states, read every R3 row of that region (two panes, one pane, each course state)
in the same round, not only the row the flow cites.

### 2026-11-20: Consistency rounds up to 9 passed #218 restatements of R3/R4 landings inside ia.md (#218, judge_design round 10, consistency)
`ia.md:600` (Course scope: "The `F6` landing on "Верхняя панель" stays "Академия"") and `ia.md:772` (Dashboard
structure: "the skip link moves focus to `main` (R4)") were written by #218 before round 10 and restate R3 :410/:557
and R4 :462-464. I checked "each #218 rule defined once" for the A218 decisions and named rules only, not for the R3/R4
landings #218 sentences repeat, and passed round 9.
Rule: In a "defined once" review, grep the landing verbs in every line the task added to `ia.md` too, and check each
against the R3/R4 place that defines it, not only the task's own named rules.

### 2026-11-20: Consistency rounds up to 10 passed a counted "three changes" summary in ia.md (#218, judge_design round 11, consistency)
`ia.md:726-728` ("the #30 page with three changes") stood since the first rounds; I checked its items as pointers
but never checked the count against the end-Card row (second heading from #220) and the same table's row 3 (no Card,
empty-form block). Found in round 11.
Rule: For every counted or "only" summary a task adds, enumerate the changes the named rules and the adjacent table
make and compare the count, not only whether each item is a pointer.

### 2026-11-20: Consistency rounds up to 11 passed R6 "Course scope" opening sentence that its own table contradicts (#218, judge_design round 12, consistency)
`ia.md:585-586` ("Every course control is built from one course, the course in view") stood from the first rounds
next to the row `ia.md:596` ("Другие курсы" links: "each other course of the root"); I checked the table's rows as
pointers and never read the opening sentence against the table. Same class at `ia.md:908-912` (the one-course
catalog ways leave out the end Card's "Открыть курс" that the two-course ways list).
Rule: For every sentence that introduces a table or list with "every"/"each"/"the", check the sentence against each
row, and compare per-count variants of the same list item by item.

### 2026-11-21: Consistency rounds up to 12 passed a #218 restatement of a Course scope row in lesson-environment.md (#218, judge_design round 13, consistency)
`lesson-environment.md:220-221` ("Открыть курс" (the catalog of the lesson's own course, the URL's)) is #218 text that
restates the R6 "Course scope" lesson row. I checked "defined once" against ia.md and courses.md and the pointers of the
other files, but never grepped the Course scope rows' control labels across the flow files.
Rule: In a "defined once" review of a table-shaped rule, grep each row's control label in every changed flow file and
read each hit for a restatement or for a list that omits the row.

### 2026-11-21: Consistency rounds up to 13 passed a restatement of "Dashboard by course count" row 1 in dashboard.md (#218, judge_design round 14, consistency)
`dashboard.md:43-44` quotes row 1's condition ("the course root that cannot be read, or holds no course") before pointing
to the row; it stood before round 14 (`plans/r14/dashboard.diff:22`). I checked dashboard.md's #218 lines as pointers
and did not compare the text before each pointer with the condition cell it points to.
Rule: For every pointer to a table row, read the words before it against the row's condition cell; a quote of the cell
is a restatement even when the pointer follows.

### 2026-11-21: Consistency round 14 passed courses.md Q9's paraphrase of not-found way (3) (#218, judge_design round 15, consistency)
`courses.md:162-163` ("a course id the root does not hold is not-found way (3)") stood in round 14, when I had just
failed the same condition-then-pointer pattern in dashboard.md:43-44; I checked the not-found way pointers for the right
number, not the words before them.
Rule: When a round fails a pattern, grep that pattern's shape ("<condition> is/: <rule> row/way N") across every changed
file in the same round, not only the wording of the hit found.

### 2026-11-21: Consistency rounds up to 15 passed courses.md decision titles that differ from ia.md's (#218, judge_design round 16, consistency)
Every bold decision title in `courses.md` "Decisions (#218)" (`:201-254`) differs from the `ia.md` title of the same id
(`:658-700`), and A218-12, A218-13, A218-8 and A218-1 put the rule's condition in it. Rounds 12-15 accepted them as "the
decision's own title" (`plans/218-r12-table.md`, `plans/218-r13-table.md`) without comparing them with ia.md's titles.
Rule: For every id-titled entry that appears in two files, compare the title text side by side; two titles for one id
is a finding, and a title is read for restated conditions like any other sentence.

### 2026-11-21: Consistency round 16 failed one A218-14 restatement and passed the next sentence of the same item (#218, judge_design round 17, consistency)
Round 16 failed the `courses.md` A218-14 reason for "never shown with one course" (ia.md:700) and passed the sentence after
it, "It is a section of the catalog, not a course list page, so [A218-1] ... hold", which restates the vocabulary row
"other-courses list" (`ia.md:37`) and A218-1's own pointer to it (`ia.md:660-661`). It is still there in round 17.
Rule: When one sentence of an item is a restatement, read every other sentence of that item against every rule and
vocabulary row it names, and list all hits in the same round.

### 2026-11-21: Consistency rounds 14-17 passed a narrower gloss of "every row" in courses.md Requirements item 5 (#218, judge_design round 18, consistency)
`courses.md:184-185` ("in every row (the dashboard rows: item 2; the lesson row ...; the catalog rows)") stood from round 14
(`plans/r14/courses-table.md:83`); the R6 "Course scope (#218)" table also has the not-found and top-bar rows. I read
item 5 as a pointer and did not enumerate the table against the parenthesis, though the round-12 rule asks exactly that.
Rule: For every parenthesis that follows "every"/"each" and a table name, list the table's rows and tick each one off in
the parenthesis; a missing row is a finding even when another item covers it.

### 2026-11-21: Consistency rounds up to 20 passed the inventory note "the catalog links to every `ready` lesson" (#218, judge_design round 21, consistency)
`ia.md:765` stood unchanged through every #218 round; from #220 one catalog links only to its course's lessons (plus the
"Другие курсы" links). I read the page inventory rows for #218 additions and never the note under the table.
Rule: In a "main sentences #218 makes false" review, read the prose right under every table #218 edits, not only the
table's rows.

### 2026-11-21: Usability round 1 walked A71-1 without the check that has no `mentorAfter` (#71, judge_design round 2, usability)
A71-1's threshold on the optional `attempts.mentorAfter` was in the design from round 1. Round 1 walked the dead end on
a closed check but never ran the entry condition over real `lesson.yaml` data, where most checks have no `mentorAfter`
and module 04's have no limit either, so F16 has no entry there. Found in round 2.
Rule: For every entry condition that reads a lesson field, grep the field's count across `course/**/lesson.yaml` in round
1 and walk the absent-field case, not only the sample checks the design note names.

### 2026-11-18: Round-1 finding sized the pre-existing volume window as "milliseconds" (#181, judge_design round 2, architecture)
In round 1 I wrote that today's race lives "only in the milliseconds between `ensureVolume` and the first create". The
volume can be removed until the daemon references it at `setHostConfig` (moby `daemon/create.go:203`), after
`CreateLayer` (:189), so the window includes the slow part of the create under load. Rev 2 took my words into the ADR
consequence, F8, K8 and Q4, and it cost a round.
Rule: A judge finding that states a window or a bound is held to the same proof as the design: name the call where it
ends in the code of the system that owns it.

### 2026-11-21: Consistency round 1 did not read the vocabulary rows of the nouns in A71-2's cost sentence (#71, judge_design round 2, consistency)
A71-2 adds hints to the total and says "the total's "разборы" then covers hints, accepted", yet round 1 did not compare
that with the vocabulary rows "total cost" (`ia.md:64`, "checks and mentor reviews") and "mentor review" (`ia.md:52`,
"разбор") or with `progress.md` A72-11 / A72-16, so the stale rows survived to round 2. Round 1 also did not read the
neighbours of the R2 budget-dialog sentence it failed (`ia.md:297-298`, `:305`).
Rule: For every "accepted" widening of a word in a new rule, read the vocabulary row of that word and every rule titled by
it in round 1; for every sentence failed, read the sentences before and after it in the same round.

### 2026-11-23: Consistency rounds 1-2 did not read the vocabulary row "run" when the review took over the run's dialog (#71, judge_design round 3, consistency)
From round 1, A71-2 has "Разобрать с ментором" open the run's budget confirmation. The vocabulary row "run" (`ia.md:40`,
"one press of "Проверить", or "Запустить" in the budget confirmation") and `checks.md:26` define a run by that dialog's
button, so a review's "Запустить" reads as a run. Rounds 1 and 2 failed the review's dialog focus at `ia.md:305` but
never read the vocabulary row that names the dialog, or the B23 and B24 rows.
Rule: When a design reuses a component that a vocabulary row or a B-table row names, grep the component's name across
the vocabulary and the transition tables in round 1, and check that each sentence still holds for both uses.

### 2026-11-21: Round-3 fix proposal named one of two stoppers and asked for a lock hold without reading the lock (#199, judge_design round 4, operations)
My round-3 B2 fix said "a run request reads the start record only after it has taken the workspace lock" and that the
first request holds it through the stop and start. I did not read `lock.ts` (not reentrant) against item 8's "take it
as `POST W/stop` does", and I did not list the stop after a result other than `clean`, which acts on the same record in
the same paragraph. Revision 4 took my words and both gaps cost round 4.
Rule: A judge's proposed fix for a race lists every actor on the shared state and is checked against the lock's code
before it is written into a finding.

### 2026-11-21: Round-4 fix wording "never take the lock again" named the call, not hold-and-wait (#199, judge_design round 5, operations)
My round-4 B1 fix said the run request never takes the lock again. Revision 5 wrote it as "nothing calls `mutex.run` on
a key it already holds"; a holder that awaits a stop another path queued on that key hangs the same way.
Rule: A judge's fix for a deadlock states the wait condition (a holder waiting on work that needs the lock), checked
against one design that avoids the named call.

### 2026-11-21: Round-5 fix listed the lock's users without grepping `mutex.run` (#199, judge_design round 6, operations)
My round-5 fix asked to add `DELETE W` and the idle sweep to the users of the workspace lock. I did not grep for
`mutex.run`, so terminal attach (`terminal/registry.ts:95`) and reconcile's stop/remove (`reconcile.ts:132,137`) were
left out. Revision 6 took the list as written. The constraints are universal, so it did not block, but it is the same
miss as my round-4 entry.
Rule: Before a finding names "the users" of a lock or shared state, grep every call site and list them all, or say
"among them".

### 2026-11-21: A read-only disk check pulled an image (#216, judge_design round 1, operations)
To read the Docker VM's free space I ran `docker run --rm --entrypoint df node:22.23.4-alpine`. The image was absent,
so `docker run` pulled it (235MB). The review was told to make no Docker writes beyond the run's own project; `docker
system df` and `docker info` already answer the question without creating anything.
Rule: A judge's Docker commands are listings only (`ls`, `ps`, `df`, `info`, `inspect`); never `run`, `pull`,
`create` or `build`, not even with `--rm`.

### 2026-11-21: Round-1 fix wording said a one-pane switch never changes the pre's box, from the tall-viewport rows only (#216, judge_design round 2, architecture)
Round 1 FAILed the 1.1 observer comment and supplied the replacement "a one-pane switch ... changes neither the box nor
the overflow", reasoning from `globals.css:370-388` alone. At viewport height <= 30rem the rows are `auto auto`
(`globals.css:405-408`): the shown lesson pane grows to its content and the document scrolls, while the hidden pane is
`inset:0` of `main` and its `ScrollArea` (`overflow-auto`) overflows vertically. With classic scrollbars (AC75 was
measured with them; Windows and Linux default; the 1280x1024 at 400% reflow case) that scrollbar takes its width from
the `pre`. The architect copied the wording and round 2 had to FAIL it.
Rule: Before supplying a "changes neither X" wording for a layout, walk every media block that sizes the element
(width and height queries) with classic and overlay scrollbars, not only the block the finding was about.

### 2026-11-23: Round 1 checked course-2 module rows but not the shared top bar of the course-2 states (#233, judge_design round 2, usability)
In round 1 I failed the course-2 module rows that opened course 1's catalog, but did not follow the top-bar links of
the new two-course and course-2 catalog states. They open dashboard `first-run` (one course), which round 2 had to
raise.
Rule: When a finding is "a link opens the wrong course", follow every link of the same states, shared elements
(top bar, crumb) included, before writing the round's verdict.

### 2026-11-23: #233 round 2 judge-consistency did not apply its L1 finding to the lesson
In round 2 I failed L1 for dashboard and catalog targets only. The same L1 sentence also sent kept-state lesson hrefs
to the from-#220 lesson default while lesson `m0` (past, so "until #220" under LT) exists; round 3 had to raise it.
Rule: When a finding is about a limit's scope, check every page and every member of the class the limit covers, past
states included, before the verdict.

### 2026-11-24: #233 round 3 judge-consistency named catalog "lesson rows" but not the prerequisite lesson links
My round-3 finding listed the catalog lesson rows of `default-until-220` as kept-state lesson hrefs, but not the
"Сначала пройдите" links the same drawing renders (`catalog/prototype.html:135` ff.), so the round-4 rework fixed the rows
only and round 4 had to raise the links.
Rule: When a finding names hrefs of a state, grep every href that state renders and name all of them, not the most
visible element.

### 2026-11-25: Round-1 note asked for `pnpm install` first but not for the workspace deps build (#132, judge_design round 2, operations)
My round-1 note said "pnpm install first" for the tester procedure. I did not check that the filtered
`pnpm --filter @academy/workspace` scripts skip turbo's `^build`, and `@academy/lesson-schema` resolves only from
its `dist/`, absent in a fresh worktree. Revision 2 took the note as written and round 2 had to raise the build.
Rule: Before a judge's note fixes a run order, check what each command needs on disk (workspace `dist/`, generated
files) in a fresh worktree, not only what it needs installed.

### 2026-12-01: Round-1 note added the decide cap to the check's run length (#196, judge_design round 2, operations)
My round-1 N4 sized the interim shutdown cost as "up to `timeoutSec` 1800 s + 5 s". The design keeps the check timer
armed through deciding (K6), so the cap can never extend a run past `started + timeoutSec`; the response bound is
60 s + 1800 s, and the slot is held past it until `terminate` resolves. Revision 2 copied the "+5 s" into F8 and F10
(as "1 865 s holding a slot").
Rule: Before a judge's note states a duration bound, add up the timers from the design's own rule on which ones overlap
and say whether the bound is for the response or for the slot.

### 2026-12-01: Round 1 did not check the doc lines of each commit against what that commit wires (#192, judge_design round 2, architecture)
Round-1 design already put the README after :166 and `.env.example` after :66 lines ("set only by CI and
isolated-stack.sh --e2e") in commit 2, while the CI step that sets E2E_VOLUME_RECREATED lands in commit 3. I checked
that each commit builds, not that each commit's docs are true at that commit, so round 2 had to raise it.
Rule: For a commit plan, read every doc and comment line each commit adds and check it against the files of that
commit and the ones before it, not against the final tree.

### 2026-12-01: Round-2 PASS missed doc lines of commit 2 that describe commit 3's CI (#192, judge_design round 3, operations)
My round-2 operations PASS checked that each commit builds and its tests pass, but not that the README after :166
and `.env.example` after :66 lines in commit 2 ("set only by CI ...") were true at commit 2; CI sets the switch only in
commit 3. Architecture raised it in round 2. "Docs land with the commit that makes them true" is an operations item too.
Rule: For a commit plan, operations reads every README, .env.example and comment line per commit and checks it against
that commit's tree, not the final one.

### 2026-12-01: Round-1 accuracy finding stated CPython's gh-132124 budget from memory; the architect copied it "as cited in review" (#187, judge_design round 2, accuracy)
Round 1 accuracy wrote that since gh-132124 "(3.14, backported to 3.13)" multiprocessing "reserves 32 bytes" and "takes
92 as the limit on every non-Linux POSIX system". The source says otherwise: `_get_base_temp_dir` checks
`len(gettempdir()) + 14 + 14` against `_SUN_PATH_MAX` (108 Linux, 104 FreeBSD/OpenBSD, 92 other non-Windows), with `<=`
in v3.13.6 and v3.14.0 and `<` on the current branches (gh-140734). It is absent from v3.13.5 and earlier. The real
socket name is `sock-<12 hex>`, so the bound file is 32 bytes past the pymp dir, but the check only reserves 28. Round-2
design 2.2 and S0 took those words, so its "R at most 32 or 48" and its "3.13 and later" were wrong.
Rule: A version or byte count in a judge finding is read from the tagged stdlib source (the first release that has it
and the current branch) before it is written. Name the exact release range, not "backported to 3.x".

### 2026-12-01: A branch-head socket name and comparison operator attributed to the first tagged release (#187, judge_design round 4, accuracy)
Rounds 2-3 accuracy read `sock-{os.urandom(6).hex()}` and `len + 14 + 14 < 92` from the 3.13 branch head and attached
them to "3.13.6". The tags say otherwise: v3.13.6 through at least v3.13.12 name the socket with
`tempfile.mktemp(prefix='sock-')` (8 chars, 4 bytes shorter than `listener-XXXXXXXX`), and v3.13.6-v3.13.9 compare with
`<=` (dir stays in `TMPDIR` up to R = 36), `<` only from v3.13.10 (R = 35). Round 4 design copied the note as "`sock-<12
hex>` from 3.13.6, the same length" and its sweep wrote "up to R = 35" for all of 3.13.6+.
Rule: Every behaviour attributed to a release is read at that release's tag, and at each later tag until it changes.
The branch head shows only the latest form, never the first.

### 2026-12-01: Rounds 2-4 accuracy read the 3.13 branch and v3.14.0 but not the newest 3.14 tag (#187, judge_design round 5, accuracy)
Rounds 2-4 checked `_get_base_temp_dir` on 3.13 tags and v3.14.0 and called `len + 14 + 14 < 92` the current form. v3.14.10
(2026-10-25, gh-149527) and main replaced `+ 14 + 14` with `_SUN_PATH_LEN_RESERVED` (32), so the design's "R + 56" was
already false for the newest 3.14 release in round 4; it surfaced only once round 5 dropped the branch scope.
Rule: For a stdlib behaviour, open the newest tag of every maintained branch and main (python.org/downloads lists the
newest releases) in the first round, not only the tags where the feature first appeared.

### 2026-12-01: S0 asks for a 31-byte budget T but does not record its length (#187, judge_design round 6, assessment; attributed to curriculum-architect)
Round 6 made S0 empirical and required the budget `T` to have a realpath of exactly 31 bytes, because the round-3 record
(26 bytes) "does not yet measure 31". The record list (path, `--version`, date, exit, stderr, `pymp-` listed) and the
default-`T` realpath length do not include the budget `T`'s value, realpath or their byte counts, so a rerun at 26
bytes passes S0 and nobody can tell from the record. Judge re-run 2026-12-01 at realpath 31: green on 3.9.6, 3.12.13,
3.13.18; at realpath 40, 3.13.18 lists no `pymp-` dir, so the check can go red when the length is right.
Rule: When a check's validity rests on an input property (a length, a mode, a version), that property is part of the
recorded result, and the script asserts it before the run.

### 2026-12-01: Round 1 flagged "with no note" but not "Silent on purpose" beside it, nor R4's `hidden` pane (#108, judge_design round 2, consistency)
In round 1 I reviewed the F9 platform-restart bullet and the R3 one-pane edit, but my finding quoted only "with no
note"; "Silent on purpose" two lines below and `ia.md:482` ("Урок" is `hidden`, contradicting the edited R3 bullet)
were already in the round-1 diff and had to be raised in round 2.
Rule: For a finding about a sentence, read the whole bullet and grep the finding's key term across `design/flows/`;
name every conflicting statement in the same round.

### 2026-12-01: Round-1 procedure defects left as notes under a PASS (#195, judge_design round 2, operations)
In round 1 I passed the #195 design with notes on the committed-vs-uncommitted file count and backups outside the
clone. Both describe a step that stops the tester; as notes they were not carried into the rework, and round 2 had to
FAIL them together with the untracked-file `git diff --stat` check I had not run.
Rule: A judge note that describes a procedure step which cannot succeed as written is a FAIL item, not a note.

### 2026-12-01: Round 3 did not run the timeout-fallback trigger (#195, judge_design round 4, operations)
The round-3 text already said a fired timeout shows as "no line printed". I flagged the missing write step for the
120_000 fallback but did not check its trigger; round 4 ran a hook past its timeout and the line was printed.
Rule: When a judge finding concerns a fallback path, run the condition that triggers it once, not only the step it
leads to.

### 2026-12-01: Round 4 stated "a timed-out hook still prints its line" from one run (#195, judge_design round 5, operations)
Round 4 observed a timed-out `beforeAll` printing its line and reported it as the general behaviour. In round 5 a
file-only scratch run with nothing after the hook ended the worker before the hook body resumed, and the line was not
printed; in a turbo run with a slower test after it, the line was printed under that other test's `stdout` header.
The design copied the general claim into 13 (d).
Rule: Before a judge finding states how a tool behaves, run the case at least in the two run modes the procedure uses
and say "may" when they differ.

### 2026-12-01: Round 1 asked for lexical ".." above the root without testing a link outside the root (#275, judge_design round 2, assessment)
My round-1 class 2 asked for `@../work/AGENTS.md` to keep passing by walking ".." lexically above the root. I did not
plant a link outside the root: `/workspace/home/r275 -> work/notes` with `@/workspace/home/r275/old.md` is flagged
today (resolve lands inside) and skipped by the lexical walk, so old text hides. The same round also left the
last-component link rule of the import walk without a red row.
Rule: When a judge fix changes how a path is resolved, plant a link on each segment the fix treats differently
(inside, outside, last component) and run the plant on today's code before the fix goes into the design.

### 2026-12-01: Rounds 1-2 tested only links on the descriptor walk, not directory permissions (#275, judge_design round 3, assessment)
The 00-d import walk opens each directory with `O_RDONLY|O_DIRECTORY|O_NOFOLLOW`, which needs read permission on the
directory; today's `is_file()` goes through the kernel path walk, which needs only search permission. I planted links
on every segment but never a search-only directory. Round 3 measured it: as uid 1000, `chmod 711 notes` with
`@notes/old.md`, or `chmod 711 /workspace/home` (uid 1000 owns it) with `@../work/notes/old.md`, is flagged today
(exit 1, notes/old.md named) and the r3 text skips the import, so old text hides. `O_PATH` closes it.
Rule: When a fix replaces a path-based call with descriptor opens, plant a search-only (0711) directory on each
segment as well as a link, and run it on today's code.

### 2026-12-02: Design rounds planted 0711 on the import walk only, not on the by-name root-file reads the snapshot replaced (#275, judge_content round 1, assessment)
D1 moved `ROOT_CLAUDE_FILES` (read by name with `is_file()` at 0d74237 `verify_memory.py:179`) onto the fwalk
snapshot, which skips a `.claude` uid 2000 cannot list. In the design rounds I planted 0711 only on import-walk
segments. judge_content measured it: no root `CLAUDE.md`, `.claude/CLAUDE.md` without the import, `chmod 711 .claude`:
before exit 1 (hookup message), after exit 0.
Rule: When a design replaces by-name reads with a listing walk, plant a search-only parent for every name the old code
read directly, in the design round, and run it on before and after.

### 2026-12-01: Round-1 B5 dictated control inputs without running them on HEAD (#276, judge_design round 2, assessment)
My round-1 B5 asked for the rubric-demo rows and the crafted @import/rules/W-order tree as "identical" controls. I did
not run them: on HEAD the rubric-demo sets print only the pass line and the crafted tree prints no memory file name,
so neither can fail on the behaviour B5 named. The architect took the inputs as dictated and round 2 had to raise it.
Rule: A judge fix that adds a control names the stdout line on HEAD that the behaviour produces, measured, not the
input alone.

### 2026-12-01: Round 1 S1 named the proxy's own claims but not the "until #88" end conditions already in the repo (#88, judge_design round 2, security)
In round 1 I failed the design's overstated "limits destinations" wording but did not grep the repository for #88.
ADR-0002 `:21,75,151-153,183,314`, `README.md:67`, `docs/architecture.md:38` and `probe-isolation.sh:238,252` end the
egress residuals when "#88" ships, and part A closes #88 without routing a workspace; round 2 had to raise it.
Rule: For a finding about what a change limits, grep the repository for the issue number and every text that names it
as an end condition, and list them in the same round.

### 2026-12-01: Round 1 asked for step 5's clone guard but did not check step 4's or the step 3 fallback clone (#88, judge_design round 2, operations)
Round 1's O3 named the clone guard for 7.3 step 5 only. Step 4's clone line had no `|| exit 1` and the step 3
fallback ("a clone of origin/main, same recipe as step 4") had no literal at all; both were already in revision 1
and had to be raised in round 2. A clone of a worktree also maps its local `main`, not the remote's, to `origin/main`.
Rule: For a finding on a procedure literal, list every literal of the same kind in the procedure (every clone, every
cleanup, every fallback) and run the fallback's ref resolution once before the verdict.

### 2026-12-01: Round 1 reviewed the close contract but not the error-listener sentence beside it (#88, judge_design round 2, architecture)
Round 1 raised the tunnel close contract (A1) but did not question 3.5's "error listener before any write", which was
already in revision 1. On a CONNECT socket a client RST during the lookup emits `error` before any write and ends
the proxy; round 2 had to raise it.
Rule: When a finding concerns socket lifecycle, check every listener placement against each await in the handler,
not only the close propagation lines.

### 2026-12-01: Round 1 raised T3's unkilled half but not E2's `toBeDefined` (#270, judge_design round 2, architecture)
Round 1's A3 found one assert half without a mutant (T3 "no Tab stop"). The sketch's protection.spec.ts already had
`expect(location).toBeDefined()` in E2, an assert no mutant can turn red; round 2 had to raise it.
Rule: For an "every assert has a mutant" finding, grep `expect(` over every new test file of the sketch and match
each line to a mutant in the same round.

### 2026-12-01: Round 1 passed residual (3) "killed (SIGKILL, out of memory)" and the Slot trust "it ran before the process started" gloss (#230, judge_design round 2, architecture)
Both glosses were in revision 1. I failed B1 and B5 for closed lists that omitted a case, but did not run the same test
on the residual glosses; revision 2 then built R2-9 on residual (3), and round 2 had to raise both.
Rule: In a round that fails a closed list, run every parenthesis that glosses a condition (who, how, when) through the
same "which case does this omit" check in the same round, residuals included.

### 2026-12-01: Missed "wraps at the width of the status bar" in round 1 (#286, judge_design round 2, usability)
The round-1 A286-1 text already said each note "wraps at the width of the status bar". I checked the line counts
against the research table but not the sentence's box against `status-bar.tsx`, where the note wraps in the
`flex-[1_1_16rem]` status block beside the actions. Round 2 moved the sentence to F8 error states unchanged and it
was caught only then.
Rule: For every layout statement in a flow, open the component and confirm the named box is the one whose width or
height the code uses, in round 1, not only the numbers next to it.

### 2026-12-01: Round 1 flagged the test-run diff but not the snapshot diff in the same step (#169, judge_design round 2, operations)
My round-1 finding said step 9's test-run diff breaks when another session runs. I did not apply it to the owner
snapshot diff two bullets below, whose image line matches the `:t31`/`:t32` tags isolated-stack.sh creates in other
sessions; round 2 had to raise it.
Rule: A parallel-session finding is checked against every before/after comparison of the procedure in the same round.

### 2026-12-04: Round 2 swept step numbers only and left a wrong section pointer and stale line numbers (#309, judge_design round 3, architecture)
Round 2 failed 3.5's "section 6 step 7" and the header base, but did not open every `section N` and `file:line`
pointer. Section 1's "the wrapper of section 3" (the wrapper is 2.2) is not in revision 3's change list, so it most
likely stood in revision 2 too; `dashboard.spec.ts:109`, `:204` and `:133` were off by one to three lines from the
research onward. Round 3 had to raise them.
Rule: When a round fails a cross-reference, the same round opens the target of every pointer in the document
(section, step, file:line) and lists in the report which kinds it checked.

### 2026-12-02: Round 1 did not map the dictated comment changes to commits, one day after recording that rule (#272, judge_design round 2, operations)
The round-1 design already said the `StopHooks` docs are "rewritten for two listeners" and put "`StopHooks` docs" in
commit 2, where the runner is not yet a listener (commit 4), and gave `main.ts:16-19`, `:84`, `test/support/http.ts:71`
no commit at all. My round-1 operations review checked anchors and that each commit builds and tests, not each
commit's comment lines, although the #192 entry above (2026-12-01) states exactly that rule; round 2 had to raise it.
Rule: Every operations review of a commit plan walks the design's "comments that must change" list against section
"Commit sequence" line by line in round 1, and names the commit for each, before the verdict.

### 2026-12-04: Rounds 1 and 2 passed step 4's typecheck without running it in the worktree (#320, judge_design round 3, operations)
I ran the tester steps in a scratch copy with its own node_modules, never `pnpm --filter @academy/workspace typecheck`
in the worktree itself, where it exits 1 because `packages/lesson-schema/dist` is not built and `pnpm --filter` does not
run turbo's `^build`. Round 3 found it only through step 6's compile command, which hits the same precondition.
Rule: Run every procedure literal at least once in the worktree it names (writes redirected to the scratchpad), not
only in a scratch copy whose environment differs.

### 2026-12-04: Rounds 1 to 3 passed step 1's `merge-base main HEAD` without resolving it (#320, judge_design round 4, operations)
Step 1's `git show "$(git merge-base main HEAD)":...server.ts > server.ts` stood unchanged since round 1. The local
`main` in the worktree is the main checkout's stale branch (c1dc240), the file does not exist there, `git show` exits
128 and the redirect truncates server.ts. The 2026-12-01 entry above already says a worktree maps its local `main`;
I did not run the ref resolution until round 4.
Rule: In round 1, resolve every ref in a procedure (`main`, `origin/main`, merge bases) in the worktree it names and
print the sha before judging the command.

### 2026-12-04: Round 1 diffed the stop lists and arrivals but not the e2e wait across AC68, FU30 and the issue draft (#302, judge_design round 2, consistency)
The round-1 FU30 entry already let the e2e wait "by role, or no Skeleton left", while the AC text waited by role.
Round 1 diffed the stop lists, arrival lists and titles item by item, but not the wait, which is one fact in the
same three copies; round 2 had to raise it.
Rule: When a round diffs copies of one list across AC, FU entry and issue draft, it diffs every shared clause of
those copies (waits, engines, run counts), not only the lists the previous finding named.

### 2026-12-04: Round 2 walked the handover's end against frame kinds, not its start against kinds of click (#302, judge_design round 3, usability)
The round-2 text already defined the activation as "a click on, or Enter from" the two links, timed by `click`.
My round-2 finding walked the end conditions against the kept previous page, but not the start against
Cmd/Ctrl/Shift+click, which fire `click` and which Next's `link.js` `isModifiedEvent` leaves to the browser (new tab
or window). Such a handover never ends and LD1/LD3 fail on correct behaviour. Round 3 had to raise it.
Rule: For an interval a rule starts on a DOM event, read the handler that consumes that event in round 1 and walk
every event variant it ignores (modifier keys, buttons, `target`, `defaultPrevented`) against the interval's end.

### 2026-12-04: Round-2 LD4 finding implied the document load's h1 and status container were unbound (#302, judge_design round 3, consistency)
My round-2 finding said LD4, unscoped, "reads as binding the document load (h1, `<title>`, the same Skeletons), which
AC68's document-load check does not test". I did not read ES6 ("every state": h1 "Главная", the container), AC73
(empty on a fresh load) or AC66 (`main` itself in `loading`), which already bind the document load. Revision 3 then
sent h1, empty container and nothing focusable to FU31 as "measured by nobody yet" and wrote "today only #270 E1 binds
it". Round 2 also did not compare W1 against the AC68 text it replaces, whose "from #35 ... `attempts-loading`"
clause W1 has most likely lacked since round 1.
Rule: Before a finding says a rule leaves a state unchecked, grep every rule and AC id that already binds that state
(ES*, R*, AC*) and name them in the finding; when a work item replaces an AC, diff it clause by clause against the
old text in round 1.

### 2026-12-04: Round 3 listed the handler's early returns but not the press that reaches no handler (#302, judge_design round 4, usability)
My round-3 finding named `isModifiedEvent` and `download` from `linkClicked` and my rule listed "modifier keys,
buttons, `target`, `defaultPrevented`". I did not walk a click before the link hydrates, when `next/link`'s `onClick`
never runs and the anchor loads `/` as a new document. The architect defined "left to the browser" by exactly the
early returns I named, so the pre-hydration click stayed an activation and round 4 had to raise it.
Rule: When a finding is about which events a handler consumes, also walk the events that reach no handler (before
hydration, handler not mounted) and the presses that navigate nowhere, and describe the fix by the effect committed,
not by the handler's code paths.

### 2026-12-04: Rounds 1-3 read the announcer's "last title it saw" but did not ask how that title was set (#302, judge_design round 4, accessibility)
My round-1 finding quoted `app-router-announcer.js` ("speaks `document.title` only when it differs from the last one it
saw, read on a router `tree` change"). From round 2 LD5's reason equated "the last one it saw" with the previous
page's title, and W1's matrix fixed the previous page but not how it was reached. Rounds 2 and 3 did not check that
premise against Next's streamed metadata (title applied after the tree commit), which can leave the announcer's
memory at "Главная" on the path dashboard, lesson, "Главная". Round 4 had to raise it.
Rule: When a rule relies on a component's remembered state, the round that first cites it lists every way that
state is set (document load, client navigation, streamed update) and checks the AC's cases cover each.

### 2026-12-04: Rounds 1-3 consistency did not walk learner input inside a handover against LD4, LD5 and the #309 e2e (#302, judge_design round 4, consistency)
LD5's "focus stays the element the activation left it on" stood from round 1, LD4's "the skip link and `F6` to `main`
land on `main` itself" from round 3 and the end "a second press of any link" from round 2, and main already had the
#309 e2e that presses `F6` during a held navigation to `/`. I diffed copies and scopes but never put a learner key
press inside a handover, so the contradiction and the skip link ending a handover surfaced only in round 4.
Rule: For a rule bounded by an interval, the first round places each learner input (Tab, F6, skip link, fragment
link, plain anchor) inside the interval and greps the e2e on main that act there, before the verdict.

### 2026-12-04: Round 1 asked for T7's preflight, cleanup and final listing but not T8's (#293, judge_design round 2, operations)
T8 ("the architect's M3 setup", cleanup by label only, container `r293-wsimg`) was already in revision 1. My round-1
findings 2(f) and 3 named T7's cleanup and the prefix rule but did not walk T8, although the 2026-12-01 rule above
says to list every literal of the same kind in the procedure; round 2 had to raise it.
Rule: A finding on one step's Docker objects (names, preflight, cleanup, final listing) is checked against every step
of the procedure that creates Docker objects, in the same round.

### 2026-12-04: Round-1 fix target said "no end line" for a refused run that already ended (#273, judge_design round 2, architecture)
My round-1 blocker 2 asked for a sweep row "refusal for a run that ended during the inspect: no end line". I had listed
the start bound as an ender of waiting slot holders in the same finding, but did not apply it to the refusing run: a
start bound that fires during the inspects writes `not-started exec-create` with an end line. Round 2 built the ADR
gloss, P6c and U-rt9's name on my words and had to be failed for it.
Rule: Before a fix target states what a class of runs shows, list every ender of a run (caller close, each timer,
stopAll, stop hooks) at that phase and check the statement against each.

### 2026-12-04: Round-1 always-go finding named R2 and R5 but not the R4 verdict or judgeStart's no-record branch (#273, judge_design round 2, security)
Round 1 asked for always-go mutants of the admit mapping, the trust bit and R5 (b), and accepted RT-M7's red set
"U-rt5 a, b marks" without checking that its construct marks more, not fewer. Once round 2 corrected RT-M7, nothing
watched the verdict leave a P5 start unmarked, and `judgeStart` with no record (the restart case) never had a row.
Rule: For an always-go finding, enumerate every decision of the rule (judge, verdict, stop) and every input of each,
and check each listed red set against its construct's direction before accepting it.

### 2026-12-05: Round-2 note said the start "takes no lock" on the progress row, ignoring the FK check (#348, judge_design round 3, architecture)
My round-2 note 1 offered "The start takes no lock on an existing progress row (`ON CONFLICT DO NOTHING`)", and the
architect copied it into F23. The start's `attempts` insert checks `attempts_lesson_progress_fk`, which takes FOR KEY
SHARE on that row. The conclusion survives, because KEY SHARE does not conflict with FOR NO KEY UPDATE, but the sentence
is false as written.
Rule: Before a note states which locks a statement takes, list the row locks every FK on the touched tables implies
(FOR KEY SHARE on the referenced row) and phrase the claim as "no conflicting lock", naming the lock modes compared.

### 2026-12-05: Round-2 fix target for the failed-deadline retry left out the lost commit answer (#348, judge_design round 3, operations)
My round-2 issue 1 asked #343 to decide "whether a failed deadline is retried, with what bound, and what it logs". It
did not say that a retry after a lost COMMIT answer (F5's case, for the deadline) meets an attempt that is already
finished. The architect then wrote that #342's transaction "can be called again as it is", and round 3 had to raise
it.
Rule: A finding that asks for a retry names the lost-commit-answer case for the retried operation in its fix target.

### 2026-12-05: Round 3 called the #343 item 2 text accurate while it asserted the deadline's behaviour (#348, judge_design round 4, operations)
My round-3 issue 1 was about a claim of undesigned #342 behaviour in #343 item 1, yet the same review said "items 2-4
are accurate", and item 2 said a deleted attempt and a missing progress row "fail the deadline every time", a claim of
the same class, contradicted by the ask beside it. Round 4 had to raise it.
Rule: When a finding names a class of claim, grep every appendix item for that class in the same round before calling
any item accurate.

### 2026-12-04: Round 1 operations did not type the key list or list the owner's wks-local volumes (#332, judge_design round 2, operations)
My round-1 notes asked the owner snapshot for images and project `academy` containers, not for the `wks-local-*`
volumes and network that the owner holds today, and I did not check each allowlisted key's rule against the service
that reads it, so `TERMINAL_SHELL` typed as an integer reached round 2.
Rule: In round 1, list the owner's objects by every kind (`docker volume ls`, `docker network ls`, images, containers)
when judging a snapshot, and check each config key's rule against its consumer's parser.

### 2026-12-04: A scratch `docker rm -f` left the postgres image's anonymous volume (#165, judge_design round 1, operations)
I ran a scratch `postgres:17.6-alpine` with `docker run -d` and removed it with `docker rm -f`, without `-v`. The image
declares a VOLUME, so an anonymous volume stayed behind (volumes went from 8 to 9). I found it by its creation time and
removed it by id.
Rule: Remove a judge's own container with `docker rm -f -v`, or start it with `--rm`. Compare the `docker system df`
volume count before and after, not only the container list.

### 2026-12-04: Round-1 log-leak fix named two mutant forms, not every line that holds an error (#165, judge_design round 2, security)
Round 1 B2 prescribed absence assertions on I-res-4/I-res-5/I-fin-2/I-fin-5 and two mutants ("`error.message` beside
`describeDbError` in the retry line", "attempt id in the lost line"). The architect applied them faithfully. In round 2
the same `error.message` form on the discard line (first-try 23505 carries the stdout), on the lost line and on the
finish error line (statement failures carry the attempt id) still survived, because those tests fail at the COMMIT.
Rule: For a "never logged" finding, enumerate every log line that can hold an error and the params of the statement
that fails into it, and prescribe the effect per line (a statement-level failure plus an absence assertion), not mutant
forms for one line.

### 2026-12-04: Round-1 citation fix moved a correct line number to a wrong one (#165, judge_design round 2, operations)
Round 1's N6 said the holder `createDb(db.url)` is at `outcome-writer.int.test.ts:201, not :202`. It is at :202 (:201 is
`const db = await seeded();`), unchanged since e48d197. Revision 2 took the note and now cites :201. Round 2 found it with
`grep -n`.
Rule: A judge note that corrects a file:line quotes the line text it found there, read with `grep -n` or `sed -n`, not
from a numbered listing whose offset was counted by hand.

### 2026-12-04: Rounds 1-4 accepted "M3 red at I-start-3 (1)" without asking how the test ends when the start never settles (#165, judge_design round 5, operations)
I-start-3 holds the lesson lock "while the start settles" and asserts the start settles within 5 s. Under M3 (no
`lock_timeout`) the start never settles, so the awaited call hangs until vitest's 30 s timeout, the red is "Test timed
out", and the `finally` that releases the holder and drops the database never runs. Rounds 1-4 read the row as written;
round 5 found it with a probe test in a scratch clone.
Rule: For every "settles within N" assertion, ask what the test awaits when the mutant makes it never settle, and
require a bounded race that releases the blocker in `finally` before accepting a first-red attribution.

### 2026-12-04: Round 1 walked the dictated comments but not the existing ones the widened set falsifies (#331, judge_design round 2, architecture)
Round 1 checked 4.8's dictated comments per commit and read `options.ts` whole for the Better Auth claims, but did not
read its `LOOPBACK_HOST_PATTERNS` doc comment ("refusing every other Host") against the set branch, which adds the
public host. It surfaced only in round 2.
Rule: When a design widens an allowlist, grep the touched files for comments that state the old list as complete
and check each in round 1, together with the dictated ones.

### 2026-12-04: Round-2 fix wording tied createAuthOptions to the env variable it never reads (#331, judge_design round 3, architecture)
My round-2 fix for the `LOOPBACK_HOST_PATTERNS` doc comment said "with `ACADEMY_PUBLIC_ORIGIN` set, `createAuthOptions`
adds that origin's host only". The architect dictated it as written. `createAuthOptions` takes `publicOrigin` as an
argument: `getAuth` passes `readPublicOrigin(process.env)`, the seed passes `null` whatever the env holds (D8), and
I-auth-public passes an origin with the env unset. So the dictated sentence is false for two of its three callers.
Rule: A fix wording that names a function's behaviour is checked against its signature and every caller, not against
the one production call path.

### 2026-12-04: Round 1 rated the pid wrap non-blocking and wrote S2's fix as "directories" (#284, judge_design round 2, security)
Round 1's N1 judged the wrap margin "several times" without asking whether `pid_max` is a host setting (kernel
default 32,768) or applying the CPU-starvation argument to the pids limit; S2's fix asked the ADR to name the
directories the observer runs from, which leaves `/bin/sh`, the files themselves and their libraries out. Round 2
had to raise both.
Rule: For a bound in a security proof, list every input it depends on and check each is a design constant or a
checked condition, in round 1; a dictated fix names every file and directory in the executed closure, not one.

### 2026-12-04: Rounds 1 and 2 did not test the Slot trust sentence against the (c) conditions (#284, judge_design round 3, security)
Slot trust's "its own slot runs no later check before that stop, because only an observer that counted no process
... gives `clean`" was in the dictated ADR text from j1. Round 2 failed Identity for stating the window's guarantee
unconditionally (B2) but did not run the same test on Slot trust, which states the same guarantee; round 3 had to
raise it.
Rule: When failing one ADR sentence for an unconditional guarantee, list every dictated sentence (all amended items,
all ADRs) that asserts or infers the same guarantee, and judge each in the same round.

### 2026-12-04: Round 2 passed a timeout doc that its own section 6 contradicted (#284, judge_design round 3, architecture)
In j2, section 6 already said that scans get longer under CPU contention and that "the 30 s cap bounds it". The
dictated `SLOT_OBSERVE_TIMEOUT_MS` doc said the rest of the 30 s "is margin for a slow daemon". My round-2 sweep of
the comments checked the grep hits against the code, not the dictated constant docs against the design's own cost
section. Round 3 raised it only once a new sentence there made the contradiction explicit.
Rule: For every dictated doc of a cap or timeout, read the design's cost or budget section and confirm that the
doc names every cause that section gives for reaching the cap.

### 2026-12-04: Round 3 recommended "(item 10)" without opening item 10 (#284, judge_design round 4, security)
My round-3 N1 said "I3 is item 10's own decision ... a pointer (item 10) is enough". I took the item number from the
design's I3 text instead of the ADR; `CapDrop: ALL` and `no-new-privileges` are decided in ADR-0002 item 5. The
architect applied my wording in four places and round 4 had to raise it.
Rule: A judge's dictated fix that cites an ADR item, file or line is checked against that target before it goes in
the report, exactly as the design's own pointers are.

### 2026-12-06: Round-1 dictated test fix checked that the hold starts, not that the read waits for it (#334, judge_code round 2, architecture)
Round 1 failed "streams the shell at once and holds only the data part" for passing with the hold removed and dictated
the fix: cookies called, `vi.getTimerCount()` 1 / 1 / 0 across the 3000 ms, then a bounded await of the data. The
coder and tester followed it, and every mutant they ran removed or retimed the hold. Round 2 ran
`await holdDashboardReadForE2e();` -> `holdDashboardReadForE2e();` (a dropped await; biome's preset is none, so lint
does not catch it): the timer is still created, the course read runs at once, and the test passes 34/34. Adding
`expect(fsCalls).toEqual([])` after 2999 ms turns it red.
Rule: A dictated fix for a "holds X until T" test asserts the held effect itself (X has not happened before T, has
after), not only the mechanism; run the dropped-await mutant on it before it goes in the report.

### 2026-12-05: Round 1 accepted research N5 "an entry without `__NA` reloads the document" without opening handlePopState (#335, judge_design round 2, usability)
Round 1 already had "a traversal to an entry the router reloads as a new document (N5) is a document load" and I
asked to classify `/#main` without reading `app-router.js` `handlePopState`, which returns on a null state, the state
a fragment link leaves. Round 2 built the fragment-entry classification on N5 and it had to be failed then.
Rule: When a finding asks for a classification of history entries, read the router's popstate handler and the
`history.state` each entry kind carries in the same round, and give the effect each kind must show.

### 2026-12-05: Round 1 asked to classify `/#main` without reading what the router does on a Back to that entry (#335, judge_design round 2, accessibility)
My round-1 finding named the `/#main` press as unclassified but did not open `app-router.js` `handlePopState`, which
returns on the null `history.state` a native fragment navigation leaves. Round 2 then classified a Back to such an
entry as a router reload (a document load), so the skip link, an accessibility feature, followed by a link and Back
leaves the page left shown under `/#main` with no announcement, and the press table makes "Главная" there a no-op.
Rule: When a finding concerns a URL the skip link or another fragment link leaves, walk both the press on that URL and
a Back or Forward to and from its history entry through the router source in the same round.

### 2026-12-06: Rounds 1-2 walked fragment entries across pages but not a fragment entry plus a `?tab=` write on one lesson (#335, judge_design round 3, usability)
Since round 2 the traversal compared URLs with the query kept, and the lesson writes `?tab=` onto whatever entry is
current, the skip link's fragment entry included. I walked fragment entries only between different pages, so the Back
from `/l?tab=quiz#main` to `/l?tab=task`, a "traversal" from the lesson to itself, surfaced only in round 3.
Rule: For every URL comparison a classification makes, list each part of the URL a page writes by itself (query,
fragment) and walk a Back between two entries of one page that differ only in that part.

### 2026-12-06: Round 2 did not check that S9 case 11 and the §5 NV9 checks press controls the page shown renders (#335, judge_design round 3, accessibility)
S9 case 11's "catalog module link pressed during a held Back from a lesson to the catalog" stood from round 2 (design
note §6 B). I walked NV9's clauses against the rules but not each sampling case against the page shown at the press,
so a case that cannot be performed (the lesson renders no module link) reached round 3. Round 2 also did not walk a
Back between two entries of one lesson that differ only in `?tab=`, nor grep for a `Link` with a fragment, both of
which change where focus goes on arrival (NV6) and whether the route announcer speaks (NV7).
Rule: For each check that samples a focus or history clause, name the page shown at the input and grep that it renders
the control pressed; for every URL comparison, walk entries of one page differing only in a part the page writes.

### 2026-12-06: Round 3 raised the skip-link-plus-tab Back without tracing the state the tab write leaves (#335, judge_design round 4, usability)
My round-3 finding built the `/l?tab=task`, skip link, tab, Back sequence but did not trace `lesson-tabs.tsx`
`replaceState(null, ...)` through Next's patch on the null-state entry: it stores `{}`, which `handlePopState` reloads.
Rounds 2-3 also passed the shown URL's "tab selection while NV9 does not bind" without walking a tab click during a
held Back that is then cancelled. Both surfaced in round 4.
Rule: When a finding names a history sequence, trace every write in it through the router's patched
`pushState`/`replaceState` to the stored state, and for every frozen value walk the hold being cancelled, not only arriving.

### 2026-12-06: Round 4 traced the patched `replaceState` to its stored state but not past the restore it dispatches (#335, judge_design round 5, usability)
My round-4 finding said S9 case 14's Forward "reloads the document today". The patch dispatches `navigator.restore`
before the write, and that restore's commit makes `HistoryUpdater` add `__NA` to the entry current then, so `{}` lasts
only until that commit (`app-router.js` 95-110, 277-281; `app-router-state.js` 460-470). The architect had to correct
my claim. I also stopped at `__NA` and never checked the tree and `renderedSearch` the restore writes back, which
stay the ones from before the write. That gap surfaced in round 5.
Rule: When tracing a history write, follow every action it dispatches to that action's commit, and list each field
the commit stores, not only the marker the popstate handler branches on.

### 2026-12-06: judge_design passed §5's presses "during a held Back to `/`" without walking NV4's loading frame (#335, judge_ux round 1, usability)
Design note §5 listed a module link and the skip link pressed on the catalog during a held Back to `/`, and the
lesson's course crumb during a held Back to `/`. I passed round 6 without asking how long the page left stays in an
NV4 traversal: LD3 replaces it with the dashboard's loading state within 1 s whatever the read hold, so the cases
cannot be performed on a build that meets NV4. It surfaced in judge_ux as catalog AC23 and lesson AC106.
Rule: For every press a check makes "during a hold", walk the rules that bound how long the page shown stays
(LD3, a target's own loading state) before passing.

### 2026-12-06: Round-1 hydration finding counted the dashboard as covered by AC68, AC105 and AC107 (#335, judge_ux round 2, usability)
My round-1 finding listed catalog, lesson and not-found as missing the hydration precondition and named dashboard AC68,
AC105 and AC107 as already stating it. I did not walk the other dashboard presses: AC106's Card, AC108's block heading on
`/` and AC109 (b)'s lesson link have none, and AC105 binds it only to the Back. I also did not ask how each traversal's
entries were made, so the cross-document case (no `popstate`) in dashboard AC105 Forward, AC108 and lesson AC104/AC112
surfaced only in round 2.
Rule: A precondition finding walks every press of every check in every file of the task, not the checks that state it,
and for every Back or Forward names the press that made both entries.

### 2026-12-06: Round 1 accepted the dashboard's per-AC hydration wording and AC112's Back with no entry (#335, judge_ux round 2, consistency)
Round 1 (usability) asked for the hydration precondition in catalog, lesson and not-found, reading dashboard AC105's
"after the page left has hydrated" as enough; it covers only the Back, not the `/` link that builds the history. I
diffed the common paragraphs for the Back key and the sampler but not for the hydration clause, and did not ask which
entry lesson AC112's Back lands on. Both stood in round 1 and surfaced only in round 2.
Rule: In a check-set review, diff every clause of each file's common paragraph against the others, and for every
press that builds a check's history (not only the measured one) name the precondition that keeps it a client
navigation and the entry each Back or Forward reaches.

### 2026-12-06: judge_ux round 1 passed "Back is Alt+Left" without asking whether Playwright can send it (#335, judge_ux round 2, accessibility)
Round 1 flagged the focus precondition of the lesson file's "Back is Alt+Left with focus in `main`" but not the key
itself, and passed dashboard AC105 "by Alt+Left or Alt+Right". Playwright's `keyboard.press` reaches the page, not the
browser's accelerators: on the CI headless shell, Alt+ArrowLeft fires no `popstate`, so those cases cannot pass.
Rule: For every input a check names, ask whether the e2e runner can produce it, and run a one-page probe when the
input is a browser shortcut rather than a page control.

### 2026-12-06: Round 3 confirmed lesson AC110's "defect (ii)" while fixing its entry, without walking (iii) (#335, judge_ux round 4, consistency)
Round 3 findings moved AC110's Back to the skip link's entry and called it "known defect (ii) and the AC's own title".
None checked that the same history (a tab selection, the course crumb, Back) is defect (iii)'s walk, or read the FU34
draft's case 17 (a) "Today", which names the (iii) outcome as possible. The mislabel survived to round 4.
Rule: When a finding names which known defect a check meets, walk the check against every defect in the list and
against the follow-up's "Today" line for the same case before naming one.

### 2026-12-05: Round-1 findings on Node's 417 led to dropping a listener that the answered-socket cut depended on (#330, judge_design round 2, security)
Round-1 architecture and operations showed Node's unknown-`Expect` 417 is keep-alive and called the
`checkExpectation` listener's rationale false; round-1 security did not check what the listener did for an answered
socket. The architect dropped it, and a request with `Expect: x` pipelined behind a 405 or completed after a 408 now
never reaches `answerMethod` and is queued, not cut. Found in round 2.
Rule: When a finding says a handler's stated reason is false, check every other effect of that handler (each state of
the guard it sits behind) before the finding implies it can go, and say in the finding which effects remain.

### 2026-12-04: Round 1 N5 proposed a language check over `git diff --name-only`, which never sees new files (#38, judge_design round 2, operations)
My round-1 N5 asked for `rg ... $(git diff --name-only origin/main)`; revision 3 adopted it in 8.5 and tester step 1.
The coder never commits, so every new file (store.ts, route.ts, both new tests, ADR-0013, most of the new text) is
untracked at check time. Measured in a clone: Cyrillic and an em dash in an untracked store.ts, both `rg` exit 1
(the "pass" answer). With an empty list `rg` searches the whole tree instead.
Rule: A file-list check a judge proposes is run once on a planted bad new untracked file before it goes in the
report, and the list includes `git ls-files -o --exclude-standard`.

### 2026-12-04: Round 1 B1 listed the archive's failure exits inside the extract only (#38, judge_design round 2, architecture)
My round-1 B1 asked for the source to be destroyed "on 422/tar error/ENOSPC". Revision 2 already opened the archive
(step 2) before the user-directory and staging awaits (step 3); I did not walk those awaits, so revision 3 carried a
`finally` that starts at the extract and an error listener with no attach point, and round 2 had to raise both.
Rule: For a stream-lifecycle finding, list every await from the line that obtains the stream to its first read and
name the destroy and the error listener for each exit, in round 1.

### 2026-12-04: Round 2 O2-1 and N2 fixes measured on one case each, not on A1's own edits (#38, judge_design round 3, operations)
Round 2 measured the whole-file language check on a planted untracked file only; A1's appends to ADR-0007 and
ADR-0010, which already hold Russian UI copy, make it fail on a correct change. Round 2's N2 (an explicit GUARD
check of `volumes.transcripts`) was never rendered with the no-socket file set, where Compose drops the volume, so
the line fails `guard no-socket`. Revision 4 adopted both; round 3 had to raise them.
Rule: A fix a judge proposes is measured against the design's own dictated edits and every file set or input the
checked code runs on, not only against the planted bad case.

### 2026-12-06: Architecture PASSed a ci.yml step that did not parse (#359, judge_code round 1, architecture)
Round 1 read the new step "web runs with the e2e read hold on" for its command and its place in the job, and passed.
Its `run:` was a plain scalar holding `': '` (`grep -F 'web: e2e read hold on'`), so the whole workflow failed to
parse; operations caught it. A text review of YAML does not see that a plain scalar may not contain `: `.
Rule: For every added or changed line in a workflow or compose YAML, check that a plain scalar holds no `: ` or ` #`
and starts with no indicator character, or require the tester's parse of the file at the commit, before PASS.

### 2026-12-06: Round-1 finding sized a dropped stream's slot by TCP detection only, missing the stream's own end (#164, judge_design round 2, operations)
In round 1 I wrote that "a slot of a silently dropped stream stays held for minutes" (until the hop's retransmission
timeout) and asked the design to size the per-user bound of 12 against that. The design's own T1 frees the slot when
the run ends: the registry wakes the listener, the pump sends `end` and cleanup releases the slot, and none of that
touches the socket (scratch run: `close()` after a stalled writer does not throw). So the hold time is the earlier of
the run's end (bounded by #343's deadline) and TCP detection. Round 2 copied my premise into Q6 and F9, where it would
have become a wrong comment above `CHECK_STREAMS_PER_USER`. That cost a round.
Rule: When a finding states how long a resource is held, list every path in the design that releases it (its own
exit table included) and give the earliest one as the bound, not only the slowest external one.

### 2026-12-06: Three design rounds passed the stream test plan without a header or timer guard (#164, judge_design rounds 1-3, operations)
The operations judge read the SSE headers and the keepalive cleanup in the design and passed them, but never checked
that a test would go red without them. In judge_code both mutants (`no-transform` dropped, `clearInterval` dropped)
survived all tests, and `no-transform` turned out load-bearing against Next's own gzip.
Rule: For every operational contract in a design (headers, timers, slots), name the test that fails without it before
passing the design.

### 2026-12-07: Round-1 language check diffed against origin/main itself, after a fetch, and folded rg errors into a pass (#343, judge_design round 2, operations)
My round-1 B1 replacement used `git diff --name-only origin/main`, and command 1 fetches first. I measured it only
while origin/main still equalled the base. In round 2 the fetch moved origin/main to 869d1a5. A clean tree then showed
another PR's 2910 deletions, and the check read every file main had modified. With main touching ADR-0007, which
holds Russian UI copy, a correct change failed. Through `! ... | xargs rg`, an rg error (exit 2, e.g. a space in a
name) became `LANG-OK`.
Rule: A diff-based check a judge proposes uses the merge base (`git diff --merge-base`), is measured with origin/main
moved past the base, and tests the tool's exit code directly, not through `xargs` and `!`.

### 2026-12-07: A judge's replacement text reintroduced the overclaim it was fixing (#368, judge_design round 3, operations text, architecture review)
Round 2's operations judge supplied the last PR sentence "refreshes of open streams, and the check run writers once
#383/#384 wire them, show connection-failure". The design's own section 0 sweep says #384's start action reads the
session first (so its start writer is not reached during an outage, the same as the reads the sentence just excluded),
#382, not #383/#384, wires finishRunAtDeadline, and connection-failure appears only when the connect, begin or a
statement outside a transaction fails with a code. The architect applied the text verbatim as instructed and flagged
the clash itself; it cost round 3.
Rule: A judge who hands over replacement text checks every subject and condition in it against the design's caller
sweep before handing it over, as strictly as the text it replaces.

### 2026-12-07: Three design rounds passed a listener comment that #369's research contradicts (#387, judge_design rounds 1-3, architecture)
Section 6's new `logCheckedOutClientErrors` text ("a plain query included" would be unhandled) rests on "a plain
pool.query checkout still has only this one". pg-pool's `query` adds its own `once('error')` (index.js:464), which
plans/369-research.md:25 states. I checked section 6's texts against A3 and F10/F16, never against the library's own
listeners, and judge_code round 1 had to raise it.
Rule: For every comment text a design dictates about who handles an event, list the library's own listeners on that
path from its source (and from the earlier designs of the same component) before passing it.

### 2026-12-07: Round 1 passed an amendment without grepping the ADR for the counting sentences it contradicts (#383, judge_design round 2, security)
Round 1's R34-15 point already stated the deadline labelling and the stopped check in progress. I checked the point
against the code and against the sentences it quoted, not against the rest of ADR-0007. Rule 3 fourth bullet ("it
stops no grader", "Only an included check whose grader never started gets ... run-deadline") and R34-15's "only when
web's runner itself failed" contradict it; round 2 had to raise it.
Rule: For a contract amendment, grep the whole ADR for every term the new text changes (`run-deadline`, `started`,
`stops`) and read each hit's absolutes against it before PASS.

### 2026-12-07: Round 1 reviewed the R34-15 point's own clauses, not the ADR sentences it contradicts (#383, judge_design round 2, architecture)
Round 1 checked the new R34-15 text clause by clause against the driver and found its actor and abort-rule faults,
but did not grep ADR-0007 for other sentences about the deadline. Rule 3's fourth bullet ("it stops no grader")
and R34-15's "only when web's runner itself failed" were already false under round 1's text; round 2 had to raise it.
Rule: For an ADR amendment that adds behaviour, grep the ADR for the same subject and list each standing sentence the
point makes false, in the first round.

### 2026-12-07: Four rounds checked "nothing after dispose" per public input, never a dispose from inside a callback (#166 A1, judge_design rounds 1-4, security)
I reviewed the machine's dispose guards input by input (round 4 FAILed on attach) and never asked what a step does
after it calls `onStatus` / `onView`. C6 arms its retry timer, C12 opens its connection and the end read row runs
`#follow` after the callback, so a page that disposes the machine from inside that callback gets a stream or timer on
a disposed machine. Round 5 had to raise it, the last round without Stepan's word.
Rule: For a lifecycle guarantee ("nothing after dispose"), list the steps that call out to the caller and then keep
acting, in the first round, next to the per-input guards.

### 2026-12-07: Round-1 give-up finding named only the 20th try's lost commit (#382, judge_design round 2, security)
My round-1 finding 2 said the give-up sentence was false "when the 20th try's COMMIT applied with its answer lost".
The architect fixed exactly that, and the text stays false when an earlier try committed with its answer lost and
every later try failed before reading the attempt (the database stayed down), which is the likelier case.
Rule: A finding about a lost commit answer in a retry loop names the case for any try whose answer was lost and that
no later try read past, not one example try.

### 2026-12-07: Round 2 did not test the crashed path's lost-commit wording against a try that read the end and then threw (#382, judge_design round 3, security)
Round 2 named the earlier-try case for give-up, but did not walk the crashed path where a later try reads the stored
end (already-finished) and rejects in closeAttempt when a listener and the sink both throw (deadline.ts:74-76,
registry.ts:61-81). The architect's round 3 qualifier "no later try read the attempt" then stayed false there.
Rule: For a state claim after a retry chain ends, walk each end (give-up, crash) with every answer a try can get after
it read the row, including a throw or a lost COMMIT after that read.

### 2026-12-08: Round 1 passed mutants.py's FILE-FAIL rule and never walked the printed "rerun" path (#337, judge_design round 2, operations)
Round 1 failed the pgrep skip and the missing deps build, but did not run mutants.py's FILE-FAIL rule against a file
whose hook failed, nor run block E's "rerun" a second time. Both were in revision 1; round 2 measured a beforeAll
timeout printing FILE-FAIL 0 and the re-clone failing with rc 128.
Rule: For every summary counter a procedure script prints, plant the failure it must count (hook timeout, crash) in
round 1; for every "rerun" a block prints, run the literal twice in the same dir.

### 2026-12-08: Round 2 asked for markers between blocks but not for E to gate on U, nor for rerun conditions in code (#337, judge_design round 3, operations)
Round 2 raised run M gating on a red base and fixed clone dirs, but did not say that block E must also gate on block
U's green attempt and compare its files, nor that each prose "rerun only when ..." must be a check in the block. Round
3 then added UR and MU's load rerun as prose only, and round 3 had to raise both.
Rule: When a finding asks for gating between blocks, list every block pair in the order the procedure runs them and
every prose rerun condition, and ask for each one as code in the same round.

### 2026-12-08: Round 3 listed the rerun conditions of UR, MU, E and M, not the restart of block U (#337, judge_design round 4, operations)
My round 3 finding asked for every prose rerun condition as code but named only the blocks that rerun on an attempt,
and section 15 already showed "U attempt 2 (rerun)" on the same files. Round 4 then guarded MU, E and M per parent and
left the parent's own restart (block U) as prose, so U plus MU can still be cycled until green; round 4 had to raise it.
Rule: For a "no rerun" rule, also ask how a new parent attempt is created and require that entry point to check its
own condition, in the same round.

### 2026-12-08: Round 1 passed NV2's "no target page has a loading state" against the lesson's quiz loading state (#336, judge_design round 2, consistency)
In round 1 I checked NV2's new wording against the catalog files only. The lesson acceptance names "the quiz loading
state" (lines 432, 465-466) and `quiz.md` "Loading" draws one, so NV2 and catalog AC23 ("the lesson having no loading
state") used "loading state" in a sense the lesson's own files contradict. Accessibility had to raise it, and AC23
stayed through round 2.
Rule: For a rule that names several target pages, grep each target page's acceptance for the term the rule negates
("loading state", Skeleton, `aria-busy`) before passing it as one vocabulary.

### 2026-12-14: Round 1 passed "uncounted only when the check has passed before" in Q1 (#424, judge_design round 2, security)
The round-1 design's Q1 already cited rules.ts:368-369 with that "only", and D4 already took any streamed `passed`
result. Security passed both; rules.ts:363-366 gives uncounted results of a check whose id or kind is not current. Q1
went to Stepan with the false premise and the design then built a pass on it.
Rule: In round 1, check the premise of every open question the design puts to Stepan against all code branches, because
his answer turns it into a decision.

### 2026-12-08: Design round 2 passed an AC table and conformance block without AC2 and AC15 (#409, judge_code round 1, architecture)
I passed #409's design section 5 (conformance classification) and section 6 (AC / B table) without grepping the
design's own code text for `AC<n>`. Its dictated page.tsx, lesson-panels.ts and lesson-tabs.tsx comments cite AC2, and
its four new copy strings fall under AC15, but neither AC had a row; the tester copied the table and judge_code had to
raise it.
Rule: In judge_design, grep the reference files and hunks for every `AC<n>` and check each one has a row in the
design's AC table and in the conformance block the tester will copy.

### 2026-12-08: Design rounds listed pg's emit sites without checking which are reachable under pool.query (#395, judge_design rounds 1-2, architecture)
My round-1 finding made the architect name every `_handleErrorEvent` site (unexpected messages included) and round 2
passed the errors.ts doc "the server ended the session or sent a message pg did not expect" as matching them. Under
pool.query a statement is active for the whole hold, so those sites never fire there; judge_code round 1 had to raise
it. My own finding introduced the overclaim.
Rule: When a finding asks a text to cover more library cases, check each added case against the caller's window
(here: is an active query set for the whole hold) before handing it over.

### 2026-12-09: judge_code round 1 read every comment in capture.ts and passed a false "only" (#367, architecture)
In round 1 the architecture judge listed the answerOf doc ("only an error that left the extract is read as Docker's")
among the true comments; round 2 failed on it, because `archive.error()` read before extract() is also classified as
Docker's and a test asserts it. The comment was checked against the main path, not against every caller input.
Rule: for a doc comment that says which inputs a function treats a given way, enumerate every call site and every
value the argument can hold there before marking the comment true.

### 2026-12-09: Round 1 checked pg-pool's queue branch only for a full pool (#393, judge_design round 1, architecture)
My round-1 PASS read index.js:200 (`this._isFull() || this._idle.length`) and still accepted "a call that times out
there waited while every client was in use". I traced the queue timer for a full pool and the connect timer for a
cold one, never the warm pool, where a queued call is handed a new connection whose timer is armed after its queue
timer. The operations judge measured it with `docker pause` and FAILed the round.
Rule: For a text about which library timer or branch a call ends in, walk every branch condition of the entry point
(here: full, idle client present, empty) in a cold, warm and full state, and run the smallest script that shows each.

### 2026-12-09: Round 1 note on a "not measured" claim named one case of the lines it cited (#432, judge_design round 2, operations)
My round-1 note cited plans/367-research.md:130-134 to correct "not measured" for a link at `projects` and named only
that case; the same lines measured a link at a parent of the path. The architect fixed the named case and kept "not
measured" for the parent case, which cost round 2.
Rule: When a finding corrects a "measured / not measured" claim, list every case the cited measurement covers.

### 2026-12-15: Round 1 ran docker stop with a pooled, a silent and a stopped client, never with a slow reader (#466, judge_design round 2, operations)
Round 1 confirmed exit codes and times for docker stop and took "whole answer" from host and one-process runs. Its pooled row
had a 100-byte JSON answer. A reader that is behind by more than the socket buffer loses the tail when the container exits,
with revision 1 as much as with revision 2; round 2 had to raise it.
Rule: For a change that ends a process earlier, the first round's docker stop matrix has a slow reader of a large body in
another container, compared by hash with the base.

### 2026-12-15: judge_design passed a conformance list without AC21 and AC113 to AC115 (#445, judge_code round 1, architecture)
Design section 8 listed eight ACs. The reference check-bar-slot.tsx cites AC21, and AC115 of acceptance.md names the check
rows of #424 in its own text. The #409 rule above (grep the reference files for `AC<n>`) was not applied in either round,
and the tester copied the short list.
Rule: In judge_design, also grep acceptance.md for the issue number, its parent issues and the component's name, and
require a row for each AC that comes up.

### 2026-12-15: My round-1 finding on the #458 hand-over used "whose own pending read is answered 401" (#425, judge_design round 2, operations)
Round 1 rightly failed the hand-over for putting the F2 re-set on a press after the 401, but my finding phrased the
trigger as the press "whose own pending read is answered 401". checks.md says "whichever pending request brings the
401", and AC115 (f) with #458's tests include a visibility read pending before the press. The architect copied my
wording and round 2 had to fail the narrowing.
Rule: When a finding restates a spec trigger, quote it verbatim from the spec, not in my own words.

### 2026-12-15: My round-2 finding gave one example of "whichever pending request" (#425, judge_design round 3, operations)
Round 2 quoted "whichever pending request brings the 401" but named only one case, a visibility read pending at the
press. The architect added exactly that case; the start answer and the read after a refusal, which the "as above"
clause of AC115 (f) names next to it, are still missing from section 13 and the live #458 comment.
Rule: When a finding quotes a spec trigger, also list every case the spec's own enumeration names, not one example.

### 2026-12-15: judge_design passed the retry's baseline write in non-visibility phases (#425, judge_code round 1, architecture)
Five design rounds checked the retry's state table row by row but never followed a "view only" row (ending, reconnecting
with the followed run already finished) into its failure branch. The retry sets the baseline to the followed run there, so
a failed end read or a give-up leaves a visibility read with B11, against checks.md B34 and :373-378.
Rule: In judge_design, for each state-table row that writes the baseline, trace the next failure of the pending end read
or stream and check what a later visibility read announces.

### 2026-12-17: My lens.py mis-measured and checked one direction only (#217, judge_design round 2, assessment)
Round 1 handed over lens.py and a "key not the longest" rule. v1 cut a key at the first `**`, so a glob inside the key
(`generated/**`, `packages/web/**`) truncated it (L2-Q6 read 39 instead of 70, L4-Q5 c 52 instead of 66), and it
split distractors only on "Wrong:"/"Wrong.", so "Wrong order." was counted (L1-Q4 c 76 instead of 63). The
orchestrator reported those false ratios. The script and my rule also never looked at the shortest option, and the
redraft overshot into "key is the shortest" in L1.
Rule: A measuring script handed to another role is tested on the edge cases of the text it reads (markup inside the
measured span, variant separators) before it is cited, and a cue rule is stated and checked in both directions.

### 2026-12-17: Three design rounds accepted "theory example is `vendor/`" without comparing it to the item's stem (#217, judge_content round 1, assessment)
Design rounds 1-3 checked every "theory must not contain" note against the named scenario, but not against the
decision the theory example walks. In L2, the `vendor/` problem plus its `Edit(vendor/**)` fix walks L2-Q6 with only
the folder renamed. The L4 lint-on-save PostToolUse example does the same for L4-Q1, and the L1 `env` cloud example
for L1-Q8. All three reached content.
Rule: In judge_design, put each theory example next to the item it serves. Compare the stem's situation, the
decision it asks for and the key. If only names differ, the example solves the item.
### 2026-12-17: Round 1 asked for CI steps per evidence item but not whether their output survives a green run (#217, judge_design round 2, operations)
Round 1 failed the re-run plan and asked the design to name the CI step for each item. It did not check that the named
outputs are readable on a passing run: the github reporter names no passed test and the JSON report is uploaded only on
failure, so round 2 had to raise it.
Rule: When a finding asks for an evidence source, check in ci.yml that the source is printed or uploaded on success.

### 2026-12-17: Round 1 "corrected" a right line number to a wrong one (#217, judge_design round 2, architecture)
Round 1 told the architect that handover.spec's course heading line is :87, not :86. On main (1d84b84) and on the
branch, `grep -n` puts `getByRole("heading", { level: 2, name: course.title })` at :86. The architect followed the
note, so the design now cites a wrong line in section 1 D3 and the conformance table.
Rule: Before a finding corrects a line number, run `grep -n` on the exact expression at the reviewed commit and quote its output.

### 2026-12-17: Round 1 passed an unnamed progressbar as a note (#517, judge_design round 2, accessibility)
Round 1 saw that `role="progressbar"` in `design/flows/quiz.md` had no accessible name and passed with a note.
A role whose name ARIA requires, left unnamed, is a concrete 4.1.2 failure and an axe serious finding, so a
note let it survive into round 2 unchanged.
Rule: A missing required accessible name is a FAIL, not a note, even when the fix is one clause.

### 2026-12-17: Round 1 did not cross-check new controls against the quiz notice press rule (#517, judge_design round 2, usability)
Round 1 checked the new views' own focus table but not the unchanged rules that enumerate press targets in the
Квиз panel ("Removed while focused", quiz.md:761, :880-881), so round 2 had to raise the conflict.
Rule: For every new control in a delta, grep the unchanged rules of the same panel that list controls by name.

### 2026-12-17: Earlier rounds measured the quiz block but not the lesson header above it (#517, judge_ux round 3, consistency)
My round-2 geometry probe listed only quiz parts (heading, strip, card, rail), so it could not see that the exam
lesson's breadcrumb, h1 and tabs keep a different left edge, nor the 32px mobile gutter of the no-environment lesson.
Rule: A left-edge probe includes every block in the scroll column (breadcrumb, h1, tabs) and compares gutters across lessons.
### 2026-12-17: Round 1 A7 listed eight keys with reasons and missed five more (#217, judge_design round 2, assessment)
Round 1 named 2.1 Q4, 2.3 Q1/Q3/Q5, 2.4 Q1/Q8, 3.3 Q1, 3.4 Q10 and left 2.2 Q4, 2.4 Q7, 3.1 Q2, 3.1 Q7 and 3.4 Q3, whose keys
carry the same "so ..." or "X; do Y" reason. The architect fixed exactly the list and wrote a general rule that its own new
distractors then broke ("so ...", "because ...", "whose counts are final"), so round 2 failed on the same finding.
Rule: When a finding is a pattern over options, grep every option line in the design (keys and distractors, changed and
unchanged items) and list every hit, plus any exemption the rule needs.

### 2026-12-17: Rounds 1 and 2 checked stem exclusion only on items that changed (#217, judge_design round 3, assessment)
Round 2 failed 3.4 Q9 and 2.4 Q4 for distractors the stem rules out, but never read the unchanged items against the
same test. Round 3 found eight more from section 3/5 that were there since round 1: 2.2 Q5 d2/d3, 2.2 Q6 d1/d3, 2.3 Q5
d3, 2.4 Q2 d2, 2.4 Q5 d3, 3.1 Q1 d1, 3.2 Q4 (all three distractors), 3.4 Q4 (d2, and d1/d3 readable as working). The
architect's 13.8 list copied my partial scope, and the design took a third round.
Rule: When a round introduces an option test (stem exclusion, theme split, clause grep), apply it to every item of every
quiz in that same round, read stem alone against each option, and list every hit; never only the items that changed.

### 2026-12-22: Design rounds passed a dictated "give peers 2 s to answer, then close the server" (#479, judge_code round 1, architecture)
Design section 1 dictated main.ts:20-22 with the server close after the grace, while the same section arms an unref'd
timer and calls `app.close()` at once. Three design rounds passed it; judge_code had to FAIL the shipped header.
Rule: In judge_design, read every dictated step list with "then" against the design's own call order and await points.

### 2026-12-22: Round 1 passed the closeAll doc's "a late shell is killed" against the design's own F9 (#480, judge_design round 2, architecture)
Section 1 (a) "a shell that arrives after the close is killed without becoming a session" was in revision 1. I failed the
missing connect doc and catch comment but did not read (a) against F9 and section 5, which say the kill on this path can
miss the pid file and leave the shell running. The #156 entry above is exactly this rule; round 2 had to raise it.
Rule: In judge_design, read each dictated comment sentence against every residual row of the same design (failure modes,
what NOT to build) in round 1, not only for presence.

### 2026-12-22: Round 1 passed an F31 `F6` landing that skips the root error (#536, judge_design round 2, usability)
Round 1 checked F31's new keyboard sentence only for the unreadable-row case and passed it; it never put the root
error state against "or on `main` itself when no row has a link", where the app lands on "Повторить".
Rule: For every new keyboard or focus sentence, walk it through each error and empty state of the same flow.

### 2026-12-22: Round 2 proposed a step 8 command tested only with zero untracked files (#542, judge_design round 3, operations)
My round-2 fix for the language check put `$(git ls-files --others ...)` into an unquoted `$u`. I checked it in the
empty case only. The tester's shell is zsh, which does not split `$u`, so two or more untracked files make rg exit 2
and the scan never runs. The architect copied the command and round 3 had to fail it.
Rule: A command proposed in a finding is run in the tester's shell (zsh here) with 0, 1 and 2+ inputs, one name with a
space, before it goes in the report.

### 2026-12-22: Round 1 checked T5's mutation but never ran T5's own setup (#482, judge_design round 2, operations)
Round 1 measured M5 and the preClose order, but did not run T5's first steps. Two `PUT W` on one key are serialised
by the manager's per-key mutex (manager.ts:120), so T5's `callCount 2` wait can never pass; round 2 had to raise it.
Rule: For every new test the design dictates, run its arrange steps in a scratch test once, not only the mutations.

### 2026-12-22: Round 4 described a one-test probe's output as if it were the suite's (#482, judge_design round 5, security)
Round 4's finding said the throw "escapes as an uncaught exception" and vitest reports "Errors 1 error", measured on
a single-test scratch file. The architect copied both into revision 5. On the real errors.test.ts the two `%zz` tests
give "Errors  2 errors", both "Unhandled Rejection". The extra round was spent on wording a judge supplied.
Rule: When a finding quotes tool output, say which file produced it, or measure on the real file the design will cite.

### 2026-12-22: Round 1 A1 named the stage's shell and config comments but not README.md (#543, judge_design round 2, architecture)
My round-1 A1 listed ci.yml, isolated-stack.sh and playwright.config.ts as the comments the gated stage change makes
false. README.md:171-173 (what E2E_COURSE_UNREADABLE does) and :260-263 (the isolated-stack --e2e lines) are in the same
class and were not named, so revision 2 fixed exactly my list and missed them.
Rule: For a "stale description" finding, grep the whole repository (README and docs included) for the stage's switch and
spec names and list every hit, not the first files that come to mind.

### 2026-12-23: Round 1 checked C1's sentences but not the wrapped "Проверки / завершены" at checks.md:314-315 (#134, judge_design round 2, usability)
`checks.md:314-315` ("Проверить" after an end text, `aria-disabled` "Проверки завершены" when nothing is left to run) was
on main in round 1. I failed C1's "only next step" import but grepped the reason only line by line, so the wrapped
statement of the post-run reason was not raised until round 2.
Rule: When a finding concerns a UI string in prose, grep it with a multiline pattern too (`\s*\n\s*` between words) and
name every hit in the same round.

### 2026-12-23: Round 1 passed the walk table's "builder name" reading of acc:2922 (#472, judge_design round 2, usability)
C3 was in round 1 and its walk table kept acc:2922 ("its reason and re-set are #458's, FU38") and did not list
ia.md:378 ("In the app: FU38 (#458)"). Round 1 did not grep "FU38" across design/ against C3's new text, so round 2
had to raise two lines that C3 leaves contradicted.
Rule: For a "stale after #N" item, grep the issue and FU ids it retires across design/ and read every hit for each
claim it makes (reason, re-set, builder), not only the lines the item edits.

### 2026-12-23: Round 1 passed P1's "7rem leaves the longest status word room" without measuring it (#472, judge_design round 2, accessibility)
The sentence was in round 1's P1 README text. Round 1 raised the missing overflow-wrap (C1) but took the width
claim from the app's comment. Measured in round 2, "запускалась" needs 83.7px where 64px are left on the
practice step at 320px.
Rule: In judge_design, every 320px fit claim is measured in the prototype for the longest value, not read.

### 2026-12-23: Round 1 listed four code words in E1 and passed two more out-of-vocabulary phrases (#488, judge_design round 2, consistency)
My round-1 finding named "router push or replace", "commits", "new page" and "a page that is leaving". E1's "a
navigation back to the same page" (an in-page traversal in ia.md, "no navigation") and E2's "a press in that window
... does not reach the service" (broader than the environment calls E1 holds) were in revision 1 and were not named,
so revision 2 fixed exactly my list and round 2 had to raise them.
Rule: For a vocabulary finding, walk every noun phrase of the new rule and reason sentences against the terms list and
against the rule's own scope, and list every hit, not the first few.

### 2026-12-23: Rounds 1 and 2 passed "parked" in NV2's rule text (#488, judge_design round 3, consistency)
"A parked start ... a parked terminal open ... a parked "Продолжить работу"" was in E1 from round 1, a code word
(`navigation-gate.ts` `parked`) found in no design file. My round-1 finding named the code words "router push",
"commits", and my round-2 one "environment region", but neither walked "parked", so round 3 had to raise it after E7
and E2 had settled on "held back".
Rule: For a vocabulary finding, grep every noun and participle of the applied rule text against `design/` (count 0
means undefined) and list every zero, not only the words that look like code.

### 2026-12-23: Round 1 passed 7.4's progress-restore line order without simulating it (#491, judge_design round 2, operations)
Round 1 flagged the 7.3 "next line" wording but not 7.4's "then attempts_restored=yes, lesson_progress_hidden_before=no",
which reverses the script's emission order. Simulating the K8 printf/sed output took one command and showed it.
Rule: For every log-line criterion with an order word, print a simulated log from the dictated script lines and read
the criterion against it in the same round.

### 2026-12-23: Round-2 note gave the check-state Alert a wrong drawing mechanism (#491, judge_design round 3, architecture)
My round-2 note asked F12 to say CSE-2's Alert is "drawn on the client" by `machine.mount(loaded)` (check-bar-panel.tsx:137).
Revision 3 copied it. The checks tab reads `layout.checkView`, seeded in a `useState` initializer from
`viewBeforeMount(initialCheckState)` (lesson-layout.tsx:77-79, initial-view.ts:18), so the Alert is in the first render,
server HTML included; `mount` with `failed` only republishes the same unreadable view (check-bar/machine.ts:263-266).
Rev 2's "server-rendered Alert" was closer. The conclusion (no server action, default timeouts) still holds.
Rule: Before a note names which call draws an element, trace the element's prop back to its first `useState` value and
check whether the call only republishes it.

### 2026-12-23: Round 1 checked PL1's count for action queueing but not for prefetches of the same path (#563, judge_design round 2, operations)
Round 1 failed PL1 because queued server actions hide during the hold, but did not ask what else hits the held path. A
refresh re-prefetches visible links, the rail's self link included, and `isRefreshOf` counts those as refreshes, so
round 2 had to raise it on the reworked step 7.
Rule: When a finding touches a request counter, enumerate every request class the counter's predicate matches before
proposing the fix.

### 2026-12-23: Rounds 1-2 checked conformance against design/pages/lesson only, not lesson-practice (#486, judge_design round 3, architecture)
The design edited practice/page.tsx from revision 1, the route of `design/pages/lesson-practice/` (Status: ready, AC1-AC7).
Rounds 1 and 2 failed the conformance block against `design/pages/lesson` and ADR-0006 item 5 but never mapped the
changed files to every design page, and round 2 named "screenshots" without saying prototype and app, so revision 3
added app shots only. Both surfaced in round 3.
Rule: In round 1 of any ADR-0006 review, map each changed app file to its `design/pages/<slug>/` (route and shared
components) and list every page; an evidence finding names both halves of each screenshot pair.

### 2026-12-23: The #134 rounds passed B35's one-reason exception next to R1's two-reason order (#134, judge_design merge round, accessibility)
R1 in `ia.md` says both nothing-to-run reasons win over "Сначала войдите снова"; `checks.md` B35, `acceptance.md` B35 and
AC115 (f) still say only "Проверки завершены" holds over it. The #134 rounds checked R1's order but did not grep the
rows that state the same order as an exception, so the merge round had to raise it.
Rule: When a review checks a precedence order, grep every "unless"/"stays where it holds" sentence that restates it.

### 2026-12-23: Round 1 checked where the revoked cookie lives, not what the server does with it (#570, judge_design round 2, operations)
Round 1 failed E-keep-401 because a same-context sign-out empties the jar, and stopped there. The server side of the
same request (Better Auth deleting the cookie through nextCookies, Next re-rendering the page and redirecting) was not
traced, so rev 2 fixed the jar and round 2 had to fail the arrange again.
Rule: When a finding is about an e2e arrange that produces an error answer, trace that answer through the server's
auth hooks and the framework's response handling too, not only the client side.

### 2026-12-23: Round 1 dictated `set -e` shell for the stack claim without running it in the tester's shell (#649, judge_design round 2, operations)
My round-1 O1/O3 text gave `set -eu; mkdir ... && printf ...; echo CLAIMED` style blocks and reasoned about `set -e`
semantics. In round 2, running the same lines directly in the Bash tool showed errexit is ignored there altogether,
so every `set -eu` block in section 8 fails open; the architect copied the premise from my finding.
Rule: Before a judge dictates or accepts a fail-closed shell fragment, it runs the fragment's failure path as a Bash
tool call itself, not only under `bash -c`/`zsh -c`.

### 2026-12-23: Round 1 accepted a test.fail() red-proof readout without checking Playwright writes it (#673, judge_design round 2, operations)
Rev 1 already said "read the failure messages in the log's report or in apps/web/test-results/" for R1 and R3. My
round-1 finding fixed which assertion R3 fails at, but never asked whether an expected failure prints anything; under
the list reporter and retain-on-failure it prints and keeps nothing, so round 2 had to raise it.
Rule: When a procedure reads evidence from a reporter or artifact, check in the pinned tool's source that the
outcome in question actually produces that output, in the same round.

### 2026-12-23: Round 1 passed a wrapped Playwright error whose text carried the request's cookie (#673, judge_code round 1, security)
a896e78's StartStubError wrapped `String(error)` of a throw from `route.fetch` and kept it as `cause`. Playwright
1.64.1 appends a "Call log:" to that message listing every request header, and the armed action's headers carry the
test user's session cookie, so a failed stub would print the token in the CI job log and the uploaded e2e report.
`progress-read-fault.ts:24` already states this exact class ("the Playwright report prints a message and its cause").
I passed round 1 without asking what the wrapped text contains; the tester found it while proving the architecture fix.
Rule: When a diff puts a caught error's text or `cause` into a message, assertion or log, read what the thrower's
message holds (for Playwright network calls: the call log with headers) and require only a sanitized first line.

### 2026-12-23: Round 1 prescribed "a detected run/spec mismatch = 0" without generating honest runs to test it on (#632, judge_content round 2, assessment)
Round 1's assessment fix 1 asked for 0 on a mismatch and fix 2 for comparing "only lines printed by the api binary",
but named no honest outputs those rules must still accept. The designer bound them to the test count in the spec
and to `log.*`/`fmt.Fprint*` calls; a three-project Playwright config, a looped `test(...)` and a `slog` healthcheck
are honest and now score 0. Round 2 had to raise them.
Rule: A judge fix that turns a mismatch into 0 lists the honest variants it must not catch (tool defaults, other
print APIs, parametrised forms), runs one of each, and says so in the finding.

### 2026-12-23: Rounds 1-2 tested the 06 count rule only on green runs piped through a non-terminal (#632, judge_content round 3, assessment)
Round 2 asked for the count rule to accept the three-project init config and loops, and checked it on passing runs.
Neither round fed it a failed run (which the 1-band names) or a test that prints, and the designer's measurement ran
without a pty, where the `line` reporter keeps its progress lines. In the learner's terminal they are erased, and a
`console.log` leaves header lines that break the count; a failed run breaks "N passed". Round 3 had to raise both.
Rule: When a band names a case (a failed test, no paste), feed that case through every 0 rule above it; measure
reporter output in a sized pty as well as a pipe before accepting a "measured" claim about what a terminal shows.

### 2026-12-23: Round-1 consumer finding named the files, not the assertions in them (#713, judge_design round 2, architecture)
Round 1 A3 said PG2/PG4 would throw on the missing mock export and asked for every constructor and mock to be listed. It
did not read the rest of course-pages.test.tsx (PG5 counts the shared `failingQuery`, :466) or the existing checks-tab
tests against the harness default "empty loaded history" that was already in rev 3 (CE-4a asserts no h3, :1250). Rev 4
listed the files and dictated fakes that turn both red; round 2 had to raise them.
Rule: A consumer finding walks every existing assertion of each listed test file against the change's new calls and
elements (call counts, single-element role queries, absence checks), not only whether the file compiles and imports.

### 2026-12-23: Round 1 asked for a mutant scratch worktree's teardown without asking which verb and gate it meets (#713, judge_design round 2, operations)
My round-1 O3 asked rev 4 to give the mutant worktree a ref, install, build and teardown. I did not check that
`git worktree add`/`remove` is the shape orchestrator_mistakes #148 already ruled out, nor that the write gate treats a
registered worktree with no state as "no-pipeline" and blocks the tester's edits there; rev 4 built the teardown I asked
for on that base, and round 2 had to fail it.
Rule: When a judge finding touches where a role writes files, it names the mechanism (clone, not worktree) and checks
it against the write gate's owner rule and the feedback precedents in the same round.

### 2026-12-23: Rounds 1-2 read the mutant column without walking M21 through AH-AD6's sequence (#713, judge_design round 3, architecture)
AH-AD6 and its M21 row stood from rev 4. Rounds 1-2 checked the deep link rows and the tab gate but not that the
dictated sequence makes `checkView` change while focus is off the target; it never does, so M21 survives. Found only
in round 3, the last allowed round.
Rule: In round 1, walk every row of a mutant column through its test's dictated steps (where focus is, which deps
change, which elements exist at each step) and name the step at which the assertion first diverges.
### 2026-12-23: Rounds 1-2 accuracy passed "2023-06-01 accepts only the defaults" without reading the table row (#577, judge_content round 3, accuracy)
06/02 theory.md:109-110 was in the round-1 diff. The Thinking configuration "Sampling parameters" table it cites gives
`top_p` "Only 0.99" and `top_k` "None" for 4.7 and later, and a 400 for `temperature` with `top_p` even at defaults.
Rounds 1-2 checked the `2026-10-21` half of the sentence and the glossary quote, not the second clause, so it surfaced
only in round 3.
Rule: For a sentence that summarises a source table, open the table and check every cell the sentence covers in round 1.

### 2026-12-23: Round 1 checked 1.1f's sums but not its list of unbounded waits (#646, judge_design round 2, architecture)
Round-1 ARCH-3 rechecked the bounded terms of the HELD_TEST_TIMEOUT_MS comment and passed its closing list "goto in
both, waitForURL in a client arrival" as the waits with no timeout. The config sets no actionTimeout (default 0, no
limit), so every click, focus and key press is unbounded too; it surfaced in round 2.
Rule: For a timeout comment, check both halves in round 1: each bounded term against its call, and the "no timeout of
their own" list against every call in the test and the config's action and navigation defaults.

### 2026-12-23: Round 2 passed the rerun's clone prep without walking it for a rerun (#646, judge_design round 3, operations)
5.4's rerun bullet says "on a fresh clone prepared as below", and the prep's step 2 runs `test ! -e "$S/m-<b>.jsonl"`
inside a `bash -eu` block. On a rerun that file is run 1's output and exists, so the prep as written stops before the
rerun (fail safe: the SHORT case goes to Stepan instead of being filled). Round 2 checked the rerun's trigger and
verdict, not the commands that start it, so round 3 found it as a note.
Rule: For every rerun or retry a design adds, walk the dictated prep and launch commands with the rerun's own labels
and file names, not only the rules that decide whether it runs.

### 2026-12-23: Round 1 grepped the only-lists of the new quiz state but not the #517 view list (#698, judge_design round 2, consistency)
Round 1 caught A:676-681 ("Попыток пока нет" only-list) for `#state-quiz-open-finished` but did not grep the other
lists naming its model `-row`; A:688 ("question 1 in `#state-quiz`, `-row`") surfaced only in round 2.
Rule: For a new state, grep its model state's id in every short form (`#state-x`, `` `-x` ``) across design/ in round 1.

### 2026-12-23: Round 1 prescribed "kill only our own process group" without checking the run's process tree (#715, judge_design round 2, operations)
My round-1 O1 asked for a setpgrp launch and a group kill on a collision, and did not ask whether every stage stays
in that group. turbo puts each task in a new process group, so the e2e suite survives the kill; round 2 found it by
rehearsing turbo itself.
Rule: Before prescribing a group kill, run the real launcher chain under setpgrp and list pid/ppid/pgid of every
descendant; require the kill to cover each group that appears.

### 2026-12-23: Rounds 1-2 accepted a saved PGID as the identity of our run without asking how fast pids recycle (#715, judge_design round 3, operations)
Both rounds checked which groups K kills, not whether `$PG` read from the .pgid file is still our process when R, K
or Normal end run, possibly an hour later (F18). On this Mac pids wrap in about 18 minutes, so a delayed K can hit
another session's group leader; round 3 found it by measuring the pid rate.
Rule: For every block that signals a pid saved earlier, ask what else that pid can be by the time the block runs, and
require a start-time (lstart) match, as stack-claim.sh does.
### 2026-12-23: Round 2 consistency passed the #723 retag with one Interactions row still on #36 (#719/#724, judge_design round 3, consistency)
Round 2 checked that A1-A49 apply and that the content-word hits were edited or kept, not that every line naming
`#state-history-quiz-open` carries the new release once the edits are applied. `acceptance.md:339` (F19.2 row)
keeps "(from #36)" next to A15's "(from #723)" on `:338`; it surfaced in round 3.
Rule: For a retag, apply the planned edits to a copy and grep every retagged state id in the result for the old
release in round 1.

### 2026-12-23: Round 1 prescribed "kill -TERM the claim pid" without walking a TERM that lands inside the teardown (#714, judge_design round 2, operations)
Round 1 asked for TERM as the only stop and for the EXIT trap to tear down "at every stage", but checked only the stages
before and inside the main body. A TERM delivered while the EXIT trap runs kills bash 3.2 mid-teardown (measured), and
the disk trigger round 1 asked for fires likeliest then. Round 2 found it.
Rule: When a judge fix prescribes a signal, test it against every stage including the handler it relies on, on the
shell that will run it, before writing the fix.

### 2026-12-23: Round 1 passed diff-based gates that are blind to the new test file (#569, judge_design round 2, operations)
Round 1 read steps 8, 9a and 9b of the tester procedure and checked their regexes, but not what `git diff <BASE>` sees
at the tester's time: the fix is uncommitted, so the new `press-expiry-report.test.tsx` is untracked and invisible to
all three. One scratch-repo run with an untracked file showed it.
Rule: For a `git diff`-based gate, run it once in a scratch repo with an untracked new file holding a hit, and see it go red.

### 2026-12-23: Round-2 note asked for a Monitor until-loop the tester cannot run (#569, judge_design round 3, operations)
My round-2 note on the 90-minute stack limit named the Monitor tool, and rev 3 copied it into 10b. The tester role has
no Monitor (tester.md `tools:`), a lesson already on file from #309.
Rule: Before a note names a tool for another role, read that role's `tools:` frontmatter.

### 2026-12-23: Round 3 asked for a SIGKILL path "under the 600000 ms tool timeout" without running a call past it (#569, judge_design round 4, operations)
My round-3 finding (2) took for granted that the Bash tool kills a call at its timeout, and rev 4 built its kill rows
on that. One call with a 3 s timeout showed the tool moves it to the background and the script runs to its end.
Rule: Before a finding states what a tool does at a limit, push one call past that limit and read the tool's answer.

### 2026-12-23: Round 1 named "gate" and "operator" and passed "auth API" and "the visitor" beside them (#712, judge_design round 2, consistency)
My round-1 C1 quoted "the same gate as the auth API" and named only "gate"; C2 named "operator" in auth.md but not
"the visitor" in accounts.md F23 error states, a noun with no other hit in `design/`. Both stood in rev 1 and had to be
raised in round 2. Round 1's C3 also stated "every issue-marked `data-state-label` reads (from #N)", which the note
repeats; 151 labels in `design/pages` use the "#220, ..." / "#517, ..." prefix form instead.
Rule: For a vocabulary finding, grep every noun of the quoted sentence and every actor noun of its paragraph against
the base `design/` and list each zero; before a finding states a form "every" label uses, grep all labels for it.

### 2026-12-24: judge_design rounds 1-5 checked the "(from #N)" label form, not what "#712" means there (#712, judge_ux round 1, consistency)
Round 1's C3 asked for "(from #712)" in place of "(#712)" because the other labels use that form. No round asked
whether N in those labels is a dev issue. The 2026-12-01 product-designer rule says it must be, and the design-issue
exceptions (#525, #764, #220) each have a definition sentence in design/. Round 5 passed the rev 5 decision to name
the dev build (#805) only in the PR.
Rule: For every "from #N" marker a design adds, check whether N is a dev or a design issue. For a design issue,
require a definition sentence in design/ that names the dev issue that builds it.
### 2026-12-23: Rounds 1-2 passed the 9.5/9.7 shot evidence without taking one shot (#723, judge_design round 3, operations)
Rounds 1 and 2 checked the shot paths, names and counts of plans/723-design.md 9.5 and 9.7, but never opened a shot.
One run of the 9.7 loop showed the full-page shots end at the first check row: the lesson pane scrolls inside a
viewport-high layout, so the history the shots are meant to show is not in them.
Rule: When a procedure's evidence is a screenshot, produce one and look at it before passing the step.
### 2026-12-23: Round 1 asked how the startup wiring loads, not whether anything proves it runs (#78, judge_design round 2, operations)
Round 1 found that the static import broke `startup.int.test.ts`, and checked the fix's loading only. Whether any test
or CI step goes red when the new step is simply not called surfaced in round 2, though ci.yml already holds the #342
startup-log guard for exactly this class.
Rule: For every new startup or wiring step, ask in round 1 what goes red if the call is deleted, and grep ci.yml for
the existing startup-log guards it should join.

### 2026-12-23: Round 1 failed one absence word in case 3 and passed the `?token=q` letter beside it (#708, judge_design round 2, architecture)
Round 1 A1 failed `/cookie/i` on `stack` for a common word in the text, but did not walk the other absence assertions
of the same case. "keeps no `q` in the message" was there too, and line 1 of the real error ("apiRequestContext.get")
holds a "q". Round 2 had to raise it.
Rule: When failing one absence assertion for a token that occurs naturally, walk every absence assertion of the test
file against the full text produced, in the same round.

### 2026-12-24: Round 1 asked for stem conditions without saying how, and compared only one item with the mocks (#773, judge_design round 2, assessment)
Round 1 A4 asked that the 03-3 stem say "one workspace and nothing else"; the architect copied it, and the stem now names the
key. Round 1 also failed 01-6 for sharing two distractors with a mock B item, but did not put 04-1 beside mock A
`ccd-mock1-misleading-tool-label`, which shares three.
Rule: When a finding asks for an excluding condition, check that the proposed wording does not repeat the key's words. When
one item fails for overlap with a mock, compare every item of the module with every mock item of the domain in that round.

### 2026-12-23: Round 2 prescribed a threshold-crossing paired rule without its power condition (#744, judge_design round 3, architecture)
My round-2 fix for R0 (second press past 5 s while its control is within, in 9 of 10 pairs) was checked on quiet-host
product logs and on noise logs, not on a log where load and the product cost act together. With controls past 5 s
the rule has no pairs to count and R0 prints R0-OK on a real 2 s cost; it surfaced in round 3, the last round.
Rule: When a judge prescribes a statistical stop rule, run it in round 1 on the four arranges: neither, product only,
load only, both, and name what it prints when it cannot decide.

### 2026-12-24: Round 1 asked for a 2-minute recheck without placing it against the build window (#464, judge_design round 2, operations)
Round 1 copied "recheck two minutes after start" from tester_mistakes #467 into the fix. The window it guards lasts
until `up -d --build` creates the run's first object, which can be longer than two minutes on an uncached build; round 2
had to ask for a second recheck after `OK web answers`.
Rule: When a fix prescribes a timed recheck, tie it to the event that closes the race (first object created), not only
to a clock.

### 2026-12-23: Round-1 finding said the call log holds the URL "in every case" from the research table alone (#732, judge_design round 3, architecture)
My round-1 FAIL on the line-1 absolute said "Only the call log and `log` hold the URL in every case", taken from research
section 1's 11 measured cases. Rev 2 and rev 3 kept that universal in the header, section 1, commit 2 and the PR body.
In playwright-core 1.64.1 a goto on an already closed page fails before `gotoImpl` logs `navigating to`
(coreBundle.js:20140-20142, :20188-20189) and reaches the caller with `log = []` and no call log (:65448-65449).
Round 3 had to raise it.
Rule: A judge's replacement wording that keeps an "every" is checked against the library source for paths that fail
before the line that produces the claimed text, not only against the measured table.

### 2026-12-24: Round 1 checked seams between sections, not a table's rows or a closing program's output (#770, judge_design round 2, pedagogy)
The settings rows in 03 S2 and the plain retry printed for letter 188 in 04 were both in the round-1 design. Round 1 did not
raise them, and its way out for 04 dictated the `next_step` shape without asking what it prints for 188.
Rule: In round 1, tick each table row against its section's question, and compare each line of a closing program's output with
the section that decided that case.

### 2026-12-24: Rounds 2-3 passed "a page.goto that fails with a network error prints the full URL on line 1" (#732, judge_design round 4, architecture)
The sentence stood in commit 2 and the PR body from rev 2 on. Rounds 2 and 3 read its second half (the call log) and
asked for a sweep of "every/always/never/all/any". Neither checked the first half against research section 1's "page
closed" row (`net::ERR_ABORTED; maybe frame was detached?`, no URL), and the sweep did not cover a generic-article
universal. Round 4 had to raise it.
Rule: When a judge asks for a sweep of absolutes, it names generic "a/an <case> does Y" sentences as part of the class,
and checks both halves of every sentence it rewrites against the measured table.

### 2026-12-24: Design rounds dictated and passed committed comments that cite "research section 1" (#732, judge_code round 1, architecture)
Round 4's replacement text for the navigation-error.ts header ended its first clause with "research section 1", and
rounds 1-5 passed the test's TARGET_ORIGIN comment ("measured in the research harness") and the unversioned
`coreBundle.js:24931` in the withoutToken doc. The research lives in git-ignored `/plans/` and goes with the worktree,
and the bundle line moves on the next Playwright upgrade, so the committed comments point a later reader at nothing.
The coder copied them word for word; judge_code round 1 had to FAIL them.
Rule: A judge's dictated comment text cites only what a later reader can open from the repo (a committed file or test,
an issue or PR number, a versioned vendor path), never `plans/` or "the research"; check every source pointer in the
dictated comments before PASS.

### 2026-12-24: Design rounds passed a new CI prerequisite of `pnpm test` without its local twin (#732, judge_code round 1, operations)
Operations rounds 1-5 measured the checks-job install step (duration, placement, cache path) and never asked who
else runs `pnpm test`. README "Getting started" (README.md:44-45) does, on a fresh clone with no browser, and goes red.
Rule: For a new CI step that a test needs, grep README and scripts for the command the step precedes and check each.

### 2026-12-24: Round 1 checked reflow by width only, so a dialog with no visible text passed (#764, judge_ux round 2, accessibility)
The accessibility round 1 PASS covered 320px width at normal heights. At 320x256, which is 1280x1024 at 400 %, the "Теория"
dialog shows its title and link and no text, and the "Клавиши" panel loses its last row. Neither was changed after round 1.
Rule: In judge_ux, measure 1.4.10 at 320x256 as well, with every overlay open: visible height of the scrolling part above 0,
and its end reachable by wheel and by keyboard.

### 2026-12-24: Round 3 failed the variant of "Повторить" and passed the title beside it (#764, judge_ux round 4, consistency)
Round 3 compared the button of the lesson-theory error Alert with the other pages and did not compare the Alert's title: a plain `p`
where README "Alert" and four pages have a focusable heading. The earlier rounds also missed "Пройти заново" in the README and
gallery result block of exam mode. Both surfaced only in round 4.
Rule: When one part of a component differs, compare the whole element (tag, class, id, tabindex, aria) with its twins and with `main`
in the same round; for a moved control grep its label across README and the gallery.

### 2026-12-24: Low windows were checked for overlays, not for focus moved by a script (#764, judge_ux round 4, accessibility)
After the exam strip stopped sticking on a low window, the round 3 accessibility review measured overlays and tooltips there, but
did not catch that the exam's own buttons then scroll the focused heading out of the window. It surfaced in round 4.
Rule: In judge_ux, press every control that moves focus (next, summary, send, error link, retry, restart, F6) at 320x256 and
1280x480 and measure `document.activeElement` against the window; a Tab walk alone does not show it.
