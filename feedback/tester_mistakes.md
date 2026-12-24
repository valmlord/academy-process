# tester mistakes

Lessons appended by judges when this role caused a FAIL. Load before working. Let it grow.

Format:
### YYYY-MM-DD: Short description (#issue)

What happened and why it is wrong.
Rule: One-line rule that prevents this.

### Seed: reported green for a step that was not run

A test report said "e2e: ok" while Playwright was never started; the flow was broken.
Rule: Every line of the report must come from a command you ran, with its output as evidence.

### 2026-11-04: Filled the host disk during a stack build; Docker's VM filesystem went read-only (#32)
With 2.4 GiB free and an empty pnpm cache in the image build, the tester also copied a whole scratch clone with `cp -Rc`
(about 1.7 GiB, not a free clone on this volume). The build hit `read-only file system` in /var/lib/docker; Stepan's
`academy_db-data` sits on the same VM filesystem, so his Postgres could no longer write. Recovery needed Stepan.
Rule: before any Docker build or stack run, check free host disk (`df -h /System/Volumes/Data`) and stop below 5 GiB;
make no file copies while a build runs; delete scratch node_modules and .next as soon as a check is done.

### 2026-11-11: Test report without the ADR-0006 "Design conformance" section, and a fixup left unexplained (#106)
The #106 diff touches design/pages/lesson, so ADR-0006 item 5 requires a "Design conformance" section: prototype and
app screenshots at 375 and 1280 in light and dark, every AC marked pass or fail with evidence, the token block diff,
the destructive button contrast, an empty raw colour grep. The report had none of it, also not the AC15 copy-table
comparison or the AC2 `git diff` check that design 1.1 hands to the tester, nor the command 6 line. Judge-architecture
must FAIL a change without that section. The report also did not say what the tester-phase `fixup!` into commit 10
(the destructive e2e guard) changed, so its content could not be reviewed.
Rule: When the diff touches a page under design/pages/, the report has a "Design conformance" section with one
pass/fail line per AC, and every commit the tester phase adds or folds in is named with the files it changes and why.

### 2026-11-16: Synthetic CPU load on a shared laptop starved other sessions and crashed an app (#157)
The #157 harness ran 40 `yes` processes per load run on a 10-core MacBook Air while eight other sessions worked.
Host load reached about 360, then 122 during the `lac6 4 40` run, and another app on Stepan's machine crashed.
The load also made the evidence useless: external spikes (a Docker VM at 45-663 % CPU) dominated, and three
full-suite and paired runs stopped on timeouts that hit unchanged files too.
Rule: At most 4 load generators per run, each started under `trap ... EXIT INT TERM` that kills them, every run
with its own timeout, and `pgrep -x yes` checked and reported empty after each run. Prefer evidence that needs no
synthetic load: a deterministic slow-down (fake timers, a mocked clock, an injected per-call delay) as the control.

### 2026-12-01: "Design conformance" ruled n/a because no design/pages file changed, while the diff changes the dashboard page (#259, judge_code round 1, architecture)
The #259 report says "design: n/a (no design/pages file in the diff)". ADR-0006 item 5 and tester.md step 7 trigger on a
diff that touches an app page which HAS `design/pages/<slug>/`, not on a diff of the design files. #259 changes
`apps/web/app/(app)/page.tsx` and three dashboard components and implements dashboard AC81, AC91, AC92, AC95-AC97, yet
no AC was marked pass or fail with evidence. #255's report made the same reading and was not caught. The 2026-11-11
entry above says "touches design/pages/lesson", which reads as the design file; the trigger is the page.
Rule: Any change under `apps/web/app/**/page.tsx` of a route with `design/pages/<slug>/`, or a component it renders,
gets the Design conformance section; at minimum each AC the issue implements is marked pass or fail with its test name,
and every other item is answered with its evidence or with the reason it cannot differ.

### 2026-12-02: AC68 marked "pass" with a measured client-navigation gap left out of the verdict and the residual (#270, judge_code round 1, architecture)
Run 1's own diagnosis (270-test-report-run1.md:173-190) showed the product drawing the banner over an empty page, no
Skeleton, when the click's request started before the loading-boundary prefetch of `/` ended; measure "S1 race" and
sweep-r6 confirm it is product behaviour, not only S1's. Run 2's Design conformance marks AC68 ("while the dashboard
loads, Skeletons stand for ...") pass with no qualification, and the Residual section lists X1-X4, U6 and U7 but not
this case.
Rule: An AC verdict names every measured case in which the product does not meet the AC, from the design, its sweeps
and the earlier runs' diagnoses, and each one goes into the Residual section as an open deviation for the PR body.

### 2026-12-08: Conformance AC table copied from the design's AC table, leaving out ACs the diff itself cites (#409, judge_code round 1, architecture)
The #409 Design conformance table marks AC4, AC6, AC7, AC17, AC18, AC103 and the ACs owned by #424/#425. It has no row
for AC2 ("no Проверки tab in the M0 lesson"), which the diff implements and names in page.tsx, lesson-panels.ts,
lesson-tabs.tsx, LT-4 and the e2e E8 title "(AC2, AC4)", nor for AC15 ("the Copy table equals the app strings"),
which the four new copy.ts strings and U-copy-2a..2d implement. The evidence existed in the run; the rows did not,
because the table was built from design section 6 instead of from the ACs the diff reaches.
Rule: Build the AC rows by grepping the diff (code, test titles, comments) for every `AC<n>` and adding each one
the diff cites or whose observable it changes; the design's AC table is a floor, not the list.

### 2026-12-08: "The rest of that sweep is out of scope" list left ten ACs unanswered (#409, judge_code round 2, architecture)
The round-2 report says the 115 ACs of design/pages/lesson/acceptance.md were swept and "the rest of that sweep is out
of scope", then lists the rest. Rows plus that list leave out AC28, AC30, AC72, AC75, AC99, AC100, AC101, AC102, AC104
and AC112, so they are neither rows nor reasons. All ten are plausibly out of scope (check rows #424, idle warning, quiz
#36, code blocks, editor #40, passed-check-closed #36, #335 navigation), but the report claims a full sweep it did not
write down, and ADR-0006 item 5 needs every AC answered.
Rule: After writing the rows and the out-of-scope list, mechanically diff their AC numbers against
`rg -o '^- AC\d+' acceptance.md` and add every missing number with its reason before claiming the sweep is complete.

### 2026-12-15: Conformance table again limited to the design's list: 8 of 115 ACs answered (#445, judge_code round 1, architecture)
The #445 section answers AC1, AC9, AC22, AC25, AC26, AC27, AC28 and AC30, the list of design section 8, and says nothing
about the other 107. Among them are ACs the diff cites or implements: AC21 (check-bar-slot.tsx comment, the read it
describes moved to the page), AC113 (no row after an unreadable load, the Alert still open in #425), AC114 (rows unchanged
after a refused or failed start) and AC115, whose text names "Once the check rows ... are drawn (#424, #425)". The brief
asked for "each AC of design section 8"; the two #409 entries above already say that list is a floor.
Rule: The section answers every id of acceptance.md (a row, or one reason for a group of ids) and pastes the empty id diff,
also when the brief names a shorter list; a brief never narrows ADR-0006 item 5.

### 2026-12-15: A `docker ps` listed the owner's containers the brief said not to list (#35, tester)
The brief said never to touch compose project `academy`, "not even to list them". While diagnosing a failed image build
the tester ran `docker ps --format` with names and the compose project label, which printed the three running
`academy-*` containers. Nothing was inspected or changed, and the tester disclosed it, but the listing was the forbidden act.
Rule: When diagnosing Docker on this machine, scope every listing to the run's own project
(`docker ps --filter label=com.docker.compose.project=academy-<run>`) or to a throwaway container you started; an unscoped
`docker ps`, `docker images` or `docker volume ls` is a listing of the owner's stack.

### 2026-12-15: Deferred the design shots to a CI stage that does not exist (#35, judge_code round 1, operations)
The #35 catalog test report said the e2e and shot evidence would be "the PR's CI e2e job (chromium project +
design-shots stage)". ci.yml has no design-shots stage: design-shots.spec.ts skips unless E2E_FIXTURE_COURSE_ROOT=1
and E2E_DESIGN_SHOTS_DIR are set, and only isolated-stack.sh --design-shots sets the second. CI only loads the file,
so the AC12 shots at 375/1280 light/dark and the "Не начат" catalog shot would never appear, and the PR body would
promise evidence nobody can read.
Rule: Before deferring any evidence to CI, grep .github/workflows for the spec file and the switch it needs, and name
the exact CI step that produces it; if none does, say the evidence is missing and how to get it (a local run once
Docker builds), not "CI".

### 2026-12-24: Test report handed to the judges with no Design conformance section (#782, judge_code round 1, architecture)
#782 rebuilds the quiz step (design/pages/lesson-quiz, `Status: ready`) and changes lesson-practice. The report the judges got
lists suites, red runs and fixed defects, but has no "Design conformance" section: no row for AC1 to AC12 of lesson-quiz or
for the lesson-practice ACs, no prototype and app shots at 375 and 1280 with a path, no token diff, destructive contrast or
raw colour grep. "step-shots green 10 of 10" names no directory and no comparison with the prototype. Design 7.6 held a
planned AC table, which is intent, not evidence. Defects P3 and P4 (link style, bar height) were design deviations, so a
comparison was partly done, and its result was not written down.
Rule: Condensing the report over several rounds never drops the Design conformance section: the last version handed to the
judges carries every AC id of each touched page with its evidence, the shots path, and the output of the three checks.

### 2026-12-23: A zsh variable before `:apps/...` truncated a product file through `>|` (#373, R1 step 4)
The tester stored the base sha in `B` and ran `git show $B:apps/web/components/top-bar.tsx >| ...`. zsh read `$B:a` as
the `:a` (absolute path) modifier, `git show` failed, and the redirect had already emptied top-bar.tsx. The backup
from step 3 saved it. Rule: in zsh write `${B}:path` or the sha in full before a colon, and never redirect onto a
tracked file from a command that can fail: write to a scratch file, check its exit and size, then `cp` it over.

## 2026-12-23 #467: an empty stack slot is not a free one
The tester found t32 busy, saw t31 with no objects, and started `isolated-stack.sh t31 --e2e` 18 s after
another session had started its own t31 run that had not built anything yet. Both preflights passed, and the
second run's compose up recreated the first run's web, workspace and egress containers from another tree.
The preflight checks objects only; it is not a lock.
Rule: Before starting an isolated stack, check both that no `academy-<run>` objects exist and that `ps` shows no
`isolated-stack.sh <run>` process from any worktree; recheck two minutes after start that the only such
processes are yours. On a collision, kill only your own run (no teardown) and tell the other session to rerun.
Update #653: `isolated-stack.sh` now takes a per-slot claim (`/tmp/academy-isolated-stack-<uid>-<run>.lock`) and a
second run of the same slot stops with `STOP <run> is claimed by ...`. Runs from worktrees without #653 take no claim and
are not seen, so the `ps` check above stays until every worktree running stacks is on a main that has #653.

## 2026-12-23: dark app shots caught buttons mid colour transition (#563, judge_code round 3)
What happened: the shot helper switched the theme to dark and took the screenshot at once. Buttons have a 150 ms
background-colour transition (components/ui/button.tsx), so the dark shots showed light fills with dark-scheme text.
The judge accepted it as an evidence gap, not a product defect, but the dark shots did not show the real button fills.
Rule: after switching the colour scheme or theme for a shot, wait for transitions to settle (or emulate
prefers-reduced-motion / disable transitions for the shot) before taking it, and check one computed background
against the dark token before trusting the set.

### 2026-12-24: Three redesigned pages tested thoroughly, but no AC of their acceptance notes answered (#794, judge_code round 1, architecture)
#794 rebuilds the rail of the theory, quiz and practice steps, each with a ready `design/pages/<slug>/acceptance.md`. The
report compares pictures at 1440 and 375 and runs every mutation, but has no "Design conformance" section: no `AC<n>` is
named, the token block diff and the destructive button contrast are absent, and no 1280 pair is recorded. Most of the
evidence was in the run and was never mapped. The plan's T1 to T4 did not ask for the section either; tester.md step 7
applies whatever the plan lists.
Rule: Before writing the verdict, list the design pages the diff touches and answer every `AC<n>` of each (test name,
picture, or the reason and owning issue), with the other items of ADR-0006 item 5; a picture gallery does not replace it.
