# Architect Mistakes

Methodology lessons for designing. Seeded with design-discipline lessons; append new
project-specific ones as they are found.

### 2026-12-23: Mutant rows that a second guard in the same design also catches, and a conformance block that skipped the practice page (#723, judge_design round 1, architecture)
plans/723-design.md 2.3.7 checks "panel shown" twice: at the failure (container absent or `visibility: hidden`) and again
at the timer (the node seen at `announce` still attached, not hidden). SW-3 (a) mounts the container after a failure seen
with no container, so under M20 (no check at the failure) the timer's identity check still drops the write and the row
stays green; SW-3 (b) keeps the container hidden from before the failure to the end, so removing either visibility check
alone stays green. Likewise `latestAttemptRecordIdOf` filters `status !== "running"` and `finishedAt !== null`, and the
row "only a running attempt" (finishedAt null) stays green under M6. Section 9.7 listed design/pages/lesson only, while
the design edits practice/page.tsx, the route of design/pages/lesson-practice (Status: ready). Section 10 also said AH-1
and AH-2 turn green at C2, though both assert "Верно 0 из 1.", which 2.3.9 adds in C3.
Rule: For every mutant row, list every other guard in the design that stops the same effect and build the arrange so
that only the mutated guard stands between the input and the effect (state differs at the failure and at the write);
map each changed app file to its design page before writing the conformance block.

### 2026-12-23: Settle dropped the attach wait its cited precedent has, and a red proof's expected failure point skipped an earlier assert (#673, judge_design round 1, architecture)
plans/673-design.md section 1 runs `waitUntilRunnable` then `settle()` and drops the old `waitForShell`. The run button
and the running text already show in `connecting` (lib/terminal/state.ts:76-91, status-view.ts:95-113), and a new
shell's `attached` frame sends `readAgentKeyStatus` (lib/terminal/machine.ts:1073); a slow attach or a reconnect's
`openTerminal` (two strings, passes the argument check) can then be the first armed action. Section 9 R3 removes only
`arm()` but expects the red at the status line; the test asserts `handled()` is 1 first, so R3 fails there after 15 s.
T1's `pnpm --filter @academy/web typecheck` skips turbo's `^build`, and the worktree has no packages/db/dist or
packages/lesson-schema/dist, so it cannot exit 0 as written.
Rule: A settle borrowed from a precedent copies every wait of it, and each red proof's expected failure is walked
through every assertion that runs before the one it names.

### 2026-12-23: An absence regex applied to `stack` and `util.inspect()`, which carry the worktree path (#708, judge_design round 1, architecture)
plans/708-design.md 6 case 3 asserts that the RequestFailedError's `stack` and `util.inspect()` hold no `/cookie/i`. A V8
stack holds the absolute path of every frame, and the tester's worktree is `.../test-708-e2e-cookie-leak-116908/`, so the
green run fails case 3 on the correct code. Case 1 also left open whether its "line 1" is computed with `firstLineOf`,
which decides whether red run A reads 3 or 4 failed.
Rule: An absence assertion on a stack, an inspect dump or any text that embeds file paths checks only the secret value
and the leaked structure (the call-log marker), never a common word; and a precondition case never calls the code a red
run mutates.

### 2026-12-23: A commit's comment states the effect of a later commit, and an ADR amendment rewrites the text it amends (#708, judge_design round 1, architecture)
The 708 commit plan put the check-run-page.ts:602 comment ("CI records none") in commit 2, while CI stops recording traces
only in commit 3. K6 rewrote ADR-0008 :160-170 in place and added a Proposed amendment after #32, although every amendment
of ADR-0008 says "the text above stays, and the text here wins once accepted" (:186, :214, :283) and the bullets run in
date order, #457 last.
Rule: Put each comment in the commit that makes it true, and amend an ADR only by a new dated bullet at the end that
leaves the amended text untouched.

### 2026-12-23: A one-letter literal as the absent secret, while the message holds "apiRequestContext" (#708, judge_design round 2, architecture)
plans/708-design.md rev2 6 case 3 says "A URL with `?token=q` keeps no `q` in the message". The message is
`<METHOD> <pathname> <failure>: <firstLineOf(error)>`, and line 1 of the test's real error is
`Error: apiRequestContext.get: connect ECONNREFUSED 127.0.0.1:1` (research F8), which contains "q" (Re-q-uest). Built
with that error, the correct code fails case 3, so the green `4 passed` cannot happen. It also breaks the design's own
"assertions take the value from beforeAll, never a literal". Fixed in round 1 for `/cookie/i`, the same class came back
one assertion lower.
Rule: Every absence assertion checks a random token that cannot occur in the rest of the text (randomUUID), never a
letter or a common word; walk each one against the full text the code under test produces.

### 2026-12-23: ADR-0006 block reasoned "no rendered file changed, so no other AC can differ" for a server-side fix of a 401 path (#649, judge_design round 1, architecture)
plans/649-design.md section 6 answered AC117 (a) and said every other AC of the lesson pages "cannot differ because no
rendered file changed". The fix changes what every lesson server action answers for a revoked cookie (alert instead of a
redirect to /sign-in), so every AC about an action answered 401 changes outcome for that cause: lesson AC54, AC116,
AC117 (a)-(c), AC118, AC119 and AC120 (401 runs), AC123, AC124, AC125. None of them was listed.
Rule: For a behaviour change without a rendered change, grep the acceptance notes for the changed path's trigger (here
"answered 401") and list every AC row it reaches, with how each is answered (run, sampled by which test, or residual).

### 2026-12-23: Dictated-comment list missed the slot comment a new globalThis symbol makes false (#649, judge_design round 1, architecture)
Design 1.1 listed the comments of lib/auth/index.ts that change and the ones that "stay true", but not index.ts:26
("globalThis declares no slot for these two symbols; the assertion adds exactly those two"), which the new
`academy.web.auth.session-read` slot makes false.
Rule: When a design adds a member to a counted set (slots, symbols, plugins), grep the touched files for the count word
("two", "both", "only", "one") and dictate every comment that states it.

### 2026-12-23: The fallback for a lost race on main was one clause that does not say what is reverted (#204, judge_design round 1, operations)
F5 says "fallback is reverting to the default sysctl step (one commit)". Restoring only the CI step leaves the README
("CI installs the same file ... its netlink guard fails the e2e job") and the rule header ("CI installs this file")
false; a `git revert` of the whole PR also deletes the README removal command that learners who installed the rule
need. Nothing said what a guard red with `veth*` lines on main means (not a flake) or who reopens the issue.
Rule: A fallback names the exact files and lines it changes, which documentation it keeps, its trigger, and that the
issue is reopened with the run id.

### 2026-12-23: The host sysctl note lists VPN interfaces losing IPv6 but not that IPv6 can then bypass the VPN (#204 second run, judge_design round 1, security)
The README note of plans/204-design.md 2.1 says VPN interfaces created while `net.ipv6.conf.default.disable_ipv6=1`
is on get no IPv6, and stops there. The machine's own network card keeps IPv6 (the note says so), so a full-tunnel VPN
that connects meanwhile cannot put its IPv6 address or `::/0` route on its interface, and depending on the client
either fails to connect or sends IPv6 traffic around the tunnel. A learner reads "no IPv6 on the VPN" as harmless.
Rule: When advice for a learner's host has a side effect on another tool, state the consequence a user would care
about (traffic leaving outside a VPN, a service failing to start), not only the mechanism.

### 2026-12-23: CI pass criterion floor of 332 link lines fails green main runs (#204 second run, judge_design round 1, operations)
Design 5.2 requires the netlink guard line to print `<N> floor-ok` with N >= 332, "half of the lowest of four green
main runs (663)". Those four runs were an old sample. Run with the design's own 5.2 commands on the eight latest green
CI runs (2026-12-22): 314 (main 988dcff, run 51149531133), 304, 303, 265 and 668-714. Half of the recent green runs,
main included, print floor-FAIL, so a correct restore can be judged red and the tester is told to stop and report.
Rule: A numeric pass bound over CI output is checked against the latest green runs of the target branch (at least
five, PR and push), not a sample copied from an earlier design, and has a margin below their minimum.

### Missed a deploy/packaging requirement

Designed a new module without accounting for how it gets packaged/imported/installed in the
target environment; the coder then hit a runtime "module not found".
Rule: Every design that adds a module, directory, or dependency must state how it reaches the
target environment (packaging, import path, install/symlink step). The design review checks this.

### 2026-11-16: Moved graders to another uid but kept the learner's HOME without listing what it feeds (#163, judge_design round 1, security)
Revision 2 runs graders as uid 2000-2003 so that uid 1000 cannot read `checks/`, and keeps `HOME=/workspace/home` (4.2)
for `verify_permissions.py`. HOME and the learner repo copies that module 04 makes hold per-user and per-repo config
of git, node, go and other tools. Some of those settings make the tool run a command of the learner's choosing, so a
grader that only calls git on its own copy can start learner-chosen code as the grader uid. Under uid 1000 that did not
matter; under the new uid the isolation depends on it. Neither R1, ADR-0002 item 12 nor the 19.2 audit names it, and
the contract does not state that `PATH` must hold no learner-writable directory, although the setup script resolves
`tar`, `mktemp`, `rm` and `chmod` through it.
Rule: When a design moves a process to a new trust identity, list every input it still inherits from the old one
(env, HOME, cwd, PATH, config files in copied trees) and, for each, state whether it can make a tool execute code,
then either remove the input or name it as a residual with an owner.

### Designed against assumptions instead of the researcher's facts

Produced a design based on how the system was assumed to work, not on what the researcher
actually found; the design contradicted the real runtime config.
Rule: Design against the researcher's findings. If a needed fact is missing, ask for it - don't
assume.

### Hand-derived a third-party tool's internal behavior from memory

Modeled a library's internal resource accounting from memory rather than its source/docs, and
the imprecise model sent a later fix at the wrong layer.
Rule: When you rely on a third-party tool's internal mechanics, flag the derivation as unverified
and prefer its DOCUMENTED external contract over guessing at internals. An imprecise internal
claim can send the next fix chasing the wrong layer even when the verdict was directionally right.

### 2026-10-27: .dockerignore secret patterns anchored to the context root only

Issue #1 design excluded `.env` and `.env.*` in a root-context `.dockerignore`. Docker anchors
these patterns at the context root, so `apps/web/.env*` (where Next.js loads env files from)
still entered `COPY . .`, and `next build` with `output: "standalone"` copies `apps/web/.env`
and `apps/web/.env.production` into `.next/standalone/apps/web/` (next/dist/build/index.js,
writeStandaloneDirectory) - i.e. into the shipped runner image. The tester check
(`ls -a /app`) only looked at the image root, so it could not fail on this leak.
Rule: Secret patterns in .dockerignore are always depth-agnostic (`**/.env`, `**/.env.*`),
and the image-leak check searches the whole image (`find / -name '.env*'`) after planting a
canary env file in the app directory, so it can actually go red.

### 2026-10-27: Claimed a test guard is "broken once" when the planned negative run cannot reach it

Issue #1 design: the Playwright smoke records same-origin responses >= 400 so it "catches missing
/_next/static", and the failure-mode table says every guard is broken once (tester checks 8, 12).
Check 12 only stops the web container. That turns the test red at `goto` before the >= 400
assertion runs, so it shows nothing about that assertion. A listener attached too late, or an
origin filter that never matches, would leave the static-asset guard always green while the table
reports it as verified.
Rule: For each assertion a test adds, the negative run must break exactly the thing that assertion
guards, with everything else still healthy. Example: the server is healthy but `.next/static` is
removed, and the run turns red on that assertion. Killing the whole service only proves the test
can reach the service.

### 2026-10-27: Negative-run cleanup restores a file with git when the file is part of the pending diff (#1)

Issue #1 design revision 2, tester check 18: `echo >> README.md`, run the dirty-tree script, then
`git checkout README.md`. The same design edits README.md (the "Web app" section), and the tester
runs before the commit phase, so the checkout silently throws away the coder's README work. Check
9b has the same shape: it edits `.dockerignore`, a new untracked file, then relies on `git status`
to prove it was restored; git cannot restore an untracked file and shows `?? .dockerignore` either
way, so the "restored" assertion cannot fail.
Rule: A check that mutates a file to force a red run must restore it from a backup copy taken just
before the mutation (or mutate a file outside the pending diff), and must prove the restore with
`cmp`/`diff` against that backup, never with `git checkout` / `git status` on files the change itself
adds or edits.

### 2026-10-27: Tester shell recipe assumes one persistent bash session (#1)

Issue #1 design revision 3, section 11. The recipe keeps `SCRATCH` and the `fp`/`fp_check` helpers
as shell variables/functions and chains "backup; mutate" with `;`. The tester runs through the Claude
Code Bash tool, which starts a fresh zsh per call: variables and functions are gone in the next call.
With `SCRATCH` empty, check 9b's `cp .dockerignore "$SCRATCH/dockerignore.bak"; awk ... > .dockerignore`
fails the backup and then truncates the untracked `.dockerignore` to 0 bytes (reproduced), the exact
data loss revision 3 set out to prevent; check 8 breaks course-list.tsx with no backup the same way.
Checks 7/10 start `pnpm dev` with `(set -m; ...)`, which zsh rejects ("can't change option: -m"),
so the dev server never starts.
Rule: Write tester shell steps for the shell that will actually run them (one fresh zsh per call):
persist helpers and paths in a file at a fixed path and source it each call, guard with
`: "${SCRATCH:?}"`, chain backup and mutation with `&&`, and run job-control snippets under an explicit
`bash -c`. Execute every non-trivial snippet once in that shell before handing it over.

### 2026-10-27: Delegated gate code to a checkout without bounding whose code may decide (#21)

Issue #21 design, section 2.2: the dispatcher runs the resolved checkout's OWN hook scripts, and the
resolver accepts any directory whose `git rev-parse --git-common-dir` equals main's `.git`. That check
is passed by a bare directory holding a `.git` file `gitdir: <main>/.git` (reproduced: it reports the
same common dir and is absent from `git worktree list`), and by any registered worktree checked out at
an old commit (`git worktree add <p> c66e1a0`), whose pre-v2 require-pipeline computes REL against the
worktree, so main's `.claude/pipeline_state.json` and `.claude/hooks/*` become plain writable paths once
that worktree has any active tier. A `cd` (or an inherited `PIPELINE_CHECKOUT`) then puts every gate of
the session under scripts the agent chose, defeating decision 4 and state protection with no PIPELINE
tier and no gated write. Separately, `.claude/settings.local.json` stayed outside `pipeline_core_files`,
so a Write to it (`disableAllHooks`, `env`) is always allowed by the `.claude/*` rule.
Rule: When gate code is chosen from data an agent can influence (cwd, env, checkout contents), state
the trust bound explicitly and enforce it in code the agent cannot swap: accept only registered
worktrees, let a checkout's scripts decide only about files inside that checkout, keep a floor check
in the dispatcher for every checkout's state/core/settings files, and list every file that can switch
hooks off as pipeline core.

### 2026-10-27: Real-state migration designed against the wrong branch's code (#21)

Issue #21 design 2.8: park live #1 in main, "later, on feat/1-web-bootstrap, `resume 1` restores it".
feat/1-web-bootstrap (4cda2ba) branches off 5c4d853, before v2. Hook scripts run from the checkout's
own working tree (decision 1), so on that branch `pipeline-advance.sh resume` does not exist, and its
old `.gitignore` leaves `.claude/pipeline_state.parked/` untracked, which trips the dirty-tree gates.
The same design also claimed "every row has a mutation in section 11" while D1, D4, D7, D9, D12, B1,
B4, B8, B12, A4, A5 had none, and made `init` refuse on a renamed branch although scope C says a
differing `branch_at_init` must not block init and parking would have lost nothing.
Rule: For every step that touches real state, name the branch/commit it runs on and check that the
code and ignore rules it needs exist there (`git merge-base`, `git show <branch>:<path>`). Every
"each test has a negative run" claim lists the mutation per row, and every deviation from a scope
item is stated as a deviation with its reason.

### 2026-10-27: Rollout, rollback and verification steps not tied to what is actually on disk (#21)

Issue #21 design (operations review). Section 12 creates the live-check worktree with
`git worktree add ... -b chore/998-live-wt` from HEAD but never says v2 must be committed first, while
"Step 11" runs "after the tester and judges", i.e. before the commit phase: the worktree would get the
pre-v2 tree and L2/L3 would certify the dispatcher's fallback, not v2. Rollback is only "re-disable
hooks"; reverting v2 leaves `.claude/pipeline_state.parked/` untracked under the old `.gitignore` (Stop
and PR dirty-tree gates block), strands parked #1 with no `resume`, and leaves a never-deleted
`.lock` that the old O_EXCL vote path waits 5 s on. The F1 mutation cannot go red: the tester's `mut`
helper itself excludes worktrees/settings.local.json/state from the copy, so run.sh's filter has
nothing to filter. `dispatch.sh` reads `root<TAB>source<TAB>gitdir` with default IFS, which splits
the test repo's deliberate "work dir" path. "Never fail open" is false when python3 is missing: every
gate exits 0 and nothing is logged.
Rule: Every operational step names the commit it runs against and its precondition (committed,
rebased, ignored); every design ships a rollback section (kill switch, revert, leftover runtime
files); every mutation is checked against the harness that will run it (does the copy still contain
the condition the guard detects?); pseudo-code that parses paths is checked against the test suite's
own paths; a "never fail open" claim is walked through "interpreter missing".

### 2026-10-27: Mutation table rows whose mutation misses the test, or whose test cannot pass (#21, round 2)

Issue #21 design rev 2, table 2.13. A9 "concurrent advance and vote lose nothing" is paired with the
mutation "set_artifact bypasses transaction()", but neither `advance` nor `vote` calls set_artifact
(2.4), so the mutated run stays green. C1 "init parks a state copied from another checkout" with the
mutation "treat any gitdir_at_init as matching" falls through to the next init row, `branch-switched`,
which also parks: green unless the test asserts `parked_reason == foreign`, which the row does not say.
S8 (PATH holds only `cat`) cannot pass on the design itself: 2.11 sources common.sh via
`$(dirname "$0")` and common.sh computes CODE_ROOT with `realpath`; both are external binaries
(/usr/bin/dirname, /bin/realpath), so sourcing fails before the python3 probe and the gate exits 1,
i.e. fails open. S5 is scheduled in coder step 3 but its setup "PIPELINE active" needs the tier added
in step 7. F1's copy check exits 1 without saying it prints the `FAIL <name>` line step 11.1/6 greps.
Rule: For every mutation row, trace the mutated code path through the exact test setup and name the
assertion that distinguishes it (reason field, count, message text), checking that no later branch
(next table row, fallback) produces the same observable; walk "tool missing from PATH" for every
external command a hook runs before its own probe; check each test's setup only uses features added
in or before the step that adds the test.

### 2026-10-27: Treated "registered worktree" as trusted and let tier switches bypass the tier rules (#21)

Issue #21 design revision 2. The resolver and the write gate trust any root listed by
`git worktree list` ("the only source an agent cannot fake"), but registering one is a single
unguarded shell command: `git worktree add <main>/.claude/hooks/lib/json <orphan-branch>` (no write
verb, no blocked string). `checkout_of` then picks that nested root as the owner (longest prefix), so
REL is no longer `.claude/hooks/...` and the core rule does not apply to tool writes there; worse,
hook Python runs with `lib/` as `sys.path[0]`, so the nested `json/__init__.py` shadows the stdlib
module and runs inside main's gates (reproduced). Separately, `pause` + `init PIPELINE <n>` (or
`pause` of a LEARN state + `init TASK`) turns the "core only in PIPELINE" and "learner writes the
code" rules into two unauthenticated commands, where v1's init at least refused while a state was
active. And the absolute always-blocked zones omit `~/.claude/settings*.json`, the user-level
equivalent of the `settings.local.json` kill switch that D-5 made core.
Rule: Any trust anchor an agent can create with one command (worktree registry, branch, state via a
documented CLI) is not a trust anchor: evaluate main's core/state/git paths as absolute zones before
any ownership mapping, accept only worktrees outside main's tree or under `.claude/worktrees/`, and
for every tier rule ask "which command switches the tier, and who may run it?".

### 2026-10-27: TAB-separated read with IFS=$'\t' collapses empty fields; precondition grep on the wrong field (#21)

Issue #21 design revision 2, 2.1/2.2: the context line `state_root, source, gitdir, branch, main_root,
tool_name, state_status` is read with `IFS=$'\t' read -r`. TAB is IFS whitespace in bash, so consecutive
TABs collapse (reproduced: `a\tb\tc\t\te\t\tg` gives 5 fields, the last two empty). `tool_name` is empty on
every Stop/SubagentStop event and for pipeline-advance's empty-stdin call; `branch` is empty on a detached
HEAD. The fields shift and STATE_STATUS reads empty, i.e. "no state": phase-complete allows Stop (fails
open) and the LEARN shell rule is lifted. The fix for "paths with spaces" introduced it. Section 12 R1
checks `git log -1 --format=%s | grep -q '#21'`, but the convention (and a58679d itself) puts `Refs #21`
in the body, and the v2 PR gate reads `%B`: as written R1 never prints R1_OK and the rollout halts silently.
Rule: Machine-readable lines between scripts use a non-whitespace separator (`\x1f`) or a placeholder for
empty fields, and the test suite includes a row with every optional field empty. Every precondition
command is run once against the real commit it will check before it is handed to Stepan.

### 2026-10-27: A new fail-closed check silently absorbed an older test row's mutation (#21, round 3)

Issue #21 design revision 3 added to common.sh step 5 "STATE_STATUS empty -> gate exits 2 `pipeline
resolver failed`" (for S9). B18 (`context line keeps empty fields`) still asserts only "phase-complete
blocks, rc 2" and claims its TAB mutation makes Stop "allowed". Under that mutation the fields collapse
(reproduced on bash 3.2.57: `[r][s][g][m][own:PROJECT:coder][][]`), STATE_STATUS is empty, and the new
check blocks with rc 2: the row stays green, so it cannot fail. B18 is also scheduled in coder step 2,
while `gitdir_at_init` arrives in step 6: with the legacy branch rule a state on a detached HEAD is
foreign, so Stop is allowed and B18 is red on the correct code in step 2.
Rule: After adding any fail-closed branch, re-trace every existing mutation row whose broken path now
reaches that branch, and assert the message, not just the exit code, whenever two code paths share
an exit code. A row whose setup depends on a field (here `gitdir_at_init`) goes in the step that adds the field.

### 2026-10-27: B18 cannot fail, confirmed by operations; human-run steps without commands (#21, round 3)

Operations judge, independently of the entry above: simulated common.sh step 5 plus phase-complete for the
B18 setup with both separators. `\x1f` blocks with phase-complete's own reason; the TAB mutation blocks
with `pipeline resolver failed`; both rc 2, so the row as written stays green. The real hazard of the
mutation is spurious blocking (every Stop and every detached-HEAD call fails closed), not "Stop allowed".
Separately, 2.9a tells Stepan to write and later trim the grant file "by hand in an editor" but gives no
exact command to create it, validate it, or remove an issue, while every other Stepan step in section 12
has one.
Rule: A mutation row asserts the distinguishing message, and its stated failure mechanism is reproduced
before it is written down. Every step a human performs gets copy-paste commands plus a check command.

## 2026-10-27: Wrote a path-prefix list that the shell guard reused as a substring rule (#21)
Design 2.7/2.12 listed pipeline core as `.claude/hooks/` with a trailing slash, and D11 tested only
`.claude/hooks/x.sh`. The shell guard matched that string verbatim, so `rm -rf .claude/hooks`,
`mv .claude/hooks x` and `rm -rf .claude` passed outside PIPELINE; removing the hooks directory makes
every hook exit 127 (non-blocking), so all gates fail open. Design 2.3 (logs carry only relative
paths) also contradicted 2.6 step 4 (REL is absolute when no checkout owns the path).
Rule: A protected directory is specified for both matchers: as a path prefix for tools and as a
directory token (with and without a trailing slash, plus its ancestors) for shell commands, with a
test row for each spelling. Cross-check every "only"/"never" claim against the steps that produce it.

### 2026-10-27: Residual-risk list written from the old regex; moved gate code got an exit-code collision (#23)

Issue #23 design 2.9 has ADR-0005 item 7 say `.claude//hooks` passes the shell guard. Under the new
2.4 rule, `.claude/` followed by `/` matches `/(?![\w.-])`, so that spelling is now blocked. Spellings
that still pass are not listed: `.claude/./hooks`, `.claude/h{ooks,}`, `.claude/h""ooks`. The 2.4
header also claims braces are covered, but a brace after the first character of the component is not
(alt 3 knows only `*?[`). Separately, 2.7 moves the gate code into `lib/*.py` but keeps the contract
"exit 2 = block, stdout `<reason>\x1f<message>`". CPython itself exits 2 when it cannot open the
script (a missing or unreadable `lib/write_gate.py` or `lib/shell_guard.py`). The wrapper then
denies with an empty message and an empty log reason, not as `gate-crash`. The wrapper still blocks,
so this does not fail open. But this failure mode is new with the refactor and appears in neither
section 7 nor section 3.
Rule: Derive every "still passes" or "now blocked" spelling in a residual-risk list by running it
against the NEW pattern, never the old one. When code moves out of a wrapper into a file the
interpreter opens, check the interpreter's own exit codes against the wrapper's contract. Add a row
that makes the new file unreadable and asserts the crash message.

### 2026-10-27: Live-edit rollout claimed "one gate per step" while steps edit code both gates share (#23)

Issue #23 design, F1 and section 10: the hooks are edited live in the main checkout, and the stated
mitigation is "at most one gate changes per step, repair a broken gate through the other one". Steps
2 and 5 edit `lib/checkout.py` (`LOG_FIELDS`, `_context`) and step 2 edits `lib/common.sh`; step 9
re-annotates `cfg.py`, `checkout.py`, `state.py`, `hookio.py` and adds a raising validation to
`cfg.load()`. `common.sh` runs `checkout.py context` for every hook, and both gates import `cfg` and
`checkout`. One NameError, one 3.10-only annotation evaluated on a 3.9 Mac, or a `ConfigError` on the
real pipeline.json makes `require-pipeline.sh` and `bash-code-guard.sh` fail closed together. No Write
or Bash can then repair the file, and only the kill switch plus a new session gets out. The section 10
procedure ("make the change, then run run.sh") puts every change live before any test has run.
Rule: In a live-edit rollout, list for each step every file that more than one gate executes
(common.sh, resolver, config loader, shared lib). For those steps, apply the change to a scratch
export and run the suite there first. Only then copy the change into the live tree, as one write per file.

### 2026-10-27: Assumed a broken shared hook file always fails closed (#23)

Issue #23 design, F1: the recovery story assumes a broken gate blocks, so the other gate or the kill
switch can repair it. Checked on a scratch export: a syntax error in `lib/checkout.py` or `lib/cfg.py`
makes both gates exit 2 for every command, `ls` included (lockout). But a syntax error in
`lib/common.sh` (edited live in step 2) leaves `run_hook` undefined, and both gates exit 127. Claude
Code treats 127 as a non-blocking error, so every guard is silently off for the rest of the session.
The same design also told the coder to build the local mypy venv with `python3 -m venv`. On this Mac
that is 3.9.6, which cannot install the only mypy line that still targets 3.9 (1.19.x/1.20.x need >= 3.10).
Rule: For each live-edited shared file, establish what the hooks do when that file is broken (exit 2,
exit 127, or a traceback) by breaking a scratch copy. Do not assume "fail closed". Name the interpreter
that each tool command actually runs on the target machine.

### 2026-10-28: Generic "gates exit 2" fallback breaks the Stop hook's no-loop rule (#23)
Design rev 2 section 2.10 gave every HOOK_KIND=gate script the same fallback when lib/common.sh
does not load: print BLOCKED and exit 2. phase-complete.sh is a gate on the Stop event, where its
own contract (header line 4, run.sh row "stop not blocked twice (stop_hook_active)") is to block at
most once per turn. An unconditional exit 2 blocks every Stop, so in exactly the lockout where the
orchestrator must stop and hand over to Stepan, the session is re-prompted again and again until a
human interrupts it. T15 did not cover phase-complete.sh, so no row would notice.
Rule: When one fallback is applied to all scripts of a kind, walk each script's event (PreToolUse,
Stop, SubagentStop, PostToolUse) and check that the fallback still honours that script's own
invariants; give each event its own test row.

### 2026-10-28: "Unreadable imported module = crash" ignores the bytecode cache (#23, round 2)
Design rev 2 T18/F16 says `chmod 000 lib/pl_gate.py` makes both gates crash with rc 1, because
the import fails. In fact `pl_gate` is imported, not run as a script. Earlier suite rows have
already written `lib/__pycache__/pl_gate.cpython-39.pyc` into the `$WORK` copy, and `python3 -I`
does not stop bytecode writes. CPython's SourceLoader only stats the source (stat works on a
mode-000 file), finds a pyc whose mtime and size match, and loads that without ever reading the
source. So the gates keep working and T18 is red on correct code. Under its own mutation the row
cannot distinguish anything either. The existing chmod rows (`run.sh:402`, `:424`) and T16/T17
only work because they make a script that CPython opens directly unreadable, and directly run
scripts are never cached.
Rule: When a test makes an *imported* Python module unreadable or broken, account for
`__pycache__`. Remove the cache directory first, or make it unreadable too, or change the
source's mtime/size. Then confirm the crash on a scratch run before the row goes into the table.

### 2026-10-28: Rows that contradict the design's own code path, and a typing order that cannot pass (#23, round 2, architecture)
Design rev 2: (1) T16/T17 assert "last log line `gate-no-verdict`", but 2.7 has the wrapper log
`gate-no-verdict` and then `return 70`, after which `run_hook` (`common.sh:111`) logs `gate-crash`.
The last line is always `gate-crash`, so both rows are red on correct code. (2) 2.5 has the marker
helper catch `UnicodeError` and log. T11(c) still claims that a strict `encode("utf-8")` crashes
`_context`. If the encode sits inside that try, the mutation is absorbed and the row stays green.
If it sits outside, the `UnicodeError` handler is dead code. The design does not say which.
(3) Step 10b types `hookio` before 10c types `checkout`, and requires "mypy on that module clean".
But `hookio.py:45` calls `checkout.code_root()`, and `--strict` reports `no-untyped-call` in
hookio itself until checkout is annotated. So 10b's gate is unreachable.
Rule: Trace every assertion through the full wrapper chain, including the trailing `run_hook`
mapping and its log line, before writing it down. A mutation must not land inside a handler the
same design adds. Order strict-typing steps by the import graph, callees first.

### 2026-10-28: Post-merge step relied on a GitHub feature the repo plan does not have (#23)
The #23 design (section 12, F20, line 260) told Stepan to make `pipeline-types` a required status
check on `main`, and the coder echoed it in the ci.yml comment ("the name the required-checks rule
uses"). `valmlord/academy` is a private repo on the free plan: both
`gh api repos/valmlord/academy/branches/main/protection` and `.../rulesets` return 403 "Upgrade to
GitHub Pro or make this repository public". No required-checks rule exists or can exist, so the
step is unexecutable and the comment describes a rule that is not there. The real merge guard is
Stepan checking `gh pr checks` before he merges.
Rule: Before a design relies on a platform feature (branch protection, rulesets, required checks,
environments), call its API on the real repo and quote the answer; a 403/404 means the design
needs another enforcement point.

### 2026-10-29: SHA-free git rule checked only after the squash; deviations executed before the owner saw them (#26)
Issue #26 design section 6 replaces "branch contains v2" (`merge-base --is-ancestor <v2 commit> HEAD`)
with "`git merge-base main HEAD` prints a commit". That is only equivalent after Stepan squashes main.
Between this PR's merge and the squash, pre-v2 `feat/1-web-bootstrap` (still at 4cda2ba, carrying
5ad27f4) shares history with main, passes the check, and may be checked out in the main checkout,
which runs its v1 hooks: the exact hazard #21 R5 existed to prevent. The `git tag pre-squash main`
step is timed "before force-pushing", but a local squash moves `main` earlier; a tag on the new root
makes `rebase --onto main pre-squash <branch>` replay the whole old history. Separately, the GitHub
runbook (G2) edits #1/#15/#21 in place, against the owner's explicit "recreate, never edit", before
Stepan has seen the deviation, and G7 emits irreversible `gh issue delete` commands from a snapshot
that omits comments and is not tied to the verified mapping.
Rule: Walk every replacement rule through each state window it will live in (before and after the
owner's planned history rewrite) and prefer a check that is correct in all of them (here
`git merge-base --is-ancestor main HEAD`). Time a "mark the old tip" step relative to the first
command that moves the ref, with a check. Any deviation from an explicit owner instruction that
acts on GitHub needs the owner's yes before it runs, and every irreversible delete is generated only
from verified mapping rows, after snapshotting everything it destroys (comments included).

### 2026-10-29: Runbook asserted exact live counts it never measured, and its recovery path contradicted its own stop rules (#26)
The #26 GitHub runbook required the bootstrap dry-run to show "0 label creates" and stopped on any
other count, but the live repo lacks `tier:pipeline` (in `.github/labels.yml`), so the real dry-run
prints `label + tier:pipeline` and the runbook halts at G4. Its F2 recovery ("rerun G4+G5") also
contradicts G4 (exactly 18 creates) and G0 (stop if an English title exists or milestones are not
Russian, and re-snapshotting overwrites the rollback source), so any partial failure after G1 leaves
the orchestrator improvising.
Rule: Every exact expected output in a runbook is taken from a real read-only run against the live
host, and every step states its resume condition (already done -> skip, how to verify), with the
rollback snapshot written once and never overwritten.

### 2026-10-29: Narrowed an upstream decision's list silently; rewrote one bullet of a section whose neighbours break under the same change (#26, architecture)
Issue #26 design 2.2 keeps only "скажи прямо" as a Russian quote and calls that "decision 3", but
research decision 3 lists three learner-typed hint words ("скажи прямо", "подсказка", "скелет"). All
six lessons say "уровни \"скелет\" и \"скажи прямо\"", and mentor.md:35 says the learner types
"подсказка", so translating them in docs/learning-process.md breaks the link between the docs and the
course. The coders receive both files, so they get two contradictory rules, and V1 then flags the
coder who follows the research. Separately, section 6 rewrites only the first Worktrees bullet. The
same bullet's "bring an older branch up with `git merge main`" and the next bullet ("a worktree on an
older branch runs `git merge main`") stay. After the squash, those commands fail with "refusing to
merge unrelated histories". The new `rebase --onto main pre-squash` recipe was not rehearsed on a
scratch clone either, although the only real branch (feat/1-web-bootstrap) carries 5ad27f4. That
commit is a cherry-pick twin of a58679d in old main. The recipe works only if rebase drops it by
patch-id, and that was never checked.
Rule: When a design restates an upstream enumeration, copy it whole or state each dropped item as a
deviation with its reason. When a history rewrite changes one git instruction, re-read every git
command in the same section against the new history. Rehearse each new recipe on a scratch clone
with the real branch before it goes into CLAUDE.md.

### 2026-10-29: Tag cleanup condition true from the moment of the squash; window-B merge claimed without a run (#26, round 2, architecture)
Issue #26 design rev 2, 6.2: "when `git branch --contains pre-squash` prints nothing, `git tag -d
pre-squash`". `--contains` lists descendants of the tag. After the squash, local `main` is the new root,
the squash-merged branches are ancestors of old main, and `feat/1-web-bootstrap` (4cda2ba on 5c4d853)
never contained main. So the command prints nothing right after the squash, before #1 is rebased, and
following the rule deletes the tag that `git rebase --onto main pre-squash feat/1-web-bootstrap` needs.
V7 never exercises the cleanup, so nothing would notice. Separately, 6.3 window B says bring-up step 2
`git merge main` "works" for pre-v2 `feat/1-web-bootstrap`, with no run behind it. That branch carries
5ad27f4 (v2 cherry-pick) on a pre-v2 base, while main has since rewritten the same hook files (#23, #25).
Both sides changed the same regions relative to 5c4d853, so a conflict in `.claude/hooks/` is expected,
the same reason the old section 7 said a plain rebase "would conflict".
Rule: For every "when X prints nothing, delete Y" rule, check what X prints in the state right after
the event that creates Y. Put every "this command works" cell of a window table into the rehearsal
script, or say that the window is not supported.

### 2026-10-29: Tag cleanup condition that is already true when the tag is still needed (#26, round 2, security)
Design revision 2, 6.2 "Cleanup": delete `pre-squash` "when `git branch --contains pre-squash` prints
nothing". `--contains` lists branches whose tip descends from the tag. After the squash, main is a new
root, and a branch cut before the squash (feat/1-web-bootstrap at 4cda2ba on 5c4d853) is older than the
tag tip, so it does not contain it either: the command prints nothing right after the squash, before the
one branch that needs the tag has been rebased. Following the rule deletes the anchor of
`rebase --onto main pre-squash <branch>`, and the obvious improvisation (`git rebase main`) replays the
whole pre-squash history onto the new root, the failure round 1 flagged. V5 blesses the command (it is in
6.4) and V7 never runs the cleanup, so nothing would catch it.
Rule: A "safe to delete the anchor" condition must test the property the anchor serves (here: no local
branch shares history with it, `git merge-base pre-squash <b>` fails for every `refs/heads` branch), and
the rehearsal must show the condition is false before the last dependent step and true after it.

### 2026-10-29: Prescribed commands that the harness refuses, and a file-set check that is red on day one (#26, round 2, operations)
Design revision 2, V7 starts with `rm -rf "$V"` inside `bash -uo pipefail -c '...'`, and G0 starts with
`rm -rf "$D"`. Claude Code's built-in removal check refuses `rm -rf` of a shell variable inside a `-c`
script without a human approval; run live by the operations judge, the V7 call was denied before
anything ran. With `V=$(mktemp -d "$S/v7.XXXXXX")` and no rm, the same script printed `V7 OK`. Separately,
V3 requires `git diff --name-only main` plus `git status` to list only scope files and `plans/26-*`, but
the worktree already carries `.claude/feedback/architect_mistakes.md` (design-review lessons), and
judge_code and compound append more, so V3 is red for a legitimate file.
Rule: Every command a design prescribes for an agent is run once in the same harness before the design
is handed over (the architect asks the orchestrator if it has no shell); scratch paths come from
`mktemp -d`, never `rm -rf $VAR`. A "changed files are only X" check enumerates every file the pipeline
itself writes on the branch (`.claude/feedback/*_mistakes.md`, `plans/`).

### 2026-10-29: A literal with an apostrophe inside a mandated single-quoted `bash -c`; `branch -D` gated on "PR merged" only (#26, round 3, security)
Design revision 3, 5.3 mandates every runbook step as `bash -uo pipefail -c '...'`, and G1b prescribes
`--description "Pipeline core changes, needs Stepan's grant"` (copied from `labels.yml:15`). The `'` in
`Stepan's` closes the outer single quote: bash gets a truncated script with an unterminated `"`, and
the rest of the step is parsed by the calling zsh, outside the `umask 077` / `: "${D:?}"` guards that
5.3 relies on. Separately, 6.2 lets Stepan `git branch -D` any stale branch after confirming "its PR is
merged" on GitHub; that does not prove the local tip has no unpushed commits, and `-D` also drops the
branch reflog.
Rule: Every literal placed inside a single-quoted `-c` script is scanned for `'` (or values are read from
their source file inside the script, never retyped). A force-delete gets a local, verifiable precondition
(tip equals the merged PR's `headRefOid`, or `git merge-base --is-ancestor <b> pre-squash`), not a
human "it was merged" check.

### 2026-10-29: A rehearsal edit added in review broke an assertion it was never re-run against (#26, round 3, operations)
Design revision 3 added `g checkout -q --detach origin/main` to V7 (so `update-ref refs/heads/main` never
moves a checked-out branch) and, in the same revision, the regression line
`[ -z "$(g branch --contains pre-squash)" ]`. `git branch --contains` also lists a detached HEAD, which
sits exactly on the tag, so it prints `* (HEAD detached at origin/main)` and V7 stops with
`V7 FAIL: B: regression premise` although no `refs/heads` branch contains the tag. The design said the
revision 3 additions "have not been run yet". With `g checkout -q main` right after the squash the rest
of V7 passed. Same revision: G8 runs `bash .claude/hooks/pipeline-advance.sh pr <url>` from the
worktree, which `lib/common.sh` refuses for a worktree copy (CLI kind), and `gh pr create --head
docs/26-english-docs` with no `git push` step, while the branch is not on the remote.
Rule: An unrun check is not a deliverable: when a revision touches a rehearsal script, the whole script is
re-run (via the orchestrator if the architect has no shell) before handover. Assertions about "no branch
contains X" use `git for-each-ref refs/heads --contains X`, never `git branch` output, which includes a
detached HEAD. Every pipeline command in a runbook uses the invocation CLAUDE.md prescribes for the
checkout it runs in, and a PR-creation step pushes and checks the remote head first.

### 2026-10-29: A by-name exclusion written "in any window" outlives the state it guards (#26, round 3, architecture)
Design revision 3, 6.1: bring-up step 2 skips `feat/1-web-bootstrap` by name, and the section text says it
"is never brought up with `git merge main`, in any window". The exclusion is only needed before the squash
(pre-v2 base, expected hook conflict). After its 6.2 rebase, #1 sits on the new root like any other branch.
Once anything else merges to main (likely while #1 is active), step 1 fails, step 2 skips #1 by name, and
step 3 sends it back to 6.2. There the pre-check `git log pre-squash..feat/1-web-bootstrap` lists the whole
new history ("tag is wrong: stop"), or fails outright because the cleanup rule has already deleted the tag.
#1 has no valid path, and the obvious improvisation is a rebase. The 6.3 window table stops at "after the
recipe", so it never looked at a fourth state: rebased, then main moves on. Step 3's wording ("cut before
the squash") is also wrong for that state.
Rule: Every special case keyed on a name or a window gets an end condition that the procedure itself
checks, and the window walk includes the state after the special handling, with main moving on.

### 2026-10-29: A write-once marker set after unchecked writes freezes a broken snapshot (#26, round 4, operations)
Design revision 4, 5.3 G0: the mandated preamble is `bash -uo pipefail -c` (no `-e`), G0 is composed from
prose that says "write each file with `>`" and "`touch "$D/complete"` as the last command", and later runs
skip G0 whenever `complete` exists. The stop conditions validate only `issues.json` and the milestones; they
never check that `pr-22/24/25.json`, `labels.json`, `head`, the backlog archive and `main-backlog.list` were
written. Run live: a failing `gh pr view ... > "$D/pr-24.json"` followed by `touch "$D/complete"` left a
0-byte file and the marker. Every rerun then skips G0, G3 dies on `json.load` of the empty file, the F14
rollback of PR #24 has no source, and no agent can repair it (no `rm` in any step). An empty
`main-backlog.list` would also make the "#1-#20 title equals main's backlog" stop condition pass vacuously.
The literals (G1b, G2, G3, G8a) all check exit codes; only the one irreversible step does not.
Rule: Before a write-once or commit marker, the design names a check for every artifact the marker vouches
for (exit status of each write, and a content check: parses, expected shape, expected count), and the step
that sets the marker is either a prescribed literal or names those checks explicitly.

### 2026-10-29: Identity rule stated as "where the file lives", mechanism trusts the prompt's claim (#27, round 1, security)
Design rev 1, 1.1 says a gated role may run only when "the directory its file lives in" equals the tier's team,
but 2.1.2 takes the team from the `ROLE_RE` capture of the prompt text. `Read .claude/agents/dev/curriculum-architect.md
first` in TASK architect yields `dev/curriculum-architect.md`: team equals the tier, window exists, spawn allowed, and the
leak the design claims to close stays open behind a wrong directory (case-insensitive `re.I` plus the macOS file system
widens it: `content/Curriculum-Architect.md` is an ungated basename). Likewise `role_from` returns the prompt match before
looking at `subagent_type`, so a dev prompt plus `subagent_type: curriculum-architect` (which selects the real agent
definition) is never team-checked, although the design says the leak is closed "both by prompt and by subagent_type".
Rule: When a gate enforces an identity, derive it from the ground truth (the scanned file location, every identity
source present in the input), never from a value the input merely claims; a claim that disagrees with the ground truth
or a missing file resolves to a non-matching sentinel, never to empty ("not a role").

### 2026-10-29: The enforced rule reads the prompt's claim, the documented rule names the file (#27, round 1, architecture)
Design revision 1, 2.1.2-2.1.3: the team check compares the tier's `team` with the directory captured from the
prompt text (`ROLE_RE` group 1), while 1.1 and the ADR-0005 item 10 text say "the directory its file lives in".
`Read .claude/agents/dev/curriculum-architect.md first` in TASK `architect` yields team `dev`, passes the check and the
window, and the leak the change exists to close stays open for a one-word slip; T1/T2 only test the correctly spelled
path, so the suite reports the leak closed. Same revision, 2.7/2.8: `tokens.css` is said to style the prototypes
unchanged, yet browsers drop the whole `@theme inline` block, so `--radius-sm`, `--font-sans` or `--color-*` defined
there are undefined in a prototype; the validator's "defined token" set and its color/non-color classification of
`:root` declarations were left unstated, so it can certify a prototype that renders wrong. The unit test list has no
text pair between 3:1 and 4.5:1, so the core 1.4.3 threshold could be 3.0 and every test would stay green.
Rule: When a rule is stated about a real object (a file's location, what a browser applies), the check derives it from
that object, not from a string that describes it, and a test exercises the description and the object disagreeing.
Every threshold a validator enforces gets a test case on each side of it.

### 2026-10-29: "Leave the file out of every commit" with no path through the clean-tree gates (#27, round 1, operations)
Design revision 1, 9.3 and 5 keep Stepan's uncommitted `.github/CODEOWNERS` out of every commit (explicit-path
commits) and 11.2 defers it to "when committing the pending edit", but never says what happens at `pr`:
`pipeline-advance.sh:249` refuses on any `git status --porcelain` output and the Stop gate at `done`
(`phase-complete.sh:90`) does the same, so the pipeline cannot leave `commit` while the edit sits in the tree. The
research listed this constraint explicitly; #23 got past it only by an ad hoc `git stash`. Same revision: the recovery
row "S1 blocked, S3 succeeds" names `cfg.py` although F1 says a broken `cfg.py` closes the Write gate too, and P3
prescribes `shellcheck` and mypy runs with no tool present on this Mac (no local shellcheck, no offline mypy).
Rule: For every working-tree file a design keeps out of commits, it names the exact step that gets it past each
clean-tree gate (`pr`, Stop at `done`) and back afterwards; every prescribed local command names a runnable tool
invocation that was actually run on this machine.

### 2026-10-29: A tool's output format collided with the vote parser the judges feed it to (#27)
Design 2.8 fixed the validator's lines as `PASS|FAIL <theme> ...`, and 2.5 told the design judges to paste them and
gave a FAIL template whose items follow the verdict line. With the theme `:root`, `PASS :root --ring on
--background: ...` matches `hookio.VERDICT_RE` (`\s*[:\-]` after PASS), and `verdict_from` takes the last
verdict-shaped line, so a FAIL report with the validator output pasted below it is recorded as a PASS vote.
Rule: Any text a judge is told to quote in its report must be checked against VERDICT_RE; tool output lines never
start with a bare PASS or FAIL token.

### 2026-10-29: Security constraints described in words, tests that a naive version passes (#28, round 1, security)
Design rev 1, 4.5 describes `attempts_transcript_path_check` as "no `..` segment" without the SQL, and I11 tests only
`../etc/passwd` and `/abs/path`: `NOT LIKE '../%'` passes both and accepts `a/../../x`. 4.7 says "`SET lock_timeout`"
from a public `lockTimeoutMs` option, but `SET` takes no bind parameters, so the natural implementation interpolates
an unvalidated value with `sql.raw`. 4.6 justifies CASCADE as "one path removes everything" while the learner's
transcripts live outside Postgres and survive account deletion. A default `console.error` "with context" and new error
types came with no rule keeping the connection string (password) out of messages.
Rule: Every security-relevant constraint is written as the exact expression, with reject cases for each spelling the
rule targets (start, middle, end, bare) and a mutation that a naive version fails. Any value that reaches SQL where
parameters are impossible (SET, DDL) is either passed via `set_config($1)` or validated with a named error. A deletion
or retention claim lists every store holding the user's data, not only the DB. Every new log or error path states what
it must never contain and has a test with a canary secret.

### 2026-10-29: A coupling justified by an unverified tool diff; plain-Node path logic assumed for a bundled consumer; semantics left to four writers (#28, round 1, architecture)
Design rev 1 derives `CHECK_KINDS` from lesson-schema "so a new kind turns the drift step red". That only
holds if drizzle-kit 0.31 regenerates a named CHECK whose body changed. Nothing verified this, and T-drift's
only negative run adds a column, which exercises a different diff path. The design also called
`MIGRATIONS_FOLDER = new URL("../drizzle", import.meta.url)` reliable for "consumers from any cwd". The
first consumer is Next.js, which bundles workspace packages, and bundlers rewrite that expression. The
`migrationsFolder` escape hatch was labelled "only for a test fixture". `MigrationError` said "transaction
rolled back" for lock-timeout and connect failures as well. And the progress-model ADR defined attempt
aggregation, but not what an attempt covers or when a lesson becomes `completed`, although four separate
writers (#8, #10, #11, #13) must agree on both.
Rule: Every guard that justifies a design choice gets a negative run that changes exactly the thing the
guard claims to catch (here, a CHECK value). Path resolution is checked against how the first real
consumer loads the package (bundler or plain Node). Error messages name the failing stage. A data-model ADR
defines every status transition that more than one writer performs.

### 2026-10-29: A drift guard that exits 0 on drift; a lockfile check that cannot pass (#28, round 1, operations)
Design rev 1 said a drizzle-kit rename prompt "hangs" in non-TTY CI and that a step timeout turns it red.
Run live, drizzle-kit 0.31.11 does something else: it prints "Interactive prompts require a TTY terminal",
writes nothing and exits 0. The drift step (exit code plus `git status` empty) therefore passes on a renamed
column that has no migration. The design's only negative run (adding a column) never takes that code
path. T-install also required "only additions" in the lockfile diff. But the committed `pnpm-lock.yaml`
is not in pnpm's native format, so any dependency change rewrites the whole file (2612+/985-), and the
check could never pass on correct work.
Rule: A CI guard asserts the tool's positive success output (e.g. "No schema changes, nothing to
migrate"), not just exit 0 and a clean tree. Each class of input the guard claims to catch (add, rename,
constraint change) gets its own negative run. Before prescribing a diff-shape check on a generated file,
run the generator on the committed file once and look at the real diff.

### 2026-10-29: Tester commands written for a clean machine, not for the state the pipeline leaves behind (#28, round 2, operations)
Revision 2 prescribed exact tester commands, but four of them fail on correct work when run in the order
the design itself sets. T-install expects no "Ignored build scripts" line, but step 0's frozen install
(and this worktree's existing `node_modules`) recorded `esbuild@0.28.2` as ignored, and pnpm keeps
reprinting it, so the negative run cannot fire either. Git's default Myers diff shows 24 "deletions" that
are moved, unchanged entries (`histogram` shows 0). The first resolving install prints a drizzle-kit
deprecation `WARN`. T-sep's negative uses `DOCKER_HOST=unix:///nonexistent`, but testcontainers 12.2.1
falls back to `/var/run/docker.sock`. And vitest 5.0.5 replaces every globalSetup error with
`TypeError: code.charCodeAt is not a function`, so F9's message is never shown. The I11 mutations claimed
"exactly" the listed cases go red, but each mutation accepts more cases. Section 6 left the drift
script's green output open, while T-drift positive greps that output.
Rule: Every prescribed check states its starting state (fresh `node_modules`, which installs already
ran, the diff algorithm) and is traced against the state the earlier steps leave behind. A negative run
names a failure the tester can actually cause on a machine where Docker is running. An expected set of
test results says "exactly" only after every case has been evaluated.

### 2026-10-29: A schema mutation that cannot be applied alone, because a foreign key depends on the key it removes (#28, judge_code round 1, architecture)
Design section 7 I7 prescribed two mutations: "drop `course_id` from the `lesson_progress` PK" and "drop
the PK". Neither can be applied by itself. `attempts_lesson_progress_fk` references
`lesson_progress (user_id, course_id, lesson_id)`, and Postgres needs a unique key on exactly those
columns. So the regenerated `0000` fails with `42830`, I1-I4 go red with `MigrationError` stage `apply`, and
the whole schema test file is skipped in `beforeAll`. I7 went red for the wrong reason, and the coder had
to invent its own variants (confirmed live by the tester). The design's own section 5 shows that FK, so a
look at the key/FK chain would have caught it. The working mutations keep a unique key on the three columns:
PK `(user_id, lesson_id)` plus a unique on the three columns (isolates the other-course assertion), or a
separately named unique in place of the PK (red at the constraint-name assertion).
Rule: A prescribed mutation must be applicable alone, with every other test still able to run. Before
prescribing one that removes or narrows a key, constraint, column or table, list every dependent object
(FKs that reference the key, indexes, CHECKs, views, other tests' fixtures) and keep or replace what they
need. Then state which test goes red, at which assertion, and which tests stay green.

### 2026-10-29: A redaction rule with no test that fails when it is broken (#1, judge_design rev 2, security)
Design 4.2 item 3 says the startup log prints `message` only for `MigrationError`,
`InvalidConnectionStringError` and the two option errors, and only the name for any other value. U1-U3 and
mutations 8b (i)-(iii) never hand `migrateOnStartup` an unlisted error, so code that prints `message` for
every error passes them all; the rule that protects against a raw driver or import error carrying the URL
is unguarded. Check 7b's leak grep was the literal `academy:academy@`, which finds nothing whenever the root
`.env` uses another password, so it cannot fail in that state either.
Rule: For every "never log X" rule, add a test whose input carries a canary in exactly the place the rule
covers (here: the `message` of an unlisted error), assert the canary is absent from every log sink, and
prescribe the mutation that breaks the rule. A leak grep searches for the secret actually in use, read
from its source, never a hard-coded default.

### 2026-10-29: A "stays empty" guard that matches the verbatim copy it requires (#1, judge_design rev 2, architecture)
Design 2.1 (row ADR-0006 item 3) and tester Call 5-6 say `rg -n "design/" apps/ -g '!**/*.test.ts'` stays
empty, while 3.1 copies `design/system/tokens.css` byte for byte into `apps/web/app/globals.css`. Line 6 of
tokens.css is a comment naming `design/system/README.md`, so the grep matches globals.css on correct work and
the tester has to stop and report a design defect (the same class as the dropped filesystem-access guard).
`lib/copy.ts` comments citing `design/flows/ia.md` would match too.
Rule: Before declaring a grep "stays empty", run it against every file the design itself copies or
prescribes (verbatim blocks, comments it asks for), and narrow the pattern to what the ADR forbids (a
runtime import), not the bare substring.

### 2026-10-29: Took a design-system rule without its exceptions (#1, judge_design rev 2, architecture)
Design 2.1 and 3.1 adopt the `design/system/README.md` focus ring as one global rule (`:focus-visible`, 2px
`ring`, offset 2px outside) and add `main#main tabIndex={-1}` as the skip-link target, but the README's
"Focus ring" section says elements focused programmatically with `tabindex="-1"` (`main`, headings) draw
the ring inset. After the skip link, `main` spans the viewport, so an outside outline is clipped at the
page edges.
Rule: When a design adopts a rule from the design system, quote the whole rule including its exceptions
and check each exception against the elements the design itself builds.

### 2026-10-29: One recovery hint appended to every startup failure (#1, judge_design rev 2, operations)
Design 4.2 item 3 ends every migration failure line with "is the database running? (docker compose up -d
--wait db)". Run live in a scratch image without the drizzle COPY (tester check 9e), web logged
"MigrationError stage apply: applying migrations from /app/packages/db/drizzle failed (unknown) ...; is the
database running?" while db was healthy: the hint sends the 3 AM reader to the wrong layer.
Rule: Attach a recovery hint only to the failure class it is true for (here: stage connect); for every
other branch of an error formatter, run one failure of that branch and read the line it prints.

### 2026-10-29: A mutation command written for the unformatted line (#1, judge_design rev 2, operations)
Tester check 8d replaces the single line starting `export const MIGRATIONS_FOLDER`, but the new
declaration is 113 characters and biome (lineWidth 100) wraps it to 5 lines, so the prescribed awk leaves
four dangling lines and the red run fails on a syntax error instead of "Can't resolve '../drizzle'".
Rule: Write mutation commands against the code as the formatter will leave it (run the formatter on the
prescribed snippet first) and make them replace the whole statement.

### 2026-10-29: Reused tester calls that wipe the owner's database volume (#1, judge_design rev 2, operations)
Revision 2 reuses 3fea0fe Calls 14-16, 17 and 20 verbatim, each with `docker compose down -v`. When they
were written compose had no stateful service; now `db` keeps the named volume `academy_db-data`, which
exists on Stepan's machine, and the tester runs in the main checkout, so the run deletes his local database.
Rule: When reusing a procedure, re-check every destructive command against the current stack; record at
setup what pre-existed (volumes, images, `.env`) and tear down only what the run created.

### 2026-10-29: Verified an env override on a path the README does not document (#1, judge_code, operations)
Design 0.7 and 3.x prescribe the `next.config.ts` comment "a variable already set in the shell wins over the
file", verified with `pnpm --filter @academy/web dev`. The README documents root `pnpm dev` = `turbo run dev`,
and turbo 2 strict env mode drops undeclared variables: the `dev` task has no `env`/`passThroughEnv`, so a
shell `DATABASE_URL` never reaches next and the root `.env` value is used instead. Run in a scratch clone:
shell URL at a live db on 55432, root `.env` at 5432 -> root `pnpm dev` fails ECONNREFUSED (the `.env` URL),
`pnpm --filter @academy/web dev` with the same shell applies the migrations. The same design already knew
strict env drops `E2E_BASE_URL` and added `passThroughEnv` for `test:e2e`, but not for `dev`.
Rule: Verify every env-precedence claim through the exact command the README documents, and for every turbo
task list the variables the process reads and declare each in `env`/`passThroughEnv`.

### 2026-10-30: Step order claimed "each leaves the repo green" without walking runtime gates (#29)
Issue #29 design section 14: the startup secret check (step 6, commit 3) lands eight commits before
compose and CI supply the secret (steps 31, 37), so the web container exits 1 and the e2e job and
image check I2 are red in between. The default-deny proxy (step 19) lands before `/sign-in` exists
(step 26), so `/` redirects to a 404 and the compose healthcheck never passes. `lib/courses.ts` is
deleted (step 30) while `e2e/home.spec.ts`, which tsconfig includes, still imports it. The same
design handed dashboard deviations to #30 although #30's body has no dashboard criterion and the
progress ACs belong to #35. It also changed two ADR-0007 obligations (deletion owner, the single DB
client) without amending ADR-0007, and marked modules server-only without saying how Vitest and the
seed import them.
Rule: For every step, walk the CI jobs that run on it (compose up + healthcheck, image checks, e2e,
typecheck over every included file), not only the unit check in brackets. Introduce a new runtime
requirement in the same step as whatever supplies it. Check each follow-up issue's body really covers
what is deferred to it. Amend an accepted ADR wherever the design changes one of its obligations.

### 2026-10-30: A host-side CLI that imports workspace packages built only to gitignored dist (#29, judge_design round 1, operations)
Design 4.5/6.4 runs `pnpm seed` (`tsx scripts/seed.ts` via `pnpm --filter`) right after `compose up` in CI
and on Stepan's machine. It imports `@academy/db` and, through it, `@academy/lesson-schema`; both export only
`./dist/index.js`, `dist/` is git-ignored, and a plain `pnpm --filter` script runs no `^build`. In CI no host
build has happened yet (ERR_MODULE_NOT_FOUND); on Stepan's machine `dist` predates the new tables.
Rule: For every new host-side command, trace each workspace import to its package `exports` and state what
builds it first (a turbo task with `dependsOn: ["^build"]`, or an explicit build), on a clean clone and on a
machine with a stale build.

### 2026-10-30: An isolation recipe that covered typed commands, not scripts, the shared image tag or the coder (#29, judge_design round 1, operations)
Design 13.5 isolated the tester with `-p academy-t29`, but `check-image-migrations.sh` runs bare
`docker compose` (it targets project `academy`), tester builds, including mutated ones, retag the shared
`academy-web:local`, and the coder's `pnpm dev`/`pnpm seed` steps read the root `.env` (Stepan's db),
so an unmerged migration could land in `academy_db-data`.
Rule: Isolate by environment, not by flags: export `COMPOSE_PROJECT_NAME`, use a separate image tag and a
DB port in a sourced helper, apply it to every role that runs anything, forbid writes to the root `.env`,
and assert the owner's volume is unchanged at teardown.

### 2026-10-30: A two-write seed whose rerun reports success on a half-written state (#29, judge_design round 1, operations)
The seed creates the user, then links the credential account, without a transaction; the rerun branch
"user exists -> update password" updates 0 rows when the account is missing and prints "updated".
Rule: For every idempotent operator command, list the states a crash between its writes can leave, and make
the rerun converge from each (or make the writes atomic), with a test that starts from the half-written state.

### 2026-10-30: Mutation rows checked against the design's model of the library, not the library's condition (#29, judge_design round 1, security)
I-dal's M14 precondition aged `updated_at`, but Better Auth refreshes on `expiresAt - expiresIn + updateAge <= now`
(`session.mjs:178`), so the mutation stays green. U-log put its canary on line 2 of a message the logger truncates to
line 1. I-host expected a response where `auth.handler` throws before the router. The secret rule "refuse short values
everywhere" ignored `BETTER_AUTH_SECRETS`, which overrides `options.secret` (`create-context.mjs:76`). The seed's
password re-key, the only recovery path, left existing sessions valid. The DAL guard scanned pages only, although
server actions are public POST endpoints.
Rule: For each mutation row, read the library's exact condition and the code path the test input takes (truncation,
throw vs response), and state why the input crosses it. For every "refuse X" invariant, grep the library for every
other source of X (env names, option aliases). A credential reset revokes sessions. An enforcement test covers every
entry point kind the rule names (pages, server actions, route handlers), with an explicit allowlist.

### 2026-10-30: A security property was tested only through a side effect that a fallback also produces (#29)

Round-2 security FAIL. Sign-out was tested by "cookie gone, `/` redirects to sign-in", which the cookie
deletion alone produces; Better Auth's `signOut` also swallows a DB delete failure itself
(`sign-out.mjs:49-53`), so a sign-out that never revokes the server row stayed green everywhere. The design's
failure-mode row assumed the library throws there without reading it. The same round found the DAL guard's
allowlist keyed by file, so any later export in an allowlisted actions module was exempt.
Rule: For every security property (revocation, authorization), assert the server-side state itself (the old
token is rejected), read the library's error handling before claiming where a failure lands, and allowlist
the narrowest unit the check can see (an export, not a file).

### 2026-10-30: Isolation recipe checked compose only; node entry points and turbo strict mode load the root .env (#30)

Issue #30 design 13.6 / V8: with a root `.env` now present, the architect rehearsed that `docker compose
--env-file /dev/null` ignores it and claimed "exported values win" everywhere else. But `next.config.ts`,
`scripts/seed.ts` and `playwright.config.ts` each call `process.loadEnvFile(<repo>/.env)`, and turbo 2's strict
env mode drops shell variables a task does not list: `build` lists none, so `[B]` (`env -u BETTER_AUTH_SECRET
-u DATABASE_URL pnpm build`) loads Stepan's real secret and DATABASE_URL into every coder build; `test:e2e`
passes only `E2E_BASE_URL`/`SEED_*`, so Playwright loads them too. The image scripts call bare `docker compose`
(reads `.env`; `COMPOSE_ENV_FILES=/dev/null` stops it, verified) and the teardown runs `cksum .env`. Separately,
yaml 2.9.1 `parse()` prints warnings with the quoted source line via `process.emitWarning` (reproduced), which
the typed-error rule for thrown errors did not cover, and the M-leak-rsc mutation added an undeclared prop, so
`next build`'s type check would fail before the leak test could run.
Rule: For "never read file X", grep every entry point for loaders of X (`loadEnvFile`, dotenv, compose) and
trace each command of the recipe through the task runner's env filtering, then state per process why X is
not read. For "no content in logs", cover every output channel of each parser (warnings, emitWarning,
console), not only thrown errors. Every mutation that runs through a build must type-check.

### 2026-10-30: Cross-commit string supply, mutations that miss the shipped code, drift listed by example (#30, judge_design round 1, architecture)
Design rev 1: commit 5's copy button needs lesson strings added in commit 7; E-cat-2 (commit 6) clicks dashboard
rows that arrive in commit 8. E-les-2 fulfils `get-session` after the tab change, the order in which today's
`notifications.tsx` (reads `window.location` on resolve) already passes, so step 36 is unguarded. E-les-3's
"`data-region` on `main`" leaves F6 landing on the same breadcrumb (`region-cycle.tsx` focuses the first
focusable). U-read's M-msg "use `issue.message`" cannot leak the canary: zod 4 messages never echo the input
(run live). 8.4 named a few shadcn differences; the radix-nova registry shows `outline-none`/`ring-[3px]` on
Item, TabsTrigger and TabsContent overriding the design focus ring, the dark `border-input` active tab,
`BreadcrumbPage role="link" aria-disabled`, Badge `rounded-4xl h-5`. `listLearnerFiles` throws
`CourseExportError` while the ADR says the server uses the same listing.
Rule: For every step, list the constants, components and routes it imports or asserts and the step that
supplies each, across commits. Before naming a mutation, read the code the test runs against today and the
library's real output (run it), and state why the assertion goes red under it and was red before the change.
Write the vendored-component table from the registry source in the design, every class, every state.

### 2026-10-30: A tester command the design's own wrapper refuses; a log check that cannot see one-off containers (#30, judge_design round 1, operations)
T-err prescribed `t30 run -d --rm --no-deps -p 127.0.0.1:3231:3000 ...`, but the `t30` wrapper refuses every
`-p` argument (rc 97, rehearsed), the log assertion used `docker compose logs`, which never shows `run`
one-off containers, and nothing stopped the detached container, so `t30 down -v` left it running ("Resource is
still in use") and `docker image rm academy-web:t30` would fail. The same recipe claimed compose never reads
the root `.env` while the image scripts call bare `docker compose` (fixed by `COMPOSE_ENV_FILES=/dev/null`).
Also: `COURSE_ROOT` was not added to `.env.example`, `@academy/web#test` inputs ignored the `course/` files a
unit test reads, and E-leak left fragment trimming, the body-capture race and its runtime unspecified
(6,794 fragments; two already occur in today's server bundle).
Rule: Run every prescribed tester command through the wrapper it must use, once, against a scratch compose
file. Give each detached container a name, a log command and a stop step before teardown. Every new env var
goes into `.env.example`. Every turbo task that reads files outside its package declares them in `inputs`.

### 2026-10-30: A mutation that triggers the forbidden read; a library's "never logs" tested on one call of two (#30, judge_design round 2, security)
Revision 2 isolated the root `.env` behind `ACADEMY_SKIP_ROOT_ENV` and turbo `globalPassThroughEnv`, then named
M-env-turbo "remove the passthrough entry and run [B]": that build loads Stepan's real `.env` (secret and
DATABASE_URL unset by `env -u`), or, on a turbo cache hit, replays the skip line and stays green. The flag's
arrival was also proven only after the fact, by a skip line in a process that could already have read the file.
Separately, V15 "`parseDocument` never logs" spied on parsing only; yaml 2.9.1 `toJS()` logs a collection key
through `process.emitWarning` at the default `logLevel` (`addPairToJSMap.js:57`), so the chosen `"error"` was
right by accident and no test pinned it.
Rule: A mutation of a guard must never perform the act the guard forbids on the real asset: check it statically
or against a canary copy, and prove a protective setting before the first run that depends on it. When claiming
"library X never logs", spy on every call the code makes (parse and convert), and pin each protective option
with its own mutation.

### 2026-10-30: A mutation that defeats the isolation it guards; a closed error set missing a case its ADR promises (#30, judge_design round 2, architecture)
Design rev 2: M-env-turbo removes `ACADEMY_SKIP_ROOT_ENV` from turbo's `globalPassThroughEnv` and expects the
skip line to vanish from `pnpm build`; under that mutation `loadRootEnv` sees the flag unset and loads Stepan's
real root `.env` into the coder's build, the read Q11 forbids. M-env-flag and M-env-site do the same if anything
beyond the unit file runs while they are applied (`pnpm typecheck` loads `next.config.ts`). Separately, Q8 and
ADR-0009 item 7 promise "unreadable" files give the designed error states, but the "closed" reason set of
`CourseFileError` has no reason for `EACCES`/`EIO`, so the coder must either misreport it as `missing` or let a
raw error become a 500. And step 6 (`node-fs.ts`) used `LEARNER_FILES` from `files.ts`, created at step 9.
Rule: For every mutation, state what else the mutated code does when the commands of its step run, and confine
mutations that weaken an isolation or security guard to the one test file, or to a scratch copy without the
protected resource. For every "closed set" of error reasons, map every failure the call can raise (errno codes
included) and check it against each promise in the ADR. The step-level supply walk covers modules within a commit.

### 2026-10-30: A mutation that switches off the isolation it proves; a widened check run as the wrong user (#30, judge_design round 2, operations)
M-env-turbo removed `ACADEMY_SKIP_ROOT_ENV` from `globalPassThroughEnv` and expected the skip line to vanish
from [B]. With the flag gone, `loadRootEnv` loads the existing root `.env`, and the `turbo.json` change forces a
cache miss, so the coder's real `next build` would read Stepan's secrets: the very read revision 2 removed.
Rehearsed in a scratch turbo 2.11.10 workspace (`flag=UNSET` in build and seed without the entry). C2 was
widened to `find / -xdev -type f -exec sha256sum {} +`, but the runner is `USER node`: `/root`,
`/lib/apk/db/lock` and `/etc/crontabs/root` are unreadable and `find` returns 1 (rc 0 with `--user 0`). That
means a red CI on correct code, or a partial scan if the errors are suppressed.
Rule: A mutation of a safety guard must not run the guarded entry point where the protected resource exists;
prove it in a scratch copy instead. When a check's scope widens, run it once as the user it will run as, and
make it compare the count it covered with the count it should cover.

### 2026-10-30: Widened a source walk to a directory that exists only locally (#30, judge_design round 3)
Revision 3 widened U-env-sites to walk `apps/`, `packages/`, `services/`. `services/` is an empty, untracked
directory in the main checkout; git does not store empty directories, so CI's checkout has none and a plain
`readdir` per root throws `ENOENT`: green on the coder's machine, red in CI on correct code at commit 1.
Rule: Every path a test walks or reads must be tracked (`git ls-files <path>` non-empty) or explicitly optional in
the design; when widening a scan, add a positive control per root.

### 2026-10-31: Prescribed `transition-colors` for focusable rows, which animates the focus ring (#30, judge_code round 1, architecture)
Design 8.4 gave `Item` and `BreadcrumbLink` `transition-colors duration-150` "as button.tsx does", but `button.tsx`
uses `transition-[background-color]`, and Tailwind 4's `transition-colors` includes `outline-color`. Every catalog
row, dashboard row and breadcrumb link fades its focus ring from `currentColor` to `ring` over 150 ms (tester F2);
`proto.css` has no transition on `.item` or `.breadcrumb a`, and the README's `duration-fast` is for hover only. The
8.4 tables were read against proto.css property by property, but not against what the prescribed utility expands to.
Rule: When a design prescribes a Tailwind utility, check what it compiles to (property list included) against the
prototype rule and the global focus rule; transitions name only the properties the prototype animates.

### 2026-10-31: Removed the review and CI controls of the hooks without naming or replacing them (#86, judge_design round 1, security)
The design untracked `/.claude/` and deleted CI jobs `pipeline`/`pipeline-types`. ADR-0005 item 7 accepts deliberate
bypasses because they are "caught by review and by Stepan at merge", and CI was the only place shellcheck, py_compile
and strict mypy of the hooks ran. After the change no hook, settings or agent edit shows up in any diff and nothing
runs those checks, yet "What NOT to build" said "no change to the judge process". The same design took the backup of
the local files only after `done`, though commits A and B still track them and a checkout across commit C deletes the
hooks (gates fail open), and its rollback pushed a refspec from a `--mirror` clone, which git refuses.
Rule: When a change removes files or CI jobs, list every control that relied on them (review at merge, CI checks,
residual-risk ADRs) and replace each or have Stepan accept the loss in writing; back up before the first destructive
step, and run every rollback command once in scratch.

### 2026-10-31: Removed the definition of "the design file" while 33 citations of local design notes stayed tracked (#86, judge_design round 1, architecture)
The #86 design rewrote the `design/flows/ia.md` header to explain only the "research §n" tags and dropped
the line that named `plans/50-...-design.md`, while 24 "the design file" citations in `design/flows/*`,
4 "design section 2" in `design/system/`, and 5 "(design D2/D3)" comments in `apps/web` (the #30 design)
stayed in tracked files with no decision about them. The grep covered path references only, not citations
of a note by name ("design file", "design Dn", "research §n", "review n").
Rule: when files leave the repository, grep tracked files for every way they are cited (path, file nickname, section and decision ids) and decide each group explicitly in the change list or in "What NOT to build".

### 2026-10-31: Rollback from a mirror that git refuses, and no guard for the window after the untracking commit (#86, judge_design round 1, operations)
Design section 7 restored main and deleted branches with `git -C <mirror> push origin <sha>:refs/heads/<name>`;
a `git clone --mirror` sets `remote.origin.mirror=true` and git answers "--mirror can't be combined with refspecs"
(rehearsed in scratch; pushing to the URL works). The same design took its only backup of the local process files
after `done`, although from the untracking commit on a rebase across it deletes `.claude/` from disk (rehearsed) and
`stash`/`pop` re-tracks it, and the four commits needed intermediate file states with no stated way to build them.
Its rewrite script took two args but its checks needed two more values, and its rehearsal could not pass its own checks.
Rule: Every rollback and recovery command is run once against a scratch remote before the design ships it; a
design that makes some git operation destructive names the first moment that is true, takes the backup before it,
and forbids the operations by name from then on; a prescribed script's args cover every value its checks compare with.

### 2026-10-31: A gate rule that its own definition makes unreachable, and an allowlist that never reaches the live directory (#86, judge_design round 2, security)
Design 4.2 blocked a process repo "ahead" on a protected branch, with "ahead" = `<local protected branch>..HEAD`; on
`main` that range is always empty (rehearsed: 0 after the commit, and `origin/main..HEAD` is 0 after the push), so an
honest commit on process `main` passes `pr` and Stop and is pushed without a PR. The same design wrote the allowlist
`.gitignore` only into the import dir; the attach of the live `.claude/` leaves it deleted, and the grant, local
settings and state show as untracked and are staged by `git add -A` (rehearsed), while V12 described the attach as
clean.
Rule: For every gate rule, construct the exact state it must block (including the "already pushed" variant) and
evaluate the rule's own definition on it before writing it down; every file a design creates is traced to the
directory where it must exist at runtime, and rehearsals run on a copy of that directory as it is today.

### 2026-10-31: Fixed the 33 listed citations and stopped, 37 of the same class stayed (#86, judge_design round 2, architecture)
Revision 2 rewrote exactly the citations round-1 F1 listed ("design file", "design section 2", "(design D2/D3)")
and its test grep matched only those forms. "design 4.Q5", "design 7.2", "(Arch A4)", "O N2", "decision A8" in
`design/pages` and `design/system`, "round-4 advisory" and "(design 6.3)" in ADR-0008 cite the same unpublished notes
in 37 more tracked lines, although the round-1 lesson above already said to grep section and decision ids.
Rule: A finding's list is an example of a class. Run your own broad grep for the class, record the pattern and the
hit count in the design, classify every hit, and prefer one convention that covers the class over per-line edits.

### 2026-10-31: Attach rehearsed without the file the import commit adds, and a tool pin assumed to install on the runtime Python (#86, judge_design round 2, operations)
Revision 2 claimed (V12, 3.2) that attaching the live `.claude/` to the pushed import commit changes no file and shows
only #86's edits. The allowlist `.gitignore` exists only in the import commit; the mixed reset writes nothing, so on a
copy of the live directory `status` shows ` D .gitignore` and the grant, state and flock as `??`, P1.4 fails and the
new `pr`/Stop rule blocks. The same revision kept "mypy 1.20.2 under /usr/bin/python3 3.9.6" as an open question,
while `pip download` answers it in seconds: no distribution for 3.9.
Rule: Rehearse every operator command on a copy of the real directory and diff the copy against each file the
commit being attached adds; an unverified install is checked with `pip download --only-binary :all:` on the target
interpreter before the design relies on it.

### 2026-11-01: A dirty-tree gate over an allowlist .gitignore saw nothing new (#86)

The process repo ignores `/*` and re-includes known paths, and the design's gate checked only
`git status --porcelain`. Any new top-level entry (`rules/`, `skills/`, `commands/`, which Claude
Code loads as instructions) was ignored, so it never reached a process PR. The tester found it,
then two more of the same class (`__pycache__/` at any depth, `core.fileMode=false`).
Rule: When a gate decides "nothing changed" from git output, design it against what git hides,
not only what it shows: list ignored entries and compare them with an explicit local-runtime
list, and pin every config that changes the output (`--untracked-files`, `core.fileMode`,
`core.fsmonitor`, assume-unchanged/skip-worktree flags).

### 2026-11-03: A guardrail delivered through a file the session does not load (#89, judge_design round 1, security)

The #89 design made "every non-main session runs the R3 probe first" its only mitigation for sessions
without hooks. It put the probe and the R7 fallback in CLAUDE.md section 6 and called R7 (does the
worktree session load CLAUDE.md?) "docs only". The rehearsal showed a Desktop worktree session loads no
process CLAUDE.md. So the probe, the git-verb rules for `.claude/` and every other instruction-only rule
never reach the session, and sections 1, 2, F1, the ADR residual and the accepted section 10 all claimed
coverage that did not exist.
Rule: For every instruction-level guardrail, name the channel that delivers it to the session it targets,
and treat "is that channel loaded there" as a load-bearing rehearsal row, not a docs row.

### 2026-11-03: Put the mitigation for sessions in the instructions file those sessions do not load (#89, judge_design round 1, architecture)

The design's guard for worktree sessions (the R3 probe, the common-dir invocation, "branch then init") lived
only in CLAUDE.md sections 6-7, and R7 ("does the worktree session load that CLAUDE.md?") was classed as
docs-only. R7 failed: a Desktop worktree session loads no process CLAUDE.md, so the mitigation never reaches
the sessions it exists for, and section 10 gave Stepan no step to compensate.
Rule: For every instruction-based mitigation, name the mechanism that delivers it to the target session and
rehearse that delivery; if it is not loaded automatically, the design names who gives it (an absolute-path
first prompt) and the residual risk says the guard runs only when that happens.

### 2026-11-03: Cleanup procedure trusted "git refused nothing" as "nothing lost" (#89)
The #89 design's sync step ran `git worktree remove` (no `--force`) on a process worktree and treated a refusal
as the only sign of unsaved work. Under the allowlist `.gitignore` (`/*`), git deletes every ignored file without
refusing: parked states and allowlist-hidden new dirs went silently (rehearsed). The same design told Stepan to
resolve feedback conflicts in GitHub's editor, which moves `headRefOid`, so its own merged check failed on that
path.
Rule: For every destructive step in a procedure, list what it deletes under the repo's ignore rules and gate it on
the check that sees those files. Walk each documented recovery path through the procedures that run after it.

### 2026-11-03: Contingency branch deleted an imported module; a sanitiser test on JSON-escaped output; a live row red by construction (#89, judge_design round 2, architecture)
Revision 2 said "if L1 fails, remove the SessionStart entry and both new files; steps 2-5 proceed", while step 4's
report imports `printable` from one of those files. W14c checked raw JSON stdout for control characters, which
`json.dumps` escapes anyway, so dropping `printable` could not turn it red; the report's `printable` had no row.
L5 accepted `forwarded=true` as an outcome but stopped on a missing injection, which that outcome guarantees
before merge (the origin/main settings copy has no entry yet).
Rule: Walk every contingency branch through the later steps' imports; assert a sanitiser on the decoded value the
consumer reads, not on the encoded transport; for each live-check outcome you accept, derive what the other
assertions must then show.

### 2026-11-03: A fallback path passed its own check and failed the next step's gate; a guard row that tests presence, not wiring (#89, judge_design round 2, operations)
Revision 2 added `fetch origin pull/<n>/head` for a deleted remote branch; steps 3-5 passed, but `FETCH_HEAD` is not
a remote ref, so the step-6 gate's "commits on no remote" refused the removal (rehearsed). W10(f) made `{wt}/.claude`
unreadable and expected "cannot inspect", while 1.3 checks `.git` first and `lexists` returns False there, so the
design's own code reports "not a process worktree; run init". W18 checked that each script is still wired, which a
changed matcher also satisfies.
Rule: Walk every fallback branch of a procedure through all later steps and their gates; for each test row, trace
which check of the design fires first on that setup; pin a safety-critical config by exact equality, not by presence.

### 2026-11-03: The sync's "app already removed the folder" branch was not walked through its own gate (#89)
Design section 7 step 6 runs the gate `worktrees "<wt>"` (1 or 2: stop, ask) and then says "already gone
(`is not a working tree`): `worktree prune`". When the app archives the product worktree first, the gate prints
the prunable line and exits 1, so Stepan is told to stop while that line tells him to prune; and `worktree remove`
on the missing folder exits 0 with no "is not a working tree" message at all. W12(f) skipped the gate, so the
self-test pinned a path the doc never lets Stepan take. Same class as the round-2 lesson above, one branch later.
Rule: For every documented branch of a procedure ("if X already happened"), run the doc's commands in the doc's
order on that exact setup, gates included, and make the test row run the same sequence.

### 2026-11-03: Hardening specified for create only, while the ADR reads it as a property of every workspace (#31, judge_code round 1, security)
Revision 11 pinned the container create body as an exact allowlist, and design 6.1's dispatch table starts every
existing container whose labels match the key (never-started, adopted after a 409, and every stopped one that ran
before) without saying which HostConfig it carries. `LABEL_SCHEMA` is bumped only for label-parse changes, so a later
spec change (#88's egress filter, a tighter limit) never reaches existing workspaces, yet ADR-0002 item 6 says the
egress residuals "last until the egress filter ships". The tester found the never-started half (F3); nobody had
stated the scope.
Rule: For every security property set at object creation, state in the ADR whether it holds for objects created
earlier, and name the mechanism (schema bump, spec-version label, compare-and-recreate) that carries a later change
to them; a follow-up that relies on it gets the same sentence.

### 2026-11-02: Security properties stated by spelling, by name, or by an untestable probe (#31)

The #31 design refused `checks/` in the starter by comparing path segments as text (a symlinked segment or `Checks`
on the case-insensitive Mac bind mount still packs the grader files), let `DELETE` remove a volume by name while
claiming foreign objects with our name are never changed, guarded the container hardening with a denylist of
forbidden fields, checked "workspaces cannot reach the service port" with a DNS name that never resolves there, and
filed workspace -> `host.docker.internal` -> Postgres superuser (shell in the db container, adjacent to the
socket-holding service) as a residual without Stepan's decision.
Rule: State every isolation property by its effect and give it a check that fails on the bad case: compare file
identity (dev, ino) not names, verify labels before every destructive call, assert exact allowlists of security
fields, probe reachability by IP with a positive control, and put any residual that contradicts an ADR's decision to
Stepan as an open question.

### 2026-11-02: LEARN steps unsized, and library failure shapes and contracts assumed (#31, architecture)

The #31 design gave no LOC estimate per step while S8, S11, S13 and S20 each bundle 90-150 lines; S1's "done when"
claimed a lockfile diff without fastify, which the lockfile does not hold; the error contract ignored Fastify's own
400/415 errors and 404 handler; the classifier expected ETIMEDOUT where docker-modem's timeout yields ECONNRESET;
the convergence table re-created containers without re-ensuring the network; reconcile's lesson set had no rule for
one invalid lesson among valid ones; I-hardening asserted CapEff, which is zero for any non-root user anyway.
Rule: In a LEARN design, estimate every step's LOC and split above 60; derive each failure shape and each
framework-level response from the library source or docs, not from the name of the option; and for every guard,
write the variant without the guarded property and confirm the assertion fails on it.

### 2026-11-02: Test and recipe isolation designed for a quiet daemon and a careful shell (#31)

The #31 design asserted in integration teardown that every object present at the start still exists, while turbo
runs the db and web suites in parallel and they remove their own testcontainers; let test decoys and helpers carry
no marker the teardown could find, with no sweep of crashed runs; made the S23 recipe's isolation depend on
exports surviving in one shell (a `down` elsewhere hits project `academy`, and web still resolves to
`academy-web:local`); left the compose `environment` block for the tunables unspecified; let GC force-remove a
running workspace when the bind-mounted working tree is on another branch; and claimed the socket probe on the CI
runner with no CI step that checks it.
Rule: Design operational checks for a shared, busy host: assert only what this run owns, mark every object a test
creates, carry the project/tag explicitly on every command of a manual recipe, list every env var each process
receives, never force-remove a running workspace on derived state, and back every "verified on CI" with a CI step.

### 2026-11-02: A fix verified on the host while the failure lives in the container, and a residual left as a pointer (#31, security round 2)

Revision 2 of #31 refused `Checks` by `(dev, ino)` but tested it only in a host temp directory on APFS, while the
service compares inodes on Docker Desktop's bind mount of the course, where inode numbering is unverified. It also
recorded the Q-W1 residual as "Q-W1's answer and the residual it accepts", keeping ADR-0002's "no access to internal
services" and describing the reopened db port as "can reach Postgres" (it is a superuser with a default password and
`COPY TO PROGRAM`), without web's adjacency to the socket holder or LAN reachability, and accepted W2 as REACHABLE on
"Docker Desktop" without saying how that is detected.
Rule: Run each isolation check in the environment where the attack happens (inside the container, on the real mount),
or name the probe that proves the host test transfers; and write a residual as the full text the ADR will carry,
including the worst consequence and the ADR sentence it amends.

### 2026-11-02: A cleanup that deletes other runs' objects without the label check, and a consumer list built from config only (#31, operations round 2)
Revision 2 of #31 added a setup sweep that removes leftovers of earlier test runs, but its own removal helper refuses
everything not of this run, so the sweep runs outside it, with no per-object inspect and no red run; a filter bug would
remove `academy-db-1` and then the freed `academy_db-data`. The db port change listed host-port consumers from config
and CI only and missed the web's connect hint (`docker compose up -d --wait db`, which cannot fix a db that is up but
unpublished) and the README procedures that start the db and then connect from the host.
Rule: Every function that deletes objects it did not create inspects each one and applies a unit-tested predicate
before acting, with a mutation in the table; and when a change removes something others rely on, grep messages, hints
and docs for it, not only config and scripts.

### 2026-11-02: Step order checked per row, not against what later rows write (#31, architecture round 2)

Revision 2 of #31 sized every LEARN step and stated "each done-when uses only files that exist at that step", but
S37's done-when needs `.env.example` lines that S38 writes, S32's auth mutation targets `/v1/settings`, which S33
registers, and S21/S22 test-first cases exercise `ensureRunning`, which only S23 assembles; a `DockerRuntime
implements WorkspaceRuntime` written at S21 would also turn commit 8's typecheck red until S26.
Rule: After decomposing, walk the steps in order and, for each done-when and each commit, list every file, route,
function and interface member it touches and the step that creates it; any later step is a defect. Name the entry
point every test-first test calls.

### 2026-11-02: A new test pinned the opposite of the algorithm it serves, and tests referenced a deleted revision (#31, architecture round 3)

Revision 3 of #31 added I-gc-primitives, asserting that `removeContainer`/`stopContainer` refuse a container whose
labels do not parse, and 5.1 said "every destructive call refuses both" `other-schema` and `invalid`; but reconcile
(6.5) must stop running `invalid` containers and remove stopped ones through exactly those primitives. The unit tests
use a fake, so the contradiction would ship green and leave such containers running forever. The same revision kept
"as rev. 1" for I-half (a)-(e), I-idem, I-oom, I-pids, U-lock and U-idle, while rev. 1 had been overwritten in the
git-ignored `plans/`, so the tester could not write them test-first and the "I-half (b)" mutation had no target.
Rule: When adding a test for a primitive, read every caller's rule for that primitive and make the asserted predicate
the one the callers need; and a design file is self-contained: never refer to an earlier revision of itself.

### 2026-11-02: Written-out integration tests had no isolation unit, and one asserted a state the spec rules out (#31, operations round 4)

Revision 4 wrote out I-idem, I-half, I-network-pruned, I-gc-primitives and I-reconcile-invalid with exact object
counts "filtered by the test instance", while instances were per test file and nothing removed objects between
tests: earlier tests' containers make the counts red and keep the instance network busy, so I-network-pruned cannot
remove it. I-pids case 3 ran `kill -9 -1` as uid 1000 and expected the container to keep running, but 4.5's own
spec runs `sleep infinity` as uid 1000 under docker-init, so it dies and the container stops.
Rule: For every test that asserts counts or removes shared objects, state what else exists in its scope at that
moment and who removes it; and check each expected state against the container spec (uids, PID 1, Cmd) it runs on.

### 2026-11-02: Agent hard rules protected three names and a verb list, and allowed the read that leaks the secrets (#31, judge_design round 6, security)

Revision 6 wrote H1-H10 as the only protection of the owner's stack for an agent coder and tester. H2 forbade naming
project `academy`, `academy_db-data` and `academy-web:local` in a listed set of verbs, so `docker stop academy-db-1`,
`docker exec academy-db-1 psql ...`, `docker run -v academy_db-data:...` and `network connect` to the owner's networks
all passed the rule, and H3 even named "by exact name" as the allowed removal form. H2 also allowed `docker inspect` of
owner objects by name, which prints `BETTER_AUTH_SECRET` (interpolated from the root `.env`) from the web container's
`Config.Env`: the secret H4 protects, by another path.
Rule: A rule that protects objects defines the protected set by label and name pattern and forbids the effect (change,
exec, mount, attach, read env); verbs are examples. For every secret a rule protects at its source, list every place
the secret is copied to (container env, logs, rendered config) and close each read path too.

### 2026-11-02: Spawn entry checks admitted only a fresh start, not the resume the stop rule creates (#31, architecture round 6)

Revision 6 split the coder work into spawns A-E with a stop rule (stop after any commit, or mid-commit with the dirty
files listed; the orchestrator re-spawns "the remaining range"), but every entry check was written for a spawn
starting at its first commit on a clean tree ("HEAD equals A's hash", "log prints nothing", "HEAD is commit 14",
TS1 "15 (or 16)" commits). A re-spawn after a context stop, the exact #30 failure the split exists for, would fail
its own entry check and stop; allowed `fix(workspace)` commits break the commit-number checks too.
Rule: When a design defines a stop-and-resume protocol, walk the resume at every possible stop point (after each
commit, mid-commit) against the entry checks, and key resume checks on the hand-off notes (HEAD, commit list, dirty
files), never on fixed commit numbers.

### 2026-11-02: Owner snapshot recorded names and states, so a recreate or `down -v` + `up` diffed identical (#31, operations round 6)

Revision 6's tester procedure guarded Stepan's stack with a before/after snapshot of volume names, image Id and
container `Names State Image`, taken only at the tester's start. A recreate, restart or `down -v` + `up` of project
`academy` leaves those strings identical (shown with a throwaway container: empty diff after a recreate), and spawns
B and C, which run the predicate-based removal code against the same daemon, had no snapshot at all.
Rule: An "untouched" snapshot records identities and lifetimes (container Id, StartedAt, RestartCount, port bindings,
volume CreatedAt, network Id), is proven by recreating a throwaway object and seeing the diff, and brackets every
phase that mutates the daemon, not only the last one.

### 2026-11-02: One protection, two scopes: H3 and the harness said "not created by this run", H2 said "the academy list" (#31, judge_design round 7, security)

Revision 7 scoped removals (H3) and the harness's no-`{{json .}}` rule (12.2) to every object the run did not create.
But it limited H2's effect ban and its formatted-read rule, the text every brief quotes, to the academy owner set. A
bare `docker inspect` of another compose project's container (its env secrets), a `docker exec`/`stop` of it, or a
`docker tag` onto `postgres:17.6-alpine`, which Stepan's stack runs, broke no rule.
Rule: When a design states one safety property in several places, write its scope once, as the widest the property
needs (here "everything on the daemon this run did not create"). The named lists are subsets used for detection, not
the boundary of what is allowed.

### 2026-11-02: Widened the protected set, then wrote an open-ended exception that hands any protected image back (#31, judge_design round 8, security)

Revision 8 added class (5), every image this run did not build, to H2. In the same paragraph it wrote the exception
"creating this run's own container or image from an image already on the daemon uses the image as a base: it is this
run's own create". The examples were node, postgres and the reaper, but the sentence named no closed list. So
`docker run --rm <another project's image> env`, or `cat` of a `.env` baked into it, or a build `FROM` it, counted as
this run's own create, although H2 forbids reading the filesystem or environment of a protected object. R8-O1 used the
same opening for P-SNAP: `<img>` became "any alpine- or debian-based image" on the daemon, and P-SNAP step 5 runs
`docker start` on it. That executes the image's own ENTRYPOINT (`academy-web:local`, or another project's image)
inside a step that R7 had pinned to `node:22.23.4-alpine`.
Rule: An exception to a protection is a closed list of named objects, never a general class. Check every exception
against each forbidden effect (read secrets, execute, retag, replace) before writing it. An ops-convenience change must
not widen which protected objects a step runs code from.

### 2026-11-02: Widened H2 to every node image but left the recipe's node removal in place (#31, judge_design round 8, operations)

Revision 8 put "every `node` image" into H2 class (5) and listed `docker image rm node:22.23.4-alpine` as a forbidden
example. H3's exact-name list still did not include a pulled image. The 12.6 teardown still removes
`node:22.23.4-alpine` when its snapshot shows the image was absent, and the new 12.6 last line says the recipe "never
acts on the protected set". A coder quoting H2 at S39 has to stop under H10, and on this Mac node is absent, so the
branch is live.
Rule: When a revision widens a protected set or adds a forbidden example, grep every procedure in the design (recipe,
harness, teardown, P-SNAP) for commands on the newly protected objects, and either change the procedure or write a
closed exception in the same revision.

### 2026-11-02: A closed "only pulls" list omitted BuildKit's own fetches (#31)
Revision 9 made H9 say "The only pulls on this daemon are ... Any other pull is an H10 stop", but the prescribed
`:t31` builds (12.6 `up --build`, S36/TS6 `docker build`) make BuildKit resolve the `# syntax=docker/dockerfile:1`
frontend of `apps/web/Dockerfile` on every build and fetch an absent `node:22.23.4-alpine` base, as the daemon's own
build history shows. The stop rule fires on the recipe it governs, the same mechanism as round 8.
Rule: Before closing a list of what a step may pull, run, or touch, read the build logs (`docker buildx history logs`)
and the Dockerfiles of every prescribed build, and list every image they resolve, `# syntax` frontends included.

### 2026-11-02: Closed a build-log case by line form and missed half the forms (#31, judge_design round 10, operations)
Revision 10 wrote that H9's build case "shows only as" three log lines. Every `:t31` build on this daemon also prints
`resolve docker.io/docker/dockerfile:1@sha256:... done`, `[stage n/m] FROM docker.io/library/node:22.23.4-alpine@sha256:...`
and `resolve docker.io/library/node:...@sha256:... done`, and a no-`# syntax` node build prints the last two. S36 and
TS6 pull node first, so a literal reader cannot fit those lines into case (b) "node when absent" and stops under
"any other build fetch". This is the third round with the same mechanism.
Rule: State a closed case by the object a line names (the image), not by the log line's form. When you quote example
forms, collect them from every log of the prescribed builds (`docker buildx history logs` piped through
`grep docker.io/ | sort | uniq -c`) and say they are examples.

### 2026-11-04: Exact smoke commands that cannot run as written under the flags they sit beside (#33, judge_design round 1, architecture)
Design 5.1 gives the volume setup as `docker run --user 0:0 --cap-drop ALL --cap-add CHOWN ... install -d -m 0755 -o 1000 -g 1000 /workspace/home /workspace/home/work`.
`install` chowns `/workspace/home` to 1000 right after creating it, then root without `CAP_DAC_OVERRIDE` must
create `work` inside a `1000:1000 0755` directory and gets EACCES: every smoke run, and so every
`build-workspace-image.sh` run, fails at setup. Design 5.2 S12 asserts "no output" from
`command -v curl wget gcc cc sudo` inside `docker exec sh -c`; `/bin/sh` on Ubuntu is dash, whose `command -v`
looks up only the first operand (checked: `dash -c 'command -v nonexist ls'` prints nothing, rc 127), so a gcc,
wget or sudo in the image could never turn the row red.
Rule: For every exact command in a design, trace it under the exact privileges and the exact shell it runs with
(capabilities after `--cap-drop`, `/bin/sh` of the image), and give multi-name checks one name per invocation.

### 2026-11-04: The delivery script moved the owner's tag before its own check, with no way back (#33, judge_design round 1, operations)
Design 4.1 builds with `docker build -t "$image"` and runs `smoke.sh` afterwards. When the smoke fails (or is
interrupted), `academy-workspace:dev`, the only image name the service uses, already points at the unverified build;
the previous image is left untagged and its Id is recorded nowhere. README 8.1 and section 9 say only "it ends with
`SMOKE result OK`": nothing tells Stepan to stop before deleting the `.env` line, how to put the old image back, or
how to roll #33 back (README has a rollback paragraph for #31). In the same design, S6 checks
`for d in ...; do test ! -e "$d/claude"; done` in `sh -c`: a loop's status is its last iteration's, so a `claude` in
any directory but the last one passes (checked with dash: `/usr/bin/ls` present in the middle iteration, loop rc 0),
and the R-e5 red run plants it in `/usr/bin`, the last iteration, so the red run cannot show the hole.
Rule: A script that tags an owner's image verifies under a candidate name or records the previous Id and restores it
on failure, and the README states the failure path and the rollback. Every loop or list in an exact check fails on
the first bad element (`|| exit 1`), and its red run plants the fault in a non-last element.

### 2026-11-04: The fake-docker exception to "agents never build :dev" never checks that the stub is the docker it runs (#33, judge_design round 2, security)
Design D5 and 13 [O2]/[O2b] let the coder (step 5), the tester and the operations judge run
`PATH="$scratch/nodocker:$PATH" bash scripts/build-workspace-image.sh academy-workspace:dev` on the strength of a stub
`docker` alone. Nothing proves the stub is what resolves: agent Bash calls do not keep shell variables, so in a call
that did not set `scratch` the prefix is `/nodocker` and `command -v docker` prints `/usr/local/bin/docker` (checked
in this session). The expected result of a working guard (rc 2, no `fake docker called`) is the same whether or not
the stub resolved, so a missing stub is invisible exactly until the guard is broken, and the coder runs [O2b] right
after writing the guard, before any other test of it. Then the real daemon builds `academy-workspace:dev-candidate`
and moves Stepan's `academy-workspace:dev`: decision 5 broken by the very check meant to protect it.
Rule: A safety net that lets an agent run a forbidden command must be verified in the same command before it is
relied on (the stub answers with its marker and exit code), and must not depend on a variable from an earlier call;
better, build PATH so the real tool is unreachable at all (`PATH=<absolute stub dir>:/usr/bin:/bin`).

### 2026-11-04: README commands proven in non-interactive zsh, broken in the owner's interactive zsh (#33, judge_design round 2, operations)
Revision 2's README 8.1 step 4 puts a trailing `# comment` on every command (`bash scripts/build-workspace-image.sh   # must end with "SMOKE result OK"; on FAIL stop here (step 2)`,
`docker compose up -d --build --wait workspace   # recreates ...`, the `sed`, `grep`, `echo` and `printenv` lines, and
the rollback block). Stepan's interactive zsh has no `interactivecomments` (`zsh -i -c setopt` lists only `interactive`),
so `#` is an ordinary word and `;` inside the comment ends the command. Pasted, the build line exits 2 with the usage
error, `compose up` gets services named `#`, `recreates`, ..., and the `sed` line still deletes the `.env` override:
the exact "delete before building" order the README warns against. The 5.6 evidence ran the lines with `zsh` on a
script, where comments always work.
Rule: Run every README command block the way the owner runs it (pasted into `zsh -i` with his own config), not as a
script; keep comments out of copy-paste blocks.

### 2026-11-04: The delivery script told the owner to delete an image Id without checking it is not the current one (#33, judge_design round 2, operations)
Design 4.1 step 7 prints "the previous image stays on disk untagged; docker image rm ${prev} frees it" whenever `prev`
is an Id. A rebuild with unchanged inputs and the same context label is fully cached and BuildKit gives it the same
Id, so `prev` is the new `:dev` itself; after the README's container removal, following the message deletes
`academy-workspace:dev` and every lesson answers `image-missing`.
Rule: A printed clean-up instruction names an object only after the script has proven it is not the one just
delivered (`prev != new`), and says "unchanged" otherwise.

### 2026-11-04: The fake-docker harness proves the stub runs only after the row that would hurt (#33, judge_design round 3, security)
Revision 3's harness (`plans/33-fake-docker-guard.sh`) checks that `docker` on its own `PATH` is the stub, but the
script under test can still reach the real client by an absolute path (`/usr/local/bin/docker`) or a `PATH=` line of
its own. The positive control that would catch it (`t33-stubcheck`) only increments `failures` and the harness goes
on to `academy-workspace:dev` with `CLAUDECODE` removed, so one coder slip runs a real `docker build -t
academy-workspace:dev-candidate` (a protected D2 name) before the run turns red. Reproduced with stubs only
(scratchpad `sec3/repo2`): both rows report `docker-called=no` after the "absolute" docker was reached.
Rule: A control that proves a safety precondition gates the risky step: run it first and stop on its failure; never
let it only change the final verdict after the risky step has run.

### 2026-11-04: A long-lived connection authorized once silently weakened an ADR's revocation guarantee (#32, judge_design round 1, security)
The #32 design authorizes the terminal WebSocket once, with a 30 s ticket, and the relay keeps it open until the
session's `expiresAt`, up to 7 days. The residual (8.2, ADR-0011 Consequences) names only "sign-out in another tab".
It does not say that ADR-0008 item 10 ("re-keying deletes every session, so a leaked password's sessions die with it")
and item 5 (the e2e proves sign-out revokes on the server) stop holding for an open terminal. A leaked password's
terminal survives the documented recovery. No recovery step is given, Stepan was not asked, and no test shows what a
deleted session does to an open relay.
Rule: When a design adds a connection that is authorized once and stays open, list every ADR item that promises
revocation (sign-out, re-key, account deletion). For each, bound the lag with a test, or give a documented recovery
step and get the owner's explicit decision on the residual.

### 2026-11-04: Long-lived session object specified by its happy path; packaging fact assumed (#32, judge_design round 1, architecture)
The #32 design checked Next's internals carefully but left the session and relay lifecycles to the coder: the resume
snapshot is serialized while up to 1 MiB is still unparsed by the headless terminal (bytes lost on resume); the old
tab's asynchronous `close` after a takeover can detach the new tab; no single teardown names the headless terminal,
timers and listeners for each end path; the relay's 10 s connect timeout can stay on the upgraded socket (the same
mechanism the design neutralised for docker-modem). It also claimed `zod` is in the standalone `node_modules` "because
the bundle uses it", while Turbopack bundles zod and tracing copies only runtime requires, so the custom server cannot
import it in the image. And the D6 write path had a writer test but no test of the browser calling it.
Rule: For every long-lived object (session, relay pair, socket), write the event order for attach, detach, takeover and
each end path, including late events from the replaced party, plus one teardown that releases every resource, each with
a test. Every npm import of code that runs outside the bundle is checked against the traced tree, not the bundle.

### 2026-11-04: Register guards that pass while watching nothing (#32, judge_design round 1, operations)
R-SNAP ran `bash <clone>/plans/32-owner-snapshot.sh`, but `/plans/` is git-ignored, so no clone has the script: both
runs exit 127 with empty output and `diff` of the two empty files passes. R-RUNS used `docker volume ls --format
'{{.CreatedAt}}'`, a field `volume ls` does not have, so it prints nothing on stdout in the very case it exists to catch.
Rule: Every guard command in a register states its success as "rc 0 and a positive marker" (last line `== end`, an
explicit count), never only "prints nothing" or "diff is empty". Check each path exists where the command runs and
each `--format` field against the command's own formatter.

### 2026-11-04: CJS interop and a pre-decided stop left to the coder (#32, judge_design round 1, operations)
`import { Terminal } from "@xterm/headless"` passes tsc (NodeNext) and vitest but throws "Named export 'Terminal' not
found" under plain Node, so the service image would crash at startup. `import next from "next"` fails tsc under NodeNext,
while the type-correct `next.default` is undefined at runtime. The design also told the coder to stop if
`@fastify/websocket`'s non-upgrade GET answer is outside the closed error set, and 11.3.4 always answers an empty 404,
so the stop was certain. A `wsHandler` route with its own HTTP handler avoids it.
Rule: For every new CommonJS package imported from ESM code that runs outside a bundler, name the import form and
add one plain-`node` import of the built module to a step check. A "stop if X" condition that the pinned source already
decides is resolved in the design, not passed to the coder.

### 2026-11-04: Section 6 omitted what the e2e suite now writes into the owner's own stack (#32, judge_design round 1, operations)
The README runs `pnpm test:e2e` against Stepan's own compose stack as his only user. After #32 the terminal specs type
into his real workspaces, take over his tabs and write `lesson_progress` rows that are never cleared. Section 6 did not
mention this.
Rule: When a change adds a durable write or a side effect to a flow that tests drive, check whether the documented test
command runs against the owner's own data, and put the effect, or an opt-in gate, in section 6.

### 2026-11-04: A pre-auth upgrade handler with no error containment, and an S-B1 test its own verifier refuses (#32, judge_design round 2, security)
Revision 3 moved the terminal upgrade out of Next into `publicServer.on("upgrade")` but never said that the dispatch
catches errors, or that the raw socket gets an `error` listener before anything else. Node's HTTP server removes its own
socket error handler before it emits `upgrade` (that is why `ws`'s `handleUpgrade` starts with
`socket.on("error", socketOnError)`), and Next's `start-server.js:236-243` wraps its upgrade handler in try/catch. The
custom server replaces that code and does neither. The ticket verify also checks the MAC by string length, then calls
`timingSafeEqual(Buffer.from(given), Buffer.from(expected))`. A percent-encoded non-ASCII character in the MAC passes
the length check, gives buffers of different byte lengths, and `timingSafeEqual` throws `RangeError`. Thrown inside the
listener, or rejected from an async `handle`, this crashes web for every user, without authentication, from anything that
reaches 127.0.0.1:3080, including a workspace container on Docker Desktop (ADR-0002 residual 3). Separately, U-relay-cap
mints a ticket with `dl` 7 days ahead, which the design's own verify refuses (`dl > now + 3600 s`), so the S-B1 guard
cannot pass as written.
Rule: Every handler that receives a raw socket before authentication attaches an `error` listener first, runs inside one
try/catch or `.catch` that destroys the socket, and has a test that it survives a reset and a malformed request. Check
each input's charset and byte length before any primitive that throws on bad input. Build every guard test's fixture
through the real verifier and confirm it is accepted.

### 2026-11-04: Round-1 lifecycle fixes added async gaps and timers whose overlaps were never walked (#32, judge_design round 2, architecture)
Revision 3's A-B2 flush made attach asynchronous, but takeover still looks only at `session.client`, which is null
during the flush: two attaches inside one flush (U-registry-race's own scenario, a renewal racing another tab, two
restored tabs) both get `attached` and the first becomes a silent zombie with no 4001, and `Session.end` never closes
a socket whose flush is pending. The renewal timer had no rule for leaving the running state (a taken-over tab silently
takes the session back 15 minutes later, against D4) and loops at once when the deadline is within the 60 s margin,
which happens at every natural session expiry because the DAL reads with `disableRefresh`. The flow-control gates
reset only on attach, so a client that detaches while paused freezes the shell until someone re-attaches. A
`markStopping` with no session has nobody to clear it. Step 6 imports zod in `apps/web`, which has no zod dependency.
Rule: For every async step and timer a fix adds, walk what happens when a second event of each kind arrives inside
the gap and when the object leaves its state during it; for every gate or mark, name who clears it on every exit
path, including "nothing was there". Check each new import against the importing package's own dependency list.

### 2026-11-04: Dedicated e2e lessons checked against named lessons only; leak.spec opens every lesson (#32, judge_design round 2, operations)
Revision 3 gives `terminal.spec.ts` and `region-keys.spec.ts` dedicated lessons "asserted different from every lesson
other specs open by name". `leak.spec.ts` opens every lesson in a loop, so with auto-start (D5) and takeover (D4) a
parallel worker takes the terminal spec's session over with 4001 mid-test; the three region-keys engines also share one
lesson in parallel. The guard as written cannot see a loop.
Rule: When a test needs exclusive use of a shared resource (one user's session, one workspace), prove exclusivity by
scheduling (project dependencies, serial workers) or a runtime check, after grepping every spec for loops over the same
collection, not by comparing the names other specs mention.

### 2026-11-04: A bash function placed "at the end" but called mid-script, at a point whose state was not walked (#32, judge_design round 2, operations)
Section 9 put `run_e2e_stages` at the end of `isolated-stack.sh` and called it "after check-image-migrations.sh".
Bash runs top to bottom, so the call exits 127. Only one call position works anyway: after line 255 db loses its host
port, which the seed and E-echo need, and after line 251 the probes that e2e-cleanup prepares for have already run.
Rule: For a script change, name the exact line a new call goes after, define every function above its first call, and
list the stack state at that line (ports published, services up) that the new step depends on.

### 2026-11-04: Changed the byte encoding of a compare but kept the mutation row written for the old one (#32, judge_design round 3, security)
Revision 4 compares the MAC as `timingSafeEqual(Buffer.from(mac, "latin1"), Buffer.from(expected, "latin1"))`. Latin1
writes one byte per UTF-16 code unit, so the round-2 input (42 base64url characters plus `é`) gives a 43-byte buffer and
never throws. The mutation row "compare without the charset check -> U-ticket: the non-ASCII MAC throws RangeError"
therefore stays green, and no other U-ticket case diverges without the token regex: the guard S2-B1 asked for has no
test that can fail. Latin1 also maps U+0141 to 0x41 (`A`), so without the regex a MAC with one character shifted by
0x100 is accepted.
Rule: When a fix changes how an input is encoded, re-run every test input and mutation row of that input through the
new encoding (one `node -e` per case) and replace the cases whose correct and mutated outcomes now coincide.

### 2026-11-04: State tables walked per state, not per object that outlives a socket or a promise (#32, judge_design round 3, architecture)
Revision 4's tables gave every state an action, but not every object that crosses a state change. The browser's
processed-bytes counter and `ackTimer` are not tied to a socket, so bytes parsed from the old socket are acknowledged on
the renewal socket, whose service counter `sent` restarts at 0 (row 7), and the service closes it 1008. Row 27 sets
`renewal = null` without closing it, so a slow renewal socket attaches later and the tab takes itself over (4001, TO)
with a leaked socket that row 38 can no longer close; an `openTerminal`/`startEnvironment` result arriving after unmount
does the same to the next mount. No cell sends `resize` after `attached`, so every first attach leaves the shell at
80x24. On the service, row 16 ignores only a 404 from `resizeExec`; any other rejection inside a `message` listener is
an unhandled rejection, and the service has no handler, so the process (every shell) dies.
Rule: In a state table, list the objects that survive a transition (counters, timers, sockets, in-flight promises) and
give each an owner and a disposal in every row that replaces or drops it; every async call started from a listener
names its rejection's action; every "set X = null" for a socket says "close X".

### 2026-11-04: A prescribed shell command that the CLI rejects, and two specs of one output that disagree (#32, judge_design round 3, operations)
Section 9 row 6 told the coder to run `docker image ls -q academy-web:$TAG academy-workspace-service:$TAG`. The docker
CLI takes at most one reference (`cli.RequiresMaxArgs(1)` in `cli/command/image/list.go`; usage
`ls [OPTIONS] [REPOSITORY[:TAG]]` in the 29.9.2 binary). Simulated with a stub docker: in `found=$(...)` form, `set -e`
ends every run with rc 1 and no STOP line; in `[ -n "$(...)" ]` form, the check passes silently and misses a planted
`academy-web:t32`. R-PREFLIGHT plants only a volume, so it could not catch either. Separately, 3.1 says `main.ts` logs
`web: startup failed: <error name>`, while R-SMOKE expects `StandaloneConfigError: .next/required-server-files.json
missing`. The prototype prints `web: startup failed: StandaloneConfigError`, so the check cannot pass.
Rule: Before prescribing a CLI command verbatim, read its usage line (or the source's argument rule) for every
argument form you give it, and say how a non-zero exit is handled under `set -e`. When one output is specified in two
places (code and check), write it once and quote that line in the other place.

### 2026-11-04: Prescribed a synchronous `term.reset()` while the design itself leaves writes queued (#32, judge_design round 4, architecture)
3.6.1 rows 6, 6a, 24 and 24a call `term.reset()` and then write the snapshot. xterm 6.0.0 documents that `reset()`
"does not clear input buffers and does not reset the parser, thus the terminal will continue to apply pending input
data" (`src/browser/CoreBrowserTerminal.ts:1260-1267`); `CoreTerminal.reset` (`src/common/CoreTerminal.ts:244-250`)
never touches the `WriteBuffer` or `_parser`. Revision 5's own G3 test builds the exact state where this bites: a
frame of the old socket is still queued when row 24 switches. Those bytes are parsed after the reset, before the
snapshot (duplicated scrollback, an alt-screen switch applied under the snapshot), and a parser left inside an OSC or
CSI sequence by a connection cut swallows the head of the snapshot. RIS (`ESC c`) written in band runs
`InputHandler.fullReset` (`_parser.reset()`, then the same `reset()`) in order with the queue.
Rule: When a design calls a library method on an object that has a queue (a terminal write buffer, a stream, a
batching renderer), read the method's doc and body for what it does to queued work, and walk the row with work still
queued; prefer the in-band form when order matters.

### 2026-11-04: Scoped a security rule by check kind, missing the capped command checks (#68, security)
The #68 design required `attempts.limit` only on ready quiz and bug-hunt checks, calling them "the
security-relevant kinds", and left a missing or misspelled `attempts` block on a command check to human review
(F5 deferred). #15 §2.5.6 computes the cap of 10 on `model-routing` and `cost-estimate` as an anti-enumeration
control (uncapped, the adaptive attack passes in about 30-200 submissions), so a typo there ships an uncapped
check with CI green. The same design said "no source gives an upper bound" while #15 states 3 for quiz and
bug-hunt.
Rule: Before scoping a security rule, list every place the source design calls the control a security property
(grep the cap's number and "attack"/"enumerat" in it); a rule that covers a subset by kind needs a machine check
for the rest, not a reviewer.

### 2026-11-04: Defined "counted" in the contract ADR in words that prejudge the rule it defers (#68, architecture)
The #68 design's counting sentence and ADR-0001 item 8 say "a result is counted only when the grader scored
the submission", then hand timeout and budget-exhausted counting to ADR-0007 (#101). A timeout or an exhausted
budget is not a scored submission, so the sentence already answers "not counted", while #101 counts
budget-exhausted results, proposes counting timeouts, and ADR-0007 item 4 calls a timeout the learner's work
missing the bar. Two ADRs would then disagree, and #34 would implement whichever it read first.
Rule: When a contract defers part of a definition to another ADR, state only the fixed floor (what is never
counted) and point to the other ADR for the rest; read the deferred-to issue and check every case it decides
against your sentence.

### 2026-11-04: Follow-ups and the module hand-over left only in a gitignored plans/ file (#68, architecture)
The #68 design's section 7 (what #43 and #44 must add when their lessons go ready, including the
`trace-attribution` task.md mismatch) has no issue target, and F1-F5 are written as "comment to add" with no
step that posts them. `plans/` is in `.gitignore`, so all of it is lost when the worktree is archived, and the
module authors meet R4 as a red CI with no explanation.
Rule: Every follow-up and hand-over in a design names its issue and the step that posts it (before the PR
opens, linked from the PR body); nothing a later task depends on lives only in plans/.

### 2026-11-04: Parallel-branch rollout covered only "drafts rebase later", not merge order (#68, operations)
The #68 design's failure table says drafts in other worktrees rebasing onto R4 break nothing, and the hand-over
says R4 turns content:validate red when a module 03/04 lesson goes ready. It never says what happens when the
two PRs overlap: main has no required-up-to-date protection (private repo, free plan: the protection API answers
403), and PR CI runs on the merge commit as of its last push. A content PR that flips a quiz to ready, green
before #68 merged and merged after it, turns main's content, checks (workspace starter-walk real-course guard)
and e2e jobs red; if the content PR lands first, #68's fixed "18 lessons" table is incomplete.
Rule: A design that tightens a contract other open branches feed names the merge order both ways (who rebases
and re-runs CI, who migrates what) and every CI job that reads the affected data, since nothing on GitHub
enforces an up-to-date base here.

### 2026-11-04: ADR "never counted" floor copied category names without #15's condition (#68, judge_design round 2, security)
Revision 2 of the #68 design states in ADR-0001 item 8 and §1.2 that format errors and stage-0 rejections are
never counted, unconditionally. #15 §2.5.6, which the design cites for the caps, exempts a format error only when it
is rejected before any comparison with the key (bug-hunt: "not scored"). Without that condition #101/#34 may label a
result that already carried score or aggregate-count feedback a format error, and the cap of 10 on `model-routing`
and `cost-estimate` stops bounding enumeration.
Rule: An exemption from an anti-enumeration counter is written with the property that makes it safe (the result
shows the learner nothing computed from grader material), never as a bare category name.

### 2026-11-04: Rollout check diffed from a hard-coded base and only course/ (#68, judge_design round 2, operations)
Revision 2 §7.1 (a) runs `git diff --name-only 39ef0b8 origin/main -- course/` before the PR opens and before merge.
After the first rebase the fixed base keeps listing lessons already migrated, so "empty output" can never again
mean "nothing to do"; and a main commit outside course/ (a test fixture with a ready quiz, a schema change) leaves
the PR merging on CI computed against an older main, which is the round 1 problem itself.
Rule: A "has main moved under this PR" check tests the effect (`git merge-base --is-ancestor origin/main HEAD`,
else rebase and re-run CI), and any listing of what moved diffs from the current merge base, never a literal sha.

### 2026-11-04: Moved a check from parsed to raw input and lost the parser's default (#68, judge_design round 3, architecture)
Revision 3 runs U1 on the raw YAML before the parse result is inspected and makes it fail closed when `checks` is
"not a list of check objects". The schema has `checks: z.array(Check).default([])`, so a ready lesson with no
`checks:` key (a theory lesson; `apps/web/test/course-fixture.ts` has two) is valid and every loader accepts it, but
U1 would report it with a false message. The design claimed "a non-array `checks` fails the array schema" and "U1
adds no restriction on any valid lesson"; neither holds for the absent key.
Rule: When a check moves from parsed to raw input, list every `.default()` / `.optional()` / transform on the path
it reads and give the raw-input rule the same meaning for each (absent `checks` = empty list), with a test.

### 2026-11-04: A corpus scan was offered as proof that a fail-closed rule adds no restriction (#68, judge_design round 3, operations)
Revision 3 states that U1 "adds no restriction on any valid lesson (scan in §3)". The scan covered the lessons that
exist in three checkouts, all of which happen to carry a `checks:` key. A valid shape absent from the corpus (a ready
`type: theory` lesson without `checks:`, accepted by `Lesson` through `.default([])`) is reported by the new
fail-closed branch, so the first such content PR would get a red `content` job on a valid lesson.
Rule: A scan shows only that today's files pass. Before claiming a new rule restricts no valid input, walk the schema
for valid shapes the corpus lacks (defaults, optional keys, every lesson `type`) and add a test for each.

### 2026-11-09: A persisted fact derived from filtered inputs was stored without the filter key (#101, judge_design round 1, architecture)
The design makes a check-kind change ignore old results (D8 Q8, deviation 4: "a quiz with limit 3 must not inherit
nine command failures and close at once"), but `check_closures` has no `check_kind` and `isClosed` reads any closure
row for the check id. A command check closed after 10 failures and later changed to a quiz is closed at once with
`failedCount` 0, the exact case the deviation names. The startup recompute also skips `completed` rows, so a closure a
lowered limit causes in a completed lesson (a check added after completion) is never persisted, and a later raised
limit reopens it, against D4.
Rule: When a persisted row records a conclusion drawn from filtered facts, store every key the filter uses and apply
the same filter on read; and run "persist when it happens" over every row where it can happen, not only the rows
whose stored status can still change.

### 2026-11-09: A port type for live data reused the committed-fact type with a field live data cannot have (#101, judge_design round 1, architecture)
`LiveCheckProgress` `done` carries a `ResultFact`, which requires `attemptFinishedAt: Date`; a result streamed from a
running attempt has no attempt finish time, so #34 must invent one, and `ResultView.finishedAt` then shows it.
Rule: For every port another issue implements, fill each field of its types from the state the implementer has at
that moment; a field it cannot know gets its own live type, not a placeholder.

### 2026-11-09: Amended an ADR's rules and left contradicting sentences of the same item standing (#101, judge_design round 1, architecture)
Rule 7 makes `applyLessonOutcome` "the only writer of `completed`" and rule 4 derives `in-progress` for a lesson with
no counted check, while ADR-0007 item 5 "Theory lessons" (a "mark as done" action completes them) and the #34
follow-up "write step (4) as `UPDATE ... WHERE status = 'in-progress'`" stay in force; the second blocks the
`not-passed` -> `completed` move rule 4 allows.
Rule: Before finishing an ADR amendment, grep the whole ADR for every sentence the new rules touch (writers, status
values, guards in follow-ups) and replace or retire each one explicitly.

### 2026-11-09: Streamed live results that a rolled-back finish later turns into uncounted errors (#101, judge_design round 1, security)
Design 7.1 shows a running attempt's live `done` results (with `details`) through `LiveAttemptSource` before the finish
commits, R34-8 streams them, and 6.2/R34-14 say a failed finish rolls back and the sweep makes every included check an
uncounted `error`. A learner who can make the finish fail (a NUL byte or invalid UTF-8 echoed into the grader message,
which Postgres `text` rejects) sees counted-failure messages derived from the key for free, against the owner's F1
counting floor.
Rule: For every result path, show nothing to the learner that is not yet durable with its counted status, and check
that no later failure (rollback, sweep, deadline) can turn a result already shown into an uncounted one.

### 2026-11-09: Mapped learner-triggerable grader deaths to the uncounted platform `error` (#101, judge_design round 1, security)
Rule 3 maps "no exit code because the runner failed (container gone, ...)" to `error`, never counted, and leaves a grader
killed by a signal unmapped. Graders run learner code as children in the learner's own container (verify_hook.py:253
feeds hidden probe input to the learner's hook), so that code can save the input to `/workspace` and SIGKILL its
parent or stop the container: an uncounted, unlimited probe of grader material.
Rule: When a contract exempts "platform" failures from a counter, define them by who can cause them; anything code
under test can cause after grading started is counted.

### 2026-11-09: Prescribed a pnpm command that fails verbatim, and missed existing tests the new index breaks (#101, judge_design round 1, operations)
Design 5.1 prescribes `pnpm --filter @academy/db run db:generate -- --name check_limits`; pnpm 10.28 passes the `--`
through and drizzle-kit exits 1 ("Unrecognized options for command 'generate': --, check_limits"). Design 5.4 lists only
new db tests, but the planned migration turns six existing ones red in a scratch run: migrate.int.test.ts I1 compares an
exact table list (no `check_closures`), and schema.int.test.ts I11 seeds a `running` attempt in `beforeAll` and then
inserts more `running` attempts of the same lesson, which `attempts_one_running_idx` now rejects with 23505.
Rule: For a new constraint or table, grep every existing test that inserts into or enumerates the touched tables and
name its change in the design; never prescribe a script invocation without its exact argument-forwarding form.

### 2026-11-09: Rollback covered only "start the previous image", not a code revert (#101, judge_design round 1, operations)
Design 2.7 and 5.3 say the migration is additive and the previous image ignores it, which holds. A `git revert -m 1` of
the merge deletes `0002_check_limits.sql` and its snapshot, and CI's append-only step fails on that (rehearsed), so the
standard revert path is closed and the design does not say what to revert instead.
Rule: For a PR that adds a migration, state the code-revert plan (which commits are reverted, that the migration commit
stays, and that removing the schema is a later forward migration), checked against check-append-only.sh.

### 2026-11-09: The run deadline relabels a started check's runner fault as an uncounted platform stop (#101, judge_design round 2, security)
R34-15 says itself that a started check reaches the deadline without a row "only when web's runner itself failed", and
R34-3 sends a twice-failed result insert to the deadline. The deadline then writes `platform-stop: run-deadline`
(uncounted) for every rowless included check, started or not. D11 says a platform fault after the grader started
spends the attempt, and the deadline never stops a started grader (R34-4's timer already did), so this reopens an
uncounted end after start for every runner fault a learner can provoke through grader output.
Rule: A cleanup path that writes results for "rows still missing" must split them by the same cause test the main
rule uses (here: did the grader start?), never apply one label to all of them.

### 2026-11-09: Replaced an ADR sentence by quoting it with "..." and dropped the safety clause in the elided part (#101, judge_design round 2, architecture)
S11 quotes ADR-0007 "Dashboard" sentence 3 as "Course percentage = completed counted lessons / counted lessons;" and
replaces it with rule 8, which does not restate the rest of that sentence: "a course with 0 counted lessons shows no
percentage (never `0/0`, `NaN` or `0%`)". In the same revision 7.4 adds a fallback that makes `next` non-null with
`totalLessons` 0, the exact state the dropped clause forbids: `CourseProgress` renders `<Progress max={0}>`, whose
indicator is `width: ${(0 / 0) * 100}%` = `NaN%` (components/ui/progress.tsx:35).
Rule: When an amendment replaces a sentence, quote it whole (no "..."), list every clause it carries and say where each
clause now lives; walk any new view state through the components that render it.

### 2026-11-09: The sweep sets an attempt `error` unconditionally while the same amendment defines `error` as "at least one result is error" (#101, judge_design round 2, architecture)
S2 redefines the attempt status `error` as "at least one result is `error`", and R34-14 / R34-15 / S13 set the attempt
`error` whatever rows it holds. Under D10 an attempt whose every included check committed its row before a crash gets
no new row from the sweep, so it ends `error` with `errorCheckCount` 0, and the R34-11 end text reads "Проверок со
сбоем: 0".
Rule: A cleanup path that sets a summary status derives it with the same aggregation as the normal path, over the rows
present after its own inserts.

### 2026-11-09: Code-rollback plan reverts individual commits of a repository that squash-merges (#101, judge_design round 2, architecture)
Design 5.6 says "`git revert -m 1` of the merge" and "one PR that reverts commits 9, 7, 6, 5, 4"; the repository
squash-merges (CLAUDE.md section 2 item 7; main is `... (#120)`, `... (#116)`), so main holds one #101 commit, with no
merge commit and none of commits 1-9.
Rule: Write a rollback plan against the history the merge method produces, and rehearse it on a scratch clone merged
the same way.

### 2026-11-09: Rerouted an input class without grepping the tests that send it (#112, judge_design round 1, architecture)
The design sends every non-terminal upgrade, `//[` included, to the request listener through `shouldUpgradeCallback`
and changes the shared harness to use it, then states "All existing relay tests ... must stay green unchanged".
Three tests send `//[` or `/elsewhere` through that harness and expect the relay's containment: relay-robust.test.ts:77
(400 for a malformed URL), relay.test.ts:316 (one F4d line for 100 malformed URLs) and relay.test.ts:329 (S5-N1, a
flood of one contained kind does not hide another). Under the design each gets the stand-in's keep-alive 308, never
closes within the 5 s test timeout, and logs nothing. Two of them pin a security finding, and the design does not
say what replaces them.
Rule: When a design changes where an input goes, grep every test for that input (here `//[`, other non-terminal
paths) before writing "unchanged", and for each test that changes, name its replacement and the mutation that
turns it red.

### 2026-11-09: Live-check layout copied two of the Dockerfile's runner COPY lines and left out the migrations (#112, judge_design round 1, operations)
Design 8.4 step 2 assembles the image layout in place by copying `dist/server` and `.next/static` only. The
Dockerfile runner stage also copies `packages/db/drizzle` (and `public`), because Turbopack resolves the migrations
folder from the standalone root (`[turbopack]_runtime.js` ABSOLUTE_ROOT + `packages/db/dist/migrate.js` -> `../drizzle`),
which gives `apps/web/.next/standalone/packages/db/drizzle`. The build does not trace it there, so web would exit 1
at stage apply and step 4's "wait for `web: database migrations applied`" never happens: L1-L6 cannot run.
Rule: When a test plan rebuilds an image layout outside Docker, copy every runner-stage COPY line of the Dockerfile
(or say why one is skipped), and run the entry once in that layout before sending the design.

### 2026-11-09: A mutation that changes code the test's input never reaches (#112, judge_design round 2, architecture)
Design 7.1 W1 lists M2 "restore the `emit` to a `nextFacing` with a silent listener -> no status line -> red". W1
runs through `createPublicServer`, whose `shouldUpgradeCallback` sends every non-terminal path to the request
listener, so the dispatch (where M2 changes code) never sees W1's requests: under M2 alone W1 still gets 308 and stays
green. The mutation only goes red together with M1 (no callback), which the design does not say, and the patch must
also stand in for the removed `nextFacing` dep inside app.ts.
Rule: For every mutation, trace the test's input through the mutated code path; if an earlier layer (a filter, a
callback, a guard) keeps the input away from the mutated line, the mutation must also remove that layer, written as
one exact patch.

### 2026-11-09: Mutation guards that fail silently and are followed by `;` (#112, judge_design round 2, operations)
Design 8.3 step 1 chains `[ ! -e "$B" ] && cp && patch --forward && ! cmp -s "$F" "$B"`, then `;` runs the test.
Dry-run on a scratch copy: a left-over backup and a patch that leaves the file unchanged both make the chain return
1 with no output, and the test still runs on an unmutated (or stale) file. For M3 against W4 the expected result is
"stays green", so a guard failure there is reported as the expected outcome. A plain `diff -u <src> <copy>` also
writes headers that `patch -p1` cannot resolve ("File to patch:", rc 1), and a refused hunk leaves `<file>.rej` next
to the source.
Rule: A guard in a test procedure must print a distinct line and stop the call when it fails (`|| { echo "GUARD
FAILED <M>"; exit 1; }` before the test), and a patch-file recipe must give the exact command that produces paths
the apply step strips correctly (`diff -u --label a/<path> --label b/<path>`), plus cleanup of `.rej`/`.orig`.

### 2026-11-09: New early exit left a neighbouring doc comment false; a mutation row's red set not walked per test (#103, judge_design round 1, architecture)
The design makes the lesson branch `continue` before `unknownCheckKeys` when the YAML fails, but leaves its doc
comment (validate.ts:65-69, "runs whether or not the lesson parses") untouched; once a YAML parse can fail there, the
comment is false on its plain reading. C9 M4 (failed lesson not counted) lists T3-T5 as red and omits T6, whose only
lesson fails and whose `[1, 1, 1]` count becomes `[1, 1, 0]`; the tester is told to report any deviation as a design
defect, so a correct mutation run would be reported as one.
Rule: When a change adds an early exit before a function call, reread that function's doc comment against the new
path; for every mutation row, evaluate each new test's assertions under the mutation, not only the ones it targets.

### 2026-11-10: A destructive e2e guard keyed on a variable the owner's .env and CI's own command both set (#106, judge_design round 1, security)
D8 says the reset spec skips without E2E_BASE_URL and never runs on Stepan's 3080 stack. Design 7.4 implemented only
the first half: "skipped unless E2E_BASE_URL is set", reasoning that the default URL is the owner's stack. But
.env.example:34 offers `E2E_BASE_URL=http://127.0.0.1:3080` as a root .env line, playwright.config.ts:8-12 loads the
root .env into process.env, and ci.yml:190 sets exactly that value; README:139 documents the override. Any of these
makes the spec reset the owner's own working folder. "Is the variable set" is not "is this not the owner's stack".
Rule: Guard a destructive test on a signal only the disposable stacks produce and that the owner's .env cannot supply
(read before loadRootEnv), and refuse the owner's default origin explicitly; check each half of the decision's wording
against .env.example, README and CI before writing the guard.

### 2026-11-10: Tester commands neither run at base nor match CI's checks job (#106, judge_design round 1, operations)
Design 7.5 prescribed the tester's commands without running them at e469b09. Run verbatim, command 4 was red there
(a pre-existing 5 s timeout under host load), and command 6's `--glob '!lib/copy.ts'` did not exclude
apps/web/lib/copy.ts, so it printed 87 lines. 7.5 also left out `pnpm build`, check-build-course.sh and the
porcelain check that ci.yml runs, and section 9's "each commit builds and is green" had no command behind it. E-reset
asserted that a file was gone without creating it in the same test.
Rule: Run every prescribed gate command once at the base in a scratch clone and record its output in the design.
Mirror every step of the CI job the change touches. Back a per-commit claim with a loop command. Give every
"X is gone" e2e assertion its own setup and a check that X exists before the action.

### 2026-11-10: Library calls and test queries assumed to work in the context the design puts them in (#106, judge_design round 1, architecture)
Design 7.3 said `getByText(regionKeyHint)` keeps matching once the hint is split into `<kbd>` parts, but
@testing-library/dom 10.4.2 `getNodeText` joins only the element's own text nodes, so panel tests :260 and :267 go
red. Section 5 had Notifications `flushSync` on `IDLE_CLEARED_EVENT`, which the watcher's `stop()` dispatches inside
the panel's effect cleanup; React 19.3.1 runs that under CommitContext, where `flushSync` logs an error and flushes
nothing. Test I1 (warning in 10 min, "no read at 9:59") contradicted the design's own 5 min read cap. The AlertDialog
state table copied proto.css but not the `<dialog>` UA max-height/overflow the prototype relies on at 320x200.
Rule: For every library call and test query the design keeps or adds, read its installed source for the context it
will run in (commit phase, nested markup, UA defaults), and run each named test input through the design's own
schedule before writing the expected result.

### 2026-11-10: Gate loop whose known red hides the steps after it, and a guard that can skip silently in CI (#106, judge_design round 2, operations)
Design 7.5 command 8 chains typecheck, lint, test, build, check-build-course and porcelain with `&&` and sends
stdout to /dev/null. The pre-existing lesson-markdown timeout is red on this host every time, so the loop printed
`commit <base> red` and never ran the build (no `.next/standalone` afterwards). The flaky rule's "red alone -> a real
failure" is also red at base: the file alone timed out twice at load 38-45 and passed only with a longer timeout.
Section 2.8 says CI runs the destructive spec, but if the spec skips there nothing fails. On main's turbo.json the
switch does not reach the task (`DS=undefined`), so one lost passthrough entry or a live `.env.example` line skips
the spec and CI stays green.
Rule: A per-commit gate runs every step on every commit and reports each step's exit code; a known flaky red never
stops the later steps. Run it at base first: base must come out green under the rule. A guard that may skip must
fail the run in the one place where it has to run (CI with the switch set).

### 2026-11-10: Layout rules placed in a cascade layer that the elements' own utilities beat; e2e asserts not run through the tool's rules (#106, judge_design round 2, architecture)
Design 2.2 puts `.lesson-layout > .resizable-handle { display:none }` and the [R3-N7] frame rule `flex:none; height:12rem`
in `@layer components`, while the same elements carry the Tailwind utilities `flex` (handle, 2.7) and `flex-1` (frame,
2.5). Tailwind 4.3.3 declares `@layer theme, base, components, utilities` (index.css:1), so the utilities win: the
handle shows and takes focus in one-pane mode, and the "fixed" terminal still grows to the lesson's height below 30rem.
The CSS comment and key decision 2 claim the fix anyway. Two tests were also red on correct code: terminal.spec.ts:217
`toHaveAccessibleDescription` (Playwright pads every non-inline child, so `inline-flex` Kbd parts add spaces), and
E-dialog-small (Radix AlertDialog focuses Cancel with `preventScroll: true`, so in a dialog that scrolls inside, the
focused footer stays clipped). The commit plan also missed six existing `WorkspaceClient`/`EnvironmentDeps` literals in
open-terminal.test.ts, terminal-revoked.int.test.ts and environment.test.ts, and LL1's actions in commit 9.
Rule: For every CSS rule, name the layer it lives in and check every class on the same element for a property it sets;
for every kept or new assertion, run the expected value through the assertion tool's own algorithm (accname, focus
options); when a type gains a required member, grep every literal of that type and list each file in its commit.

### 2026-11-10: Sized a flex item without checking its container's main axis (#106, judge_design round 3, architecture)
Revision 4 gives the terminal frame `flex:none; height:12rem` below 30rem and `flex: 1 1 0%` above it, reasoning about
`flex` as if it set the height. The frame's parent is the TabsContent `min-w-0 flex flex-1`, a row flex container
(proto.css:646 too), so `flex` sets the frame's width. With `flex:none` the width is the frame's max-content, which is
xterm's own screen width (DomRenderer.ts:152). FitAddon subtracts the scrollbar from that width, so every ResizeObserver
refit drops about two columns, down to 2 (or, if the scrollbar counts in the intrinsic width, it stays at 80 columns in
a 320 px viewport). Above 30rem the frame has no `overflow` or `min-width:0`, unlike proto's `overflow:auto`, so its
automatic minimum is the current terminal width and every narrowing overflows first. Layer probe 3 cannot fail,
because `flex` on a row item never changes its height. The round-2 judge text assumed the same wrong axis; the design
accepted it without checking.
Rule: Before writing `flex`, `height` or `width` on a flex item, name its container's `flex-direction` (from the actual
class list) and say which axis each declaration sizes. For any item that holds self-sized content (xterm, canvas,
tables), set `min-width:0` or `overflow`. Then add one e2e assert per axis that fails if the rule is wrong.

### 2026-11-10: Closed a "three routes" finding for two of them, and wrote gate strings that are not in the log (#106)
Round-2 operations issue 3 named three ways the destructive spec skips silently in CI: the turbo entry, the ci.yml
step env, and a live `.env.example` line (`E2E_DISPOSABLE_STACK`, `E2E_BASE_URL` or `CI`). Revision 4's
`requireDestructiveE2eInCi` only throws when `CI` is not a root .env key, so a live `CI=` line in `.env.example` (CI's
`.env` is a copy of it) still skips the spec with no throw, while design 10's risk row says "a live `.env.example`
line" throws. Simulated with 2.8's own conditions: `+ CI=true` gives allowed=false, guard=no-throw. The flaky rule
also states its conditions as literals (`Tests 1 failed`, the test's full name) that a grep of the kept log never
finds: turbo forces colour into the log, and vitest prints `Tests  1 failed` with two spaces.
Rule: When a finding names several routes, write one test row per route and run each against the new construction
before claiming the class closed; when a rule says "check X from the log", give the exact command and run it on the
real log at base.

### 2026-11-10: A flaky rule that admits exactly one known test, on a host where other tests time out too (#106, judge_design round 4, operations)
Revision 5's command F counts a red root test as pre-existing only when the lesson-markdown timeout is the single
failure, and 8b says a base that does not pass it means "stop, the gate is broken at base". The anchor was right
against round 3's four logs, which were the only evidence offered. In round 4, three fresh full runs at e469b09
(load 8 to 54 on 10 cores, other sessions running) gave `not-met (0111)`, `not-met (0011)` and `met`: vitest's 5 s
default also hit `starter-walk.test.ts > accepts 2000 entries` (workspace) and a `sign-in-form.test.tsx` retry test
(web). Both pass alone. A tester following 8b verbatim stops at base in two runs of three. The same suite with
`-- --testTimeout=60000` passed through turbo was 6/6 green at load 52-54.
Rule: A local gate on a shared host must not depend on which test the load happens to slow down. Before narrowing a
flaky rule to one named test, run the full suite at base at least three times under the current load; if any other
test times out, fix the timeout class (a gate-wide timeout, CI keeping the default as the authority), not the name.

### 2026-11-10: A focus-return rule written for keyboard focus only, against a design that names the mouse case (#106, judge_design round 5, architecture)
Revision 6 rebuilt "Продолжить работу" from AC30. It acts only "if focus is inside the wrapper", and it remembers the
last `focusin` outside the wrapper as the return target. Safari and Firefox on macOS do not focus a clicked button,
which #138's quiz.md (:289, :360, :600) and acceptance.md (:578, :609) state. In those browsers focus is on `body` at
the click, nothing moves, and the Alert's removal leaves focus on `body`, which AC30 forbids. In Chromium, a click on
plain text first moves focus to `body` with no `focusin`, so the stale target wins where AC30 says "none". The unit
tests put focus on the button with `focus()`, so they cannot see either case.
Rule: For every focus rule triggered by a control, walk the pointer path in each engine the design names (focus on
`body`, or left where it was), and the blur-to-`body` path, before relying on `focusin`. Give each path its own test.

### 2026-11-10: A gate proof read from a tool's dry-run field whose meaning was never checked (#106, judge_design round 5, operations)
Revision 6 added command 4a to prove that `-- --testTimeout=60000` reaches the four vitest tasks and no build task. It
reads `cliArguments` from `turbo run test --dry=json` and asks for `[]` on every non-test task. In turbo 2.11.10 that
field holds the run's pass-through arguments on every task in the graph, `^build` dependencies included, while the
real run gives them only to the named tasks (a planted `lesson-schema` build that prints its argv prints `[]`). So 4a
says `test-args bad` at 0167a5d on correct code, and the design tells the tester to stop there. The design itself
said the turbo leg was "not read from its sources" and rested on 4a, but 4a was never run.
Rule: A check that proves how a tool behaves reads the tool's actual effect (the command lines pnpm echoes in the run's
own log, or a planted script that prints its argv), not a report field. Run it at base green and on a red plant before
it goes into the design.

### 2026-11-11: One of two entry listeners filtered "outside the wrapper", the other did not (#106, judge_design round 6, architecture)
Revision 7's Notifications entry record took `relatedTarget` at `focusin` only when it was outside the wrapper, but took
`document.activeElement` at `pointerdown` unfiltered. An outside press that moves no focus (a Chromium scrollbar press,
a touch press that becomes a scroll) clears the entry while focus stays on "Продолжить работу". The next press then
records the button itself, the activation "returns" focus to it, and the Alert's removal drops focus to `body`, which
AC30 forbids. Every N test started the press with focus outside the wrapper or on `body`, so none could see it.
Rule: When two listeners feed one record, state its invariant (here: the target is never inside the wrapper) and
enforce it in every writer. Walk the clear-then-record order for a press that clears the record but moves no focus.

### 2026-11-10: A mutation named "style" whose literal form kills its own script, and a socket-release test with no timeout stated (#110, judge_design round 1, architecture)
Design 8.4 M17 ("KILL_SCRIPT `pkill -HUP -u 1000 -x sh` style (kills by name)") claims I-term-exit goes red. The
kill script runs as `/bin/sh -c`, comm `sh`, uid 1000, so a by-name HUP on line 4 kills the script itself: `sleep 2`
and the KILL line never run, and the HUP races the second shell's open (two Docker round trips ahead of four), so the
new shell is usually not there yet and the test stays green. The 3 s sleep added to I-term-exit is then a guard nobody
watched go red. Separately, the U-exec detached-start row asserts "the socket closes within 2 s" for M9 without saying
which engine options the test uses; the neighbouring tests build `DockerEngine({ timeoutMs: 200 })`, whose docker-modem
`req.setTimeout` destroys the socket at 200 ms with or without `destroyStream`, so M9 would stay green.
Rule: Every mutation row gives the exact replacement text, and the architect walks it through the mutated program
(including what the mutation does to the script or process that carries it). Every test that asserts a release or
close within a bound names every other mechanism that could close it within that bound and rules each out in the setup.

### 2026-11-10: Mutation scripts written for a shell the test image does not run, and a decision left without its deliverable (#110, judge_design round 1, operations)
Design 8.4 M12 replaces the kill lines with `kill -HUP -- "-$sid"`. busybox ash's `kill` rejects `--` ("invalid
number '--'"), so on node:22.23.4-alpine neither line signals anything and I-term-end-kills goes red because nothing
is killed, not because a group kill misses the jobs: the row does not prove K2. M17's `pkill ... -x sh` matches
nothing on busybox (rc 1 with seven `/bin/sh -l` running), so it survives regardless of the race. Both were found by
running them in a judge's own container. Separately, Stepan's decision 5 asked for a follow-up issue (pkill in the
image smoke), and the design still lists it as open question 3 with no issue text, and its manual check M1 covers
only `exit`, although the SIGTERM path is the one no automated test runs.
Rule: Run every mutation's replacement text once in the test image's shell before writing the row (`docker exec
<own container> /bin/sh -c '<mutated script>'`), and check that it does the wrong thing it names, not nothing. After
Stepan answers open questions, update the design: every answer that asks for an artifact (issue text, ADR line) has
that artifact in the design, and a property no automated test covers gets a manual step.

### 2026-11-10: README prune note implies an academy-only clean-up; rehearsal kept a non-H9 pull and live prunes (#113, judge_design round 1, security)
Design 2.3 introduces `docker builder prune --filter 'type!=exec.cachemount'` as the way to free "the build cache
records" of the web and workspace builds. The command acts on the whole default builder: every other project's
regular build cache goes too, and the text never says so, so Stepan cannot judge what he loses. Design 9.5 R-A..R-C
still prescribe a `docker-container` builder (pulls `moby/buildkit`, outside 16.5 H9) and two prune runs, gated only
on "explicit OK", although the read-only form (`docker buildx du --filter ...`) answers the same question.
Rule: A destructive command written for the owner states its full scope (here: all build cache on this Docker, every
project) next to the command. A rehearsal of a destructive command is read-only by default (the same filter on a
listing verb); a pull or a write outside the hard rules is not a design option behind an "OK" gate.

### 2026-11-10: Pass condition for the probe diff did not match what the probe edit produces (#113, judge_design round 2, operations)
9.3 "After B6" says `diff <worktree>/apps/web/proxy.ts "$T113/ctx/apps/web/proxy.ts"` (and config.ts) "each show
only the added `// t113 cache probe` line". The probe is an append of `\n// t113 cache probe\n` to files that already
end in a newline, so the rehearsed diff shows two added lines, an empty one and the probe (`37a38,39`, `215a216,217`),
and exits 1. Read literally, a correct run fails its own check.
Rule: Write a diff-based pass condition from a rehearsed run of the exact edit (blank lines, exit status included),
or make the edit produce exactly the stated output.

### 2026-11-10: Design recorded runs the architect could not have made (#113, judge_design round 3, architecture)
The architect role has no shell (design 9 says so itself), yet round 3 wrote "re-ran" observations into the design:
D4 adds a `--ignore-scripts` re-run with rc 0, "no output line naming `packages/db`", an `@academy/db` link to the
absent directory and a `pnpm ls` before/after diff with rc 1; the round-3 notes claim G0 was "re-run" on the local
node image and the probe diff "rehearsed in round 3"; R-1 dates the du counts "round 3". The operations judges
recorded only rc 0 for the round-1 frozen install, and 222/223 and `37a38,39`/`215a216,217` in round 2. The numbers
that match a judge run are right but misattributed; the rest is evidence no run produced.
Rule: Every observation in a design names the run that produced it (role, round) and quotes only what that run
recorded. Anything else is marked "to be rehearsed by operations", never "re-ran".

### 2026-11-10: Pre-decided keep/drop rule for a cache mount looked at a counter, not at the cache growth the issue is about (#113, judge_code, architecture)
Design 9.3 B5 decided the workspace deploy mount by "deploy shows `downloaded 0` and the image check exits 0 ->
drop it". Both held without the mount, so the coder dropped it (5c6880c). But pnpm's progress line printed
`downloaded 0, added 0` with and without the store, so it could not tell the two apart, and the builder's own
records show the cost: the deploy RUN record is 117.2 MB with the mount (tester B3 03:31:59, B4 03:33:24 UTC) and
280 MB without it (B5 03:34:46, re-test B4 03:51:24), about +163 MB of build cache on every source-only workspace
build, which is exactly what #113 exists to cut (B4 delta +0.20 GB -> +0.35 GB). The doubled deploy time was the
visible hint.
Rule: A pre-decided rule for a cache or layer change measures the issue's own metric (the step's record size in
`docker buildx du --verbose`, or the Build Cache delta) for both variants, never only a tool's progress counter.

### 2026-11-10: Hard wall-clock kill on apt chosen before the normal durations were known (#130, judge_design round 1, security)
Design 1/5/D2/D6 bounds each apt helper call by `timeout --kill-after=10 "$remaining"` within a 240 s budget and
names "normal durations" as unknown (gate G). The research notes already held a slow but working fetch (#128
42756938732 a1, 5 min 33 s at about 100 kB/s), and gate G then measured green apt RUNs up to 431 s (fetch, ci.yml
42737998827) and 200.5 s (final, ci.yml 42864732752), 2 of 10 green ci.yml fetch RUNs over 240 s. The design would
have turned green builds red, which is the opposite of the issue's done criterion, and its own stop rule (no budget
passes G-A and G-T1 together) sends it back before the coder. A red build on a slow mirror is also the pressure
that later gets "fixed" with a fallback mirror, i.e. by dropping the pin.
Rule: Before bounding a step by wall-clock time, read the measured green-run tail of that step; if the tail exceeds
the bound, bound stalls (no progress, connection timeouts) and the decision to start another attempt, never kill a
progressing download.

### 2026-11-10: Hard wall-time budget on a network phase chosen before its normal duration was known (#130, judge_design, architecture)
Design D2/D6 put every networked apt-get call under `timeout "$remaining"` with a 240 s total budget per helper call
and made the fallback "lower the budget" if gate G failed. Gate G (orchestrator, green runs only) then showed green
apt RUNs of 246.6 s and 431.0 s (fetch, ci.yml 42756938732, 42737998827) and 194.7-200.5 s (final): the design would
have turned at least 2 of 10 green ci.yml builds red, and the fallback rule would have made it worse. The flake the
issue names is fast failure (5xx, rc-0 update with W:, size mismatch), not slowness; apt already retries its own
connection timeouts, so a wall-time kill bounded nothing the issue asked for and added the timeout/kill-after
machinery, F3/F4, H2/H5, two stubs, FI-8..10 and M4/M5.
Rule: Bound a retried network step by attempts and by apt's own no-progress timeouts, never by total wall time,
unless measured green durations exist and the bound sits well above their maximum; a fallback must never tighten a
bound that already kills green runs.

### 2026-11-10: Failure text and cache claims written from memory, not from the paths that produce them (#130, judge_design round 1, operations)
The give-up line ends "the E: and W: lines above name the failing URL", but on the budget-kill path (rc 124) apt is
killed before it prints any E:/W: line: in the ops rehearsal both a stalled InRelease (full 240 s budget) and a slow
but progressing .deb (budget lowered to 60 s for the run) printed the give-up line with no E:/W: line above it, and
the slow case told the reader to "rebuild once these sources answer again" about a source that was answering. H1 also
claimed complete .deb files of an earlier attempt "stay in archives/ and are reused"; the base's docker-clean has
`APT::Update::Post-Invoke { "rm -f /var/cache/apt/archives/*.deb ..." }`, and the rehearsal showed 1 deb after
--download-only and 0 after the next update, so every retry downloads everything again.
Rule: For each failure line, name the code path that prints it and state only what that path has actually printed
before it; read the base's /etc/apt/apt.conf.d before claiming anything about what apt keeps between calls.

### 2026-11-10: The rehearsal for the decisive premise could not fail, and one rehearsal had no rule for its bad result (#130, judge_design round 2, architecture)
Revision 2 rests on `Acquire::http::Timeout=30` being an inactivity timeout and names FI-slow as what settles it.
FI-slow's oracle cannot see a total-request cut: the fault proxy forwards `Range` and `Content-Range`, so a try cut
at 30 s resumes from `archives/partial` and finishes on attempt 1 (rc 0, `complete on attempt 1`, installed, elapsed
>= 35 all still pass), and the "no `Delaying` line naming `/pool/`" check is vacuous because apt's Delaying line
prints the item description (`http://.../20261104T000000Z noble InRelease`, ops r1 out-w75.log), never the pool path.
Separately, FI-6r feeds G-T1d with D but had no rule for the outer 900 s timeout firing (serial per-host retries)
or for D so large that the download-path give-up line is lost on every run, not only "the slowest ci.yml run".
The harness pin guard also greps `tzdata=2026e-0ubuntu0.24.04.1`, which is not in the Dockerfile (it is an ARG).
Rule: For each premise a rehearsal settles, write the oracle that the false premise would turn red (count requests
at the proxy, not only end states) and a pre-decided consequence for every outcome, including the outer timeout.

### 2026-11-10: Stall arithmetic and a fault case left to the tester without checking the harness can show them (#130, judge_design round 2, operations)
Revision 2 put a stalled request at "up to 6 tries x 30 s plus 31 s" (about 211 s) and wrote the header claim "a
stalled connection is ended by apt's 30 s timeout". The ops round-2 rehearsal of the rev-2 helper (FI-hang, hang on
InRelease and on /dists/) showed each apt try opens two connections 30 s apart, so one stalled request costs 391 s:
attempt 1 failed at 391 s, attempt 2 at 842 s, and the outer 900 s timeout fired (rc 124) before attempt 3; the
give-up line cannot print under a stall inside the 15-minute step, and apt names it "Connection failed". FI-6r was
specified in the FI image, which already has ca-certificates 20260816ubuntu0.24.04.2 and python3 from the live
archive: the seven-pin list then fails every attempt with "E: Packages were downgraded and -y was used without
--allow-downgrades", 0 FAULT requests, and still meets every FI-6r pass condition (D would read 49 s and pass G-T1d;
on a pristine base D is 90.7 s and G-T1d fails). The --simulate check without -y let that deterministic failure be
retried three times and reported as "rebuild later".
Rule: When a number or a pass condition is left "to be rehearsed", state the mechanism it depends on (connections per
try, the image's preinstalled versions) and give the case a marker that proves the fault was the cause (FAULT count
> 0, a positive control with the same list and image); a fault case that can pass with zero injected faults is not a
test.

### 2026-11-10: FI-slow fixed with a marker the proxy cannot produce (#130, judge_design round 3, architecture)
Revision 3 made FI-slow pass on "exactly one SLOW line (a cut and resume would be a second request)" and no
Delaying line. `fault_proxy.py` logs SLOW only after the last chunk and its sleep: a request apt cuts raises
BrokenPipe in `wfile.write` and leaves a traceback, not a SLOW line, so cut plus resume still shows one SLOW line.
FI-hang already shows apt's first timeout in a try reconnects without a Delaying line (HANG at 0.1 and 30.1 s,
first Delaying at 60 s), so one cut leaves no Delaying line either. The marker also goes red on a correct helper:
ops r2 FI-slow5 (slow 0.5, completed in 95 s on attempt 1) has 0 SLOW lines because the min-profile proxy dies with
the case container before it logs, and the red branch of FI-slow would then drop the Timeout options.
Rule: Before using a harness log line as a pass marker, read where the harness prints it: on which path (start,
completion, error) and whether it can be lost when the case ends; a marker printed only on success cannot count
failed attempts.

### 2026-11-11: Final-list FI cases prescribed on a fault proxy that buffers whole responses (#130, judge_design round 3, operations)
Revision 3 moved FI-1f and FI-6r to the pristine base and kept `fault_proxy.py` as is. Its pass-through reads the
whole upstream body before it sends the status line, so apt sees no byte until the file has arrived at the proxy.
On 2026-11-11 the snapshot served the by-hash `noble/universe/binary-arm64` index (15.3 MB) in 54.8 s from the
host (TTFB 2.2 s), so through the proxy every try hit `Acquire::http::Timeout=30`: FI-1f printed Delaying 1/2/4/8/16
on that index and no helper line by 376 s; the same list on the FI image ended rc 124 at 330 s. With a streaming
pass-through FI-1f was green (rc 0, attempt 1 after 307 s). The plan reads a red FI-1f as "the list or the base is
wrong", and FI-6r would fail on update, not on the debs, so neither verdict means what the plan says.
Rule: A fault proxy in front of apt must stream pass-through responses (headers on arrival, body in chunks), and a
positive control's red-reading must first rule out the harness (Delaying or Ign on an index in a no-fault case).

### 2026-11-12: `--error-on=any` on the live archive made a partial outage fatal (#130)
D7 put the fetch stage through the same helper as the snapshot. The base's sources span several suites (on amd64
two hosts: archive.ubuntu.com and security.ubuntu.com), and the fetch stage needs none of noble-security or
noble-backports to resolve its five packages. Before, one unreachable suite was `W:` and rc 0, and the RUN was green
(judge_code ops: old commands rc 0 in 14 s with noble-security refused); with `--error-on=any` the same fault is three
failed attempts and the give-up line at 215 s. Section 6 did not list it, so the change turns a green case red.
Rule: Before making a failure strict on a source, list every index the source config fetches, and for each one the
build does not need, state what the old command did when only that index failed and whether the new one keeps it.

### 2026-11-10: Mutation guard exited on a failed patch without restoring the file it had half patched (#129, judge_design, operations)
Design 5.1 applied each mutation with `patch -p1 --forward < M<n>.patch || { echo "GUARD FAILED"; exit 1; }`
and restored the backup only after the test run. Dry-run in a scratch copy (Apple patch 2.0): a two-hunk patch whose
second hunk does not match applies the first hunk, exits 1, and leaves `.orig`, `.rej` beside the file, so the guard
exits with the pending-diff file mutated. The next mutation then backs up the mutated file, and its final `cmp -s`
proves only that it restored the corrupted copy. The procedure also never said which directory `-p1` runs from;
from `services/workspace` it prompts for a file name and writes `Oops.rej` there.
Rule: A patch-apply guard checks with `patch --dry-run -d <root>` before the real apply, keeps one pristine copy
with its sha256 taken before the first mutation, and every exit path (guard failure, red run, interrupted call)
restores from it and checks the sha. Dry-run the failure path, not only the success path.

### 2026-11-10: Restore trap armed before the check that must exit without restoring (#129, judge_design round 2, architecture)
Rewritten 5.1.3 sets `trap restore EXIT INT TERM` in step 1, and step 2 then says: when `F` differs from the
pristine sha and there is no `in-flight`, print `STALE PRISTINE` and "exit without restoring", because `F` was
changed by someone else (a coder fix) and restoring would destroy it. The exit fires the trap, `restore` copies
`pristine.ts` over `F`, the sha matches, and the call prints `RESTORED OK` over the coder's lost fix. The 5.1.5
"already-applied" row ("nothing written") contradicts the same steps. The 5.1.5 cut-off row also says "kill it",
but INT/TERM run the trap, so only SIGKILL leaves the `in-flight` state the row wants to recover from.
Rule: Walk every exit of a guarded script with the trap that is armed at that point. Arm a restore trap only once
the script itself has changed the file (here right after writing `in-flight`), or make `restore` a no-op unless
the marker exists; name the signal a cut-off test sends.

### 2026-11-10: Mutation guard's junk check and STALE PRISTINE exit fail on the real tree (#129, judge_design round 2, operations)
Round-2 5.1 defines junk as every `*.orig`/`*.rej` under ROOT (node_modules and .git pruned) and arms
`trap restore EXIT INT TERM` in step 1. Dry-run in a scratch copy (Apple patch 2.0-12u11, bash): in the real worktree
the junk check prints four tracked files (`course/.../checks/data/{CLAUDE.md,Makefile,procedures,release.py}.orig`),
so setup step 1 stops on every round and the procedure can never start; with those files present, one M5 call's
`restore` deleted all four and printed `RESTORED OK`. And step 2's `STALE PRISTINE; exit` runs the armed trap, which
copied pristine over a hand-applied F (measured: F rewritten), the exact case 5.1.5 says must write nothing.
Rule: Before defining a cleanup by glob, run the glob on the real tree and subtract tracked files (or delete only
the exact names the tool creates); arm a restoring trap only after the last exit that must not restore.

### 2026-11-10: Leftover check filtered by the test-run label only, which the runtime's own objects never carry (#129, judge_design round 3, security)
Round-3 5.1.3 step 5 and 5.1.4 step 1 declare "leftovers none" from `docker ... ls --filter
label=academy.workspace.test-run=<id>`. The workspace container, its volume and `wks-t<id>-h-net` are created by
the src runtime with `workspaceLabels` (`academy.workspace.managed=true`, `academy.workspace.instance=t<id>-h`,
`src/identity.ts:94-108`) and no test-run label; the harness itself finds them by the managed+instance pair
(`harness.ts:141-156`). So a killed or broken mutation run that leaves the workspace container (the one M4 connects
to `otherNetwork`) prints "leftovers none" and `MUTATIONS CLOSED`. The run id is also taken from a log line that
global-setup prints only after setup succeeds (`global-setup.ts:46`, after `createSentinel` at :39), with no format
check, so a run that died in setup gives no id or an arbitrary string, and the check runs vacuously or interpolates
unvalidated text into a shell command.
Rule: A leftover check uses the same selectors as the code that removes the objects (run label OR managed+instance,
plus the network name), and a run id read from a log is matched against its generator's format (`^[0-9a-f]{8}$`,
exactly one per log) or the check stops instead of passing.

### 2026-11-10: The leftover check was carried into the clone rewrite without re-deriving its selector (#129, judge_design round 3, architecture)
Architecture confirms the security finding above independently. The round-3 rewrite of 5.1 replaced the whole restore
scheme but kept the step 5 leftover check from earlier rounds as it was. Nobody re-read who creates the objects the
I-network run leaves: helpers, peer and `otherNetwork` carry the run label, while the workspace container, volume and
instance network come from `src/identity.ts` `workspaceLabels`/`networkLabels`, which have none. The 5.1.3
killed-call branch ("re-run the baseline if a killed run still has objects") and 5.1.4 step 1 both take their
decision from that check, so they skip the very case they exist for.
Rule: When a procedure is rewritten, re-derive every check you keep from the code that creates and removes the objects
it watches (here `harness.ts` `listRunObjects`), and do not copy it over unchanged.

### 2026-11-10: 5.1.3 step 1 path guard is a string test, and the missing run id passes silently (#129, judge_design round 3, operations)
Dry run of the clone rewrite. 5.1.3 step 1 says `C` must "contain `services/workspace`"; the clone path string never
does (measured: `[[ $C == *services/workspace* ]]` false on `.../scratchpad/m129-clone-ZRrW04`, while
`$C/services/workspace` exists), so a literal run stops every mutation call; 5.1.4 step 2 already had the right form.
The run-id gap in the security entry above is measured, not only read: with a labelled container present,
`docker ps -a --filter label=<key>= -q` (empty value) prints nothing, so a log with no run line gives "leftovers none".
Rule: An existence guard is a path test (`-d <C>/services/workspace`), never "the string contains"; every value a
check is keyed on is shape-checked first (exactly one `[0-9a-f]{8}`) or the step stops.

### 2026-11-10: Prescribed a module header claiming "the only way" without grepping the other log lines (#121, judge_code, architecture)
Design 1.1 prescribed the log-fields.ts header "these four functions are the only way a field taken from [a thrown
value] reaches a log line". The coder wrote it faithfully (log-fields.ts:2-4). It is false in the same service: our
own classes' fields reach log lines directly at http/errors.ts:96 (`error.message`), reconcile.ts:109 (`error.file`,
`error.reason` of CourseReadError) and main.ts:30 (`error.message` of the config error). A reader auditing log
injection would trust the header and skip those three lines. The design's own section 2 even lists the
`${kind}: ${error.message}` branch as kept, so the claim contradicted the design it lives in.
Rule: Before prescribing an exclusivity comment ("the only way", "never", "every"), grep the codebase for the
counter-examples (here every `log.*(`/`console.*(` line that interpolates a property of a caught value) and scope the
sentence to what the grep proves.

### 2026-11-10: Operator view listed a starter refusal that cannot happen and missed the image build (#117)
Design 3 F8 said that after the fix a bad alias also gives "StarterRefusedError in starter.ts:112". That line wraps
only `lstatBelowRoot` of the lesson directory; no YAML is parsed on the starter path, so a YAML failure never
becomes `starter-invalid` (it is 500 `course-unreadable` through manager.ts:79 and mapError). The claim was copied
from the research without reading the call. The same table missed the one build-time consumer of `readCourse`,
`apps/web/scripts/export-course.ts` (Dockerfile:35): today an unresolved alias aborts the web image build with an
uncaught ReferenceError whose message prints the alias name, file text, into the build log.
Rule: The "what the operator sees" row is built from `git grep` of every caller of the changed function and of the
function above it (here `parseYamlFile` and `readCourse`), each call read, never from a caller list in the research.

### 2026-11-10: ADR text stated the alias limit as "100 aliases", dropping the research's "to one anchor" (#117, judge_design round 2, operations)
Design 6 dictated the ADR-0009 Consequences text "unknown anchor, or 100 aliases at the parser's default limit".
The research measured only one anchor with 100 aliases to it. yaml 2.9.1 checks `count * aliasCount > maxAliasCount`
per anchor (dist/nodes/Alias.js:61-67), so 120 aliases split over two scalar anchors (60 + 60) pass, and 30 aliases
(20 to an anchor that holds 10 aliases) fail. An author reading the ADR is misinformed in both directions.
Rule: When an ADR or reason text restates a measured limit, keep every condition the measurement had (here "to one
anchor"), or describe the mechanism, never the bare number.

### 2026-11-11: The merge follow-up told the tester to run ci.yml's commands verbatim, with no local rule for them (#106 merge of #149, judge_design round 1, operations)
Check 8 of the merge design says to run the `checks` job "as ci.yml runs them ... do not retype from older plans". At this
load (8 to 22 on 10 cores) a fresh plain `pnpm test` was red in 2 of 3 runs on the merged tree and in 2 of 2 web runs at
92cb2c0, always `lesson-markdown.test.tsx` with `Test timed out in 5000ms`. That is the pre-existing timeout #106 already
settled with rule R6-1 (`-- --testTimeout=60000`, any red is real), and the design dropped that rule. Check 10 has the same
problem: `check-append-only.sh` copied from ci.yml exits 1 at commit B, because it needs a PR merge commit and
`PR_HEAD_SHA`. Run at commit A it exits 0 against the wrong base.
Rule: When a design tells the tester to run CI's commands locally, run each one on the host at base first. Carry over any
local rule the task already has (timeouts, a simulated merge commit), or say why it no longer applies.

### 2026-11-16: Mutation row named a non-unique anchor and gates were left as placeholders (#107, judge_design round 1, operations)
T4 M1 said "add after `frameworkErrors,`" with a must-match-once replacement; the string also occurs in app.ts:8's import,
so the row stops on its first run. Gate 4.1 c) gave the age check as `<parse ...>` and 4.1 b) compared 13 lines by eye
with no red control.
Rule: every mutation row and gate in a design is a literal, runnable string that was run once at base (anchor match count
printed); every gate names its red control.

### 2026-11-16: A flaky-fix stability check with no base control and an unguarded load loop (#93)
Design 5 check 3 passes on "0/20 foreground failures" and "background counts >= 1". Each background iteration creates
its log before the run starts, so the count is >= 1 even when the suite never starts. On an idle host (load 2, old test
1084 ms) the old single test would also pass 20/20, so the check cannot tell the fix from no fix. In the judge's dry run
the same harness gave the old test 16/20 timeouts at load 28-44 and the new file 0/20 at load 7-36. Only that pair is
evidence. The loop also has no trap: after SIGTERM to the parent `bash -c`, the background loops kept running
(verified). The run takes 180-209 s, longer than the 120 s default Bash timeout, and `rm "$L/run"` is denied by
Claude Code's rm safety check. The plan also had no cleanup step for an 861 MB clone, and the mutations were prose on
a host with BSD sed.
Rule: A stability check for a flaky fix runs the old code under the same load, interleaved, and requires it to go red.
Every background load loop has an EXIT/INT/TERM trap, guarded `${L:?}` paths and a stated Bash timeout. Every
throwaway clone has a scripted cleanup step and every mutation an exact command.

### 2026-11-16: Derived web's deadline margin from a setup bound that skips half the pre-start path (#163, judge_design round 1, architecture)
Design 3.3/3.7 bounds setup "60 s from exec start to marker", then tells #165 that "before `started` web needs only its
inactivity limit" and that the R34-15 margin floor is 90 s per check. Between the request and the exec start, the runner
waits for the workspace lock, which an ensure can hold for up to 30 engine calls. It then makes five Docker calls, and each
is bounded only by a 30 s inactivity timeout (ADR-0010 item 8). Keepalives keep flowing the whole time, so web never aborts,
and nothing in the service ends that phase. The deciding phase after the stream ends ("8 polls of 250 ms") is also polls, not
wall-clock time, and each poll is a Docker call with the same 30 s cut. So the service can reach web's 30 s backstop, or
the run deadline, while it is alive and healthy. A grader that passed then lands as a counted `no-result`. The same design
also lists "framing error -> no-result" as a contract row, but its `CheckProcess.ended: Promise<void>` carries no reason,
so PR B cannot implement that row. And it amended ADR-0007 rule 3 and R34-4 for the service-held timer without changing
the two rule 3 sentences that still say "the runner's timer".
Rule: For every number a contract gives the other team (margin, backstop, "only X needed"), list every phase from request
to final line, and give each one a wall-clock bound that the service itself enforces. Check that the port interface has a
field for each row of the end table it promises. Grep the amended ADR for each old term ("runner's timer", "exec start")
and replace every hit.

### 2026-11-16: "Nothing outlives a check" written without trying the cleanup when the container cannot start an exec (#163)
Design revision 2 dictates ADR-0002 item 12 "Nothing outlives a check" and 6.3 "a slot is released only after its cleanup
finished (or failed), so a new check never reuses a uid whose processes may still run". The cleanup is itself an exec. A
grader (or learner code it starts) that fills the container's pids limit makes that exec fail to start (`docker exec`
exit 128, "unable to start container process ... Resource temporarily unavailable", judge_design ops N2 on both images), so
the uid's processes and its `/tmp` checks dir live until the container stops, the terminal cannot open either, and the
outcome is a bare `failed` next to a learner-planted name (exit 5, which the learner can force on every run and which wins
over exit 4). Residuals and the failure table missed it. The same design's mutation clone recipe (section 21) was never run:
`git apply` stops on an empty diff, and without a build of `@academy/lesson-schema` (exports only `dist/`) every test that
imports `identity.ts` or `lessons.ts` fails at import, so every mutation row's `TEST rc=1` is vacuous.
Rule: For every "after every end X happens" claim whose X is a Docker call, run it once with the container's pids limit
exhausted and once with the learner's own interference, and write the observed outcome into the contract. Run every
prescribed clone or setup command at base and check that one known-green test is green in it before prescribing it.

### 2026-11-16: Listed /tmp as a learner-controlled input but checked only fixed names, not ancestor lookups (#163, judge_design round 2, security)
Revision 3's 4.4 table lists every grader input from learner-controlled places, and its `/tmp` row says "no tool we know
loads code from a fixed `/tmp` name"; ADR-0002 item 12 tells grader authors only "graders use random names", and audit
19.2 (f) asks only about fixed names a grader itself uses. The design puts the checks dir directly in `/tmp`, so `/tmp`
is an ancestor of every grader file. Tools that resolve code or config by walking up from a file or cwd then reach a
fixed name in a learner-writable directory: Node's `node_modules` lookup (a bare import from a checks file tries
`/tmp/node_modules/<pkg>`), Node's package scope (`/tmp/package.json`), npm's project root and `.npmrc`, pytest's
rootdir and `conftest.py`. A random directory name does not help, because the walk goes through the parent. Git is
safe here only through its ownership check, and module 04's go calls only through `GOWORK=off`.
Rule: For every learner-writable directory in the input table, also ask "is it an ancestor of a grader file or cwd?"
and list each tool that walks up from a file or cwd, with a planted red control.

### 2026-11-16: ADR text dictated verbatim kept claims that the design's own tables and P5 contradict (#163, judge_design round 2, architecture)
Revision 3 rewrote the phase table (3.3) and the port (11.1) but did not re-read the ADR sentences dictated from the
older text. 3.8 and the ADR-0010 item 8 amendment say a check holds the lock "only from its container inspect to its exec
start", while 11.1's `startCheck` (called under the lock, 7) first runs `loadChecks` and `buildChecksTar`. ADR-0002 item 12
says "every other phase of a check has a wall-clock bound the service enforces", while 3.3 rows 1 and 7 have none. Item 12,
3.5, R6 and F27 say the failed cleanup is logged "with the exit code Docker reported", while P5 (run 3, both images) showed
the start refused with HTTP 500 and no exit code. S163-4 says the service ended every started check "by `timeoutSec`",
while 3.3 row 4 allows `timeoutSec + 5 s`. And 3.2 sends `service-stop` before `started`, which ADR-0007 rule 3's first
bullet ("before the grader started, every failure is ... `pre-start: <stage>`") contradicts, and no S163 item replaces it.
Rule: After changing a table, a port or a procedure result, grep every sentence the design dictates into an ADR for each
claim of span, "every", "only" and "with X", and check each one against the table row, the port and the measured output.

### 2026-11-16: Moved the slot-reuse guarantee onto the prelude kill and gave that line no test (#163, judge_design round 2, operations)
Revision 3 corrected 6.3 as round 1 asked: reuse of a slot after a crash (R3) or a cleanup that never started (R6) is safe
"because the next check's prelude kills every process of the uid" (decision 18). The prelude's `kill -9 -1 2>/dev/null` then
became load-bearing, but no I-c test and no M row exercises it: I-c7b and M13 cover only the prelude's `rm`, and P5's
`reuse` runs after a container restart that had already killed everything. The ops probe pk.sh (a leaker left by an
uncleaned check, then a second check in the same slot) gave `uid2000=0 terminal-saw-B=0` with the line and
`uid2000=2 terminal-saw-B=1` without it, on both images: the next check's `checks/` reaches the terminal. Only the
U-exec-check literal would go red, and a literal that restates the code is edited along with it.
Rule: When a revision makes a line the reason a guarantee holds, add in the same revision a behavioural test that starts
from the state the line exists for, and a mutation row that deletes the line, with its anchor counted in both script forms.

### 2026-11-17: Fixed a flagged ADR claim by scoping it, then re-added the counterexample in a new clause (#163, judge_design round 3, architecture)
Round 2 said ADR-0002 item 12's "every other phase has a wall-clock bound the service enforces" was false for 3.3 rows 1
and 7 (row 7: the cleanup's exec create and start are bounded only by docker-modem's inactivity). Revision 4 scoped the
sentence to "from the start of the response to the last line" and then appended "and so has the cleanup after it (30 s)",
which states the row 7 claim again: the 30 s cap covers only the polls after the start answered, and `terminate` (so the
slot release) waits for the create and start. The sweep row 2-12p marked it fixed against rows 7-8. The same pass left two
other ADR sentences false under item 12: ADR-0002 item 10's residual "Every process in that workspace runs as the same
uid and can read it" (9.1 checked the neighbouring sentence at :215-216 only), and S163-11's "The one exception before the
start", while rule 3's fourth bullet (run-deadline) and R34-14 (web-restart for every rowless check) are exceptions too.
Rule: When fixing a flagged sentence, re-check every clause added in the fix against the same counterexample row; and when
a decision changes who runs in the container, grep every ADR for sentences about "every process", "the same uid" and "the
one exception" before the sweep is called full.

### 2026-11-17: Gave the grader more read access than the learner but never asked where the learner's names point (#163, judge_design round 3, security)
Rule G (4.4, ADR-0002 item 12) lists every place a grader's tools take code or config from, and the 4.4 row "Learner files the
grader reads as data" says they matter only if executed (R1). Since the grader runs as uid 2000+slot it can read `$s`, which
uid 1000 cannot, and revision 4 made the target path fixed and published (`/workspace/.academy-grader/<uid>/checks`). uid 1000
can still name any path: `work` itself can be replaced by a symlink (`/workspace/home` is the learner's), and every file in
the tree can be one. The setup's `cd /workspace/home/work` runs after the checks are extracted, so a `work` symlink to
`$s/checks/reference` makes the reference the graded tree (`verify_ci.py:58` takes `Path.cwd().resolve()`); a
`routing.json` symlink into `checks/data` makes `verify_routing.py:60-65` print the key file's top-level keys under an
uncounted exit 3. A wrong slot guess is a free `exit 123`. The same pass called a check "no destination" for key copies in
ADR-0002 item 14, though its stdout is stored in `message` (ADR-0007 :270) and shown to the learner.
Rule: When a design gives one principal read access another lacks, list every path the weaker principal can name to the
stronger one (symlinks, cwd, arguments, config values) and say per path why it cannot point into the stronger one's private
places, with a planted red control. For every secret, list each channel that persists or displays a reader's output.

### 2026-11-17: Counted the array-form mutation anchors in quotes the repo's formatter never writes (#163, judge_design round 3, operations)
Design 13.3 lets the coder write both scripts as a template literal or as an array of lines and dictates array-form anchors
for M3 (`'  kill -9 -1 2>/dev/null',\n`) and M23 (`'kill -9 -1 2>/dev/null',`), copied from the round-2 ops note. The repo's
biome config has `quoteStyle: "double"` and CI runs `biome check .`, so a line with no quote inside it is written
`"kill -9 -1 2>/dev/null",`. Both scripts generated from 5.2/5.3, formatted by biome in a clone and appended to today's
spec.ts: M3 and M23 array anchors count 0 (double-quoted forms count 1); every other anchor counts 1 in both forms. The
tester would have stopped the mutation pass at `count=0`. 5 intro's "both hold them unchanged" is also false for the printf
line's `\n` (biome writes `"printf 'academy-check-started\\n'"`).
Rule: Count every dictated anchor against source text produced by the repo's own formatter (write the form, run the
formatter, then count), never against a hand-written form; if two forms are allowed, dictate one or give both anchors as
measured.

### 2026-11-17: Analysed cmdline readability for the key but kept "the grader's cmdline shows only the checks path" (#163, judge_design round 4, security)
Revision 4e added R8 and P11 because `/proc/<pid>/cmdline` is readable across uids, but applied that fact only to uid-1000
holders of the agent key. The other direction stayed as R2 and ADR-0002 item 12 residual (2) ("shows the checks path ...
published anyway"), and the new ADR-0001 Decision 5 note says `checks/` content reaches the browser only "as residuals (1) and
(7) state". uid 1000 reads the arguments of every process of the check's uid, and graders put grader material there:
`verify_pokayoke.py:363-371` passes `checks/data/late_fee_grid.json` points and the `statement_grid.json` invoices as argv to its
probe child (20 s), `verify_workspace.py:389` passes `behaviour.json` `inputs`, `verify_deps.py:198-200` the hidden dicts. A
terminal loop over `/proc/*/cmdline` shows them in the browser with no learner code involved. Item 12 gives graders no rule on
arguments, and audit 19.2 has no item, so a grader that passes an expected answer to its own helper would leak it silently.
Rule: When a design states that a channel is readable across uids, apply it in both directions and to every process of each
uid, and check each "except as residuals ..." note against that channel before calling the exception list complete.

### 2026-11-17: Added a clause to a prescribed one-line fix and checked it against one way of ending only (#163, judge_design round 5, architecture)
Round 4 architecture note 1 asked for one line on ADR-0010 Consequences :149: "a restart also loses every running check (item
14)". Revision 4f added "and its grader runs on as ADR-0002 item 12, residual 3, says". Residual 3 is the crash case. A graceful
restart (compose restart, SIGTERM) is the 3.5 row "service SIGTERM (compose stop, restart)", sweep row 10-14g1 and 6.2: every live
check gets `service-stop` and its cleanup exec is created and started, so the grader is killed. Sweep row 10-C searched only
web's crash backstops. The same pass wrote an exception list from 4.4's new channel table and dropped one of its rows: item 12's
new bullet and R2 name abstract `AF_UNIX` names as reachable by uid 1000, and the bullet's exception lets a grader serve
learner-code material there, but residual (2), the ADR-0001 Decision 5 note and S163-12 name only "an argument or ... a
loopback port". Sweep row 0001:22 says it walked every row of that table and found "no other".
Rule: When a fix adds a clause, check that clause against every way the thing ends: graceful stop, crash, caller close. When
an exception list is derived from a table, tick each table row "reachable" against the list and name the row in the sweep.

### 2026-11-17: Dropped a check in one section and left it as a step and a guard in two others (#163, judge_design round 5, operations)
Round 4 operations note 1 showed 13.2's hook-time check could never fire. Revision 4f dropped it in 13.2, section 2, decision 27
and 19.3, and 13.2 now says "Revision 4c's hook-time check is therefore dropped: it could not fire". Section 11's step A8 still
ends "the tester reports the new file's hook time (13.2)", and section 14's F44 still names "the tester measures the hook time
(13.2)" as its mitigation and "A8's measured hook time" as its test. A tester following A8 has no defined measurement, and F44
claims a guard that the same design calls unfireable. The 4f change list touched only the sections the judge named; nobody
grepped the design for the other places the check was referenced.
Rule: When a revision drops or renames a check, grep the whole design for its name and every phrase that cites it (steps,
failure modes, decisions, issue texts) and change each hit in the same pass; list the hits in the change note.

### 2026-11-17: Listed argv members by one grep form and gave the audit a red control one named member cannot trip (#163, judge_design round 5, security)
Revision 4f listed today's "grader material in arguments" with a Grep for `json.dumps(...)]` ("finds exactly these three") and
gave audit 19.2 (l) one argv red control: a marker in the audit's copy of `checks/data`, then "Today the count is above 0 for
the three graders above". `verify_deps.py:198` makes its hidden dicts from `random.Random(seed ^ 0x5EED)` in code, and no
`checks/data` value goes into its argv, so that control reads 0 for verify_deps before any fix. The same grep missed that every
module 02 `run_child` (`grader_runtime.py:245`, three copies, used by the probe and by `run_suite`) puts checks/ source
(`PROBE`, `SUITE_BOOTSTRAP`) and the record nonce into argv, and module 03's `run_reporting_child` (`orchestra_runtime.py:205`)
puts its nonce there. Each of those is a learner-code process, so it falls under residual (1). But the 4.4 row, section 2 and the
audit's member list are incomplete, and the control cannot see material that comes from grader code or from a generator.
Rule: Find the members of a channel class by its mechanism (every process-start call and the argv it builds), not by the form
of one argument. Every red control the design calls "present today" gets traced to the source of that member's material
before the sentence is written.

### 2026-11-17: Narrowed one ADR sentence with a correct condition and left its siblings stating the broader universal (#163, judge_design round 6, architecture)
Revision 4g wrote the ADR-0010 Consequences bullet as "a graceful one with `service-stop` and, when the check's exec had
started, its cleanup", because 6.2 `stopAll` also reaches checks still preparing, and ADR-0002 item 12 "Cleanup" starts a
cleanup only for an exec Docker started. The same amendment's item 14 text still says the broader thing: 3.5's SIGTERM row
"every live check: `end service-stop`, response ended, cleanup exec created and started", the idle stop and web-disconnect
rows "then the cleanup" and "the cleanup", 3.3 row 9 "in any phase ... then row 7", row 7 "the cleanup after any end", 3.6
"start the cleanup"; and ADR-0007 S163-9 says SIGTERM "starts the cleanup of each" running check, which S163-11 says may be
before `started`. Sweep row 10-C lists the 3.5 SIGTERM row, 10-14g1 and S163-9 as "checked against", and its own text says
both "stopAll ... calls terminate, which creates and starts the cleanup exec" for every live check and "a check whose exec
Docker had not started has no cleanup". 10-14g1 stays "consistent". The ADR text then contradicts itself inside one amendment.
Rule: When a fix adds a condition to one sentence because a premise is narrower than it said, grep every sentence in the same
ADR texts that states the same premise (here: "cleanup" after an end or a stop), give each the same condition or a pointer, and
re-verdict their sweep rows in the same pass.

### 2026-11-17: The audit issue's helper cleanup was written, not run, and dropped the no-load rule (#163, judge_design round 6, operations)
Revision 4g moved the audit controls into #187 with the preamble "runs under `timeout <seconds>` inside a shell with
`trap 'kill 0' EXIT` ... after each control, `pgrep -u 1000 -f audit-` prints nothing". Measured in a `t163-` container of
`academy-workspace:dev` (dash) as uid 1000: `timeout --foreground 2 sh -c "trap 'kill 0' EXIT; sleep 300 & ..."` leaves the
`sleep 300` (count 1); `EXIT INT TERM` leaves 0. Plain GNU `timeout` hides it by signalling its own group; busybox `timeout`
(node alpine) leaves 1 with `EXIT` alone. The emptiness check, run the usual way (`docker exec ... sh -c 'pgrep -u 1000 -f
audit-'`), counts its own `sh` (1), and on the macOS host it can never be non-empty. The issue also carries no part of the
machine's no-synthetic-load rule (at most 4 helpers at once, no fills), while it tells the auditor to tighten 50 ms polls to
10 ms; the #163 constraints file that holds the rule does not travel with the issue.
Rule: A cleanup or "nothing left" guard that a text dictates is run once before sending, with a child it must end and in the
shells the target images use (dash, busybox), and its emptiness check is shown non-empty while a helper runs; a moved
procedure carries the host-load limits it needs in its own text.

### 2026-11-17: An audit control attributed sockets as a root with no capabilities, and dropped what it could not attribute (#163, judge_design round 7, security)
The revised #187 control 4 (plans/163-audit-issue-body-v2.md:290-293) tells the auditor to match each new abstract
`AF_UNIX` name's inode, "as root through `docker exec -u 0`", against the `socket:[<inode>]` links in `/proc/<pid>/fd` of
slot-uid processes, and says "Only names whose owner is the slot uid count". The workspace container has `CapDrop ALL`
(spec.ts:94), and a `docker exec` without `--privileged` gets the container's capabilities, so that root has none. Reading
another uid's `/proc/<pid>/fd` is gated like `environ` (proc(5): a PTRACE_MODE_READ_FSCREDS check; the directory is 0500 of
the process's uid): uid 0 against uid 2000 with no CAP_SYS_PTRACE is refused, which is the same mechanism the design itself
cites for the environ denial (ADR-0002 item 14 text, run 4b P9). So no name gets an owner, and the stated rule then counts
none: the only dynamic check of the abstract-name channel passes every grader, and it has no known red member to expose that.
Rule: A control step that needs privilege is checked against the container's real capability set (CapDrop, no-new-privileges)
before it is dictated, and an attribution step fails closed: whatever it cannot attribute counts as a hit, never as clean.

### 2026-11-17: Classed a sentence as a pointer because it named the source, while its other clause restated the leftovers' fate (#163, judge_design round 7, architecture)
Revision 4h made ADR-0002 item 12 "Cleanup" the one text on what outlives a check, including where leftovers go ("leftover
files stay in the scratch ... until the slot's next check empties it or the workspace is deleted"). Design 4.1 (:453-455)
was rewritten in the same revision as "its files removed by the cleanup of ADR-0002 item 12 "Cleanup", with whatever that
leaves removed by the slot's next start, whose prelude empties `$s`", and `cleanup-hits.md` classed it POINTER ("the prelude
is not the cleanup"). The second clause is a statement of what happens to what the cleanup leaves, and it is false for
residual 4 of the same bullet: an entry learner code made undeletable survives the cleanup (exit 5, P1u) and the next start's
prelude cannot remove it either (exit 119), so it stays until `DELETE W`. Siblings say the same narrower thing: R3 (:538-539)
and 5.3 "When the cleanup cannot run" (:916-917) "empties `$s`", F27 (:1898) "kills the leftovers and empties `$s` once it
can"; only 6.3's "Why a slot may be reused" adds "and refuses to start when it cannot empty it".
Rule: A hit is a POINTER only if every clause of the sentence is the pointer; a clause that names the source and then says
what happens to the leftovers anyway is a restatement, and each such clause is tried against every residual of the source.

### 2026-11-17: Gave the #187 helpers an exact command form whose output every specified ending discards (#163, judge_design round 8, operations)
The #187 v3 body fixes each helper as "one `python3 -I .../audit-*.py` process run under `timeout <seconds>`" and says
`audit-fdmap` "prints `inode pid` pairs on its stdout, which the host keeps, and it ends with the check's cleanup ... or by
its own timeout". Every ending the text gives a helper is a signal (the cleanup's SIGKILL, `timeout`'s SIGTERM, the trap's
`kill 0`), and Python block-buffers stdout on a pipe and does not flush on either signal. Measured in academy-workspace:dev:
`audit-fdmap` as written delivered 0 lines to the host after the cleanup, the same loop with a flush 2 (`<inode> 171`,
`denied 172`); a uid-1000 helper in the trap shell ended by `timeout 2` delivered nothing, with `-u` its line. The red run 1
("held by the slot uid") then shows every name unattributed, and the poll of controls 1 to 3 shows 0, which the text tells the
auditor to answer with a tighter poll. The same text counts "control 4 has two" helpers and concludes "a run with controls 1
to 5 stays at 4", while it also says each slot uid with a process needs its own `audit-fdmap`: with two checks the run is 5.
Rule: When a text fixes a helper's command line, run that exact line through each ending the text gives it and check what the
host received; and recount a load budget for every configuration the same text allows, not only the default one.

### 2026-11-17: Hid a probe behind one exit code while the two paths fork a different number of processes (#163, judge_design round 9, security)
Design 5.2 gives every work-dir refusal exit 123 "on purpose", so that `work -> $s/checks/<name>` does not tell the learner
whether `<name>` exists (section 1: "the refusal probes nothing"; 4.5: "the outcome tells the learner nothing about what exists
in `$s`"). The line is `cd -P ... && [ "$(pwd -P)" = ... ] || exit 123`: the command substitution forks a uid-N subshell only
when `cd -P` succeeded, and 5.3 of the same design says such subshells are uid-N processes with their own pid. uid 1000 can
see them (process listings and Uid lines are readable across uids, section 2) and can count pids allocated in the container's
pid namespace around each attempt, deterministically, with unlimited uncounted retries. So the exit code is one, but the
process count still answers "does this directory exist in the checks copy".
Rule: When a design merges outcomes into one code to close a probe, list every observable that differs between the merged
paths (forks, pids, process names, timing, files touched), not only the exit code, and remove or name each one.

### 2026-11-17: Shutdown ends the checks the runner knows, and a request already in its course read starts one after (#163, judge_design round 9, architecture)
Design 6.2 runs `checks.stopAll()` and then `app.close()`, and says "every check response is ended before `app.close()`, so
Fastify's `forceCloseConnections: "idle"` has no open stream to wait for". The route reads the course before it calls
`runner.run` (3.1, phase 1), and 6.3 has no row for `run` after `stopAll`. A request whose course read is awaiting at SIGTERM
resumes after `stopAll`, and Fastify 5.12.7's close only routes new requests to 503 (`router.closeRoutes()`); a handler in
flight goes on. So that check takes a slot, starts and sends `started`; its open stream holds `app.close()` until compose's
SIGKILL, and web sees the stream end after `started`: a counted `no-result` caused by a graceful restart. That breaks the
ADR texts the same design dictates (ADR-0010 Consequences "a graceful one with `service-stop`", S163-9 "it ends every
running check with `service-stop`", the 3.5 SIGTERM row).
Rule: For every "stop all X, then close" shutdown, walk the X that arrive after the stop: an in-flight request that has not
reached the component yet. Give the component a closed state that refuses or ends them, and test it.

### 2026-11-17: Removed the one observable the judge measured and left the path walk that touches learner files (#163, judge_design round 10, security)
Revision 4j answered the round 9 pid probe by swapping `"$(pwd -P)"` for `"$PWD"` and measured pids only. The round 9 rule
listed "files touched" among the observables. The setup still resolves the learner's `work` link as the slot uid after the tar
has filled `$s/checks`. A link target `/workspace/.academy-grader/<uid>/checks/<name>/../../../../home/L` reaches the
learner's own symlink `L` only when `<name>` is a directory in the checks copy, and following a symlink updates its atime
(Linux `pick_link` -> `touch_atime`, under the default `relatime`). uid 1000 reads that atime with `lstat`, so each uncounted
exit 123 still answers "does this directory exist in the checks copy", with either form of the line.
Rule: To close a probe through a learner-named path, order the script so the path is resolved before any grader material
exists where the slot uid can reach it, instead of removing the observables one by one.

### 2026-11-17: Replaced "terminate" with a list of in-flight cases and left out the awaits of the runner's own rows (#163, judge_design round 10, architecture)
Revision 4j split the 6.3 row "preparing or running | `onStopping` / `stopAll` | terminate" into a preparing row that lists
the in-flight cases (checks read, lock task, `startCheck` in flight, "a running setup"), and 6.4 claimed every member of the
class "awaits, then acts after a stop began". Two states of the runner's own table await Docker calls while holding a live
`CheckProcess` and terminate only after those calls answer: "setup resolves not-started" (one `exitStatus()`, then
`isContainerRunning`, then "send the end ...; terminate") and "deciding" (its `stopAll` row says only "`service-stop` wins").
A stop in either window sends the end, and when the await resumes the row "ended | anything | ignored" drops its terminate.
After `stopAll` the container keeps running, so a setup that ended `socket-error`, `framing` or `stdin-failed` (whose shell
may go on to exec the grader) or a grader that closed its stdout and runs on is never cleaned, against ADR-0002 item 12
"Cleanup" ("a not-started after that answer, a service stop"). 6.4 marked "deciding" as "none". The same pass fixed the poll
timer of `terminate({ wait: true })` as "the poll's timer is unref'd" without naming its 30 s cap, which a fake-timer-friendly
implementation writes as a second `setTimeout`.
Rule: When a stop row lists the cases in flight, derive the list from every row of the same table whose action follows an
await (a pending call holds the process too), or state it as one rule over the object ("any `CheckProcess` without a
terminate gets one"); and name every timer of a component a shutdown must not wait for, not one of them.

### 2026-11-17: Justified "no test" for the unref'd cleanup poll with a claim nobody ran, and named a test after a case it contradicts (#163, judge_design round 10, operations)
Revision 4j fixes F45 with "the poll's timer is unref'd" and says no test pins it because "no unit test here observes" when a
process under SIGTERM can exit. Vitest 5.0.5's fake timers return handles whose `hasRef()` tracks `unref()`: a spy on
`setTimeout` during `terminate({ wait: true })` with an exec that stays `Running` asserts every handle has `hasRef() === false`,
and the same test goes red when the call is removed (run in the scratchpad, 1 passed / 1 failed). Measured with dockerode 5.0.1
against a fake daemon that always answers `Running: true`: an unref'd poll lets the process exit 14 ms after the loop drains, a
referenced poll holds it 30,123 ms, and an unref'd poll beside a referenced 30 s cap timer holds it 30,001 ms. So the fix holds
only for one implementation shape, and nothing would catch the other. The same revision names the PR B test "stopAll while
preparing starts no exec" (12, 19.1 Done list and body), while its third case, a `startCheck` in flight, lets the check exec
start and then starts a cleanup exec through `terminate({ wait: false })`.
Rule: Before writing "no test can observe X", try the cheapest observer (a fake-timer handle, a spy, a child process) and
record what was run; and a test name dictated by a design must be true of every case listed under it.

### 2026-11-17: Stated rule T over every await and end, then listed the test pairs by hand and left out pairs F46 itself names (#163, judge_design round 11, architecture)
Revision 4k's rule T (6.3) is universal, but its acceptance test (12, 19.1 "one parametrised test over every pair of await
state and end that can meet") was a hand-written list. It leaves out the caller's close in the setup not-started window
(awaiting `exitStatus()` and `isContainerRunning()`), although F46 names exactly that end and the 6.3 close row still reads
"internal `aborted` (logged only)", so a build that keeps that row passes every listed case and never terminates a setup that
ended `stdin-failed`. It also leaves out deciding while awaiting `isContainerRunning()` (named in 6.4 and F46), `ended`
`socket-error`, the terminating state against `stopAll` / `onStopping` / close (no second terminate), the natural ends
(setup not-started after both answers, decided exit, `no-result`, `container-ended`), and point 4 for the checks read and the
lock wait against the caller's close and `onStopping` (only `stopAll` and the start timer are tested there). And 6.2 still
says `stopAll` gives "every `CheckProcess` it holds" a `{ wait: false }` terminate, while rule T says the runner holds one
until its terminate resolves and point 3 says a call under way is left as it is: followed literally, 6.2 makes two calls.
Rule: When a rule is stated over a product (await states x ends), write the product as a matrix in the design, mark each cell
"can meet" with the code line that proves it or "cannot" with the reason, derive the test cases from the cells, and grep every
sibling section for a sentence that restates the rule with a wider or narrower quantifier.

### 2026-11-17: Copied a Done line that promises "every CleanupKind mapping" without checking the test table, after the split moved the only wait-false test out (#163, judge_design round 12, architecture)
Revision 4l copies the posted #163 Done line into section 0 ("U-runtime-check (including ... every `CleanupKind` mapping, ...)")
and says 13.1 to 13.4 need no change. The 13.1 U-runtime-check row has cases for clean, processes-left, files-left,
processes-and-files-left, no-proc, not-started (128 and start 500), killed, unexpected-exit, container-stopped (create 409,
inspect 404) and timed-out, but none for `docker-error` (5.3 rows 994-995) or `cleanup-started` (5.3 row 996, `terminate({ wait:
false })`). Before the split, `wait: false` was exercised only through PR B's `stopAll` integration test, which moved to #196, so
PR A now ships the shutdown form of `terminate` with no test at all, while the 4l 9.1 evidence insert cites that same form as
PR A's evidence for ADR-0002 item 12 "Cleanup"'s shutdown sentence.
Rule: When a scope split moves tests out, list every code path the remaining PR still builds and name the test left for each;
and when copying a Done line that says "every X", count X's members in the type or table and check each has a named case.

### 2026-11-17: Moved a security obligation to an issue body "that already lists it" without reading that body (#163, judge_design round 13, security)
Revision 4m's Q5 planner note (design :2496) says that with the A1/A2 split "the obligations from #34, the round 11 acceptance
items and the ADR texts move to the A2 issue, whose body (19.3) already lists them", and that A1 then closes #163 on a Done line
narrowed to A1. The 19.3 body (:2533-2560) lists the ADR texts and the A2 tests, but no obligation: not ADR-0007 item 5 (the
`checks/` confidentiality obligation that [E3] rewrites in the same revision, with its I-c2/I-c4/I-c7/I-c7b/I-c8 mapping and its
"completed only with #187 item k" link), not R34-4, not the content-contract and ADR-0010 obligations, and not the round 11
acceptance items. Grep "bligation" in the design: three hits, none in 19.3. Followed as written, the split closes #163 and files
A2 with no issue owning the security obligation the coverage pass just narrowed. coverage.md's Q3 row did not catch it,
because it checked 19.3's Done items and never the claim that 19.3 carries the obligations.
Rule: A sentence that moves an item to another text ("already lists them") is a claim to check with Grep against that text, item
by item, in the same revision; a security obligation that changes issue goes into the receiving body verbatim.

### 2026-11-17: Coverage cases dictated a fault the transport cannot produce, and absences observed with no barrier (#163, judge_design round 13, architecture)
Revision 4m's coverage pass gave every member a named test, but did not check that each dictated construction produces its
member. RC14's `socket-error` input is "the fake daemon first reads the checks tar up to the client's half-close ... or it
destroys the connection". The fake daemon listens on a Unix socket (`exec.test.ts:104-166`); a peer that closes an AF_UNIX
stream socket with an empty receive queue gives the other end a clean EOF, not an error (Linux sets `ECONNRESET` on the peer
only when unread data is queued), so the hijacked attach stream emits `end`, a correct `CheckProcess` reports
`ended-before-marker`, and the case is red against correct code. RC1 ("no exec inspect"), RC5 ("no further inspect") and RC9
("249 ms leaves no inspect recorded") assert that a timer-fired HTTP request has not reached the fake daemon right after
`advanceTimersByTimeAsync`, which yields only one native `setTimeout(0)` per fired timer: a request that a mutated poll did send
may still be in flight, so a shorter poll period or a wait-false form that polls can stay green. coverage.md marked all three
"Now: RCn" without a negative run.
Rule: For every dictated test input, name the mechanism that produces the member on the real transport of the test (Unix
socket, TCP, fake timers) and check it in the library or kernel source; assert an absence only through a synchronous
observable (a spy on the timer call and its delay) or after an explicit barrier, and say which mutation makes the case red.

### 2026-11-17: Fake-clock tests dictated without a negative run against the mutants they claim to catch (#163, judge_design round 13, operations)
Operations measured the round 13 class above in a scratch clone with the repo's `DockerEngine` and a Unix-socket fake daemon
(vitest 5.0.5, default fake timers). RC1 as written stayed green 20/20 on a wait-false form that polls and 20/20 on one that
resolves once the create answered, because the "not settled after 1 s" check runs before the create's answer has crossed the
socket. RC9 as written stayed green 10/10 on a 100 ms period and on a first poll at 0 ms. With a real-I/O barrier (await the
daemon's record of the held start before the 1 s check; a real 50-100 ms wait after each fake advance before an absence is
read) each mutant went red 20/20 or 10/10 and the faithful form stayed green. RC14's destroy after the half-close gave
`end,close` and no `error` on macOS (Node 22.23.1) and in node:22.23.4-alpine; `resetAndDestroy()` throws
`ERR_INVALID_HANDLE_TYPE` on a Unix socket. The design said "Red when ..." for RC1 without having run it.
Rule: A dictated test that says "red when X" is run once against X before the design ships it, in the test's own transport and
timer mode, and the design states the barrier that makes each absence or not-settled assertion observable.

### 2026-11-17: Recorded a label-mismatch member as covered by tests that never run that code, and left the mismatch input unpinned (#163, judge_design round 14, security)
Revision 4n's RC11 (13.1) and coverage.md T13 say the volume label path of `startCheck` (`runtime.ts:196-197`, `#checkedObjects`)
is "covered by `adopt.test.ts:121`, `objects.int.test.ts:83-170`". Those tests call `createOrAdoptContainer`, `ensureNetwork`
and `ensureVolume` in `objects.ts`; none of them calls `#checkedObjects`, and none calls `startCheck`. The only test of
`runtime.ts:196-197` is `runtime-stop.int.test.ts:164-182` (ensureRunning, stop, remove), still not `startCheck`. The citation came
from the round 13 security note and was copied without opening the files. RC11's requirement also says only "a container whose
labels do not match": an input with no labels or another instance is refused by a weaker check (`isOwnManaged`, a valid-label
parse), so the case stays green on a `startCheck` that would exec in another user's container of this instance, the corner the
check exists for (`labelsMatchKey` compares userId, courseId, lessonId).
Rule: Before writing "covered by <test>", open the test and confirm it calls the function under test on the path named; a
mismatch case uses the input where the right check and the nearest weaker one diverge (another key of the same instance).

### 2026-11-17: Left a known contradiction between 11.1 and 5.3 to the planner instead of deciding it (#163, judge_design round 14, operations)
Revision 4n's note found that 11.1 maps "any other `DockerApiError`" at the cleanup start to `not-started` and sets `httpStatus`
to its `statusCode`, while 5.3 maps "any other Docker error (no status: socket, timeout, bad response)" to `docker-error` with
none / none, and that `classifyDockerError` builds `DockerApiError` with `statusCode` 0 for an error with no status
(`classify.ts:21-26`). It then left the choice to the planner. Measured: a fake daemon that answers the detached start with bytes
that are not HTTP makes `startDetachedExec` reject with `DockerApiError(0)`, and the stub that follows 11.1 literally resolves
`{ kind: "not-started", exitCode: null, httpStatus: 0 }`; the same rule gives `docker-error` with `httpStatus` 0 at the create and
the inspect. The result and #196's log line then say Docker refused the cleanup with HTTP 0, when the cleanup's state is unknown,
and no case pins either reading.
Rule: A contradiction between two sections that the design itself finds is decided in the design, with a case that pins it;
`statusCode` 0 is "no status" wherever a result or a log carries an HTTP status.

### 2026-11-16: Load control with a pass rule that no-fix passes 25 % of the time, and a TERM trap that orphans vitest's worker (#160, judge_design round 1, operations)
6.5 passed on "old red-resize >= 1, new 0" over 40 pairs. If the fix did nothing, both sides share one p, and
(1-(1-p)^40)(1-p)^40 peaks at 0.25 (p about 1/58), so the rule cannot tell the fix from no fix; only old >= 5 vs new 0
(Fisher one-sided 0.027) is evidence, and p = 1/12 gives 3.3 old reds expected. The classifier counted any 15000 ms
waitFor timeout as the stale-size defect, so a slow shell or a 2 s hold release under load would both send the coder
back. The INT/TERM trap killed only the vitest main process: vitest 5.0.5 exits on SIGTERM without the global teardown
and its fork worker is reparented to PID 1 and runs the test body to the end (verified with a 20 s test). 6.6 did not
list test-run volumes or networks, so the run's sentinel volume stays unreported.
Rule: A load control's pass rule is a stated significance threshold on old vs new counts, with N chosen from p to
reach it. Each red class the tester can see gets its own label and owner. A trap that stops a test runner kills its
whole process group and waits for it; the leftover check lists every object kind the harness labels.

### 2026-11-16: Hog lifetime justified by a run length the calibration contradicts, and no time budget on a shared VM (#160, judge_design round 2, operations)
6.5 says `sleep 10800` "caps the hog at 3 h, above the longest allowed run (N <= 100 pairs)". The calibration at
HOG_LOOPS=96 measured 11-67 s per run, mean 28.2 s but 55.8 s over runs 1-13 while other sessions loaded the host.
At that rate 94 pairs take about 2.9 h and 100 pairs at the 67 s maximum about 3.7 h, so the hog can expire near the
end, `LOAD LOST` voids the batch, and the rule says "rerun": several hours of a 96-loop hog on a VM that also runs
the owner's `academy` stack and other sessions' suites, with nothing bounding the total.
Rule: Size every lifetime cap and duration claim from the measured maximum, not the mean, and give a long load run a
wall-clock budget that stops cleanly and keeps the completed interleaved pairs instead of voiding them.

### 2026-11-16: Hard load limit enforced in code for the loop count only, not for the time budget or the host-load gate (#160, judge_design round 4, security)
The round-4 hard limit has two parts: at most 4 generators, and a total budget well under 30 minutes. r160-load.sh
refuses HOG_LOOPS outside 1-4 before it creates anything. It takes any digits for BUDGET_S, and the hog's lifetime is
BUDGET_S + 120. So `BUDGET_S=7200`, the round-3 default and still in that round's run lines, starts a 2 h hog with no
refusal. HOST_LOAD_MAX is the same: "never with a raised HOST_LOAD_MAX" is only in the prose of 6.7.2 step 7, and
`HOST_LOAD_MAX=999` turns off the host gate that exists because of the incident. The limit held only for as long as
everyone typed the documented values.
Rule: When a hard limit comes from an incident, every knob that can exceed it (count, duration, gate threshold) gets a
refusal in the script before anything is created, and the dry run includes one refusal per knob.

### 2026-11-16: A "strong proof" rule with 3 runs per side that a non-fix passes 11-30% of the time (#157, judge_design round 1, architecture)
Design 5.4 calls starter-walk "fixed, base red and new green" when the old file times out in >= 1 of 3 full-suite runs
and the new file in 0 of 3. #106 saw this timeout in about 1 of 3 base runs. At a base rate of 1/3 a change that does
not touch the cause passes that rule with P = (1 - (2/3)^3) * (2/3)^3 = 0.21, at 1/2 with 0.11. The design's own
failure-mode row ("the 5000 ms timeout has a cause batching does not touch") is exactly that change: 5.9 would show the
duration drop and 5.4 would then print "fixed" by chance. The same design did the power math for L-AC6 (P(old = 0)
about 4e-5) but not here. fullsuite.sh also runs old before new in every round, while interleave.sh alternates.
Rule: A red-base/green-new rule states the chance that a non-fix passes it at the observed base rate (one-sided
Fisher: C(n_old, k)/C(n_old + n_new, k) when new is 0/n_new) and claims "fixed" only at <= 0.05, extending rounds up to
a stated cap first; old and new alternate order across rounds.

### 2026-11-16: Harness steps never run once: zsh modifier, no build, wrong calibration count, blocked poll (#157, judge_design round 1, operations)
The operations judge ran section 5 in a throwaway clone. 5.3 step 2 stops at once in the tester's zsh:
`"$BASE:apps/..."` and `"$BASE:services/..."` are read as zsh `:a`/`:s` modifiers (`git show` gets
`<W>/3c5ef63pps/web/...`). 5.3.3 runs the walk calibration in a fresh clone before anything is built, so the file
fails to import `@academy/lesson-schema/schema` and detect prints 0, a STOP. After a deps build (2.5 s) the
calibration prints `failed=2 timedOut=2`, not the `timedOut=1` the step requires, because a timed-out walk test gets
a second FAIL block from its afterEach (ENOTEMPTY, the write loop keeps going) and the 10-line window runs into the
next block. That is a second STOP. The 5.0 poll `sleep 60; ls` is blocked by Claude Code. Each walk timeout also leaves
a `$TMPDIR/wks-walk-*` dir that no cleanup step removes.
Rule: A design that hands the tester scripts has each command run once as written, in the tester's shell (zsh:
`${VAR}:path`), from a fresh clone (install and build), with each calibration's printed value copied from that run.
Waits use run_in_background notifications, not foreground sleep.

### 2026-11-16: The stop red control finishes before the tester can send the stop, and the stall rule has no trigger (#157, judge_design round 2, operations)
Dry run of round 2 in a fresh clone. 5.3 step 5 starts `interleave.sh stopcheck 3 4` on starter-walk.test.ts: 10 s warm-up
plus six runs of 1-2 s, so the harness exited on its own about 18 s after start (uptime 3.9-4.4). The kill sent right after
the GROUP line printed `kill -<pgid> failed: no such process`, and both pass conditions (`pgrep -x yes` = 0, output ends with
`HARNESS_EXIT`) still held, because a natural exit satisfies them. So the check that decides group stop vs fallback for every
later run can pass without stopping anything. With 100 rounds the same kill stopped yes, pnpm and vitest within 0.5 s.
Separately, 5.0 and 5.2 tell the tester to wait for the completion notification and to stop a run with no new line for
15 minutes, but give no command that waits: a hung run sends no notification, and nothing makes the tester look at the clock.
Rule: A stop red control runs long enough that the stop lands mid-run (rounds sized from a measured per-run time), and its
pass condition must be false on a natural exit (kill rc 0, `rc=143`, no `.done`, fewer run lines than planned). Every wait on
a background run is a literal bounded command that also checks the stall rule.

### 2026-11-16: A load-based stability plan for a shared host, sized as if the machine were idle (#157)
Every #157 design round prescribed +40 `yes` (and full-suite loops) as the load for base controls, on a 10-core
laptop shared with up to eight other sessions. Host load reached about 360 and another app crashed; the runs
measured other sessions' spikes rather than the change, and the plan stopped three times on host noise. The one
control that gave a clean answer, the forced-yield `performance.now` mock for AC6, needed no load at all.
Rule: A stability plan prefers deterministic controls (fake timers, a mocked clock, an injected per-call delay that
makes the old code exceed the timeout and leaves the new code under it). Synthetic load is a last resort: at most 4
generators, trapped, a per-run timeout, `pgrep -x yes` empty after each run, and the plan states why no
deterministic control exists.

### 2026-11-16: A catch-all flag taker that focuses on stale flags, with a comment claiming it never does (#95, judge_design round 1, architecture)
Design 1.1 `FocusOnAnyRetry` focuses the not-found h1 whenever `takeAnyRetryFocus()` finds any flag. D1 says a pending
flag is either from the retry this page replaced or "stale from an interrupted refresh; in both cases clearing it is
right", but the code focuses in both cases, not only clears. Section 8 then accepts the stale case as "pre-existing for
every FocusOnMount", which is false for this page: today not-found never moves focus, after #95 every stale flag of any
id (a refresh superseded by a navigation; a lesson text retry that ended on the lesson course error, flag = panel id)
moves focus to the h1 on the next ordinary not-found arrival, against AC9 "otherwise focus does not move". The dictated
not-found header "The h1 takes focus only after a retry this page replaced" is therefore false, and no test or mutation
row covers the case. A cheap fix exists: store the pathname with the flag in `retry()` and let the not-found taker
clear always but focus only when the pathname still matches.
Rule: When widening a one-id taker to "any id", enumerate every path that leaves the flag stale and decide focus and
clear separately for each; an exclusivity claim in a dictated comment needs a test for the counter-example.

### 2026-11-16: Scratch-clone procedure leaks its clone on an early guard and its cleanup guard passes a dot-dot path (#95, judge_design round 1, operations)
Design 6.3 prints `CLONE $C` only after the per-file guards, so the dry-run's `GUARD FAILED missing ... not-found.test.tsx`
left a full clone in the scratchpad with no path printed. 6.4 runs the cleanup only after `RED TREE READY`, never sets
`C`, and its `case "$C" in "$S"/m95-clone-*)` guard accepted `$S/m95-clone-X/../../outside` (case `*` matches `/` and
`..`), echoed its refusal with exit 0, and did nothing silently when `repo/apps/web` was missing.
Rule: A scratch procedure prints its scratch path right after creating it, runs its cleanup on every exit path, rejects
`..` and exits non-zero on refusal; dry-run the cleanup with a dot-dot path and an early guard failure.

### 2026-11-16: Dictated comment states a URL-timing guarantee that back/forward breaks (#95, judge_design round 2, architecture)
Design 1.1 dictates the comment over `isSetOnShownPage`: "Next writes the new URL in an insertion effect of the commit
that shows the route (app-router.js HistoryUpdater), so the pathname here is the one of the view now mounted", and
section 0 states the same as a fact. On a back/forward press the browser changes `window.location` before `popstate`
fires; Next then dispatches ACTION_RESTORE in a transition (`app-router.js` handlePopState/traverse) and commits later,
and HistoryUpdater can even skip its write (`hasMissedTraversal`). Between the two, the old view is mounted under the
new pathname. The rule still fails closed there (a taker sees a foreign pathname and drops), but the comment would ship
false, and 1.4 lists back/forward under E4 itself.
Rule: Before dictating a comment that says when the browser URL changes, check every way the URL can change (Next
navigation, refresh, history.replaceState from app code, popstate), and qualify the claim for the ones that do not go
through the router's commit.

### 2026-11-16: Listed what a stack run writes outside the scratchpad, but not all of it (#95, judge_design round 3, operations)
Round 3 change 11 added to 6.4 (and the round-3 table) that `isolated-stack.sh t32` writes "Docker resources of
project `academy-t32` (containers, network, volumes) and the image `academy-web:t32`, which its teardown removes".
The script runs `up -d --build` (`isolated-stack.sh:335`), so it also builds `academy-workspace-service:t32`
(`docker-compose.yml:71`, removed by teardown through `T31_IMAGES`, `isolated-stack.sh:58`), adds BuildKit build-cache
records for both images that teardown never removes, and pulls `node:22.23.4-alpine` when it is absent
(`isolated-stack.sh:48,328`), which also stays. A tester reading the list as complete reports a clean machine when it
is not, and build-cache growth is exactly what #113 measured.
Rule: When a design says what a command writes outside the scratchpad, derive the list from every create/build/pull
in the script it runs, and say which items its teardown removes and which stay.

### 2026-11-16: The round-4 "every create, build and pull" list still stopped at the script's own lines (#95, judge_design round 4, operations)
Round 4 rebuilt the 6.4 table from the docker lines of `isolated-stack.sh` itself, not from what those lines run.
Missing: the `docker/dockerfile:1` frontend that BuildKit pulls for `apps/web/Dockerfile:1` (`# syntax=` directive;
a `frontend` build-cache record that stays, and a new one when the tag moves), the `pnpm` cache mounts of both
Dockerfiles (`exec.cachemount` records, stay), and the one-off `docker compose run --rm --no-deps web` containers of
`check-image-migrations.sh:40,63` (called at `isolated-stack.sh:340`). 6.2's list of git-ignored worktree files cited
`.gitignore:12-20` but left out `apps/web/.next/` and `apps/web/next-env.d.ts`, which `next typegen` in
`pnpm typecheck` (step 1) writes. Same class as the round-3 entry above, one level deeper.
Rule: Derive a "what this writes" list by following every command the script runs into the files it reads
(Dockerfiles incl. `# syntax=` and `--mount=type=cache`, called scripts, package scripts behind turbo tasks), not
only the script's own lines.

### 2026-11-16: "Every create, build and pull" list still misses the build's own registry fetch (#95, judge_design round 4, architecture)
Round 4 change 1 says the 6.4 table is derived from every create, build and pull of `isolated-stack.sh t32`, and 6.2
reuses it for t31. The web build reads `apps/web/Dockerfile:1` `# syntax=docker/dockerfile:1`, which makes BuildKit
fetch the dockerfile frontend image from the registry; the repo says so itself (`services/workspace/Dockerfile:2-3`,
"a directive would make every build fetch a frontend image from the registry"). The table names only
`docker pull "$NODE_IMAGE"` as a pull, so the tester checks the node image and not the frontend, which stays after
teardown. Lesser: `check-image-migrations.sh:40,63` (called at `isolated-stack.sh:340`) creates `docker compose run --rm`
web containers, a creator the table does not name (they are removed by `--rm` and caught by the final check).
Rule: Derive a "what stays" list from the Dockerfiles and the scripts the script calls too (syntax directives, FROM,
cache mounts, `compose run`), not only from the script's own docker lines, before claiming it is complete.

### 2026-11-16: Two judge rounds spent patching a hand-written inventory of a stack run's side effects (#95, judge_design rounds 3-4)
The #95 tester procedure listed what `isolated-stack.sh t31|t32` leaves outside the scratchpad. Round 3 failed because
the list missed a second image, the build cache and a base-image pull; the round-4 table claimed "every create, build
and pull" and failed again on the dockerfile frontend fetch, the pnpm cache mounts, the `check-image-migrations.sh`
run containers and the `next typegen` output. Each fix read one level deeper and still stopped short: side effects
hide in what the script calls (Dockerfile directives, helper scripts, tool internals).
Rule: never hand-write an inventory of side effects. State only what the code verifies (the script's own teardown and
final check, with line refs), name known leftover categories as examples, and have the tester measure the rest with
read-only before/after snapshots, each snapshot command run once before the judges see it.

### 2026-11-16: "Verified by code" bullet implied the final check covers the built images (#95, judge_design round 5, architecture)
Design 6.4 lists under "Verified by code" the line "Not checked by the final check: images other than `T31_IMAGES`".
The final check (`isolated-stack.sh:236-244`) lists only containers, volumes and networks by label; it checks no image.
`T31_IMAGES` are only removed in teardown (`:226-230`), and a failed `docker image ls` at `:227` yields an empty
string, so the removal is skipped with no `TEARDOWN FAIL`. The sentence credits the code with a check it does not do,
in the very section whose round-5 promise was "states only what the code verifies".
Rule: in a "verified by code" list, every negative ("not checked: X other than Y") is also a positive claim about Y;
check Y against the cited lines the same way as the positive bullets.

### 2026-11-16: Gate commands dry-run in a shell other than the one the tester runs, and a per-commit loop that ran zero times (#162)
Design 4.4 and 5.14 were written for bash, but the tester's Bash tool runs zsh with `grep` wrapped by ugrep. There
`$IT test/...` is one word (zsh does not split it: `command not found`, rc 127, which reads as "red" on every M row),
and the M8 guard `grep -c 'holds ${storedValueText(value)}'` counts 0 (ugrep takes the `$` as an anchor; BSD
`/usr/bin/grep` counts 1), so M8 stops at GUARD FAILED. Step 14 runs `git rev-list main..HEAD` "in the throwaway
clone", which has no local `main` (the design says so itself in step 6): rev-list fails, the loop runs zero times,
prints nothing and exits 0, so per-commit greenness is never checked.
Rule: Dry-run every gate command in the shell the tester will use (the Bash tool, zsh), or put it in a file run with
`bash <file>`; never pass a command through an unquoted variable; use `grep -F` for literal anchors; any loop over
revisions in a clone uses `origin/main` and fails when the list is empty.

### 2026-11-16: A red control that relied on a CHECK refusing NULL (#162, judge_design, architecture)
Design 4.4 M6 strips `array_ndims(x) IS NULL OR` from `attempts_included_check_ids_dims_check` and predicts that `{}`
is then refused (T9, T13 and every default-`{}` fixture red). `array_ndims('{}')` is NULL, `NULL = 1` is NULL, and a
CHECK accepts NULL, so nothing goes red: the disjunct is a no-op inside a CHECK and the control was never run. The
same blind spot sits in 1.2, where `ELSE false` is rejected only for the reported name, not because it would refuse
`{}` (ndims NULL takes the ELSE branch).
Rule: For every CHECK mutation, evaluate the mutated expression on each listed value to TRUE/FALSE/NULL (NULL passes)
before predicting red, and dry-run every red control whose prediction is not obvious; a clause that only turns NULL
into TRUE inside a CHECK is redundant and is described as such, not given a red control.

### 2026-11-16: Mutation helper edits a relative path, so a reset cwd mutates the task worktree (#148, judge_design round 1, security)
Design 3.1 `mutate()` runs `perl -0pi` on `"$file"`, and the 3.2 rows pass `apps/web/lib/progress/rules.ts` /
`outcome-writer.ts` relative, with only "(from `$M`)" in prose and no `cd "$M" &&` in the step. Agent Bash calls start in
the task worktree, the anchors exist there too (same base), and the active pipeline lets shell writes to product files
through, so the mutant lands in the task worktree's product code. The helper's `git -C "$M" diff --stat` is printed,
not asserted, so it shows nothing and the run continues; the between-runs restore is `git -C "$M"` and does not undo it.
Rule: every mutation command takes an absolute `"$M/..."` path (or the helper prefixes `$M` itself and refuses a file
whose real path is not under `$M`), and asserts the clone's diff is non-empty and the task worktree's diff is unchanged.

### 2026-11-16: Expected red set for a mutant was taken from a grep of one field, not of every test reading the changed value (#148, judge_design round 1, architecture)
Design 3.2 expects M1 (`isInNextRun: isCounted && !isClosed && !tally.hasPassed`) to turn exactly {P6, the example at
rules.test.ts:263} red. The design's fact list grepped `spendsTokens`/`isInNextRun` and missed that `composeRun` reads
`isInNextRun`: rules.test.ts:278 "composes a run of exactly the checks in the next run, with their kinds" expects the
passed command check "done" in `includedChecks`, which M1 drops, so M1 is red in three tests. The tester is told a
larger red set is reported, not dismissed, so the run would come back as a mismatch against the design.
Rule: for each mutant, list every test that reads the mutated value directly or through a consumer (here composeRun,
hasNextRun) and derive the expected red set from that list, not from a grep of the field name alone.

### 2026-11-16: Between-runs restore check scoped to a directory that also holds the test patch (#148, judge_design round 1, operations)
Design 3.2 says after each restore `git -C "$M" diff --stat -- apps/web/lib` "prints nothing (the test patch lives in
other files and stays)". The patched rules.property.test.ts is itself under apps/web/lib, so in the dry run the line
printed that file after every restore and can never be empty; a tester following it literally stops or learns to
ignore it, and then a leftover mutant in rules.ts would be ignored too. The `mutate` helper's own `diff --stat` has the
same scope. Separately, the Bash tool's shell is zsh, where `rm -f "$S"/148-*.json` aborts with "no matches found" when
no JSON was written, and that whole rm (patch file included) is skipped.
Rule: a "prints nothing" check is scoped to exactly the files the step restores (here rules.ts and outcome-writer.ts),
and every scripted step is dry-run in the agent's real shell (zsh here), with globs that tolerate no match.

### 2026-11-16: Dictated an exclusivity comment that ADR-0007 rule 7 contradicts (#148, judge_code, architecture)
Design D9 prescribed the I-out-7b holder comment "this is the shape of #34's per-check commit, the one write that
can land while the writer waits". ADR-0007 rule 7(a) runs applyLessonOutcome after every transaction that inserts
check results or sets an attempt final (R34-3, R34-14, R34-15), and a finished attempt changes the facts through its
missing results (rules.ts resultsWithMissing). So the result insert is not the one write; the same test's D15
comment even names the attempt change as a possible concurrent write.
Rule: Before dictating "the one"/"only" in a comment, read the ADR rule that lists the writers and grep for the others.

### 2026-11-16: Claimed a test goes red for a new kind the generators never draw (#148, judge_code round 2, architecture)
Design section 5 says "A new token-spending kind is added to CHECK_KIND_TRAITS without the test set: P6 (a) goes red
at once", and the coder wrote it into the TOKEN_SPENDING_KINDS comment as "has to be added in both places, or P6 goes
red". P6 sees only kinds that scenarioArb draws from the hand-written KINDS list (rules.property.test.ts:28, typed
`readonly CheckKind[]`, not exhaustive) and tokenPassedScenarioArb's own `constantFrom("rubric", "hidden-task")`. A new
kind added to the lesson schema and to CHECK_KIND_TRAITS (a Record, so it must be) but not to KINDS is never
generated, and P6 stays green. Only a changed trait of an existing kind turns it red.
Rule: Before writing "X goes red when Y", trace whether the test's generators can produce Y at all; a hand-written
list of variants guards only the variants on it.

### 2026-11-16: Listed one stale comment of the changed path and missed the one beside the changed line; ADR said "not in process listings" (#115, judge_design round 1, architecture)
Design 2.2 updates the errors.ts:123-125 comment because #115 makes it stale, but not the comment directly above the
line it changes: spec.ts:197 "Added to the container's own `HOME`; nothing from the service's environment reaches the
shell." Once `Env` carries `ANTHROPIC_API_KEY` from the service's config, that sentence is false, and a coder who
follows the design's list leaves it. Separately, ADR item 14 and the 2.2 table say the key is "not shown by process
listings" / "`ps` / `docker top`: no, they show arguments". procps `ps e` (the #33 image has procps, ADR-0002 item 13)
prints each process's environment from `/proc/<pid>/environ` for any uid-1000 caller, and `docker top <id>` passes ps
options to a root `ps`; the readers are the same as the uid-1000 and socket-holder rows, but the sentence is false.
Rule: When a change makes a value flow where a comment or ADR said nothing flows, grep every comment and ADR sentence on
that path (`rg -n 'service.s environment|reaches|never' <changed files>`) and list each one to rewrite; for every
"not shown by tool X" claim, check the tool's options that read the same source (`ps e`), not only its default output.

### 2026-11-16: "Who can read the key" table missed the service-API path, and the web/db guard checked names only (#115, judge_design round 1, security)
Design 2.2 says "web, db, any other container: no". Web holds `WORKSPACE_SERVICE_SECRET` and reaches the service on
`workspace-api`; `GET W/terminal` with that Bearer opens a uid-1000 shell whose env is the key (ADR-0011 items 1 and 4),
so whoever controls web, or holds the secret and reaches the service, reads the key without the learner's involvement.
The same path already reached the `/login` credential, and ADR-0002 item 10 never named it. Separately, U-compose-key
asserts only that web/db environment KEYS do not match `/AGENT_API_KEY|ANTHROPIC/`: `FOO: ${WORKSPACE_AGENT_API_KEY:-}`
or `env_file: .env` on web passes it, so "web gets nothing" is not proven.
Rule: For a "who can read secret S" table, enumerate every capability that yields S (env, /proc, socket, and every API
that runs code where S lives) and name each credential holder of that API as a reader. A "service X never gets S" guard
checks values and `env_file` of every other service, not only variable names.

### 2026-11-16: README append command glues the key onto the previous .env variable (#115, judge_design round 1, operations)
Design 6.4 point 1 dictates `printf 'WORKSPACE_AGENT_API_KEY=%s\n' "$(pbpaste)" >> .env`. When `.env` does not end
with a newline (editors such as VS Code do not add one by default), compose reads the key as part of the previous
line's value: measured with fake values, `WORKSPACE_SERVICE_SECRET` became `<secret>WORKSPACE_AGENT_API_KEY=<key>`, so
the key reached web's environment and the service's bearer secret, the service started with no key, and nothing failed.
Rule: A prescribed command that appends to or edits an owner's file is run against that file's corner cases (no final
newline, an existing line for the same name) before it goes into the design.

### 2026-11-16: Dictated replacement comments said "nothing else from the service's environment" over bodies built from it (#115, judge_code round 1, architecture)
Design 6.0 dictated the spec.ts:79 comment "nothing else from the service's environment enters the container create
body" and the spec.ts:216 comment "The only value from the service's environment that reaches the shell is the agent
key". The coder wrote both word for word. The create body's `Image` (WORKSPACE_IMAGE override), `NanoCpus`/`Memory`/
`PidsLimit` (WORKSPACE_*_LIMIT) and labels (WORKSPACE_INSTANCE) all come from the service's environment, and the
exec's `Cmd` carries TERMINAL_SHELL, which becomes the shell itself. Both sentences were meant about `Env` and say
something wider. This is the #121 lesson again, on the very rows written to fix stale comments.
Rule: A dictated replacement comment names the field it is about (`Env`, not "the create body" or "the shell"), and
before sending it, list every input of the function it sits in and check the sentence against each one.

### 2026-11-16: Scratch red/green harness was blocked by the shell guard and still wrote into the worktree (#156)
Design 6 dictated `cp "$W/apps/web/..." "$S/"` and `ln -s "$W/apps/web/node_modules" "$S/node_modules"`. While the main checkout holds a LEARN state, bash-code-guard consults it for any command naming `$W` (the worktree path contains the main path) and blocks a write verb followed by `apps/`, so both setup steps fail as worded. The design also claimed the harness never touches the worktree, but vitest without `--no-cache --no-fsModuleCache` writes `results.json` and creates `node_modules/.vitest-cache` through the symlink into `$W/apps/web/node_modules`. With no `--reporter=verbose` the default reporter lists only failing tests, so the "X green" expectations cannot be read from the output, and the R3-R5 rows named only some of the tests that go red.
Rule: A scratch harness is dictated as a script file run whole, with source reads whose write target is the scratch dir, every tool cache pointed at or disabled for the scratch dir, a reporter that names every test, and an expected outcome for every test the mutation can reach.

### 2026-11-16: Dictated an unconditional exactness comment that the same design's 4.1 contradicts (#156)
Design 4.6 told the coder to write in split.ts that "multiplying first leaves a single rounding (the division)", with no condition. Design 4.1 itself says that on non-dyadic live inputs (17.6 px root font, 90 % or 110 % page zoom, passed by lesson-layout.tsx:73 from getBoundingClientRect and getComputedStyle) paneMinPx * 100 and the subtraction round too, and a limit can be off by one. The coder copied the wording, so split.ts:34-36 claims an always-exact limit that holds only for binary-exact widths. 4.6 also dictated "rounds and put the 440 px tie on the wrong side", a tense clash that reached split.test.ts:22.
Rule: A comment a design dictates carries every condition the design's own analysis attaches to the claim; reread each dictated sentence against the section that proves it, and for grammar, before handing over.

### 2026-11-17: Read scripts anchored on Playwright summary lines that turbo prefixes (#180, judge_design round 1, operations)
c180-read.sh R3/R4 grep `^ +[0-9]+ (failed|flaky|interrupted)$` and `-Fx '  1 failed'`, but the e2e stage of
isolated-stack.sh runs `pnpm test:e2e` -> `turbo run test:e2e`, and turbo prefixes every line with
`@academy/web:test:e2e: ` (real #95 t32 log: `@academy/web:test:e2e:   5 failed`). R3 reads `[]` on any real run, so
the control can never print AS EXPECTED, and c180-read-t31.sh's summary guard can never fail for the e2e stage. The dry
run used a hand-written log without the prefix, so it could not see it; a real log of the same harness was on disk.
Rule: Before a read script anchors on tool output, run it against a real log of the same harness (an earlier run's
log), never only a hand-made one, and make every guard go red on a real failing log.

### 2026-11-17: Control hold caught the stylesheet too, and a dictated comment stated a "can" as an "is" (#180, judge_design round 1, architecture)
The C1 hold routes `**/_next/static/chunks/**`, which in this Turbopack build also serves the CSS (`static/chunks/*.css`).
`app/layout.tsx:16` puts an inline theme script in `<head>` after the hoisted stylesheet, and an inline script waits
for a pending stylesheet, so the parser stalls in `<head>` for the whole hold: the user button is not in the DOM, the
old variant's `focus()` auto-waits until the hold ends and its Enter races hydration instead of landing 2-3 s before
it. The positive control counts CSS requests too, so it passes with no script held. Separately, the dictated comment
says an Enter before the chunks run "reaches no React handler and is lost" (React's root listener does receive it, and
a forced hydration that does not suspend on the menu's path dispatches it), and "the load event waits for the scripts
the document loads" (an implicit "every"; the design's own table excludes scripts added after load).
Rule: A route hold is scoped by resource type to the thing the claim is about (`resourceType() === "script"`), and the
positive control counts only that type; check what else the pattern serves and whether it blocks the parser. Dictated
comments say "can" where the evidence shows a possibility, and name the cases a universal-sounding noun covers.

### 2026-11-17: Temp-file prefix shared with a script name, and an exit code read after a command substitution (#180, revision 2, own dry run)
In revision 1 the read scripts made their stripped copy with `mktemp "$S/c180-read-XXXXXX"`, next to `c180-read.sh`
and `c180-read-t31.sh`. While dry-running revision 2, a cleanup `rm -f c180-read-*` meant for the temp copies also
deleted `c180-read-t31.sh`. In the same dry run, `echo "rc=$?"` placed after `$(basename ...)` in one echo printed
rc=0 for every read, red or green, because the substitution reset `$?`.
Rule: Temp files get a prefix no script or log shares (`c180-strip-XXXXXX`) and are removed by the script's own EXIT
trap, never by a glob. Capture an exit code into a variable on the next statement (`r=$?`) before anything else runs.

### 2026-11-17: Decision table titled "every outcome, every step" left the step wrappers' own guards out (#180, judge_design round 2, operations)
Revision 2 closed round-1 operations blocker 2 with one table in 4.2 and covered every line isolated-stack.sh and
c180-prep.sh print. The one-line wrappers of steps 1, 4, 6 and 7 print their own guards, and six of them have no row:
`GUARD FAILED $F exists` (1, 7), `GUARD FAILED ..`, `not a c180 clone: $C`, `$L exists` (4, 6), and in step 6
`worktree differs from $B beyond the spec` and `untracked files in the worktree`. The step-6 diff guard is where a
moved and merged origin/main shows up before C2, which is the base-as-value case the revision was about; without a
row the tester has to improvise (edit the base file, re-run step 0, revert the tree).
Rule: When a design says a decision table covers every outcome, grep every `echo`/`GUARD`/`STOP` text of every script
AND every inline command the procedure runs, and give each one a row, or add an explicit catch-all row for the rest.

### 2026-11-17: A catch-all "any output a row does not name -> stop" turned the happy path into stops (#180, judge_design round 3, operations)
Revision 2.2 of the #180 design added a catch-all row to the tester decision table (4.2) but no rows for the success
output of steps 1, 2, 3, 7 and 8 (the disk record, lint/turbo output, step 3 `rc=0` and `PREP READY`, `CLEANUP OK`).
Read literally, every clean run stops at step 1; worse, the step 7 disk record printed right after C1 maps to "stop",
whose step 8 deletes the clone, and `c180-read.sh` needs `$C/n-old.txt` from that clone, so the C1 stack run could
never be read and would be burned from the budget of 3.
Rule: A decision table that claims every outcome names the success output of every step too, and a "stop" after a
stack run always runs the read-only log read before any cleanup removes what the read needs.

### 2026-11-17: Running the read after every stack run let an infrastructure failure read as "(a) unproven" (#180, judge_design round 4, architecture)
Revision 2.3 of the #180 design made the read script part of a post-run sequence P that runs after every
`isolated-stack.sh` invocation, then decides "on the run's own lines, P1 and P3" with no order between them. In 2.1/2.2
step 5 was reached only from the expected step-4 pair, so `NOT R3`-`NOT R9` always described a control that ran. Now a
run where the e2e stage did not run or ran on a broken stack (`STOP preflight ...`, `FAIL guard`, `STOP postgres...`,
`FAIL seed`, a `set -e` abort giving `RESULT FAIL (run rc=1 ...)`, no RESULT line) makes the read print `NOT R3`-`NOT R9`
too, and the step-5 row "NOT AS EXPECTED with NOT R3-NOT R9 -> architect (R7/R8: fixed variant red, (a) unproven)"
matches it alongside the Stepan/orchestrator route of the run line. `FAIL seed` and the `rc=1` aborts have no run-line
row at all, so the only specific route left is "-> architect, (a) unproven", which 1.2 turns into a switch to (b).
Rule: When a read that judges the fix is run unconditionally (to keep its inputs alive), state that it only counts as
evidence when the run's own lines were the expected ones; otherwise its output is reported, never routed, and the run
line decides.

### 2026-11-17: The general stop rule caught the C2 repeat path, and step 3 hid the CLONE line on its own failures (#180, judge_design round 4, operations)
Revision 2.3 replaced the case list by R-stop with exceptions "the only ones". Step 4 got a carve-out for its expected
`rc=1` and `T32 RESULT FAIL (run rc=0, check status=1, teardown failed=0)`; step 6 got none. A C2 run that the read
calls `C180 REAL RUN REPEATABLE` has the wrapper print `rc=1` and `T31 RESULT FAIL (run rc=0, check status=1, teardown
failed=0)` (checked on the t31-green log with the dry run's other-spec edit), so R-stop (1), (2) and (3) fire and the
step-6 repeat row can never be reached; neither walk took that branch. Separately, 4.2 counts only printed lines as
output and runs step 8 "if a CLONE line was printed", but step 3 prints only `tail -n 5` of the prep log: on a
typecheck failure the tail is turbo output plus `GUARD FAILED typecheck (see <C>/typecheck.log)`, the CLONE line is
log line 2 of 33, so a literal tester skips `c180-clean.sh` and leaves the clone with node_modules (du 859M measured).
Rule: After writing a general stop rule, walk every row that routes somewhere other than "stop" (each repeat, each
exception) with the real wrapper output of that branch, and for every later step that needs a value from an earlier
one, check that the earlier step prints it on its failure paths too, not only on success.

### 2026-11-17: The expected run line was taken as proof that the tests ran (#180, judge_design round 5, architecture)
Revision 2.4 of the #180 design orders 4.2 so that the read decides only when P0 shows nothing but `T3x FAIL e2e` and
a `RESULT` line with run rc=0. But `isolated-stack.sh:294` prints `FAIL e2e` for any non-zero `pnpm test:e2e`,
and the run goes on to `RESULT FAIL (run rc=0, check status=1, teardown failed=0)`: exactly the expected C1 pair.
An e2e stage that never produced a Playwright result (turbo `^build` dependency failure, a config-load throw in
`playwright.config.ts`, a globalSetup or runner crash) therefore passes B1 and B2, and the read prints `NOT R3
summary lines: []` ... `C180 CONTROL NOT AS EXPECTED` (C2: `NOT G4`, `C180 REAL RUN NOT GREEN`), which B3 routes
to the architect, the same infra-as-evidence route round 4 closed for the other stages.
Rule: Before a read counts as evidence, check that the stage it judges actually produced its own result (here the
e2e stage's prefixed `<n> passed (` summary line), not only that the wrapper printed the expected failure line.

### 2026-11-17: The cleanup that runs "after any stop" also runs under a stack run that is still alive (#180, judge_design round 5, operations)
Revision 2.4 of the #180 design says in 4.0 that a run with no completion notification after 45 minutes gets one
`tail`/`stat` and then rule B (no `RESULT` line: B2), and 4.2 C says step 8 runs after any stop. On that path the C1
run is by definition still running, from the clone: `isolated-stack.sh` did `cd "$root"` into `$C/repo` and its
EXIT trap runs `docker compose -p academy-t32 -f docker-compose.yml down` and the image removals from there. Step 8
`rm -rf`s that clone, so when the run ends or is killed its teardown has no compose files and leaves the t32
containers, volumes, network and images behind. P1 on a live run also prints `LEFTOVERS FOUND t32` (B1 -> Stepan),
and C still deletes the clone before Stepan can act.
Rule: A cleanup step that removes the files a background job runs from is gated on that job's exit, not on a stop
decision; a timeout path stops and hands the live job to Stepan without cleanup.

### 2026-11-17: The routing table was closed but the frozen sections kept their own routes to (a)/(b) (#180, judge_design round 6, architecture)
Revision 2.5 of the #180 design says in 4.2 B3 that nothing in the procedure routes to the architect and that only the
orchestrator, after reading the log, may send the task to (b). The frozen sections still route by name: 1.2 "If G1 or
G2 fails, (a) is wrong for this page and the task comes back to the architect for (b)", 3.3 "R9 is red ... (decision
table: architect)" (the decision table has no such row any more), 6 "(b) kept as the fallback if G1 or G2 fails". In
1.2 G1/G2 are the control's marker and fixed-green gates (R7/R8 in 3.4), but `c180-read-t31.sh` prints `NOT G1` ...
`NOT G5` for C2, and those NOT ids are exactly what the B3 stop report hands the orchestrator. A C2 `NOT G1 T31 FAIL
lines: [T31 FAIL e2e]` from another spec's flake beyond the budget reads, by 1.2, as "(a) is wrong -> (b)": the
round-5 class (a read's NOT id taken as a verdict on (a)) through the prose instead of the table. Freezing sections
0-3 is what kept the old routes alive.
Rule: When a routing rule is narrowed, grep the whole document (frozen sections included) for every route word and
gate id it replaces (`architect`, `(b)`, `fallback`, `is wrong`, each gate name), and give every gate id one meaning
across the design and the scripts' output.

### 2026-11-17: Container lookup protected only the owner's project, not "every container this run did not create" (#96)
Design D2 made the destructive chmod target any running compose `web` service on 127.0.0.1:<port> whose project is non-empty and not `academy`. So a local run with the switch on and a base URL that points at another session's isolated stack (`academy-t32`, same image, the glob `/app/course/*/course.yaml` matches) or at another project's web container passes the lookup, and `docker exec -u 0 ... chmod a-r` runs there. D3's "the chmod never reaches a host file" was derived from academy's compose file, but the lookup never checks the mounts of the container it accepts. This repeats the #31 judge lesson (protected set as the owner's objects instead of the complement).
Rule: A destructive action on a shared host targets only objects the run itself names: the stage passes its own compose project and the lookup requires equality with it (and refuses `academy`); every safety claim about the target (no host mount) is checked on the accepted object, not inferred from one compose file.

### 2026-11-17: Pass criteria and a guard claim stated from assumed tool behaviour, not measured (#96, judge_design round 1, operations)
T4 required "every test is listed failed, none skipped" for a spec whose gate throws in `beforeAll`. Playwright 1.64.1
(measured in a scratch spec) reports only the first test failed and the rest "did not run" (`skipped` in the JSON
stats), exit 1, so the tester could never meet the criterion. D7 claimed a copied `WEB_PORT=3080` line would also
throw in CI's main suite, but `pnpm test:e2e` runs through turbo, whose strict env (`turbo.json:3,16-25`) drops the
job's `WEB_PORT` (measured with turbo 2.11.10): the file value 3080 then differs from the base URL port and the
decision allows. Only the direct Playwright stage would refuse.
Rule: Every pass criterion and every "this goes red in X" claim names how it was measured; for a step that runs
through turbo, check its passThroughEnv before reasoning about which variables the process sees.

### 2026-11-17: "Fails, never skips" promised for a gate whose hook semantics were not read (#96, judge_design round 1, architecture)
D1 and section 1 promise that with the switch on the spec "fails (never skips)", and the failure-mode table says "tests fail", for a gate in `beforeAll`. Playwright 1.64.1 source: a failing beforeAll records `_skipRemainingTestsInSuite` (`lib/worker/workerProcessEntry.js:1787-1788`), and the runner reports those tests with status `skipped` (`lib/runner/index.js:6059,6094`). Only the first test fails; the run still exits 1. The sentence would have become a spec comment that lies, and T4 could not pass. Same round: D7's "red in two places" ignored that `pnpm test:e2e` goes through turbo's strict env, which drops the job's `WEB_PORT`.
Rule: Before promising how a test runner reports a hook failure, read it in the installed runner's source or a scratch spec, and pick the hook (beforeAll vs beforeEach) from the reporting the design needs.

### 2026-11-17: Pass criteria counted by grepping the list reporter's log, which repeats source text (#96, judge_design round 2, operations)
r2's E9 counts `E9 afterEach ran` and `E9 gate refused` with `grep -c` on the list log and requires `afterEach=3`. The
list reporter prints a code frame around each throw, so source lines appear again: the orchestrator's dry run got
`afterEach=6`, and by the block's own rule the tester must stop before T4. T4 then says "every failure carries the
reason" without saying where to read it; T4c's reason is a literal at the throw site, and a scratch spec
(Playwright 1.64.1, helper module throwing that literal) gave 6 grep hits for 3 failed tests, so a log count of 11 would
pass with only half the failures carrying it. The JSON per-result `error.message` gave the right answer (3/3).
Rule: Count tests, statuses and messages from the JSON reporter's per-result fields, never with grep on a human
reporter's log, and dry-run each criterion's counting command once before handing it to the tester.

### 2026-11-17: Pass count for a file-filtered run ignored the project's dependency (#96, judge_design round 2, architecture)
E8 requires the PR's course-unreadable step to list "11 passed" and T3 "the 11 tests passed", for
`playwright test e2e/course-unreadable.spec.ts --project=chromium` without `--no-deps`. The chromium project has
`dependencies: ["setup"]` (`apps/web/playwright.config.ts:95`), and Playwright 1.64.1 gives a dependency project
all its files regardless of the file filter (`lib/runner/index.js:2517-2522`, `allFilesForProject`), so
`auth.setup.ts`'s one test runs too and the summary reads 12 passed. Only T4 (with `--no-deps`) gets 11.
Rule: For every expected test count, list the projects the command actually runs, dependencies included, and
count from the JSON stats of that whole run.

### 2026-11-17: ADR residual scoped the scan's blind spot to the title, though the code drops the fragment everywhere (#148, judge_design, security)
Design 3.1 R2 states the residual as "the e2e scan cannot detect grader material quoted inside a title". The code
removes such a fragment from the forbidden list itself (`apps/web/e2e/leak-fragments.ts:111-114`), and the
FragmentScanner (:119-139) then scans every served body without it. So the fragment goes undetected in any response,
including a leak of the grader file it came from; a grader file whose fragments are all contained in titles can
reach the browser whole without the scan noticing. The residual as written understates the leak-defence gap.
Rule: When stating what a filter exempts, state where the exemption applies (every scanned body, not only the
place the exempting text appears), and check it against the consumer of the filtered list, not only the filter.

### 2026-11-17: Revision stated the scan's second blind spot as an absolute the matcher contradicts (#148, judge_design round 2, security)
The round-2 R2 (design 3, line 111) adds: "a body that carries only part of a run, or grader text in shorter runs, is
not detected either". The scanner tests every listed fragment at every body index (`leak-fragments.ts:131-138`), so a
part of one grader run that contains another source's whole fragment is detected: a scratch run with run A =
"assert result equals <starter line> exactly here" and B = the starter line alone reported B for a body holding only
B. Shared text between `starter/` and `checks/` makes this realistic. The run description also drops the trim
(`:33-34`: a 24-character regex match with edge spaces yields no fragment). Writing a gap too wide is still a false
claim in an ADR about a security control.
Rule: When a design states what a matcher misses, phrase it per fragment ("a body is reported only when it holds a
whole listed fragment") and test the absolute against overlapping fragments from two sources before sending.

### 2026-11-17: Claimed an e2e "first visit" guard without checking what earlier specs did to the same workspace (#150, judge_design round 1, operations)
Design 8.2 adds a no-note assertion to E-echo and says it "goes red for a server that shows the note on any
`created`". E-echo's lesson is the last visible lesson, and `leak.spec.ts:174` opens every visible lesson in the
`chromium` project, which the `terminal` project depends on (`playwright.config.ts`). The page open starts the
workspace there, so at E-echo the peek finds it running and the page attaches with no `PUT` at all (a t31 log of
2026-11-17: leak opens `final-deploy-and-change` at line 598, E-echo passes in 1.1 s at line 610). The assertion
cannot see `created`, on CI or on the isolated stack. The same step 6 also asked the tester to find `T31 OK e2e` in
`tail -n 40`, while that line sits about 200 lines before the end of the log.
Rule: Before claiming an e2e assertion distinguishes a server-side outcome, list every spec that opens the same
lesson earlier in the project chain and confirm the outcome the assertion needs actually happens in that run; and
check every success line of a tester step against an earlier real log of the same script.

### 2026-11-17: Dictated comment and ADR texts carried absolutes the code and the design's own sections contradict (#150, judge_design round 1, architecture)
Design 2.4 dictates the `lesson-started.ts` header "The one writer and the one reader of" the started flag, while
`lib/progress/check-state.ts:224-239` (`storedStatus`, null without a row) and `lib/progress/outcome-writer.ts:65-82`
(`lockStoredStatus`) read the same `lesson_progress` row. The ADR-0010 bullet (7.2) says `created` plus the row
"mean the working folder was lost", while 3 and the ADR-0007 bullet (7.1) accept an interrupted reset and a start
between another tab's `DELETE` and `PUT`, where the folder was removed on purpose. The ADR-0007 bullet says a failed
read is logged "by name and code only", while 2.2 and `describeDbError` print the constraint too.
Rule: Grep every "the one", "only", "mean" in a dictated comment or ADR text against the code and against the
design's own accepted cases before sending the design.

### 2026-11-17: Design conformance plan had no app screenshots at all (#150, judge_design round 1, architecture)
Design 5.1 says the app side of the Design conformance section uses reset-done screenshots, but tester step 7 takes
only prototype screenshots, and no step produces any app screenshot. ADR-0006 item 5 requires prototype and app
at 375 and 1280, light and dark, every AC marked, and judge-architecture fails the change without them; leaving it
to Stepan "at the PR" (O1) guarantees a judge_code FAIL.
Rule: For a page with design/pages/<slug>/, the tester procedure has a command that produces every ADR-0006 item 5
artifact, or the gap goes to Stepan as a decision before the coder starts, not at the PR.

### 2026-11-17: A rejected destructive option was voided by one later section, its branches left in the procedure (#150, judge_design round 2, security)
Section 17 declared option B (a tester spec that runs `docker rm -f` and `docker volume rm` during a t31 run) void,
but named only section 15 and step 7b's branch. Section 9 step 6 still opened with "If Stepan chose option B, the
tester writes its scratch spec first", step 7b kept the B branch and a "Neither answered yet" stop that no longer
matches how the decision was taken, and section 10 "What NOT to build" still said option B's scratch spec "is the
tester's". A tester handed section 9 alone reads a live, conditional instruction to write a removing spec.
Rule: When a decision rejects an option with a destructive step, delete every branch, condition and permission of
that option from the procedure and file-list sections in the same round, then grep the option's name and its
destructive verbs (`rm`, `volume rm`, the spec's file name) and leave hits only in a history section.

### 2026-11-17: Decision applied as an appended section, procedure still conditional on it (#150, judge_design round 2, operations)
Same root as the security entry above, seen from the run: besides the option-B opener of step 6 (:377-378) and
section 10's "What NOT to build" (:452), step 6's closing sentence (:402-403) and section 10's test LOC (:440)
still read "unless/if Stepan picks option A", and 7b still opens "as Stepan decides". With A decided, the coder
reading section 10 is told the E-reset spec change is optional, and the tester reading section 9 sees three
branches where one applies.
Rule: After a decision, rewrite the procedure and file-list sections in the decided form (no "if X picks"), and
grep `option [AB]|picks|chose|decides|answered` across them before sending.

### 2026-11-17: Round-2 fix of an exclusive comment wrote a new exclusive claim into the ADR (#150, judge_design round 2, architecture)
Round 1 FAILed "the one writer and the one reader". The fix removed it from the code comment, then wrote into the
ADR-0007 amendment (7.1) and section 1 that `recordLessonStarted` is "the only code that inserts the row".
`test/integration/progress-seed.ts:46` inserts it too, and ADR-0007 item 5 itself says the row is upserted "at the
latest together with the first attempt", which #34's attempt writer will do, so the ADR sentence is false today for
test code and will be false for production after #34. Section 5.1 also left AC16 (both themes, tokens only) out of
the marked ACs and never said whether the reset-done stand-in is a "Design deviation" (ADR-0006 item 5 needs a
DESIGN follow-up for one; #192 is a dev issue), so judge_code has no settled rule to check the PR body against.
Rule: When fixing an exclusivity finding, grep every new "only/one/sole/never" in the ADR text you add against tests,
seeds and the ADR's own future obligations; and when a decision changes the evidence, state in the design whether it
is a Design deviation and which ACs it answers, all of them by number.

### 2026-11-17: Dictated an e2e colour read and a tester grep that were never run (#150, judge_design round 3, operations)
Design 5.1 had E-reset read the destructive button's computed colours right after `page.emulateMedia({ colorScheme })`.
The app switches theme with a `matchMedia` change listener (lib/theme-script.ts) and the button has a 150 ms
`background-color` transition, so in Chromium (Playwright 1.64.1) the read straight after the switch returns the
previous theme's values, and 50 ms later an interpolated `oklab(...)`. The "dark" slot would carry light values and
`design_tokens.py pair` would print a plausible 5.160:1 for the wrong theme. Step 7c also required the full-tree raw
colour grep of tester.md item 7 to be empty with `rg rc=1`; at base it prints 72 lines with rc=0 (issue references like
`#106` and colour literals in tests), so the step fails before any change.
Rule: Before dictating an e2e read of computed style after a theme or media change, read how the app applies the
theme and the element's transition classes, and wait for both; run every pass criterion of the tester procedure at
base before sending.

### 2026-11-17: Dictated a computed-colour read right after emulateMedia, which returns the old theme (#150, judge_design round 3, architecture)
Round 3 added to E-reset: for light then dark, `page.emulateMedia({ colorScheme })`, then read `getComputedStyle`
of the destructive button into `app-destructive-colours.json`. The app's dark class is toggled by a
`matchMedia` change listener (lib/theme-script.ts), which runs on the next rendering frame, not when `emulateMedia`
resolves, and the button has `transition-[background-color] duration-150` (button.tsx:14). On a replica with the same
script and transition, the immediate read gave the light values for "dark" (class still empty), which `pair` accepts,
so the dark contrast would be reported as 5.160:1, the light pair; after waiting for the class only, the background
read `oklab(...)` mid-transition while the text was already dark. Nothing in 7c could tell the first case apart.
Rule: Before dictating a read of computed styles after a theme or media switch, find how the app applies the switch
(listener, class, transition) and wait for the applied state (class on `<html>`, transitions off via
`reducedMotion: "reduce"` or a settled value); give the tester a check that the two theme records differ.

### 2026-11-17: Removed two tester.md item 7 steps from the procedure without saying so in the step (#150, judge_design round 4, operations)
Round 4 dropped the destructive contrast and the raw colour grep from step 7c, which still opens "The rest of
tester.md item 7:". tester.md:132-134 makes both mandatory, so a tester following his role file runs the repo-wide
grep (72 hits at a981bf4) and fails the run, the same failure round 3 named. The deferral to #192 was written only in
5.1 and the AC16 row, not in the step the tester executes.
Rule: When a design drops or replaces a step a role file mandates, the procedure step itself names the role-file line, says it is not run and where it went.

### 2026-11-17: Removed the raw colour grep without a replacement, leaving an ADR-0006 item 5 clause unanswered (#150, judge_design round 4, architecture)
Round 3 failed the repo-wide raw colour grep because it has 72 hits at base. Round 4 (orchestrator decision, applied
as given) dropped every colour check from #150 and "moved" the diff-scoped one to #192, although only #150's tree can
show that #150's lines add no raw colour. 5.1 still quotes ADR-0006 item 5's "an empty raw colour grep" and AC16's
"tokens only" stays in scope with no evidence for it. The contrast clause was answered with "unchanged" and no
number, while `design_tokens.py pair` over the globals.css token values gives both ratios without any capture.
Rule: When a check is removed because it cannot pass as written, replace it with the narrowest form that answers the
same clause on this diff (here a grep over the diff's added lines) and state the residual; never hand a check of this
diff to another issue.

### 2026-11-17: Dictated alias comments state a universal the same design's conversion doc contradicts (#118, judge_design round 1, security)
Design 1.1 dictates over ALIAS_REASON "toJS() throws a ReferenceError ... for an alias with no anchor before it", and
on the `"alias"` member "a ReferenceError, which the library throws for an alias it cannot resolve: no anchor before
it, or past its default alias limit". A few lines further down, the `"conversion"` doc, test Y11 and ADR-0009's
Consequences all say that an unresolved alias used as a YAML 1.1 merge source (`<<: *nope`) throws a plain Error. In
yaml 2.9.1, `merge.js:65-66` calls `Alias.resolve()`, which returns undefined there (`Alias.js:41-71`), and
`merge.js:43-44` then throws `Error('Merge sources must be maps or map aliases')`. Only `Alias.toJSON` (`:77-79`)
throws the ReferenceError. The validator comment the design deletes ("the only shape the library uses for an alias it
cannot resolve") was false for the same reason, and the replacement softens it without making it true. This is the
#121/#156 lesson again.
Rule: Before dictating a comment of the form "the library throws X for Y", grep every code path that reaches Y (here
both callers of `Alias.resolve`) and scope the sentence to the path that throws X, naming the exception.

### 2026-11-17: A "prints nothing" check that greps for the required issue number, and doc absolutes the same doc qualifies (#118, judge_design round 1, architecture)
Design 10 step 4 says `rg -n '#188|until #118|three copies|the fs-free entry point' docs packages apps services` must
print nothing, while 1.3 and 6.2 require "#188" in validate.ts's readYaml doc and twice in ADR-0009 Consequences. The
check can never pass on a faithful build; a coder who trusts it deletes the follow-up references. The pattern was
written for a placeholder, and the placeholder was later replaced by the real number everywhere, the check included.
The same design dictates readYaml's doc "Neither the system error's message ... nor the library's message nor any
file text is printed" and ends that doc with "A conversion failure ... propagates ... as the library's own error",
which content:validate prints (`Error: Merge sources must be maps or map aliases`, pinned by B6/A5). The `"alias"`
member doc says "Carries nothing: the library's message names the alias", but the alias-limit message the same doc
names (`Alias.js:66`) does not.
Rule: After replacing a placeholder, grep every check pattern for it; and read each dictated doc against its own last
sentence and every case it lists before sending.

### 2026-11-17: A "worktree unchanged" guard that cannot see the files the mutations target (#118, judge_design round 1, operations)
Design 7.4's mutate.py proves "WORKTREE UNCHANGED" by hashing `git status --porcelain` plus `git diff HEAD` of the task
worktree. In the tester phase `packages/lesson-schema/src/yaml.ts` and `test/yaml.test.ts` are untracked (A0 expects
`??`), so their content is in neither output: an edit appended to an untracked yaml.ts left the hash identical, while
the same edit to tracked validate.ts changed it. Eight of the nine rows mutate yaml.ts, and the script never refuses
`repo == worktree`. The guard passes exactly where it is needed.
Rule: A no-write guard hashes the bytes of every file the change touches, untracked ones included
(`git ls-files -o --exclude-standard`), refuses a target equal to or inside the protected tree, and is tested once by
planting an edit in an untracked file.

### 2026-11-17: Control procedure expectations not walked against the spec's own lines and the printed format (#197, judge_design, operations)
Design 7.2 for #197 has four defects a line-by-line walk finds. P1 greps the literal `C197 E-layout sizing C197 mount
delayed`, but armControl prints the full title ("E-layout sizing: the terminal fits its frame ..."), so the literal
never matches. P1 also needs `C197 mounted` in run A, where E-layout sizing throws at its first poll about 50 ms
after load and the page closes before the 1500 ms timer. Run B expects a red for the `:97-119` row, but the one-shot
abort is spent on the `:102` document and the `:105` navigations load every chunk, so that test passes. "Plus its
import" in fixtures.ts is unplaced: next to line 1 it fails `git apply --check` on clone B, where the task rewrites
line 1 (checked on a simulated B).
Rule: For every expected line of a control run, write the exact string the code under test prints, walk each judged
test's navigations against the control's trigger (which document it hits), and give every patch hunk an anchor that
both trees share.

### 2026-11-17: Control scope and coverage claimed without reading the runner, and a hedge the design did not apply (#197, judge_design, architecture)
Design 7.2 says "Only lesson.spec runs there" after scoping `test:e2e`, but `isolated-stack.sh:298-321` also runs
`course-unreadable.spec.ts` and `service-down.spec.ts` by `playwright test <file>`, and both call `useOwnBucket`, so the
abort and the 1500 ms mount delay hit them too. It says the control route is registered after the bucket route, but
the anchor (after `bucket += 1;`) puts it before `page.route` at fixtures.ts:32. The note on what the controls cannot
show names only the F6 idle period: the one-shot abort is spent on each test's first document, so no wait after a
later navigation (E-split's six reloads, the F6 test's reload wait, E-live's Actions wait, E-layout sizing's switch
waits) is ever shown red. Section 3 hedges that Next may put a boundary between layout and page, yet E-f6-one-pane
waits only on the brand link while its second F6 needs the page's SHOW_PANE listener (lesson-layout.tsx:108). The
hedge was checkable: Next 16.4.3 adds Suspense only for loading.tsx (layout-router.js:322-345) and Activity only with
cacheComponents (:518), neither used here, so the root hydrates in one commit.
Rule: Before stating what a control run executes, read every stage of the runner script; list for each new guard
whether a control drives it red, and name the ones none does; settle a checkable premise from the installed source
instead of hedging, and apply any hedge you keep to every row it governs.

### 2026-11-17: E-ring left as "native Tab", but the Tab target is set by Radix passive effects (#197, judge_design round 2, architecture)
Design section 4 keeps `lesson.spec.ts:223-262` (E-ring) unchanged as "native hrefs and Tab". Its Tab from the
breadcrumb reaches the theory tab only through Radix RovingFocusGroup: the group root has
`tabIndex: focusableItemsCount === 0 ? -1 : 0` and every item `tabIndex: -1` until `currentTabStopId` is set
(`@radix-ui/react-roving-focus` 1.2.1 `dist/index.mjs:68-100, 147-175`), and items register in a `useEffect` while
`useIsHydrated()` is false (`:151-164`). So between `load` and the passive effects the SSR tab list is out of the tab
order and the Tab lands elsewhere; `toBeFocused` at `:232` cannot recover. That is the same passive-effect window as
the F6 listener the design does wait for. Run A pass 1 shows it: `:223` fails at `:232` with `Received: inactive`.
Rule: For every "no change" row, name what decides where the input lands (DOM attribute from SSR, or state set by an
effect) and check it in the installed library source; a keyboard Tab through a roving-focus widget is not native.

### 2026-11-18: Stale-text grep predicted empty while its pattern hits a true line the design keeps (#188, judge_design round 1, architecture)
Design 6 T7 says `rg -n 'rethrow|...' packages/lesson-schema/src ...` "prints nothing". The pattern `rethrow`
also matches validate.ts:33, the readFailureReason doc "the caller rethrows it", which is true (readText:48 rethrows
an error without an errno code) and which the design leaves unchanged (5.1 replaces only :53-61). So T7 is red on a
correct diff: the tester reports a false failure, or the coder rewrites a true comment to quiet the grep.
Rule: Before writing "prints nothing" for a grep gate, run the pattern on HEAD and account for every hit as either
replaced by the design or excluded by the pattern.

### 2026-11-17: M20's red test watches the fake daemon for a close that an upgraded HTTP socket never emits (#198, judge_design round 1, architecture)
Design 7.2 and section 9 copy 4o's "a framing error closes the attach socket": the fake daemon sends the marker and a
type-3 header, "its server socket sees the close within 1 s". The fake daemon is the `http.createServer` pattern of
`exec.test.ts:104-166`; an http server is `allowHalfOpen: true`, and after the upgrade nothing closes its end. Measured
in the probe clone with the probe `check-process.ts` and the real `DockerEngine`: with the correct handler the client
socket is destroyed, yet the server socket shows only `end` (from the client's half-close after the checks tar, before
the marker was even sent) and no `close` within 1 s, so the row is red on the correct code. The obvious repairs cannot
fail: the server's `end` arrived before the framing error, so a test on `end` is green under M20. The design measured
RC15 and RC16 against the probe but not this row's observable.
Rule: For every "the peer sees X" assertion, run the correct form and the mutant against the fake peer the design
names, and name the event that only the mutated line changes (here: the server writes after the barrier and sees
`close`/EPIPE only when the client destroyed its socket).

### 2026-11-18: Mutation clone procedure written without an install step, and two commands that skip ^build (#137, judge_design round 1, operations)
Design section 6 tells the tester to `git clone --local` the worktree, apply the task diff, mutate and run vitest,
but never says `pnpm install --frozen-lockfile` in that clone (only 7.3 mentions it for the second clone). Run as
written, every row M1-M6 exits 254 with `Command "vitest" not found`: a non-zero exit that reads as "red" for all
six mutations. Section 7 also offers `pnpm --filter @academy/web test` and `pnpm --filter @academy/web typecheck` as
the whole-suite and typecheck commands; neither builds `packages/*/dist` (turbo `^build`), so in a fresh clone they
fail with 12 unresolved-package files and TS2307 for `@academy/db`. They pass in the worktree only because an old
dist happens to match. The M6 row's expected-red list also missed the idle-notifications test.
Rule: Before handing a procedure to the tester, run it once from an empty clone exactly as written, and prefer the
CI command forms (`pnpm test`, `pnpm typecheck`) to package filters that skip the dependency build.

### 2026-11-17: Red/green isolation proved by the branch diff, while PR CI runs on a merge with a moving main (#201, judge_design round 1, architecture)
Design 4 claims "`git diff c4 c5 --stat` shows only ci.yml, so A is the only difference between red and green". CI runs
only on `pull_request` (ci.yml:3-6), which checks out `refs/pull/<n>/merge`, recomputed against main's head at each
push. C-red (push 2) and C-green (push 3) are 20+ minutes apart, and parallel worktree sessions merge into main, so the
two runs can test `merge(main, c4)` and `merge(main', c5)`: a main change to the e2e specs, the workspace service or
ci.yml would then sit between red and green, and the evidence would credit it to A. Same design: the dictated step name
and comment "Interfaces created from here on get no IPv6" are false for interfaces created in new container namespaces
(every container's lo keeps ::1; `net.core.devconf_inherit_init_net=0` resets IPv6 settings in a new netns); `default`
covers the runner's own namespace only.
Rule: A red/green pair on PR CI is isolated only when both runs have the same base SHA; the tester reads it from each
run (checkout log `Merge <head> into <base>`) and the design says what happens when they differ. A dictated comment
about a sysctl names the namespace it applies to.

### 2026-11-17: D-red success line matched reporter-coloured text in Playwright JSON (#201, judge_design round 1, operations)
Design 5.1 decides D-red by "first error message contains `not hydrated (1 matching elements)`" in `e2e.json`. Playwright
1.64.1 starts every worker with `FORCE_COLOR=1` (runner/index.js, WorkerHost), and the JSON reporter keeps the message
as is (`formatError` strips ANSI only from the snippet). `toBe("hydrated")` highlights the changed parts of the received
string, so the message holds `\u001b[7mnot \u001b[27mhydrated\u001b[7m (1 matching elements)...`: the substring never
matches in `errors[].message` or `error.message` (scratch run: raw=false, stripped=true), and the success line can never
print. Same design: "every printed line is fe80 on veth/br" and "timestamps inside the window" were left to reading,
although 4 says every decision is a step conclusion or an exit code.
Rule: Before a design decides on text inside a Playwright JSON report, run one failing scratch test through the same
reporter and matcher and match the stripped message (`/\u001b\[[0-9;]*m/g`); every tester decision gets a command whose
output is the success line.

### 2026-11-17: Round-2 fix gave commands to the two named C-red decisions, not to the rest of the class (#201, judge_design round 2, operations)
Round 1 found two C-red decisions left to reading; round 2 added commands for exactly those two, and section 4 again
says every decision is a step conclusion, an exit code or a command with a success line. Three are still read by eye:
"`head` is the commit pushed for that run" (base step 2, the check that a run tested what was pushed, which the BASE
SAME pairing relies on), "`grep -c '^\['` >= 1 and equal to the N of the scan's first line" (C-red), and
"`git diff c4 c5 --stat` shows only ci.yml" (C-green). Each needs one line of shell that prints a success line.
Rule: When a finding names examples of a class (decisions without a command), fix the class: list every tester
decision in the design and give each one its command and success line before claiming "every decision" in writing.

### 2026-11-17: Dictated guard message says every address line flushes Chromium, against the design's own F3 and R2 (#201, judge_code round 1, architecture)
Design 3.2 dictated the scan failure text "... Chromium flushes its socket pools on each", and the coder printed it
(scripts/netlink-guard.sh:148). R2 says RTM_NEWADDR counts only when the address is new or its ifaddrmsg differs, and
IPv6 temporary addresses are excepted; the design's own F3 row says a pure lifetime refresh "may not flush, deciding that
needs evidence". The guard deliberately fails on a superset, so in exactly the F3 case (an eth0 refresh at 3 AM) the
message tells the reader a flush happened when it may not have. The #121/#156 lesson again, this time in an error text.
Rule: A dictated error message is a factual claim; when the check is a deliberate superset of the harm, the message says
"may" and names the superset, and it is read against every failure-mode row of the same design before judge_design.

### 2026-11-17: Red control by JavaScript off also stops the inline streaming scripts, so streamed boundaries never show (#201, judge_code round 1, architecture)
Design 5.1 counted the three not-found F6 waits and the ordinary-arrival wait as driven red by D-red, on the premise that
not-found reaches the wait through SSR-only asserts. With `javaScriptEnabled: false` the inline `$RC` swap scripts do not
run either, so the not-found boundary stays in a hidden div: the three 404 tests failed at :41 before the wait, and the
ordinary-arrival wait went red with 0 matches instead of 1. The real failure the waits guard (a chunk that fails while
inline scripts run) does not have this effect.
Rule: Before choosing "JavaScript off" as a hydration control, list which targets live inside a streamed boundary
(notFound(), Suspense, async pages) and either pick a control that keeps inline scripts (abort `/_next/static/chunks/**`)
or name those sites as not driven red in the design.

### 2026-11-18: Real-daemon control counted a run green from the JSON report, which vitest writes before the global teardown (#181, judge_design, operations)
Design 7 step 3 judged the 20 I-conc-docker runs by `numPassedTests == 1 && numFailedTests == 0` in each JSON file and
only echoed a non-zero exit code. vitest 5.0.5 runs `_teardownGlobalSetup` in `Vitest.close()` (cli-api chunk, line
13232), after the reporter has written the file. So a run whose `teardownRun` (harness.ts:349-367) found the sentinel
or an owner object missing, or a run cut by `timeout` before teardown, still reads as a pass, and no step checked the
daemon for leftover run-labelled objects after the loop. The brief asked for checked teardown.
Rule: When a control's evidence comes from a test runner's report, check when the runner writes it relative to the
teardown, and make the pass criterion include the exit code and a post-run listing of the objects the run may leave.

### 2026-11-18: A "no new test, same outcome as today" failure row was wrong about what the new re-create does (#181, judge_design, architecture)
Design 4 row F8 said a re-create that succeeds after another process removed the container gives "the same outcome as
the caller's retry of the ensure". It does not. The retry runs `ensureVolume` first. The re-create in the adopt loop
does not, and the container body mounts the volume by name with no `VolumeOptions.Labels` (`spec.ts:104-110`). So if
the other process's `DELETE` (`runtime.ts:165-172`, container then volume) removed the volume too, Docker creates an
unlabelled volume during our create. Every later ensure of that key then fails `ensureVolume` with
`WorkspaceIdentityMismatchError` until someone removes the volume by hand. Today the same race exists only in the
milliseconds between `ensureVolume` and the first create, and the adopt path ends in `ContainerNameUnresolvedError`, a
clean retry. The re-create keeps that window open for up to 5 s.
Rule: When a design adds a retry of a write, list what the caller ran before the original write (ensures, checks) and
say for each one whether the retry still holds it. A row that says "same as today" has to name the call path it is
compared with.

### 2026-11-18: The recorded residual window was sized as "a few milliseconds"; it lasts until the daemon mounts the volume (#181, judge_design round 2, architecture)
Rev 2 records the remaining F8 race in the ADR-0010 consequence bullet as "the few milliseconds between the two
calls" (ensureVolume, then the container create), and F8, K8 and Q4 say the same. A remove can delete the volume until
the daemon takes its reference on it, and that happens inside our create at `setHostConfig` (moby v28.0.4
`daemon/create.go:203` -> `registerMountPoints`, `daemon/volumes.go:213-221`, `WithCreateReference`), after
`newContainer` (:166) and `CreateLayer` (:189). Before the reference, `VolumeStore.Remove` (`volume/service/store.go:809`
`hasRef`) lets the remove through. `CreateLayer` is the slow part of a create under load, the very duration #181 measured
beyond 375 ms. So the window is the create's pre-mount time, not milliseconds, and the ADR would record it too small.
The design's own F8 cites `create.go:203` and the findings cite `:189` before it. (Round 1's architecture finding said
"milliseconds" too; it was wrong in the same way.)
Rule: When a design records a residual race window in an ADR, end it at the point the other side can no longer act
(here: the daemon's volume reference), read the daemon code up to that point, and state its length in the terms of the
slow steps on that path.

### 2026-11-18: Test plan retagged a shared image name to fake a leftover the shim could fake (#176, judge_design round 1, security)
Design 5 T2 ran `docker tag node:22.23.4-alpine academy-web:t31` and later `docker image rm academy-web:t31`, gated only
by the T0.2 check run before pnpm install and T1. `docker tag` moves an existing tag without error, so a `:t31` image
another session built in the meantime would lose its tag, and the step 4 "only Untagged" check cannot see that. The
shim already refuses that `image rm`, so the real tag adds no coverage: the listing is the only thing it feeds.
Rule: A test plan fakes a state in the shim it already has before it writes to Docker. A write that is still needed
names an object the run created and checks right before the write that the name is free.

### 2026-11-18: Test plan prescribed a counter reset the orchestrator's dry-run could not run (#176, judge_design round 1, operations)
Design 5 T0.6 resets the shim counters with `rm -rf "$S/state" "$S/calls.log"; mkdir -p "$S/state"`. In the
orchestrator's dry-run the Claude Code safety check refused that `rm -rf` on a variable path, and the run went on with
per-run dirs plus `ln -sfn`, which the design does not describe. A tester who improvises the reset can leave a real
`$S/state` directory, where `ln -sfn` puts the link inside it and old counters carry over, so T1a stops at
`STOP preflight listing failed` before the trap and T2 loses its preflight bypass. Each run's `calls.log` is also
overwritten by the next one, so the `image rm` count cannot be checked afterwards.
Rule: Each step of a test plan is run once as written before the design goes out, and any state reset uses per-run
directories (no `rm -rf` on a variable path) with a check that the reset worked before the run starts.

### 2026-11-18: T3 recovery triggered by a later listing, not by the run's own evidence (#176, judge_design round 2, security)
Revision 2 T3 step 5 runs `compose -p academy-t31 down --remove-orphans` and `image rm` of the `:t31` refs when "a
`left behind` line, or the T0.2 listings print something". The second trigger fires on objects T3 never created: if
another session (another worktree runs the same script with t31) starts between step 2 and T3's preflight, T3 prints
`T31 STOP leftovers of academy-t31 exist`, creates nothing, and the recovery then tears down that session's stack and
images. The same holds when such a session starts after T3's own `RESULT OK` and before the post-run listings. T3 also
has no exit-point rule for the preflight STOP lines that T1/T2 have.
Rule: A recovery step removes only what the run's own log proves the run created and left (here: teardown ran, no
preflight STOP, a `left behind` line); objects a later listing shows without that evidence are reported, never removed.

### 2026-11-18: Revision 2 named per-run dirs that already exist under the scratch root (#176, judge_design round 2, operations)
Revision 2 T0.6 says each run gets "a name not used before (T1a, T1b, T1c, T1d, T2, T2b)", but `$S/T1b` and `$S/T1d`
already exist with filled `state/` from the orchestrator's round-1 dry-run. At T1b the reset chain stops at `mkdir`,
`$S/state` still points at T1a's counters, the emptiness check fails and the tester stops. Fail-closed, but the plan
is not executable as written. The T3 recovery also re-checks only the four T0.2 listings, which omit the
`academy.workspace.instance=t31` ps/volume/network listings the script's preflight (:64-73) checks, so a leftover probe
workspace (`api ensure`, :373) survives `compose down` and the recovery reads clean while the next run STOPs.
Rule: Before naming run directories, `ls` the scratch root and pick names that are absent; a recovery's closing check
lists everything the script's own preflight lists.

### 2026-11-21: Course id boundary rule scoped to "a URL's course id" while server actions take it as an argument (#219, judge_design round 1, security)
The #219 ADR-0009 amendment (plans/219-design.md:184-186) checks the id form and looks the id up among listed names
only for "a URL's course id", and says a lesson page's server actions read "the URL's course" (:182). The lesson
actions take `courseId: unknown` from the browser (`apps/web/app/(app)/courses/[courseId]/lessons/[lessonId]/actions.ts:35-89`,
`lib/workspace/environment.ts:98-108`), independent of the page URL, and the not-found page's course id comes from a
mechanism #220 has not chosen yet. A faithful #220 could read the action argument into a per-course read with no form
check, leaving only the fs layer's real-path check between browser input and a joined path.
Rule: A rule about untrusted input names every way the value enters (route params, server action arguments, headers,
API path params) and puts the check in the one function that turns the value into a read, so no caller can skip it.

### 2026-11-21: ADR text justified a decision with a "required" CI job that GitHub does not enforce (#219, judge_design round 1, operations)
The #219 amendment (plans/219-design.md:163-164, also alternative 1 at :35-36) keeps the export failing the image
build on one broken course because "a failing course reaches main only past the required `content:validate` job".
`gh api repos/valmlord/academy/branches/main/protection` answers 404 "Branch not protected" and `.../rulesets` is
`[]`: no job is required, and the 2026-10-28 (#23) entry already recorded this. The real guards are the `content`
job and the `e2e` job's `docker compose up -d --build` both going red, plus the process rule that a PR merges only
on green CI. The same design accepted "a renamed course directory orphans progress, nothing checks this" although
the startup recompute already reads every progress row and folds unknown-course rows into one generic `skipped`
count, so one log line per unknown course id would tell the operator, and renaming back is a recovery the text
never states.
Rule: Every enforcement word in ADR text ("required", "blocked", "only past") is backed by a quoted API or file
answer in the design; a silent data-orphaning residual names the log line that reveals it and the recovery step.

### 2026-11-21: Amendment replaced a sentence by ordinal alone, with two counting conventions in one entry (#219, judge_design round 1, architecture)
The #219 amendment (plans/219-design.md:165) says "Item 2's first sentence reads ..." without quoting the sentence it
replaces, and section 6 does not list it among the byte-for-byte quote checks. The same entry calls item 1's "The web
server reads ..." its "second sentence" (:157), counting the bold title "Runtime reads of an allowlisted copy." as
sentence one, but calls item 7's "An unreadable or invalid ..." its "first sentence" (:146), not counting "Failures.".
By the item 1 convention, item 2's first sentence is the title "The allowlist, by structure.", so the replacement
target is ambiguous in an ADR whose original text stays and whose amendment "wins once accepted".
Rule: An amendment that replaces text quotes every replaced sentence whole, never an ordinal alone, and the coder's
quote check lists every replacement in the entry, counted against the entry's replacement bullets.

### 2026-11-21: Class sweep named three operator signals, the test list covered only some of them (#219, judge_design round 2, operations)
Revision 2 of the #219 design (plans/219-design.md:63-65) lists the signals for a failing course and a root failure:
the web request log line (item 7, now naming the course id), the recompute line and the reconcile line, each also
naming the root on a root failure. The #220 test list (:408-425) asserts the recompute line for failing course B,
the unknown-course line and placeholder, and the reconcile line naming a failing course, but nothing for item 7's
web line (`apps/web/lib/course/server.ts:18`, no test matches `course read failed` today) and nothing for any of the
three root-failure lines, whose meaning #220 changes (a missing `course.yaml` is no longer a root failure). A signal
with no test can lose its course id in #220 and every judge would still pass.
Rule: When a design names log lines as the mitigation for an invisible state, the follow-up test list has one
assertion per named line and per variant (course failure, root failure), counted against the sweep.

### 2026-11-21: Guarded a dialog test on the owner's stack by one identifier, and closed a fetch list with no check (#206, judge_design round 1, security)
Design D1 put a test that opens the reset dialog outside the DESTRUCTIVE_E2E gate, so it runs on Stepan's plain
`pnpm test:e2e` against his real firstLesson workspace. The only "never press Сбросить" check was
`rg resetConfirmLabel`, a form check: `dialog.getByRole("button").last().click()`, a `/Сбросить/` name regex or an
Enter after a focus move all pass it and reset his folder. The same test plan said the builds "may fetch exactly"
two images, "nothing else", but its read script keeps only turbo-prefixed lines, so no command ever looks at a build
line, and section 4.2 claimed "nothing touches any object this run did not create" while both Dockerfiles write the
shared `id=pnpm` BuildKit cache mount and `pnpm install` in W and C writes the host pnpm store.
Rule: A safety property of a test that runs on the owner's stack is checked by its effect (list every interaction
call in the test and its helpers, the set must equal the prescribed one), never by grepping one name; every closed
"only X" list in a test plan has a command whose output decides it; an absolute "touches nothing it did not create"
names each shared write (cache mounts, package stores) as an explicit exception or is not written.

### 2026-11-21: Red-set prediction ignored Playwright project dependencies (#206, judge_design round 1, architecture)
Design 4.4 predicted for R "skipped + did not run = B" and for N two failed tests (E-live-reset and E-reset-cancel), and
D1 said a failure in lesson.spec "fails only this test". playwright.config.ts:107-112 makes `terminal` depend on
`chromium`, and Playwright 1.64.1 runs a project only when every dependency project passed (runner/index.js:6757-6759,
6773-6775). So one red chromium test turns the whole terminal and terminal-webkit projects into "did not run":
E-reset-cancel never runs in N, and both R and N would read NOT AS EXPECTED and stop the tester on a correct product.
Rule: Before predicting a red set, read the runner config's project graph (dependencies, serial mode, shards) and the
runner's rule for dependents of a failed project; list every test that the failure stops from running.

### 2026-11-21: Error-block anchor matched by the test's own title, and a wait with no command (#206, judge_design round 1, operations)
Design 4.4 R checks that E-live-reset's error block has "a line containing `under the reset dialog` and not `notices
shown`". The block starts with the failure header, and the test title "...stay announced under the reset dialog
(AC51)" is in it, so the header alone meets the check when the second read fails (scratch spec, Playwright 1.64.1:
header line plus `Error: under the reset dialog, notices shown`). The check cannot tell the first read from the second,
and 4.6 claims it does. The same read filters the log down to turbo-prefixed lines before it extracts the `T32` lines,
which carry no prefix, and the 60-minute hang limit gives no command that waits. The project-dependency part of the
red sets is the architecture entry above, found in the same round.
Rule: A log anchor that tells two failures apart matches the full message line (`^ *Error: <message>$`), is checked
against the test title and header, and is run once on a scratch failure of each kind. A read names which stream each
item comes from, and a time limit on a background run comes with the literal bounded wait command.

### 2026-11-21: Self-test expectations named a subset of items, and one of them wrongly (#206, judge_design round 2, operations)
Design r2 4.8 says K1 read in mode R gives "C6 OK and C7R OK (C1, C2, C3 BAD)". The read's C1 takes K1's own rc file,
which holds `rc=1` (K1 fails on purpose), and mode R expects `rc=1`, so C1 is OK, not BAD; C4 (passed 0, not Pc-1, no
`did not run` line) and C5 (setup+chromium line count) are BAD and not listed. X3, X5, X6 and X8 also turn further
items BAD (X5 changes a ✓, so C4's passed-equals-✓ count breaks too) while 4.8 allows other BAD items only "where
listed". 4.8 then says a self-test that comes out otherwise stops the tester before R, so a correct read stops the
run. The same section asks for one Bash call per poll of up to 540 s without naming the call's timeout; the tool's
default is 120 s.
Rule: For each read self-test, write the full expected vector (every item OK or BAD) derived from the doctored input
and the rc file actually passed, or state that only the named items are judged; a poll prescribed as one tool call
names the call's timeout, above the loop's own bound.

### 2026-11-21: One doctored self-test input with no before/after check, while the design claims all have one (#206, judge_design round 3, operations)
Design r3 4.8 X7 builds `206-x7.log` by appending a line to G's log and states C2 OK because "the last T32 line is
still `T32 RESULT OK`", but X7 has no precondition before or after the edit: nothing checks that G's log ends in a
newline (otherwise the line joins `T32 RESULT OK`, C2 turns BAD and a correct read stops the run), that `alpine:3.20`
is absent from G's log and present once in the copy, or that the `^T32 ` lines are the same in both. X5s, X10 and K4d
each have both checks, and F16 says "preconditions on every doctored edit", so the claim is false for X7.
Rule: Every doctored input, an append included, gets a command before the edit and one after it that prove exactly
the change the expected vector assumes; list the doctored inputs and tick each one off before claiming "every".

### 2026-11-21: Dropped the only self-test of a check moved into C5, while C5's clause is the sole guard (#206, judge_design round 3, architecture)
Design r3 drops C6 and X6 and says a second failed test in R or N "is a second ✘ result line, which C5's exactly one ✘
reads BAD". No kept self-test makes C5 BAD through that clause: X9 is BAD on "terminal lines, no ✘", K2-R and X10 on
"count 1, no E-live line". A C5 without the "exactly one ✘" and "E-live ✓" clauses prints the same vectors, passes every
self-test, and reads an R or N log with a red E-live, or any second red chromium test (F11), as AS EXPECTED; C1, C2,
C7R and C8 are the same in that log. 4.8's own rule ("a self-test exists where a wrong read could report OK on a red
result and no other kept check would catch it") keeps exactly this case, as it kept X5s for the skip.
Rule: When a scope cut moves a guard from a dropped check into a clause of a kept one, find a kept self-test whose
expected BAD comes only from that clause; if none, add one, and list which clause each kept self-test's BAD isolates.

### 2026-11-21: Fetch list command omits the resolve and FROM line forms tester.md names (#206, judge_design round 4, operations)
Design r4 4.2 says the image fetch list is closed per tester.md:60-70, but its grep keeps only `load metadata for`,
`Pulling from`, `[auth]`, `naming to` and `unpacking to`. tester.md defines the closed build case by every resolve,
metadata, fetch, auth/pull-token or `FROM` line. On two real isolated-stack logs (#216, 2026-11-21) the
`docker/dockerfile:1` frontend shows up only as `resolve image config for docker-image://docker.io/docker/dockerfile:1`,
which the command never prints, while the allowed `load metadata for docker.io/docker/dockerfile:1` never appears.
So the one fetch the list allows for the frontend is never observed, and a different frontend or base would not be
either.
Rule: Before closing a fetch list with a grep, run that grep on a real build log from the same recipe and check that
every line form the governing rule names (resolve, metadata, auth, FROM, naming, unpacking) is in the pattern and
each allowed entry actually appears in the output.

### 2026-11-21: Bounded leftover slot-uid processes by "the next start kills them", against a same-uid killer (#199, judge_design round 1, security)
The #199 rebuild says the slot's next start is the backstop for a failed cleanup, that "two checks never share a uid",
and in ADR-0002 item 12 "Cleanup" and S199-10 that leftovers live "until the slot's next start". The cleanup and the
setup are themselves processes of the slot uid, and residual (1) puts learner code under that uid. A learner process
that loops `kill -9 -1` kills the cleanup and every later setup before their own kill line (exit 137, uncounted
not-started), so it runs until the container stops; `kill -STOP` turns the cleanup into `timed-out`. The 137 row named
only the OOM killer and a container stop. The #163 round-2 entry had already made the prelude kill the guarantee
against a leftover reaching the next check's `checks/`.
Rule: For every guarantee that rests on one process of uid U killing all others of U, list the processes of U the
adversary controls, ask what they do if they act first (kill, stop, ptrace), and state the bound that holds then.

### 2026-11-21: Mutation rows whose named assertion cannot go red, and fake-clock rows shipped with no negative run (#199, judge_design round 1, architecture)
The #199 rebuild maps every mutant to "the exact test and assertion that goes red" and procedure 21 rejects a red at
any other assertion, yet two rows fail that on paper. RC9b's named "settle(250): 1" stays 1 under a 100 ms period,
because the design's own settle model schedules the next poll only after the inspect crosses the socket in the real
barrier; the difference appears one step later, at an assertion with no message (the round-13 RC9 class again).
I-c13 asserts setup `not-started` before "exitStatus 123", so under M26 (plain `cd`) the setup starts and the
unnamed first assertion fails before the named one runs. The design handed every RC negative run to the coder
instead of running them, and stated "a container stop gives exit 137 `killed`" without a measurement, although Docker
unregisters a container's execs when it exits, so the inspect answers 404.
Rule: For each mutation row, walk the test's assertions in order under the mutant and confirm the first failing one
is the named one; run every fake-clock row against its mutant before the design ships, not after.

### 2026-11-21: Procedure 21 compared Docker objects of other sessions, and four mutation rows could not be decided as written (#199, judge_design round 1, operations)
The #199 rebuild of procedure 21 lists every `academy.workspace.test-run` object and every managed container. It then
requires "equals before" and "managed containers show only instance `local`". On the shared daemon the before-listing
already held another session's `wks-t31-*` container, and that container vanished during the rehearsal with no action
of the run. Step 8 was false before anything ran. The same design had more steps that do not hold:
- M26's red test asserts setup `not-started` before the named "exitStatus 123", so the mutant goes red at the wrong
  assertion.
- Ten RC rows name no assertion message for the FAILLINE rule.
- `-t '<name>'` breaks on I-c4's apostrophe.
- Q5 needs `terminate` before the coder wrote it.
Rule: A procedure's Docker checks compare only objects carrying the run's own id (the printed `run <id>`, instance
`t<id>-*`). For every mutation row, walk the red test's assertions in order under the mutant and confirm that the first
one to fail carries the row's message. Run every dictated command once with the real names in it.

### 2026-11-21: Rev 2 Done gate fails on main, and the slot-trust cost omits the restart trigger (#199, judge_design round 2, operations)
The #230 Done line runs `rg '\p{Cyrillic}'` over the five ADR files whole. On main before #230 changes anything, it
prints 13 lines of quoted UI strings (ADR-0007, 0010, 0011), so the gate can pass only if accepted product text is
deleted. The #230 issue body also kept an older Done line than the design's. Separately, the slot-trust "cost"
paragraph names only results other than `clean` and calls them rare. By the same rule, every service restart makes
the first check in each adopted workspace fail uncounted and stop the container, which ends the terminal. That
trigger is routine (every deploy), and Stepan accepts the rule without it being stated.
Rule: Run every dictated gate on today's main before sending it. A gate that is not red on main by design checks
added lines only (`git diff -U0 main | rg '^\+'`). When a rule's cost is stated for Stepan, walk every trigger of the
rule, including service restart and deploy, and name the most frequent one.

### 2026-11-21: The #230 Done block renders as other commands, and option B leaves the trust read unlocked (#199, judge_design round 3, operations)
The block the orchestrator pastes into #230 puts the gate commands on indented plain lines with no code fence. GitHub
renders them as Markdown, so `\+`, `\(` and `\)` lose their backslashes and `<n>` is dropped. The rendered H4 regex
`follow-up\s+issue)` is an rg parse error, `|| true` hides it, and H4 prints FOLLOWUP-OK with the placeholder still in
the file. Separately, ADR-0010 item 14 does not say that a run request reads the start record under the workspace lock.
Under option B, two checks of one attempt after a restart can each restart the container, and the second restart ends
the first check with `service-stop`. 9.2.1 then states B's cost for a one-check attempt only.
Rule: Text meant for an issue or PR body puts every command in a code fence and is checked with `gh api markdown`
before it is pasted. A contract rule that decides on in-memory state says the state is read after the lock is taken,
and its cost is walked with concurrent requests.

### 2026-11-21: V2 locked the trust read of run requests only, and asked a non-reentrant lock to be taken twice (#199, judge_design round 4, architecture)
Revision 4 made a run request read the start record after taking the workspace lock. The other stopper in the same
ADR-0010 item 14 paragraph, the stop after a cleanup result other than `clean`, still queues on the FIFO lock and
stops unconditionally. Behind a `PUT W` (the learner's restart from the menu) or, under option B, behind a run request
that already stopped, started and recorded, it stops the fresh trusted container and ends that check `service-stop`.
Separately, item 14 says the run request holds the lock through the stop and start, while item 8 and 9.2.1 say the
stop and start take the lock "as `POST W/stop` and the start path do". `KeyedMutex` is not reentrant: a nested
`mutex.run` on the same key waits for the task that awaits it, and the workspace hangs until restart.
Rule: When a lock rule is added for one actor, list every actor that reads or acts on the same state and give each the
read-after-lock rule; when a rule says "hold the lock across X", read the lock's code and say how X runs inside that
hold (no second acquisition of a non-reentrant lock).

### 2026-11-21: V2's lock hold, implemented through the manager, hangs the workspace and stops every idle stop (#199, judge_design round 4, operations)
The same V2 text as the architecture entry above, seen for its blast radius. Following item 8 ("take it as `POST W/stop`
and the start path do") and 9.2.1 ("the same path that starts a workspace today") inside the hold item 14 asks for
means `manager.stop` or `manager.ensure` inside `mutex.run` on the same key. Measured with a copy of `KeyedMutex`: the
nested task never settles. Every later request on that workspace then queues forever, and since `every` (main.ts)
skips a tick while the previous sweep runs, no workspace is idle-stopped again until the service restarts.
Rule: For a lock rule in a contract, name the call path that runs inside the hold and state its failure on the real
lock implementation; say what is called directly so that nothing takes the lock twice.

### 2026-11-21: The #196 lock obligation banned a call shape, not the hang, and kept an option-B clause for both options (#199, judge_design round 5, operations)
Constraint (i) says nothing calls `mutex.run` on a key it already holds. A run request that holds the lock and awaits a
stop the cleanup path queued on the same key meets that wording and still hangs (measured). The reach sentence named
one workspace and left out the idle sweep, which stalls for every workspace. Test 2 of the same paragraph says "under
option B", and the paragraph is kept whichever option lands, against 9.2's "drop the other option's sentences".
Rule: A constraint written to prevent a failure states the failure's condition (hold and wait on the same lock) and its
whole reach, not the one call that showed it; text kept for every option names no option.

### 2026-11-21: Dictated a component comment that its own failure-mode table contradicts (#216, judge_design round 1, architecture)
Design 1.1 dictates for `scrollable-code.tsx` "Pane split, one-pane switch, window width, zoom and text size all change
the pre's box". The one-pane switch does not: below 64rem both panes share one grid area of `main.lesson-layout`
(no padding), and the hidden pane is `position:absolute; inset:0` of the same box, so the `pre`'s width is the same
shown and hidden; F6 of the same design says exactly that. Zoom also leaves the box in CSS px unchanged while the
`.prose` 70ch cap holds. The coder would copy a false comment (the #121 and #156 lesson again).
Rule: Before dictating a "these all do X" comment, check each listed case against the CSS that sizes the element and
against the design's own failure-mode rows; state the cases where X does not happen and why the result is still right.

### 2026-11-21: "Same width shown and hidden" stated from the tall-viewport grid only (#216, judge_design round 2, architecture)
Round 2 put "the `pre`'s width is therefore the same shown and hidden" into "Verified" and F6, and took the judge's
comment "a one-pane switch ... changes neither the box nor the overflow" into 1.1. At viewport height <= 30rem
(`globals.css:405-408`, rows `auto auto`) the shown lesson pane grows to its content and the document scrolls, while
the hidden pane is `inset:0` of `main` and its `ScrollArea` (`overflow-auto`, `page.tsx:150`) overflows vertically;
with classic scrollbars, which AC75 itself was measured with, the scrollbar narrows the `pre`. The observer still
catches it, so only the dictated text is false; the round-1 wording came from the judge, the "Verified" line and F6
are the architect's.
Rule: A "same box in both states" claim is checked against every media block of the layout (height queries too) and
against classic scrollbars of every scroll container between the element and the grid, before it is written as
verified.

### 2026-11-21: "Their assertions do not change" for a fixture swap that leaks into a later loop iteration (#135, judge_design round 1, architecture)
Design 8.3 replaces every `write(\`${L}/quiz.yaml\`, "q: 1\n")` with a helper that also writes task.md with the
`` **`q`** (квиз): ... `` sentence, and says the assertions of the three affected tests stay. In
`caps the limit of ready quiz and bug-hunt checks at 3` (validate.test.ts:309-326) the fixture is written once before
a loop whose second iteration replaces the checks with a bug-hunt check only and expects `[]`; the task.md sentence
then names "q", which is no quiz check of that lesson, so the new check reports T5 and the test goes red with the
design followed exactly.
Rule: When a fixture change adds a file that a new check reads, trace every test that writes it through each
`withChecks`/loop iteration after the write, and run the old assertions against the new rules before saying they hold.

### 2026-11-21: Merge-order rule without a fetch, ADR text narrower than the code, a miscounted restore criterion (#135, judge_design round 1, operations)
Design section 6 makes `git merge-base --is-ancestor origin/main HEAD` the merge gate for content PRs with no
`git fetch` before it, while main is unprotected (branch protection 404, `allow_update_branch` false), so the check
can pass against a stale ref and nothing else enforces it; the design also does not say where the rule is written
for whoever merges. Section 7's ADR paragraph lists the count markers as "N верных", "N из M" or a percentage and
the restatement as "Квиз: не меньше K из Q", while 3.3 also triggers on "N правильн..." and accepts
"не меньше K верных из Q"; T3 points authors to ADR-0001 item 8 although the form is defined in the amended item 6.
14(d) decides the restore by "the three RESTORED lines" for four mutants (M1, M2, M2b, M3).
Rule: A merge-order rule fetches the ref it compares and names the place it is recorded; ADR text that defines what
a check matches is checked phrase by phrase against the regexes; every counted pass criterion is recounted against
the list it counts.

### 2026-11-21: Prototype run reinstalled the worktree's lesson-schema node_modules; ADR "one word" wider than the code (#135, judge_design round 2, operations)
The r6 mutant run called `pnpm exec vitest` in the scratch prototype, a package outside the workspace whose
node_modules is a symlink to the worktree's `packages/lesson-schema/node_modules`. pnpm's pre-run dependency check
ran a fresh install without the lockfile (`r6/m-before.out`: "Packages are cloned...", `+ vitest 5.1.1`), which
replaced the worktree's tree: `.bin/vitest` is now 5.1.1 while pnpm-lock.yaml pins 5.0.5 (vite 8.3.8 for 8.3.5).
The design still says the prototype ran on 5.0.5, offers `git status` as the proof that nothing outside the
scratchpad changed (git does not see node_modules), and the tester precondition only installs when
`$W/node_modules` is missing, so the coder and tester would run a vitest that CI does not. Separately, amended
item 6 defines a count as "N <one word> из M" while the code accepts only `[а-яё-]+`, so
"Квиз: не меньше 5 tasks из 6." is skipped although the ADR says it is reported; the sweep row calls it "exact".
Rule: A prototype never shares a node_modules with the worktree through a symlink and never runs `pnpm exec`/`pnpm
run` outside the workspace; side effects are proven on node_modules too (`vitest --version` against the lockfile),
not only by `git status`. An ADR phrase that names a character class says the class the regex uses.

### 2026-11-21: ADR clause (e) keeps mid-paragraph terminators; PR comment addresses the author under his own name (#135, judge_design round 3, operations)
Amended item 6 (e) says the paragraph "is split after every `.`, `!` or `?` that is followed by whitespace, and one
`.`, `!` or `?` that ends the paragraph is dropped". Section 3.2 and the code also drop the inner terminator and the
whitespace after it; the clause does not. Read literally with (i) and (j), "... нужно 4 верных." keeps its dot and
" Квиз: не меньше 5 из 6" starts with a space, so neither grammar matches (measured, `jops3/adr-literal.mjs`): the
own sentence of 17 of 18 quiz lessons and every mid-paragraph restatement would be "in neither form" and reported
under (l), while the code reads them. The 7a row (e) is "exact" because its expectations came from the code's
output, not from the clause. (i) "the id part of (g)" also leaves open whether ` (квиз):` belongs to it. Separately,
the section 6 PR comment is posted through gh as valmlord, Stepan's own account, and says "Stepan, ... since you
merge everything here": under the author's name it reads as the author writing to himself (human-text.md), and it
repeats the PR body's "Merge order" section; "minus #135 itself" names the issue number, not the PR's.
Rule: Measure each ADR clause by implementing the clause's literal reading, not by comparing fixture output with
the code; text posted under the author's account is written in his voice and never addresses him.

### 2026-11-21: ADR item 6 (d)/(e) leave out the trimming and the terminator drop the code does (#135, judge_design round 3, architecture)
Read literally, amended item 6 trims only the lines that (d) joins to a paragraph, and (e) splits "after" a
terminator without dropping it or the whitespace after it. The reader trims every line outside a fence (the
first line of a paragraph and every block-start line too) and drops the inner terminator with the whitespace.
So under the clauses, `- Квиз: не меньше 5 из 6   ` (trailing spaces, also a Markdown hard break "  " before
a wrapped continuation), `Квиз пройден. Квиз: не меньше 5 из 6.` (fixture e2-dot) and the own sentence of 17
of 18 quiz lessons are "in neither form" and reported under (l), while the code reads all of them
(measured, `jarch3/bin/trail.ts`). Section 7a marks (d) and (e) "exact" because the expected column is the
code's output, the same method revision 3 says it removed. Also (i) "the id part of (g)" does not say
whether ` (квиз):` belongs to it.
Rule: Each ADR clause that describes text processing names every transformation the code applies (trim,
drop, normalise) at every place it applies, and is checked by an implementation of the clause's literal
reading run over table C, not by the code's output.

### 2026-11-21: Revision-4 ADR item 6 still calls 13 of 18 own sentences "not in the first form" (#135, judge_design round 4, operations)
The amended paragraph (design section 7) gives the own-sentence form as `` `<id>` (квиз): Q вопросов, нужно K верных. `` and then says a sentence that begins with `` `<id>` (квиз): `` "but is not in the first form" is reported. 13 of the 18 course sentences are not in that form literally ("вопросов-сценариев", "нужно не меньше 5 верных", words before "нужно") and the code reads them with 0 issues (run on a prototype copy: `` `closed-environments-quiz` (квиз): 6 вопросов-сценариев, нужно не меньше 5 верных. `` and "... 6 вопросов про всё подряд, нужно 5 верных." give 0 issues). The next bullet, "Counts written another way are not recognised, and their sentences pass unchecked", is false for anchor-led sentences: "`closed-environments-quiz` (квиз): шесть вопросов, нужно пять верных." and "..., нужно 5/6." are reported (T4). Section 7a ran only examples that agree with each sentence, never the course's own variants A, C, D against the sentence that says what is reported.
Rule: For every ADR sentence that says what is reported or what passes, run the course's own variants and the other bullets' examples against it, not only the sentence's own examples.

### 2026-11-24: Issue text made the source of a file path with no form check (#221, judge_design round 1, security)
plans/221-course-reference.md Q1 makes "the `<course-id>` of the "Module / lesson" path in its issue" the course
of a task and builds `docs/courses/<course-id>/reference.md` from it. valmlord/academy is public and the
module.yml form is open to any GitHub account, so that field is untrusted text, and it now reaches roles that have
Bash (content-researcher, practice-designer, student). The design states no form for the value (one path segment,
an existing directory directly under `course/`, ADR-0009 item 6), no "ask on mismatch", and no rule that the value
is data and never pasted into a shell command. F3 even says the orchestrator's prompt carries the path, which
contradicts Q1 naming the issue as the source.
Rule: When a design turns issue or other untrusted text into a path or argument an agent uses, name one source,
state the accepted form and the existence check, say what the role does on anything else (stop and ask), and
forbid interpolating it into a shell command.

### 2026-11-24: Tester grep could not see .claude/, and a count check could not fail (#221, judge_design round 1, operations)
T1 of the #221 tester plan ran `grep -rn ... .` from the product worktree root and expected the one historical
`./.claude/feedback/...` line. In an agent's Bash `grep` is a shell function that runs ugrep with `--ignore-files`,
and the product `.gitignore` ignores `/.claude/`, so every process-repo hit (CLAUDE.md, the content briefs) is
silently dropped: the check meant to catch stale pointers in the process repo saw none of it. T2 also expected
"at least 1" `_contract.md` per brief, but each brief already names `_contract.md` once in its load list, so the
check passed before any edit.
Rule: A tester grep across both repos uses `command grep` (or `git grep` per repo), and every expected count is
checked against the current tree first: if the unchanged tree already meets it, the check cannot fail.

### 2026-11-24: #220 design obliges #241 to add the stub course #241 ruled out, and claims the proxy matcher covers every app path (#220, judge_design round 1, security)
`plans/220-design.md:213` ("the content team adds the #217 stub only with #241") and `:319` ("the stub course added
together with it") hand #241 a second course in `course/`, while #241's own text decides the two-course e2e runs
against a fixture root "not a stub course in `course/`, so the learner never sees a test course". #220 is not the
owner of that choice. `:139` says the matcher `proxy.ts:36` "already covers every app path"; the negative lookahead
`(?!_next/static|_next/image|favicon.ico)` is unanchored, so `/favicon.ico/courses/...`, `/_next/staticX/...` and
`/_next/imageX/...` reach the `[...missing]` catch-all with no proxy run, and a client-sent `x-academy-pathname`
arrives at `not-found.tsx` untouched. The read function bounds the harm, but the boundary claim was wrong and no
test pins the unproxied case.
Rule: An obligation handed to another issue is checked against that issue's decided text before it is written; a
claim that a guard covers "every" path is checked against the guard's actual pattern, with the paths it lets through
named in the failure modes.

### 2026-11-24: #220 seam drops a top-bar link the design says it keeps, and leaves a seam result undefined (#220, judge_design round 1, architecture)
`plans/220-design.md:122` sets the layout's `courseId` to undefined for every failure, while today
`layout.tsx:20` passes `error.courseId`, set once `course.yaml` parsed (`read.ts:111,116`): a course whose
`module.yaml` or `lesson.yaml` fails loses its "Курс" link in #220, yet `:268` says "No page ... change beyond
A218-12's action rule; `TopBar` keeps `courseId`". The change was forced by `CourseReadError.courseId` becoming the
directory name (always known), which the design noticed for L1 (`:37`) but did not follow to the case it now
changes. `firstReadableCourse` (`:100-102`) returns the first `course`, else "the first failure", but a root whose
listed names are all non-slugs gives `courseById` only `not-found` (form check first), so there is no failure to
return and the typed `CourseRead` result is undefined; T8 does not cover it, and `readEveryCourse` calls the same
root a failing course. `:316-318` also tells #241 to cache `readEveryCourse` as one unit, which is a mechanism #241
owns and reads against item 8's "cache() per course id".
Rule: When a design changes what a field means, list every reader of the old meaning and say what each now shows;
every branch of a seam's typed result is defined for every listing, non-slug names included; obligations for
another issue state the rule with its ADR pointer, not the mechanism.

### 2026-11-24: #220 rework restates an ADR rule for #241 wider than the ADR says it (#220, judge_design round 2, architecture)
Fixing A3 (an obligation dictating #241's mechanism), `plans/220-design.md:327-329` now obliges #241's dashboard and
"Другие курсы" to read "only through the one per-course read function (item 8; no second id path)". ADR-0009 item 8
puts that rule on "every course id that arrives with a request"; the dashboard and "Другие курсы" take their ids from
the root's listing, not a request. Item 8 also says "Другие курсы" reads only "the `course.yaml` of each other
course", while the per-course read function (`readCourseById`, section 1) reads the whole tree, so the obligation
cannot be met as written: #241 must either read other courses' modules (breaking item 8) or add a second function
(breaking the obligation). The dashboard via `readEveryCourse` would also not be "the one per-course read function".
Rule: When an obligation cites an ADR item, quote the item's own scope (whose ids, which files) and check every
reader the obligation names can meet it; shortening a rule must not widen whom it binds.

### 2026-11-25: #240 decision 1 reasoned for one of the two "invalid" branches only (#240, judge_design round 1, architecture)
Decision 1 removes stopped containers with invalid labels "or labels naming another workspace than the container's
name" (`reconcile.ts:42-45`) whenever the root reads. The ADR-0002 text (6.1, "because invalid labels name no course")
and the dictated `classifyContainer` comment ("Labels that parse to no workspace name no course") give a reason that
is true only for `parseWorkspaceLabels` returning `invalid`. A name-mismatch container has valid labels that do name a
course; when that course fails, the ADR's own "keeps every stopped container of a failing course" reads as keep while
the code removes. No test pins that case (C3, A2 use `invalidContainer` with no key labels), so option C, which the
design rejects, passes every listed test.
Rule: When a branch merges two conditions (`a || b`), state the decision's reason and pick its test for each
condition separately; the case where a rejected option would differ needs its own test.

### 2026-11-25: #240 design keeps the probe's "no lesson" message for a course root failure (#240, judge_design round 1, operations)
Decision 6 (`plans/240-design.md:195-198`) changes `services/workspace/test/network/api.mjs` to `readEveryCourse`
and, for a `root-failure` result, prints the existing `API FAIL no lesson with a workspace in the course` and exits 1.
Today a root failure throws out of `readCourseLessons` and the CI step shows the `CourseReadError` with file and
reason; after the change the CI e2e step `workspace service reaches Docker` (`ci.yml:174-175`) would tell the
operator the content lacks a workspace lesson when the root could not be read, the one distinction #240 exists to
give. The design mapped a new failure value onto an old message without asking whether the message still tells the
truth.
Rule: When a new result kind reaches an existing diagnostic, check the message still names the actual cause; a root
failure prints the root error's message, never a content message.

### 2026-11-25: Probe O1 fix covered the root failure but not a root whose every course fails (#240, judge_design round 2, operations)
Round 1 failed the probe for printing "API FAIL no lesson with a workspace in the course" on a root failure. Decision 6
of round 2 gives `root-failure` its own line, but a `courses` result whose entries are all `course-failure` still
falls through to "no lesson with a workspace", and the course's read error is dropped. The live and CI root holds one
course (`course/ai-for-developers`), so that course failing is the likelier way the probe meets a broken course, and
its line names the wrong cause.
Rule: When a finding is "this failure line names the wrong cause", give every failure the result type can carry its
own line (root failure, every course failing), not only the case the finding named.

### 2026-11-24: The sort prescribed for determinism was a no-op on the listed objects (#239)
plans/239-design.md:110 sorts the `readdirSync(..., { withFileTypes: true })` entries "by name" and D10 (:87)
prescribes "the default `Array.prototype.sort`". On `Dirent[]` the default sort compares `"[object Dirent]"` strings
and keeps readdir order, and it typechecks. APFS already lists names in order (measured), so no test on the Mac can
go red; on CI's ext4 the order is hash-based, so T5 and T6 (two issues each, `toEqual`) would be red or green by
file system. The web sorts the names after `.map((entry) => entry.name)` (node-fs.ts:80-83).
Rule: When a design prescribes an ordering for determinism, name the value being sorted (strings, not entries) and
say on which file system the guarding test can actually go red.

### 2026-11-25: Mutation rows whose input never reaches the mutated line, and a wrap check that cannot pass (#241, judge_design round 1, architecture)
M2 (readOtherCourses calls readListedCourse) names U4 as red, but U4 runs on the default fixture, where
`broken-course` claims `fixture-course`'s id and readListedCourse returns at the id check (courses.ts:103) before
any module.yaml: the file calls are the same under the mutation, so U4 stays green. M3 ("keep the title when the id
check fails") can only be made inside the shared readCourseFile, which also turns the existing failing-course page
tests and U8 red, against the row's "every other test green". E6 asserted "more than one client rect" on the course
crumb, whose `a` is a flex item of `BreadcrumbItem`'s `inline-flex` li (breadcrumb.tsx:29-36), so it is blockified
and has one rect however many lines it wraps to. The AC map also claimed lesson AC76's one-pane clause from two
tests that both run in two panes.
Rule: For every mutation row, trace the named test's fixture to the mutated line and list the full red set; for a
layout assertion, check the measured element's computed display in the real component before choosing the metric.

### 2026-11-25: Test API outside the project's lib, a mutation row no test of its name catches, and a pointer to an issue body not read (#251, judge_design round 1, architecture)
The element-id property test prescribes `fc.pre` on `isWellFormed()` (plans/251-design.md:189-190), but apps/web
compiles with `"lib": [..., "ES2023"]` (tsconfig.json:4) and includes every `**/*.ts`; `isWellFormed` is ES2024, so
TS 7.0.2 rejects it (TS2550) and commit 2 does not typecheck. M4 ("error block appended after the loop") names V2
red, but V2 puts both failing courses after the only readable one, so the appended order equals the in-place order and
V2, named "puts each failing course in its list place", cannot fail on it. The ES1/ES2/ES10 e2e is pointed at #255
(:18, :333) while plans/255-issue.md, a binding input, names only the fixture-stage lever and the ES7/RG2 e2e, and
Question 3 says that body was not read. R1's question also hides that the no-Card-before-and-after case regresses
today's focus on `main` (page.tsx:33-36, :48).
Rule: Check every prescribed API against the package's tsconfig `lib`; for each mutation, confirm the named test's
arrangement orders or values differ under it; read the body of every issue a pointer names before writing the pointer.

### 2026-11-25: "Neither lever can stage it" written from the glob, not from the container (#251, judge_design round 2, architecture)
The A3 rework says ES2 and a failing course beside a readable one have no e2e "because neither lever can stage it
(... the repo stack has one course, so the chmod lever fails every course or none)" (plans/251-design.md:341-343),
and Question 3 builds on it (:427). The spec's lever is `docker exec -u 0` in a web container that is not read-only
(docker-compose.yml:26-66; only workspace has `read_only`, :76), with the course root-owned and the server running as
`node` (apps/web/Dockerfile:42, :50, :55). `chmod a-r /app/course` makes `readdir` fail with EACCES
(node-fs.ts:77-79, :35), which `listRoot` returns as a root failure (courses.ts:85-86): ES2. `mkdir
/app/course/<id-form name>` adds a listed course whose course.yaml is missing (node-fs.ts:32, :58-61; courses.ts:110-111):
ES1 beside the readable course's Card. Both cost restore work (afterEach, ci.yml:242-246, isolated-stack.sh:364-365
glob `/app/course/*/course.yaml`), which is exactly what the question should put to Stepan, but the premise is false.
Rule: Before writing that a state cannot be staged, read what the lever's mechanism can change (container write access,
user, ownership) and trace each candidate change through the read path; state the cheapest working option and its cost.

### 2026-11-25: The e2e safety boundary named the owner's images by a tag they do not have (#248, judge_design round 1, operations)
Design 3.4 told the tester never to touch the owner's "`:dev` images". The owner's images are `academy-web:local`
and `academy-workspace-service:local` (docker-compose.yml:30,71 `${..._IMAGE_TAG:-local}`, isolated-stack.sh:71
OWNER_IMAGE); `academy-web:dev` appears only as a retag example in tester.md:88. A boundary that names the wrong tag
leaves the real protected images unnamed in the one sentence the tester reads for this run.
Rule: Every protected object a design names (project, volume, image:tag) is copied from docker-compose.yml or
isolated-stack.sh, with the file:line, never from memory or another role file's examples.

### 2026-11-25: Mutant red sets left out tests the mutant reaches, and a Chromium "measurement" that cannot fail (#248, judge_design round 1, architecture)
Design 3.3 gave M3 (press focus dropped) the red set P1, P2 and the changed pathname test, but every page test of 3.2
has the arrange check "the press focused the button", so all eleven go red too. M5 (`body` branch dropped) left out
the existing "focuses another element that takes the success target's place" (retry-button.test.tsx:77-97), whose
button is removed so focus is on `body`. M10 (harness answers at the press) listed H1 only, but P1's "right after:
button focused", G3 and E1 also go red once the answer commits at the press. The design's own rule ("a row whose red
set differs stops the work") turns each of these into a stop for the coder. Section 2.1 and X2 also called e2e R1 the
Chromium measurement of focus falling to `body` on removal, but the first repo lesson has a workspace, so the loaded
page is `LessonLayout` and the stored block (the old `main`) is detached together with the button; a detached
`main.contains(detachedButton)` is true, so R1 passes whatever Chromium reports.
Rule: For every mutant, walk every test, arrange checks included, and list the full red set; before naming a test as
the measurement of a platform fact, show an outcome of the fact under which that test goes red.

### 2026-11-25: One citation of a re-checked range left stale (#248)
Round 2 of the #248 design said every cited line of isolated-stack.sh was re-checked, and section 3.4 cites the
course restore as :364-370, but the F8 row of section 5 still cites it as :363-367 (:363 is the `fi` of the spec
stage). The same object carries two different ranges in one document, so a reader cannot tell which one is true.
Rule: When a range is corrected, grep the whole design for the old range and for every other citation of the same object, and fix them all in one pass.

### 2026-11-25: A wrong range deleted instead of corrected, leaving a false source (#248)
Round 3 of the #248 design deleted `ia.md:362-363` next to the quote "the dashboard course error's Alert" in section
2.1 and kept the label "(RG1 text)"; the change log calls it "the quoted RG1 text". RG1 is ia.md:842 and does not
contain that phrase. The phrase is R2's block sentence at ia.md:365 ("[RG1](#RG1). The block: until #220 the dashboard
course error's Alert ..."), which only follows a link to RG1. A reader who opens RG1 to check the default block does
not find it, so the citation now misinforms with no line number to catch it.
Rule: When a cited range is wrong, find the line that holds the quoted text and cite it (rule id and line); never fix a
wrong range by deleting it while keeping the source label it was attached to.

### 2026-11-25: Guard walker for "records only under Labels" skips JSON Schema keywords zod emits (#132, judge_design round 1, security)
plans/132-design.md T3 walks `z.toJSONSchema(..., { io: "input" })` through `properties`, `items` and `anyOf` only.
Probed with zod 4.6.7: `z.tuple` emits `prefixItems` and `z.discriminatedUnion` emits `oneOf`, so a record added
inside either is never seen, and the "non-empty" assertion stays green because the five existing `Labels` records
are found. The walker also does not descend into a found record's `additionalProperties`, so a record-of-records or
an array under `Labels` (paths `Labels.<key>.<key2>`, `Labels.0.<key>`, which the helper's "previous segment is
Labels" rule leaks) passes. The guard is the design's only mitigation for the convention, so a false green is a leak.
Rule: A schema-walking guard is fail-closed: it descends every subschema keyword the generator can emit, throws on
any keyword it does not know, and each blind spot it claims to close has its own mutation row.

### 2026-11-25: toJSONSchema guard claimed to see "every record" without probing $ref or pipe (#132, judge_design round 1, architecture)
plans/132-design.md says the T3 guard turns any new record red. Probed with zod 4.6.7 (`io: "input"`): a schema
with `.meta({ id })` or a `z.json()` field is emitted as `$ref` into `$defs`, which a walker over `properties` /
`items` / `anyOf` never follows; `z.unknown().pipe(z.record(...))` shows only the pipe's input side (`{}`), so the
record is absent from the JSON at all, and `io: "output"` cannot replace it because the `Labels` and `Volumes`
transforms then come out as `{}`. The design stated a completeness it had not checked against the generator.
Rule: Before a design calls a generated-artifact guard complete, probe every construct that changes the generator's
output shape (refs, pipes, unions, tuples) and either cover it or name it as residual in the failure-mode table.

### 2026-11-25: Tester procedure ran filtered package scripts in a fresh worktree without building the workspace deps (#132, judge_design round 2, operations)
plans/132-design.md section 5 has the tester run `pnpm install --frozen-lockfile`, then `pnpm --filter
@academy/workspace typecheck` / `test` and `exec vitest run`. A filtered pnpm script does not go through turbo, so
`^build` never runs. `services/workspace/src/errors.ts:1` imports `@academy/lesson-schema/schema`, whose package
exports point only at `dist/` (`packages/lesson-schema/package.json:7-19`), and the worktree has no
`packages/lesson-schema/dist` (gitignored, install builds nothing). typecheck fails TS2307 and every test that
imports `errors.ts` (T4, T5, most of the suite) fails to resolve, for a reason unrelated to the change.
`.claude/agents/dev/tester.md:36` already uses `pnpm turbo run typecheck --force` for this reason.
Rule: A tester procedure that calls a package script directly first builds that package's workspace dependencies
(`pnpm exec turbo run build --filter='<pkg>^...'`), or goes through turbo.

### 2026-11-25: Accepted residuals named by keyword, narrower than the class they stand for (#132, judge_design round 2, security)
plans/132-design.md section 3 and decision 5 bound the T3 blind spots as "a record behind a `pipe`" and "a
`refine` / `superRefine` that builds an issue path", and the reviewer is told to check `pipe` and `refine` in
`schemas.ts`. Probed with zod 4.6.7 (input-mode walker, scratchpad `judge-r2.mjs`): `z.codec(z.string(),
z.record(...))` is green with labels=0 and parses to path `X.evil k`; `.transform((v, ctx) => ctx.addIssue({ path:
[key] }))` gives `X.k` and `.check((ctx) => ctx.issues.push({ path: [key] }))` gives `X.kk`, both invisible to
JSON Schema. `schemas.ts` already uses `.transform` twice, so a grep for `refine` / `pipe` would not flag the
cases that look closest to today's code. Same class as round 1: a keyword list standing in for a structural rule.
Rule: A residual is stated as the mechanism (any pipe-like stage whose output side is not in input-mode JSON Schema;
any code that adds an issue with a path), with the full current list of zod APIs that reach it, and is
mechanically pinned (a source check in the guard test) when that is a few lines.

### 2026-11-25: Residual rules worded as "pipe" and "refine / superRefine" while the walker sizing used unformatted lines (#132, judge_design round 2, architecture)
Independent of the security entry above, same root: plans/132-design.md decision 5 and section 3 tell the coder and
the reviewer to check "any `pipe`" and "no `refine` / `superRefine`". Probed with zod 4.6.7 against the round-2
walker (scratchpad `j2/extra.mjs`): `z.codec(z.unknown(), z.record(...))` walks green and parses to `Extra.evil k`;
`z.unknown().transform((v, ctx) => ctx.addIssue({ path: Object.keys(v) }))` walks green and gives `Extra.evil k`.
`schemas.ts` already has two `.transform` callbacks. Also, "walker about 20-25 lines" counts the dense scratchpad
`.mjs`; the same walker typed and run through biome (lineWidth 100) is 43 lines, at the ~40 ceiling, not under it.
Rule: An accepted residual is written as its mechanism with the full list of zod APIs that reach it, and a size claim
is measured on the formatted, typed code the coder will commit.

### 2026-11-25: Mutation restore runs even when the stale-backup guard stopped the call (#132, judge_design round 3, operations)
plans/132-design.md section 5 step 4 runs `{ [[ ! -e $B ]] || cmp $F $B; } && cp $F $B && perl ... && vitest; cp $B $F && cmp $F $B`.
The `;` makes `cp $B $F` unconditional, so when the guard finds a backup that differs from `F` (left by an earlier
tester round, before the coder changed the file), the call prints "differ" and then copies the old backup over the
pending code; the closing `cmp` is silent and the status is 0. Reproduced in zsh on scratch files: the newer file
ended up holding the old text. Backups are never removed, so the next tester round after a coder fix hits it.
Rule: A mutation step restores only from a backup it took in the same call, and removes that backup after a verified
restore; a backup found at the start stops the run for a manual look.

### 2026-11-25: Mutation step claimed "the others in the file green" without walking each mutation over every test (#132, judge_design round 4, operations)
Revision 4 of the tester procedure says that under each mutation the named tests are red and the others in the file
green. MT1 (`path.map(String).join(".")`) turns T2 red too (`Labels.Symbol(s)`), and MT2 (`path.join(".")`, the code
on main) turns the four T1 label rows red as well as T2. A tester following the step literally reports a failed check.
Rule: Before a procedure states which tests stay green under a mutation, evaluate the mutated code against every row
of every test in the file it runs.

### 2026-11-25: #247 design removed the one-course seam but kept its only dependency, and wrote test selectors that match the Card (#247, judge_design round 1, architecture)
The design deletes `getFirstReadableCourse` and `firstReadableCourse` "because dead code is deleted", but
`getCourseNames` (server.ts:29), `CourseReads.listNames` (reads.ts:19,42-46) and `listCourseNames` (courses.ts:141-146)
had that seam as their only production caller and are left with tests only. Its test plan claims ADR-0009 item 8
(one listing, one read per course) without a test, although `course-server-fake.ts` records every file call and the
catalog tests pin them. P2, P8 and D1 count `main section` elements while `NextLessonCard` is itself a `section` in
`main` (next-lesson-card.tsx:24), so those tests as written are red against a correct page. The fixture course's
`course.yaml` description "с одним уроком" was left false while the module summary was fixed for the same reason.
Rule: When deleting a function, grep every function it calls and delete or justify each one left without a caller;
when a test selector counts elements by tag or role, list every element of that tag the page renders, not only the
new ones.

### 2026-12-01: D2 proof staged the root through a failing test whose afterEach still undoes it (#255, judge_design round 1, operations)
Design 5.5 told the tester to prove the stage-level restore "once on the real stack" with a deliberately failing E4.
Playwright runs `afterEach` after a failed test, so `stage.undo()` puts the root back before course-restore runs; the
restore then diffs a clean root and proves nothing about a leftover. The instruction also did not say that
isolated-stack.sh runs the specs of its own git toplevel (isolated-stack.sh:53-54), so a "scratch copy of the spec"
needs a scratch clone the script runs from.
Rule: A proof of a recovery path states how the state survives every earlier cleanup (hooks, traps, finally blocks)
and where the modified code runs from, then names the negative control that shows the check can fail.

### 2026-12-01: Replaced one FU14 clause and left the next sentence pointing at it; rev-2 additions not marked unverified (#255, judge_design round 1, architecture)
Design item 7 replaced the ia.md:1089-1091 clause on the dead `isPageHeading={false}` h2 and said "the rest of FU14
stays". The e2e sentence at ia.md:1098-1099 ("on the dashboard course error ... leaves focus on that h2") refers back to
the replaced clause; after the edit the dashboard block error title is ES1's h3, so the doc still describes the dead
composition the issue asked to remove. Separately, the Verification status lists the sketch's measurements as covering
the design, while the revision-2 additions (item 9 error-text rule, item 13 record gating) were never in the sketch,
and section 9 cites `bash -n` from measure 3 for an isolated-stack.sh that did not have them.
Rule: When a design edits one sentence of a doc, read every sentence of the same item for back-references to it and
settle each; when a revision adds behaviour after the measurement, list each addition as unverified by name.

### 2026-12-01: FU14 settled sentence by sentence, but RG1 applied to one dashboard clause and not to the guard sentence (#255, judge_design round 2, architecture)
Revision 3 item 7 stated the rule "a dashboard clause is deleted when a from-#220 id now states the dashboard's
behaviour" and deleted ia.md:1104-1105 (Shift+Tab to the top bar) because RG1 states it. It kept ia.md:1093-1098 ("only
when focus is then on the button, on `body` (where it falls when the success view removed the block it was in) ...;
otherwise neither moves focus. This applies to every retry built on the button (dashboard and ...)"), reasoning only
from RG2. RG1 (ia.md:842) states the dashboard's guard timing ("never as `body`") and its Why says FU14's after-mount
check holds "on every page but the dashboard"; FB1-FB7 replace "neither moves focus" there. The kept sentence
contradicts RG1 in the same file, and once #259 lands it is false of the code, with no hand-over to #259.
Rule: When a design applies a deletion rule across an item, run every id that triggered a deletion against every
kept sentence too, and cite in each "unchanged" reason every id that speaks about the same subject.

### 2026-12-01: Scratch-clone proof named the script to run but not what the clone needs on disk (#255, judge_design round 2, operations)
Revision 3 moved every changed-code proof into "the clone's isolated-stack.sh" without saying how the clone gets its
dependencies. A fresh `git clone` has no node_modules, and the sketch clone of measure 1-6 symlinks only four of them
(root, apps/web, packages/lesson-schema, packages/db), not services/workspace. The script's guard runs
`node -e 'import { z } from "zod"'` from services/workspace (isolated-stack.sh:194), so either clone stops at
`FAIL guard base` before any stage, and the expected lines never appear. `pnpm install --frozen-lockfile --offline`
in a fresh clone took 3 s and made the import resolve.
Rule: A procedure that runs a script from a new checkout lists the preparation of that checkout (install, builds)
and was started at least up to its first stage, or says it was not.

### 2026-12-01: Dictated CI comment misstates the step's own `if:`, and a quantifier left covering the dashboard (#255, judge_design round 3, architecture)
Revision 4 item 12 (plans/255-design.md:230-232) dictates the comment above the restore step: "when the spec step
fails GitHub skips the restore and service-down, and the restore's value there is its `diff`". The restore keeps
`if: always() && steps.course_unreadable.outcome != 'skipped'` (ci.yml:243, and the design's own :228), so on a failed
spec step it runs; only service-down (ci.yml:252, default `if:`) is skipped. The sentence also contradicts itself (a
skipped step has no `diff`), and a coder copying it commits a comment that lies about CI. Separately, item 7 removed
"dashboard" from the parenthesis of ia.md:1097-1098 but kept "This applies to every retry built on the button": the
dashboard's block, root and progress retries are still built on `RetryButton` (components/dashboard/load-error.tsx:3,40),
so the universal still claims FU14's after-mount `body` guard for them, against RG1 (ia.md:842). The sweep row checked
only the parenthesis.
Rule: A dictated comment about step conditions is checked against each step's `if:` in the file; when a design narrows a
list governed by "every"/"all", it narrows the quantifier too, not only the list.

### 2026-12-01: The CI restore comment fix said the opposite of the restore's `if:`, and the proof's expected lines were out of order (#255, judge_design round 3, operations)
Same item 12 sentence as the architecture entry above, found on its own: the restore runs after a failed spec step
(ci.yml:243 `always()`, outcome `failure` is not `skipped`), and only service-down (ci.yml:253, no `if:`) is skipped. In
5.5 the expected lines read "then `FAIL course-unreadable`, `OK course-record`", but item 13 prints `OK course-record`
before the stage it gates, so a tester matching the order sees a mismatch.
Rule: Expected output in a tester procedure follows the script's print order, and a dictated comment about a step is
checked against that step's `if:` and the `if:` of every step it names.

### 2026-12-01: Dictated header listed what the specs do in the container without the undo's `rm -rf` (#255, judge_code round 1, architecture)
Design item 8 dictated that the stack-web-container.ts header say the specs change the container with "chmod, mkdir and
file writes". Item 9 of the same design has `undo()` remove every created directory, and course-stage.ts:113 runs
`docker exec -u 0 <id> rm -rf <dir>`. The coder copied the list, so the header that inventories a destructive helper's
effects leaves out its most destructive command.
Rule: A dictated comment that lists the operations a module performs is built from every docker/shell call the
design's own items prescribe (undo and cleanup included), counted, not from the staging verbs alone.

### 2026-12-01: Local side effect of editing a build input described from one RUN and without the README check (#258, judge_design round 1, operations)
The #258 design says editing images/workspace/apt-download.sh makes a learner's next local rebuild "re-run the
snapshot fetch once" and that "rebuilding is optional". The file is bind-mounted into two RUNs (Dockerfile:43 in the
fetch stage, Dockerfile:140 in the final stage), so the rebuild re-runs the whole fetch stage (live archive, Go,
Node, npm, the agent CLI download) as well as the snapshot fetch, i.e. a full build from every download host. And
the README "When to rebuild" check (README.md:277-284) compares the image's academy.image.context label with
HEAD:images/workspace, so after the merge it prints `rebuild` for every learner: the project's own procedure tells
them to rebuild. The row, the deploy-awareness line and the commit body all carried the understated version.
Rule: Before describing what a change to a build input costs locally, grep every Dockerfile instruction that mounts
or copies it and every documented freshness check keyed on that path, and state the cost and the signal learners see.

### 2026-12-01: Test-plan greps that fail on a correct implementation (#258, judge_design round 2, operations)
The #258 design's test plan diffs against `main...HEAD`, but the worktree's local `main` (c1dc240) is far behind
origin/main (8b29e06), so step 1 lists 190 files instead of the three it expects. Step 3 checks
`rg '[0-9]+-minute'` over apt-download.sh and claims main matches only line 21, but main matches line 20 too
("1- to 2-minute outage windows", evidence that justifies the retry bound); the same step asks the tester to
confirm lines 20-22 "name no number of minutes in any form", which that evidence violates. A correct
implementation keeping the evidence would go red, or the coder would delete it to satisfy the check.
Rule: Run every test-plan command, including its negative control, against the current tree before writing the
expected output into the design, and diff against a freshly fetched `origin/main`, never a local `main`.

### 2026-12-01: Isolation invariant of the slot table left untested; deferred security residual gated by a "should" (#196, judge_design round 1, security)
The #196 design pinned rule T with tests and mutation rows but never stated or tested slot exclusivity: a refused
no-free-slot run reaching the shared `finally` release, or an `await` between choosing and recording a slot, leaves
every named test green while two checks share one slot uid (the second setup kills the first grader and each can read
the other's `checks/` copy). It also recorded the deferred slot-trust residual (#273) for one trigger only (`exec-start`
rejection), omitting every non-`clean` cleanup and a restart mid-check, and gated it as "#165 should be blocked by #273".
Rule: For every isolation invariant a scope line names (exclusive slot, one owner), write the test and mutation row that
break it the cheapest ways; and every security residual deferred to another issue lists all its triggers and is gated by
a checkable precondition (a blocked-by link or Stepan's recorded acceptance), not a "should".

### 2026-12-01: Check runner end lines logged a runner bug and a Docker outage at info (#196, judge_design round 1, operations)
The #196 design set every end line to `info` except `scratch-not-empty` and an `exec-start` start failure, so
`reason=internal` (a runner bug), a Docker-caused `not-started`, a hung inspect and the start bound all log at
`info`, and it typed the run's logger as `ServiceLog`, which has no `error`. The route answers 200 before the runner
starts, so the HTTP error handler (which logs the same Docker outage at `error` on `PUT W`) never sees these; the end
line is the only trace, and an operator filtering at `warn` sees nothing.
Rule: When a design moves failures behind a 200 (streams, background work), give each failure reason a log level
that matches what the error handler would have used for it, and type the logger so that level exists.

### 2026-12-01: Tester procedure checked the shared run name once and then hard-coded t31 for two real runs (#192, judge_design round 1, security)
The #192 design 8.0.3 checks that t31's project and ports are free and says "If not, the same for t32 ... and use
t32 below", but 8.2 and 8.3 dictate `isolated-stack.sh t31` and grep `T31 ...` lines literally, and 8.3 (a second
real isolated-stack run, after 8.2's teardown) repeats no free check. The binding constraints require the check
before every real run, because t31/t32 are shared with parallel sessions; between the two runs another session can
take t31, and a tester who picked t32 in 8.0 is still handed t31 commands.
Rule: In a tester procedure on shared run names, put the run name and its prefix in one variable chosen by the free
check, use that variable in every command and grep, and repeat the free check immediately before each real run.

### 2026-12-01: Tester procedure for two full isolated-stack runs stated time but no disk cost, and its blocks do not run as written (#192, judge_design round 1, operations)
The #192 design 5.4 C2 costs the two `isolated-stack.sh --e2e` runs (8.2, 8.3) in time only. Each run builds
`academy-web:<run>` and `academy-workspace-service:<run>` and adds build cache; on this host 13 GiB were free with 57 GB
of build cache, and tester_mistakes 2026-11-04 (#32) sets a 5 GiB stop line, yet 8.0 has no free-disk check. 8.0 also
says "each block is one Bash call (no state carried)" while every block uses `$W` and `$S` without setting them
(`mkdir -p "$S/shots-192"` becomes `mkdir -p /shots-192`), 8.2's colour check points at 9.3's loop whose `$file` and
`$r` are not set, and `failed-results.cjs` / `proto-shots.cjs` are "copied into $S" with no step that writes them.
Rule: A tester procedure that runs a stack states the Docker and disk cost per run with a free-disk precondition
before each run, and every block sets every variable and file it uses, so it runs pasted into a fresh shell.

### 2026-12-01: CI timing comment lost its figure while a new step was added, with no budget re-derived (#192, judge_design round 1, operations)
The #192 design adds a CI e2e step bounded only by `test.setTimeout(300_000)` plus the setup project, and deletes
"(up to 5.5 min)" from ci.yml:162-163 while keeping "The job's 35 leaves room for the later steps". 25 (build cap) +
5.5 (measured later steps) + up to about 5.5 (the new step) exceeds 35, and the design neither bounds the step with
`timeout-minutes` nor shows the slack, so the kept sentence is an unverified claim.
Rule: When a design adds a step to a job with a timeout budget, it gives the step its own `timeout-minutes`, adds it
to the budget arithmetic in the comment, and raises the job timeout or shows the measured slack.

### 2026-12-01: Dictated guard comment called the user id regex "the service's id pattern" for course and lesson (#192, judge_design round 1, architecture)
Design 2.1 checks course and lesson against `^[A-Za-z0-9_-]{1,64}$` (identity.ts:21, USER_ID_PATTERN) and says every
slug id "also satisfies" it; the dictated header says "the user, course and lesson match the service's id pattern".
The service validates course and lesson with the lesson-schema slug (identity.ts:23, schema.ts:8), which has no
length cap, so the claim is false for a 65+ character id and the comment names a pattern the service does not apply.
The same design's V1 step 1 says "Refusals first, before any state change", while D1's project/instance refusals sit
inside `removeLessonWorkspace` at step 5, after the spec typed into the terminal and started a workspace.
Rule: For every "matches X's pattern" or "every Y satisfies" in a design, open the validator X really applies to each
field and check the bound; for every "first/before" ordering sentence, list where each named check actually runs.

### 2026-12-01: Moved one doc line to the CI commit for being true only there, left two others with the same claim (#192, judge_design round 2, architecture)
Round 2 moved `.env.example:74` from commit 2 to commit 3 because "CI sets WORKSPACE_INSTANCE only from this commit".
The same commit 2 still adds README after :166 ("`E2E_VOLUME_RECREATED=1` is set only by CI and `isolated-stack.sh
--e2e`") and `.env.example` after :66 ("CI and isolated-stack.sh --e2e only ..."), while CI sets E2E_VOLUME_RECREATED,
E2E_COMPOSE_PROJECT and E2E_WORKSPACE_INSTANCE only in commit 3's ci.yml step. At commit 2 both lines are false for
CI. The rule was applied to the line a judge named, not to the class.
Rule: When a commit-plan fix moves a line because its claim is true only from a later commit, grep every line of the
earlier commits for the same claim (here: "CI") and move or reword each one.

### 2026-12-01: Dictated an unmeasured format for computed colours; the green run returned lab() (#192, tester run 1, K1)
Design 2.2 step 8 made V1 assert `toMatch(/^oklch\(/)` on the destructive button's `getComputedStyle` color and
background-color, and the 8.2 colour block fed them straight to `design_tokens.py pair` (oklch or hex only). The
format came from the #150 replica, not from the real app in Chromium. The design named this as risk K1 and left it to
the green run. That run returned `lab(98.26 0 0)` / `lab(45.8117 62.8782 44.761)` (light) and `lab(2.75381 0 0)` /
`lab(63.8029 57.8438 29.6123)` (dark), so V1 and the colour block failed, and a full isolated-stack run (about 5 min)
went into finding it. The 9.3 dry run fed the block a hand-written oklch record, which checked the block and the
validator but not the browser. The values were correct: converted, they match the globals.css tokens exactly.
Rule: Before you dictate an assertion on the form of a browser-computed value, measure that value in the real app or
in the engine the test uses (one Playwright evaluate against a page that uses the same CSS pipeline), and quote the
output. A risk named in the design does not replace the measurement when one read would settle it. A dry run of a
consumer does not test the format of its input if you wrote that input yourself.

### 2026-12-01: A deletion turned an exact socket length into an upper bound that a red expectation needed (#187, judge_design round 5, assessment)
Round 5 removed the unsourced bound name from 2.2 and wrote the multiprocessing bind as "at most R + 60, plus NUL".
That still carries S0's green (R at most 31 gives at most 92 bytes), but S0's red with the default macOS `TMPDIR`
needs a lower bound: with only "at most", the bind may be as short as R + 44, which fits 104 at R = 49. Round 4's sweep
had kept the red because of the per-release limits (43 and 35); round 5 deleted those limits and its sweep did not
re-check what they supported. "Compare ... with 92" also states no consequence, so the "dir elsewhere" branch of the
red has no 2.2 text behind it either.
Rule: Before deleting a number or a sentence, list every expectation, control and sweep "kept" item that cites it,
and re-derive each from the remaining text. An "at most" carries a green; a red needs an "at least".

### 2026-12-01: Latest-read rule hides a known value, and the answer's emit is unspecified and untested (#170, judge_design round 1, architecture)
The #170 design applies a settings answer only when it belongs to the latest read issued. When read 1 answers
`false` while read 2 (from a `resumed: false` attach) is still in flight, the answer is dropped and the note stays
hidden, although AC88 hides it only while "no read has answered, or the latest read failed" and says a read in
flight keeps the previous value. The design also never says that applying an answer calls `#emit()`; every machine
test reads the `status` getter (test/terminal-machine.ts:201), so a machine that changes the value without emitting
passes C5, C6 and X2 while the region keeps rendering the old status. Only the panel tests C9/C12 see the shown
direction; nothing sees the note hide after it showed.
Rule: For "the latest read" semantics, drop only answers older than the newest answer already applied, and test an
older answer landing while a newer read is in flight; for any value that changes the rendered status outside a state
change, state the emit and assert on what `onStatus` received, not only on the getter.

### 2026-12-01: New server action designed without the sequential action queue, and the tester's e2e scope narrower than CI (#170, judge_design round 1, operations)
The #170 design adds `readAgentKeyStatus` as a server action issued on mount and on every `resumed: false` attach,
and its failure table says only that a slow read (GET timeout 10 s) keeps the previous value. Next 16.4.3 runs
server actions one at a time (`next/dist/client/sequential-call-server.js` dispatches into the router action
queue, `app-router-instance.js` `runRemainingActions`), so the mount read sits between the peek and the start on
every page load, and with a hung service each read holds "Повторить", restart, reset, the ticket renewal and the
idle reads for up to 10 s. The tester section also ran only the three terminal specs, while CI runs the whole
suite on a keyless stack where every lesson page now shows the note (lesson.spec layout assertions), plus the
service-down and several-courses stages where the read fails and logs. The e2e RegExp got no red/green either.
Rule: For any new server action, state where it sits in the page's sequential action queue and what waits behind
it at its timeout; scope the tester's e2e run to every CI stage the change reaches (isolated-stack.sh --e2e), and
give each e2e helper that changes a red/green that runs without a stack.

### 2026-12-01: Moving the page-load read into the peek's result handler dropped it for the failure rows (#170, judge_design round 2, architecture)
Round 1's read was in `mount()`, so every page load read the key. Revision 2 moved it to "last in the peek's result
handler, after that row's own start or ticket call", which names only the running, absent, stopped and limits rows.
The peek's failure row (`default: #onStartFailure`, machine.ts:486-487) and its reject handler (:490) issue no call,
and the design does not say they read. After a peek answers `failed` (or rejects), "Повторить" starts a container that
is still running and attaches `resumed: true`, so no read ever runs on that page and the note never shows on a
keyless platform, against AC88 "read on page load". C7 checks only the running and absent answers, so a read placed in
those branches alone stays green.
Rule: When a trigger moves from one call site to a handler with several branches, list every branch (reject handler
included), state what each does, and give the test one row per branch.

### 2026-12-01: The 2 s settings bound that fixes the action queue delay is pinned by no test and explained by no comment (#170, judge_design round 2, operations)
Round 1 failed the page-load read for holding the sequential server-action queue up to `GET_TIMEOUT_MS` (10 s).
Revision 2 answers with `SETTINGS_TIMEOUT_MS = 2_000`, but K1-K4 have no timeout case, no mutation covers the bound,
and the prescribed constant comment ("Used by settings() alone; a timeout answers `failed` ...") does not say why the
value is 2 s while its neighbours at client.ts:72-82 each state their reason. A `settings()` that passes
`getTimeoutMs` (10 s), or a later edit that "harmonises" the constant with `GET_TIMEOUT_MS`, passes every test and
grep in the design, and every queued action waits 10 s again. client.test.ts:157-166 already shows the pattern for
PUT's bound. The design itself lists the gap as R5 instead of closing it.
Rule: When a constant is the fix for an operational finding, give it a test that goes red when the old value comes
back, a mutation row for that test, and a comment that says where the number comes from.

### 2026-12-01: Design dictated two client.ts comments with clauses about other files (#170, judge_code round 1, architecture)
Decision 11 gave the `SETTINGS_TIMEOUT_MS` comment verbatim as "in client.ts terms only", yet it ends "and the agent
key note hides": the hiding is machine.ts (`failed` -> null) and status-view.ts, so a change there falsifies the
comment without touching client.ts. Section 3 row 1 dictated the `settings()` doc "web reads `hasAgentApiKey` only",
an "only" over all of web rather than over this method. The coder copied both (client.ts:75, :90-91).
Rule: A comment a design dictates is checked clause by clause against the file it lands in; every consequence in
another file and every "only"/"every" over other components is cut before the design is judged.

### 2026-12-01: Tester procedure pointed at an unreachable document for the owner snapshot and misquoted the disk cost (#263, judge_design round 1, operations)
Design section 6 step 4 says `<s>/snap.sh` is "the text of #259 design 6.6 step 1 verbatim", and step 6 asks for "the
eight reads of #259 design 6.6 step 3". The #259 design is not in the repo or in plans/, and no path to it is given
in the design or its inputs, so the tester cannot build the only check that detects a change to the owner's stack.
K8 also cites "0.45 GiB of disk per run (259-report section 5)", but that section measured 18 to 13 GiB free over six
runs (about 0.85 GiB per run); 0.45 was #259's prediction. With 12 GiB free today the third run sits at the 10 GiB floor.
Rule: A tester procedure inlines every safety-critical command (owner snapshot, leftover reads) or gives its absolute
path, and cites the measured figure of a report, checked against today's `df`, never the earlier prediction.

### 2026-12-01: "None" guards and most e2e mutant cells never watched red (#263, judge_design round 1, architecture)
Design 5.6 lists 16 mutants, but no mutant turns A3a, A3b, A3c, A3d, A3f, A3g, E8's new "announces nothing" assert or
E12 red, and these carry AC83's "none after every other walk" and AC92's "no status text" (6.7). Under M1 alone and
M2 alone A3b and A3d stay green, as the walk notes say themselves, and no row covers them. 5.6 also states e2e red
cells for M6, M7, M11, M14 and M15 (F1, E4, E10, E13, E14), but section 6 runs only mA (M2, M5, M13) and mB (M8), and
step 3 checks only the unit and app part. K8 says e2e mutants are combined where disjoint, yet M14 (F1, E4), M15 (E10)
and M6 (E13) are disjoint from mB in code and red set and were left out instead of folded in. So the e2e helper
`expectEmptyDashboardStatus` (`h1 + #dashboard-status`) is never seen to fail.
Rule: Every new assert, a "none"/"empty" assert included, has a named mutant that turns it red, and every red cell of
the mutant table is either run by the procedure or marked "predicted, not run" with its reason.

### 2026-12-01: Timeout sum skipped a step, cleanup tied to the step that can die, test rows masked by another rule (#271, judge_design round 1, architecture)
The #271 design set the e2e job timeout to 40 from "miss path A 1 + D 3 + E 3 + F 1 = 8", but step B (restore) runs on
every run with a key, a miss included; its own F3 row says "A+B+D+E+F". The real worst case (restore times out, then
D/E/F) is 25 + 11 + 5.5 + 1 = 42.5, over the 40 the design derived. The 1 GB tarball's removal was made conditional on
the step that writes it succeeding (F: `outcome == 'success'`) and, for the load, put inside the load step itself, so a
`docker save` that fails on a full disk or a load killed by its timeout leaves up to 1 GB in $RUNNER_TEMP for the e2e
steps, and F10 called that "as today". In the local test plan all checks run with CLAUDECODE set, so rule 4 (t33 only)
refuses five of the seven rule-1 values even with rule 1 deleted, and the expectation ("a line naming the variable and
the rule") does not tell rule 4's line from rule 1's.
Rule: Sum a timeout over every step whose condition can be true on that path (read each `if:` against the path), put
cleanup of a large artefact in a step that runs whenever the producer ran, and for every refusal row name the mutation
(rule n deleted) and an expected exact line that only rule n prints, checked against the other rules active in that run.

### 2026-12-01: Disk and time bounds derived for the success paths only (#271, judge_design round 1, operations)
Section 4 of the #271 design sized runner disk for "hit" and "miss" only and summed the job timeout from the same two
paths. The failure paths it lists itself in 3.2 and F3/F10 (restore killed by its 3-min timeout, `docker load` killed
by its timeout, `docker save` failing on a full disk) were not walked: each leaves its artefact (the action's
downloaded archive or partial extraction, the 1.04 GB tar) in $RUNNER_TEMP for the rest of the e2e job, because the
cleanup sits inside the step that died or is gated on the producer's `outcome == 'success'`, and the time sum misses
B + D + E + F (42.5 min against a 40-min job).
Rule: For every new step with continue-on-error, walk its timeout and failure exits as their own paths and give each
one a time sum and a disk state; cleanup of a large artefact goes in a separate step whose condition holds whenever
the producer started.

### 2026-12-01: Dictated a "the one variable the script reads" comment; the script also reads CLAUDECODE (#271, judge_code round 1, security)
Design 2.3 dictated, for the comment above the docker build call, "the one variable the script reads picks a local
image whose inline cache metadata BuildKit may use". The coder wrote it as given (scripts/build-workspace-image.sh:191,
"The one variable this script reads, ACADEMY_WORKSPACE_CACHE_IMAGE, ..."). The same script reads `${CLAUDECODE-}` at
:43 and :76, so the exclusivity claim is false, and it sits in the comment whose job is to say which caller input
reaches the build. A trust-boundary comment that under-counts the inputs is the kind a reviewer relies on.
Rule: Before dictating "the one/only X" in a comment, grep the file for every counter-example (here `\$\{?[A-Z_]+-?\}`
reads of the environment) and scope the claim to what is true ("the one variable that changes the build").

### 2026-12-01: Run-name choice for isolated-stack.sh relied on the preflight alone (#98, judge_design round 1, security)
The #98 design 5.2/5.3 told the tester to run `isolated-stack.sh t31` and switch to t32 only when the preflight prints
`T31 STOP leftovers of academy-t31 exist`, while sibling sessions may run t31/t32 at the same time. The preflight
(`isolated-stack.sh:75-92`) sees only objects that already exist. A sibling run that passed its own preflight but is
still in the guards, the owner snapshot, the node pull or the image builds (minutes) has no labelled container,
volume or network and no `academy-*:t31` tag yet, so a second run passes the preflight, rebuilds the same tags, `up`s
into the same project, and whichever teardown runs first does `compose down` and `docker image rm` on the other
session's objects: a write to objects this run did not create.
Rule: Before naming a run of a shared-name harness (t31/t32), check for an in-flight run of the same name with a
read-only process listing (`pgrep -fl 'isolated-stack\.sh'`), pick a name no running command carries, and stop and
report when both are taken; never rely on an existence preflight alone to detect a concurrent run.

### 2026-12-01: Changed the return shape of a shared e2e reader without listing its callers (#98, judge_design round 1, architecture)
The #98 design 2.2 changed `ringOf` in `apps/web/e2e/lesson.spec.ts` from returning the ring fields to
`{ ring, ringColor }` and added `outlineColor` to `ring`, naming only the E-ring test as its user. `ringOf` has a
third caller, the AC75 test (`lesson.spec.ts:391`), which does `expect({ ...ring, borderRadius }).toEqual({...})`.
Under the new shape that spread yields `{ ring, ringColor, borderRadius }` and the test goes red in both RED and
GREEN runs; typecheck does not catch it (`toEqual` takes any value). The design's own red-set walk even cited
`lesson.spec.ts:395-397` as a ring read of "style, width and offset only" without seeing it goes through `ringOf`.
Rule: Before a design changes a helper's signature or return shape, `git grep` the helper's name and list every
call site with the edit each one needs; a cited assertion is traced back to the reader it uses.

### 2026-12-01: A design with new e2e and e2e mutants named no tester run procedure (#259, judge_design round 1, operations)
Revision 2 of the #259 design adds E7-E10 to the course stage and says "Mutants are run by the coder and the tester",
with e2e red sets for M1, M2, M3, M5 and M17, but names no isolated recipe, no t31/t32 choice, no scratch-clone rule
for a mutated image, no owner snapshot command and no Docker budget. tester.md step 4 makes the tester stop BLOCKED
when the design names no recipe. Part A had all of this in 255-design 5.5, and the researcher followed it for #259
(measure "Docker hygiene"), so it was known and left out of the design.
Rule: Every design whose tests touch a stack carries its own tester procedure section (recipe, run slot and fallback,
where mutated code runs from, owner snapshot command with ids and lifetimes, before/after diff, cleanup check), or
cites the earlier section by number and says it applies unchanged.

### 2026-12-01: Dictated comments state FB for every removal and "every taker mounts" next to a rule-1 coordinator (#259, judge_design round 1, architecture)
The #259 design's dictated retry-focus.tsx header says "when that result removes a focused element in main, FB1, FB2
and FB5-FB7 place focus", and K5 says the coordinator "places focus by FB whether or not a retry flag was pending".
Rule 1 of the same design runs first: in RO3 the pressed root "Повторить" is focused, in `main`, and removed, and
focus goes to the Card heading, not to FB6's first block h2; M15 (rule 2 before rule 1) is exactly what the comment
describes, and T5 goes red under it. RG1 scopes FB to a removed element outside the retry's block. The same header
says cDU's order is why the component takes the flag first, while K3 and the sketch take it in gSBU. And the
retry-button.tsx header edit adds the coordinator as the dashboard's taker but keeps "whatever mounts in the commit
that ends the refresh decides" and "Every taker must therefore mount in the refresh's own commit", which is false
for a taker that must be updated and loses its move on a remount (K1, F6, M7).
Rule: For every dictated comment, run each sentence against every rule row of the design's own resolver and every
mutant that implements the sentence literally; when a design adds a new actor to a shared protocol, reread every
"every"/"whatever" sentence of that protocol's header with the new actor in it.

### 2026-12-01: The revision-3 sweep kept K6 and D3 as "checked", and both quantify over cases they do not hold for (#259, judge_design round 2, architecture)
The revision-3 sweep fixed the round-1 sentences but logged K6 as "checked and kept". K6 says "A root retry whose Card
heading is not rendered falls to FB from where its "Повторить" was". That is false for RO5: a root retry that fails
again renders no Card heading, and rule 1a sends focus to the root error title. It is also false for a root retry whose
guard failed, for example with focus on `main`, where rule 3 makes no move. D3's reason says "the Card's one focusable
element is its link". The Card h2 has `tabIndex={-1}` (next-lesson-card.tsx:31). It is RO3's target, and a click
focuses it. The conclusion still holds, because React keeps the whole Card section across Card courses, but the
stated reason is false. The sweep ran its case list against the sentences it changed, not against the rows it kept.
Rule: In a class sweep, give every kept K/D/F row the same case-by-case run as a changed one: RO1-RO5, guard passed
and failed, no flag. A row titled after one case (here RO4) must name that case's conditions in its subject.

### 2026-12-01: The 6.6 tester procedure was not run against tester.md's read rule or the Bash tool's timeout (#259, judge_design round 2, operations)
Revision 3's owner snapshot reads the owner set with `docker ps -aq`, `docker volume ls -q` and `docker network ls -q`.
tester.md step 4 allows reads of the protected set only "each with an explicit `--format`" from its allowlist, so a
tester who follows the letter has to stop at the design's own snapshot. `--format '{{.ID}}'` / `'{{.Name}}'` prints the
same file (judge-verified, identical diff). The run command in step 3 is a plain `bash ... > log 2>&1` with no launch
mode, while one `isolated-stack.sh t31 --e2e` run takes far longer than the 120 s default Bash timeout (the full e2e
stage alone is 1.4 min, plus two image builds and five more stages). A killed run skips its EXIT-trap teardown on
SIGKILL (bash 3.2: trap runs on TERM, rc 143, not on KILL, rc 137), leaves academy-t31 objects, and the next preflight
stops with no removal rule for them.
Rule: Before handing the tester a command, check each read of the protected set against tester.md's format allowlist
word by word, and give every command that runs longer than 120 s its launch mode (`run_in_background`, wait for the
notification, never kill it) and what to do when it ends without its result line.

### 2026-12-01: The new no-result stop rule swallowed the t32 switch it sits next to (#259, judge_design round 3, operations)
Revision 4 of plans/259-design.md 6.6 step 3 says a log that does not end with `T31 RESULT` means STATUS: BLOCKED and
"start no further run". isolated-stack.sh's preflight refusal (`T31 STOP leftovers of academy-t31 exist`, :87, :92)
exits before `trap teardown EXIT` (:447), so its log never has a RESULT line; the same section adopts 255-design 5.5,
which tells the tester to switch to t32 on exactly that line. One log, two contradicting actions, and the stricter one
removes the fallback 5.5 grants.
Rule: When adding a stop rule keyed on a script's output, list every exit path of the script (before and after its
trap) and state for each which rule applies, so the new rule does not override an existing one for the same output.

### 2026-12-01: The dictated R2 sentence got "and that target is shown" on its success clause only (#259, judge_design round 3, architecture)
Revision 4 rewrote the dictated retry-button.tsx header to "focus goes to the success target when the data now loads
and that target is shown, and to the error target when it still fails". The sweep (item 6) ran FB2/FB7 against the
success clause only. A block retry whose guard passed and whose re-read finds the root error still fails (the course
cannot be read), but its error target, the block's h3, is gone with the block, and rule 1c sends focus to
`#root-error-title` (FB7). That is the design's own V10, G5 and E10, so the header contradicts three of its tests. ia.md
:863-865 names exactly this case: the RO row's target "is not rendered".
Rule: When one clause of a two-branch sentence gets a condition ("and that target is shown"), run every case of the
sweep against the other branch too and give it the same condition when one case makes it false.

### 2026-12-01: Served-string model claimed complete while the pages compose learner fields into new strings (#195, judge_design round 1, security)
The #195 design models the served strings as the view-model fields plus the LessonMarkdown walk and the TOC, and says
it scans "every string the lesson and catalog pages serve from learner text" (section 1), that LessonText's composition
is 3 lines (TOC + LessonMarkdown), and that the dashboard's learner strings "are titles that the catalog and lesson views
already hold" (3.1). The pages build new strings from those fields: LessonText's theory footer `Sources` renders
`sourceCheckedLabel(checkedAt)` = `проверено <date>` (sources.tsx:19, copy.ts:147-148), the catalog renders
`${number}. ${title}` (lesson-row.tsx:29, module-list.tsx:19), the dashboard `Следующий урок: ${title}` (copy.ts:164-165,
course-block.tsx:48). Each joins run characters to a learner field, so the served run differs from the field the model
scans: the "runs only the served text has" class that 3.4 uses to reject the whole-file model. No residual names it.
Rule: Before claiming a model covers "every string a page serves", grep the page's components for template literals
and copy.ts helpers applied to learner fields, and either model each composed string or list the gap as a residual.

### 2026-12-01: Mutant procedure checks `git diff --stat` on a file that is untracked in the clone (#195, judge_design round 2, operations)
The #195 tester procedure (`plans/195-design.md` section 6 steps 3-4) brings the change into the scratch clone as
`git diff HEAD` plus two copied new files, asserts "exactly the 6 files", then has every mutant edit
`apps/web/test/fragment-scan.ts` and assert `git -C "$M" diff --stat` shows it. The copied file is untracked in the
clone, so `git diff` never lists it and every mutant stops at its own check; if the coder has committed in `$W`,
`git diff HEAD` is empty (the clone checks out the worktree's branch) and the 6-file check fails too. The backup path
of step 4 is not named. Round 1 operations noted the committed case and backups outside the clone; the rework did not
carry either.
Rule: A tester procedure's git checks are run once against the state they assume (tracked or untracked, committed or
not) before they go into a design; every scratch file has a named path.

### 2026-12-01: Timeout derived from part of the hook it guards (#195, judge_design round 2, operations)
`BUILD_TIMEOUT_MS` guards a `beforeAll` that runs `forbiddenFragments()`, the scanner and `servedLearnerTexts` over
every course (LessonMarkdown, TOC, catalog, lesson and dashboard entries), but section 5.1 derives it from the printed
fragment-build time only, and the printed line has no served-texts time. C1 runs on the 5 s default and is not in the
measured set.
Rule: A timeout is derived from a measurement of everything inside the hook or test it bounds, and the printed timing
line carries every part.

### 2026-12-01: Timing lines read from the stdout of a JSON-reporter-only vitest run (#195, judge_design round 3, operations)
Section 6 step 2 runs the 5 file-only runs as `vitest run ... --reporter=json --outputFile=...` and copies the three
5.1 timing lines "from the run's stdout". With only the JSON reporter, vitest 5.0.5 prints no `console.log` output: stdout
holds just "JSON report written to ...", and the JSON file holds no console output either (run in a scratch dir). Half
of the 10 runs the constants are derived from print no line. `--reporter=default --reporter=json
--outputFile.json=<path>` prints the lines and writes the file.
Rule: Before a procedure reads output from a tool invocation, run that exact invocation once and see the output appear.

### 2026-12-01: "$W state" hash misses edits to the untracked new files the mutants target (#195, judge_design round 3, operations)
The `$W` state is `git status --porcelain` plus `git diff HEAD --binary | shasum`. In the uncommitted case the two new
files are untracked: status prints the same `??` line whatever they hold and `git diff HEAD` excludes them. Measured in
a scratch clone: appending a line to the untracked `fragment-scan.ts` left both outputs byte-identical, so the per-mutant
"`$W` state is unchanged" check cannot see an M1-M16 edit made in `$W` by mistake, the exact error it exists for. The
design's own sentence "the hash does" holds for tracked files only. Also, nothing says when the derived 5.1 constants are
written into `$W` or that the baseline and steps 1-2 are redone after.
Rule: A "nothing changed" check hashes the content of every file in scope, tracked or not; a step that edits the
checked tree names when, and which checks repeat after it.

### 2026-12-01: Fact 0 htmlescape mapping lost its targets in the rewrite (#195, judge_design round 3, operations)
`plans/195-design.md:40-41` says `htmlEscapeJsonString` maps `& > < U+2028 U+2029` to "`& > <    `" (the characters
themselves and spaces). Next's table (`htmlescape.js:29-35`) maps them to `& > <    `, which
is why the form creates `u0026...` runs at all. A coder writing the section 7 fallback copy from the fact would write an
identity function.
Rule: After rewriting a design file, diff every escape sequence and quoted literal in it against its cited source.

### 2026-12-01: Walk rule silently yields nothing for values Flight serializes, against the design's own fail-closed decision (#195, judge_design round 3, security)
`plans/195-design.md:209-211` walks "any other object, plain or not" by `Object.values`, so a Map, Set, Promise or class
instance yields nothing, and 3.2 says the walk "mirrors what React's flight server does" (:195). React 19.3.1 Flight
(`react-server-dom-turbopack-server.node.production.js:1791-1866`) serializes Map (`$Q`), Set (`$W`), any iterable
(`$i` or a fragment), FormData and typed arrays, calls `toJSON` first (:1397, so a URL becomes its href string), and
throws on class instances (:1867-1874). Flight also serializes every element `key` (:1319-1328, composed with the
enclosing server component's key as `parent,key`), which the walk never collects. Decision 6 (:536-538) says skipping
"would hide strings and report a clean scan", yet the object rule does exactly that, and R8 (:520) names only Map, Set
and class-instance fields of views, not iterables, `toJSON` objects or keys. Nothing reaches these paths today, so no
hit is lost on main, but the guard's coverage claim is not exact.
Rule: In a model of a serializer, every value class the serializer emits is either collected or makes the model throw;
"yields nothing" is allowed only for classes the serializer itself drops, checked against the serializer's source.

### 2026-12-01: Timeout fallback triggered by "its line is not printed", which a timed-out hook still prints (#195, judge_design round 4, operations)
Design 5.1 defines a fired provisional constant as "its line is not printed and the hook or test fails on its
timeout", and 6 step 2a writes 120_000 only for such a constant. Under vitest 5.0.5 a `beforeAll` that runs past its
timeout, sync or async, still runs to its end and prints its last `console.log` line, then fails with
`Hook timed out in <n>ms`; its tests are `skipped` and the JSON holds no message for the hook. A sync test body over
its timeout does the same. So the setup constant, the likeliest to fire, never meets the written trigger: the tester
sees the line, the run exits 1, and step 2 has no instruction left but to stop. The sweep line (d) "The 120_000
fallback: fixed" was not run.
Rule: A procedure's trigger names the evidence the tool actually prints for that case (here `Hook timed out` /
`Test timed out` under the `FAIL <file> > <name>` header), observed once in a scratch run, not inferred.

### 2026-12-01: The fired-constant route added to half of step 2 (#195, judge_design round 5, operations)
Round 5 added "unless a constant fired (definition in 5.1), which goes to step 2a" to the turbo sentence of 6 step 2
only. The file-only half still demands "exit 0, 18 tests `passed`" from the JSON with no route, although 5.1 counts
those 5 runs in the measurement pass and says a fire there leads to 120_000. A scratch run under vitest 5.0.5 with a
timed-out `beforeAll` exits 1 with 1 failed / 2 skipped, so a file-only fire fails step 2 with no instruction. The 13
(d) sweep line lists "6 step 2" as changed. The same line says a timed-out hook "still prints" its line; in a
file-only scratch run the worker ended first and the line was not printed.
Rule: A route added to one run mode of a step is added to every run mode the step lists, and the sweep names each
sentence it changed, not the step number.

### 2026-12-01: Controls named as guards for behaviour their stdout never shows (#276, judge_design round 2, assessment)
The r2 design says H9s checks W order, `.claude/rules` and inside imports, H5s-H8s guard "copy-scan and memory
messages", and H4s/H4g/H4d guard L2's newline step. On HEAD in the image H9s prints only the reference-chain line and
two outside-import lines (no memory file name appears), H5s-H8s print only the pass line, and all three CRLF trees
(and the starters, and the rubric-demo sets) give identical output with the newline step removed. No control has a
kept copy that HEAD flags, so the rewritten copy scan is unguarded.
Rule: Before naming a control as the guard of a behaviour, run it on HEAD and point at the stdout line that would
change if the behaviour broke; if no line would, change the input until one does.

### 2026-12-01: Egress allowlist called "limits destinations" while two names sit on shared CDN edges (#88, judge_design round 1, security)
Design 3.2 says a client that sends another SNI inside the tunnel "reaches only the checked address of an allowed
name" (carried from research R-4(a), "[inferred]"), and the ADR-0002 amendment residual (1) says "the allowlist limits
destinations, not data". `registry.npmjs.org` resolves to Cloudflare 104.16.x (research R-4(b)) and section 2 itself
calls all three names "CDN-fronted": a shared edge address serves other sites by SNI and Host, so the checked
address is not one destination. The same address rule also leaves an empty lookup answer undefined: "refused when any
address is not public" is vacuously false for `[]`, and step 4 then has no address to connect to.
Rule: An egress allowlist by name is described by what its checked addresses serve, not by the names: a shared CDN
edge is recorded as a residual (or measured), and every "refuse when any X" rule states its empty case as a refusal.

### 2026-12-01: Egress tunnel lifecycle left to "piped with backpressure"; teardown catch placed after down (#88, judge_design round 1, architecture)
Design 3.2/3.5 say the sockets are "piped" and a slot is freed "when the tunnel ends", without defining the end. With
`client.pipe(up); up.pipe(client)` a client reset leaves the upstream socket open (checked on Node 22.23.1: the echo
side never saw a close), so the slot is held until the 15 min idle timer; a lookup or connect that settles after the
client left or after the 504 deadline opens an upstream nobody reads. I-egress case 11 only asks for a 200 on the next
CONNECT, which passes with the leak. Separately, 7.4 puts the rebind-proxy leftover catch "like the probe helper
(:263-265)", which runs after `compose down` and the image removal; rebind proxies run the T31 image on
`<project>_egress`, so in exactly the case the catch exists for, `down` (network in use) and `image rm` (image in use)
fail first. And U-egress-imports allows only `node:*` and `../log-fields.js`, which forbids the sibling imports
server.ts needs and does not follow log-fields.ts.
Rule: A design with two sockets per unit states the close contract (either side closing or erroring destroys the other,
the slot is freed exactly once, late setup results are discarded) and a test that fails when the other side stays
open; a teardown catch for objects on a stack network or image runs before `down` and image removal.

### 2026-12-01: New CI step added without its share of the job's time budget; unit mutants left as prose (#88, judge_design round 1, operations)
Design 7.4 adds the `egress proxy` step to the e2e job with no `timeout-minutes` and no word on the job budget. ci.yml
keeps a written invariant next to the image build step ("... in all. So this step times out before the job": 42.75 of 45
at the design's base, 49.75 of 52 on current main). The probe's own bounds (15 s per client, one 5 s retry on X1/X2, two
clients per rebind row) allow about 5 min, which breaks that comment on the worst path. Separately, 7.3 step 5 gives
M-rebind and M-log as prose ("the coder names the line"), and its second clone has no path, no existence guard and no
cleanup, against the 2026-11-16 rule that every mutation is an exact command and every clone has a scripted cleanup.
Rule: A design that adds a CI step states its worst-case duration, gives it a `timeout-minutes`, and updates every
budget comment of that job; every mutant in a tester procedure is a literal edit on a line the design dictates.

### 2026-12-01: ADR amendment kept "until #88 ships" end conditions while #88 no longer routes workspaces (#88, judge_design round 2, security)
Part A of #88 ships the egress proxy but routes no workspace through it (that is #293). The section 8 amendment says
the Decision bullet and every residual of item 6 "stand unchanged", but those texts end the residuals on "#88":
ADR-0002 `:21` ("until the workspace egress filter ships (#88) ... unless #88 re-creates"), `:75`, `:151-153`, `:183`,
`:314`, and outside the ADR `README.md:67` (the db-port superuser warning, "until the workspace egress filter ships"),
`docs/architecture.md:38` and the comments at `probe-isolation.sh:238,252`. Once the A PR merges and closes #88, these
read as "the residuals are over" while every workspace still has unrestricted egress, and the README is where the owner
decides whether to keep workspaces running with `compose.db-port.yaml`. Same class as round 1's S1 (overstating what
the proxy limits), which the round-2 sweep did not extend to the existing texts.
Rule: When an issue is split, grep the repository for the issue number and every "until #N" / "after #N" condition,
and retarget each one in the same PR to the part that actually ends it.

### 2026-12-01: Round-2 procedure fixes applied to the named step only; budget sum not added up (#88, judge_design round 2, operations)
Round 1 asked for a clone guard in 7.3 step 5. Revision 2 gave step 5 `|| exit 1` but left step 4's clone line
without it, so a failed clone (plausible on a tight disk) makes `cd "$C"` fail and the two perl mutants edit the
tester's cwd, the coder's worktree. The step 3 fallback "a clone of origin/main, same clone recipe as step 4" cannot
run as written: that recipe's HEAD guard rejects main, and a clone of the worktree sees the local `main` as
`origin/main` (c1dc240, 39 commits behind 37fc200). The 7.4 probe bound claims "about 1 minute to spare" while its own
numbers give 280 s + 140 s = 420 s, exactly the 7-minute step timeout.
Rule: When a finding fixes one procedure literal, apply it to every literal of the same shape in the procedure, give
every fallback branch its own literal with cleanup, and add up every budget sum before writing its margin.

### 2026-12-01: Close contract placed the client error listener "before any write" and tested setup close with a FIN (#88, judge_design round 2, architecture)
3.5 says every socket gets an `error` listener "before any write". On a CONNECT socket Node removes its own error
listener, and the socket keeps reading during the lookup, so a client RST while the lookup is pending emits
`ECONNRESET` with no listener and ends the proxy (judge ran it on Node 22.23.1: `Unhandled 'error' event`, rc 1).
Case 14 has the client "close" its socket during the held lookup and expects no upstream connect, but the contract
checks `client.destroyed`: `http.Server` sockets are `allowHalfOpen`, so a FIN leaves the server socket `end`ed and
not destroyed (judge run: `destroyed=false readableEnded=true`), and a correct implementation of the contract fails
the case. Only an RST gives `destroyed=true`.
Rule: For every socket state a contract tests on (`destroyed`, ended, errored), run the peer action the test uses
once on the target Node version, and attach error listeners synchronously where the socket is first handed over,
not before the first write.

### 2026-12-01: Import-boundary mutant exercised only the secondary branch of the guard (#88, judge_design round 2, architecture)
M-imports adds an import to `log-fields.ts`, which proves the "log-fields has no specifier" assertion goes red. No
mutant adds a forbidden import to a file in `src/egress/`, the rule the test exists for, so that branch is a guard
nobody has watched go red.
Rule: When a test has several assertions that each guard a separate rule, give each rule its own mutant.

### 2026-12-01: Close contract destroys the peer on a clean close and drops the tunnel tail (#88, judge_design round 3, architecture)
Design 3.2 dictates `upstream.on("close", () => client.destroy())` for every close, clean or not. When the upstream
sends its last bytes and a FIN, `pipe` writes the tail into the client socket, upstream autoDestroys and emits
`close`, and `client.destroy()` discards whatever the client socket still holds in its write queue. Judge run on
Node 22.23.1 (4 MiB body, upstream FIN, client reading slowly): 3 of 30 transfers lost bytes (102 980 in all) and
the client saw a clean EOF, not an error; with destroy only on an errored close and `destroySoon()` on a clean one,
0 of 30 lost bytes. No I-egress case transfers a body larger than the kernel buffer to a slow reader, so no test
could see it. Rounds 1 and 2 of judge_design missed it too.
Rule: In a relay, propagate `destroy` only for an errored or aborted side; a clean end goes through `end()`/
`destroySoon()` so queued bytes flush, and a test moves a body bigger than the socket buffers to a slow reader and
compares byte counts.

### 2026-12-01: destroySoon on a clean close left the draining socket with no bound of its own (#88, judge_design round 4, security)
Revision 4 replaced `client.destroy()` on a clean upstream close with `client.destroySoon()` and kept `finish` (slot
freed, `egress-closed` written) on the first close. The client socket then lives until its queue flushes, and a
client that never reads but sends a few bytes per idle period keeps restarting its own idle timer (reads restart it,
3.5) until its readable buffer reaches the high-water mark: at one byte per 899 s that is years. Judge run on Node
22.23.1 (sketch of the revision 4 lines, idle 1 s, client paused and sending 100 bytes every 100 ms): the client
socket stayed open 8 s after the upstream close with the slot already free. In revision 3 the same hold needed the
allowlisted server to keep its side open; in revision 4 it needs only one clean server close. Such sockets count
only under `maxConnections` (192), where Node drops new connections without a log line.
Rule: When a close path is changed from destroy to a graceful end, give the graceful phase its own deadline and keep
it inside the resource accounting (slot or counter), and test a peer that never reads while it keeps sending.

### 2026-12-02: Slot rule frees the slot while the lookup is still pending (#88, judge_design round 5, security)
Revision 5 made `finish` run when the client socket (and an upstream socket "if connectUpstream returned one") is
destroyed, with the client `close` listener attached when the slot is taken. A client that resets during the lookup
therefore frees its slot while `dns.promises.lookup` is still pending, so 3.5's "a slot is taken when a CONNECT passes
3.3 (so lookups are bounded too)" became false: against the round-5 sketch `proxy5.mjs`, capacity 2 and a 3 s lookup,
200 CONNECT-then-RST clients left 200 lookups pending with 0 slots used. Revision 4 called `finish` from the setup
path after the await, so it held the slot; the rewrite of when `finish` runs dropped a bound nobody re-checked.
Rule: When a rewrite changes when a resource is released, list every bound the old release point gave (here: pending
lookups and connects) and state in the new rule which condition still holds each one, with a case that pins it.

### 2026-12-02: Revision 6 moved when a slot frees but left F1 and the 3.5 setup-deadline row describing the old effect (#88, judge_design round 6, operations)
Revision 6 holds a slot until the lookup returns, past the 504 of the setup deadline. F1 ("DNS down or slow") still
says the effect is `502`/`504` per request with the setup deadline as mitigation, and the 3.5 setup-deadline row only
points to the slot rule. Under sustained DNS slowness pending lookups (queued behind libuv's 4 threads) keep their
slots after their 504s, the slots fill, and every new CONNECT gets `503` logged `reason: "capacity"`, which sends an
operator to F4 (flood) instead of the resolver. What bounds a lookup's duration is not stated either.
Rule: When a change moves a release point, re-read every failure-mode row and bound row whose effect or mitigation
depended on the old one, and state the new observable effect (status and log reason) there, not only in the rule.

### 2026-12-01: Sweep checked dictated sentences at the tip only; one guard half never seen red (#270, judge_design round 1, architecture)
Section 7 lands `(dashboard)/layout.tsx` with its dictated comment ("it runs above loading.tsx's boundary, so ...
answers 307 before the fallback streams") in commit 2, while loading.tsx arrives in commit 3: in commit 2's tree the
comment names a boundary that does not exist, and the guard it explains has no reason to be there. The section 13
sweep checked every sentence against the sketch tip, never per commit. The same comment's "requireSession's redirect
answers 307" was checked for document GETs only (F6, E2, measure M2 probe), while it reads as covering the RSC
request of a client navigation, where F8 shows the loading state at the click, before any answer. The sweep also
did not catch the frame.tsx header saying the ES6 container is "shared by page.tsx" (page.tsx never renders
`DashboardStatus`; retry-focus.tsx does), and it found lib/session.ts:17 no longer naming every reader but only
dropped the design's claim instead of dictating the one-line fix. In section 4 no mutant breaks T3's "no Tab stop"
half (M4 reds only its live-region half), so that guard is never watched go red.
Rule: Check each dictated sentence in the tree of the commit that adds it, narrow every universal to the request
kinds measured, and give each assert half of a test a mutant that turns it red.

### 2026-12-01: Tester procedure moves on after a failed branch run and assumes a 0.27 GiB disk margin (#270, judge_design round 1, operations)
Section 5 says a step stops only on its stated stop, and the branch run has none: a branch `RESULT FAIL` (image
build, flaky e2e) leads straight into mA, whose red set is then unreadable and which spends about 1 GiB of a 10 GiB
disk; only the mA row says what a stage-less `RESULT FAIL` means. Step 4 claims "with 10 today the branch run
starts" from a rounded `df -g` reading; `df -k /` gave 10.27 GiB, and steps 1-3 plus the wt-branch install (four
scratch worktrees, installs, turbo builds) spend disk before the first floor check while nothing may be freed. The
slot rule picks t31 when no `pgrep` line names t31, but `isolated-stack.sh` with no slot argument runs t31
(`run=${run:-t31}`, :40); during its image build no labelled object or port exists, so preflight and `lsof` pass and
two runs share project academy-t31, whose teardown removes the other run's objects. Step 0's diff pathspec claims to
cover "what the branch builds, tests or checks against" but omits course/, tests/fixtures/course-root,
services/workspace and pnpm-workspace.yaml.
Rule: Give every stack run a stop for its own failure before the next run, check the disk floor right before the
evidence run that matters with the precise reading, treat a running stack line with no slot as t31, and derive a
"main has not moved" pathspec from what the image build and the e2e stages read.

### 2026-12-01: The per-assert mutant table missed an assert the measured sketch holds (#270, judge_design round 2, architecture)
r3/r4 section 4.1 and sweep A3 claim every E2 assert has a mutant and list two (status 307, location). The sketch the
design was measured on (95ce4da, protection.spec.ts) has a third, `expect(location).toBeDefined()`, written because
`noUncheckedIndexedAccess` makes `headers().location` `string | undefined`. No mutant can turn it red: every mutant
that drops the redirect turns the status assert red first, and a Next redirect always carries `Location`. It is a guard
nobody can watch go red, and the table that claimed "every assert" did not see it. S1's two waits (skeleton visible,
theme class) are also outside 4.1 with no stated reason.
Rule: Build the assert-to-mutant table from the `expect` lines of the sketch's test files (grep `expect(`), not from
the design's own test table, and either dictate the form that leaves no unkillable guard or list it as one with why.

### 2026-12-01: Step-0 pathspec fixed by adding the judge's five paths, not by sweeping the class (#270, judge_design round 2, operations)
Round 1 (O4) named five paths step 0's `git diff --stat base origin/main -- <pathspec>` missed. r3 added exactly
those five and deleted the coverage sentence, but the pathspec still leaves out root files the procedure's own gates
read: biome.json (`pnpm lint`, steps 1 and 6), tsconfig.base.json (extended by every package's tsconfig, typecheck),
.dockerignore (the image build context of step 4's run), .nvmrc. A main change there passes step 0 silently and the
branch is gated on a stale config. In the same section the floor is "derived" from "a run takes up to about 1 GiB
(F20)", while F20 says "at most 1.0 GiB per run on average" from `df -g` readings that round down, so one run may take
up to about 2 GiB and the stated "no run may end below 9" is neither backed nor checked after a run.
Rule: When a judge lists members of a class (paths, readers, cases), derive the whole class from the code (what each
command reads) and list it, instead of adding only the named members; a bound derived from an average is stated as an
average, never as a per-run maximum.

### 2026-12-02: A measured product gap left in a sweep file's "out of scope" list, not in the design's residuals (#270, judge_code round 1, architecture)
measure "S1 race" and run 1's trace show that a client navigation to `/` whose request starts before the
loading-boundary prefetch of `/` has ended draws the banner over an empty page (no `main`, no Skeleton) until the
response: spike 14 of 120 natural, 10 of 10 forced, and the product's own run-1 trace. sweep-r6 reported it as "out of
scope, not edited", but r6 kept the Scope line "AC68 for the `loading` state (first load and client navigation to
`/`)", added no U-item, and the failure-mode table names the race for S1 only. So the tester marked AC68 "pass" without
the case, the residual list omitted it, and commit 3's body says "while the dashboard page loads, the frame shows ...
seven Skeletons" for every load.
Rule: A measured case where the product does not do what an AC in scope says is a U-item or residual of the design
itself, and the Scope line is narrowed to match, not a note in a sweep file the tester and coder never read.

### 2026-12-01: Rewrote "a restart loses only idle windows" into a closed list that still omits terminal sessions (#230, judge_design round 1, operations)
E10.1 replaces ADR-0010 Consequences "a restart loses only idle windows" (X33) with "a restart loses what it holds
in memory: idle windows, running checks and the start records of item 14". The service also holds the terminal
sessions in memory (ADR-0011 item 4, "holds at most one session per workspace"), and a restart ends every one of
them (ADR-0011 item 4 as amended by #115, Alternatives "tmux/dtach ... would survive a service restart"). The old
sentence was already wrong about this since #32; the rewrite kept the defect while presenting the list as complete,
in the very sentence a reader of a deploy consults.
Rule: When a design rewrites a sentence that enumerates what a restart, crash or stop loses, it lists every piece of
in-memory state the service holds by grepping all ADRs that amend that service (here ADR-0010 and ADR-0011), not
only the state the current change adds.

### 2026-12-01: Exposure lists carried over from #199 narrower than the mechanism they describe (#230, judge_design round 1, security)
plans/230-design.md took three #199 sentences over unchanged, and each one states a security exposure more narrowly
than its mechanism allows. (1) ADR-0002 item 14 "Where copies can go" lets a check's stdout carry a key copy only "in
the learner's tree". But the copies that same bullet lists (the agent CLI's transcripts, `~/.bash_history`) are in the
home, which is 0755 (tar.ts:23,54), and a slot uid reads any file there whose mode lets others read it, as the
design's own item 10 rewrite says. (2) S199-10 says item 5 is complete "only with #187 (item k, residual 7)" and
leaves out item (f), residual 6. That is a rule G break: uid 1000 can plant code a grader runs, and that code can
print `checks/` into `message`. (3) The ADR-0001 Decision 5 note says the guarantee "fails only as" the residuals
state, then lists residual (2) without "its state, sizes and times".
Rule: When an amendment restates a residual or an exposure list, compare it with the mechanism and with the full
residual text, word for word, even when it is copied from an earlier reviewed design. An "only" or "complete only
with" sentence must name every residual that reaches the same sink.

### 2026-12-01: Scoped the end kinds in ADR-0010 against #282 but left S199-6's "every other end of the container ... is the end `container-ended`" (#230, judge_design round 1, architecture)
The design widened `no-result` and `container-ended` in ADR-0010 item 14 to what #282 does (X21, X22), and the research
(finding 2) noted that a stop during a run ends "`container-ended` (or `no-result`/`exit` by timing)". S199-6 in the
same design still says "every other end of the container after `started` is the end `container-ended`". In #282 a
container that ends after `started` can also reach web as `no-result` (stream framing or socket error, D:583-586,
decided without inspecting the container; exit-status read error, D:603-609), as `exit` with the code read when the
container inspect fails (D:379-388), or as `timeout-kill` when the per-check timer fires first (D:589-594).
Rule: When the design scopes an end, stage or bound to the code in one ADR, grep every sibling ADR text of the same
design for that end's name and re-check each "every"/"is the" sentence about it against the same code lines.

### 2026-12-01: The revision-2 sweep fix "unless the service is killed (residual 3)" rests on a gloss the sweep never checked (#230, judge_design round 2, architecture)
R2-9 turned the Cleanup universal into "ends with one cleanup unless the service is killed (residual 3)", and residual
(3) glosses that as "killed (SIGKILL, out of memory)". The service also ends with no cleanup without being killed: it
has no `uncaughtException` handler (main.ts), #282's own `#finish` doc says a throw in a timer callback "ends the
process" (D:686-689), and `main().catch` calls `process.exit(1)` when the startup reconcile pass rejects while the
server already listens (main.ts:119-140). E10.1 Consequences then sends "a crash" to residual 3, which names only
kills. The same sweep left the Slot trust gloss "(it ran before the process started: ...)" for "the service process
did not make that start itself", false for a `docker start` by the host user while the process runs. Neither gloss has
a row in plans/230-sweep-r2.md.
Rule: When a fix replaces a universal with "unless X (residual n)", sweep residual n's own wording as a closed list
against the code, and give every parenthesis that explains a condition its own sweep row; delete a gloss that only
covers the common case.

### 2026-12-01: Landed text names #187 as the pending owner of residuals 2, 6 and 7 after #187 closed (#230, judge_design round 2, operations)
Revision 2 was finished at 16:36Z; #285 merged at 16:37Z, closed #187, did item (f) (no grader directory under `/tmp`
or `/dev/shm`) and split item (k) into #275 to #278 and the port control into #274. The blocks still say "residual 6,
until #187 item (f)", "(6) Graders that still name `/tmp` or `/dev/shm` (rule G), until #187 item (f)", "(7) ...
until #187 item (k)" and "graders that still pass material there are #187's members", and section 7 sends residuals
6 and 7 to #187. Applied to current origin/main, H0 to H5 and R1 to R5 all pass, so no gate sees it: an ADR would
send its reader to a closed issue for open work (the reason A4 gives for #273 over #196). The drift mitigations F5
and F8 watch #282's head and line numbers, not the state of the issues the text names as owners.
Rule: Before handing a design over, and again in the coder's checklist, run `gh issue view <n> --json state` for
every issue the landed text names as the owner of pending work, and re-read the text against any merge to main since
the base that closed one.

### 2026-12-01: E2.2 anchored "after :343" with no check of where the block lands (#230, judge_design round 3, operations)
Revision 3 placed the ADR-0002 amendment by line number plus a quote of the last line. #287 added 13 lines to item 14,
so on 0d74237 line 343 is the empty line before "## Amendments". Pasting after :343 puts the #199 bullet into
Consequences, and every gate and review check stays green (H0 to H5, R1 to R3, numstat `126 1`): only ADR-0007 had a
placement gate (H3). A judge simulation on 0d74237 showed it.
Rule: Every block placed by line number gets a review check on its `git diff -U0` hunk headers (for an append,
`@@ -<last>,0 +`), so a wrong place fails a check instead of relying on the coder to prefer the quote.

### 2026-12-01: The "main moved" procedure of the #230 design treats a rebase as mechanical (#230, judge_code round 1, operations)
Design 5.1 (H0 row) says that when main moves the coder rebases, places each block by its text anchor and the tester
reruns R7 and R8. #292 (#125) then landed on main and changed ADR-0002 item 13 and item 14 "Entry", ADR-0010 item 8
and ADR-0011's residuals. Git auto-merges ADR-0002, yet the #199 block quotes the Entry sentence "... the kill exec,
any `Cmd` element or the image." that main no longer holds (it now reads "the kill and sweep execs"), and the new
text would drop the sweep exec; the kill-exec and lock-holder lists of the other blocks omit the sweep. Nothing in
the procedure reruns R4 or the sweep, so a clean rebase would have passed every gate.
Rule: A design's "main moved" step reruns the old-text quote check (R4) and the sweep against every docs/adr change
main brought, and a block that must change for it goes back to the architect, not to a mechanical rebase.

### 2026-12-01: The lock's safety argument and the pid-reuse window were stated for the happy path only (#125, judge_design round 1, security)
Design 10.4 says "a shell created after release writes its file after the glob expanded", and the ADR-0011 amendment
says a session created meanwhile "waits". That holds only when the script expanded its glob within the 6 s cap. F6
releases the lock while the exec may still be running, and nothing bounds when the script reaches its `for` line: it
can be late if the container stalls at its memory limit or CPU quota, which is likely when orphans hold its resources.
A shell opened after that release writes its file before the late glob. Its tag is not in `$*`, so the sweep HUPs and
KILLs the learner's new live terminal. R3 also gives the pid-reuse window as "from the session's end to the next start,
which can be the whole downtime of the service". But a file is also left whenever a #110 kill could not start while the
service was up, and K3 counts those files. The window then starts when that session's last process died (an OOM kill,
say), which can be hours of the container's run before the restart.
Rule: Every "the lock covers X" claim is walked through the timeout path that releases the lock. Every residual window
is measured from the earliest event that can leave the state behind, not from the scenario that motivated the feature.

### 2026-12-01: The startup hook-in had no test, and the integration step ran without building dist (#125, judge_design round 1, architecture)
Section 6 tests `sweepOrphanShells` and the script directly, but nothing runs the built entry point with an orphan
present, so deleting the one call after `await reconciler.runPass()` in main.ts leaves every test green. Section 12
itself predicts a conflict on that line with #272 and #282. Tester step 3 also runs `pnpm --filter @academy/workspace
test:integration`, which skips turbo's `build` (turbo.json:60-63 adds it only for `turbo run`), while
main.int.test.ts spawns `dist/main.js`, absent in this worktree. The ADR edits rewrote the #115 amendment entry in place
and said a timed-out sweep "leaves" the shells, which F6 of the same design contradicts.
Rule: When the feature is a hook-in at startup, one test runs the built entry point and goes red with the call removed;
every tester step that spawns `dist/` builds the package first (and again after each mutation of `src/`); ADR edits add
an amendment that replaces "as amended by #N" text, and every residual sentence is checked against the failure table.

### 2026-12-01: The production wiring line had no test, and two log kinds had no line (#125, judge_design round 1, operations)
Design 1.5 puts the whole feature behind one call in main.ts, but every test of 6.1 and 6.3 calls `sweepOrphanShells`
directly; deleting the main.ts call keeps all of them green, and no negative run touches it, although the issue asks
for "gone after a second instance's startup pass". Section 5 gives no text or level for the two common results,
`nothing-owed` and `swept`, while U-sweep-lines pins "the exact line and level (section 5)" for six kinds and
I-sweep-orphan asserts a `swept` line. The tester procedure also asked N1 to leave "every other test of that file green"
when N1 necessarily reddens I-sweep-invalid too, and its step 5 scratch container had no name, label, uid or cleanup.
Rule: For a feature reached through one wiring line, one test drives the real entry point (spawned main) and one
negative run deletes that line; every result kind a test pins has its line and level written in the failure table;
each negative run lists its full expected red set.

### 2026-12-01: The early-release residual named the cap only, not every path that stops waiting on a running exec (#125, judge_design round 2, security)
Round 2 added R5 and the ADR-0011 sentence "a sweep whose 6 s cap fired before its script listed the pid files ... can
kill a session created after the service released the lock". But the cap is not the only way the lock is released
while the sweep exec still runs. The design follows the check-process.ts:112-119 poll pattern, where an exec inspect
that rejects ends the wait at once, and section 3 says `sweepShells` rejects with the runtime's classified errors. So
an exec inspect answering 500 or failing on the socket, or a detached start whose answer is lost after Docker started
the exec, rejects the task, F2 logs "failed" and releases the lock, and the script may still be before its glob. F2's
outcome ("that container skipped") does not say the exec may still run, U-sweep-exec has no exec-inspect-500 row, and
R5 and the ADR text name only the cap. The round 1 rule said "the timeout path"; the class is every exit of the wait
that does not observe the exec's end.
Rule: A residual about releasing a lock while remote work may still run lists every path out of the wait that did not
observe that work's end (timeout, each rejecting call after the work may have started), and the failure table and the
tests name each of them.

### 2026-12-01: Round-1 scratch-container finding fixed in step 5 only, step 6 left; spawned main given an env that fails config (#125, judge_design round 2, operations)
Round 1 failed the step 5 scratch container for having no name, label, uid or cleanup. Revision 2 deleted step 5
but kept step 6 ("rehearse `[ -f ]` on a FIFO, `rm -f` of a FIFO, a name with a space through `set --`"), which per
section 2 runs on `node:22.23.4-alpine`, i.e. in a container the procedure again does not name, label or remove.
The new I-main-sweep spawns `dist/main.js` "with `WORKSPACE_INSTANCE` and `COURSE_ROOT`" only: `loadConfig` requires
`WORKSPACE_SERVICE_SECRET` (32+ chars), so main exits 1 before the sweep, and without `WORKSPACE_PORT` it binds the
default 4100 instead of a free port.
Rule: When a finding names one step of a class (a container the procedure creates), grep the whole procedure and the
"to be rehearsed" notes for every other step of that class; every spawned entry point lists its full env, checked
against config.ts's required variables.

### 2026-12-01: A copied poll pattern brought its early exits along, and the lock argument ignored them (#125, judge_design round 2, architecture)
K1 adopts "the check-process.ts:108-126 pattern" for the sweep's wait. That pattern has three exits: the exec ended,
the cap fired, and `inspectExec` rejected (check-process.ts:114-118, `finish` at once). Section 3 also makes
`sweepShells` reject with the classified errors, so a lost answer to `startDetachedExec` after Docker started the
exec ends the lock task too. Revision 2 walked only the cap exit into R5, F6 and the ADR-0011 text; F2 still says
"that container skipped" with no word that the script may still run, and U-sweep-exec has no inspect-500 row. The
round 2 hook-in test (I-main-sweep, the fix of the architecture round 1 finding) also spawns main with an env that
`loadConfig` rejects (no `WORKSPACE_SERVICE_SECRET`, default port 4100), so it cannot reach the sweep: the fix was
written against the test's intent, not against the entry point's startup preconditions.
Rule: When a design reuses an existing function's pattern, list every exit of that pattern (each `finish`/`return`/
rejection) and carry each one into the failure table, the residuals and a test row; a test added to drive a real
entry point is traced through that entry point's config load before it is declared.

### 2026-12-01: An expected rg output written without running the rg on main (#211, judge_design round 1, architecture)
Design 5 step 4 expects `rg -n 'color-scheme|colorScheme|scrollbar-|webkit-scrollbar|accent-color' apps/web
--glob '!e2e/**' ...` run from the worktree root to list "exactly the two globals.css rules". Run on origin/main
9840c36 it already prints 30 lines: the glob is matched against `apps/web/e2e/...` and excludes nothing, and
`prefers-color-scheme` in apps/web/lib/theme-script.ts:1,4 matches `color-scheme`. Under the design's stop rule a
correct branch stops the tester at step 4.
Rule: Every expected output a tester procedure states for a grep or rg is first run on the base commit, and the
design names what that run printed.

### 2026-12-01: Pixel expectations of a stack-only temporary spec not checked against glyphs and the fold (#211, judge_design round 1, operations)
Design 5 step 5 expects the frame clip to hold 0 pixels of the LIGHT set {#fafafa, #c1c1c1}. A dark box with
the terminal's text colours and no scrollbar at all measured #c1c1c1 x36 (glyph anti-aliasing; the same box empty
measured 0), so the line fails whenever xterm shows text. The S-code clip is taken from the pre's box with no
scroll into view, and the AC75 block is at theory.md:104 of 150; a clip outside the viewport throws "Clipped area
is either empty or outside the resulting image". The spec runs only inside a full isolated-stack.sh run under a
no-rerun stop rule, so either defect costs a whole run and a design round.
Rule: For a spec that can run only inside the stack, rehearse every exact-count pixel expectation on content like
the real page (text, borders) and every clip on an element below the fold before the design states them.

### 2026-12-01: Merge target named as a moving ref while its checks pin a sha (#289, judge_design round 1, operations)
The #289 addendum merged `origin/main` and stated it equals 8a61f4a, while the judge_code input and the merge message
expect exactly #280 (22 files, +821/-47). By review time origin/main was 300f316 (#285, 41 more files incl.
package.json), so the procedure as written produces a merge its own section 3 calls a FAIL, with no step that checks
the ref before merging.
Rule: When a step acts on a ref that later checks pin to a sha, act on the sha (or check the ref equals it first,
with a stop), and recheck the ref at review time.

### 2026-12-01: Dictated comment C3 names `spec_flags`, which U-smoke-flags counts (#169, judge_design round 1, architecture)
The #169 design moves the `id` run line so U-smoke-flags stays green, then dictates comment C3 above it ending "the
only two that use spec_flags". U-smoke-flags (smoke-flags.test.ts:253) collects every trimmed line of smoke.sh that
`includes("spec_flags")`, comments too, and requires exactly `spec_flags=(` plus the two run lines; the comment line
is a fourth entry and turns it red. The design's own tester step 1 (`grep -n 'spec_flags'` -> 3 lines) would stop on it.
Rule: Before dictating a comment into a file a test greps, run the test's filter over the dictated text, not only over
the code lines it was built around.

### 2026-12-01: Tester procedure commands not run, and the parallel-session case not walked (#169, judge_design round 1, operations)
Step 4 lists two image references in one `docker image ls`; Docker 29.9.2 refuses it ("'docker image ls' requires at
most 1 argument", rc 1), so the tester stops at preflight. Step 6 wants the OK line as the line before `build-rc=`,
but when the `academy-workspace:t33-169` tag that step 4 explicitly allows exists with another Id, the build script
prints a second line after OK (build-workspace-image.sh:188-190) and leaves the old image untagged with no cleanup
step. Step 9 wants an empty diff of the `academy.workspace.test-run` listings, which a parallel session's smoke run
starting or finishing in between breaks, with no retry allowed.
Rule: Run every listing command of a tester procedure once before dictating it, follow every allowed precondition to
the script line it changes, and state for each before/after diff which lines another session can add or remove.

### 2026-12-01: Round-2 sweep fixed the test-run diff but not the owner snapshot diff of the same step (#169, judge_design round 2, operations)
Round 1 failed step 9's test-run diff because another session's run can change it. The rework made that diff
report-only but left `diff snap-before snap-after` "prints nothing", while snap.sh's image line
`^(academy-web|academy-workspace-service):` matches every tag, including `:t31`/`:t32`, which
`services/workspace/test/manual/isolated-stack.sh` (TAG=$run) creates and removes in other sessions. During the
round-2 review `academy-web:t32` and `academy-workspace-service:t32` were listed and gone a minute later. Step 4 also
lets the tester remove a pre-existing `academy-workspace:t33-169` on a name match, which tester.md step 4 forbids
("a name or label match alone never makes an object this run's own").
Rule: When a finding is about one before/after diff, apply it to every diff and snapshot line of the procedure, and
check each removal against tester.md's own-object rule before dictating it.

### 2026-12-01: Dictated stub docstring claimed a rule the stub applies only to content-length bodies (#169, judge_code round 1, architecture)
Design 4 C7 dictated "A request that offers the Bash tool ... gets one Bash tool call" while 1.2 has the stub read
only `content-length` bytes. A POST sent with `Transfer-Encoding: chunked` and no length offers Bash but is read as
an empty body and answered "stub done" (measured with http.client against the stub's Handler). The coder narrowed the
sentence to POST for the non-POST case, and the chunked case stayed false.
Rule: A dictated comment that states a decision rule over input names the input form the code actually parses
(here: the body read by content-length), and is checked against every transport form, not only the request method.

### 2026-12-02: A "cannot meet" cell proved by a test whose assertion assumed a microtask order (#272, judge_design round 1, architecture)
Design section 2 said `onStopping` cannot meet S3 in production because the stop's hook runs only after the start
answered, "in S4 or later", and P1 asserted `phase=setup`. In `KeyedMutex.run` the `tail` reaction (`lock.ts:22`) is
registered on `result` before the runner's `settle` (`runner.ts:290`), so when the start resolves the queued stop's
task, and with it the hook, runs one job before the runner's `await` continuation reaches `#adoptProcess`: the run is
still `phase=starting` with no process. P1 would be red on the correct code, and M15 (hook before the lock) gives the
same phase, so P1 could not catch it. The researcher made the same claim and the design copied it.
Rule: A cell that depends on which of two promise continuations runs first is decided by listing the reaction
registration order in the code (who called `.then` on which promise, in what order), not by "after the start answered".

### 2026-12-02: A unit test let the promise under test reject across a flush with no handler (#272, judge_design round 1, architecture)
U7 rejects the fake terminate, flushes with `setImmediate`, and only then attaches `expect(done).rejects`. `done`
rejects during the flush with no handler, so Node emits `unhandledRejection` and vitest fails the run on the correct
code, and the design's "second signal" for M12 becomes the same report.
Rule: A test that expects a promise to reject attaches its handler (or the `expect(...).rejects`) before the step that
makes it reject, whenever a macrotask flush sits between them.

### 2026-12-02: "No grader left" oracle fixed to uid 2000 in a test that runs two slots (#272, judge_design round 1, security)
Design 6.1 defines the oracle as `uidProcesses(containerId, 2000)` and 6.2 applies it to I-r-pair, whose second run
takes slot 1, uid 2001 (`identity.ts:79`, `CHECK_UID_BASE + slot`). A slot-1 grader left running cannot turn the test
red, yet the table's "No grader left" column claims it for both runs.
Rule: A per-slot oracle is parameterised by the slot each run took (read from its end log line) and run for every slot
the test used; a column that claims "none left" names the uids it counts.

### 2026-12-02: "No grader left" oracles that no step or mutation ever shows red (#272, judge_design round 1, operations)
Design 6.1 polls `uidProcesses` until empty and asserts `[]`, but no test first shows the grader in the listing and no
row of the mutation table names an oracle as its red assertion. A wrong uid, a container id that does not match, or a
`started` before the `sleep` shows in `/proc` all leave the oracle green with nothing proved. `checks-exec.int.test.ts`
already does it right: it asserts `before.some(... "sleep 300")` before the terminate (:317-319, :463).
Rule: Every "none left" oracle has a positive control in the same test (the named process listed before the end), or
a mutation row whose first red assertion is the oracle.

### 2026-12-02: Child stdout asserted after `exit`, which can fire before the pipe is read (#272, judge_design round 1, operations)
I-main-sigterm (4) asserts a `cleanup=cleanup-started` line in the spawned service's stdout "after the exit". That line
is the last thing the process writes (pino's async sonic-boom, flushed at exit), and Node's `exit` event may fire while
the child's stdio is still open, so the line can be missing on correct code. I-main-stop (3) reads stdout after an
HTTP answer, a different channel with no ordering guarantee.
Rule: Output of a spawned process is asserted after its `close` event, or polled with a stated cap, never right after
`exit` or after an answer on another channel.

### 2026-12-02: A per-test timeout whose derivation leaves out the caps the tests poll on (#272, judge_design round 1, operations)
Design 6.1 sets 120 s per test from "startup 15 s, start bound 60 s, cleanup cap 30 s, plus the PUT". I-r-abort waits
for `started` (60 s cap), polls the end line (60 s), `busySlots` (30 s) and the oracle (30 s): 180 s; I-main-sigterm
adds the 10 s race and a 30 s oracle to the 15 s startup and 60 s start: 115 s plus an unbounded PUT. A red test then
dies as "timed out" instead of at its named assertion.
Rule: A test timeout is derived per test as the sum of every wait that test makes, each with its code anchor, and
the table shows the sum; a cap that cannot fit is shortened or the timeout is raised.

### 2026-12-02: Dictated comment changes listed per file, not per commit, so commit 2 documents commit 4 (#272, judge_design round 2, architecture)
Design 1.1 says the `StopHooks` doc (`manager.ts:34-37`) and the `stopHooks` option doc (`:60`) are "rewritten for two
listeners", and section 10 puts "`StopHooks` docs" in commit 2, where the fan-out carries the terminal registry only;
the runner joins in commit 4. The other dictated comments (`main.ts:16-19`, `:84`, `test/support/http.ts:71`,
`runner.ts:175-178`, the `#terminateOnce` doc) have no commit at all, though each depends on code from commit 2, 4 or 5.
A faithful coder writes a doc in commit 2 that is false until commit 4.
Rule: In a commit plan, assign every dictated comment change to the commit whose code makes it true, and give its
wording at that commit when a later commit changes it again.

### 2026-12-02: A per-test sum that counts one wait for a test that makes it once per run (#272, judge_design round 2, operations)
Round 2 derived each per-test timeout from its waits, but I-r-pair's row ("started 20 + probe 5 + ends 20 + oracle 30")
counts one `started` wait, one probe, one end and one oracle for a test with two runs, two probes (uids 2000 and 2001)
and "oracle `[]` for each slot". Run one after another, as "waits run one after another" in 6.1 says, they sum to
216 s plus margin against a 155 s timeout, and the second probe can start 5 s after `started`, so
`GRADER_SEEN_CAP_MS`'s "half of `pair`'s 10 s sleep" no longer keeps the grader alive for the whole probe.
Rule: A per-test sum counts each wait once per run, slot or uid the test makes it for, or the design states that those
waits run concurrently and counts the group once.

### 2026-12-02: Per-commit comment list delegated some docs to table text that names later commits (#272, judge_design round 3, architecture)
Round 3 gave exact wording per commit for the named comments, but commit 3's `check-stream.ts` cap docs were "the
Source column of the 6.1 table, as written there". That column says `END_CAP_MS` holds because "an abort, stop or
`stopAll` ends the run synchronously", which is false until commits 4 and 5, and the helper docs were "its bullet,
cut to the contract", not wording at all. Two dictated docs were also false at their commit: the `fanOutStopHooks`
doc said a throwing getter is followed by "the next hook", while section 1 returns at once, and the commit 5
`main.ts` header said "no open check response holds the close", which F11 and R2 of the same design contradict.
Rule: Every comment a commit writes has its literal wording under that commit, never a pointer to design text, and
each sentence is checked against that commit's code and against the design's own failure modes and residuals.

### 2026-12-02: A rewording added a new "each test that uses these caps", and the S8 fix reached `stopAll` but not `onStopping` (#272, judge_design round 4, architecture)
Round 4 rewrote the commit 3 `MARGIN_MS` doc as "Added once to the timeout of each test that uses these caps", while
the same commit moves I-main-key and the exit-1 test onto `withCap(closed, CLOSE_CAP_MS)` and leaves both on vitest's
default 60 s. The sweep also changed the `stopAll` doc to "ends every run not yet ended" because an S8 run is untouched
by the end guard, and kept the `onStopping` doc's "Ends each of its runs `service-stop`", which the same S8 row
falsifies.
Rule: A rewording is a new claim: check every quantifier it adds against every user of the file at that commit, and
when a sweep fixes a quantifier for one reason, grep that quantifier in every sibling comment and apply the reason there.

### 2026-12-01: New destructive path relied on label checks no test can turn red (#92, judge_design round 1, security)
The #92 design lets `ensure` remove a stopped container before re-creating it, protected by the identity guard at
`runtime.ts:137-139` and the label re-check in `#removeChecked`. Neither had a test or mutation row: the runtime
integration tests have no ensure-on-foreign-container case and `I-mismatch` covers only stop and remove. A foreign
stopped container has no spec label, so the new compare calls it "differs" and only those two checks stand between
it and a remove.
Rule: Every guard in front of a new destructive call gets a test that starts from the object it must refuse and a
mutation row that deletes that guard and sees the test go red.

### 2026-12-01: Docker behaviours the security argument needs were cited, not rehearsed (#92, judge_design round 1, security)
The #92 ADR text says the create body's label wins over the image's, and RC3/section 6 rely on a 409 for a remove
without force of a running container and on `State.Running` being true while paused. Section 14 rehearsed the image Id
and commit premises but none of these three; research measured the merge only with no key set on both sides.
Rule: Each Docker behaviour a safety claim or ADR residual rests on gets its own rehearsal command in section 14 with
the expected output, run on the collision or edge case, not the common case.

### 2026-12-01: Dictated comments and ADR text said "any value" for a digest that leaves out two keys (#92, judge_design round 1, architecture)
The #92 design hashes the create body without `Labels` and `Image`, yet the dictated `spec.ts` header ("A change of any
value reaches existing workspaces through the spec label"), the pin comment ("Changes with any create body change") and
RC7 / ADR-0002 item 5 ("a change ... that the create body does not carry ... bumps `SPEC_REVISION`") all speak of the
whole body, so a label change reaches no existing workspace and no rule says to bump. The same design wrote the
`created` definition for "a container re-created on a volume without the marker" although the start-404 re-create of
the same file reports `started` there, and reused #181's word "re-create" (the adopt loop's create retry) in the same
ADR item for a different act.
Rule: Every dictated sentence about what a digest, filter or term covers names its exclusions, and every new use of a
word an ADR item already uses is checked against that item's existing meaning before it is written.

### 2026-12-01: Owner snapshot matched other sessions' images and left out the learner volumes (#92)
Design 13.1 snapshots images by `reference=academy-*`, which also lists other sessions' agent tags
(`academy-workspace:t33-291` was present during the review), so a tag another session adds or removes during the
run makes the 13.5 diff STOP the tester for nothing #92 did. The same snapshot left out the owner's
`wks-local-*-files` volumes and `wks-local-net`, the objects a re-create or the M9 `removeVolume` mutation would hit.
Design 18 also named #88 as the network follower after #88 was split (part B is #293), and anchored the ADR-0010
entry "after the #125 entry" while #230 appends there too.
Rule: An owner snapshot lists the owner's objects by exact name or exact owner label, never by a prefix other runs
share, and includes every object the change under test could damage; before naming a sibling issue in a merge plan,
read its current design file.

### 2026-12-01: Mutant without a placement claimed "only it" red, and a config-imported module missed the erasable-syntax rule (#111, judge_design round 1, architecture)
Design 5.1 says M2 "remove and recreate an existing folder" turns T2 red "and only it", and 6.2 makes the tester
expect exactly that row red. The contract (lstat, mkdir if absent, refuse symlink / non-directory / foreign uid)
has no removal step, so M2's place is the tester's guess: inserted where lstat finds the path, it also turns T3
(the symlink becomes a fresh folder) and T5 (the file becomes a folder) red, and the run comes back NOT AS EXPECTED.
The same design dictates the header of `apps/web/lib/firefox-home.ts`, a module `playwright.config.ts` imports,
without the convention both siblings carry (`disposable-stack.ts:4-5`, `stack-web-container.ts:11-12`: erasable
syntax only, imported by its `.ts` path), while it asks for a new error class the coder may write with a parameter
property.
Rule: Each mutant names the exact line it changes, and its expected red set is derived from every test whose input
reaches that line; a new module imported by the Playwright config inherits the config-import conventions in the
design text.

### 2026-12-01: Tester block under set -e with a grep -c that must print 0, no mkdir of S, and a guard that accepts staged files (#111, judge_design round 1, operations)
Design 6.1 runs under `set -euo pipefail`, but step 6 expects `grep -c CFFIXED_USER_HOME` to print 0 on red: grep
exits 1 on no match, so the block dies there without a line (rerun by the judge: rc 1). Step 2 writes into `$S`,
which no step creates (rc 1, "No such file or directory"). Step 3 passes on an empty untracked list; if the coder has
staged or committed the two new files, step 5's `git apply` (no `--index`) leaves them untracked in green, so the
mutant step's `git diff --stat` is empty and `git checkout --` fails with "pathspec did not match" (simulated in a
scratch clone).
Rule: Run every tester block once under its own shell options before handing it over; a count that may be 0 is
captured with `|| true`, every output directory is created by the block, and a copy of the task into a clone works
whether the new files are untracked, staged or committed.

### 2026-12-04: Composed host procedures without walking each composed step's side effects (#313, judge_design round 1, operations)
The #313 design reused `restore`'s steps inside `rollback --restore-db`, but those steps end with `docker start <web>`,
which starts the release being undone on the restored database and re-runs its migrations before `compose up` switches
to the target. The same pattern repeated: internal backups inside `deploy`/`restore` take the non-blocking lock their
caller already holds (a second `fcntl.flock` in one process is refused, measured), pruning `academy-workspace:r-<old>`
fails while stopped workspaces still use that Id (measured: `conflict ... must be forced`), and the `:dev` rebuild
decision compared git trees with the recorded current release instead of the image actually tagged `:dev`.
Rule: When a procedure calls another procedure or reuses its steps, list the callee's every side effect (starts,
locks, tags, deletions) and check each one against the caller's state at that point; decide from the real object
(image label, lock owner) rather than from recorded state.

### 2026-12-04: Trust gates and trust claims resting on names and configs the design never pinned (#313, judge_design round 1, security)
D22 ("deploy only commits contained in `origin/main`") resolved `origin/main` by its short name. A tag named
`origin/main` shadows `refs/remotes/origin/main` (gitrevisions order; measured: `merge-base --is-ancestor <unreviewed>
origin/main` exits 0 with only an "ambiguous" warning, and `rev-parse origin/main` returns the tag's commit), and
`git fetch` auto-follows such a tag, so the gate and the operator's routine `deploy origin/main` both run unreviewed
code. The same round found an ADR claim ("`X-Forwarded-For` cannot be forged from a client") that holds only if the
operator's Caddy has no `trusted_proxies` covering its source, and an optional overlay that joins web to an external
network whose members were never checked.
Rule: Every security gate names refs, networks and paths in their fully qualified form (`refs/remotes/origin/main`,
`--end-of-options`, `--no-tags`), and every protection claimed in an ADR names the setting it depends on and the check
that verifies it.

### 2026-12-04: State-machine and test-plan gaps in the #313 host tool and origin design (#313, judge_design round 1, architecture)
Rollback sets `previous = undone`, so a second `rollback` moves forward, and D17 then demands `--restore-db` and
restores the dump taken before the older release's original deploy: a forward move becomes a large data loss. The
deploy dump is taken before a build of up to 25 min while web serves and workspaces can be restarted, so D17's "dump
taken right before" is not the state right before the migration. Mutant M-r3 names a row whose Host is refused by
the host check first, so the mutant cannot turn it red. The origin rules are implemented twice (TS and Python) with
two hand-copied case tables. The ADR-0008 amendment names item 5 for the redirect (it is item 8) and states that the
app reads no `X-Forwarded-*` header, while Next reads `X-Forwarded-Host` for server actions and Better Auth reads
`X-Forwarded-For` for the limiter, which residual 9 itself relies on.
Rule: Walk every state transition twice in a row (deploy, rollback, rollback again) and place each safety copy
directly before the step it protects; for each mutant, trace the named input through every check that runs before
the mutated line; a rule implemented in two languages shares one case-table file.

### 2026-12-04: Variant N checks who reaches web, not where Caddy's upstream name resolves (#313, judge_design round 2, security)
Round 2 closed S2 with a dedicated internal network and an exact member check, but Caddy's upstream is the DNS name
`academy-web`, and Docker's embedded DNS resolves it over every network Caddy is on. Measured on the laptop (Engine
29.9.2): a container with alias `academy-web` on Caddy's other network won 3 of 3 lookups against the real web on the
dedicated network, so any member of the shared network the design itself calls untrusted receives the sign-in
password and the session cookies. The member check reads `docker network inspect .Containers`, which lists running
endpoints only: an exited or created container attached to the network passed unseen (measured; `docker ps -a
--filter network=` also misses a created one). K13 and K14 are greps that miss a lower-case header name and a JSON
`"admin"` key.
Rule: When a topology fix restricts who can reach a service, also prove that the proxy's upstream name or address can
only mean that service, list members from container configs rather than live endpoints, and verify a security-relevant
setting by measuring its effect (a listening socket, a resolved address), not by grepping one config syntax.

### 2026-12-04: Failed-operation states unmodelled and "zero Docker calls" rows against an order that calls Docker first (#313, judge_design round 2, architecture)
Round 2 walked the 6.12 transitions for successful operations only. A `rollback --restore-db` from Y to X that fails
after its `up` (step 12 timeout or step 13 smoke) leaves X's web running on the restored X-schema database while the
state still says `current = Y`, and prints "web is stopped". `restore <pre-rollback ...-Y.dump>` then passes the
restore guard (d = schema_sha = Y) and runs `docker start <web id>` on X's container: older code on a newer schema,
the O1 class the design claimed closed. Separately, 6.5 step 1 runs the host checks (including "tool clone has no tag")
before the 6.4 gate, so the S-ref tag-shadow row cannot get "is not on refs/remotes/origin/main" on correct code and
M-t8 is masked by the earlier check (the A5 class again); the tag check exists in two places, so M-t9 is ambiguous;
and every "refused, zero Docker calls" row (S-ref, S-deploy preconditions, S-rollback, S-restore) contradicts host
checks that run `docker version`/`docker info` first.
Rule: Walk every operation's failure exits, not only its success row: each failure leaves a state that every other
command must either recognise or refuse. Before writing "zero calls" or "refused with <message>" in a row, read the
step list from `cli.main` down and confirm nothing earlier makes a call or refuses first; each check lives in one place.

### 2026-12-04: First-deploy fix-forward dead end and failure lines chosen by step index (#313, judge_design round 2, operations)
Deploy precondition 3(a) refuses any sha other than an attempt that reached `up`, and rollback refuses when there is
no `current`; so a first deploy that reached `up` and failed for a code reason can only be retried with the same
broken commit, while the failure line tells the operator to "fix the cause and rerun deploy". Separately, the failure
line is picked by the step number (k <= 14: "<c12> still runs, no rollback needed, no --restore-db"), but step 5 keeps
`reached_up = true` on a retry, so a retry that fails before its own `up` stops and restarts the attempt's web and
prints a line that is false; and `:dev` is retagged (step 13) before `reached_up` is written (step 14), so the
"a failed deploy never moves `:dev`" claim fails on that write.
Rule: For every refusal, name the command that gets the operator out of that state, and check it exists for the
first run too; derive each failure line from the recorded state (`reached_up`), never from the step index alone.

### 2026-12-04: Host-networked front made "loopback" mean every host process; schema guard reads the db without a fail-closed parse (#313, judge_design round 3, security)
Round 3 dropped variant N because members of a shared network "would reach web directly with any `Host`, `Origin` and
`X-Forwarded-For`" (ADR-0014 alternatives), then required a host-networked Caddy and an upstream `127.0.0.1:<WEB_PORT>`
without saying that the same reach now belongs to every process on the host and every `network_mode: host` container
of the other stacks (monitoring exporters often run so). Web trusts loopback hosts and http loopback origins
(`LOOPBACK_HOST_PATTERNS`, relay `LOOPBACK_HOST`) and the limiter keys on a single-address `X-Forwarded-For`, so those
callers bypass Caddy and the limiter; ADR-0008's residuals were accepted for "a loopback-only single-user stack", a
premise that no longer holds on a shared host. Separately, the schema guard and the dump marker read
`drizzle.__drizzle_migrations` through `psql -tAc` with no rule for a non-zero exit, an answer other than `t`/`f`, or a
line that is not a bounded integer (`created_at` is a nullable bigint), so a failed or odd read can become `M = {}` and
let older code start on a newer schema, and a DB value flows into a dump file name unchecked.
Rule: When a design narrows a trust boundary to "loopback", list who shares that loopback on the target host and carry
it into the ADR residuals with a K check; every read that feeds a safety decision or a path states its exact accepted
output and refuses everything else, with a test row and a mutant.

### 2026-12-04: Schema guard checked while a web that migrates on restart still ran; "no db container" read as "no database" (#313, judge_design round 3, architecture)
Round 3 made the schema guard the one rule that keeps older code off a newer schema and stated "C8 runs only after the
guard passed on the database C8 will meet". On the plain path the guard runs in phase B, before C4 stops web. After a
failed deploy of Z the running web may be Z's: it exits 1 on a failed migration and `restart: unless-stopped` retries
it, and a `compose up --wait-timeout 300` can give up while Z's migration transaction is still running. `deploy <current>`
then reads `M` without Z's migration, Z's web commits it during C1-C3 (up to 25 min with a build), C4 stops web and C8
starts the older release on Z's schema. Separately, B3 treats zero db containers as a first deploy and skips the
guard and the dump, but `docker compose down` (no `-v`) or `docker rm` leaves the `db-data` volume with the newer
schema, and the next `up` starts the older code on it.
Rule: A guard that protects a start is evaluated after every process that can change its input is stopped (re-run it
right before the action, with a row and a mutant on that order); a "nothing exists yet" skip is decided from the data
itself (the volume or the database), never from the absence of a container.

### 2026-12-04: Recovery text points at commands that cannot run in the state it names (#313, judge_design round 3, operations)
Round 3 promised failure text "true at every step" and a way out for every failure, but did not run the way out from
each state. After `dropdb --force` and before `createdb` (tool killed, ssh drop outside tmux, createdb error) the
database does not exist: the guard select, the table count and `pg_dump` all exit non-zero (measured,
`postgres:17.6-alpine`, a container restart does not bring it back), so `deploy`, `deploy --restore-db` and `restore`
each fail before they replace anything and no tool path recovers. Separately, the failure line, `status` and
`deployed` print 12-char shas while `deploy` accepts only `main` or a 40-hex sha, so `deploy <current>` from 6.6 and the
A8 drill cannot be typed from anything the tool prints.
Rule: For every row of a "what each failure leaves" table, run the printed recovery command against that exact state
(including the state between two calls of a non-atomic step) and check that every value the text tells the operator
to type is printed in the form the command accepts.

### 2026-12-04: "No host address on the bridge" and "resolves only the names on that network" claimed without a row that can see either (#293, judge_design round 1, security)
The #293 design writes into ADR-0002 that with `gateway_mode_ipv4=isolated` "the bridge has no address on the Docker
host" and that a workspace "resolves only the names on that network". Measured by the judge on Desktop 29.9.2: once a
member joins, the isolated bridge gets an IPv6 link-local address on the host (`inet6 fe80::.../64 scope link`,
`disable_ipv6` 0 on every `br-*`); the only thing keeping a workspace off it is Docker setting `disable_ipv6=1` on the
container's `eth0`, which no row, test or mutant checks (N1 reads the network property, G1/G2 are IPv4 only). For DNS,
E3 and D1 accept `UNREACHABLE (TIMEOUT)` for a name, and the 3 s TCP timer fires before the 5 s `EAI_AGAIN` (M2), so
no row could tell a resolving name from a refused one on CI's Linux engine. G1's "no bridge address" is read from IPAM
metadata, not from a connection.
Rule: For every "no path" claim of a network design, name the row that opens a socket (or reads the container's own
interface table) on that path for each address family and for DNS, on every platform it is claimed for, and the red
run that turns it red; a property read from inspect metadata is not that row.

### 2026-12-04: Existing tests and ADR sentences that the network change turns false were left out of the plan (#293, judge_design round 1, architecture)
The #293 design lists the tests it changes and calls commit 2 green, but two existing integration tests go red under
it and are not mentioned: I-network (`runtime-stop.int.test.ts:464`) expects `timeout connect` to a helper on another
network, and from an isolated internal network that connect answers `ENETUNREACH` at once (measured by the judge on
Desktop 29.9.2); I-objects-network case 2 (`objects.int.test.ts:63-74`) adopts a plain `docker network create` of our
name, which is exactly the fixture the new I-network-refused expects to be refused, and the CLI helper
(`docker-cli.ts:261`) cannot make an isolated network. `identity.test.ts:63` and the exact egress object in
`compose.test.ts:162-190` (with its describe comment) also change unmentioned. In the ADR text, item 3 still names
`wks-<instance>-net`, the residual box keeps "Workspace containers have unrestricted outbound network", and the item 14
anchor occurs three times (original at :257 and both sides of the #199 amendment at :472-474).
Rule: Before declaring a commit green, grep every test and ADR line that names the changed object (network name,
`Env`, compose block) or asserts on the path the change cuts (timeouts, reachability), list each with its new
expectation and commit, and check each text anchor occurs exactly once.

### 2026-12-04: Tester procedure not isolated from the owner's stack and not runnable as written (#293, judge_design round 1, operations)
The #293 tester procedure snapshots the owner's compose containers with `{{.Status}}` at T0 and demands an empty diff
at T10, but `Status` is uptime text ("Up 4 days (healthy)" on the owner's running stack), so S2 fires with nothing
touched. T7 runs a second compose stack with no literal for the project directory (main's compose file run from the
branch root builds the branch code), no `WEB_PORT` (the default 3080 is held by the owner's running `academy-web-1`),
no check that the project override beat the file's `name: academy`, two alternative stop methods, a "work file" no
step writes, and no leftover check; its `r293m` and T8's `r293a` names break the procedure's own `r293-*` rule. The
28.0.4 facts the PR hinges on (isolated accepted, no IPAM gateway, the C3 host listener reachable on the runner) are
left to T9 after the implementation, with a decision path only for "refuses isolated".
Rule: Every compose call of a tester step names its project, project directory, env file and host ports literally,
every before/after snapshot uses fields that do not change with time, and every engine-version assumption the PR
depends on is measured before coding or given its own stop rule and decision.

### 2026-12-04: T8 kept "the architect's M3 setup" by reference after the Docker rule was narrowed to `r293a` (#293, judge_design round 2, operations)
Round 2 rewrote the Docker rule to "names starting `r293a` ... nothing else is created or removed by hand" and gave
T7 literals, a preflight and a final listing. T8 still says "the architect's M3 setup (section 14)", whose workspace
container is `r293-wsimg` (outside the rule) and whose proxy bind-mounts the researcher's scratchpad build; T8 has no
container name, no preflight and no final listing, only "cleanup by label `r293=1`".
Rule: When a procedure's naming or cleanup rule changes, re-check every step against it, and give each step that
creates Docker objects its own literal names, preflight, cleanup and final listing instead of pointing at a
measurement script.

### 2026-12-04: Round 2 added tests and probe-row changes without re-deriving the mutant table and the new ADR note (#293, judge_design round 2, architecture)
Round 2 added U-identity (`identity.test.ts:63` now expects `wks-local-internal`) but left M7 (`identity.ts`
`-internal` -> `-net`) with the red set "U-spec NetworkMode, U-compose-net 1, I-migrate": U-identity goes red under
M7 too. The same round removed probe rows D3, S2 and W2c and then wrote the new ADR-0012 note "the decision and probe
rows S1-S4 are unchanged", which is false for S2. The I-network rewrite changed the expectation from a timeout to
ENETUNREACH but not the comment at `runtime-stop.int.test.ts:445-446` ("so a timeout from the learner means
isolation"), which then lies.
Rule: After adding or changing any test, walk every mutant row against it; after removing or renaming a probe row,
grep every new text of the design (ADR notes included) for that row id; when an expectation changes, list the
comments beside it that state the old one.

### 2026-12-04: The ADR's Linux text dropped the probe preconditions that design section 5 stated (#293, judge_code round 1, operations)
Design 5 item 7 said project `academy` needs `CI=true`, row C3 binds `0.0.0.0:39128` on the host, and the red
direction (no `isolated` on a Linux bridge) is not proven by CI. The ADR-0002 Linux text dictated in 10.1 kept only
"the probes run unchanged on any host with the stack up and are the acceptance test of a deploy". `plans/` is local
and git-ignored, so #313 reads only the ADR, where a deploy of the default project `academy` is refused and an
internet-facing host opens 39128 unannounced.
Rule: Every fact a later task "can rely on" goes into the committed text it will read; diff the design's contract
section against the dictated ADR text line by line before handing it on.

### 2026-12-04: Row C3 proved a host listener but not that it was the probe's own (#293, judge_code round 1, operations)
C3 uses a fixed host port (39128) while the recipe supports parallel runs (`t31`, `t32`). A second listener on the
port exits with EADDRINUSE (measured: rc 1, `docker run -d` still succeeds), C3 is then answered by the other run's
listener, and once that run removes it, this run's G1/G2 answer exactly what they answer on an isolated bridge
(ECONNREFUSED from the proxy at the first host address, ENETUNREACH): a vacuous pass nobody can see.
Rule: A positive control on a shared resource (host port, name) checks that the control is its own and still alive
when the rows that depend on it finish.

### 2026-12-04: A deadlock mutant's integration red named at a later assertion than the one the hang breaks (#273, judge_design round 1, operations)
The MG-M6 row (in-hold stop through `this.stop`) names I-trust-restart (2), a poll for the stop line. Under the
mutant the refused run's lock task waits on a `mutex.run` queued behind itself and behind the second run's task, so
no stop hook ever fires and the second run ends only at the 60 s start bound as `not-started exec-create`: assertion
(1) "both end lines arrive" fails first, and tester step 6 ("red at the named assertion") fails on a correct build.
Rule: For a mutant that hangs a lock, walk every actor queued on that key in FIFO order and name the first assertion
that observes any of them, not the one about the mutated call.

### 2026-12-04: ADR absolute "no stop after shutdown" while the design's own failure table lets a queued stop run (#273, judge_design round 1, operations)
R6 and the dictated ADR-0010 text ("(d) Once a shutdown has begun, neither stop runs", item 14, Consequences) and the
ADR-0002 amendment say no stop runs after shutdown, but the runner reads `#closed` only before calling `stopIfStill`,
which then waits on the lock and stops after `stopAll` if it was queued; the design's failure row says exactly that.
An operator who sees a stop line after SIGTERM is told by the ADR it cannot happen.
Rule: Before dictating an absolute into an ADR, check it against every row of the design's own failure table and
every await between the guard and the effect; qualify the text or move the guard after the last wait.

### 2026-12-04: Mutation table left out the guards the security property rests on (#273, judge_design round 1, security)
Design 6.3 has 33 mutant rows, but none for the runner's `admit` mapping of `judgeStart` (admitting `unrecorded` or
`untrusted`) and none for R5 (b), the fresh inspect's Id and StartedAt compare in `stopIfStill`, which is ADR obligation
(ii) itself. Tests that should catch both exist (U-rt6, T3, U-mgr-still row 3), but no step watches them go red, so a
vacuous test there would ship unnoticed.
Rule: In a security design, list the decisions that grant access or allow a destructive act first, and give each one an
"always says go" mutant with a walked red set before adding mutants for logging, ordering or counts.

### 2026-12-04: Mutant red sets walked only through the rows written for the construct (#273, judge_design round 1, architecture)
Design 6.3 demands exact red sets, but DR-M6 missed R1/R3 (their new `start` equality uses `FIXTURE_TIME` without a
fraction, which `toISOString` turns into `.000Z`), MG-M1 missed U-mgr-still rows 2-6 (the only way a manager test gets
a record is `ensure`), RT-M9 missed T2 (1) and U-trust-external (1) (the real manager's hooks end the open refusing run
`service-stop`), and RT-M7's "drop `isExecStartSent`" marks more, so its listed red set stays green. The same design
also wrote "the others end `service-stop`" over slot holders that may already have ended `aborted`.
Rule: For each mutant, walk every test that reaches the construct through a shared path (the only writer, real hooks,
a fixture value), not only the rows written for it; for every sentence over "the runs" or "the others", walk a run
that already ended.

### 2026-12-04: Fixed a mutant's direction and dropped the only watcher of the opposite one (#273, judge_design round 2, security)
Round 2 turned RT-M7 into "verdict drops `isExecStartSent`" (marks more), which is right for that construct, but the
round-1 row was the only one whose red set named U-rt5 a, b marks. No row now has the verdict leave a P5 start (exec
start sent, no cleanup) unmarked, which is the case where a stray exec may read the next check's `checks/`. The
round-1 fix also added only the constructs the security finding listed: `judgeStart` reading a workspace with no record
as trusted (the P9 restart case) and the in-hold stop removed still have no row.
Rule: When a mutant row is corrected, keep a row for each direction of the decision (more and fewer marks, admit and
refuse); and apply an always-go finding to every input of every decision in the rule, not only to the constructs the
finding named.

### 2026-12-04: Applied two round-1 notes with wrong facts: the "only" list and the tester timeout (#273, judge_design round 2, operations)
Round 2 extended Lock protocol (c)'s "each holder waits only for" list with "the checks tar of a check start", but the
checks tar is read before the lock task (runner.ts:311) and only written with a synchronous `socket.end`
(check-process.ts:197); what a check start awaits in the hold is `buildScratchTar` (docker/runtime.ts:364), which the
architecture note named. Tester step 3 offered "a 10-minute tool timeout" next to a CI-time line in the same design
that says both new tests at their timeouts add 310 s: 367 + 310 = 677 s, so the foreground option kills vitest before
its teardown exactly when a new test hangs.
Rule: A text taken from a judge note is checked against the code line the note cites; a timeout given to the tester
is the base duration plus every new test's full timeout, not the happy-path estimate.

### 2026-12-04: An unmeasured microtask order stated as "green", and a fallback the tester procedure ignores (#273, judge_design round 2, architecture)
The RT-M10 row says that with the stop chained onto the `mutex.run` promise "both are green", but only T3 was measured
(NM8). Walked with the `KeyedMutex` chain, FakeRuntime's synchronous method bodies and a `stopUntrustedInHold` through
`#stopping` (`return await stopCall()`), A's `stopIfStill` logs `skipped` one job before B's `stopped`, so T2 (3) is
red, outside the accepted set; with an inline `runtime.stop` it is green. The same round also gave "already ended" the
gloss "(its caller closed ...: no end line)", which omits the start bound that ends a run during the inspects with an
end line, and stated a size fallback (drop I-trust-cleanup) whose trigger counts nothing measurable while tester steps 3
and 6 and the RT-M15 row still expect that test.
Rule: A mutant outcome that depends on await depth is measured or every possible outcome is accepted; every parenthesis
that glosses a condition lists all its causes; a fallback names its count command and every procedure line it changes.

### 2026-12-04: Size fallback amends away a written test and points the follow-up issue at an ignored file (#273, judge_design round 3, operations)
Design 10.1 has the coder delete I-trust-cleanup, a test already written and green under C4, and `git commit --amend`
C4 on a branch with no upstream, so the only copy of the test is the local reflog of a worktree. The follow-up issue
that blocks #165 says the test is "I-trust-cleanup of the #273 design (section 6.2)", but `/plans/` is git-ignored
(.gitignore:5) and the worktree goes when the session is archived. The issue keeps two of the four assertions and none
of the relabel wrapper, its reason (no measured way to make a real cleanup non-clean) or the 170 s timeout derivation,
so whoever picks up the blocker of #165 has to redo the design and the test.
Rule: Work a fallback cuts from a PR is moved, not dropped: the follow-up issue carries the spec it needs in its own
body (or the removed code is pushed to a named branch first), and never cites a file under `plans/`.

### 2026-12-04: Tester wait step named a tool the tester does not have, and a gate read a number measured later (#309, judge_design round 1, operations)
Design 6 step 2 waits out another session's isolated-stack run "with a Monitor until-loop". The tester role has
Read, Write, Edit, Glob, Grep and Bash only, and the Bash tool blocks a foreground `sleep`, so the in-flight branch
cannot be executed as written. Step 1's pass also needs "the base count + 2", but the base count is recorded only in
step 8, after steps 2-7.
Rule: Every wait in a tester procedure is a command the tester's own tools run (a bounded background Bash loop with
its exit codes named), and every number a gate compares against is measured in an earlier step.

### 2026-12-04: Renumbered the tester procedure but left a cross-reference on the old number (#309, judge_design round 2, architecture)
Revision 2 deleted old step 8 and renumbered section 6, but 3.5 still says the pixel check is "the branch run's design
shots ... (section 6 step 7)". Step 7 is now the per-commit gates, which take no shots; the shots come from step 4 and
are read in step 8. The header also still says the worktree is "at 14a8d2a" two lines above "the branch is at 831dae5".
Rule: After renumbering or deleting a step, grep the whole design for `step N`, `steps N-M` and `section N` and check
each hit against the new numbering in the same revision.

### 2026-12-04: The r3 sweep checked step pointers but not every section and file:line pointer (#309, judge_design round 3, architecture)
Revision 3's "r3 sweep" says every `section N` and `3.x`/`2.x` reference was checked, but section 1 still says the
existing DOM asserts pass "with the wrapper of section 3". The `DashboardMain` wrapper is section 2.2; section 3 (3.1
layout test, 3.2 composition through `DashboardLayout`, 3.3 e2e) has none. Code line pointers copied from the
research were not re-read either: `dashboard.spec.ts:109` (the quoted comment is at :112), `:204` skip link and
`:133` F6 (the tests start at :205 and :134); the file is unchanged since 7288ed4, so this is no base drift.
Rule: A cross-reference sweep opens the target of every pointer (section, step, and file:line) and confirms the cited
thing is there; a sweep note lists only what was actually opened.

### 2026-12-04: A refusal that now stays open outlives the setup deadline timer, which re-enters `refuse()` (#320, judge_design round 1, security)
Design D2 says re-entry into `refuse()` "cannot happen: after the setup deadline's 504 every later path returns through
`isAbandoned()`". That covers only the order deadline-then-refusal. The 502 lookup, 403 address and 502 connect paths
(server.ts:209, :217, :238) do not clear `setupDeadlineTimer`; today `flushOrCut` closes the client within milliseconds,
so `finish()` (server.ts:161) clears it. With the half-close, a client that does not FIN within `setupDeadlineMs` of
its CONNECT keeps the socket open past the timer, which then logs a second `deny` line (`reason: "deadline"`) for a
connection already denied and calls `refuse(504)` and the helper again. That breaks ADR-0002 item 15's "one log line per
decision", and no planned case can see it (none refuses with a short `setupDeadlineMs` and a paused client).
Rule: When a change makes a socket live longer, list every timer and listener armed on that connection that used to
be cleared by its prompt close, and walk each one firing during the new window.

### 2026-12-04: Lifecycle table walked the half-close against the client's events, not the handler's own timers (#320, judge_design round 1, architecture)
The architecture judge found the same `setupDeadlineTimer` re-entry independently. The design's failure-mode table
(F1-F9) and D2 walk every event the client socket can raise during the new half-close window (FIN, reset, no FIN, idle,
drain deadline), but not the timers `handleConnect` itself armed before the refusal; the one that only `finish()` cleared
(server.ts:161, reached once the client closed) now outlives the refusal by up to `drainDeadlineMs`. The fix needs one
`clearTimeout(setupDeadlineTimer)` where setup returns (its `finally`), a case that refuses with a short
`setupDeadlineMs` to a paused client that does not FIN and asserts exactly one `egress` line, and a mutant that removes
the clear.
Rule: A failure-mode table for a longer-lived socket has one row per timer and listener the handler armed (grep
`setTimeout`/`.on(`/`.once(` in the handler), each walked firing inside the new window.

### 2026-12-04: D4 promised the ADR would state the log semantics, and the dictated ADR text left out the lossy cases (#320, judge_design round 1, operations)
D4 lists what the egress-closed line means after the half-close (a drain-deadline cut and a client reset during the
half-close also log `"end":"upstream"`; `bytesDown` is what the proxy read from the server) and says "the ADR entry
states them". The dictated ADR sentence in section 8 says only "`end` `upstream`, a duration that includes the wait for
the client's FIN, and byte counts that leave out what the proxy dropped", so an operator reading the ADR takes a full
`bytesDown` with `end: upstream` as a delivered tail, which is exactly the case the line cannot show. The same design
left the follow-up `#<n>` placeholder with no filing order and no check that it was replaced, and named "CI's unit job"
where the workflow has job `checks`.
Rule: When a decision says "the ADR states X", diff the dictated ADR text against X clause by clause, and give every
placeholder in dictated text an owner, a phase and a grep that fails while it is still there.

### 2026-12-04: Dictated "the cut there is still a reset" while the design's own S5 says a drained destroy is a FIN (#320, judge_design round 2, architecture)
The helper comment in section 7 says "The drain deadline bounds the wait; the cut there is still a reset", and the ADR
bound says whatever the client had "not yet read ... is lost". Both came from research line 139 ("A deadline cut is still
an RST"), which nobody ran. `destroy()` closes the fd without SO_LINGER, so with an empty receive queue the close is
ordinary: a quiet client (F3) or a paused client that sends nothing gets the queued bytes and a FIN, and loses nothing.
Only a client that still sends, or sends later, gets the reset. Round 2's own sweep row S5 says this: a drained socket
"closes with a FIN, not a reset". The design contradicts itself, and the false comment would ship.
Rule: Before dictating a comment or ADR clause about what a cut does on the wire, walk it through every client state in
the failure-mode table (sending, quiet, paused). Condition the clause on the state it holds for, and check it against the
design's own sweep rows.

### 2026-12-04: Tester step 6 polled for a zero connection count before the proxy had counted the connection, and its compile command exits 2 in a fresh worktree (#320, judge_design round 3, operations)
Step 6 measures "the ms from the CONNECT write until `proxy.getConnections` reports 0 (polled every 20 ms)". Written
literally, the first poll runs before the server has accepted the socket and reads 0: run against the round 2 fix, all
three clients reported 0 ms and client c wrote into a live half-close and saw no error, so the step returns NOT AS
EXPECTED for a correct fix and sends the design back for nothing. Waiting until the count is at least 1 first gave
a, b clean EOF at 1011-1014 ms and c EPIPE at 1008-1010 ms, as expected. Separately, `tsc -p tsconfig.build.json
--outDir "$S/dist"` exits 2 in a worktree where `packages/lesson-schema/dist` is not built (TS2307 on
`@academy/lesson-schema/*`), which the step does not predict; step 4's `pnpm --filter @academy/workspace typecheck`
fails the same way, because `pnpm --filter` does not run turbo's `^build`.
Rule: A measured interval in a procedure names both of its edges as observable events (start after the count is
non-zero, not after the write), and every command in a procedure states its expected exit code and any build it
depends on, checked in a fresh worktree.

### 2026-12-04: Step 1's red-run base resolves through the stale local `main` (#320, judge_design round 4, operations)
Section 6 step 1 and step 4's language grep take `git merge-base main HEAD`. In the worktree, the local `main` is the
main checkout's branch at c1dc240, behind origin/main, so the merge base is c1dc240, where
`services/workspace/src/egress/server.ts` does not exist: `git show` exits 128 after the shell's `>` has already
truncated server.ts to 0 bytes, and the red run then fails for a reason the step does not predict. The C1-C17 sweep
stated exit codes for these commands without resolving the ref once. The language grep exits 1 only by luck: its diff
covers 1331 lines of #306, #310 and #316. Also, the "wrong build" hint (a or b near 21 ms) is not what the round 4
script gives on the pre-#320 code: 4 of 8 a/b lines there read `counted=false zeroMs=null`, which the step routes to
the architect instead of "rebuild".
Rule: A procedure names its base as a ref the procedure itself refreshes (`git fetch origin main`, then
`origin/main`) or as a literal sha, resolves it once before giving an exit code, and never redirects a command that
can fail into a tracked file.

### 2026-12-04: `"$B:services/..."` is a zsh `:s` modifier, P4 and step 1 exit 128 (#320, judge_design round 5, operations)
Round 5 put the base in a variable and wrote `git cat-file -e "$B:services/workspace/src/egress/server.ts"` and
`git show "$B:services/..." > "$S/server.base.ts"`. The tool shell here is zsh 5.9, where `$B:s/ervices/workspace/`
inside double quotes is the history substitution modifier: the argument becomes `<sha>/src/egress/server.ts` and both
commands exit 128 (measured; bash gives 0). P4 then stops on a correct branch and step 1 cannot run. The temp file did
its job (server.ts stayed intact), but the procedure as written cannot pass. Round 4's `"$(...)":path` had no such
problem because the colon followed `)"`.
Rule: A shell variable directly followed by `:` is written `${VAR}:`, and every procedure literal is run once in the
shell the tester uses (zsh here), not only reasoned about as POSIX sh.

### 2026-12-04: The T7 sweep gate read volume and network labels with `{{.Labels}}`, a check that cannot fail (#322, judge_design round 1, security)
plans/322-design.md section 7 T7 gates the services/workspace integration suite (its globalSetup sweeps other,
dead runs' objects, harness.ts `sweepLeftovers`, including volumes and networks labelled only
`academy.workspace.managed=true` plus a `t<8 hex>-<letter>` instance). For containers it reads
`{{.Label "academy.workspace.instance"}}`, but for volumes and networks it says `{{.Labels}}` "read by the same
pattern". `{{.Labels}}` prints the whole comma-joined set (measured: `academy.workspace.course=...,academy.workspace.id=...`),
so `grep -E '^t[0-9a-f]{8}-[a-z]$'` never matches and the gate passes while another session's sweepable volumes or
networks exist. `docker volume ls` and `docker network ls` both accept `{{.Label "academy.workspace.instance"}}`
(measured).
Rule: A Docker preflight that guards another session's objects uses the same per-label template for every object
kind, and names the line it prints for a planted object, so the gate is shown able to fail.

### 2026-12-04: T6 static grep resolved drizzle-kit through a subpath its exports map refuses (#322, judge_design round 1, architecture)
plans/322-design.md T6.2 sets `D=$(cd packages/db && node -p "require('path').dirname(require.resolve('drizzle-kit/package.json'))")`.
drizzle-kit 0.31.11's `exports` defines only `.` and `./api`, so node throws ERR_PACKAGE_PATH_NOT_EXPORTED
(measured in the main checkout), `D` is empty and the grep that is supposed to prove "no file but package.json
names @esbuild-kit" never looks at the package.
Rule: A path-producing command in a test plan is run once by the architect before it goes into the plan; for a
package directory use `realpath <importer>/node_modules/<pkg>`, never `require.resolve('<pkg>/package.json')`.

### 2026-12-04: "Each commit builds and tests alone" claimed but the per-commit steps do not run build, lint or test (#322, judge_design round 1, architecture)
plans/322-design.md section 5 says every commit passes frozen install, lint, typecheck, test and build, but 3.1 runs
only web typecheck+test (no build of the next bump itself), 3.3 no build, 3.4 neither typecheck nor test. The
claim is unverified exactly where the risk is (commit 1 changes next).
Rule: A per-commit guarantee is backed by one identical gate run before every commit
(`pnpm lint && pnpm exec turbo run typecheck test build`), or the claim is narrowed to what the steps verify.

### 2026-12-04: T8 called the t322 stack "unique to this run" but the probe's port 39128 is shared by every run (#322, judge_design round 1, operations)
plans/322-design.md T8 step 3 checks only 53322 and 55322 with macOS `lsof`. probe-isolation.sh:47 binds port 39128
with `--network host` helpers (C3 listener) and isolated-stack.sh:578 starts a `0.0.0.0:39128` listener for the
listener-taken red run; that port lives in the Docker VM, invisible to `lsof`, and is the same for t31, t32 and t322.
A concurrent stack of another session makes our C3/G1 rows fail, or our foreign listener answers its C3 row.
Rule: A "unique to this run" claim is checked against every fixed port and name the script and its callees use, and
the preflight names a gate for each shared one (here: no other live `academy-t*` compose project).

### 2026-12-04: T7 allowed pulls omitted the image the workspace integration suite pulls (#322, judge_design round 1, operations)
T7 allows only `postgres:17.6-alpine` and `testcontainers/ryuk:0.14.0`, but services/workspace's globalSetup
(global-setup.ts `ensureTestImage`, docker-cli.ts:16) pulls `node:22.23.4-alpine` when absent, and T7 runs before T8,
whose rule is the one that allows it.
Rule: An allowed-pull list is built from every `pull` in the code each step runs, not from the step's own commands.

### 2026-12-04: Tester plan ran the whole workspace suite after building only its dependencies (#318, judge_design round 1, operations)
Design 6 step 1 builds `turbo run build --filter=@academy/workspace^...` (dry run: only `@academy/lesson-schema#build`),
and step 6 then runs the full `@academy/workspace test:integration`, whose `main.int.test.ts:37` and
`shell-sweep.int.test.ts:48` spawn `services/workspace/dist/main.js`. The worktree has no `dist/`, so step 6 cannot
reach rc 0. turbo.json gives `@academy/workspace#test:integration` `dependsOn: ["^build", "build"]`, which the
research quoted. The same plan also sends suite runs of 100-280 s (CI timings) through the Bash tool's 120 s default
timeout, and its mutant check greps strings that vitest's code frame (2 lines of context) prints anyway.
Rule: For every test command in a tester plan, list what it loads from disk (built entry points, `dist/`) and dry-run
the build step to show it produces them; give each long run an explicit timeout or background mode from its measured
duration; check a red's location by file:line, not by greps of words the code frame also shows.

### 2026-12-04: Mutant revert written only for the expected path (#318, judge_design round 2, security)
Revision 2 section 6 step 5 deletes `stopIfStill` (the slot-trust stop) from src/checks/runner.ts, runs the test, and
only then lists the revert as the next bullet. The rerun rule says a second kill is "reported as an environment block",
and nothing says the revert runs when the mutant run is killed, stays green or fails another check, so the tester can
stop with a security control deleted in the tree, and step 6 would build `dist/` from it.
Rule: A procedure that mutates product source states that the revert and its clean-tree check run right after the
last mutant run whatever its outcome (rc, kill, unexpected green), before any stop or report.

### 2026-12-04: Expected test count taken from a grep of `it(` that misses `it.each` (#318, judge_design round 2, architecture)
Revision 2 section 6 step 4 says the checks-route file is green when vitest's `Tests  N passed (N)` equals
`grep -cE '^\s*it\('` on the file, "8 at 505f6e6, so 9". The file also has `it.each([...])` at :456 with two cases,
which vitest runs as two tests and the grep does not count: main CI at 505f6e6 (run 47344411442) prints
`checks-route.int.test.ts (10 tests)`, so the correct green run prints `Tests  11 passed (11)` and fails the rule.
Rule: An expected test count in a tester plan comes from vitest itself (CI's per-file `(N tests)` line or a baseline
run at the base commit plus the tests added), never from grepping `it(`, which misses `it.each`, `test(` and
`describe.each` expansions.

### 2026-12-04: Revision 2 pass rules were written for output the commands do not produce (#318, judge_design round 2, operations)
Step 6 now runs the suite through `turbo run test:integration`, but its green rule greps plain `Test Files  N passed (N)`.
turbo forces colour into the task's output even when redirected to a file (measured: `turbo run test
--filter=@academy/workspace > file` has 130 ANSI sequences, the same grep exits 1 on a green run, `--no-color` does not
change it; the direct `pnpm --filter exec vitest` runs of steps 3-5 have none). Step 4 equates vitest's test count with
`grep -c '^\s*it\('` (8, so 9), but the file has an `it.each` with two cases at :456: CI run 47344411442 reports
"checks-route.int.test.ts (10 tests)", so a green step 4 shows 11 and fails its own rule.
Rule: Every pass rule in a tester plan is run once against real output of the exact command it judges (same wrapper,
same redirection), and every expected count comes from a measured run, not from a grep of the source.

### 2026-12-05: Mutant red set stated as "every test at (1)" without walking each test's (1) (#348, judge_design round 1, architecture)
Design section 6 M24 says every I-fin test goes red at (1) because its results are `lost` and the finish answers
`rows-missing`. I-fin-5 (1) is "no `end` event", which a `rows-missing` finish also satisfies, so I-fin-5 first goes
red at (2). The design also never says whether the finish tests assert the outcome of the `commitCheckResult` calls
they use for setup; if they do, every I-fin red under M24 lands in that setup line, not at any numbered assertion.
The row claims to be the "exact set", so the tester would report a correct build as deviating from the design.
Rule: A red set that names assertion numbers is walked test by test against the mutant's actual outcome, and the
design states whether setup calls assert their result whenever a mutant can change a setup call's outcome.

### 2026-12-05: Failure-mode rows named the log class and recovery path without checking the classifier or the deadline's locks (#348, judge_design round 1, operations)
F6 and F10 said a DB outage gives two records with `connection-failure`. Measured: a stopped compose `db` gives
`ENOTFOUND` and a backend ended mid-transaction gives `57P01`, and `log.ts:68-86` classifies both as `other`. F23 left
out three things. A waiting writer logs nothing. The only bound is server TCP keepalive (every server timeout is 0, the
pool has none). And #342's deadline runs `applyLessonOutcome`, which waits on the same progress-row lock, so the
deadline is not a recovery path for F23.
Rule: A failure-mode row that names what the operator sees (record, class) or what recovers the state is checked
against the classifier's code map and the recovering transaction's locks, and each outage form is marked measured or
read.

### 2026-12-05: A recovery the design called "#342's (not designed)" was left out of the #342 handoff (#348, judge_design round 2, operations)
Round 2 made F6 and F10 say the deadline recovers an outage only if the DB answers when the timer fires, and that
retrying a failed deadline is "#342's (not designed)". The "Handoff: #342" appendix, the only text that reaches #342,
carried the F23 lock posture and F22 but not this. Neither the #342 nor the #343 body covers a failed deadline. After
an outage that outlasts the fire, the attempt stays `running` and the lesson answers `check-running` until a web
restart.
Rule: Every Recovery cell that says "X's, not designed" has a matching line in the handoff text posted to X, with the
consequence for the user stated, before the design goes to review.

### 2026-12-05: Handoff asserted a retry-safe transaction that nobody has designed (#348, judge_design round 3, operations)
Round 3 told #343 that "#342's transaction can be called again as it is" and section 7 said it "needs no change to be
called again". That holds for a try that rolled back, not for one whose COMMIT applied and whose answer was lost,
which is the outage the retry exists for. The next try meets an attempt that is no longer running, and neither the
#342 body nor the #342 handoff says what the deadline transaction does then.
Rule: A handoff that asks for a retry states what the retried operation does after a lost commit answer, or asks its
owner to decide it; never assert idempotence of code that is not designed yet.

### 2026-12-05: Class sweep listed a claim as removed while the posted #343 text still made it (#348, judge_design round 4, operations)
Round 4 removed r3 F11's "a deadline on a deleted attempt cannot succeed" and listed it in 13.2 as removed, but the
#343 comment item 2 (:840-842) still says a missing progress row and a deleted attempt "fail the deadline every time",
a fact about #342's undesigned transaction, and in the next sentence asks #342 to return the deleted attempt as an
outcome of its own, which would make that fact false. #343 would size its retry end on a contradiction.
Rule: After removing a claim from the design body, grep every appendix text for the same claim in other words before
listing it as removed; a posted sentence and the ask beside it must not contradict each other.

### 2026-12-05: A hedge was removed and the planned fact left standing as a fact (#348, judge_design round 5, architecture)
Round 5's handoff rule bans stating behaviour of an undesigned issue as fact. Section 11 (`shippedKinds` alternative) had
r4 "#343 and #164 are planned to consume" `CheckRun`; r5 dropped "are planned" and wrote "every later caller receives,
#343 and #164 included", which now asserts as fact who consumes the handle (only `plans/165-design.md` 6.1 says so; it
also names #342, which the sentence leaves out). 13.2 marks the sentence G (main) with `start.ts:19`, `:183`, which back
only "`CheckRun` is the exported handle".
Rule: When the rule is "no plan stated as fact", rewriting a sentence means removing the claim about the other issue,
not its hedge; and a G row's backing must cover every clause of the sentence, not only its first one.

### 2026-12-04: Extraction dropped the child-env guard and carried a gate command without its widening note (#332, judge_design round 1, security)
`plans/332-design.md` keeps the cleared child env (`run.py`: `PATH`, `HOME`, `DOCKER_CONFIG`) as the protection
against an operator's `DOCKER_HOST`/`DOCKER_CONTEXT` steering the tool to another daemon, but the source's "child env
guard" in the harness was dropped and no row or mutant checks it: a `run.py` that passes `environ` through, or reads
`os.environ` (so a test runs the real `docker` instead of the shim), stays green, and every `assert_no_docker` row
passes vacuously on an empty shim log. Separately, the R14 box moved K15's commands into #332's PR body but kept the
narrow `$2 == "host"` filter that the round-4 notes asked to widen (`container:<id>` shares the host netns), and the
ADR's "#332 implements item 6" claims the compose `--env-file` and seed-prompt parts that ship in #313.
Rule: When extracting a design, every guard the source names (file table, harness, gate commands) is either carried
with a row that turns red without it or listed as dropped, and a judge note filed "for the later PR" is applied to
any text of it that moved into this PR.

### 2026-12-04: Per-mention "(#313)" list missed K4, and the swap failure line and two mutants rest on unstated facts (#332, judge_design round 1, architecture)
Section 0 note 1 lists the later-PR mentions of ADR-0014 one by one but misses residual 6 ("the operator's K4
number", K4 is runbook part 2) and residual 2 ("Measured at acceptance", item 9's probes), and the Decision's first
line says #332 implements items 6 and 8 while both name `--env-file`, the seed prompt, the pre-deploy dump and the
deploy that restarts web. The ADR-0007 amendment ends "`apps/web` stays the only writer of rows" although
`pg_restore` writes every row of the database that becomes `<db>`. The restore failure line claims "unchanged" at the
swap step from the exit code alone: exit 1 is a measured SQL error (rolled back), but exit 2 (connection lost, maybe
after COMMIT), a `docker exec` failure or an interrupt does not prove it. M-o6 is red on this branch only because the
case file is missing, so the 8.2 mutant step passes it without the mutant mattering; M-f1's "swap the path after
phase A" has no harness mechanism (shim answers have no side effects), so a coder swaps before `cli.main` and the
row goes vacuous.
Rule: Grep the ADR text for every K, runbook, acceptance and command name and diff it against the files this PR
ships; a printed state claim after an ambiguous child exit is decided by a read, not inferred; every mutant's red
run starts from a baseline where that row is green, and every "the test does X mid-command" names the harness hook
that does it.

### 2026-12-04: S8's documented retry skips its own cleanup and its config step is not rerunnable (#332, judge_design round 1, operations)
Section 8.4 step 3 says "a taken `WEB_PORT` fails here: rerun from 8.1". By then `up` has created and started the
db container of `academy-t332-<R>`, its volume, networks and the built `academy-web:t332-<R>` image. A rerun of 8.1
draws a new `R`, so step 8 of the new run cleans only the new project and the old one leaks. Step 2's `mkdir -m 700`
(no `-p`) also fails on the dirs the first run made, and the old `$CFG` still names the old project and instance, so
the retry cannot run literally. Step 8 is "always" but the stated recovery path goes around it.
Rule: Every retry or "rerun from" instruction in a tester procedure first runs the cleanup step of the run it
abandons and clears the run's scratch dirs; walk each failure exit of each step and check it reaches cleanup.

### 2026-12-04: R14 box filter misses Docker-socket access through a parent-dir mount, and 0.1 says the box names its limits (#332, judge_design round 2, security)
The widened K15 command matches the socket only as `$5 ~ /docker\.sock/` on the mount sources. A container that
bind-mounts `/var/run`, `/run` or `/` reaches `/var/run/docker.sock` (a read-only bind still allows `connect`),
which is root on the host, yet is not listed; cAdvisor's documented run mounts `/var/run` and `/`, and the #313 r4
notes named cAdvisor for this very check. The box's "does not list" sentence omits this class while 0.1 claims "the
box says what it does not cover". D34 also says an operator's `DOCKER_CONTEXT` cannot steer the tool, but the
`currentContext` of the CLI config under the passed `HOME`/`DOCKER_CONFIG` still does, and U-env's environ carries
no `DOCKER_CONTEXT`, so an allowlist that keeps it passes.
Rule: A host check that gates a residual is walked against the known containers of that host (their documented
mounts and modes), every path that reaches the guarded resource (parent dirs, host root) is matched or named as a
limit, and every "cannot" in a decision row has a test input that would show it false.

### 2026-12-04: Swap outcome read while the swap may still run inside the container (#332, judge_design round 2, architecture)
D32 says "a `docker exec` failure or an interrupt prove neither; the read does" and reads R-exists of `<db>__restore`
right after any swap failure. Killing the `docker exec` client does not stop the psql it started in the container,
and `alter database ... rename` waits up to 5 s for other sessions on the database (CountOtherDBBackends) before it
fails or commits. Measured (postgres 17.6, Docker 29.9.2): a session held 3 s on `academy__restore`, swap client
SIGKILLed at 1 s (exit 137), R-exists right after `1` (the tool prints "unchanged"), 4 s later `0`, databases
`academy,academy__old` (the swap committed). The same round leaves `progress.database = "unchanged"` as the default
until the read succeeds, so a read that raises anything but `DatabaseReadError` (a second Ctrl-C) prints "unchanged"
from no read at all.
Rule: A read that decides the outcome of a step may be taken only after the step has provably ended on the server
side (a client exit proves it only when the client is the process that ran it); a state field that a failure line
prints starts at "unknown" from the moment the step starts and only a successful read narrows it.

### 2026-12-04: Key list typed TERMINAL_SHELL as an integer; operator lines and the owner snapshot left half-read (#332, judge_design round 2, operations)
4.1 put `TERMINAL_SHELL` among the keys checked as `^[0-9]{1,6}$`, while the workspace service reads it as a shell
path (`services/workspace/src/config.ts:45`, default `/bin/bash`, `.env.example:91`): the tool would refuse the key's
only valid values, and U-cfg's "every allowed key with test values" row stays green on a number. The swap `unknown`
line prints a `pg_database` query without saying how to read it, although `<db>` is listed in both outcomes. The S8
owner snapshot covers `wks-local-*` containers but not the owner's `wks-local-*` volumes and network, so
`owner-untouched` claims more than it compared. Step 4 expects `-rw-------`; macOS prints `-rw-------@` there
(provenance xattr, measured).
Rule: Type each allowlisted key against the consumer that reads it (file:line), not by its group; every command a
line prints for the operator carries the rule that maps its output to a state; an "untouched" check lists every
object kind the prefix names (containers, volumes, networks, images); a pass rule is copied from a real run on the
tester's OS.

### 2026-12-04: The design said normpath(p) == p means "no .., // or trailing /"; it accepts a leading // (#332, judge_code round 2, architecture)
Design 332 (config keys, `ACADEMY_ROOT`/`ACADEMY_BACKUP_DIR`) states "absolute and `os.path.normpath(p) == p`, so no
`..`, `//` or trailing `/`". POSIX normpath keeps exactly two leading slashes, so `//var/backups/academy` passes
(measured: check-config prints config OK), and it refuses `/opt/./academy` for a `.` the list does not name. The
coder copied the sentence into `_PATH_RULE`'s message (`config.py:126`), which therefore misinforms both ways, and
#345's `os.path.dirname(path) != backup_dir` string check then refuses a dump path typed with one leading slash.
Rule: A "so" that derives a list of refused forms from a library call is checked against the call's documented
edge cases (here POSIX's leading `//`) before it is written; the design states the exact accepted form.

### 2026-12-04: Published "subscribe before read" for #164 without ownership, and "never logged" without a test on the leak path (#165, judge_design round 1, security)
Design 6.2 tells #164 to subscribe to a run's events before `readAttempt`, but `subscribe` checks no owner and the id
comes from the browser, so the dictated order lets another user's committed stdout reach a response before R34-16's
filter runs. Section 4 says stdout, ids and `error.message` are never logged, but only I-start-3 asserts any absence;
on the result path, where Drizzle's error message carries the stdout and ids as parameters, nothing goes red, and
I-res-4's deferred trigger fails the COMMIT, whose error carries no insert parameters at all.
Rule: When a design fixes the order of a cross-issue call that takes a browser-supplied id, state when ownership is
proven and that nothing leaves before it; every "never logged" item gets an absence assertion on the path where the
value is actually inside the error, with a mutant that logs it.

### 2026-12-04: Lock poll filtered by `pg_locks.database`, which is NULL for the transactionid wait it must see (#165, judge_design round 1, architecture)
Design 5.1 specifies the new poll as "any not-granted lock of a given `locktype` in the test's own database
(`pg_locks.database` = the current database's oid)" and uses it for I-start-2 (advisory) and I-start-4 (the
unique-index wait, `transactionid`, P3). Postgres leaves `pg_locks.database` NULL for a transaction id target, so the
poll can never see I-start-4's waiter. E0 rehearsed P3 without that filter. Without the poll the holder may commit before
the start's pre-read, which then answers the conflict, so I-start-4 stays green with the 23505 mapping removed (M5).
Rule: Rehearse every catalog query a test helper relies on with its exact filter for each lock type it must match, and
read the pg_locks column docs for the type before filtering on a column.

### 2026-12-04: Declared a mutant equivalent without walking the inputs where its two paths diverge (#165, judge_design round 1, architecture)
Design 5.4 calls M6 (drop the start's running-attempt pre-read) "equivalent by design" because I-start-1 answers through
the 23505 backstop. With a committed running attempt whose results closed every included check, the pre-read answers
`check-running` and M6 reaches the refused plan first and answers `refused`. That is a different answer (R34-1 vs R34-2),
no test covers it, and 2.4's "each path has its own test" was false.
Rule: Before calling a mutant equivalent, list every branch the removed code precedes (refusals, early returns) and walk
an input that reaches each one; if any input changes the outcome, write the test instead of the equivalence claim.

### 2026-12-04: Lock-waiter poll filtered by `pg_locks.database`, which is NULL for the transactionid wait it must see (#165, judge_design round 1, operations)
Design 5.1 specified a poll for "any not-granted lock of a given `locktype` in the test's own database
(`pg_locks.database` = the current database's oid)", and P3 names `transactionid` as the unique-index wait of
I-start-4. For a `transactionid` lock `pg_locks.database` is NULL (measured: oid filter 0 rows, the wait visible), so
the poll never sees it. The start's 2 s `lock_timeout` then fails a correct writer, so I-start-4 is red and M5 cannot be
proved. Dropping the filter is no fix either: under fileParallelism other files' lock waits would match.
Rule: For every `pg_locks` filter a test helper uses, run it once per lock type the tests wait on and check the
column is set for that type. Scope waiters by `pg_stat_activity.datname` or `pg_blocking_pids(holderPid)`, not by
`pg_locks.database`.

### 2026-12-04: Claimed log absence "on the paths where the value is inside the error" after covering two of five lines (#165, judge_design round 2, security)
Revision 2 added absence assertions and M37/M38 for the retry line and the lost line's hand-added id, then wrote that
absence is asserted on every path where the value is inside the error. Drizzle's `DrizzleQueryError` puts every
failing statement's params in its message. So the discard line (the first try's 23505 holds the stdout and the attempt
id) is uncovered, and so are the lost line and the finish error line, whose real statement failures hold the attempt
id. Their tests fail at the COMMIT, whose params are empty.
Rule: For an "X is never logged" rule, list every log line that can hold an error, name the statement whose failure
reaches it and that statement's params, and give each line a statement-level (not COMMIT) failure test with the
absence assertion before claiming coverage.

### 2026-12-04: Closed the log inventory for `error.message` only; `cause.detail` and `console.*` stayed open (#165, judge_design round 3, security)
Revision 3 tied each log call to a failing statement whose params hold a secret. The design itself names the pg
error's `detail` as a carrier (FK 23503 at the lost line; a CHECK violation's "Failing row contains" holds the whole
row), but every test trigger raised without DETAIL, so a `cause.detail` print at L1, L3, L4 or L6 stayed green while
F19 claimed coverage of "message, params or cause". The closure check counted `log.warn(` / `log.error(` only, so a
`console.error(error)` in a writer file bypassed both the count and the shared check.
Rule: For a "nothing secret is logged" closure, list every field of the error that production fills with a secret
(params, cause.detail, cause.message) and make each reach test fill each one. Count every output form (console,
process streams, the injected logger) in the closure check, not only the injected logger's methods.

### 2026-12-04: Called a class nominal for its private constructor; the proving mutant passed for another reason (#165, judge_design round 4, security)
Revision 4 closes the log-leak class with a `LogFailure` class "with a private constructor and two readonly fields"
and says TypeScript then refuses an object literal. A private constructor is not an instance member, so the type stays
structural: `failure: { code: String(error), constraint: null }` type-checks, and the formatter prints `code` unchecked.
MT1 (`failure: error`) is red only because a catch variable is `unknown`, and e0's P17 run used an `Error`, which fails
for missing properties. No mutant tried the literal, and the round dropped the statement-failure tests that would
have caught it at `result-lost` and `finish-failed`.
Rule: A type-level guarantee is proved by a mutant that differs from the honest code only in the property claimed
(here an object literal with the right fields), and the run's error text must name that property; otherwise the
printer re-checks the value's shape itself.

### 2026-12-04: Cut tests as "redundant by construction" before the construction's premise was proved (#165, judge_design round 4, architecture)
Revision 4 dropped I-res-6, I-fin-6 and six per-call mutants because `LogFailure` was "nominal" and so no free text
could reach `failure`. The premise was false (a private constructor leaves the class structural), and P17 was run only
with an `Error`, which fails for missing fields either way. With the hole open, `result-lost` and `finish-failed` were
then reached only through COMMIT failures with empty params, so the remaining shared check could not see the leak
either. One unproved claim removed both the proof and the defence in depth.
Rule: Before cutting a test as covered by a new mechanism, run the mechanism's own red mutant on the nearest honest-
looking neighbour form and see it go red; until then the old test stays.

### 2026-12-04: Lint override claimed to fail "every other output form" without trying aliasing or require (#165, judge_design round 4, operations)
Revision 4 (4.2 (d), F19) said every output form in `lib/check-run/` other than the sink fails `pnpm lint`. The P16
rehearsal tried only the four MB forms. Run with the overrides as specified, `const c = console; c.error(e)` and
`require("node:process").stderr.write(...)` pass lint (`noConsole` sees only direct `console.x` calls,
`noRestrictedImports` does not see `require`). Denying `console` and `require` in `noRestrictedGlobals` closes both.
The same round's P17 tried only an `Error` against `LogFailure`, so a `{ code, constraint }` literal also passed.
Rule: A "by construction" claim lists the evasions tried (alias, require, dynamic import, literal of the same shape)
with their run output; any form not tried is named as a residual, never covered by "every".

### 2026-12-04: S9's log loop named no stream and stopped on any line (#331, judge_design round 1, operations)
T-stack S9 said "a bounded loop reads `docker logs <web id>` until it holds a line" and passed on "the log has the
line `web: InvalidPublicOriginError: ...`". The refusal is `console.error`, and `docker logs` of a non-TTY container
writes the container's stderr to its own stderr, so a loop that pipes or captures stdout only never sees it and S9
fails on correct behaviour; "any line" also lets an unrelated first line end the wait. The repo's own image check
(`check-image-migrations.sh:40,63`) captures `2>&1` for exactly this reason.
Rule: A pass rule over container logs gives the exact command with `2>&1` into a file and stops the wait on the
expected line or a named failure line, never on "a line".

### 2026-12-04: Commit 6's compose and .env.example comments cite an ADR amendment that lands in commit 7 (#331, judge_design round 1, operations)
Section 4.7 puts "ADR-0008 item 6 as amended by #331" into the compose and `.env.example` comments of commit 6, while
the amendment itself is commit 7. At commit 6 both comments point at text that does not exist yet.
Rule: For each commit, every comment that cites an ADR amendment lands in or after the commit that adds it; order the
ADR commit first when its text depends only on earlier commits.

### 2026-12-04: The LOOPBACK_HOST_PATTERNS doc comment stays "refusing every other Host" after the public host joins allowedHosts (#331, judge_design round 2, architecture)
Section 4.8 replaces the `options.ts:42` comment and section 12 says every comment was walked per commit, but the doc
comment above `LOOPBACK_HOST_PATTERNS` (`options.ts:7-11`: "Hosts the dynamic base URL accepts (ADR-0008 item 6) ...
refusing every other Host also blocks DNS rebinding") is in neither. From commit 3 on, with `ACADEMY_PUBLIC_ORIGIN`
set, `allowedHosts` is those patterns plus the public host, so the comment is false in the final tree.
Rule: For a change that widens a set, grep every comment in the touched files that states the old set as complete
("only", "every other", "loopback"), not only the comments next to the edited lines, and give each a dictated text.

### 2026-12-04: Dictated a discriminated-union type and a test helper that do not compile together (#284, judge_design round 1, architecture)
The #284 design makes `CleanupResult` a union whose `cleanup` arm excludes `clean` and dictates the test helper
`cleanupResult(step, kind, exitCode, httpStatus): CleanupResult`. An object built from a `CleanupStep` and a
`CleanupResult["kind"]` is not assignable to that union (tsc TS2322, reproduced with the repo's tsc 7.0.2); the
product's `cleanupFailure`/`resultOfExit` have the same shape. The observe arm's kind set was never stated, though
U-rt2 needs it to accept `files-left`. The same round found an ADR sentence ("starts no observer on a shutdown") that
only holds for a terminate begun after `stopAll`, four existing comments the change makes false left out of the
dictated list, and mutant traces (M12 vs O2, M8 vs O8) that the named assertion cannot show.
Rule: When a design narrows a shared type, write the type literally and compile it with one call of every dictated
helper in a scratch file; grep every comment that names the changed behaviour, not only the ones being rewritten.

### 2026-12-04: Rule D treated "pid cursor unchanged" as "no task became visible" (#284, judge_design round 1, security)
The derivation said equal `/proc/loadavg` cursor reads prove no process started during the scan. In `copy_process`
the pid is allocated before the task is attached and listed in `/proc`, and the parent can stall in between (e.g.
the `CLONE_PIDFD` `put_user`), then exit before its status is read: a settled scan counts zero while the child
survives. The design also let the uid-1999 observer run `sleep` through the inherited PATH and did not name the
`/proc` visibility and real-`loadavg` conditions it fails open without.
Rule: A proof that a scan is complete names the kernel steps between "allocated" and "visible" and closes the window
between them; a process meant to be out of the attacker's reach runs no program found through an inherited search
path, and every runtime condition it fails open without is named in the ADR.

### 2026-12-04: Tester procedure literals that do not do what they say (#284, judge_design round 1, operations)
Three procedure literals failed when run. T5's fallback moved `S=` in DP and prelude.sh only, but D1 and DZ source
`.../d284/prelude.sh` by absolute path, so with d284 present the fallback observes the design copy of the script, not
the built one, with no error. T4's `pnpm --filter @academy/workspace test -- -t "<title>"` passes `--` through to
vitest (pnpm 10.28.0), which then ignores `-t` and runs all 1038 tests. The rollback said "revert C2", but main is
squash-merged, so C2 never exists there.
Rule: Every command literal in a procedure, the fallback included, is run once at base before it goes into the
design. A path is relocated by replacing every occurrence of it, not one named line. A rollback names the commit as
the repo's merge method leaves it on main.

### 2026-12-04: A test helper that awaits an arrival the mutant removes, and a sweep that listed hits without reading them (#284, judge_design round 2, architecture)
Round 2 traced M1 ("no observer is created") to "O1 row 4 (1), row 0 passes" and "O6 (1)". But the design's own
`afterObserveStartAnswered` awaits `daemon.arrived("observe-start")` with no bound, so under M1 every test using it
hangs to vitest's 5 s timeout and no named assertion runs. The comment sweep ran a grep over `src test`, but
`check-runtime.test.ts:165,912,915` (docs of `refinedRoute` and `StatusZeroEngine`, which 9.2 itself rewrites) and
`spec.ts:290` were neither dictated nor listed as unchanged.
Rule: Trace each mutant through every helper the test calls, not only its assertions; a wait on an event the mutant
removes needs a bound. Every hit of a sweep grep is either dictated or listed as unchanged with a reason.

### 2026-12-04: Wrap bound argued from one host's pid_max and one hopper's rate (#284, judge_design round 2, security)
F4 excluded a pid-cursor wrap inside a settled window with `pid_max` 4,194,304 measured on Docker Desktop and the
hopper's 4,500/s. `pid_max` is a host setting (kernel default 32,768), and the window length is set by the attacker
through CPU starvation within the configurable CPU and pids limits; the second scan doubled it. The ADR then said
"so no pid was allocated during it" unconditionally.
Rule: A bound a security invariant rests on is derived from limits the attacker cannot exceed (config ranges, the
cap, what the script itself checks), and any host value it needs is either checked by the code or named as a
condition in the ADR.

### 2026-12-04: Slot trust left unconditional while the same guarantee was made conditional elsewhere (#284, judge_design round 3, security)
Round 3 made Identity, Cleanup, residual (8) and ADR-0007 conditional on the Image conditions, but kept Slot trust's
"its own slot runs no later check before that stop, because only an observer that counted no process ... gives
`clean`" unconditional and classed it "what the code does (A18)". The "because" infers "a survivor is counted",
which is Rule D's invariant and needs every (c) row; 8.6 even mapped it to the now-conditional Identity row, and 8.2
keeps "(8)" in ADR-0001 for exactly the exposure this sentence denies.
Rule: When a guarantee becomes conditional, grep the dictated ADR text for every sentence that restates or infers it
(not only the one a review named) and classify each by what its "because" clause needs, not by its subject.

### 2026-12-04: A new way to end unsettled was added without checking which result it gives (#284, judge_design round 3, architecture)
Round 3 added the window time bound, and section 6 itself said that 100 rejected windows take over 20 s, "the 30 s
cap may fire first". Residual (8), the ADR-0010 bullet, the 8.6 rows and section 7's count all still said that a
busy CPU ends in `unsettled`. Above about 0.26 s per window the observer's wait ends first, as `timed-out`. The
`SLOT_OBSERVE_TIMEOUT_MS` doc ("the rest is margin for a slow daemon") and the `CLEANUP_LINE_CAP_MS` doc ("only a
path on which both run near their caps") were not revisited either.
Rule: When a change adds a path to an outcome, trace that path through every wait and cap to the result the code
returns, then grep the ADR text, the log-count claims and the timeout docs for each sentence that names that
outcome.

### 2026-12-04: ADR pointers name item 10 for the capability hardening, which item 5 decides (#284, judge_design round 4, security)
Image condition (iii) said "item 10's `CapDrop: ALL` and `no-new-privileges`" from j2 on, and round 4 folded the
same pointer into Cleanup ("item 10: no exec has a capability"), the ADR-0011 bullet, the `OBSERVER_UID` doc and
table rows A4 and 8.6. ADR-0002 item 10 is the image contract; it mentions `--cap-drop ALL` only as the setting under
which setuid files grant nothing. The decision is item 5 (Limits and hardening), as `spec.ts:111-112` and every
`item 5` pointer in the code show. A later change to item 5 would not find the observer's dependency by its number.
Rule: Before writing "item N" as the ground of a security property, open item N and confirm it decides that
property, not merely mentions it.

### 2026-12-06: The nightly reporter comments on whatever open issue a title search returns (#334, judge_design round 1, security)
Design 5.4.4 has the `issues: write` reporter run `gh issue list --state open --search "\"$title\" in:title"` and
comment on the first number, else create the issue. The repository is public with issues enabled, so anyone can open
an issue with that title (or one whose title contains its words) before a nightly fails. The reporter then never
opens its own issue: it adds an authentic-looking bot comment under an outsider's issue body, which the orchestrator
and its agents read as the nightly's report. Section 4 called the job input-free ("checks out no code ... nothing
from the run's output") without counting the search result as input.
Rule: In a job with a write token, every value read back from GitHub (issue search, labels, comments, PR fields) is
untrusted input; a lookup that selects a write target is restricted to objects only the workflow itself can author
(`--app github-actions` / `author:app/github-actions`), and the security section lists it among the job's inputs.

### 2026-12-06: A design that moves an e2e onto a fixed-length hold and rewrites a module leaves the waits and comments it inherits unchecked (#334, judge_design round 1, architecture)
Design 5.2 moved the #309 focus test from an explicit browser release to a 5000 ms server hold, but kept the content
wait at Playwright's default 5 s expect timeout, started after F6: the content lands at about hold + 50 ms after the
click, so the margin is a few hundred ms on a loaded runner (research saw 896 ms reveals under load), a flake designed
into the main e2e job. Design 5.1 rewrote held-navigation.ts (deleted the browser hold, new header) but left the
comments at :8 and :17-21, which after FIX describe a deleted hold and a loading boundary that no longer exists.
Design 5.3/6.4 also dropped AC68's LD4 half "no loading frame comes after a content frame" without a word, and 6.4
has no row for LD5's 1 s bound, so M13's "one mutant per check half" survives for that half.
Rule: When a hold's length is fixed, size every later wait on it explicitly (hold + margin) and say so; when rewriting
a module, read every surviving comment against the new code; map every AC check half to a check and a unit row, and
justify in writing any half that is left out.

### 2026-12-06: Red-run cleanup cannot run, and the nightly reporter misses a timed-out run (#334, judge_design round 1, operations)
T6 overlays the tip's files on BASE with `git checkout <tip> -- <paths>` and reverts with `git checkout -- .`. The
first form writes the index too, so the second restores nothing; run in a scratch repo, the tree still showed `M` and
`A` lines and `git worktree remove` exited 128 ("contains modified or untracked files"). The fresh tree also gets no
`pnpm install` before isolated-stack.sh, which installs nothing itself, and T1/T6 register worktrees in the shared
repository with `git worktree add`/`remove`, the verbs orchestrator_mistakes 2026-11-16 (#148) keeps for Stepan.
In 5.4.4 the reporter runs on `failure()` only; GitHub docs say a job over `timeout-minutes` is cancelled, so a
nightly that hangs past 45 min opens no issue, the one failure path the reporter exists for.
Rule: Dry-run every git step of a tester procedure in a scratch repo before handing it on, including its revert and
cleanup, and give a fresh tree its install; a "notify on failure" job conditions on the needed job's `result`
(`!= 'success'`) under `always()`, never on `failure()` alone.

### 2026-12-06: The nightly reporter's lookup `gh issue list --app github-actions` never finds the issue it opened (#334, judge_design round 2, operations)
Revision 3 restricted the reporter's lookup to `gh issue list --state open --app github-actions` and claimed in 4.1,
the 5.4.4 job comment and section 10 that it finds the one open issue the workflow authored, so a nightly that keeps
failing gets one issue and a comment per night. The source was `gh issue list --help` only. Run read-only with gh
2.96.0, `--app github-actions` sends the GraphQL filter `createdBy: "app/github-actions"` and returned nothing on a
public repository whose plain listing shows an open issue by author `app/github-actions`; `--author
'github-actions[bot]'` and `--search 'author:app/github-actions'` both returned it. So every failed nightly opens a new
issue, and no tester step would have shown it: residual 8 leaves the reporter's path unrun until a real failure.
Rule: A dictated command that selects a write target, or whose result a design property rests on, is run read-only
against data where the expected match exists (another public repository if this one has none) before the design
claims the property; the help text of a flag is not evidence of what it matches.

### 2026-12-05: ADR entry scoped the pipelined-request cut to the 405 although D2 cuts after a 408 too (#330, judge_design round 1, security)
Design D2 and F8 destroy the socket on any `request` event on an answered socket, which includes a full request a
client sends after a `408` (the timeout leaves the parser usable). The dictated ADR text (8.1) still said "Whatever the
client sends after a `400`, `405`, `408` or `431` is read and dropped" and named the cut only for "a connection answered
`405`"; the residual-closed bullet excepted only "the pipelining client above". So the ADR claimed delivery of the
`408` in a case the design itself cuts, and no case or mutant covered the 408-then-request path.
Rule: After writing a per-event table (first / later), read every ADR and comment sentence that summarises it against
each row and each answer status, and give every row a case or a named untested residual.

### 2026-12-05: Node's 417 called "closes at once" without reading how the response sets `_last` (#330, judge_design round 1, architecture)
Section 1, D7, the Alternatives row and the dictated comment for `checkExpectation` said Node answers an unknown
`Expect` with a `417` "with `Connection: close`" and closes at once. `_http_server.js:1179-1180` is `res.writeHead(417);
res.end()` with no header, and for an HTTP/1.1 keep-alive request `_storeHeader` writes `Connection: keep-alive` and
leaves `_last` false (`_http_outgoing.js:529-547`), so `resOnFinish` keeps the socket. Only the Host-less `400`
(`:1143`, explicit `Connection: close`) closes. The listener's stated reason was false and the comment would ship false.
Rule: For every "Node answers X and closes" claim, read the exact `writeHead` call and the `_last` logic it reaches,
per request version and Connection header, before using it as a reason.

### 2026-12-05: A reset case whose client reads the FIN and closes cleanly before the reset (#330, judge_design round 1, architecture)
Case 27 opened an unpaused client, waited at least one 5 ms poll for the CONNECT, then reset. The client reads the
405 and the FIN at once and auto-ends (`allowHalfOpen: false`); the proxy reads that FIN and closes, so the reset
reaches no live proxy socket and M8 (the case's only red proof) stays green. Case 25 in the same design paused its
client for exactly this reason.
Rule: A case that proves a reset is survived keeps the peer from closing first (paused client) and asserts the
server socket is still open right before the reset, so it cannot pass vacuously.

### 2026-12-05: Mutant M5 mapped to case 23 from a run that sent more than the new helper sends (#330, judge_design round 1, architecture)
The research measured the unread-body stall (4196 ms) with 800 ms of 1 KiB pieces, about 160 KiB. The design's
helper resumes after 300 ms, about 60 KiB, below the request stream's high-water mark (the socket's, 64 KiB on
Node 22), so `parserOnBody` never returns false, `readStop` never runs, the FIN is seen and M5 likely stays green.
Rule: When a mutant's red depends on a buffer threshold, compute the bytes the case actually sends against that
threshold and make the case assert it sends more, as `fillThenEnd` does with `writableHighWaterMark`.

### 2026-12-05: Section 6.0 listed four NEW shell literals for a dry run but not the derived mutant reds (#330, judge_design round 1, operations)
Section 6.0 asked for a dry run of the install, the selector, `rg -c` and `git diff --stat` only. The derived rows of
5.3 (M5 "must red 23", M8 "vitest exits 1") were left to the tester. The operations judge built section 7.1 and 5.2 in
a scratch copy: step 1 gave `10 failed | 1 passed` three times and M1-M4, M6, M7, M9-M11 matched, but M5 and M8 were
green 4/4 each (exit 0), so the procedure's step 3 would stop twice. With an 80 KiB body in case 23's first write and
a paused client in case 27, M5 red at the expected wait and M8 exit 1 with `read ECONNRESET`, 3/3 each.
Rule: Every "derived, not run" red in the mutant table goes into the dry-run list of 6.0 next to the NEW commands,
with the exact rc and red line the run must show.

### 2026-12-05: Dropped the checkExpectation listener after walking only an unanswered connection (#330, judge_design round 2, security)
Round 2 removed the listener because Node's own 417 is keep-alive, a fact about a fresh connection. On an answered
connection a request with an `Expect` other than `100-continue` never emits `request` (`_http_server.js:1165-1181`),
so `answerMethod` never cuts it: behind the raw 405 (which holds `socket._httpMessage`) its req goes to
`state.incoming` and its 417 to `state.outgoing` (`:1083`, `:1121-1123`), and the same after a 408, where the 417
buffers on the ended socket and never finishes (`_http_outgoing.js:438-451`, `:1158-1162`). The connection stays up to
the drain deadline holding about 64 KiB / 130 B of queued 417s (Node's own pause, `:1090`, `:795-801`), yet the ADR
says "A further request on an answered connection ... closes it at once".
Rule: Before removing a listener or handler on a path a guard depends on, walk every branch of the emitter (here each
`parserOnIncoming` branch that answers without `request`) in both states the guard separates, answered and not.

### 2026-12-06: Case 27's base and M4 red derived from a poll that can see the CONNECT before the destroy (#330, judge_design round 2, architecture)
X3 and X8 say case 27 is red on base and under M4 because Node destroys "within the 5 ms poll that sees the CONNECT".
The CONNECT is emitted in the same `parser.execute` as the 405, but the destroy waits for `destroySoon`'s `finish`,
which needs the libuv shutdown to complete in a later loop iteration; a `waitFor` timer due in between sees
`connectSockets.length === 1` with the socket open, the case then passes, and step 1 or step 3 stops as NOT AS
EXPECTED. The same design's X2 already reasons that `writableFinished` and `destroyed` flip in one `finish` emit, and
case 25b waits on `writableFinished` for that reason; case 27 did not. Round 2 also left the ADR sentence "A further
request ... completed after a `408`, closes it at once" right after the sentence that says a CONNECT completed after
the answer gets no decision, although 26a shows that CONNECT keeps the connection and the 408.
Rule: A "red on base" assertion that checks state right after a poll condition must wait on an event that is ordered
after the state change (here `writableFinished`), not on one ordered before it; and every absolute about "a further
request" is walked against each request form the design handles differently (CONNECT, unknown Expect, plain).

### 2026-12-04: Capture design left the Docker archive stream's lifecycle and error class unspecified (#38, judge_design round 1, architecture)
3.2/3.4 refuse a capture mid-archive (caps, tar error, ENOSPC) but never say the `GET /archive` response is destroyed
on those exits, and "a socket error keeps its classified error" assumes a classification that `engine.ts` `call()`
only applies to the request promise, not to later stream errors. F1's "503 docker-unavailable" therefore has no code
path, and a refused capture leaves a paused Docker socket until the 30 s inactivity timeout. No test pins either.
Rule: When a design consumes a stream returned by a wrapped client, state who destroys it on every exit and how its
later errors are classified, and give each a unit row.

### 2026-12-04: Property test reference model differed from the specified algorithm (#38, judge_design round 1, architecture)
3.5 specifies a leftmost scan over two patterns with no tie rule; U-redact-prop compares it with
`split(P2).join(M)` then `split(P1).join(M)`. For key `\a\` and text `\a\\a\\` the scan gives `[M][M]\`, the
reference `\a[M]` (run in node). Random texts also almost never contain the key, so the property had little power.
Rule: A property's reference model is the one-shot form of the same specified rule (ties included), run once on a
hand-built overlap before it is dictated, and its generator embeds the patterns it is about.

### 2026-12-04: Mutation red sets and test rows not traced to the mutated line (#38, judge_design round 1, architecture)
M8 lists U-cap-leftover red although the leftover removal still runs with staging = final name; M14 reds only if the
"non-UTC" row has no zone designator, which the row never states; M1 without `^` also keeps
`projects/../projects/p/<uuid>.jsonl`, so the "exactly" set is wrong. U-cap-names asserts the store is `{}` while
step 3 creates `user-<u>` before extracting, and asserts nothing new in `os.tmpdir()`, which parallel vitest files
write to. U-read-abort calls `destroy()` itself, which closes the fd whatever `autoClose` is.
Rule: For every mutation row, walk the named test's literal input through the mutated line and write the row value
in the design; drop any assert on shared global state and any assert the code under test cannot change.

### 2026-12-04: ADR amendment rows narrower or wider than the design section they copy (#38, judge_design round 1, architecture)
ADR-0010 item 6's new `invalid-transcript-request` row lists `attemptId`, `since` or `userId` "of a transcript route",
omitting `path` (3.7, ADR-0013 item 9) and wrongly covering the capture route's `userId` (that is
`invalid-workspace-key`, 3.2). ADR-0007 item 6's "first collects every transcript_path ... then deletes those files"
stays in force while comment 11.2 tells #78 it "no longer" needs to collect paths.
Rule: Diff each dictated ADR row against the design section it summarises parameter by parameter, and when a
comment to another issue relaxes an ADR sentence, the amendment replaces that sentence with a "reads" line.

### 2026-12-04: Size estimate used test line counts far below the repo's own density (#38, judge_design round 1, architecture)
Section 14 gives 820 test lines for about 60 unit and integration cases (route.test.ts 110 lines for 13 cases). The
repo's unit tests run 20-37 lines per case (checks/route.test.ts 517/14, terminal/route.test.ts 191/10), which puts
the tests near 1,400-1,600 and the PR near 2,300, over the 1,900 stop line. `test/unit/smoke-flags.test.ts`
(`loadConfig(REQUIRED_ENV)`) breaks on the new required variable and is not in the file list.
Rule: Estimate test lines from the measured lines per case of the nearest existing test file, and grep every
`loadConfig(` and env fixture when a config variable becomes required.

### 2026-12-04: A required config variable missed the second spawn env of main (#38, judge_design round 1, operations)
F10/F12 list the `buildApp` callers and main.int.test.ts's env builders only. `test/integration/shell-sweep.int.test.ts:180-188`
spawns `dist/main.js` with its own env literal; with `TRANSCRIPT_STORE_ROOT` required the service exits 1 there and
I-sweep-orphan goes red in the CI `db` job.
Rule: When a config variable becomes required, grep every `spawn(` of `dist/main.js`, every `loadConfig(` and every env
literal holding `COURSE_ROOT:` and list each file in the commit that adds the variable.

### 2026-12-04: Mutation clone recipe never built the workspace's dependencies (#38, judge_design round 1, operations)
Section 10 step 5 clones, copies `git ls-files -co --exclude-standard` (dist is ignored) and runs `pnpm install
--offline`, then vitest. Measured: `Cannot find package '@academy/lesson-schema/schema'`, starter-read and files tests
fail before any mutation; after `pnpm exec turbo run build --filter='@academy/workspace^...'` 62 files / 1038 tests pass.
Rule: Run a prescribed clone recipe once at base, up to one green test run, before dictating it.

### 2026-12-04: Dictated mutants that cannot kill, and a uniqueness check on the new text (#38, judge_design round 1, operations)
M16 narrows the schema pattern's first class to `[a-z0-9]`, but every stored path starts with `u` (`user-`), so
U-store-path stays green (measured on schema.ts). The 9.3 one-match check counts the new text after a non-global
`perl` edit: on files.ts `opened.isFile()` occurs twice, the edit hit readCourseFile:96 and the count still read 1.
Rule: For each dictated mutant, run the mutated predicate on the test's own inputs once; check the anchor count before
the edit (= 1), not the replacement count after it.

### 2026-12-04: Missing store root answers 404 and 204 instead of an error (#38, judge_design round 1, operations)
3.10 step 3 maps ENOENT from `realpath(root)` to 404 `transcript-not-found`, and delete is `rm -rf` with `force`, which
resolves on a missing root (measured). A store that is not mounted makes #37 show "no transcript" and #78 believe
the delete succeeded, with no log line; F6 claims 500 for a missing root, true for capture only.
Rule: For every new required path in config, state what each route and startup do when the path is missing or
unwritable, and make that an error, never a not-found or a success.

### 2026-12-04: Before/after listing of os.tmpdir() in a parallel unit run (#38, judge_design round 1, operations)
U-cap-names asserts that `os.tmpdir()` has no new entry outside the test root. Measured during one `vitest run` of
the workspace units: 122 transient entries from other files' `mkdtemp` (vitest runs files in parallel).
Rule: An escape check compares a test-owned parent directory, never a shared directory other workers write to.

### 2026-12-04: Framework behaviour stated or left "unverified" when node_modules answers it (#38, judge_design round 1, security)
Design 3.10 and C7 say a HEAD "would open a file whose stream nobody reads"; Fastify's head-route.js:10-17 calls
`payload.resume()`, so a HEAD reads the whole file and discards it. V8 leaves wildcard decoding unverified and claims
U-route-read-layout passes "whether or not Fastify decodes"; find-my-way 9.10.0 (the lockfile's, for fastify 5.12.8)
decodes the wildcard with decodeURIComponent once the path holds `%2F` (index.js:727-728, url-sanitizer.js:3-18), so
`user-u%2Fattempt-<a>` reaches the handler as a valid stored path and answers 200 or 404 transcript-not-found, both
outside the row's allowed set.
Rule: A sentence or premise about a dependency's runtime behaviour cites the file:line in node_modules that shows it;
a test row meant to pass "either way" is checked against both branches before it is dictated.

### 2026-12-04: Redaction oracle and algorithm disagree, and the tie-break is unspecified (#38, judge_design round 1, security)
3.5 dictates leftmost-match scanning over P1 and P2 with no rule for a tie; U-redact-prop dictates the oracle
"split/join after the P2 pass". Key `x"x`, text `x"x\"x`: leftmost gives `M\"x`, the oracle gives `x"M`. Key `a\`,
text `a\\`: P1 and P2 both match at offset 0, and P1 winning leaves `M\`, which escapes the next quote and breaks
the JSONL line. ADR-0013 item 5 says "each occurrence", which overlapping occurrences contradict.
Rule: A dictated property test's oracle is a whole-input implementation of the same rule, and a multi-pattern
replacement states its tie and overlap semantics before any test or ADR sentence is written on it.

### 2026-12-04: A closed error-contract list omitted the new route's parameter (#38, judge_design round 1, security)
8.4's ADR-0010 item 6 row says `invalid-transcript-request` covers "`attemptId`, `since` or `userId`"; 3.7 and 3.10
step 1 also answer it naming `path`.
Rule: After adding a route, grep every closed list in the ADR text for the error code and check each names the
route's parameters.

### 2026-12-04: Delete-before-and-after still leaves files without a record after a crash (#38, judge_design round 2, security)
Revision 3 answers #78 AC3 with a second store delete after the database delete. A capture that lands between the
first 204 and the database delete leaves files whose only record, the user row, is gone; if web dies before the
second delete answers 204, nothing durable says a delete is pending. 11.2's "retry it until 204 as part of the
flow" does not survive that crash, and "no attempt can finish" does not stop a capture already sent (it runs after
the finish commit, outlives its caller, 120 s client timeout). The ADR-0007 amendment and residual 7 state the
second call as the cover without the gap.
Rule: A fix for "a failure between step A and step B" names the durable record that survives a crash between them,
or states the gap in the ADR and the issue comment; an in-process retry is not a record.

### 2026-12-04: Amendment rewrote a sentence an earlier amendment had already replaced (#38, judge_design round 2, security)
8.3 replaces ADR-0007 item 6 quoting "The cascade covers Postgres rows in these six tables only: ..." and its new
text says "six tables" again. The #101 amendment (ADR-0007:404-408, S12 at :573-574) already replaced that clause
with seven tables (`check_closures`, schema.ts:325); the design even lists "#101 item 6" as checked.
Rule: Before quoting a base sentence for replacement, grep the ADR's own amendments for it (S-lists, "replaces")
and replace only the clause no amendment has taken over.

### 2026-12-04: Round-1 findings dropped silently from the carried issue body and the fix table (#38, judge_design round 2, security)
Section 16 says where each round-1 finding went, but sec's "caps vs redacted size when the key is shorter than the
24-byte marker" and ops N3 (disk floor) and N4 (owner lists gain academy_transcripts) appear nowhere: not in 11.8,
not in 16, not declined with a reason. #327's designer will not see the amplification bound.
Rule: The fix table lists every round-1 finding, non-blocking included, each with "fixed in", "carried to" or
"declined because".

### 2026-12-04: Language check over `git diff --name-only` skips every new file (#38, judge_design round 2, operations)
8.5 and tester step 1 run `rg` over `$(git diff --name-only origin/main)`. The coder does not commit, so the new
files (store.ts, route.ts, two tests, ADR-0013) are untracked and never checked; measured: Cyrillic and an em dash
in an untracked store.ts, both `rg` exit 1. Adopted from a judge's suggestion without running it.
Rule: A dictated check over "changed files" lists tracked changes plus `git ls-files -o --exclude-standard`, stops
on an empty list, and is run once on a planted bad untracked file before it is dictated.

### 2026-12-04: Split ADR left unshipped sentences unmarked and misnumbered the shipped residuals (#38, judge_design round 2, architecture)
Revision 3 marks ADR-0013 parts "implemented by #327/#324", but item 1's "Directories are created 0700 and files
0600", item 8's "Counts, sizes, the outcome, the workspace id and the attempt id" and residual 7 (a capture
re-creating the user directory) describe capture behaviour with no mark, although A1 creates no directory and logs
none of those fields. Section 6 says A1 adds residuals "6, 9 and 10 (backup)", but residual 10 is staging (#327)
and backup is no residual at all.
Rule: After splitting a design across PRs, walk every sentence of the shared ADR and ask "does code on main after
this PR do this?"; mark each one that does not, and derive the "this PR adds" list from the marks, not from memory.

### 2026-12-04: Carried stream-lifecycle fix covered the extract step only, not the awaits before it (#38, judge_design round 2, architecture)
11.8 opens the archive at step 3, then awaits mkdir, lstat, removeLeftoverStaging and mkdtemp (step 4) before the
extract. The dictated `finally { source.destroy(); }` covers "step 5 and after it", and `source.once("error")` has no
stated attach point. A step-4 failure leaves the Docker response open (ADR-0013 item 3 says it never is), and a
socket error during those awaits is an `error` event with no listener, which ends the process.
Rule: A stream's error listener and its destroy-on-exit start on the line that obtains the stream; list every await
between that line and the first read and check each exit against both.

### 2026-12-04: Narrowed ADR row named a parameter the code never answers with that code (#38, judge_design round 2, architecture)
11.7 narrows ADR-0010's `invalid-workspace-key` row to "a key parameter (`userId`, `courseId`, `lessonId`) or
`checkId` breaks its rule". checks/route.ts:24 parses `checkId` with `z.string().catch(...)` and a bad one answers
404 `check-not-found`; no input makes `checkId` answer `invalid-workspace-key`.
Rule: Each parameter a dictated error row names is traced to the throw site in the code before the row is written.

### 2026-12-04: A drafted recommendation bounded a server-side task by the client's timeout (#38, judge_design round 3, security, non-blocking)
Revision 4's 11.2 (comment for #78) says the pending-delete record is kept "until no capture call of that user can
still be running (web's capture client timeout bounds that)". ADR-0013 item 7, in the same revision, says a capture
runs to its end when its caller goes away, so web's 120 s timeout bounds web's wait, not the capture. The scheme is
still safe only because a later store delete queues behind a running capture on the per-user lock, which the text
does not say. Revision 4 also added facts F18 and F19 to 2.1 while 11.7 and section 16 still use "F18" and "F19" for
the round-1 notes (abort of a read, open after a delete), so section 16 uses F19 for two different things.
Rule: A bound or guarantee written into a drafted text is checked against every ADR sentence about the same
lifecycle (who ends it, what outlives the caller); a new label is grepped for before it is reused.

### 2026-12-04: A new mark form whose removal list makes an unshipped caller read as shipped (#38, judge_design round 3, architecture)
Revision 4 marks ADR-0013 residual 7 "(arises with #327)", a form the ADR's own mark paragraph does not define, and
section 6 says every residual but 9 carries "implemented by #327/#324". 11.8 tells #327 to remove that mark and keep
the text, which says "web sends it after an attempt's finish ... and its caller retries": that is #165, which merges
after #327, so from #327's merge until #165 the residual describes a caller that does not exist.
Rule: A mark names every PR a sentence waits for, uses only the forms the ADR defines, and the removal list of each
later PR is checked sentence by sentence against what is on main right after that PR alone.

### 2026-12-04: A rewritten residual stated an absolute that the capture's own early exits break (#38, judge_design round 3, architecture)
Residual 7 (revision 4) says a capture "creates the user's directory whenever it runs". In 11.8 the directory is made
in step 4 only; `existing` (step 2), `no-container` and `no-sessions` from a missing projects path (step 3), a root
failure (step 1) and every 400 end before it.
Rule: Every "whenever", "always" or "every" in a rewritten ADR sentence is walked against each early return of the
design it describes before the sentence is dictated.

### 2026-12-04: Whole-file language check over files that already hold Russian UI copy (#38, judge_design round 3, operations)
Revision 4 runs `rg '[а-яА-ЯёЁ]'` over every changed file and expects rc=1. A1 appends to ADR-0007 and ADR-0010,
which hold 11 and 1 lines of quoted Russian UI copy at 212ca4e, so a correct A1 prints 12 lines with rc=0 (measured
in a clone with 8.3 and 8.4 appended verbatim). The tester's step 1 can never pass.
Rule: A check over changed files greps added lines of tracked files (`git diff -U0 "$B"`) and whole new files only,
and is run once on the design's own dictated edits before it goes in.

### 2026-12-04: Unconditional GUARD line for a volume that one override file drops (#38, judge_design round 3, operations)
Revision 4 adds `expect(volumes.transcripts?.name === ...)` to GUARD_JS for every label. With the no-socket override
the workspace no longer mounts `transcripts`, Compose 5.6.1 drops the unused top-level volume from `config`, and
`guard no-socket` fails before any up (measured): every isolated-stack run would stop there.
Rule: A new compose guard line is rendered with every file set the script guards (`docker compose config` per
label) before it is dictated.

### 2026-12-04: Optional owner-volume record left to a grep that ends the script under set -e (#38, judge_design round 3, operations)
"records owner_transcripts ... `docker volume ls ... | grep -Fx` ..., else empty" in isolated-stack.sh, which runs
under `set -euo pipefail`: written as described it exits 1 while `academy_transcripts` is absent (the owner's case
until A1 deploys); with `|| true` a failed listing reads as absent, against the script's own rule (:296).
Rule: For a shell step under `set -e`, dictate the exact lines, with a failed listing and an empty result handled
as different outcomes.

### 2026-12-05: The no-src-change check diffs against the stale local `main` from the directory the mutant step left (#341, judge_design round 1, operations)
Section 6.2 step 9 is `git diff --exit-code main -- services/workspace/src/`. In this worktree the local `main`
is c1dc240, 68 commits behind origin/main 1b301ec, so from the repo root the command prints 38 src files and
fails. Step 6 `cd`s into `services/workspace` and nothing returns to `$W`, so a tester running the steps in
order runs step 9 from there, where the repo-root path matches nothing and it exits 0 having compared nothing.
Rule: A verification command names its base by SHA or `origin/main` and is run with `git -C "$W"`, never a bare
local branch name or a repo-root path after a step that changed directory.

### 2026-12-06: ADR residual listed the env switch's paths by example, missing shell exports and next start (#359, judge_design round 1, security)
Design 3.7 dictates the ADR-0008 bullet "Where the variable can come from" and a residual whose parenthesis lists the
hand-made paths as the overlay, `COMPOSE_FILE` in `.env`, and a `.env` line read by `pnpm dev`. Section 4 adds "turbo's
strict env keeps a shell export out of `pnpm dev`". That holds only for root `pnpm dev`: `apps/web/package.json:6` is
`next dev`, so `pnpm --filter @academy/web dev` (pnpm, not turbo) inherits a shell `ACADEMY_E2E_READ_HOLD=1`. Any
`next start` or custom server run from a checkout also loads `next.config.ts`, which loads the root `.env`
(`next.config.ts:15-19`). The ADR is the text Stepan accepts, so an enumeration that reads as complete and misses paths
misinforms him.
Rule: When an ADR states where a security switch can reach a process, state the effect first ("any web process whose
own environment holds it") and give the paths as examples, after checking every launcher (turbo task, package script,
direct binary, custom server) for which env it inherits.

### 2026-12-06: Changed CI's job COMPOSE_FILE without the test fixture that mirrors it, and dictated an "only" header (#359, judge_design round 1, architecture)
Design 3.9 adds `compose.e2e-hold.yaml` to the e2e job's `COMPOSE_FILE` (`ci.yml:159`). `apps/web/lib/disposable-stack.test.ts:61-74`
is `CI_COURSE_UNREADABLE_ENV`, commented "What ci.yml gives the course-unreadable step: the workflow env, the job env, ...",
and holds `COMPOSE_FILE: "docker-compose.yml:compose.db-port.yaml"`; the course-unreadable step (`ci.yml:435-443`) sets no
`COMPOSE_FILE` of its own, so after #359 that fixture and its comment misstate CI. A repo-wide grep of the old value finds
it; the design never ran one. Design 3.13 also dictates the compose.test.ts header "only the test-stack overlay turns the
read hold on", an exclusivity claim that the design's own section 4 and ADR text contradict (`pnpm dev` through the root
`.env`, a shell export into `next dev`, `docker compose run -e`).
Rule: When a design changes a CI value, grep the old literal across the repo and update every file that mirrors it; and
scope every dictated "only" comment to the set it was checked against (here: the compose files).

### 2026-12-06: T7 named its project only through COMPOSE_PROJECT_NAME and snapshotted the owner by names (#359, judge_design round 1, operations)
Tester step T7 passes the run's project to compose only as `COMPOSE_PROJECT_NAME` in an `env -i` list. docker-compose.yml
has `name: academy`, so a lost or mistyped variable renders project `academy` and volume `academy_db-data` (measured with
`docker compose config`): `up --build db web` recreates the owner's web and the trap's `down -v` deletes the owner's
database volume. The owner snapshot compares container names and states, which a recreate keeps, so it cannot see the
first effect and sees the second only after the data is gone. S4 ran `compose run web` against the run's reachable db, so
the regression it tests would serve forever instead of failing. T6's shim did not say its log and docker paths must be
literals, although every compose call of isolated-stack.sh arrives through `env -i` (measured: an exported variable is
unset in all six compose calls).
Rule: A tester step that runs compose next to the owner's stack passes `-p <unique>` on every call, asserts the rendered
`name` before `up` and before any `down -v`, snapshots owner objects by ID across every kind, and bounds every run whose
failure mode is "starts and keeps serving".

### 2026-12-06: T7's outer alarm was taken to bound its children, and its trap restores a product file from a copy any earlier run left (#359, judge_design round 2, operations)
Round 2 bounds T7 by `perl -e 'alarm shift; exec @ARGV' 2400 /bin/bash t7.sh` with `trap 'exit 143' ... ALRM` and says
"the build itself by the script's outer alarm". Bash runs a trapped signal's handler only after the foreground child
returns (measured: alarm 2 s over `sleep 8`, the trap ran at 8 s), so the alarm bounds nothing a child hangs in, S1's
`up --build` included; and 2400 s in "one Bash call" exceeds the tool's 600 s foreground cap, whose kill may skip the
trap. The trap also restores `check-image-migrations.sh` from `$S/cim.orig` "if that copy exists", a fixed path in a
scratchpad that every agent of the session shares and nothing deletes: a re-test after a coder fix that exits before S5
copies the previous run's file over the fix, and the `cmp` passes.
Rule: Bound each foreground child of a test script itself (an outer alarm reaches only the shell) and say how a run
longer than the tool cap is started; a trap restores only a backup the same run made, under a run-unique name, and
removes it once restored.

### 2026-12-06: The round-2 sweep reworded the page comment into a new false universal, "as test stacks are" (#359, judge_design round 2, architecture)
Round 2's section 13 lists the page comment (3.1) as fixed ("names the condition, not the place"), but the new text
reads "in a web started with ACADEMY_E2E_READ_HOLD=1, as test stacks are". Several test stacks run without the switch:
CI's fixture-root web (`ci.yml:469-471`, H8 keeps the overlay out), `isolated-stack.sh` without `--e2e` (design 3.10
adds the overlay only under `with_e2e`), and the image rows' `compose run` containers in isolated runs (`:553`,
`COMPOSE_FILE=docker-compose.yml:$OVERRIDE`). A spec author who trusts the comment expects a hold on the fixture-root
web and gets none. README (3.12) and `.env.example` (3.8) likewise say every `next dev`/`next start` from the checkout
loads the root `.env`, while ADR text 3.7 correctly adds "unless `ACADEMY_SKIP_ROOT_ENV=1`".
Rule: A sweep of "only" sentences also covers the universals the rework writes ("as X are", "every", "always"):
check each new sentence against the counter-examples the design itself names (here H8 and the non-`--e2e` run).

### 2026-12-06: The post-change sweep grep expects "nothing else" while the design's own new text matches it, and the change table claims an exception the README text lacks (#359, judge_design round 3, architecture)
Round 3's T0 sweep, `rg -n --hidden ... 'COMPOSE_FILE|compose\.db-port\.yaml'` on the coder's tree, must print the 3.15
lines "and nothing else; a new hit is reported". The design itself dictates seven new matching lines: the overlay header
(`# COMPOSE_FILE) and isolated-stack.sh --e2e select it`), `.env.example` (`# job-level COMPOSE_FILE) ...`), the new
ci.yml step comment (`# The job's COMPOSE_FILE names ...`), the I4 header (`whatever COMPOSE_FILE selects`), README
(`selects the file in its job-level COMPOSE_FILE`) and two ADR lines. A faithful build therefore fails T0, and T0's rule
sends it back as a design defect. Separately, the Round 3 table says README (3.12) now carries both root `.env`
exceptions, while the dictated README text names only `ACADEMY_SKIP_ROOT_ENV=1`, and 13.1 waives the held key for it.
Rule: The expected output of a check that runs on the changed tree is derived from the design's own dictated text, and
every grep over it lists the new lines the design adds; a change table states what the dictated text says, never more.

### 2026-12-06: Round 3 sweeps by command line and claims ownership; M24 mutates a product file with no restore; reboot "caught by the preflight" (#359, judge_design round 3, operations)
The trap's orphan sweep sends TERM to every process whose command line holds `academy-t359-<R>`, "so it is this run's
own". Measured: `pgrep -f` also matches another Bash tool call's `/bin/zsh -c` wrapper, whose argv is that call's whole
command text, so any agent's concurrent command that mentions the project name is killed; T0 probe (c) has the same
TERM. The preflight prints `pgrep -fl` matches, and a live run's `bounded` perl argv carries the `env -i`
`BETTER_AUTH_SECRET=<hex>` assignments (measured), against the design's "never prints a generated secret". Mutant M24
edits `isolated-stack.sh` but no step makes its backup, flag, restore, `cmp` or bound, and T6 stays "three Bash calls",
while the round-3 table says every file a step restores is listed. The exit-path table says a SIGKILL or reboot is
caught by the next preflight, but that preflight lists only the new run's label, instance and tag: an old run's
containers, volumes, networks and image survive a reboot with no live process, so nothing catches them.
Rule: A sweep that kills by match must match on something only the run's own processes carry (pid, process group,
executable) and print pid and executable only; every mutant that edits a product file gets its own bounded call and the
same backup, flag and restore rule; a "caught by the next run" claim is checked against what that run actually lists.

### 2026-12-06: Dictated a CI step whose plain `run:` scalar holds `: `, so ci.yml no longer parses (#359)
Design 3.9 dictated `run: docker compose logs --no-color web 2>&1 | grep -F 'web: e2e read hold on'` as a plain
scalar; the coder copied it verbatim. In a plain YAML scalar `: ` (colon, space) starts a mapping, and the single quotes
are not YAML quoting there, so the whole workflow is invalid: `yaml` 2.9.1 throws BLOCK_AS_IMPLICIT_KEY and Ruby Psych
"mapping values are not allowed" at ci.yml:342, while 16d44fd's ci.yml parses. GitHub refuses an invalid workflow file,
so every job of the PR, not only e2e, would fail. No local step parsed the file.
Rule: Every dictated CI or compose literal is run through a YAML parser in place before the design is sent; a `run:`
whose command holds `: ` or ` #` uses a block scalar (`run: |`), and the test plan includes parsing every changed
workflow file.

### 2026-12-06: One SIGALRM bound around a row of subTests, and a new decision guarded only at its leaf (#345, judge_design round 1, architecture)
Section 2.8/7.1 put one `time_bound(10)` (a `BaseException`-derived exception) around `HeldLockTest`, whose calls
run in `subTest`s. unittest's `subTest` records any exception with a bare `except:`, `BaseException` included, and
the loop goes on: under M-l1 the first subTest is stopped at 10 s, the second blocks in `flock` with no alarm left
(measured on Python 3.12: the second subTest ran its full sleep after the first one's alarm). M-l1 hangs instead of
going red. Separately, D35 (rotation keeps the dump being restored) got one row on `rotate(keep=)` only; dropping
`restoring=dump_path` in `cli` or keeping `rotate(dir, kind)` in `dump` leaves every row green.
Rule: A one-shot alarm bounds one blocking call, so it sits inside each subTest, never around a loop of them; a new
decision gets a row and a mutant at each link of its wiring (caller to leaf), not only at the leaf function.

### 2026-12-06: T-pg cleanup leaves the postgres image's anonymous volume, and the tree check skips the mutated core files (#345, judge_design round 1, operations)
Section 8.4 starts `docker run -d --name t345pg-<R> postgres:17.6-alpine` and cleans up with `docker rm -f t345pg-<R>`.
The postgres 17 image declares `VOLUME /var/lib/postgresql/data`, so every run creates an anonymous volume, and
`docker rm` without `-v` keeps it; S8 step 9's leftover listing greps volume names for `academy-t345-`, so it can
never see that hash-named volume and still prints the clean "nothing after leftovers:". The #332 T-pg runs and the
8.6 rehearsal each already left one. Separately, 8.2 step 1 snapshots only `git diff --name-only 16d44fd` plus
untracked files, but M-l1 and M-e1 b mutate `lock.py` and `run.py`, which #345 does not change, so the final
`tree-unchanged` check cannot see a mutant left in either file.
Rule: For every container a procedure starts, list the volumes its image declares and name them run-unique so the
cleanup and the leftover listing both reach them; a tree-unchanged snapshot covers every file a mutant or guard edits,
not only the task's diff.

### 2026-12-06: Tester commands hard-wrapped inside inline code do not run as written (#345, judge_design round 2, operations)
Section 8 says every block "runs as written", but the commands of 8.2, 8.3 and 8.4-8.5 are inline code wrapped over
several source lines; only 8.1 is fenced. Run literally in zsh at 16d44fd: 8.2 step 1 is a parse error (newline after
`>`), step 2 runs `exit 0` as a command, step 4 runs `scripts docs` as a command. 8.3 call 0/2 breaks before
`> "${P}/mut/<id>.base.log"`: zsh runs that line as NULLCMD `cat`, the suite prints to the terminal, the log stays
empty and `echo "exit $?"` prints cat's 0 for a suite that exited 1, so a baseline reads green and every mutant reads
"survived". The rehearsal of 8.6 ran hand-joined copies, so it did not test the text.
Rule: Every command a tester must run verbatim is a fenced block holding one physical line per shell call, and the
rehearsal runs the text copied from the design file, not a retyped copy.

### 2026-12-05: Redactor design tested rule equality but not the key's absence, and kept a wrong residual (#327 Part 1, judge_design round 1, security)
The design's only property test compared the `indexOf` redactor with a per-byte oracle of the same rule, on keys
without `[` and `]` (excluded without a reason). Nothing asserted the acceptance criterion itself: no form of the key
in the output. A key that re-forms from the marker's bytes (`]x` over `]xx`, `a[r` over `aa[r`, or `k`, a substring
of `[redacted:agent-api-key]`) stays in the output, config allows such keys, and ADR-0013 residual 1 names a
different case ("a key whose text contains the marker"), which #N would ship as implemented.
Rule: For a redaction or filter, test the security property (the secret is absent from the output) as well as
equality with an oracle, and when a generator excludes inputs, write down why and check the residual list covers
them.

### 2026-12-05: Archive stream failure modes left out Docker's container lock (#327, judge_design round 1, operations)
Revision 2 described a stalled or unread `GET /archive` stream (F1, F2, F8, D4 reason 4) only by the capture's
own 503. moby's `containerArchivePath` holds the container's mutex until the archive is fully read or closed, and
inspect, exec create, start, stop and remove of that container take the same mutex. So a stall freezes every other
route on that workspace, which then fails 503 on its own inactivity timeout. Appendix A also syncs files while the
stream is open and dictated "a capture takes no workspace lock".
Rule: For every long-lived Docker response the design keeps open, read the daemon handler for the locks it holds
until the stream closes, and list the other calls that wait on them in the failure modes and in the cost of the
timeout decision.

### 2026-12-05: D4 claimed a stalled archive always errors; Node's req.destroy dumps a complete response (#327, judge_design round 1, architecture)
Revision 2 kept docker-modem's inactivity timer on the `GET /archive` response and stated, in the `getArchive` doc and
Appendix A, that a 30 s stall destroys it with `ECONNRESET` in `error()`. docker-modem's handler is `req.destroy()`,
and Node's `ClientRequest.destroy` calls `res._dump()`: when the daemon has already sent the whole archive, the
response ends cleanly with its buffered bytes discarded (measured: 73,557 of 137,890 bytes, `pipeline` resolved,
`error()` undefined). Both stall rows used a response that never ends, so they could not see it. K3 also claimed
`indexOf` is one search per occurrence, while with two forms each replacement searches the absent form to the end of
the buffer (7.6 s per 64 KiB push for key `\`).
Rule: For a timeout decision, test every state the stream can be in when the timer fires (still sending, fully sent
but unread, ended) and read what the library's timeout handler does to the response; for a complexity claim, measure
the worst input the config accepts.

### 2026-12-06: Residual stated by its mechanics only, not by what it does to grading; slot leak on a rejecting lookup (#164, judge_design round 1, security)
Q1 and F10 describe the R34-18 window (restart/reset decides first, a queued start then runs) as "executes while the
service stops or deletes the container". Under R34-19, a restart's own stop ends a started grader as
`platform-stop: service-stop`, which is uncounted. ADR-0007 rule 3 calls that a free probe of grader material. The
#343 hand-off asked to make a reset-caught run uncounted too, which would widen the same hole. Stepan accepted the
residual without this sentence. Separately, step 3 of the stream handled a null `lookupTarget` but not a rejection,
although `readCourseById` rethrows unexpected errors. That leaks the per-user slot, so "released on every non-200
answer" was false.
Rule: State every accepted race residual by what it lets the learner do to counting and attempt limits (cross-check
rule 3 and R34-19), and never as an open question that would widen it. For a counted resource, list every await
between acquire and release and say what each rejection does.

### 2026-12-06: Stream tests raced the coalescing pump; a mutant row unobservable; log lines with no failing test (#164, judge_design round 1, architecture)
The design made the SSE stream re-read the attempt on coalesced wakes, then wrote S1 as "start a, commit a, ... then
assert the exact event order". The pump's read runs on its own pool connection concurrently with the next writer
call, so `running a` is skipped whenever the commit lands before the snapshot, and the design never told #166 that a
live stream can skip `running` (R34-8 lists it per check). S3's wrapper re-emitted `checkStarted` on every read, which
loops the pump. MS2 ("leaked listener after a null read") claimed S2 red via a read count, but the design's own wake
does not read before the stream exists, so the leak is invisible. And no test made a read reject, so L3/L4, the 503 and
every `expectNoSecretInLog` over stream lines ran on empty input.
Rule: For a test against a concurrent or coalescing mechanism, await each observable before the next act and pin the
coalesced outcome as its own test; for each mutant row, trace through the design's own code path that the observed
signal can actually occur under the mutant; and give every new log line a failing-input test before listing it.

### 2026-12-06: Keepalive stated to find a dead client in one interval and free its slot (#164, judge_design round 1, operations)
Q5 said "a write to a gone client fails within one interval, which ends the stream and frees its slot", and Q6 sized
the per-user bound of 12 on it. `controller.enqueue` only queues and never sees the socket; Next cleans up only on the
response's `close` event. A closed tab closes at once anyway; a silently dropped client closes only when the hop facing
the browser gives up retransmitting (minutes; Linux default about 15). The sentence was headed for a code comment.
Rule: Before claiming how fast a server notices a gone client, trace the write path to the socket (what the stream
call actually observes) and give the detection time per kind of disconnect: closed, reset, silently dropped.

### 2026-12-06: Slot release listed and tested for the error exits only, not for the normal ends (#164, judge_design round 2, security)
Round 2 fixed the round-1 slot leak with an open guard and S8/S9 follow-up opens at `maxStreamsPerUser = 1`, and Q6
says the slot is released "on every end of a 200 stream". But the Q5 not-live exit is written "close after the state",
not "cleanup", and has no row in the lifetime table, and no test checks the release after `end` (sent in `start` or by
the pump) or after that close. A mutant that closes without releasing survives, and a page that reconnects to a
finished run every 2 s would lock its learner out with 429 after 12 connections.
Rule: For a counted resource, the release table and its tests cover every exit, the normal ends first; each exit gets
a follow-up acquire at bound 1 that fails when that one path skips the release.

### 2026-12-06: Stream test plan pinned no SSE header and no keepalive clear (#164, judge_code round 1, operations)
Design 4.x fixed `Cache-Control: no-cache, no-transform` and `text/event-stream`, and cleanup clears the keepalive
interval, but the test plan (7.2) and the mutant table (9) asserted neither. Both mutants survive every unit and
integration test: dropping `no-transform` lets Next's built-in compression (on by default, also in the custom server)
gzip the stream and hold its frames until the body ends (measured: first decoded frame at 1510 ms instead of 9 ms for
a stream that ends at 1500 ms), so live check updates never arrive; dropping `clearInterval` leaks one 15 s interval
and its connection per ended live stream for the life of the process.
Rule: Every header or timer a design calls load-bearing for operation gets an assertion in the test plan and a row in
the mutant table, the same as a counted slot.

### 2026-12-06: I-dl-5 named the log absence check as the killer of an "error text in the record" mutant (#342, judge_design round 1, security)
The test plan said the absence check over formatted lines goes red when the deadline puts error text in its
`deadline-failed` record. The formatter prints only the six known fields and replaces any value outside its slug or
closed set with `?` (`log.ts:138-162`), so no error text can reach a line and the check stays green under that
mutant. The plan asserted only "one record", which sees neither an extra key nor a replaced id.
Rule: Before naming the test that kills a log-content mutant, trace the mutant's value through the formatter to the
asserted string; when a sanitising formatter sits in between, assert the records themselves with an exact `toEqual`.

### 2026-12-06: The startup wiring check was one sentence, not an isolated recipe (#342, judge_design round 1, operations)
Design 5.4 said only "the tester checks it on an isolated compose project (another project name and image tag)"
for the issue's "a stale running attempt is swept at startup". It named no env file (the worktree has no `.env`
and compose refuses without the two secrets, so the nearest file is the owner's root `.env`), no `WEB_PORT`,
`WORKSPACE_SERVICE_IMAGE_TAG` or `WORKSPACE_INSTANCE` (a plain `up --build` retags
`academy-workspace-service:local` and a second service reconciles `wks-local-*`), no service list, no way to seed a
running attempt into an unpublished db, no log command, no teardown and no check that the owner's volume and images
are unchanged. The wiring had no CI guard either, so "sweep call removed" or "sweep after recompute" stayed green.
Rule: A manual compose check in a design is exact commands in the `plans/332-design.md` 8.1 form (vars file,
`--project-name`, `--env-file`, every tag, port and instance explicit, only the services needed, seed through the
project's own db container, teardown and an owner-state check), rehearsed once; and every wiring the issue's
"Done" names also gets a CI step or test that a named mutant turns red.

### 2026-12-06: The deadline's outcome contract contradicted itself (#342, judge_design round 1, architecture)
`DeadlineOutcome` typed `failure` as the `ClassifiedFailure` object while D2, the failure table and I-dl-5/I-dl-6
used `failure: "lock-timeout"`, a string; and the guarantee "`deadline-failed`: nothing committed" was false for the
lost-COMMIT-answer case the same design lists in 3.2 and F7. The ADR amendment for the D1 skip was to be written only
if Stepan accepted it, while the code would ship the skip either way.
Rule: Before handing a design over, check every outcome shape against each place that names it (prose, tables,
test assertions), check every "guarantee" bullet against the failure table row by row, and record an ADR deviation as
a Proposed amendment in the same PR, never conditionally.

### 2026-12-06: A red-set entry named a throw the code does not raise (#342, design fix round 2, self-found)
Round 1's I-dl-1 said the mutant "aggregate over the rows read before T5" turns red because an empty tuple throws and
the outcome becomes `deadline-failed`. `aggregateAttemptStatus` (`rules.ts:192-202`) has no runtime check: the
non-empty tuple is a type only, and `[]` returns `passed`. The test still goes red (the end status is not `error`),
but for a reason the design did not state, so a later edit of that assertion could have dropped the real killer.
Rule: For each mutant in a red set, read the function the mutant reaches and name the observable value it changes;
a type-level guarantee (a non-empty tuple, a branded id) is not a runtime throw.

### 2026-12-06: A Proposed ADR sentence claimed a state is permanent without walking how it is reached (#342, judge_design round 2, architecture)
The `unknown-stored-kind` decision was said to be reached when "a later web image ships fewer kinds" and to leave the
attempt running "until its row is changed by hand", and the 1.8 amendment repeated it. A later image that drops a
kind fails its own CHECK migration before the sweep runs; the reachable case is a rollback to an older image, and
redeploying an image that knows the kind finishes the attempt. The amendment also named R34-14 but not R34-15, which
the deadline's `attempt-unfinishable` departs from. Separately, the startup wiring in `runStartup` was left with no
test or CI step, so a missing one-line call would leave the sweep dead with every test green.
Rule: For each state a design calls permanent, trace how it is reached (migrations, deploys, rollbacks) and what
clears it before writing it into an ADR, and name every ADR requirement the decision departs from. A function that
exists only to be called from an untested entry point needs one CI step or test that fails when the call is missing.

### 2026-12-06: A red-set symptom stopped at our own function and missed the library's runtime check (#342, judge_design round 2, architecture)
After the round 1 self-found entry, I-dl-7 and I-sw-7 still said the mutant "aggregate an empty tuple" leaves the
attempt `passed`. With the empty check removed the core first reaches T5, and drizzle-orm 0.45.4 throws a plain
`Error` on `.values([])` (`pg-core/query-builders/insert.js:31-33`), so the outcome is `deadline-failed` `other` and
the aggregate never runs. The tests still went red, for a reason the design did not state.
Rule: When tracing a mutant to its symptom, follow it through every call it reaches on the way, library calls
included (read the installed version's source), and when a mutant can take two shapes (stop before the library call,
or not), name the symptom of each.

### 2026-12-07: "Logs nothing" with no absence guard, and no mutant for the grading-relevant `hasStarted` (#343, judge_design round 1, security)
Design A section 1 and 6 say the NDJSON client "logs nothing" and that no outcome carries error text. The outcomes are
pinned by `toEqual`, but nothing guards the log half: `lib/workspace/` has no `noConsole` override in biome.json (only
`lib/check-run/**` has one), and no test spies on console. On the malformed-line path the error does carry the data:
V8's `JSON.parse` SyntaxError quotes a slice of the line, i.e. grader stdout that ADR-0010 item 6 keeps out of logs.
Separately, `hasStarted` decides counted vs uncounted (a fault before start is an uncounted `service-unreachable`, the
free-probe rule), yet the 22-row mutant table has no "hasStarted stays false after `started`" row; tests that would
catch it exist (U-cr-cut row 2, U-cr-reset), but no step watches them go red. Both are rules already recorded for
#165 and #273.
Rule: A client that "logs nothing" gets a console/stderr absence assertion on every test row plus a mutant that logs
the caught error on the path where the error quotes untrusted data; every flag that grants an uncounted result gets an
"always says go" mutant with a walked red set.

### 2026-12-07: The language check and diff stat see only commits, and the tester runs before any commit (#343, judge_design round 1, operations)
Design A section 10 fences `git diff --name-only --diff-filter=AM origin/main...HEAD | xargs rg -n '[а-яА-ЯёЁ]'`
and says it passes when rg exits 1. Section 12 commits come after judge_code, so at tester time the new
check-run-client.ts is untracked and the client.ts export uncommitted. Measured in a scratch clone: Cyrillic planted
in both prints nothing and exits 0; with an empty list BSD xargs never runs rg, so exit 0 also means "nothing was
checked". This is the #38 rule again.
Rule: A file-list check covers `git diff --name-only origin/main` (working tree) plus `git ls-files -o
--exclude-standard`, fails closed on an empty list, and is run once on a planted bad untracked file before it goes in.

### 2026-12-07: A mutant claimed red on an ordering whose events arrive on a later tick (#343, judge_design round 1, operations)
Design A 2.3 says settle "resolves before it destroys" so the destroy's `error` and `close` find the call settled, and
C21 ("settle destroys before it resolves") claims red in U-cr-abort rows 2-3 and U-cr-inactivity rows 1-3. Node
22.23.1 emits every event of `req.destroy()` (req `error` ECONNRESET before the response; res `aborted`, `error`
"aborted", `close` after it) on a later tick, and a promise resolves once anyway. Measured: under the mutant the
outcomes stay `aborted` and `inactivity`. C21 is equivalent and its stated reason would go into a code comment.
Rule: Before a mutant row claims red through event order, run the mutant against the library call and record whether
its events are synchronous; an equivalent mutant goes in the equivalent list with the measured reason.

### 2026-12-07: Mutant rows asserted through a promise that already settled, and a "never rejects" with no catch placed (#343, judge_design round 1, architecture)
Design A's C19 ("bytes after the end parsed") claims red in U-cr-after-end by the outcome. But a second line parsed
after the first end only calls an idempotent `settle` on a resolved promise, so the outcome cannot change; only an
`onStarted` call after a pre-start end can show the mutant. C17 ("request sent when unconfigured: the server saw a
connection") can never go red, because an unconfigured config has no URL to connect to. Separately, the port contract
says `runCheck` never rejects and an `onStarted` throw "lands in the client's catch". Yet 2.2 puts only `config()` in
"the one try". It names no outcome for a synchronous throw from `new URL` or `http.request`: a secret with a newline
passes the startup check, and Node refuses it as a header value. It also places no catch around the `data` callback,
where `onStarted`, the decoder and `JSON.parse` run.
Rule: For each mutant row, name the observable that changes after the first settle (a callback count, a
listener, a socket), not the settled value. For a "never rejects" contract, name the structure that catches every
synchronous call and every event callback, and give each one an outcome and a row.

### 2026-12-07: A callback that lives for the whole call had its outcome named for one phase only (#343, judge_design round 2, architecture)
Design A rev 2 attaches `req.on("error")` before `req.end()` and keeps it for the whole call, and 2.3 says it "only
calls settle". The only outcome named for it is step 4's "a req error first settles `fault network`", the phase before
the response. Node's client forwards a socket error to the request also after the response (`socketErrorListener`
emits on `socket._httpMessage`; a reset mid-stream reaches `req` before the socket close destroys `res`). So after
`started` the listener's outcome decides `hasStarted`, the grading-relevant flag, and its fault name contradicts F6 and
the S1/S2 rows ("stream-cut or stream-error"). No row makes a `req` error after the 200: U-cr-reset uses a server
`socket.destroy()`, a FIN, and P20 shows only the iterator throwing. A listener written as `fault network, hasStarted:
false` passes every row.
Rule: For every callback that stays attached across phases, name its outcome in each phase it can fire in, with a row
that fires it in each phase and a mutant that hard-codes the first phase's outcome.

### 2026-12-07: A TCP reset after the 200 settles `fault network`, which the design placed only before the response (#343, judge_design round 2, operations)
Design A revision 2 says `network` comes "at once" and before the response (2.2 step 4, F1), and gives `stream-cut` or
`stream-error` for any mid-stream failure (S1/S2 table, F6). Node emits a socket error on `req` (socketErrorListener),
so a reset after the 200 reaches the req error listener first and settles `fault network`. Measured 3/3 before and
after `started` with `res.socket.resetAndDestroy()`. The only reset row, U-cr-reset, destroys the socket. That sends a
FIN and gives `stream-error`, so the req error path's `hasStarted` is never asserted. A mutant hardcoding it false
survives, and a started run cut by a reset would read as uncounted.
Rule: For each callback that can settle, list every state in which its event can fire (before and after the
response), and give each pair a row that asserts the outcome and its counting flag. FIN and RST are separate rows.

### 2026-12-07: A tester pass rule grepped for a vitest line that a green local run never prints (#325)
Design T14 ended with `grep -F 'checks-route.int.test.ts (12 tests)'` on the full workspace int suite log. With
output redirected to a file, vitest 5.0.5 prints per-file lines only for files that failed; a green run prints only
`Test Files  18 passed (18)` and `Tests  126 passed (126)`. The operations judge ran the block on the base: vitest
rc 0, block rc 1. On the finished branch the block would go red on a green suite. The line came from the CI log,
which is a different reporter environment.
Rule: A pass rule's grep pattern is copied from a local run of the same command with the same redirection, never from
a CI log or from memory; if no local run exists yet, the rule uses the summary totals (`Tests  N passed (N)`).

### 2026-12-07: A "wait until the session is active" helper matched every short statement, not the one to kill (#369, judge_design round 1, architecture)
T5 starts `migrateDatabase` and at once polls `pg_stat_activity` for any other session of the database in state
`active`, then terminates it. Before `pg_sleep` the migration session runs set_config, pg_advisory_lock, CREATE SCHEMA,
CREATE TABLE and a select, each briefly `active`; a poll that lands on one kills the session at the connect or lock
stage, so `error.stage` is not `apply` and (by the design's own lock-stage derivation) no line is logged. The test is
flaky by construction. Separately, M4's red reason named the `waitUntil` timeout, but that error is thrown inside the
transaction callback and drizzle replaces it with the failed rollback, so the test goes red on the call count instead.
Rule: A helper that waits for a server state before acting names the exact statement or wait event it waits for
(e.g. `wait_event = 'PgSleep'`), and a mutant's red reason is traced through the error-replacing layers it passes.

### 2026-12-07: Mutant red reasons and the step-3 pass check assumed vitest output that the run never prints (#369, judge_design round 1, operations)
M1 and M8 expected "vitest also prints Uncaught Exception and the run exits 1", but vitest 5.0.5 drops its own
uncaught report whenever a second `uncaughtException` listener exists (init chunk `catchError`: "if there is another
listener, assume that it's handled by user code"), and the design installs exactly that collector; measured: M1 run
red only on the `escaped` assertion, 0 "Errors" lines. Tester step 3 asked to see T1, T2, T5, I8, I8b "listed as
passed", which the default reporter does not do in a non-TTY run (measured: only "Tests 2 passed"); that needs
`--reporter=verbose`.
Rule: Every expected output a tester procedure names (a red reason, a listed test, a summary line) is produced once by
the exact command and setup of the procedure before the design states it.

### 2026-12-07: A mutant on a shared helper named only one red test (#369, judge_design round 2, architecture)
M7 ("log `unknown` regardless of `code`") listed T1 as the only red test, but the design itself made the code
extraction one function shared with the idle logger. Applied there, I8b also goes red, and the tester procedure treats
any extra red test as a finding. The row named neither the mutation site nor the second red test.
Rule: Each mutant row names the exact function or line it changes; if that code is shared, list every test that goes
red through every caller.

### 2026-12-07: R1/R2 residuals built on a stop overtaken in the service's queue (#377, judge_design round 1, security)
The #377 design and its ADR text said a stop or DELETE queued behind a slow `PUT W`, which web gave up on after
120 s, can end a check started after the mark was dropped. The service's one `KeyedMutex` (`services/workspace/src/
lock.ts`, shared at `main.ts:69,111`) runs a workspace's tasks in arrival order, so a queued stop runs before any
later check's exec start, and that check ends `not-started`. The residual, the #343 hand-off and the rejected web
mitigations all rested on an order the code does not allow.
Rule: A residual that depends on two operations racing names the code that lets the later one overtake the earlier
one; read the lock or queue both pass through before calling the order possible.

### 2026-12-07: A repeat-run fence that exits 0 on a failed run and on zero matched tests (#377, judge_design round 1, operations)
Section 9 step 5 repeated I-lock-3 ten times with `cmd || { echo ...; break; }`. `break` returns 0, so the fence
exits 0 after a red run. The vitest call filters by `-t "I-lock-3"`, which exits 0 when no title matches, and the
design never required the titles to carry the row id, so ten vacuous runs would also pass. Both run and confirmed.
Rule: A fence meant to be run mechanically must exit non-zero on every failure it exists to catch: count failures
and end with an explicit test, and when it filters tests by name, require the name in the test plan and assert the
number of tests that passed.

### 2026-12-07: Follow-up for a documented limit fixed only the cases its own text expected to be coded (#368, judge_design round 1, operations)
The design documented that a connection lost inside db.transaction logs failure=other and proposed a follow-up to keep
the original error when Drizzle's rollback fails. The same follow-up text expects the original to be code-less for
immediate shutdown, kill -9 and crash restart, so keeping it changes nothing there, and crash restart (a backend
OOM-killed on the VPS) is the likeliest real outage. Nothing tracked that remainder, and the follow-up did not name #369,
whose checked-out client listener is the only non-message signal of a lost connection. Separately, the planned comment
said every database caller runs in a transaction; start.ts readRunningAttemptId is a plain db.select whose rejection
reaches start-failed.
Rule: A follow-up that owns a documented limit must cover every case the design lists under that limit, or name the
cases it leaves and where they are tracked; and every "every caller" claim in a comment is checked by grep of the
callers' own catch paths, not taken from the research.

### 2026-12-07: Operator-facing text kept a general claim the design's own caller sweep contradicts (#368, judge_design round 2, operations)
The round-2 sweep found that every wired route (check panel reads, check stream open) reads the session first and that
SessionReadError keeps no code, and that a plain select in flight at terminate or fast shutdown keeps 57P01. The PR
paragraph still said "during an outage new work can be told apart from a writer bug", although on today's routes a
sustained outage fails the session read first and logs other; and the doc comment's lead said "work in flight when the
connection is lost logs other", false for runningAttemptId in check-state.ts, which the claim check defended as scoped
by a sentence about work that starts later.
Rule: After a caller sweep, reread every operator-facing sentence (PR text, doc comment lead) against the sweep's
table row by row for today's wired routes, and scope each general claim to the rows it is true for.

### 2026-12-07: Claim check swept "every/never/always" but kept an exclusive "only" that is false (#368, judge_design round 2, architecture)
The doc comment of classifyFailure says "Only the message or the query text "rollback" would tell these apart from a
writer bug". Two cases it lists are not rollbacks (a begin on a dead pooled client carries query "begin"; a plain select
in flight at a crash restart carries its own select), and the wrapper class is a third non-message signal: a code-less
DrizzleQueryError differs from every writer bug class, which U-conn-3 and U-conn-4 themselves build. The design's claim
check listed only "every", "never" and "always" as absolute words, so "only" passed unexamined after round 1 had already
flagged the last comment sentence as too absolute.
Rule: An absolute-word sweep covers "only", "all", "nothing", "no ... can" and unqualified generic subjects too; state
what the function does not read ("its code and constraint do not tell these apart") instead of what nothing else could.

### 2026-12-07: Mutant pass rule used the file's total Duration as the "no hook timeout" check (#385, judge_design round 1, operations)
Section 7 asked the tester to prove that M1 and M6 never reach the 60 s hook timeout by checking that the run's
`Duration` line is under 60 s. `Duration` is the wall time of the whole file, not of one hook. Under M1 the design's
own rows put nine tests behind a 5 s `settleWithin` (I-tx-1 twice), about 50 s of bounded waits plus setup, so the
check sits a few seconds from a false red while no hook timed out; and it would not name which wait hung. A second
claim in the same design said outcome-writer's isolation guard would catch a dropped transaction config, but the
server default is the read committed level the guard requires, so a dropped config passes it.
Rule: Check "no unbounded wait" with the runner's own timeout text (`grep -c 'timed out in' <log>` prints 0 in vitest),
never with a total duration; and before naming an existing guard as coverage, run the mutant in your head against
the guard's actual condition and the server default.

### 2026-12-07: Mutant reason line missed a test helper's own leak on its guard throw (#385, judge_design round 2, architecture)
The round-2 "Reason line" column lists M2 (always plain release) as failing I-tx-1 only with `the pool handed out a
client in transaction status E`, in a few seconds. That message comes from `poisonIdleClient`, which per 5.1 throws
after `pool.connect()` without releasing the client, so the client stays checked out; the `afterEach` close then
waits on it and adds `handle.close() in afterEach did not settle within 5000 ms` (P7) and 5 s. Under the design's own
attribution rule the tester would report that second reason as a finding. The column was derived from the wrapper's
paths only, not from the test helpers' exits.
Rule: When writing a mutant's expected failure output, walk every exit of every test helper the failing test calls
(a throw after a checkout included) and what the `afterEach` then waits on, not only the code under test.

### 2026-12-07: Section 6 kept a doc sentence the change itself falsifies (#387, judge_design round 1, architecture)
Section 6 tells the coder to "keep the first four sentences" of the `releasingTransaction` doc (client.ts:35-40) and
replace only "Nothing is caught...". The block has four sentences in all, and the second one says "this wrapper goes
away with that upgrade" (drizzle 1.0). After #387 the wrapper also turns a lost connection into
TransactionConnectionLostError, which the upgrade does not provide (research 4.D: UNMEASURED whether 1.0 even keeps
the original error, and for kill -9 or socket loss no code exists to keep). The kept sentence would be false on the
day it merges. The design swept the sentences it rewrote, not the ones it kept beside them.
Rule: For every doc block the change touches, reread each sentence that is kept, not only the replaced ones, against
the new behaviour, and count the sentences you tell the coder to keep.

### 2026-12-07: Tester pass rules not shaped to the output they read (#387, judge_design round 1, operations)
Section 7's attribution rule reads the failing assertion with `grep -n -A12 'FAIL .*<id>'`. Built literally in a
scratch clone, 19 of the 45 red entries across the red run and M1-M8 print their code frame 16 to 30 lines after the
FAIL header (a `toEqual` diff or a long rejection dump comes first: I-fin-7 needs 19, I-lost-4 under M3/M7 needs 30),
so the rule shows no assertion for them and the tester must report a false finding or improvise. Step 6's `as` rule
allows only `as const` or "as" inside a comment, yet the design's own titles of U-conn-4 and I-fin-7 contain "as
connection-failure" in a string literal, so the check prints two lines the rule calls findings on a correct change.
Rule: Measure-free pass rules are still written against the real output shape: locate a code frame by its caret line,
not by a fixed line count, and run every grep rule over the design's own dictated titles and comments before handing
it over.

### 2026-12-07: A narrowed condition left two doc texts stating the old one (#387, judge_design round 2, architecture)
Round 2 added an exception to the wrap condition (a callback's own rejection is never wrapped, A8), rewrote the
`releasingTransaction` doc for it, but left the TransactionConnectionLostError doc ("the rejection of db.transaction
when its pool client emitted an error event while the transaction held it") and added a quoted createDb clause
("rejects with TransactionConnectionLostError when the client's connection was lost while it held it") that both
state the round 1 condition alone. Both are false in F16, the case the round was for: the event fires while held and
the call rejects with the callback's 23505 (I-lost-7 asserts it). The classifyFailure draft's "a writer bug in the
callback keeps its own code" had the same gap for a writer bug whose connection is then lost.
Rule: When a revision changes a condition, grep the design for every text that restates that condition (doc
comments, class docs, map comments, PR text) and rewrite each one, not only the doc next to the changed code.

### 2026-12-07: A new exemption made the notice mutant survive; only the flag mutant's test was reworked (#387, judge_design round 2, operations)
Round 2 added A8 (the callback's own rejection is never wrapped) and saw that it would cost M5 its red test, so it
moved I-lost-5's healthy error to a deferred COMMIT. It did not apply the same check to M7: I-lost-4's healthy error is
also the callback's own, so a notice-set flag can no longer wrap it. Built literally, M7 exits rc=0 with 20 passed,
while the table claims I-lost-4 red at `rejects.toBe`. Also, `rejects.toBe(failure)` with `failure` assigned inside
the callback compares against `undefined` and fails on correct code.
Rule: When a change narrows the condition under test, re-walk every mutant row against every test it names, not only
the row the change was made for, and say for each why its test still reaches the narrowed path.

### 2026-12-07: Section 6 rewrote a listener comment on a premise #369's research had already disproved (#387, judge_code round 1, architecture)
Section 6 changed the `logCheckedOutClientErrors` comment from "during a transaction" to "while a client is checked
out (a plain query included) would be an unhandled `error` event", reasoning that "a plain `pool.query` checkout
still has only this one". pg-pool's `query` adds its own `client.once('error', onError)` for the query (pg-pool
3.14.0 index.js:464, documented in plans/369-research.md:25 and plans/369-design.md:121, :135), and `_release`
re-adds the idle listener before anything else (:385). The offered alternative ("without this listener a plain
query's checkout would see an unhandled error event") was false the same way. The same section's sentence 4 ("a
rejection reaches the caller as drizzle's own error") also covers a rejected `pool.connect()`, which is pg-pool's.
Rule: Before a comment claims which listener or which code path is the only one in play, grep the library source and
the earlier designs of the same component for every listener the library itself adds, and check each claimed error
source against every await of the function, the ones before the `try` included.

### 2026-12-07: Closed-set log field tested only with non-slug junk, and the secret called "free text" (#396, judge_design round 1, security)
Section 5 claimed `fault` prints only one of seven fixed strings, but every value the tests feed it outside the set
(`Failed query: LOG-MARKER-Q7X`) has a space and upper case, and every in-set value is slug-shaped. So the mutant
`["fault", "fault", isSlug]` (shape instead of membership) passes U-log-5, U-log-7 and U-log-9, and the closed set is
unproven. The same section said the service secret is "free text" that fails the slug pattern unless slug-shaped,
while the repo generates it with `openssl rand -hex 32` (.env.example:90, README.md:48): 64 lower-case hex characters,
which always pass the id predicate. The real reason the secret cannot print is that the driver never holds it.
Rule: For every closed-set predicate, include a negative value that passes the next-weaker predicate in the same file
(here a slug-shaped non-member such as the attempt UUID) and list "set replaced by shape" as a mutant; before calling a
secret "free text", read how the repo generates it and run that format through every shape predicate.

### 2026-12-07: Claimed a compiler guarantee that strict does not give to a type with undefined (#386, judge_design round 1, architecture)
The design for SessionReadError.code (`readonly code: string | undefined`) says in mutant M1 that deleting
`this.code = code;` also fails `pnpm typecheck` with TS2564, and uses the same "strict checks that the constructor
assigns it" as a reason for D2 and against the non-enumerable alternative. strictPropertyInitialization skips any
property whose type includes `undefined`: the mutant compiles with rc 0 under the repo's tsconfig.base and tsc 7.0.2
(the same class with `readonly code: string` does give TS2564). The section was labelled "all measured", so the
reader had no cue to doubt it. The dictated class comment also said "a session read that fails with a connection code
logs connection-failure", while only the two classifyFailure callers log anything; pages and workspace actions log
nothing of ours.
Rule: Before citing a compiler diagnostic as a guard, compile the mutant with the repo's config and paste the error
line; a field typed `T | undefined` is never checked for assignment. A doc comment states what the class does, and
what its callers do only with the caller named.

### 2026-12-07: Language check dictated with literal dashes next to `git merge-base`, its rg rc read through xargs (#386, judge_design round 1, operations)
Design 8.2's block contains `git merge-base` and an rg pattern with a literal em and en dash. The global
human-text-guard hook matches `git\s+(commit|tag|merge)\b`, which `git merge-base` satisfies, and then refuses the
whole Bash call for the dash characters: the block as dictated never runs (measured). Its pass rule also reads
`xargs rg ...; echo "rg rc=$?"`: macOS xargs turns rg's error exit 2 into 1 (measured with a missing path), so an rg
error passes as "no match", the defect already recorded for #343. The section was not marked measured.
Rule: Run every dictated shell block once through the session's own Bash tool before handing it over; spell
non-ASCII characters in a pattern as escapes (`\x{2014}`), and read rg's exit code from a direct call, never
through xargs.

### 2026-12-07: Language check unrunnable in zsh and red on the design's own ADR-0007 edit (#383, judge_design round 1, architecture)
Section 7.6's block is `files=$(...) && { rg -n '\p{Cyrillic}' $files; test $? -eq 1; }`. In zsh, the shell this
project's sessions run, an unquoted `$files` is not split, so rg gets one argument "a.ts\nb.ts" and exits 2; measured
on two clean files: the block exits 1. Even split, the list holds docs/adr/0007-progress-data-model.md, which the
design itself amends and which already holds 11 lines of Russian UI copy, so rg exits 0 on a correct change. The list
is also taken from `git diff origin/main`, not the merge base. All three were judge lessons of #38 and #343. The
design rehearsed the empty list only.
Rule: Rehearse a language check in zsh on two clean files, on the design's own edited files (an ADR that already holds
Russian copy is checked on its added lines only) and with origin/main moved past the base, before putting it in 7.6.

### 2026-12-07: ADR amendment said "web makes no further write" where the deadline, also web, writes next (#383, judge_design round 1, architecture)
The R34-15 point reads "When web stops a check's stream itself for the run deadline, web makes no further write for
the run, not even the row of an end it had read". The next sentence has the deadline label the check, which is web's
own transaction. And an end web had read is not on a stream web stops: the client settles on the end and destroys
the request itself, so that case (F17) is an abort between the port answer and the commit, which the sentence's
condition does not cover. The other half of the abort rule (a writer call in flight completes, `done` waits for it)
is not in the text, though section 11 says driver comments cite the amendment for the abort rule.
Rule: In contract text name the actor (the run's driver, not "web") for every absolute, check each "no further X"
against every other writer the same paragraph names, and state a rule in full where code comments will cite it.

### 2026-12-07: Scripted port spec checks `signal.aborted` only before an await, then attaches the abort listener (#383, judge_design round 1, operations)
Section 7.1 has the port check `signal.aborted` at entry, run `before`, call `onStarted`, then "await gate raced with
the signal's abort event". An AbortSignal does not fire again for a listener added after the abort. Measured in node
with the spec's shape: with one `await` between the entry check and the listener the abort still lands after it, with
three it lands before, and the gated row returns `timed-out` on a correct driver. Whether I-drv-abort-gated goes red
then depends on how many awaits the coder writes, not on the driver.
Rule: A test double that races a wait with an AbortSignal re-checks `signal.aborted` in the same synchronous step that
adds the listener, and the design says so.

### 2026-12-07: Amendment adds deadline behaviour but leaves the sentences it falsifies unnamed (#383, judge_design round 2, security)
The R34-15 point of the #383 amendment says the deadline's stop closes the check in progress and the service ends its
grader, and that a check whose `started` line the service sent but web had not read is stored uncounted although its
grader started. Two Accepted sentences say the opposite and the amendment neither replaces them nor lists them as
checked: rule 3 fourth bullet (as amended by S199-4) "it stops no grader ... Only an included check whose grader never
started gets `error` with `raw_error` `platform-stop: run-deadline`" (ADR-0007:345-348), and R34-15 "a started check
reaches the deadline without a row only when web's runner itself failed" (:488-489). Rule 3 is the free-probe rule, so
a reader of it is told an invariant the design knowingly breaks.
Rule: For every residual or new behaviour an amendment states, grep the ADR for each sentence it contradicts (the
counting rule and its "only"/"never" sentences first) and name each one as changed in the amendment's header and points.

### 2026-12-07: Additive ADR point made two standing sentences false without replacing them (#383, judge_design round 2, architecture)
The R34-15 point "gains" that stopping the run at the deadline ends the running check's grader, and its residuals
say a deadline can fall inside a check's run. Two Accepted sentences stay in force and now contradict it: rule 3's
fourth bullet as amended by S199-4 ("it stops no grader ..., so a started check it finds without a row has lost its
result to a fault in web's runner", ADR-0007:345-347) and R34-15's "a started check reaches the deadline without a
row only when web's runner itself failed" (:488-489). The amendment's "Checked and unchanged" list named R34-4,
R34-6, R34-19 and ADR-0010 item 14 but not these. A "gains" point does not win over a sentence it contradicts.
Rule: Before an ADR point "gains" a behaviour, grep the ADR for every sentence about the same actor or event
(`grep -n 'deadline' ...`) and replace each one the new text makes false, by quoting it in its own point.

### 2026-12-07: Boundary mutant's red set walked the new rows and G4, not R5 where the announcement frame is lateIndex (#400, judge_design round 1, architecture)
6.3 M4 (LD5f `first > lateIndex` to `>=`) listed G6 as the only red row and checked G4 by hand. R5 ("the first loading
frame at 1001 ms, announced in it") puts 20 previous frames at 0-950 ms and the first loading frame, which already
holds "Главная", at index 20, t 1001; `lateIndex` (first t > 1000) is also 20. Base `20 > 20` is false, the mutant's
`20 >= 20` is true, so R5 gets `["LD3a", "LD5f"]` where it expects `["LD3a"]`. M4 goes red on G6 and R5 (`failed=2`),
and the tester's "no other failed line" rule would stop on a correct build.
Rule: For a mutant that moves a comparison's boundary, compute both operands for every row of the table (not only the
rows the design adds or names) and list each row where they are equal.

### 2026-12-07: Stack procedure cleaned up only on its pass path, and its recovery deleted the coder's backup (#400, judge_design round 1, operations)
7.3 swaps the base checks file into the tree at E8, keeps the coder's file only in DIR/checks.new.ts, and restores it
at E9a. E3, E7 and any failed E4-E8a are a STOP with no teardown or restore stated, so the tester stops with the base
checks and the throttled spec copy in the tree and the stack up. 7.0's recovery for a leftover DIR is "run E11-E12
first", and E12 ends with `rm -rf DIR`: it deletes checks.new.ts (and a mutant's m.bak) without putting it back, so the
coder's uncommitted change is lost and the tree keeps the base file or a mutant.
Rule: Every step that moves a tracked file aside names its restore on every exit (pass, STOP, cut, and the next run's
recovery), and a recovery that removes the run directory restores each backup in it first.

### 2026-12-07: Repro sizing used the research's rate after the rehearsal measured a lower one, and the fallback run was left unwritten (#400, judge_design round 1, operations)
F10 put the base run's LD5e rate at about 20% and P(0 of 40) at about 1e-4. The rehearsal of the same E8b command
measured 2 of 40 (5%), where P(0 of 40) is 0.95^40, about 0.13: roughly one tester run in eight takes the fallback.
That fallback ("rerun once with E2E_HANDOVER_REPETITIONS=10") has no command, no output names apart from base.json and
pw-base, no place relative to E9a (it needs the base checks still swapped in) and no time budget against the 560 s alarm,
in a design that says the tester never improvises.
Rule: Size a repro from the rate the rehearsal of that exact command measured, and write out every fallback run as a
command with its own outputs, its position and its time bound.

### 2026-12-07: #382 amendment's "only when" list and give-up sentence omitted the design's own exits (#382, judge_design round 1, security)
Section 6 rewrote R34-15 to say the unique index blocks a learner until the next restart "only when no call can
finish the attempt (#342) or the deadline gave up (#382)". Two bullets earlier the same amendment says "A write that
never settles keeps the attempt `running` until the next web start", and the design's own F3 and F9 (`crashed`: no
retry, entry kept) and a deadline try that never settles (no connection or statement bound, packages/db/src/client.ts:28)
are further cases. The give-up sentence "the attempt stays `running` until ..." is false when the 20th try's COMMIT
applied with its answer lost, the case D6 handles for every earlier try.
Rule: When an amendment states an exhaustive list ("only when", "stays"), walk every row of the design's own failure
table and state table (including the lost-commit answer on the last try) against it before handing over.

### 2026-12-07: An unbounded wait was designed with no record, and its failure row named a symptom that does not exist (#382, judge_design round 1, operations)
D4 makes the deadline wait for `done` with no bound, and F3 says the operator sees "the hang's own symptom; web
restart". The driver's result and finish writers set no lock_timeout (result.ts, finish.ts: only start.ts,
stale-finish.ts and recompute.ts call set_config('lock_timeout')), so the likely hang is a write waiting on a row lock
held by another session (an idle-in-transaction psql or backend), and nothing in web logs anything while it waits:
the pool logs only errors (packages/db/src/client.ts:106-130). The operator gets no line naming the lesson, and the
row's recovery (restart web) skips the one that works without a restart: end the blocking session, after which the
write completes and the deadline runs.
Rule: Every wait a design leaves unbounded gets a one-time record after a stated delay that names the entity, and its
failure row names the concrete causes (grep the writers for their lock and connection bounds) and the recovery for each.

### 2026-12-07: #382 checked list missed R34-3's "which commits it", and the unit mutant reds rely on a 5 s wait under a 5 s test timeout (#382, judge_design round 1, architecture)
Section 6 says every ADR sentence on the deadline was checked, but R34-3 (ADR-0007:431-434) still says a lost result
"is left to the deadline (R34-15), which commits it as a counted `failed` (`no-result`)". After a give-up the deadline
commits nothing and the next start's sweep labels that check `web-restart`, uncounted; the sentence is neither
replaced nor listed as unchanged. The margin bullet's "requests and writes take under 10 s per check ... is finished
by its driver before its deadline" leaves out the finish transaction, which runs after the last check. The sweep of
enumerating comments skipped log.ts:6 ("the check run writers and the run driver may print") and driver.ts:13-15
("writes only through those writers", "deps reaches both writers"), which launchCheckRun's new arm makes incomplete.
And 8.1's `nextArm` waits 5_000 ms of real time while the unit config has no testTimeout (vitest 5 default 5_000 ms),
so M11's U-rd-8 red is "Test timed out in 5000ms", contradicting 8.1 and section 10's "timed out in = 0" rule.
Rule: grep the ADR for every sentence that promises what the changed actor does ("which commits it"), not only for
the actor's name; and for every real-time wait in a test helper, compare its window with the testTimeout of the config
that runs it before claiming a mutant shows as a value.

### 2026-12-07: #382 give-up text fixed for the 20th try only, while any earlier try's lost commit leaves the same state (#382, judge_design round 2, security)
Round 2 rewrote the give-up sentence to "stays `running` ... unless that last try's commit applied with its answer
lost" (ADR point 3, section 3 note, D7, F2). A try whose COMMIT applied with its answer lost answers `deadline-failed`,
and the next try reads the stored end only if it gets as far as reading the attempt row. When the database dies right
after a commit (the likeliest way an answer is lost) and stays down, every later try fails at connect, the deadline
gives up, and the attempt is finished by try k < 20: the text says `running`. The same holds for the crashed path's
"unless that try committed". The round-1 fix target named the 20th try, and the design copied its scope.
Rule: When a fix concerns a lost commit answer inside a retry loop, state the rule for every try of the loop (any try
may have committed unless a later one read the row), not only the try the finding used as its example.

### 2026-12-07: #382 round 2 ADR text says a log failure stops the deadline while the design swallows it, and M38's red cannot happen (#382, judge_design round 2, architecture)
Section 6's new R34-15 point says "When the live process's log output fails during the deadline, the deadline stops
there with no further try", and the "only while" list and the R34-3 point repeat "the log output failed". The
design's own F9, section 3 (`didRunWithoutThrow` on the wait record) and U-rd-11 row 2 make a sink throw on
`deadline-waiting` swallowed, and the deadline goes on to finish the attempt: the proposed contract contradicts a
designed test. Separately, M38 ("stream wakes the pump on `dropped` before the read") is claimed red in S13, but the
pump's loop runs only while `this.target !== undefined` (stream.ts:177), and target is set only in respond
(stream.ts:236), after a non-null read; S13's read is null, so the mutant pump does nothing and the 404 stands. S12
is unchanged too (dirty stays true, respond pumps as before). The tester would report a survivor.
Rule: When an ADR sentence generalises a failure path ("when X fails, the deadline stops"), check it against every
place the design swallows that failure; and for every stream mutant, walk the guard of the code path it wakes
(here the pump's loop condition) before naming the test that turns red.

### 2026-12-07: #382 round 3 qualified the lost-commit rule with "no later try read the attempt", which a later try can falsify (#382, judge_design round 3, security)
Round 3 wrote that after a give-up or a crash the attempt is `running` "unless a try's commit applied with its answer
lost and no later try read the attempt" (section 3 note, D7, ADR R34-15 retry point, F2, F9). A committed finish is
not undone by a later read, so the qualifier only narrows the "finished" case and the text then claims `running` for a
finished attempt in two reachable paths: (1) crash: try k's commit applied with its answer lost, try k+1 reads the
attempt, finishRunAtDeadline calls closeAttempt (deadline.ts:74-76), a listener throws and the sink throws on
listener-failed (registry.ts:61-81), the try rejects, the deadline ends `crashed`; (2) give-up: try k+1 reads the
finished row inside the transaction (stale-finish.ts:212) and its COMMIT then loses the connection
(TransactionConnectionLostError, 08006, log.ts:111), so it answers `deadline-failed` and the database stays down to
the 20th try. The crash text also leaves out "another writer finished it", which the ADR names for the retry.
Rule: State a lost-commit exception by the fact that decides the row (a try's commit applied, or another writer
finished it), not by what later tries observed; a qualifier about observers needs every path where an observer saw
the row and the chain still did not end on it.

### 2026-12-07: Mutant rows named one red test where the design's other tests assert the same value (#384, judge_design round 1, architecture)
Section 8 named only I-act-one-deps for M11/M12, although W-start compares the start's deps with the launch's deps
(`toBe`) and production startDeps returns a fresh literal per call; only I-act-started for M14-M16, although
I-act-running asserts `launches` length 1 and `runningAttemptId: first.attemptId` and I-act-one-deps the answer's
attemptId; only I-act-throw for M22-M24, although W-start-log asserts the same answer and line. M7's example
(`createCheckRunClient(...)` in actions.ts) reads an export the test's mock factory omits, so the whole file, W1
included, fails at import. 11.2 calls any unnamed red a finding, so each row sends the tester a false finding.
Rule: For each mutant, walk every test in the design that asserts the mutated value (answer, deps identity, log line,
launch count), across files and including the wiring tests, and name them all; check that the mutated code still loads
under the test's mocks.

### 2026-12-07: Dictated header comment gave the server-only reason for an injected dep that has none (#384, judge_design round 1, architecture)
Section 6 had start-entry.ts say the database, service client, driver, course read and line log come from actions.ts
"because they load server-only modules or need console". driver.ts loads neither (type-only client imports); it is
injected so the test can keep handles and see the deps object (D4). Section 1 and D1 say the same.
Rule: A "because" in a comment that covers a list must be true of each item; give a separate reason for any item
injected for another cause.

### 2026-12-07: I-drv-browser-leaves asserted a live count that ignored the harness's own subscriber (#384, judge_design round 1, operations)
Section 7.4 asserted `liveAtDisconnect` 0 and `counting.live` 0 at the end, copied from S4. In the driver file
`startRun` subscribes `collectEvents` on the same registry, and CountingRegistry drops a subscriber only on its own
unsubscribe, so built literally the test is red on correct code: measured 1 before the stream, 2 open, 1 after
abort and 1 at the end. MB1's stated red value (1) was the green value.
Rule: A count assertion carried from another test file lists every subscriber or holder the new file's own harness
adds, and states the value before, during and after, not only the copied absolute.

### 2026-12-07: Stream opener mapped session expiry to 401 only, missing the proxy's redirect (#166, judge_design round 1, security)
The A1 design's opener (section 4.2 O1-O3) treats any 200 as an open stream and expects a lost session as a 401
(C10, F5). apps/web/proxy.ts sends every non-public path without a session cookie, `/api/...` included, a 307 to
`/sign-in`; `fetch` follows it by default and the opener gets 200 `text/html` with `response.redirected` true
(measured with a node probe). An expired cookie the browser dropped thus becomes an "open" stream that ends at once,
a failed try, and after N tries "Не удалось получить результат проверки" instead of the session expiry, and the
sign-in page's HTML is fed to the SSE parser. The design also gave no row for a handler that throws inside the read
loop, so the body reader's cancellation on that exit was unspecified.
Rule: For a client of an authenticated route, read the proxy/middleware in front of it and list every response the
unauthenticated request really gets (redirects followed by fetch included); and give the read loop one exit table
where every exit other than `done` cancels the reader.

### 2026-12-07: Reconnect table left a stale confirm timer, and mutant rows did not follow from the test spec (#166, judge_design round 1, architecture)
Section 4.4 C6 (first connection after `#follow` closes before its confirm window) starts a cycle but does not clear
the confirm timer C1 armed; C7 clears it, C6 does not, and the invariant names only {connection, retry timer}. The
stale timer fires with a cycle open, so C3 emits `running`, ends the cycle and reads with no connection open, and
the retry timer then finds no cycle: the machine sits in `following` with no stream. The mapping for #408 also
claimed the end read's `latestFinishedAttempt` "is the ended run" without any id check (a later run of another tab
can finish before the read answers). In section 10, GM2 (no gap) also makes U-gap-6 red (no text ever waits), MM3
is only red if U-cb-R4 has a failed try before its confirming try (unstated), PM6 is called equivalent although a
comment line with content becomes an event, and protocol.test.ts was sized at 13 lines per case against its named
comparable lib/terminal/protocol.test.ts at 82/4 = 20.5.
Rule: Give every timer its own clear in every row that ends its owner (and name it in the invariant); derive each
mutant's red set from the test's written arrange, not from its title; size each test file with its own named
comparable.

### 2026-12-07: Size estimate 33 percent low and a mutant pass rule that fails on a correct build (#166, judge_design round 1, operations)
The operations judge built the design literally in a scratch copy (copy, protocol, status gap, machine, harness, the
77 ids; lint and tsc clean, all 77 green). Measured size 1944 (production 781, tests 1163) against the estimate 1464
and the hard stop 1650; even with every blank line removed it is 1723. The density method budgeted 13 lines per case
and left out the test-side fakes (fake fetch and body 70 lines, harness 198 against 135). Block M's pass rule compares
the "failed files" column with vitest's `numFailedTestSuites`, which in vitest 5.0.5 counts every failed `describe`
as well as the file (JsonReporter `getSuites`): a red test inside one `describe` gives 2, so all 31 rows read
`IDS FAIL` on a correct build; RUN-1's probe had no `describe`, so P6 was "confirmed" on the one shape that hides it.
Counting `testResults` with status failed, 30 of 31 rows matched exactly; GM2 gave U-gap-1 2 6, not 1 2 4.
Rule: A premise run must use the shape the real files will have (describe blocks, it.each), and a size estimate
must be checked against a measured build of at least one module with its test harness before it is set against a
hard stop.

### 2026-12-07: Closed the stale-timer class for the machine only, and dictated an unchecked "because" (#166 A1, judge_design round 2, architecture)
Round 1's blocker was a timer whose firing finds a state it was not armed for. Round 2 built the timer table for
CheckBarMachine and stated "the machine holds no gap timer, that is StatusTextGap's", so StatusTextGap kept the same
class: T1 flushes when allowed without cancelling an armed timer (in a browser a timer can be due but not yet fired:
throttled hidden tab, long task), T4 then arms a second one, and T5 flushes without re-checking "allowed". The stale
timer sets the re-set text right after the "" of a B9 re-announce, so the #34 bullet "empty, then the text after
CHECK_STATUS_TEXT_GAP_MS" breaks and both stated invariants (one timer, onText at least gapMs apart) are false. Same
round: K16 says an out-of-phase start answer is "older than what is shown", but with P4 (actions answered in order)
an answer that arrives after attach was computed after the 409 that caused the attach, so it is newer.
Rule: When a finding names a class, apply its decision table to every timer of the change, each module included;
and check each dictated "because" against the design's own premises (here P4) before writing it.

### 2026-12-07: Re-checked the rewritten reasons against P4 only, not against every phase they claim to cover (#166 A1, judge_design round 3, architecture)
Round 3 rewrote D7/K7, D10/K16 and K5 to be true under P4, but each new reason is still stated for every phase while
holding in only some. K7 says only the newest read "was issued for the phase the machine is in now"; reads are issued
in `following` (C3, `#follow`) and `ending` (C4), and C6, C8, C9 change the phase without a read, so after #follow,
C6, C3, C6 both pending reads were issued in `following` and the machine is in `reconnecting`. K16/D10 say the
start-table action "would set idle with the attached run's connection open", but an out-of-phase answer also arrives
in `ending`, `stream-failed` and `stream-not-found` (S4a is one), where no connection is open. K5 says the end read
reports the attach-named run "as running or finished", dropping the "or a run that finished after it" that round 1
required for the same read. Separately, 4.4 Helpers and question 6 claim the token makes A1 tolerate a handler called
inside the open call; the token is current then, so a synchronous `end` inside `#follow`'s open runs C4 (end read),
then `#follow` emits `running` and issues an attach read that supersedes the end read: stuck in `ending`.
Rule: For every dictated reason or tolerance claim, list each phase (or call site) it covers and walk the claim in
each, including phases a row reaches without issuing a read and handlers fired re-entrantly inside the machine's own
call.

### 2026-12-07: Dispose and expiry guards tested on two public inputs, not the third (#166 A1, judge_design round 4, security)
Round 4 (R4-5) found that `start()` and `reconnect()` acted after `dispose()` and added a guard, a test (X1f, X1e) and
a mutant (MM26, MM25) for each. `attach()`, the third public input and the one #408 calls from another machine's
async 409 answer (F11), got neither: the Attach table row "session-expired, disposed: nothing" is dictated, but no
test calls `attach()` after `dispose()` or after `#expire()`, and no mutant drops either check. Del5 and T15 claim
"nothing after dispose" with X1d-X1f as evidence. Without the guard, an attach after dispose opens a stream and
reconnect timers on an unmounted page (a server stream slot of the user's 12, statuses to a dead page), and an
attach after expiry opens a stream that is refused 401 and calls `onSessionExpired` a second time. Dispose changes no
phase, so a phase switch alone does not catch it: the same omission the design itself made for `start()` and
`reconnect()` in round 3.
Rule: When a guard is added to one public input for a state (disposed, expired), list every public input of the
class and give each the same guard, its test and its mutant in the same round.

### 2026-12-07: "Nothing after dispose" checked per input, not inside a step that calls the caller back (#166 A1, judge_design round 5, security)
Round 5's table "After dispose and after expiry, by public input" guards every public method and every continuation
at its entry. It does not cover a dispose that arrives inside a step: C6 calls `onStatus(reconnecting)` and then
arms the retry timer, C12 calls `onStatus(reconnecting)` and then opens a connection, and the end read row calls
`onStatus(ended)` and then runs `#follow(Y)`, which opens a stream. If the page disposes the machine from inside
that callback (an unmount flushed synchronously, e.g. through `flushSync`, which the lesson layout already uses),
the rest of the step opens a stream or arms a timer on a disposed machine: a slot of the user's 12 held until the
run ends, a cycle of tries no one can stop, and `onStatus` after `dispose()`. Del5, PF9 and the table claim the
opposite; neither a guard nor a contract asked of #408 ("callbacks never call a machine method synchronously", as
`environment-panel.tsx` defers its own with `queueMicrotask`) states why it cannot happen.
Rule: For a "nothing after X" guarantee, walk every step that calls a callback and then still acts (opens, arms,
emits), and either do the acting before the callback, re-check the guard after it, or state the no-reentry contract
with the caller, with a test or the question that holds it.

### 2026-12-07: Rejection arms left out of the dispose/expiry table, and MM10's set derived from a guessed timer rule (#166 A1, judge_design round 5, architecture)
The round-5 table "After dispose and after expiry, by public input" has one row per continuation, but its start and
read rows are tested only with a resolved answer (X1d, X1h, E1d, E1f). The design itself calls the start's rejection
"the `.catch` path, which runs the same first condition", and the precedent `TerminalMachine.#call` repeats its guard
in both `then` arms, so a coder following it writes a second guard site that no test reaches: a read or start that
rejects after dispose (or a pending end read that rejects after a start answer expired the session in `ending`)
emits `onView` / `onStatus(end-unreadable)` / `start-failed` on a dead or expired machine. Separately, MM10's red
set (R1 R3 R10 R11a) rests on P16, left DERIVED "as I recall it". Measured (vitest 5.0.5): a 0 ms timer armed during
an advance is due 1 ms later (fake-timers' duringTick rule), so it does not fire in the same 1 ms advance and R10 is
green. And R11b is red under MM10 on the design's own premise: the 0 ms retry opens streams[1] 2 s early, so its
outcome timer fails it inside "advance the answer time". The correct set is R1 R3 R11a R11b.
Rule: A guard row covers every arm of a continuation (resolved and rejected) or dictates one function both arms
enter; and a premise a mutant's red set rests on is measured in the round that introduces it, then the set is
re-derived by replaying each test's arrange with the mutated timings, not by naming the step that "looks between".

### 2026-12-07: A dictated comment fails the design's own language block, and MM10's row fails block M (#166 A1, judge_design round 5, operations)
The operations judge built round 5 literally in a scratch clone at 43c07a4 (size 1703 against 1715 DERIVED; T, G
with 60 ids, S, N on all three files green). Block L is red on the literal build: K21, new in round 5, dictates the
comment `checks.md offers "Переподключиться" after a failed cycle, ...` above `RECONNECT_PHASES` in machine.ts,
and block L rejects any Cyrillic in machine.ts (the global rule also makes a Russian comment a review blocker).
With K21 reading "the reconnect action" instead, block L prints LANG OK. Block M for MM10 prints IDS FAIL
(failed R1 R3 R11a R11b, expected R1 R3 R10 R11a): P16 is false (a 0 ms timer armed during an advance is due 1 ms
later, measured), and R11a/R11b time their answer from a retry that MM10 moves 2 s earlier. 49 of 50 mutant rows
matched exactly.
Rule: Run every text a design dictates into a source file through the design's own checks (language, lint) before
handing it over, and mark a mutant row DERIVED-unmeasured only when its premise run is listed as a blocker for the
tester.

### 2026-12-07: Validator rules, a contract row and an acceptance detail with no test that goes red without them (#411, judge_design round 1, architecture)
plans/411-design.md claimed I3 through "4.1 validation", but U-proto-2a..2j pin only status, isCounted, costUsd as a
string, dates and the unknown type. Removing the checks on a non-empty checkId, on `result` being an object, on
attemptId, isFormatError, isBudgetExhausted, details, rawError, a non-finite costUsd (`JSON.parse("1e999")` is
Infinity) or the result's finishedAt keeps all 40 ids green. The O2 row "body null: onClose(ended)" (X13) had no
case, so dropping that branch (getReader on null throws, network instead of ended) survives, and D2's lower-casing of
the Content-Type had no case either.
Rule: For every validation rule, every row of the interface's decision table and every acceptance detail a decision
adds, name the test that goes red without it; a rule with no such test is either given one or removed.

### 2026-12-08: Handed the UI half of a split issue to a neighbour issue whose scope had already been re-split (#410, judge_design round 1, architecture)
plans/410-design.md section 2 and plans/410-comment-408.md give the `visibilitychange` listener, the
`status.isReannounce` to `StatusTextGap` mapping, the e2e "B9 on visibility" and the four #34 UI bullets (all in
#410's own issue body) to "#408's component". At design time #408 was already "pure check bar logic (no React)" and
#416 (created 2026-12-08 04:16Z, before the research) owned the component and page wiring, with "Not here: B9 on
visibility and the re-announce baseline: #410" and "B31 ... on top of #410's re-read input". So the listener, the
flag mapping and the four bullets had no owner, and #416 expected a B31 read input the design defers to a new issue
while telling "#408" to map `no-check-in-next-run` without it. The design also claims "either merge order compiles"
without saying that a #408 merged first cannot read `isReannounce` (TS2339 on the `ended` member), so the mapping
lands in whichever issue comes second, which no issue body names.
Rule: Before moving any scope out of the issue, re-read the current body and comments of every issue the moved
scope lands on (`gh issue view <n>` at design time, plus a search for issues split from it); name the receiving issue
by its current scope, and give each moved item one owner under every merge order.

### 2026-12-08: Stale-answer and other-run rows of the visibility read had no test that goes red (#410, judge_design round 1, security)
The design places the pending-flag reset before the `readSeq` and phase checks so that a superseded or phase-dropped
visibility answer still frees `becameVisible()` ("cleared by the read's answer whatever it is"), but V10, V11 and V12
never call `becameVisible()` again after the dropped answer. Moving the reset below `readSeq` or below the phase check
(the natural place) keeps all 99 tests green while every later re-read of the page is lost. Table 4.4 also covers a
run going only when it is the followed run (V5a-c); a read in SF/NF/EU that finds another run going (a2 started in
another tab) has no row and no test, so following `this.#attemptId` instead of `state.runningAttemptId` (a stream and a
`running` status for the wrong run) survives as well.
Rule: For every placement a design chooses for a reason (before a drop, after a drop), add a mutant that moves it and a
test that goes red; and split every "id Y" row of a decision table into Y equal to and Y different from the held id.

### 2026-12-08: An addendum changed a contract and updated only some of the hand-over texts (#410, judge_code round 1, architecture)
Section 13 of the #410 design added `RefusalReread.kind "nothing-to-run"` and made `{kind: "state"}` mean
"summary 4", and its hand-over list (13.12) updated plans/410-comment-416.md and plans/410-comment-408.md only.
plans/410-416-body-edit.md, the text the orchestrator posts into #416's Scope, still says "B31 from
`start-refused.reread`: `state` -> summary 6/5 or 4 by #408's nothing-to-run rule, `failed` -> summary 4": it never
names the `nothing-to-run` kind, tells #416 to run the rule a second time (which comment-416 item 4 forbids) and does
not mention wiring the required `isNothingToRun` option. #416 would be specified by two texts that disagree.
plans/410-body-edit.md likewise does not name the new required option.
Rule: When an addendum changes a type or a decision, grep every plans/<issue>-*.md hand-over file (comments, body
edits, follow-up issues) for the changed names and list each file in the addendum's hand-over section, updated or
checked unchanged.

### 2026-12-08: Section 13 placed the re-check before every effect of the refusal answer but no test pins the order (#410, judge_code round 1, security)
N4 says the rule runs before this answer changes the phase or the baseline, and the re-check stops the answer after
an attach or dispose made inside the rule. MM101-MM103 only remove the re-check or one disjunct. Moving
`this.#phase = "idle"` between the rule call and the re-check keeps all 123 machine tests green (RF8 asserts on
`h.view()`, the view the inner attach published, not on the machine), yet after an attach inside the rule the machine
sits in `idle` with the a2 stream open and a later `start()` issues a second startCheck. Moving it above the rule (the
round-2 shape) is also green and makes `start()` called inside the rule act, against N4's "only attach and dispose
act". Moving the conditional baseline line above the re-check is green too. Same gap as this issue's design round 1
lesson above.
Rule: For a re-check placed "before this answer acts", add a mutant that moves each effect line (phase, baseline,
publish) above the re-check and above the call, and assert the machine's behaviour after it (a press, the next read's
view), not the last published view.

### 2026-12-08: Hand-over still relies on a #408 export after #408 merged without it (#410, judge_code round 2, architecture)
13.12 and O8 recorded the rebase onto main 9347334 (#417 = #408 merged) but did not re-check the premise the
hand-over rests on: main's `apps/web/lib/check-bar/status-line.ts:112` keeps `isNothingToRun` module-private and
exports no nothing-to-run summary text, yet plans/410-416-body-edit.md and plans/410-comment-416.md item 5 tell #416
to "pass #408's exported isNothingToRun", and plans/410-comment-408.md asks a closed issue for the export. The doc on
`statusLineChange` (status-line.ts:175-177, "a re-read the machine does not make (#410)"), which comment-408 itself
flagged as going stale, is on main and becomes false the moment #410 merges; no text gives it an owner.
Rule: After a rebase onto a merged dependency, re-check every hand-over sentence that names that dependency's code
against main (`git grep` the export, the doc) and move each unmet ask to the issue that will now do it.

### 2026-12-08: A "shape only" change dropped a dispose guard that a callback-made dispose needs, and test claims overstated (#408, judge_design round 1, architecture)
plans/408-design.md D15 dropped comment 1's T5 disjunct "disposed" as an equivalent mutant, arguing that T6 nulls
`pending` and T1 refuses after dispose. That holds only for dispose called from outside. `onText` runs inside
`#write`, and in T4 `#flush` sets `pending` and arms a timer after `#write("")` returns: an `onText` that disposes
(an unmount flushed synchronously) leaves a live timer and a waiting text, and the timer later calls `onText` with
the re-announced text after dispose. Measured on the literal build: texts `["A", "", "A-after-dispose"]`, one live
timer after dispose. Comment 1's invariant "nothing after dispose()" breaks; the `onText` doc forbids only a throw.
This is the same class as judge lesson 2026-12-07 (#166 A1, dispose from inside a callback). Also: the 20 display
rows are titled by id only (`it.each(...)("$id", ...)`), against the rule that a test name says the behaviour;
section 8.1 says U-gap-1..8 are "unchanged in arrange and expectations" while U-gap-1, 2, 7 and 8 drop
intermediate assertions comment 1 lists; section 5.2 says the invariants are tested "over the whole input space"
while the seeded property samples 927 of the 7776 inputs.
Rule: Before calling a state-machine change behaviour-preserving, replay every callback the class makes with a
re-entrant call of each public method (dispose first) and check every invariant after it; and every claim a
design makes about its tests (unchanged from a source, whole space covered, names) is checked against the
dictated test code before it is written.

### 2026-12-08: Size, noConsole and mutant blocks read HEAD and the stale local `main` while the change is uncommitted (#408, judge_design round 1, operations)
Section 11 block S is `git diff --numstat main...HEAD` in the task worktree, and section 12's coder stop line is keyed
on it. The worktree's local `main` is c1dc240, behind origin/main 191bfac: measured now, before any code, it sums 72356
lines over 572 files. It also counts only commits, and the commits come after judge_code, so at coder and tester time
it would read the change as 0 even against the right base. Blocks N and M copy `git archive HEAD`, which at coder and
tester time holds none of the change: measured on a scratch tree in that state, block N prints "No fixes applied",
rc=0 (old biome.json, a probe-only status-line.ts), so the guard looks green without testing the widening, and block M's
archive has no status-gap.ts, so the script stops at GM1 on FileNotFoundError. The design's own numbers came from a
scratch build where the files were written directly, so none of this showed. This is the #258, #320, #341 and #343
rule again.
Rule: Every check the coder or tester runs takes the working tree (`git diff --shortstat --merge-base origin/main` with
untracked files added via `git add -N` in a copy, or an archive of the base plus the changed and untracked files
copied in), names its base by SHA or `origin/main`, and is run once in the coder state before it goes in the design.

### 2026-12-08: Round 2 restored comment 1's assertions but still dropped one, and left a failure row the reorder made false (#408, judge_design round 2, architecture)
Comment 1's U-gap-7 reads "`fireDue()` at 200: still `[A, ""]`, `liveTimers()` 1; at 349 `fireDue()`: same". The
round-2 test asserts only the texts at 349 (`beforeGap`), while section 8.1 says the test holds "`[A, ""]` and 1 live
timer after the stale `fireDue`, the same at 349". That is round 1's A3 again, after a stated line-by-line check. Also,
D15 moved `shown` and `lastSetAt` before `onText`, but failure row F1 still says a throwing `onText` leaves
"`shown`/`lastSetAt` not updated": after the reorder they are updated and the live region is what lags.
Rule: After a fix, diff the dictated tests against the source spec assertion by assertion (a "same" carries every value
of the clause before it), and re-read every table row (failure modes, comment walk) whose subject the fix touched.

### 2026-12-08: A new region between the lesson pane and the handle emptied an existing e2e guard, and the binder had no red test (#416, judge_design round 1, architecture)
The design put the check bar after the lesson pane in DOM order and fixed E-tooltip for it, but only renamed the helper
in "E-layout cascade". That test focuses the lesson pane's last control at 375 px and asserts the next Tab lands neither
on the separator nor in the hidden environment pane. With the bar in between, that Tab always lands on "Проверить", so the
guard passes even if the hidden pane became reachable again. Separately, check-bar.tsx (the server actions and the
stream opener bound to courseId and lessonId, memoised so the panel's effect does not re-mount the machine) had no test
and was left out of the "Not mutated, with the reason" list; no e2e presses "Проверить" before #420, so a swapped argument
or a dropped useMemo ships green.
Rule: When a change inserts an element into a focus or DOM order, re-read every existing test that starts from the
element before the insertion point and check its assertion can still go red; and every new product module gets a test
that goes red when it is wrong, or a written reason in the not-mutated list.

### 2026-12-08: The announcer recorder's own property had no mutant, and its dictated comment claimed more than it samples (#337, judge_design round 1, architecture)
K3 justified 13 lines of `recordAnnouncements` by "a wrong text that a later one replaces still fails the walk", and the
dictated comment says it "keeps every text the announcer shows". No mutant in section 6 shows that property: E-M1, E-M2
and E-M3 all leave a wrong or missing last value, so a last-value poll would go red on each of them as well. The
comment is also an absolute that section 4 qualifies: the recorder samples once per frame, drops "" and merges equal
consecutive texts.
Rule: When a design buys a guard property with extra code, the mutant table holds one run where only that property is
broken (here a transient wrong text between correct ones) and the simpler guard would stay green; every dictated
comment states the property as sampled, not as "every".

### 2026-12-08: A pgrep busy check that matches the shell running it (#337, judge_design round 1, operations)
Block E and run M start with `pgrep -fl 'isolated-stack\.sh' | grep -w t32 && { echo "T32 BUSY ..."; exit 0; }`. Run
as one Bash tool call, the shell's own argv holds the whole block, including the later `isolated-stack.sh t32 --e2e`
line, so the check matches itself: measured, it printed "T32 BUSY: e2e skipped" and exited 0 with no other run. The
e2e would never run and the step would report success. Block U also still lacked the workspace deps build that the
orchestrator's rehearsal (section 13) found, so its typecheck exits 1 as written.
Rule: A process-match guard in a procedure is anchored to the target's own argv (`^bash [^ ]*script t32( |$)`) and
run once with no target running; a busy slot stops the step with a non-zero exit, never "skipped" with 0; a fix
found in a rehearsal goes into the procedure literal, not only into a note beside it.

### 2026-12-08: Rerun paths of blocks E and M reuse fixed clone dirs, and MU's FILE-FAIL hides a failed file (#337, judge_design round 2, operations)
Round 2 told the tester to "rerun block E" after a T32 STOP or a BASE FAIL and to "rerun run M" after a STOP, but both
blocks clone into the fixed `$X/e` and `$X/m`, so every rerun ends at `fatal: destination path ... already exists`
(rc 128, measured). Run M's gate `[ -d "$X/e" ]` also passes after a stopped or red base. In block MU, mutants.py counts
a failed file only when it holds no assertion result; a `beforeAll` timeout leaves its tests "skipped", so the file
prints FILE-FAIL 0 (measured with vitest's JSON; the rehearsal's own BASE.json has fragment-scan.test.ts failed).
Rule: Every "rerun" a procedure prints is walked once as a second run of the same literal, each attempt gets a new
mktemp dir, a later block gates on a marker the earlier block writes only on success, and a "file failed" count reads
the file status, never the absence of assertion results.

### 2026-12-08: Rerun conditions of UR, MU, E and M stayed prose while the blocks claim every check is enforced (#337, judge_design round 3, operations)
Round 3 added block UR "only when fragment-scan's hook timeout is the only failure", but UR never reads unit-1.log:
with a fabricated log holding a failed #337 row it reran and wrote `u-green` (stubbed pnpm, rc 0), and three UR runs
in a row on one attempt ended green on the third. Block U's own text allows "a rerun after any stop", UNIT FAIL
included. MU's "once more, a second hit is not rerun" is unchecked too, and block E passes (`BASE GREEN`) with no
`u-green` and on files that differ from the ones block U checked, the very chain the markers were added for.
Rule: Every "rerun only when" and "do not rerun" a procedure states is a check in the block that reruns, read from the
earlier attempt's own log, and every later block gates on the previous block's marker and compares its inputs.

### 2026-12-08: The no-rerun rule moved up one level: block U itself restarts with no check (#337, judge_design round 4, operations)
Round 4 nested MU, E and M under their parent attempt and made each refuse a second run there, but the only way to a
new parent, block U, still runs on any call. Section 7's "a new attempt is made only after the coder changed F1 or
F2, or on the orchestrator's instruction" is prose: after a BASE NOT GREEN (the fragment-scan load timeout section 16
just hit) or a BASE FAIL, block U on the same files makes a new u-green and MU or E runs again, so U plus MU or U plus
E can be cycled until green, the exact pattern option (b) was chosen to stop.
Rule: When a design blocks reruns per parent, the block that creates the parent checks its own restart condition too
(same input as an earlier attempt, refused unless an explicit instruction file is consumed).

### 2026-12-08: A React-internals claim cited the test runtime as the app's, and a status comment said "unannounced" for a case the design announces (#419, judge_design round 1, architecture)
The focus fallback rests on "React detaches a host node's ref before removing it". The design and the keepFocusInBar
comment cite node_modules react-dom 19.3.1 and say CB25a-d go red on a React upgrade. The App Router ships Next's
vendored React (next/dist/compiled/react-dom, 19.3.0-canary in next 16.4.5; next docs index.md:44 "React canary
releases built-in"); vitest resolves node_modules react-dom. The behaviour holds in both today, but a Next upgrade that
changes the vendored React passes every unit test. Separately, the machine's `restored` member is commented
"unannounced", while design section 7 and CB39b show the nothing-to-run case setting a new non-empty text in the live
region, which is announced.
Rule: A claim about framework internals names the copy the shipped app runs (for Next App Router: next/dist/compiled/
react*) and the copy the tests run, and a guard is credited only for the copy it executes; a comment about announcing
states every case the design's own table lists.

### 2026-12-08: A hand-over's example step cannot exercise the mechanism, and a "every other case" comment missed a case (#419, judge_design round 2, architecture)
plans/419-comment-420.md asks #420's e2e to "focus \"К окружению\", then start the environment" and assert focus on
"Проверить". On main "К окружению" shows only while the environment is not running (status-line.ts:234, :250), and
the tab starts it only through the environment's own status action, which takes focus (a click focuses the button;
toEnvironment focuses `[data-status-action]`). So at the removal focus is no longer on "К окружению": the step either
fails or tests nothing. Separately, `firstReadLine`'s doc and design section 1 say "every other first read reports a
status that sets the line", but after B28 a press answered `started` follows with a null state and issues an attach
read (machine.ts #follow); that first successful read publishes the view only, in phase following. The behaviour is
right (the `running` status set the line), the sentence is not.
Rule: An example step handed to another task is traced on main through every handler it fires, including where each
one moves focus; an "every other case" sentence is checked against every read purpose the machine issues, not only
the ones the table lists.

### 2026-12-08: Interim stand-ins named as questions, not classified under ADR-0006; neighbour overlap listed by one file (#409, judge_design round 1, architecture)
The design ships the Проверки tab badge as the app Spinner (Loader2Icon, size-4, currentColor) where the design system
draws `status-icon` running (1.25rem ring, --info; components.html:265, proto.css:333-336), and a panel with only its
heading, a state no prototype state draws. D7/D8 and Q2/Q3 ask Stepan "ship?" but never say whether each is a "Design
deviation" for the PR body (ADR-0006 item 5 needs one listed with a follow-up DESIGN issue; #424 is a dev issue), nor how
the tester marks the lesson ACs this PR leaves to #424/#425, so judge_code has no rule to check (the #150 entry again).
The #419 hand-over said only check-bar-panel.tsx is shared, while #419's own design also edits status-line.ts and both
test builders and rewrites the exact line H4 anchors on. The visible badge had no test: only the accessible name was
asserted, so an always-shown spinner passes.
Rule: Every interim stand-in for a drawn component or state is classified in the design as a Design deviation or not,
with its follow-up issue and the per-AC tester marking; a neighbour overlap is listed from the neighbour's own design
file list, file by file; a visible state signal gets its own assertion next to the accessible-name one.

### 2026-12-08: Mutant red sets derived from the guarded test only; E8 declared base-red; an append the applier cannot do (#409, judge_design round 1, operations)
Measured on a literal build: M5 (`>= 0`) also reds V-hcc-2 (an uncounted check is marked too), M12 (guard dropped) also
reds CT-open-4 (the rerender re-registers the callback), M15 (always running) also reds CT-open-1, LT-5 and PG2 (they
find the tab by its plain name). Each expected set listed the test written for the mutant, not every test whose
assertion the mutated value reaches. Section 7 asked the tester to show E8 base-red, but on main `?tab=checks` already
falls back to theory on an M0 lesson with no checks tab and no AC103 line: E8 passed 18/18 against a base image. H16
put E8 in a free-text "Append at the end" step inside hunks.md, whose header promises only OLD/NEW pairs, so the
orchestrator's literal build had no E8 and its typecheck, lint and size (831) did not cover it. Section 8 also justified
leaving copy.ts unmutated with "a wrong string reds PG/E tests by name", but every unit and e2e test reads the same
constant, so nothing pins the new copy.
Rule: An expected red set lists every test that reads the mutated value (grep the value's readers, including tests that
look a control up by name); a base-red claim is checked against main's behaviour for that exact URL and fixture; every
reference edit is an OLD/NEW pair or a whole file; a "covered elsewhere" reason names the test that would fail.

### 2026-12-08: A dictated comment turned the #387 "pg emits error when ..." into "only when", which pg's source contradicts (#395, judge_design round 1, architecture)
wrapLostStatementRejections' doc says pg emits `error` "only when the socket closes or fails or the server sends an
error outside a query", and builds the identity argument on that "only". pg 8.23.1 client.js:445-529 also emits it
(through `_handleErrorEvent`) for any unexpected backend message with no active query (rowDescription, dataRow,
commandComplete, parseComplete, copyData, ...). The #387 sentence said "when", which is not exclusive; adding "only"
made it false. The `as` comment likewise says "each overload's contract still holds" while the design's own C2 says
pg-pool never honoured the Submittable overload.
Rule: Before writing "only", "never" or "every" in a comment about a library, grep the library for every call site of
the thing claimed (here every `_handleErrorEvent` / `emit('error')` in pg's client.js) and list them in the claim check.

### 2026-12-08: StatementConnectionLostError's doc names causes that cannot reach a pool.query statement (#395, judge_code round 1, architecture)
The errors.ts doc and the FAILURE_BY_CODE comment dictated by the design say the class covers a client that became
unusable because "the server ended the session or sent a message pg did not expect", and pair 57P05/25P03 with the
plain-statement holder. pg-pool's `query` adds `onError` and dispatches in one synchronous step, and pg keeps
`_activeQuery` set until the statement's callback runs, so a server ErrorResponse or an unexpected message during the
hold goes to the statement (client.js:426-441, the `activeQuery == null` guards :444-529); only a socket close or
socket error is emitted there. I-stmt-2 (terminate stays 57P01) already showed it. F15, F21 and R2 rest on the same
premise.
Rule: For a comment that says which events reach a given holder, check each event against that holder's own window
(is a query active for the whole hold?), not against the library's list of emit sites.

### 2026-12-08: Mutant procedure written without a run: baseline cannot pass and the pass rule compares a scoped run to the full suite (#367, judge_design round 1, operations)
Section 11 step 1 installs offline and runs the unit suite in a fresh `git archive` tree. Measured: 49 of 205 files
fail to load (`@academy/lesson-schema/schema` has no dist), numTotalTests 290 instead of 1134, and numFailedTests is
still 0. Step 5 compares each mutant's numTotalTests with "the baseline" (the whole suite) while capture mutants run
capture.test.ts only, so every scoped mutant fails the rule on correct red sets. Separately, step 5.8 converts only
the write through `storeStep`; the staging file's `open` and `close` are left raw, so under D5 an EACCES from the
store reads as 503 `docker-unavailable` "reading", the misinform X1(b) exists to prevent.
Rule: A procedure the tester runs names every build step a fresh tree needs, records one baseline per scope it runs,
and checks numFailedTestSuites too; and every file system call inside a classified block is named as converted.

### 2026-12-08: The sync-order guard reads readableEnded on a source that ends before the capture reads it (#367, judge_design round 1, architecture)
X3 says the real risk is a sync while archive bytes are unread and that U-cap-sync-order catches it (M25) by recording
`stream.readableEnded` at each sync. Item 24 hands the PassThrough the whole `tarOf` Buffer as one write and ends it.
Node's `read()` schedules `end` once its buffer is empty and ended, whether or not the pipe paused for backpressure, so
the source reports `readableEnded` a tick after the pipeline starts, while the extract still holds all of `<u2>`. Under
M25 the syncs keep the same paths, order and flags, so the mutant survives and the guard cannot fail. In the same table
M15 (one redactor per capture) is called equivalent "because end() empties the carry", but `redactions` is cumulative:
with the per-file add-up of step 5.8, a hoisted redactor counts file 1's redactions again for file 2, and no test has
two kept files with a key.
Rule: Before naming a stream-state flag as a guard's signal, trace when the flag flips for the exact fixture input
(one write or many, buffered where); before calling a mutant equivalent, check every value the mutated object feeds,
counters included, not only the one property the argument is about.

### 2026-12-09: Log lines dictated through a store helper, against log-fields.ts's own rule; count-before-write left unpinned (#367, judge_design round 2, architecture)
Section 5 dictates L2's code as `errnoCode(failure)` (store.ts, a plain `Reflect.get` with no catch) and leaves L3's
`code <CODE|->` to the coder. The failure is an extract error that is not one of our classes, and log-fields.ts:1-4
says such a field reaches a log line only through its non-throwing functions; every other log site uses
`errorCode(error) ?? "-"` (terminal/session.ts:149). The coder would ship a false header comment, the #121 case. The
same revision's sweeps S1-S4 list every ordering guard except the one rule 9 and D4 are about: a chunk is counted and
refused before it is written. Writing first and refusing after passes every test, while R8 hands "at most 128 MiB
written" to ADR text.
Rule: Read log-fields.ts's header before dictating any log field taken from a thrown value, and use its functions. For
every "X before Y" a design states as a decision, name the test that fails when Y comes first, or list it as untested.

### 2026-12-14: A condition on the check's state was written as a condition on the displayed word (#424, judge_design round 1, architecture)
Section 4.3 shows "Осталась 1 попытка" when "not D3, not D4; attemptLimit - failedCount is 1" and cites checks.md:223.
That line says "while M - N = 1 and the check is neither passed nor closed". D1/D2 (queued, running) match before D3/D4,
so a check that failed 9 of 10, then passed, and is re-run (S1 re-runs passed command checks) would warn about a last
attempt it can no longer spend. rules.ts `lastAttemptCount` has the `!hasPassed && !isClosed` test. The only test row of
a passed check in a run (CR-5) had no limit, so no row and no mutant could show it.
Rule: When a decision table is first-match-wins, write each item's condition in the source's own terms (the fact
`hasPassed`, not "row D4 did not match"), and add a row where an earlier match hides that fact.

### 2026-12-14: "Uncounted, so it passed before" was inferred from one of the branches that leave a result uncounted (#424, judge_design round 2, security)
Section 4.2 fact 3 shows "Пройдено" for an uncounted `failed` result that is no format error, because "rules.ts:368-369
leaves such a failure uncounted only when the check passed before it". The branch just above (rules.ts:363-366, ADR-0007
rule 2(c)) also lists a result uncounted when its check id or kind is no longer the lesson's. The stream carries that
result with the same fields, so after a course edit an old page claims a pass that never happened. Stepan was asked Q1
with the same false "only".
Rule: Before inferring a cause from a flag, list every assignment of that flag in the code and every clause of its ADR
rule; if two causes give the same fields, the flag proves neither, and a question to Stepan names all of them.

### 2026-12-14: A mutant that drops one of several OR-ed facts was given a killer row where another fact also holds (#424, judge_design round 2, operations)
"The check has passed" is true by the read's `hasPassed`, by a `passed` result, or by an uncounted failure. M30 drops
`hasPassed` from the last-attempt item and names CR-5 as the killer, but CR-5's latest result is the pass itself, so the
second fact still hides the item: the build ran the mutant and all 65 tests stayed green. Every other row with
`hasPassed` has no limit. The state of round 1's B1 (a passed check, 9 of 10, run again) stays untested when its latest
result is a timeout, a format error or a runner error.
Rule: For a mutant that removes one operand of an OR (or AND), write out every other operand's value in the killer row
and check that the removed one alone decides the result there.

### 2026-12-14: "The server ignores such a result" was read from the rule function, not from the lesson each caller passes it (#424, judge_design round 3, security)
Section 10's accepted residual says nothing is recorded because "the server's progress and counters ignore such a result
(rules.ts:363-366)". That holds for reads, which look the lesson up again. The run's writers evaluate with the lesson parsed
at the start (start.ts:18-23, :151; result.ts:70; finish.ts:113), where the check is still current, so the same result can
store the sticky `completed` or a `check_closures` row. Section 4.2 likewise says only a streamed result can mislead, but a
read's `runningAttempt` carries the same uncounted results (check-state.ts:139-166) and the machine merges them into the rows.
Rule: Before writing what "the server" does with a value, list every caller of the rule function and which version of its
input each one passes; state the claim per caller (read, writer), and per field of a read, not for the function.

### 2026-12-09: D6 "iteration preferred" assumed the entry iterator rejects with the source's error (#367, judge_code round 1, architecture)
X2 and D6 say the error that left the iteration is "the same object as the source's first error" (P2), and prefer it
over the pipeline's. P2 was measured only with the entry's iterator already running. streamx registers an iterator's
`error` listener when the iterator is created (streamx index.js:914) and emits `error` once in afterDestroy (:572); an
entry destroyed before `for await (const chunk of entry)` starts (while the capture awaits the staging `open`) rejects
its iterator with the placeholder `StreamError` STREAM_DESTROYED (:953-954), not with the error tar-stream passed it
(extract.js:312). The coder hit this as departure 1 (truncated mid-entry logs `kind StreamError`). The same window turns
a Docker ECONNRESET or ArchiveInactiveError during a kept file's open into 502 `docker-response-invalid` with L4, while
the pipeline's rejection, which D6 discards, holds the ECONNRESET (503 by OD1, the design's own timeout table).
Rule: When a design prefers one of two rejections, list every value the preferred one can carry (library placeholders
included), and say which await windows the measuring fixture covered; prefer the rejection that carries the cause.

### 2026-12-08: The pool-exhausted class was derived from pg-pool's queue rule without the idle-client branch (#393, judge_design round 1, operations)
The design split pg-pool's two timeouts into "every client was in use" (POOL_CHECKOUT_TIMEOUT, pool-exhausted) and
"the database did not answer" (08001). pg-pool also takes the queue branch when an idle client exists (index.js:200),
pulses once per call on the next tick, and hands a later waiter to `newClient` with its queue timer still armed
(:164-166, :219-225), so that timer always fires before the connect timer. Measured on a paused Postgres: 1 idle
client and 2 concurrent statements give 1 POOL_CHECKOUT_TIMEOUT with the pool at 1 of 10 and no 08001 line. The
error doc, the log.ts comment and D3/F2 tell the operator the opposite of the cause. The prototype only measured a
cold pool (U10) and a full pool (I-pool-1), never a warm pool against a silent server.
Rule: For a log class that names a cause, measure each library path that can produce its error in the state the
service runs in (a warm pool, not only empty or full) before writing what the class means.

### 2026-12-08: A red-control prediction the stage script cannot print, and a locator rationale the matcher contradicts (#314, judge_design round 1, architecture)
C1 predicted `design-shots stats: expected=19 unexpected=2 skipped=0` in the mutant log. isolated-stack.sh:414-416
runs `playwright test ... && report_ran_every_test`, so when Playwright exits 1 the stats line is never printed; the
prediction could not come true on any run. The design also rejected `page.locator("#next-lesson-heading")` because it
"would pass while the fallback is shown" and dictated a comment saying the role locator is used "because the hidden
S:0 copy is in the DOM". S:0 is `<div hidden>` (display:none), and `toBeVisible` already rejects it; the S:0 hazard is
for presence and text checks (count, toBeAttached, textContent as in #270), not for a visibility wait.
Rule: Before predicting a log line for a red run, read the script's control flow around it (`&&`, `||`, early exit)
for the failing case; and state a locator's hazard together with the matcher it is paired with.

### 2026-12-08: A dictated failure message cited a rule to places that do not state it (#361, judge_design round 1, architecture)
Design 1 dictated the U1 message "a kind once shipped is never removed (ADR-0007 rule 1 as amended by #101, see #307)"
and justified it with "see #307 points at the issue that states the only-grows rule". Rule 1 on main (ADR-0007:309-313)
says a check is counted iff its kind is in the set; it never says the set only grows. Issue #307's body and comments do
not say it either: the sentence exists only as P307-4 in open PR #360. A developer who hits the red test and follows
both citations finds no such rule.
Rule: For every citation in a dictated message or comment, open the cited text and quote the sentence that carries the
claim; if none exists at that place, cite what the place does say and name where the claim really lives.

### 2026-12-09: A containment failure mode was mitigated by test rows that hold none of its inputs (#432, judge_design round 1, security)
Design F1 named the attemptId path escape (`/`, `.`, `..` joined into the store path, capture.ts:313-315) and gave
"rows a, b; mutant B5" as its mitigation. Row a is the uppercase UUID, row b one character short, row m `x`: no row
holds `/` or `..`. Fastify decodes `%2F` into the param (measured: `<uuid>%2F..%2F..%2F..` joins to `/`), and a
mutant that drops `^` or `$` from ATTEMPT_ID stays green on every row, so the only path guard of the capture had no
test that could see its anchors go.
Rule: For a failure mode the design names, at least one test row carries that failure's own input (here a decoded
`/` and `..`, and a valid id with a prefix or suffix), and every anchor or bound of the guarding pattern has a
mutant whose red set is that row.

### 2026-12-14: A size cap and a whole-call timeout were tested only with answers that a late cap and an idle timer also pass (#344, judge_design round 1, security)
Section 4 says the capture answer's body is "collected up to the cap", then in "Per phase" judges the cap "after a
complete 200", which lets web buffer an endless body for 120 s. The only cap row sends a body that ends, so a client that
checks the size after the last byte passes it. Both timeout rows are silent servers, so a client with an inactivity
timer instead of the whole-try signal passes them, and a service that drips bytes holds the call without end.
Rule: For each size or time bound on an untrusted peer, add a row where the peer never finishes: an over-cap body left
open (the fault must come before the timeout) and a drip faster than the timeout (the timeout must still come).

### 2026-12-09: Mutant red sets listed the row written for the mutant, not every row its input reaches (#432, judge_design round 1, architecture)
B1 (the `existing` check off) listed U-route-capture-existing and U-cap-existing, but part A's own report
(plans/367-test-report.md:975) had measured the same mutant red on U-cap-existing [directory, symlink, file] and
U-cap-commit-error [user directory sync] (the retry streams again and the rename fails), and I-tr-capture's second POST
also reds. B2 (round trip off) listed rows g, h only, while U-route-capture-400-no-source sends the same Feb 30 on a
present root and turns 200 `captured`. The design stated the rule "every test the mutated value reaches" and did not
apply it; the tester's exact-match rule would have reported both on correct code.
Rule: For each mutant, grep every test (unit and integration, part A's included) for the input the mutant changes
(the anchor's value and every fixture that sends it), copy an earlier measured red set when the mutant already ran,
and fix every row's input that the mutants depend on (here each capture row's `since`).

### 2026-12-09: Mutant pass rule, language check and a lock sentence copied without part A's measured corrections (#432, judge_design round 1, operations)
Section 13 required `numFailedTestSuites` 0 for every mutant run, though part A measured 2 per red file (vitest counts
a failed describe and its file) and its design carried the counting rule; every red mutant would have failed the rule.
B12 and B13 have reds in both the unit and the integration scope but were assigned to one scope. The language check ran
`rg` over whole changed files, and ADR-0010 and ADR-0007 already hold Russian UI copy, so a correct change fails. The new
ADR-0010 item 8 sentence put "up to 11 s after the capture closed the stream" on every capture, but both measurements
closed the stream early; a full read released the lock in 0.03-0.07 s (measured on Docker Desktop 29.9.2).
Rule: Copy the test procedure from the last measured run of the same component (suite counts, scopes per mutant), check
added lines only against the merge base, and scope every measured number to the condition it was measured under.

### 2026-12-09: A judge's suggested wording adopted as a converse claim (#432, judge_design round 2, architecture)
The new ADR-0010 item 8 text says the lock waited up to 11 s "after a client closed the stream before Docker sent the
whole archive (as a capture does when it is refused or fails)". A capture whose commit or no-sessions `rm` fails has
read the stream to its end (capture.ts:428-439), and one whose inspect or archive request fails has no stream, so the
parenthetical is false for them; the design's own F8 states the right direction (early close only on a refusal or a
failure, not every failure closes early).
Rule: When a fix scopes a claim to a condition, check the direction: "X happens only when A" is not "A always does X";
walk every failure path of A before writing an "as ... does when" clause.

### 2026-12-09: Residual 11 kept "(not measured)" for a parent-link case the cited research had measured (#432, judge_design round 2, operations)
Round 2 pinned the measured `projects` symlink case but wrote "A link at `~/.claude` ... can get another tree (not
measured)" in ADR-0013 residual 11, D9 and Q5. plans/367-research.md:131-133, the lines cited for the other case, had
measured a link at a parent of the archived path: Docker follows it and sends the target's tree with its owners
(re-measured on Docker Desktop 29.9.2, running and stopped). The ADR presented a measured behaviour as hypothetical.
Rule: Before labelling a case "not measured", read every line of the cited measurement for that case, and state a
measured behaviour as measured, with its condition.

### 2026-12-09: Residual 11's "no-sessions when the target has no projects" missed a link to a file (#432, judge_design round 3, security)
Round 2 rewrote ADR-0013 residual 11 (and D9, Q5, the 9.8 row) to say that a link at `~/.claude` gives the target's
`projects` tree "or answers `no-sessions` when the target has no `projects`". Docker answers 404 only when a component
is missing (a dangling link, a directory without `projects`). A link to a regular file (`~/.claude -> /etc/hostname`)
makes Docker answer 500 `lstat .../projects: not a directory`, on a running and a stopped container (measured, Docker
Desktop 29.9.2), which `call()` classifies as `DockerApiError` 500 and the route answers 502 `docker-error`. The text
came from a judge's suggested fix and was adopted without walking the target's kinds.
Rule: When a doc sentence maps an input the learner controls to an answer, enumerate every kind that input can take
(directory with and without the child, file, dangling link) and trace or measure each to its status before writing
"when ...", including in text a judge suggested.

### 2026-12-14: ADR text turned "still pending after 5 s" into "never settles" and stated the half-open outcome both ways (#376, judge_design round 1, architecture)
Section 3.4 dictates that a driver write on a half-open connection "still never settles, so the attempt stays `running`
until the next web start", one sentence after saying the statement is pending "until web's own TCP gives up, if it ever
does". The probe waited 5 s only. Research section 4 has two cases: a statement sent after the drop is unacknowledged, so
TCP gives up (tcp_retries2, minutes), the write rejects and the deadline goes on; only a statement the server had already
acknowledged waits with no bound. The first bullet also says that for a paused, unreachable or silent client "in web the
transaction rejects with TransactionConnectionLostError", which the half-open residual of the same amendment denies, and
the createDb doc repeats it.
Rule: A probe that stops at N s proves "pending at N s", never "never". For each outcome sentence in an ADR or a doc
comment, walk every case the sentence names against the residual list of the same text before handing it over.

### 2026-12-14: The operator's evidence for a false kill was named from the idle stall, not from the blocked event loop (#376, judge_design round 1, operations)
Sections 2 and 6 (F1, F5, F6) say the kill shows in web's log as `checked-out pool client error (25P03)`. That holds only
when no statement is in flight when the FATAL is read. When the event loop was blocked past the bound and then sends its
next statement or COMMIT, pg gives the 25P03 to that statement and drizzle's failed rollback replaces it. Measured 10 of
10 (5 statement, 5 COMMIT): web's only pool line is `(unknown): Connection terminated unexpectedly`, the rejection is 08006
and its cause chain has no 25P03. That is F6's own case, and the one that would show the 10 s is too low on the 1 CPU VPS.
R2 rehearsed this path and looked at the statement's code and the rejection, not at the log line. The db container's log has
`FATAL:  terminating connection due to idle-in-transaction timeout`, and the design never mentions it.
Rule: For every failure-mode row that says what the operator sees, capture the log of that row's own trigger, not of a
neighbouring one, and name the log (web or db) that tells the cause in every variant.

### 2026-12-14: ADR residual said a capture allocates the whole output; a "no output" grep hits a course page (#439, judge_design round 1, architecture)
Residual 15 was dictated as "the output is at most 1.5 times the input, and a capture allocates it before the output
bound of item 3 refuses it". "It" is the session file's output (up to 96 MiB at the 64 MiB input cap), but capture.ts
redacts, counts and writes one chunk at a time, so only one chunk's output exists before the refusal. The design's own
clause table said "the whole chunk's output"; the sentence lost the chunk. Section 9.5 also expects no output from
`git grep -nE '1-1024|...' -- ':!plans'`, while `course/ai-for-developers/01-spec-driven-development/02-skills/theory.md:34`
holds an unrelated "1-1024", so a correct change fails the step.
Rule: In a sentence about memory, name the unit held at once (chunk, file, total) and resolve every "it" against the
code; run every "no output" grep at base and account for each hit before dictating the expectation.

### 2026-12-14: A caveat about parallel captures was shortened to "a capture's memory", which the data refutes (#439, judge_design round 2, architecture)
The config.ts comment for `AGENT_API_KEY_MIN_LENGTH` was dictated as "That limits the copy's size, not a capture's
memory". For one capture the minimum does lower the memory: peak growth 97-117 MiB at length 1 against 15-17 at 16 on
macOS (host.jsonl:76-79, 102-105), 23-25 against 11-12 in the container (linux.jsonl:76-79, 102-105), because it caps
the replacements per chunk. The evidence only supports the statement about captures in parallel, which sections 1, 2.7,
8 and 10 of the same design make correctly; the comment lost the word "parallel".
Rule: When a caveat is repeated in a shorter form (comment, commit body), keep the scope word that makes it true, and
check the short form against the data row of exactly that scope (one capture, four captures).

### 2026-12-14: The revised config.ts comment denies an effect on one capture's memory that the data shows (#439, judge_design round 2, operations)
The revision dictated "That limits the copy's size, not a capture's memory" for AGENT_API_KEY_MIN_LENGTH. The same
measurements show one capture's peak growth falling from length 1 to 16: 97-117 to 15-17 MiB on macOS, 23-25 to 11-12
MiB in the 384 MiB container, and one 64 KiB push's output buffers from 1.56 to 0.16 MiB. What the minimum does not
settle is the sum over parallel captures, which is what sections 1, 2.7 and 8 of the design say. Shortening "parallel
captures" to "a capture" turned a true sentence into a false one, and it invites lowering the constant later.
Rule: When a caveat is repeated in a shorter form (comment, commit, ADR), keep its scope word (one, parallel, total)
and check each copy against the measured rows for that scope.

### 2026-12-14: A new length rule made existing test rows break two clauses, against the table's own comment (#439, judge_code round 1, architecture)
The design added a minimum of 16 to `WORKSPACE_AGENT_API_KEY` in `config.py` and dictated only the new rows of
`test_config.py`. The table's comment says "Each row breaks one clause and passes every other one". Its six rows
`key<char>value` are 9 characters long, so from this change they also break the new minimum and the comment is false.
The research listed those lengths, but only asked whether the rows stay green. They do, and they still go red without
the value-character rule, but only because the message differs.
Rule: When a rule gets stricter, check every existing test value of that key against the new rule and against what the
table's comment promises, not only whether the row stays green; change the values in the same diff.

### 2026-12-14: Dictated sentences contradicted by the design's own body-read path and ENOTDIR row (#324, judge_design round 1, architecture)
Three sentences failed against the same design. (1) The read.ts header says "Every file system call after the root check
runs inside one try", but section 2.2 says the body reads come after `readTranscript` returned and 2.5 leaves their
errors to Fastify. (2) ADR-0013 item 9 (and F2) says a link answers not found "when the path does not exist through the
link"; `user-u` linked to a regular file makes `realpath` fail ENOTDIR, which the design's own table answers 500
`not-a-directory` (the #432 residual 11 lesson again: the target's kinds were not walked). (3) The design amends the
ADR-0010 sentence on unlisted errors because Fastify logs a body read error raw, but did not list `log-fields.ts:2-4`
("reaches a log line only through these functions"), which the same line makes false, and marked its twin
`http/errors.ts:28-31` as staying true.
Rule: When a design adds a path that leaves the common handler (a stream after the return), test every dictated "every /
only / alone" against that path, and for each ADR sentence it amends grep `src/` for the comment that states the same
rule. For a link, walk each target kind (directory with and without the rest, file, dangling, loop) to its status.

### 2026-12-14: Log and error comments left absolute although the design's own body-read path breaks them (#324, judge_design round 1, security)
The dictated read.ts header said failRead "alone decides what a file system error answers", while section 2.5 of the same
design lets a body read error answer 500 `internal` or cut the response. The design listed http/errors.ts:28-31 ("logged
by constructor name and code only") as "stays true" and did not list log-fields.ts:1-7 ("reaches a log line only through
these functions"), while its ADR-0010 text amends the same rule because Fastify logs a mid-body error with message and stack.
Rule: When a design adds an exception to an ADR sentence, grep the code comments that restate that sentence and amend
them in the same design; test each dictated "every" or "alone" against the design's own failure table.

### 2026-12-14: "No fix without side effects" rested on one unconditional form of the fix (#324, judge_design round 1, security)
K6 left session UUIDs in the info lines of HEAD, POST and bad-escape requests, against acceptance criterion 3, because a
request serializer "changes the lines of every route". Fastify merges a `logger.serializers.req` over its default
(logger-factory.js:126), and such a function can rewrite the URL only when it is a transcript read's, so other routes' lines
stay as they are. The false reason also reached the open point for Stepan.
Rule: Before rejecting a fix for its side effects, try its conditional form; a residual against an acceptance criterion is
put to the owner with the real cost of closing it.

### 2026-12-14: A restart and a stalled client were described without running either (#324, judge_design round 1, operations)
F11 said a restart mid-body cuts the connection. `app.close()` waits for an open response: with one client that stopped
reading, the built service was still up 30 s after SIGTERM and ended by SIGKILL (exit 137; without the client, 0 within
1 s). F8 priced that client at "one descriptor and one 64 KiB buffer" from the file stream's chunk size alone; the
service's cgroup grew by about 0.57 MiB per client over a Docker bridge (100 clients, +57 MiB), socket buffers
included. The design listed main.ts nowhere, though its header states what can hold the close.
Rule: For a route that streams, trace SIGTERM through the shutdown code with a response open, and take the cost of a slow
client from the process's cgroup over the network it really uses, never from one buffer's size.

### 2026-12-14: The rewritten shutdown row added an unmeasured "exit 0" beside the measured 137 (#324, judge_design round 2, architecture)
F11 revision 2 says "A body finished within the stop timeout lets the service exit 0", and the dictated main.ts line says a
read "holds the close until its response ends". Only the stalled and the no-client cases were measured. `server.close()`
waits for connections, not responses: it closes the ones idle at the call, and one that finishes its response later goes
back to keep-alive (Node `resOnFinish`, no check of a closing server) for Fastify's 72 s, which web's pooled `fetch` honours.
So a healthy reader at SIGTERM also outlasts the 10 s stop timeout (traced in Node 24.13.0 and 25.5.0, not run).
Rule: When a failure row is rewritten from a measurement, mark each outcome in it as measured or traced, and trace the ones
the measurement did not cover (here the healthy client on a keep-alive connection) to the event the code really waits for.

### 2026-12-14: F11's healthy case and the check's exit code were written without a run (#324, judge_design round 2, operations)
Round 2 rewrote F11 from a measurement of two cases (no client, stalled client) and added a third nobody had run: "A body
finished within the stop timeout lets the service exit 0". Measured: a pooled `fetch` that finished its body 1 s after
SIGTERM left its keep-alive connection open, `app.close()` kept waiting, and `docker stop -t 30` ended in SIGKILL after
30.2 s (exit 137); with `Connection: close` 1.3 s and exit 0. The dictated main.ts comment repeats it ("until its response
ends"). The same revision says the language check gives "2 on an error"; with no `origin/main` git fails and the pipe
prints 1, which the design reads as clean.
Rule: `server.close()` waits for connections, not responses: run shutdown with the client's real connection reuse. State
an exit code of a pipeline only after making each stage fail once.

### 2026-12-14: A lock residual named only the learner's next action, not the work the service itself still does (#344, judge_design round 1, architecture)
F5 and the ADR-0007 residual say Docker's container lock during the archive read delays "the learner's next action".
Web sends the capture right after the last check's end line, and at that line the service has only begun the check's
cleanup (runner.ts `#finish` writes the line, then `#terminateOnce`): an exec create, start and poll, then the same for
the observer, each Docker call bounded by 30 s. By ADR-0010 item 8 an exec create waits for that lock. A cleanup that is
not `clean` marks the start untrusted and stops the container, which ends the learner's terminal session. No part of
the design traced it.
Rule: When a new call takes a lock or a shared resource right after an event, list everything the other process still
runs after that event (cleanup, observer, idle sweep) and follow each one's timeout to its effect on the learner.

### 2026-12-14: "Resolves exactly once" and closed ADR lists left out the path that never settles and the lost answer (#344, judge_design round 1, architecture)
Section 2.4 says armRunDeadline "resolves exactly once"; run-deadline.ts:169-172 waits on the driver with no bound, and
the #376 and #382 amendments name a write that never settles, whose COMMIT may have applied. The new ADR-0007 list of
"no capture" cases omits it. The same texts say a failed UPDATE leaves NULL (false when it applied and its answer was
lost) and that "no complete answer" is retried (false for a missing service configuration). The comment sweep missed
driver.ts:2, "Both client modules", which a third client makes false.
Rule: For each promise ask "can it stay pending?" and for each write "can it apply and still reject?"; give each yes a
row in the path table, then check every ADR sentence against every row. Sweep the import comments of each file that
gains an import.

### 2026-12-14: A lock wait was compared only with the 30 s Docker bound, not with the shortest bound that waits on the lock (#344, judge_design round 2, architecture)
Section 7.1 asks when the container-lock wait hurts and answers "30 s", so "no measured size reaches it". The runner
also has a 5 s cap: after the grader's output ended, the check waits for an exec inspect and a container inspect
(runner.ts:431-462, CHECK_DECIDE_CAP_MS), and ADR-0010 item 8 says an inspect waits for that lock. A capture that starts
to stream while a later check of the lesson runs (it queued behind the user's other capture, or is web's second try)
turns that check into `no-result`, which web stores as a counted `failed` although the grader exited 0. The design's own
500 MB row (3.5 and 7.7 s) is past that cap. Neither the new residual nor the follow-up issue names it.
Rule: For a wait on a shared lock, list every timer that runs while a caller waits for it, in every phase of every
caller, and compare the measured wait with the shortest one; then follow that timer to what is stored.

### 2026-12-14: A tester step read the stack's log after the script had removed the stack, in the owner's default project (#344, judge_design round 1, operations)
Section 14 step 5 asks for `docker compose logs web` lines with `capture-`, "expected none", after isolated-stack.sh
returned. By then web was recreated (fixture-root stage) and the teardown ran `down`. Typed in the clone without `-p`,
the command means project `academy` (docker-compose.yml:8), the owner's stack, or fails on the missing secrets; each
gives "none", so the check cannot fail. The one-off spec's name also puts it in Playwright's `chromium` project, in
parallel with leak.spec.ts, which opens every lesson and can take its terminal session over; the design had only checked
that no file names the lesson.
Rule: For each step of a run procedure, write down which objects still exist at that moment and which compose project
the literal command addresses; an "expected none" check needs a positive control in the same output. For a new e2e spec,
name the Playwright project its file name selects and every spec that runs beside it, loops over all lessons included.

### 2026-12-14: A placeholder's number was filled in everywhere, also in the gate that looks for the placeholder (#344, judge_design round 2, security)
Section 13 says that before the PR `rg -n '#462' docs` finds nothing (rc 1). Sections 9.3 and 9.4 dictate `#462` in
ADR-0007 and ADR-0010, so the gate is red on the correct tree and green only when the residual has lost its owner. The
header line "`#462` stands for the follow-up issue drafted in ..." shows the same replacement (who ran it is not recorded).
Rule: After a placeholder is replaced by its real value, reread every line the replacement touched; a "no placeholder
left" check names the placeholder, and a check on the real value states the hits the dictated texts must give.

### 2026-12-14: A placeholder replaced by the real issue number turned the leftover-placeholder gate into one that always fails (#344, judge_design round 2, operations)
Section 13 says that before the PR `rg -n '#462' docs` finds nothing (rc 1), while the ADR texts of 9.3 and 9.4 in the
same design each hold `#462` once. The issue was filed and its number was put everywhere, the gate included. Run on the
9.3 and 9.4 text the command prints two lines and exits 0, so a correct change fails it, and the way to make it green is
to delete the only pointer from the residual to its fix.
Rule: After a placeholder is replaced, reread every command that searches for it, and run each "finds nothing" gate
against the exact text the design orders to write.

### 2026-12-14: The shutdown table had one row for upgraded sockets, the accepted terminal, and none for a refused upgrade (#466, judge_design round 1, security)
Section 1 says an upgraded socket is ended by `terminals.closeAll()` and then `ws`, and the dictated main.ts header says the
close ends "every HTTP connection left". An upgrade answered with 401 is neither. Node frees its parser at the upgrade, so
`closeAllConnections()` does not see it; it emits no `request`, so it is not in the map; `ws` never owned it. The plugin
destroys such a socket in `onResponse` only when its own `onRequest` hook set `request.ws`, and the root auth hook, added
first, answers before that hook runs (@fastify/websocket index.js:145-159, app.ts:77). So a client without the secret can
hold the close. Traced in source, not run; the existing 401 test reads only the status through `injectWS`.
Rule: For every kind of socket a design hands to another owner, list each outcome of the handover (accepted, refused by
each hook, bad URL, answered while closing) and name who destroys the socket in each, before writing "every" or "only".

### 2026-12-14: The test rules take the result from `app.close()` and then assert the client's bytes (#466, judge_design round 1, operations)
Section 7 says the result of each test is `Promise.race([closing, 2 s cap])` and T1, T2 and T4 then assert the whole answer
at the client. Client and server share one process: `app.close()` resolves on the server's socket close, before the client
socket's `data` event has run. Implemented as written, the three tests were red on the correct code in 7 of 7 runs (the last
answer missing), the same three that M2 and M6 must turn red, so they could not tell the mutation from the fix. With a wait
for the client socket's own `close` before the content asserts they were green in 44 of 44 runs.
Rule: When a test asserts what a client received, its design names the client-side event to wait for; a server-side promise
does not say that the client has read anything.

### 2026-12-15: "Handed to the system" was taken for "the client gets it", but the container's exit drops the system's buffers (#466, judge_design round 2, operations)
Revision 2 closes a kept-alive socket with `destroySoon()` at the response's `finish` and says "answered in full" and "adds no
such cut". In a container the process is the last user of the network namespace: it exits right after `finish`, Docker
removes the namespace, and the bytes still in the kernel's send buffer are gone, without a FIN or a reset. A pooled client
reading a 40 MiB transcript at 7 MiB/s lost 0.5 to 3.5 MiB in 6 of 6 docker stop runs and then waited on an open socket. On
the base the same client got the whole file, because the kept-alive socket held the process. With the namespace kept
alive by another container the file was whole, which is why the host runs and `trunc2.mjs` (its client shares the process)
did not show it.
Rule: When a design makes a process exit sooner, follow the last byte past the process: state who still holds it at the exit
(kernel buffer, network namespace, volume) and measure with a slow reader in another container under `docker stop`.

### 2026-12-15: The dictated header ends connections "when none is left" of responses the rule does not track (#466, judge_design round 3, security)
Revision 3's main.ts header says the close waits for the response of every request the service has begun to handle, and
"When none is left, it ends the service's side of every connection still open, except a terminal's". Its own 6.1 table puts
U5 (an upgrade request to an ordinary route, e.g. `PUT W` with upgrade headers) under the first sentence, and 1b says U5
leaves the map in `preParsing`, before its handler runs. So with a U5 in progress and a silent connection open, the
`preClose` immediate half-closes the silent connection while the U5 response is still being produced: the header's order is
false, and so are 6.1's "A U5 still in progress is the sentence before" and section 1's "stays open while another answer is
still being produced".
Rule: When a dictated text names the condition on which code acts, state the condition over the set the code checks (the
map), and walk every row the design moved out of that set against it.

### 2026-12-14: The seeded view's freeze and restore had no test, and a consumer's comment about null became false (#445, judge_design round 1, architecture)
The issue names two properties as its design call: the first read is frozen, and the rows follow the machine after
`restore()`. Section 1 answers both in its case table, but every CW test passes one stable `initial` and a fresh read id, so
no test refreshes with a new read or mounts a restored page, and the design does not list this as untested. The same change
makes `checkView` non-null before the bar publishes; the context comment was updated, while the comment of the other
consumer, `actionsDisabledReason` in status-line.ts, still says "null until the check bar publishes one". Section 7 also
says leak.spec "expects exactly those rows", but Playwright's `toContainText(array)` accepts a subset of the located rows.
Rule: Each case of a design's case table gets a test id or the words "not tested"; when a shared value's meaning changes,
grep every consumer's comments too; read an assertion's documented semantics before writing "exactly".

### 2026-12-15: Recorded a reachable mutant as equivalent against the research (#425, judge_design round 1, architecture)
Section 10 marked M52 (drop `view.state === null &&` from the Alert condition) equivalent with "isStateUnreadable is
true only while state is null". The research (plans/425-research.md:145) and check-rows.tsx:35-36 say the opposite:
any failed read after a good one (`#onReadAnswer` else branch) sets it with state kept, e.g. B34 end-unreadable. Under
M52 the Alert shows in B34 and no test goes red; the term the AC needs was left untested, and U17 skipped the case.
Rule: Before calling a mutant equivalent, find every writer of each field the argument names and check it against the
research; a surviving mutant on a reachable path gets a test, not a note.

### 2026-12-15: The #458 hand-over put the F2 re-set on the press of the aria-disabled button (#425, judge_design round 1, operations)
Section 13 and the hand-over text told #458 to hook the F2 re-set into `retry()` "before that return", i.e. on a press of
"Повторить" after the 401. checks.md "The 401 rule" (:462-467), B35 (:456) and AC115 (f) define the re-set for the press
whose pending read brings the 401 while the alert already showed at the press; after the expiry later presses do
nothing (B35, R1). Posted as written, the text sends #458 to break B35 and R1.
Rule: Before writing a hand-over to a neighbour issue, quote the spec sentence that defines the behaviour handed over
and name the code point that matches its trigger, not the nearest code point that mentions the same control.

### 2026-12-15: Two tester gates claimed more than they check (#425, judge_design round 1, operations)
G1 says "the change equals the reference files" but only cmp's the 14 reference paths: a change to any other file
prints nothing (measured). G8 says "no Cyrillic in a comment" but matches only lines that start with a comment and
skips the test files: `const x = 1; // <Cyrillic>` printed nothing (measured).
Rule: For every gate, plant the failure its label names in a place the command does not look (another file, a
trailing comment) and either widen the command or narrow the label.

### 2026-12-15: A comment gave one cause's reason for an outcome with two causes (#425, judge_design round 2, architecture)
The `dropped` outcome has two causes (`#takeRetryAnswer`: the session already expired, or another read left B28 first),
and the `RetryReadOutcome` doc names both. The comment over `RETRY_TARGET_IDS` in check-state-error.tsx, and the design's
1.3 focus row, justify `dropped: null` with the second cause only ("a read before it has already moved focus by B29").
After a stream 401 with the retry pending (RT6a, RT6b, O7) no read left B28 and nothing moved focus; focus stays by B35.
Rule: When a comment explains how an outcome is handled, list the outcome's producers and give the reason for each.

### 2026-12-15: The #458 hand-over narrowed the 401 re-set to the press whose own read brings it (#425, judge_design round 2, operations)
Design section 13 says the F2 re-set for "Повторить" is for "the press made before the 401 whose own read brings it" and
calls a retry answer after the expiry "not the read that brought the 401". checks.md "The 401 rule" (:462-467) says
"whichever pending request brings the 401", AC115 (f) applies "as above" to "Повторить", and the "as above" clause and
#458's own test list name a visibility read pending before the press. In that case (dispatch order: the earlier
visibility read is answered 401 first) the retry is `dropped`, and the hand-over tells #458 to react only to
`"unauthenticated"`, so the re-set would be missed. The text followed my round-1 finding's own narrow wording.
Rule: A hand-over that restates a spec rule quotes its trigger whole ("whichever pending request") and lists every
request that can bring the event while the press is pending, not only the press's own.

### 2026-12-15: The Q5 switch counted the #359 precedent as 149 lines; its commit changed 553 (#425, judge_design round 2, operations)
Section 7 Q5 lists four #359 files (149 lines) and gives "about +300". `git show --numstat beeac2e` gives 541 + 12:
e2e-read-hold.test.ts 130, startup.test.ts 84, startup.ts 27, the ADR 35, compose.test.ts 25, check-image-migrations.sh
18, README 14, isolated-stack.sh 13, ci.yml 9 and more were left out; with a spec the switch is near +670, over 1500.
Rule: Size a switch from the precedent commit's `--numstat`, not from the files named in its title.

### 2026-12-15: The section 13 list of requests that can bring the 401 left out the start answer (#425, judge_design round 3, architecture)
Round 3 rewrote section 13 as "the requests that can bring that 401" while a retry is pending: the retry read, a
visibility or restore read, the stream, an end or attach read. B35 (checks.md:456) names three kinds: the stream, any
check-state read, "or the start answer to "Проверить"". A press of "Повторить" while a start is pending is reachable
(the Alert stays in starting; RT3d and RT9 press it there), and so is one while the refusal read is pending. The start
or refusal read is answered 401 first, `onSessionExpired` fires, the retry ends `dropped`. The hand-over text and the
replacement comment for #458 carry the same short list, so #458 would test one kind fewer than the spec names.
Rule: Build such a list from the spec's own enumeration (B35's kinds) and every request the machine issues
(`startCheck`, each `#read` purpose, `openStream`, `retryRead`), then check each against the phases where the press is
possible.

### 2026-12-15: The section 14 needs list still left out three #359 files present on main (#425, judge_design round 3, operations)
Round 3 said the follow-up's needs list was completed "each checked against main". Of the 20 files in
`git show --stat beeac2e` it still has no item for apps/web/lib/disposable-stack.test.ts (its `CI_E2E_ENV` and
`CI_COURSE_UNREADABLE_ENV` are a hand mirror of the e2e job's `COMPOSE_FILE`, and ci.yml:170-172 on main says so next to
the value the list tells the follow-up to change), apps/web/lib/startup-node.ts (passes the variable into
`runStartup`, `readHoldEnv`), and the tests of the hook site (dashboard-page.test.tsx, dashboard-retry-focus.test.tsx).
Rule: Map a precedent commit to a needs list file by file from its `--stat`, and give each file an item or a reason.

### 2026-12-22: The practice box height leaned on a `--topbar-height` token that #530 does not add (#531, judge_design round 4, architecture)
Design 7.6 item 2 says `--topbar-height` is #530's token and tells the coder to write it with a fallback in C4 and drop
the fallback at the merge of main. The variable exists only in `design/system/proto.css:72`; it is not in
`tokens.css`, not in `apps/web/app/globals.css`, and `plans/530-design.md:305` draws the top bar with the Tailwind class
`min-h-14`, defining no custom property. After the merge `calc(100vh - var(--topbar-height) - ...)` holds an
undefined variable, so `height` is invalid at computed-value time and falls back to `auto`: the box no longer fills the
window, the `minmax(0, 1fr) auto` rows size to content and the terminal frame (`flex: 1 1 0%`) collapses. The same
round's lesson.spec:695 row compares the environment pane to the bordered box's bounding box, 2 px apart with a 1 px
tolerance. The "fact" was taken from the prototype CSS, not from the other PR's design.
Rule: A value attributed to another PR is checked in that PR's design or tree before the plan removes a fallback for it;
a prototype variable is not an app token until a file under `apps/web` defines it.

### 2026-12-15: The #458 press record claims every refused press is one with its read pending (#425, judge_design round 4, architecture)
Section 13.2 says "A press the machine refuses while not expired is a press while its read is pending (Q-8), whose record
is already set", and the recipe (also in the live #458 comment) records every press "where check-bar-panel.tsx calls
`retryRead()`, while not expired". `retryRead()` (ref machine.ts:319-328) also refuses when `#state !== null`, and the tab
draws the Alert from the layout's `checkView`, which the bar copies in an effect (check-bar-panel.tsx:165-167) after its
own render, so a press can reach the machine after a visibility, attach, end or retry read has left B28 and before the tab
re-renders. That press issues no read, so no `onRetryOutcome` ever clears its record, and any later 401 of the bar (a
stream opened by a run started minutes later) re-sets F2's alert, which "The 401 rule" forbids for a 401 that answers no
press.
Rule: Before stating which presses a guard refuses, list every term of the guard and check each against what the caller
can see at the press, including a render that lags the machine.

### 2026-12-15: The retry read marks the followed run's unseen end as seen (#425, judge_code round 1, architecture)
`#takeRetryAnswer` sets `#baseline = knownBaseline(answer.state)` in every phase, also in following, reconnecting and
ending, where it publishes the view only. When that read finds the followed run a1 already finished, the baseline becomes
a1 although the page never showed a1's end. If the end read then fails (end-unreadable, B34) or the reconnect cycle gives
up (stream-failed, B15), a later visibility read that finds a1 ended is B11 and announces nothing, so the page stays in
summary 3 until "Переподключиться". checks.md B34 says a later successful read shows the end text, and checks.md:373-378
says B11 cannot occur in summary 3. Measured in a scratch clone: the same sequence without the retry ends in `ended`.
Section 2 rows "ending | any" and "reconnecting | ... the cycle decides" were checked only on the happy branch.
Rule: For every field a new path writes, walk each later failure branch (end read fails, cycle gives up) and check the
spec's promise for that branch still holds with the new value.

### 2026-12-15: A client-side bound that frees the pool client left two server-side consequences unstated (#454, judge_design round 1, security)
The design adds pg's `query_timeout`, after which pg-pool removes the client and opens a new connection while the
server backend keeps running or waiting (section 1.3, R7). It did not state that such backends are no longer counted
by the pool's `max`: on base a lock-waiting statement kept its client, so web's server sessions were capped by the
pools; now each statement cut during a lock wait longer than 20 s leaves a backend outside every pool, and so does each
half-open event, so they accumulate toward Postgres's `max_connections` (100 by default, shared with migrations at the
next start). It also tabled the "COMMIT applied, answer lost" case (R11) only for the result writer, whose retry is
idempotent through `check_results_pkey`; the start transaction has no retry and no driver after a start-failed, so a
lost start COMMIT leaves a `running` attempt that no driver or run deadline finishes and that answers `check-running`
until the next web start.
Rule: When a change makes a client give up while the server may continue, list for every writer what is left on the
server (sessions, locks, applied rows) and what bounds it, including the connection count against `max_connections`.

### 2026-12-15: A per-statement client bound was written as a whole-transaction bound, and an ADR sentence it falsifies was missed (#454, judge_design round 1, architecture)
pg arms `query_timeout` per `Client.query` call, so a db.transaction gives up at most twice the bound after its last
statement was issued; the time of its earlier statements (a result writer's INSERT, then a row lock wait just under
the bound) adds. The design still wrote "a transaction rejects after up to 40 s", "a transaction up to 5 s plus 2T",
"a write rejects at the latest after the query timeout" and "now a wait of at most 40 s per write" into the constant's
comment, createDb's doc, run-deadline.ts and the ADR, and the ADR said the timer runs from when a statement "was sent",
which contradicts the queued rollback it relies on. The ADR #376 point "a statement on a connection whose server does
not answer still has no bound set by this project" (0007:985-989), a hit of the design's own `no bound` grep, was in
neither the replaced nor the checked list. The same round also dictated `QueryTimeoutError(cause: Error)` for a call
site whose value is `unknown` with "no `as` added", left R9 with neither a test id nor "not tested", and ran web-side
mutant reds (M2, M9) without rebuilding the `dist` web reads.
Rule: State a library timer's bound for the unit it arms on (per call, from when it is issued) and derive any
transaction or write bound from it with the other statements' time added; run the design's own ADR grep before handing
over and put every hit in a list; type-check every dictated signature against its call sites; rebuild a package's
`dist` after each mutant when a consumer reads it.

### 2026-12-15: DERIVED mutant red sets and failure-table cells were contradicted by the first build (#454, judge_design round 1, operations)
Built literally, M2 (`QUERY_TIMEOUT_MS = 1_000`) also turned I-idle-2 red, although section 1.4 of the same design says
I-idle-2 relies on the 20 s bound, and turned 87 of 224 web integration tests red (the admin `DROP DATABASE ... WITH
(FORCE)` of `apps/web/test/integration/db.ts` runs through createDb defaults; the 2 s lock_timeout tests G3, I-start-3,
I-sw-6, I-dl-6 and recompute (e) logged query-timeout instead of lock-timeout), where the table said "at least I-rd-10".
The failure table said "nothing logged" for R2 and R9 and "unchanged" pool counts for R13; the runs printed `LOG: could
not receive data from client: Connection reset by peer` (R2, when the network returns), `LOG: unexpected EOF on client
connection with an open transaction` (R9, when the lock is granted) and 0/0/0 for R13 (pg-pool drops the client after any
pool.query error, base included). I-qt-4's base red was a TypeError, not the quoted "the transaction resolved".
Rule: For a mutant that changes a shared default, list every caller of that default (test helpers included) and every
test that relies on it per the design's own text before writing the red set; for each db log line or pool count cell,
name the server event at both the timeout and the recovery, or mark the cell "not measured".

### 2026-12-15: The COMMIT that times out and then succeeds was left out of a client-side bound's failure table (#454, judge_design round 2, security)
Round 2 tabled a COMMIT whose answer is lost (R11, R11b: the queued rollback gives up too) and a callback statement that
ends between T and 2T (R10: callback error, no code). It missed the COMMIT that ends between T and 2T, as on a network
that recovers within 40 s or a slow commit: drizzle runs `rollback` after the commit's rejection
(`drizzle/node-postgres/session.js:183-190`), it succeeds on the live connection, and drizzle rethrows the commit's own
DrizzleQueryError, which is not a callback rejection, so releasingTransaction wraps it in QueryTimeoutError while the
write is committed and the client is reused. The dictated texts then state the wrong outcome: the QueryTimeoutError doc
names only the begin and the rollback as the cause, and the ADR and log.ts paragraphs say a transaction statement that
ends between the two bounds "rejects with its own error and no code".
Rule: For a per-statement client timeout inside a transaction, table each of begin, callback statement, COMMIT and
rollback times out, and for each one both "answer never comes" and "answer comes before the next bound"; say per case
whether the write applied, which error the caller sees and whether the connection is reused.

### 2026-12-15: Dictated docs said every timed-out statement rejects with the new error and loses its client (#454, judge_design round 2, architecture)
The round 2 design tabled R10 (a callback statement that ends between T and 2T: the call rejects with the callback's
own code-less error and the same backend is reused, MEASURED 1/1/0 same pid) and I-qt-4 asserts "not
QueryTimeoutError". Its dictated texts still said, with no scope: "a statement whose answer has not come back within
it rejects, and pg-pool removes its client" (QUERY_TIMEOUT_MS comment), "before it rejects with QueryTimeoutError and
its client is removed from the pool" (the queryTimeoutMs option doc), "A statement ... rejects with QueryTimeoutError,
and pg-pool removes its client" (createDb doc), "the pool closes that connection" (ADR point and log.ts operator
paragraph). Inside db.transaction a statement that gives up rejects to the callback with drizzle's error over pg's
code-less error, never QueryTimeoutError; the client is discarded only when the rollback gives up too, and is reused in
R10 and when a timed-out COMMIT ends before its rollback's bound. The design's own failure table contradicted its docs.
Rule: After filling the failure table, reread every dictated sentence of the form "a statement ... rejects with X and
its client is Y" against each table row, and scope it to the path (pool.query or db.transaction) and the rows where it
holds.

### 2026-12-15: M2's red set still left out I-rd-10, and the tester procedure skipped the workspace build (#454, judge_design round 2, operations)
Round 1's O3 and A5 named the M2 red set as wrong and A5 named I-rd-10 as one of the tests that only looks survived
without a dist rebuild. The round 2 design still listed M2's web integration reds as "87 of 224, CREATE/DROP DATABASE
or one of G3, I-start-3, I-sw-6, I-dl-6, recompute (e)". The r1 build's own M2-webi.json has I-rd-10 red, and the
round 2 build measured 6 of 224 red (those five plus I-rd-10) with no CREATE/DROP failure, so "about 87" was one
loaded run, not a property of the mutant. The procedure also ran `pnpm --filter @academy/db typecheck` and `build` on
$W and on fresh `git archive` trees, where packages/lesson-schema/dist does not exist: both print TS2307 and exit
non-zero, because only turbo (CI) runs `^build` first.
Rule: Copy a mutant's red set from the measured JSON (every failed title), mark counts that depend on load as such
with both runs' numbers, and start every tester tree with the dependency build CI uses
(`pnpm exec turbo run build --filter='@academy/db^...'` or `--filter='@academy/web^...'`).

### 2026-12-15: #454 round 3, the accepted start residual named only the query-timeout path
The ADR amendment (design 5.9) rescoped every "answer lost" sentence for R11c, but its two sentences about the
start orphan describe only the half-open path. The "only while" point says the start's case is logged "as a
start-failed record (query-timeout)", and the residual says "Before #454 the lost-answer case was left behind a start
that never settled". A COMMIT that applied and whose loss the kernel then reports to the socket (a reset) makes
releasingTransaction reject with TransactionConnectionLostError (08006, `client.ts:165-167`), which `log.ts`'s class 08
rule logs connection-failure, and the start leaves the same running attempt, on base and after #454. Follow-up #485
names that path in its first list. An operator who greps the records the ADR names misses those orphans, and the ADR
and the issue it points to disagree on what the residual is.
Rule: When a residual is stated for an outcome (here: a start whose COMMIT applied while it rejected), enumerate every
rejection path that reaches the outcome (each error class and log class), on base and after the change, and check the
text against the follow-up issue that will replace it.

### 2026-12-15: #454 round 3 fixed "rejects with QueryTimeoutError" in errors.ts only, and gated comment-only files on added lines only (judge_design round 3, architecture)
Design 5.2 rewrote the StatementConnectionLostError doc because "on the statement path QueryTimeoutError is the cause
under drizzle's error, not the rejection itself", but the same sentence stayed in the queryTimeoutMs option doc, the
createDb doc ("A statement outside db.transaction ... rejects with QueryTimeoutError", followed by "Inside
db.transaction such a statement rejects with drizzle's error over ...", which tells the reader the outside case is not
drizzle's error), the ADR's first New point and the F1 draft. db.execute rejects with DrizzleQueryError over
QueryTimeoutError (I-qt-1 asserts it), so a caller who trusts the doc writes an instanceof check that never matches;
the package's own docs (errors.ts StatementConnectionLostError, wrapStatementRejections) already say "drizzle wraps
this error in DrizzleQueryError". Separately, the "comment lines only" gate of section 8 step 9 filters added lines
only; a re-wrap that also deletes a code line (tried: removing `return { kind: "duplicate" };` from result.ts) passes
it, and the gate has no positive control while every other gate there has one.
Rule: When a round fixes a sentence for a reason, grep every sibling for the same reason (here: the outer rejection
of a drizzle statement) and fix them all; a gate that claims "only X changed" checks removed lines as well as added
ones and is watched going red once.

### 2026-12-15: #454 round 4 adopted a new client-disposition sub-case without sweeping the sentences it contradicts (judge_design round 4, architecture)
Round 4 added to note 6 the rollback sub-case: a COMMIT that answers just before 2T leaves the client's status `I`, so
`client.ts:170-172` releases it as reusable with the rollback still in flight, although the call rejects with
QueryTimeoutError at 2T. The round 4 sweep (5.11 e) re-ran only the outer-error and start-orphan patterns. The
sentences about what happens to the client were not re-read, and four of them now contradict the note: the
QUERY_TIMEOUT_MS comment (1.4, "its client is discarded unless that statement ended and the rollback succeeded within
the second bound"), the createDb doc (5.1, "the call rejects with QueryTimeoutError up to twice that ... and its client
is discarded. When the statement ends and the rollback succeeds ..., the client is reused"), the ADR's first New point
(5.9, "the transaction rejects with QueryTimeoutError up to 40 s ... and the pool closes its connection") and the F1
draft. The 4.3 operator paragraph already had the right rule ("except after a COMMIT that answered before its rollback
gave up"). A reader of the shipped comment or ADR expects a fresh connection after such a rejection, while the next
call's begin queues behind the old rollback on the same connection.
Rule: When a round adopts a new case, sweep for every property the case states (here: error type, log class AND
client disposition), not only for the property the finding was about; the sweep patterns of earlier rounds
("discarded", "closes", "reused") are re-run on every round that adds a case.

### 2026-12-15: Kept "until the next web start" in run-deadline.ts while the ADR amendment replaced the same sentence (#454, judge_code round 1, architecture)
Design 5.7a dictated a rewritten run-deadline.ts comment ending "one that never settles keeps the attempt running
until the next web start", and the 5.11 sweep marked it "checked unchanged" because R34-14 as amended by #342 scopes
every such ADR sentence. But the same design's 5.9 R34-15 point replaced that exact ADR sentence ("A write that never
settles keeps the attempt `running` until the next web start") with "until the startup sweep of a later web start at
which its lesson is visible finishes it", and 5.7c fixed the identical phrase in start.ts as "not always true"
(SEC-r3-1 b): the sweep skips an attempt of a lesson not visible at that start (stale-sweep.ts:123-130). A code
comment is not scoped by an ADR amendment, so the shipped comment says the attempt stops running at the next web start
in a state where it does not, and contradicts the ADR text of the same PR.
Rule: When a design replaces a sentence in the ADR for a stated reason, grep the code comments it dictates or keeps for
the same phrase and apply the same replacement; a sibling fixed in one file is fixed in all.

### 2026-12-15: Tester checks not run on the clean tree, and an issue comment that cannot be reproduced (#449, judge_design round 1, operations)
Tester check 1 expects `git diff --stat` to show `9 ++++++---` (6 added, 3 removed), but the new comment keeps lines
78-79 byte for byte, so git shows `5 ++++-` (4 added, 1 removed, line 80 only) and a correct change fails the check.
Check 5 says `pnpm --filter web typecheck` passes after `pnpm install --frozen-lockfile`; in the worktree it exits 1
(TS2307 for `@academy/db` and `@academy/lesson-schema/schema`), because `--filter` skips turbo's `^build`, the #320
lesson. The issue comment draft gives no load for item 3 and item 4 (research has them) or for the shipped request
counts of item 2 (run 1, load 16-27), and does not say how the holds were made: the 1 s release timed from the page's
click event (run 1 showed a Node-timed release moves first frames by up to about 400 ms), the 1.5 s session hold, which
is a research-only patch outside the repo, the stack command and the probe, whose only copies sit in a session
scratchpad.
Rule: Apply the dictated change to a scratch copy and run every tester check literally in the task worktree before
handing the design over; an issue comment with figures names the base sha, stack command, each hold's mechanism, the
load per item, and carries any non-shipped patch inline.

### 2026-12-22: K2 isolation probe targets a hard-coded grader path the uid row never ties to the real grader (#407, judge_design round 1, security)
Design 5 K2 step 4 matches only the suffix `checks/h[o]ld-check[.]sh` in `/proc/*/cmdline` and reads the uid; step 5
then probes the literal `/workspace/.academy-grader/2000/checks`. Section 12 claims the match "rules out a probe against
a slot that is not the grader's", but nothing ties the probed path to the path the grader actually runs from. If the
scratch root or the checks dir moves (`GRADER_SCRATCH_ROOT`, `CHECK_SCRIPT`'s `d=`) to a place uid 1000 can read, the
probe hits a non-existent path, `ls` and `cat` both fail, and the row `probe-denied-unread` passes while the real checks
dir is readable: the guard reports isolation exactly when it is gone. Absent and denied give the same exit code.
Rule: An isolation probe reads the protected path from the live object it protects (the grader's own cmdline or
environment) or matches the full path in the oracle, so a moved target fails the test instead of passing as "denied".

### 2026-12-15: Issue comment and design sentences copied from research without recomputing them from the JSONL (#449, judge_design round 1, architecture)
Recomputed from the raw JSONL: the announcer changed in the first dashboard frame in 15 of 18 held1s runs, not 18 (3
in the next frame, 1-12 ms later); after "Повторить" the shipped build sent only a full prefetch (2/2), not "a segment
and a full prefetch"; the run-1 anomaly was 1 of 6 lesson-page runs (1 of 18 held1s runs), not "1 of 18 lesson-page
runs". "What not to build" says the server actions posted to / were seen only at load 17-50 and are in the issue
comment; runs 3 and 4 (load 2.5-16) have them in 6 of 24 m1 runs and 32 of 120 matrix runs, all from the lesson page,
the probe records only requests whose path is /, so "none on the variant" is not evidence, and the issue comment never
mentions them. The new code comment and the design issue give figures with no run count ("came by 102 ms", "median 31
vs 32 ms"), and the design issue says a held prefetch "no longer delays" the dashboard where none was sent.
Rule: Recompute every figure and every "N of M" in a draft from the raw data before handing it over, give each figure
its run count, and check what the probe could record before writing "none seen".

### 2026-12-15: Issue comment's method left out how item 2 and the variant matrix were driven (#449, judge_design round 2, operations)
The r1 "Method" paragraph gives the stack, the hold of item 1 and the two diffs, but not what research "Prefetch
states" and 2a record: on the variant the probe pressed 1500 ms after hydration because no prefetch exists for
`isPrefetchReady` to wait for (the repo's handover.spec.ts would time out on the 24 document-load cases, so a reader
cannot get the claimed 120/120 with it); "stale" was page.clock.install() plus clock.fastForward("06:00"); touch was
hasTouch with CDP touchStart then touchCancel; "Повторить" needed theory.md made unreadable in the web container; and
the request kinds and observation windows. plans/ is gitignored and the probe lives in the scratchpad, so the comment is
the only durable record and these runs cannot be repeated from it.
Rule: A method written for reproduction names every trigger and every deviation from the repo's own specs that a
reported figure depends on; check it by asking, per table row, "could I get this row with only the repo and this text?"

### 2026-12-15: New framing sentences in the r1 issue comment were checked against one item, not every case they cover (#449, judge_design round 2, architecture)
Every figure in r1 recomputes from the JSONL, but two sentences added for O3/O4 are false for cases they cover. "Runs:
... 4 shipped, items 2 and 4 again": run 4 repeated AC68's 120-run matrix (item 2b, and item 3's cost) and item 4, not
item 2's per-case request table (load, hover, touch, "Повторить"), whose shipped control is run 1 only; run 4 is also
item 3's source and is not named for it. "shipped as is, and a variant with only prefetch={false} added": both web
images carried the research-only session-read hold in lib/session.ts, as the comment's own <details> says ("applied to
both builds").
Rule: For each summary sentence (run lists, build descriptions, "only", "as is"), list every item, table row and build
it covers and check it against each; a summary added in a fix round gets the same trace as a figure.

### 2026-12-15: The new #426 sentence in the r2 issue comment was checked against the aborted runs only (#449, judge_design round 3, architecture)
r2 added "#426's failure (a full prefetch of / in flight at the press that then fails) was not reproduced either: the
shipped "aborted" runs sent no full prefetch". By that parenthetical the path did occur on the shipped build: in run 3,
17 of 18 item-1 runs with the 1 s release, and in run 4, 13 of 36 held document-load matrix runs, the full prefetch of
/ was in flight at the press (atActivation inFlight 1) and ended net::ERR_ABORTED 9-24 ms after its release, with no
empty title in any frame. The parenthetical also misstates #426: its four failing runs had the target's prefetch start
after the click (56-304 ms) and aborted by the test, 0 of 105 with the prefetch started before the click, and the
failure is an empty document.title. The sweep did not give the sentence a row because it was new.
Rule: A sentence added in a fix round gets a sweep row like any other; check a comparison with another issue against
that issue's own body, and check "not reproduced" against every mode of every run that could exercise the path.

### 2026-12-15: The r3 fix of "this paragraph is the only record" still named too little (#449, judge_design round 4, architecture)
r3 changed C15 to "so the method paragraphs here are the only record of what they did", because the method had grown
to four paragraphs. The item leads of the same comment also record what the probe did and are not in those paragraphs:
item 1's case mix ("Главная" by click 4 times and "Академия" by Enter twice per page, never released twice), item 2's
"2 runs per case", the matrix's "40 cases x 3" and item 4's "5 arrivals x 2 per cell". So "only" was false again, for
items 1, 2 and 4. The sweep row checked the new wording against the method's paragraph count, not against every part of
the comment that describes the probe.
Rule: When a fix narrows or widens what "the only record" (or any "only") points at, list every place in the text that
holds the thing it counts, and prefer naming the whole container ("this comment") over a part of it.

### 2026-12-15: "this comment is the only record" checked inside the comment only (#449, judge_design round 5, architecture)
r4 widened C15 to "so this comment is the only record of what they did", and the sweep row said "none outside the
comment is published". The design issue drafted in the same plan (section 3) is published too and records what the probe
did: "2 runs per case", "120 of 120 runs (3 per case; ... the document-load cases ran without one)", "With item 1's hold
routes installed", "18 runs, release at 1 s", "6 runs, never released", "read held 3 s". The commit message and the
code comment, both in the repo, record "released 1 s after the click" and "18 of 18 runs". Round 4's rule (name the
whole container) was applied to one container while the plan itself ships four texts. Three rounds went to one
"only" clause that the sentence does not need.
Rule: An "only record" or "nowhere else" claim is checked against every text the plan publishes (issue comment, design
issue, commit message, code comment) and every attachment; if a clause keeps failing and carries no information the
reader needs, drop it instead of re-scoping it.

### 2026-12-15: Dictated "why" comments carried numbers their own research contradicts (#455, judge_design round 1, architecture)
Design 1.2 dictated "The guard makes 4,724 awaited fs calls; one at a time they cost up to 3.5 s ... while libuv's pool
runs four at once". 3.5 s (3468 ms) is the whole test under load, YAML and zod included, and 257 of the 4,724 calls are
readEveryCourse's, which stays sequential; the walks the change overlaps took 754-2199 ms (research 2, and design 1.2's
own Times paragraph). Design 1.1 dictated "One `pack.entry` per entry cost 2-5 s of CPU"; research 2 measured 2151-5430 ms
of wall time, and its CPU-vs-wall probe shows 1130 ms of CPU for 2692 ms of wall. The dictated summarizer also books a
failure of the named test itself as "<file> (file failed to run)" in OTHER-AFTER.
Rule: Before dictating a comment with a number, put the research line it comes from beside it and check that the number
measures the same span (wall or CPU, which phase) the sentence says; prefer no count that grows with the course.

### 2026-12-15: Load-proof summarizer counted a repeated pair as new evidence, and the batch had no disk stop (#455, judge_design round 1, operations)
Design 8.7's read_log appends every `pair N complete` line to a list and uses its length as n, and the runner appends
to progress.log and overwrites p<NN>-<arm>.json on a rerun. A progress.log with pair 1 logged complete 20 times over
R0's one real pair printed `VERDICT A1=PASS A2=PASS A3=PASS` with exit 0. The design gives no procedure after exit 3 or
a STOPPED batch, so rerunning `1 20` (the obvious move) double-counts every pair already done. The batch also had no
free-space check although the clone, `.next` and turbo cache live on a 88 %-full disk, and 7.2 claimed the gate after a
20 s cool-down "mostly measures other sessions" when the 1-minute average keeps about 72 % of our own run's load then
(R0 pair 1: 20.63 at the end of the before run, 15.07 at the start of the after run).
Rule: A summarizer that turns log lines into a sample size refuses duplicate ids (ERROR, exit 2), the design states how
a partial batch resumes (new ids only, never a reused one), and every long batch has a free-space stop next to its load gate.

### 2026-12-15: E-nav holds every RSC GET "sent after the click" but releases only the ones seen so far (#451, judge_design round 1, architecture)
Section 5.2 step 2 holds every GET with `rsc: 1` to the course path sent after the click, "prefetch or not", step 5
waits for any one of them, and step 7 releases the list as it is then. Nothing turns the hold off, so a request that
arrives after step 7 is held until the `finally`. A hover prefetch of the breadcrumb (Playwright's click hovers first)
can satisfy step 5 before the navigation's own request; Next 16.4.5 sends that request separately (segment cache:
`navigateToUnknownRoute` or `navigateUsingPrefetchedRouteTree`, `app-router-state.js:73-110`) and waits for an
in-flight prefetch before committing (`e2e/held-navigation.ts` note on `render-tree.js:671-690`). If the navigation
request lands after step 7, the fixed build never commits and the test goes red without a bug. The repo's own helpers
(`held-navigation.ts`) already tell the navigation request (`rsc: 1`, no `next-router-prefetch`) from prefetches.
Rule: A browser-side hold in an e2e names the exact request class it holds (by the headers the repo's helpers already
use), says when the hold is armed and when it is disarmed, and the wait before a release waits for the request that
release must free, not for any member of a wider class.

### 2026-12-15: The fix left RetryButton's `id` doc describing the bug, and the design had no AC73 row list (#473, judge_design round 1, architecture)
The design moves lesson-text's error target from the button to the new h2 and keeps `id={retryId}` as an e2e hook, but
`lesson-text.tsx` is the only caller that passes `id`, and its doc at `retry-button.tsx:120` says "for a composition whose
error target is the button itself". After the fix no composition is, so the comment is false and still recommends the very
pattern #473 removes; "retry-button.tsx is not touched" was taken to cover its comments too. The design also mapped no AC73
sentence to a test: `<title>` unchanged is not mentioned at all, and the hidden-panel and Safari-press sentences are answered
only in the research, so the tester's Design conformance block has nothing to copy. AC106 (a text error "Повторить" during a
held Back, FU34) names the same control and gets no row either.
Rule: When a fix changes what a prop is used for, grep every caller of that prop and reread the prop's doc; a frozen file can
still need a doc line. Every design for a page with acceptance notes lists each AC sentence it touches with its test id or
"not tested, because ...".

### 2026-12-15: The browser-evidence step and the test commands were not runnable as written (#473, judge_design round 1, operations)
Design 4.3 has the tester "re-run the research's scratch repro on the fixed tree", but the scratch spec's keyboard #2 step
presses Enter wherever the last failure left focus and awaits the refresh; with the fix that is the h2, Enter starts no
retry, and the test hangs to Playwright's 30 s timeout. The spec only logs, so on an unfixed tree it still reports
"6 passed", and the scratch clone at 283d6e6 cannot get the coder's uncommitted fix by git, so nothing ensured the stack
image was built from the fixed file. Section 5 said the answer may be queued "before or after the press"; refreshRetriedPage
throws RetryAnswerNotQueuedError after it (measured). The typecheck command `exec tsc --noEmit` fails on a fresh tree
without `next typegen` (PageProps/LayoutProps), the worktree has no node_modules, and lint was "whichever CI runs".
Rule: Every command and evidence run a design hands the tester is either rehearsed as written or written as CI runs it
(`pnpm lint`, `pnpm typecheck`, `pnpm test`, with install and preconditions named); an evidence run asserts the new
behaviour so it goes red on the old tree, and names how the fixed source reaches the tree it builds.

### 2026-12-15: The focused vitest command fails on a fresh install, and the clone tweak omits its exit (#473, judge_design round 2, operations)
Revision 2 section 8 gives `pnpm install --frozen-lockfile` then `pnpm --filter @academy/web exec vitest run
components/lesson/lesson-text.test.tsx`. On a fresh clone at 283d6e6 that run fails before any test with "Failed to
resolve import @academy/lesson-schema/schema": the package exports only `dist/`, which is gitignored and built by turbo's
`^build` dependency, which `pnpm test` gets and a direct `exec vitest` does not. The red-first order of section 5 uses the
same command. Section 7 item 5 says the clone's `run_e2e_stages` "returns into the script's teardown", but a `return`
resumes the main script into the probes and red runs; the rehearsed clone needed a second edit, `exit "$status"` after
`run_e2e_stages`, which the design does not name.
Rule: A focused command that bypasses turbo names the `^build` it skips (`pnpm --filter @academy/lesson-schema build`)
and is run once on a fresh clone; a clone-only script tweak is given as the diff that was rehearsed, not as prose.

### 2026-12-15: Section 8's real-browser measurement named no stack, URL or sign-in (#474, judge_design round 1, security)
The design pinned E9 to `isolated-stack.sh t31|t32`, but its section 8 asks for a "before and after" Chromium
measurement on the repo course's lesson page without saying which running app serves it or how the browser signs in.
The isolated stack tears down at the end of its run and has no keep mode, so the only app with the repo course that is
up "before the change" is the owner's `academy` stack, and signing in there or starting a local web needs the owner's
credentials or the root `.env` (BETTER_AUTH_SECRET). A step that cannot run inside the given constraints invites a run
outside them.
Rule: Every measurement or test step in a design names the stack it runs on (an `isolated-stack.sh` slot, or a static
HTML probe that needs no app), the URL source and the credential source (the stack's generated seed); a step that has
none of these is rewritten or dropped.

### 2026-12-15: The unit test's named red assertion cannot go red (#474, judge_design round 1, architecture)
Design 5.1 makes `getAllByRole("listitem", { hidden: true })` length 3 the assertion that goes red on the old
markup ("expected 3, received 5"). The old separator `li` carries `role="presentation"`, and Testing Library takes an
explicit role over the implicit one, so that query returns 3 on the old markup too (measured: @testing-library/dom
10.4.2 with jsdom 30.1.3 on the old 5-`li` markup, `hidden: true` 3, default 3, `li` elements 5). The test still goes
red, but only at assertion 4, and the design's red evidence names a failure the coder will never see. The claim came
from the research and was carried over unmeasured while every layout claim was measured.
Rule: Every assertion a design names as the red guard is run against the old markup in a probe before the design
cites it; an explicit `role` on an element changes what a role query counts.

### 2026-12-15: The red-proof step dictates a failure output that the run cannot print (#474, judge_design round 1, operations)
Operations measured the same defect as the architecture entry above, on its own: 3 list items with and without
`hidden: true` on the old markup. The operational cost is in 5.1's procedure. The coder must "paste both outputs" and
compare them with "fails at assertion 1 with expected length 3, received 5". The real red run fails at assertion 4,
so either the coder reports a mismatch or a tester accepts a red run that does not match the plan. The e2e red proof
in 5.2 was probed and matches: stub separator 2 at 54 of 56 widths, long-name course 0.
Rule: A red-proof step that names the failing assertion and its message quotes a probe run on the old markup, the
same way the e2e red proof does.

### 2026-12-15: The run plan leaves no way to take the ADR-0006 app screenshots (#474, judge_design round 2, architecture)
The diff changes the lesson page, which has `design/pages/lesson/`, so the tester owes a Design conformance section
(ADR-0006 item 5: app and prototype at 375 and 1280, light and dark, every relevant AC marked). Revision 2 says
"Run: only `isolated-stack.sh t31 --e2e`" and "No measurement runs against any app outside these two runs", and never
mentions the conformance section, `--design-shots=<dir>` (isolated-stack.sh:7, :517-523, design-shots.spec.ts, which
shoots the stub lesson at 375 and 1280 in both schemes) or the ACs the breadcrumb touches (lesson AC76, F22.1 at
acceptance.md:308, the Components row at :423). Followed literally, the tester can either skip conformance (a judge_code
FAIL) or take the shots on an app the design rules out.
Rule: When the diff touches a page under `design/pages/`, the design names the conformance run (the isolated slot with
`--design-shots=<absolute dir>`) and lists every AC that grep finds for the component, and its "only this run" wording
includes that flag.

### 2026-12-15: The mentor's safety from learner config was argued by tool reachability, not by what the CLI starts (#37, judge_design round 1, security)
Design D2, F17 and R7 accept that `enabledPlugins` / `extraKnownMarketplaces` (and skills, agents) from the learner's
`--add-dir` work dir are loaded and call them "unreachable" because `--tools "Read,Glob,Grep"` has no Skill/Agent tool and
`--disallowedTools "mcp__*"` blocks MCP calls. A plugin's MCP server (stdio command) is a process the CLI starts at session
start to list its tools, whatever the permission rules say; it would run learner-chosen code as the slot uid with
`ANTHROPIC_API_KEY` in its env, beside `$s/checks`, and with the CLI's stdout fd reachable, so it could print a forged
passing result JSON. The facts file never says that `--bare` skips plugins or MCP servers (only "hooks, plugin sync"),
the integration rows use a fake CLI, and D6 ("the mentor runs no learner code") rests on the unmeasured claim.
Rule: When learner-controlled config reaches an agent CLI, list everything that config can make the CLI start (MCP and
LSP servers, plugin binaries, helpers like apiKeyHelper, statusLine), not only what the model can call, and measure on
the image with a planted marker that none of them runs.

### 2026-12-15: The real agent CLI was measured as the image user, but runs as a slot uid with no passwd entry (#37, judge_design round 1, architecture)
The facts file measured `/opt/claude/bin/claude -p ... --bare` with `docker run --rm --network none -e HOME=/tmp`, which
runs as the image's `USER 1000:1000` (passwd entry `learner`) on a writable rootfs. The design runs it as slot uid
2000-2003, which has no passwd entry (identity.ts:85-86), on a read-only rootfs, with cwd and HOME in the 0700 slot dir.
Every planned test uses a fake CLI, the isolated e2e image has no CLI (D10) and the owner run is optional and after the
deploy, so a CLI that crashes or prints a non-JSON line under those conditions makes every rubric run an uncounted
`mentor: no-verdict` and nothing before the merge can show it.
Rule: When a design runs a real binary under conditions its tests replace with a fake, measure the real binary once in
the exact exec shape (uid, rootfs mode, env, cwd, generated argv) before relying on its output contract.

### 2026-12-15: Mutant M5 "route skips redaction" was matched to a test that need not touch the route (#37, judge_design round 1, architecture)
Design step 3 defines U-redact as "an end line holding the key and its JSON-escaped form leaves only the marker", which
a test of the existing `AgentKeyRedactor` alone satisfies. Written that way, M5 (the route forgets to wrap the sink)
leaves U-redact green, and U-route checks only `withAgentKey`.
Rule: For each mutant, the red test named must call the code the mutant edits; say which entry point the test drives.

### 2026-12-15: New service env vars dictated without reading the tests that pin compose, defaults and the VPS rules (#37, judge_design round 1, operations)
Design D8/step 4 has compose pass `${WORKSPACE_MENTOR_MODEL:-}` with "empty = default", while U-compose
(`services/workspace/test/unit/compose.test.ts:140-151`) requires every `${VAR:-x}` to equal `CONFIG_DEFAULTS[VAR]`
and counts exactly 10 compared defaults, and pins the whole environment block. Step 3 adds the keys to config.ts and
step 4 adds compose and .env.example, so step 3 is red on U-compose and U-env-example although the plan says each
commit is green. The VPS rule grammar for the budget was left open, and `deploy.py` stops web before `compose up`, so a
value the VPS accepts and the service refuses is an outage at deploy (the reason `config.py:24-26` repeats the key's
length).
Rule: For every new env var, grep the tests that read CONFIG_VARIABLES/CONFIG_DEFAULTS, compose and RULES, dictate the
exact compose form and the shared value grammar, and put config, compose and .env.example in one commit.

### 2026-12-15: The probe script's positive control has no bound, and its one measured run hung (#37, judge_design round 2, operations)
Step 7 makes `mentor-cli-probe.sh learner-config` a merge gate and the F5 bump procedure: "run once with cwd = slot
dir ..., once as the positive control; exits 0 only if the control left at least one marker". Measurement A, cited in
the same design, records the control as "hung > 2 min (killed)", and the design gives the control run no time bound, so
the script as designed never ends. A bound added on the host (`timeout docker run --rm ...`) is no fix either: the
markers live in the container's `/tmp` and go with `--rm`, so the control would show none and the gate would always
stop the work. Rehearsed: `timeout -s KILL 30` around the CLI inside the container gives exit 137 after 30 s and lists
marker-apikeyhelper, marker-settings-hook and marker-top-mcp.
Rule: For a script that repeats a measurement, read each measured row's outcome (hung, killed, exit code) and write the
bound and where it runs (inside the container when the evidence lives there) into the design.

### 2026-12-15: Walk procedure's only answer to a known Docker Hub outage was BLOCKED (#223, judge_design round 1, operations)
Design 9.3 recorded that the daemon got EOF fetching `docker/dockerfile:1` and told the tester to report BLOCKED,
with a half-sentence about a dev-server fallback beside it. The outage was still there at review time, so the walk
(W2-W13) and 9.4's isolated-stack.sh could not run at all. Only the web Dockerfile carries the syntax directive; the
workspace Dockerfile already builds with the daemon's built-in frontend, and a compose override pointing web's
`build.dockerfile` at a scratch copy without line 1 built both images offline in 33 s.
Rule: When a rehearsal hits an environment failure, find and rehearse a runnable fallback for the same evidence
before handing over; BLOCKED is for failures with no workaround, not for the first one seen.

### 2026-12-15: The form mapping names an error code the endpoint never sends (#223, judge_design round 1, architecture)
Design 5 maps 400 `INVALID_EMAIL` to the malformed-email field error on sign-up and change-email. In BA 1.7.14 those
bodies (and request-password-reset, send-verification-email) declare `z.email()`, so better-call rejects a malformed
address before the handler with 400 `VALIDATION_ERROR` (better-call error.mjs:123-131); sign-up.mjs:151's
`INVALID_EMAIL` is unreachable. The browser's `type=email` accepts `anna@localhost`, `a@b`, `a.@example.com`, which
zod 4.6.7 refuses (probed), so those inputs pass the client check and land on a code no row maps. No design row
said what an unmapped refused code shows either.
Rule: Every error code a design maps is traced to the throw that sends it for that request path (body schema first),
and every response mapping has a row for "any other refused code".

### 2026-12-15: Grader tests spawn whatever `python3` the host has, and one row needs 3.11+ (#75, judge_design round 1, operations)
Design section 11 spawns a bare `python3` with the caller's PATH and says the grader uses "the stdlib of Python 3.12".
On the machine the tester runs on, `python3` is /usr/bin/python3 3.9.6: it has no int digit limit, so
`json.loads` takes a 5000-digit number and the G11 row "integer over Python's digit limit" must go red in T2/T3,
while CI (3.12) stays green. Any 3.10+ syntax in the grader would turn every G test red on that host too.
Rule: A test that runs an external interpreter names its minimum version and either picks that interpreter or fails with a clear message, and no expected result may depend on a version-only behaviour of an unpinned interpreter.

### 2026-12-15: Crash guard and moved e2e assertion that cannot go red (#75, judge_design round 1, architecture)
F4 names P1 as the guard against a grader crash, and the P1 row says it is red on "a crash path". P1 asserts only
the exit set {0,1,3}, empty stdout on exit 1 and the header on exit 3. An uncaught Python exception exits 1 with
empty stdout and the traceback on stderr, so it passes P1. The harness never reads stderr. A crash on malformed input
turns an uncounted format error (exit 3) into a counted attempt, and nothing would see it. PG3's new "no region named
checkRegionHeading" is the E-ac103 line the e2e loses, but course-pages.test.tsx mocks both `CheckBarSlot`
(returns null) and `readFirstCheckState` (resolves null) at :72-75, so no mutant of the gate can turn it red.
Rule: For every test a design names as the guard of a failure mode, write down what the failure looks like on the
channels the test reads (exit code, stdout, stderr, DOM with the mocks in place). If the failure and a correct outcome
look the same there, change the assertion.

### 2026-12-15: Conformance AC list left out the ACs of the hunks and tests the design edits (#35 catalog statuses, judge_design round 1, architecture)
Section 6 lists AC3, AC5, AC7, AC9 and AC12. The page.tsx hunk the design rewrites sits under comments citing AC8
and AC18, and its `Promise.all` now runs the progress read on the course-error branch too (AC15, AC16, AC18 from
#220). The design edits course-retry-focus.test.tsx, which is the catalog AC18 guard (its header says so), and
changes several-courses.spec.ts:169, the E3 test of AC11 and AC14, whose Tab order includes the prerequisite links
that progress can now remove. None of these ACs has a row, so the tester would copy a short list again (#409, #445).
Rule: Before handing over a conformance list, grep every file and test the design edits for `AC<n>` and give each
AC found a row, even when the answer is "unchanged, guarded by <test>".

### 2026-12-17: Quiz answer-key guard planned as a string canary in `correct` (#36, judge_design round 1, security)
The design guarded "correct never reaches the browser before pass" with a CANARY string in the fixture's
`correct` list. `correct` holds option ids, the QuizFile refinement requires every one to be an option id, and
option ids are sent to the browser as the answer vocabulary. So the canary either appears in a correct view
(the test fails on good code and gets dropped) or the fixture is not a valid QuizFile (the view is never built
and the test passes vacuously). The 24-char e2e fragments cannot see short ids either, so the key leak had no
guard that could fail.
Rule: A leak guard for a value that is also public in another role (ids, indices, order) is structural or
differential (views of two quizzes differing only in that value are equal), never a string canary.

### 2026-12-17: "Shipping quiz only changes evaluations written from now on" with a startup recompute in place (#36, judge_design round 1, operations)
Design section 2 D1 said there is no recompute and shipping the kind affects only new writes. The web start
recomputes every lesson_progress row (lib/progress/recompute.ts, ADR-0007 rule 7 step b), and the research
had noted it. With quiz counted, a stored not-passed lesson whose command check is closed and whose quiz is
untouched derives in-progress, so the first start of the new image moves it from not-passed to in-progress
with no learner action (probe: base derives not-passed, the section 4 rules derive in-progress). Only the
completed case was pinned (I-q11). Separately, section 7's list of tests that change missed
e2e/lesson.spec.ts:230-231 (exact tab list on the first lesson, which has a quiz) and
course-pages.test.tsx PG3 (10.4 ran `vitest run lib components`, not app/).
Rule: When a change alters what a rule counts, say what the startup recompute does to each stored status on
the first start and pin each transition with a recompute integration test; measure the red-test list over
the whole suite (`pnpm test` and the e2e specs that assert exact tab or count lists), not chosen folders.

### 2026-12-17: Client state of the quiz panel placed in an unmounting Radix tab (#36, judge_design round 1, architecture)
Section 6 puts the controlled QuizPanel (answers and the QuizView a send returns) inside a new TabsContent of
lesson-tabs.tsx. Those TabsContent carry no forceMount, and Radix unmounts inactive tab content, so switching to
Задание or Проверки and back (or "Пройти квиз") remounts the panel from the page-load QuizView: unsent answers are
lost (quiz.md "Requirements for #36" item 9, AC54 last clause, not in the gap list) and after an answered send the
panel shows the old attempt number, whose next send is refused as "квиз изменился в другой вкладке". Separately,
5.3 b (insertLessonStarted) runs before the refused/invalid branches, so an invalid or crafted first send writes
enrollment and an in-progress lesson_progress row against grid row 10 and the ADR-0007 #36 item 2 "writes nothing";
and check-run-page.ts / check-run.spec.ts edits sit in commit 3 while quiz ships in commit 2.
Rule: For every client component placed in a tab panel, say where its state lives across an unmount (Radix
unmounts inactive TabsContent); write nothing (progress row included) before the last refuse/invalid branch; put
every test a shipped-set change turns red into the commit that changes the set.

### 2026-12-17: Commit-2 e2e red list missed the unscoped check row locator (#36, judge_design round 2, operations)
Section 7.1 built the e2e list of commit 2 by grepping specs and helpers for counts, tab lists and status texts, not
for locators that assume one counted check. check-run.spec.ts:91-100 `openCheckRow` uses
`page.locator("[data-check-row]")` and `"[data-check-row] + div"` with toBeVisible and click. Counting the quiz gives
intro-cost-economics two check rows (check-rows.tsx:45-46 renders counted checks only), and a Playwright probe with
two rows fails "strict mode violation: locator('[data-check-row]') resolved to 2 elements". E-check-fail (:117) and
E-check-pass (:234) go red in commit 2 and stay red after commit 3, which still shows the quiz row in Проверки.
Rule: When a change adds counted checks to a lesson an e2e spec uses, grep every spec and helper for unscoped
selectors of per-check elements (`[data-check-row]`, row panels) as well as for count texts, and put each edit in the
commit that adds the check.

### 2026-12-17: Evidence plan relied on a re-run of #503's CI to test code merged after it (#217, judge_design round 1, operations)
The design's two-course proof was "#503's CI re-run after merge". A GitHub re-run reuses the GITHUB_SHA and
GITHUB_REF of the original event, so a re-run of #503's pull_request run checks out the old merge commit of
e1663ce into the old main, without D1, and E1 fails the same way. Only a new pull_request event (main merged into
#503's branch, or a push to it) builds a merge commit that holds the fix.
Rule: When evidence depends on another PR's CI seeing a change merged later, plan a new run on an updated head
(update the branch, then read the new run's SHA), never a re-run of an existing run.

### 2026-12-17: Evidence plan named reporter outputs that a green CI run does not keep (#217, judge_design round 2, operations)
Section 4 (V1) and section 8 said to read "E1 ran and passed, expecting two ids" from the github annotations or
`apps/web/test-results/course-unreadable.json`. The github reporter names no passed test (playwright.config.ts:114), the
e2e-report artifact holding that JSON is uploaded only `if: failure()` (ci.yml:543-552), and no reporter records the
expected array of a passing assertion. On the green run the plan needs, none of the named sources exists.
Rule: For every evidence source an evidence plan names, check in ci.yml that it is printed or uploaded on a passing run,
and say how each claimed value (count, ids) is read from it.

### 2026-12-17: Green-run count criterion left out the setup project (#217, judge_design round 3, operations)
Round 3 made E1's proof "course-unreadable report counts prints unexpected=0 skipped=0 with expected equal to the
number of tests in course-unreadable.spec.ts plus course-states.spec.ts". Those files hold 15 + 13 = 28 tests, but the
chromium project depends on setup (playwright.config.ts:129), so the run and its JSON stats also count
auth.setup.ts: `--list` prints "Total: 29 tests in 3 files", and #503's red run had 28 passed + 1 failed. A green run
prints expected=29, which the stated rule reads as a mismatch.
Rule: When a count is the evidence, take the expected number from `playwright test --list` of the exact CI command,
dependency projects included, and write that number into the plan.

### 2026-12-18: #521 design missed ADR-0006 evidence and deviation rules
Shots were planned at 1440/375 while ADR-0006 item 5 requires 375 and 1280; no "Design deviations" list with follow-up DESIGN issues was planned; the no-env bar's client state was not seeded from the server-known tab (hydration flash); the phase table put "К вопросу 1" and navigator "К отправке" in the wrong From states; §13 kept a PR split the orchestrator had ruled out.
Rule: before handing over a design for a page with design/pages/<slug>/, check it against ADR-0006 item 5 (widths, deviations list) and seed every client state the server already knows.

### 2026-12-18: Design kept a token re-copy commit already merged into the base branch, no rebase plan after a squash-merged base (#521, judge_design round 1, operations)
The design planned commit 1 as the token re-copy while #522 had already put the same six lines on
origin/docs/517-quiz-visual (c1f80e0), and said "merge after #519" without the rebase --onto that a squash-merged base
PR needs, so the PR would keep #519's commits and design files in its diff.
Rule: Before fixing a commit series, `git fetch` and compare HEAD with the base branch's tip, and state the rebase step for a base PR that will be squash-merged.

### 2026-12-18: Round 2 load row, required prop and e2e split checked against neither the flow text nor the callers (#521, judge_design round 2, architecture)
The phase table sends a load of an open quiz with a result to the summary, while quiz.md "Which view shows" says
anything but a stored view shows question 1 and AC127 says a reload after an answered send shows question 1. Commit
3 makes `hasEnvironment` a required LessonTabs prop, but checks-tab.test.tsx:145 and lesson-tabs.test.tsx:15 render
LessonTabs and are typechecked, and the commit list edits neither (section 11 names pane-switch and lesson-layout
tests, which never render it). Q3 moves to the new flow only in commit 5, so commits 3 and 4 break it. Q7 covers one
of the three presses AC126 lists.
Rule: For every load/initial row of a state table, quote the flow's "which view shows" text; for a new required
prop, `grep -rn "<Component"` and put every hit in the same commit; for each commit that changes a flow, list every
existing e2e test that walks that flow; for an AC that enumerates cases, the test covers each case or the deviation
list names the missing one.
### 2026-12-18: A DNS-first lookup for the DB host sends `localhost` and hosts-file names to the network's resolver (#36 AC68 follow-up, judge_design round 1, security)
Design section 1 puts `Resolver#resolve4` (c-ares, which reads no `/etc/hosts`) before `dns.lookup` for every DB host
name and falls back only when DNS gives no answer (F1, F3: "c-ares answer wins"). The repo's own dev URL is
`postgres://academy:academy@localhost:5432/academy` (.env.example:10), used by `pnpm dev` and `pnpm seed` through
createDb. Today `localhost` comes from the hosts file; with the design it is answered by whatever DNS server the
developer's network gives, and resolvers that answer every name (NXDOMAIN redirection, captive portals, a hostile Wi-Fi)
would send the DB connection, with the user name, all queries and data, and a cleartext password if that server asks
for one, to a remote host. No TLS is in use to catch it. T2 even encodes the assumption by stubbing the resolver to fail
for `localhost`. The same order silently overrides any operator pin of the DB host in `/etc/hosts` or `extra_hosts`.
Rule: When a design swaps the system resolver for another one, list each source the system resolver consults before
DNS (hosts file, RFC 6761 `localhost`, search list) and keep every name those sources answer off the new path, with a
test whose DNS stub answers a different address for that name.

### 2026-12-18: "No cache" claimed for a c-ares Resolver without pinning whether Node turns c-ares's query cache off (#36 AC68 follow-up, judge_design round 1, architecture)
Design K5 and F8 say the new DB host lookup keeps "no cache, no state", and section 2 rejects "cache the DB address"
because a recreated `db` container with a new address would cost a 5 s connect timeout. The lookup goes through a
`dns.Resolver` (c-ares). c-ares has had a TTL-honouring query cache, on by default, since 1.23, and Docker's embedded
DNS answers container names with TTL 600. Whether Node 22.23.4 turns that cache off for its channels is not among the
assumptions a-e of section 0, not pinned by a source line, test or measurement, and the A/B never recreates `db`. If
the cache is on, the design has the exact stale-address failure it used to reject an alternative, for up to 10 min.
Rule: When a design states that a library path holds no cache or state, and that property is the reason an
alternative is rejected, list it as an assumption and pin it from the installed runtime's source or a measurement.

### 2026-12-18: Design stated a c-ares timeout bound and an A/B plan without running either (#36, judge_design round 1, operations)
The AC68 design said `new dns.Resolver({ timeout: 1_000, tries: 1 })` gives up "at most 1 s", leaving 4 s of the 5 s
connect bound. In node:22.23.4-alpine the first queries in a process time out at 1991 and 2003 ms (Node's c-ares
timer ticks once a second), and a first query whose event loop is blocked for 1.2 s or more times out although the
answer arrived. The A/B also named the researcher's harness without its inputs: loop5.sh runs the deleted
`ac68-diag` spec unless the plan item names `handover`, stack2.sh:597 needs DIAG_COMMIT under `set -u`, and the base
side's checkout was not described.
Rule: A timing bound in a design is measured on the target image before it is written, and a measurement plan that
reuses a harness names every input that harness reads and the spec it runs.

### 2026-12-18: Tester evidence ran a filtered web test in a fresh worktree without building its workspace deps (#520, judge_design round 1, operations)
plans/520-token-recopy-design.md "Tester evidence" goes from `pnpm install --frozen-lockfile` straight to
`pnpm --filter @academy/web test` and calls it green. In a fresh worktree @academy/lesson-schema has no dist (install
warns about the missing dist/cli.js), so 43 of 138 test files fail to load with "Cannot find package
'@academy/lesson-schema/schema'" whatever globals.css holds. After `pnpm exec turbo run build --filter='@academy/web^...'`
the same command gives 138 files / 2695 tests passed. The rule at line ~3608 of this file already says this.
Rule: Every filtered pnpm test/build/exec step in a tester plan is preceded by `pnpm exec turbo run build --filter='<pkg>^...'`.

### 2026-12-15: A command dictated for the production VPS had no disk check, no cleanup trap and a probe that cannot fail (#462, judge_design round 1, security)
Section 8.4 hands Stepan a script for the VPS that writes 1000 MB to the Docker data disk, the disk that also holds the
database volume, without checking free space, under `set -eu` with no `trap`: any failed step exits with `r462-w`
(`sleep infinity`, no limits) and the 1 GB volume left behind, while the text says it "removes them". Its helper probe
is silent on failure (`curl -s`, `>/dev/null`): a refused helper create or an API version the daemon rejects makes the
archive 404 at once, and the exec create then answers fast, which reads as the expected "tens of milliseconds" result.
The same design also says a mistaken start of the helper "gets no more than a workspace's own exec gets" while the
helper has no cgroup limits and runs the image's ENTRYPOINT first, and that a busy reset loses "nothing running" while
`manager.remove` drops the start record before the call, so the next check stops the container.
Rule: A command for a production host checks free space before it writes, cleans up in a `trap` on every exit, and
fails loudly on every HTTP call it relies on; every probe in it is run once with its target missing to show it can
report a failure. An isolation or loss sentence is checked against every field of the spec and every line the caller
runs before the call.

### 2026-12-15: A per-workspace mark with one untested exit, and ADR text that dropped the worst measured case (#462, judge_design round 1, architecture)
Section 2.4 sets the `#capturing` mark before the first await and clears it in `openProjects`' catch and in `close()`,
and step 2 also clears it on the `no-container` return. No U-hx row, no mutant and no section 12 claim covers that
return, although a leaked mark makes every later `DELETE W` of that workspace answer `workspace-busy` until a restart.
The replacement text for ADR-0010 item 8 and ADR-0013 item 10 says removing the helper after an early end waits "about
2 s", and section 3.4 bounds the shutdown drain by it, while the ADR text being replaced records 8-11 s for the same
release (#327). The ADR-0013 item 7 addition says no user-lock holder "waits for a lock that a check needs", while
section 4 row 12 says the capture's container inspect can wait behind a stop.
Rule: For every in-memory mark, list each exit of the function that sets it (returns as well as throws) and give each a
test row and a mutant. A replacement ADR sentence keeps or cites every measurement the replaced sentence held, and is
checked against the design's own timeout table.

### 2026-12-15: New 409, VPS command and gates judged on the happy path only (#462, judge_design round 1, operations)
The design turns `DELETE W` during a capture into 409 `workspace-busy` and justified it with "a capture of up to 120 MB
took under 1 s", while the issue's own table has 3.5-12.4 s at 500 MB-1 GiB and the base waits for the read and
succeeds; web gives up after 3 tries in 1.5 s. The AC7 command pauses the read 4 s, so it prints 3.6 s at 10 MB (the
issue measured under 0.1 s), cannot tell a failed helper create from a working one, and leaves its objects on any
failed step. G2's break (an unused import) passes `biome check`; G5 assumes a committed branch, and on the usual
uncommitted tree it tests the fixed source and `git restore` discards the harness edit; its `rc=1` is also what vitest
returns with no test file. The gates assume an installed worktree with `lesson-schema/dist` built.
Rule: A new error answer is compared with what the base does for the same request at every size the issue measured.
Every procedure literal (VPS command, gate, break) is run once on its pass case and once on a broken case before it goes
into the design, on the tree state the pipeline actually has at that step.

### 2026-12-15: DELETE W's helper inspect waits for the read, but the texts say the container goes at once (#462, judge_design round 2, architecture)
Round 2 orders `DELETE W` as: inspect container, volume and helper, then remove container, helper, volume. A container
inspect takes Docker's per-container lock, which a streaming archive holds (the issue's premise, P3: 8.2-9.4 s), so
the helper inspect waits for the whole read before anything is removed. Section 3.2 still says "the container goes at
once [M: 113 ms]", the stalled row and F13 say the container is gone and the helper and volume stay after a 503, claim
1 of section 12 counts the forced container remove as not waiting, and the ADR-0010 item 8 text says DELETE "removes
the helper while the archive streams" citing P17, a probe that sent the remove directly. Reconcile's `#gcInspect`
waits the same way, outside the helper lock. The ADR-0007 text also says the old waits "now apply only to DELETE W",
while table 4b has the next capture and reconcile waiting too, up to 19.0 s, not the 11 s it lists.
Rule: For every sequence of Docker calls the design dictates, walk each call in order against the locks Docker holds
at that moment (inspect included), and cite a measurement only for the sequence it actually ran. Every "only" in a
dictated ADR text is checked against the design's own wait tables.

### 2026-12-15: Helper removal without `v` leaves the image's anonymous volumes on every capture (#462, judge_design round 2, security)
Round 2 creates and force-removes one helper container per capture from the workspace container's image, and section
2.2 marks its disk cost "[INF] one created container's metadata and an empty writable layer". An image that declares
`VOLUME` gets an anonymous volume at create time, filled with the image's content at that path, and
`DELETE /containers/<id>?force=true` without `v=true` leaves it (measured, judge round 2: throwaway image with
`VOLUME /data`, a never-started helper as in 2.1; the anonymous volume held `/data/f` after the forced remove; with
`v=true` it was gone and the named workspace volume stayed). `WORKSPACE_IMAGE` can be any image (the premise of round
1's `Entrypoint: []` fix), so a learner who runs checks repeatedly adds one volume per capture to the disk that holds
the database volume. The base leaks the same once per workspace; the design multiplies it per capture.
Rule: For every Docker object the design creates per request, list what Docker creates with it (anonymous volumes
from image `VOLUME`, network endpoints, exec instances) and state how each goes away; an "[INF]" cost line is
measured with an image that has the feature, not only with the default image.

### 2026-12-15: S1 printed as literal but stopped at its first step, and DELETE W timed from single calls (#462, judge_design round 2, operations)
Round 2 printed S1 as "literal commands" and marked it "not rehearsed". It cannot get past startup.
`WORKSPACE_SERVICE_SECRET` is 30 characters and `config.ts` requires 32, so the service exits and the `until curl`
readiness loop spins forever. `jq -r .workspace.containerId` reads a field that the flat `PUT W` body
(`routes.ts:21-32`) does not have, so the fixture is never written. In the same round, section 3.2 says
`DELETE W` removes the container "at once [113 ms]" during a capture and that the stalled case leaves "the
container gone". Both come from a direct container remove. The designed sequence inspects the helper first, and an
inspect of a container waits while its own archive streams (judge measured 13.8 s during a paused helper read). So
nothing is removed until the read ends, and the stalled case leaves everything in place, as on the base.
Rule: An unrehearsed literal command is still checked line by line against the code it calls: config rules,
response fields, names, and every loop's exit. A timing claim for a composed path is derived from that path's real
call order, not from a single measured call.

### 2026-12-15: A mutant table claimed a typecheck and a double red that the design's own types and test order rule out (#462, judge_design round 3, architecture)
Section 9 says every mutant in `src/` builds through `tsc`, but the design itself makes `dockerode.d.ts` declare
`remove(options: { force: boolean; v: boolean })` with `v` required, so H20 ("the engine passes only `force`") is a
TS2345 error; P26 rehearsed only H18's call shape. The same change leaves the doc comment one line above it,
"`v` is never passed, so a remove never takes a volume", false, and section 11 counts that file as +1/-1. Section 7
and cut 6 justify folding I-462-container-gone into I-462-start with "H1 reds both halves", but the row's first half
fails first under H1 and `valueOrFail` throws, so the second half (the only AC4 assertion) is never seen red.
Rule: For each mutant, write the mutated line against the declared types and the test's step order, and claim red
only for an assertion the test reaches under that mutant; when a declaration changes, reread the comment beside it.

### 2026-12-15: Gates rehearsed on a clean stand-in only: a destructive restore and a stale id list (#462, judge_design round 3, operations)
Section 13's G1 and G2 show red by appending to `src/docker/runtime.ts` and restore with `git checkout --` of that
file. The gates run on the finished tree before the commit phase, where runtime.ts holds the coder's uncommitted
+122/-15 lines, so the restore throws the fix away; P22 rehearsed it at b6c9a15, where the file was unchanged. Round 3
added U-engine-remove-v (the only test that `v=true` reaches Docker's query) but left G3's id list as it was ("G1-G4
did not change"), so G3 passes with that test absent.
Rule: Rehearse every gate's break and restore on a tree with uncommitted edits in the touched file, restoring from a
copy made before the break, never from git; when section 8 gains a test id, add it to every gate that lists ids in the
same round.

### 2026-12-05: Two follow-up gaps in the quiz-gate design (#224, judge_design round 1, operations)
(1) D8 and I2 say "leave the task.md sentences as they are", but task.md in 03/04, 03/05 and 05/05 tells the learner
to take the quiz as the last practice step, and five task.md time budgets list the quiz after the practice; behind
the gate those lines are read only after the quiz is finished. (2) ADR-0015 item 8 says content:validate checks the
one-quiz and key-format rules "(ADR-0001 item 6)", but item 6 does not list them, and I1 adds them without being asked
to amend ADR-0001, which item 7 requires of a format change.
Rule: For every new validator rule a design assigns to a follow-up issue, the issue body names the ADR-0001 sentence it
amends; for every order change, the migration lists every learner-facing file that states the old order.

### 2026-12-05: Quiz-gate unlock condition (d) left open to the quiz send itself (#224, judge_design round 1, security)
Gate condition (d) unlocks Practice for any attempt whose `included_check_kinds` holds a non-quiz kind, and ADR-0015
says ADR-0007 rule 5 applies unchanged. Rule 5 composes every counted, not-closed check into a run (and a passed quiz,
which spends no tokens, stays in it), so once the quiz is counted a quiz send built on the run start either carries the
command kinds and satisfies (d) after one failed send, or is itself refused as `practice-locked`. The ADR never says
a quiz send is not a run start nor that a practice run excludes the quiz, the #307 comment says rule 5 need not change,
and no #36 test checks that a failed send leaves Practice locked. The design also labelled 1 - (1 - p)^3 "over 3
sends" under a model with score-only feedback, which an adaptive guesser beats (#15's own simulation).
Rule: When an unlock condition reads a stored fact, name every writer of that fact and prove none of them is reachable
from the locked side; pin each such writer's input in the ADR and add a test that the locked-side action leaves the
gate locked. State every probability with the strategy it assumes.

### 2026-12-05: The quiz limit split scoped "at most 3" to ready lessons (#224, judge_design round 1, architecture)
Old ADR-0001 item 8 caps a quiz or bug-hunt `limit` at 3 at every status (schema.ts checks it outside the `ready`
branch) and separately requires `ready` lessons to declare it. ADR-0015 item 5 ("declares `attempts.limit` in every
`ready` lesson, at most 3"), the new ADR-0001 quiz sentence ("at most 3, declared in every `ready` lesson") and I1
("at most 3 and required in ready lessons") read as one ready-only rule, so "the same values" was not true of the
text and the I1 coder could move the cap inside the ready branch.
Rule: When a design moves a rule between documents, list each clause with its scope (status, kind) before and after,
and keep two clauses with different scopes as two sentences.

### 2026-12-22: A library option dictated without reading its installed type, and its normal-operation consequences walked for one case per code (#479, judge_design round 1, architecture)
The design put `closeTimeout` as an object-literal property of `websocketOptions.options` and claimed in section 4 that
"`@types/ws` types the option". `@types/ws` 8.18.2 `ServerOptions` (index.d.ts:329-353) has no `closeTimeout`, and
`WebSocketServerOptions` extends it, so the literal fails `tsc` with an excess-property error. Section 2 also said a
4001'd socket "is no longer the browser's current socket" and a retry "lands in the same end state": for a takeover by
another tab the 4001'd socket is that tab's current one, so a 1006 makes it retry and take the session back, and a
retry after a 4000 turned 1006 opens a new shell instead of the exited state. The 6.1 bundle (esbuild, ESM output of
CJS ws/fastify) also crashes at load on `require` of node builtins unless a `createRequire` banner is added.
Rule: For every option a design passes to a library, read the installed `.d.ts` that types that position as well as
the runtime source; for a change of close or timeout behaviour, walk every close code against the client's reaction
in each of its senders' scenarios (same tab, other tab, renewal) before writing "changes nothing"; smoke-run every
bundle a procedure builds on the host before dictating the container run.

### 2026-12-22: Tester procedure ran package scripts by `pnpm --filter` on a fresh worktree without the `^build` (#479, judge_design round 1, operations)
Section 6 has `pnpm install --frozen-lockfile`, then `pnpm --filter @academy/workspace test` and `typecheck`. The
service imports `@academy/lesson-schema/schema`, whose exports point only at `dist/`, git-ignored and absent in the
worktree; turbo's `test`/`typecheck` carry `dependsOn: ["^build"]`, a plain `pnpm --filter` does not. Steps 2, 3 and 5
fail on module resolution before any test of the change runs. The same rule is already in this file for #30-era seeds.
Rule: A tester procedure that runs a package script outside turbo builds that package's workspace dependencies first
(`pnpm exec turbo run build --filter=<pkg>^...`), or runs the step through turbo.

### 2026-12-22: Tester step expects an empty language grep over a package that legitimately holds Russian strings (#479, judge_design round 2, operations)
Section 5 step 7 says `rg '[а-яА-ЯёЁ]' services/workspace` prints nothing. On the base tree (3bd0b3b) it prints 38 lines
in grader/bug_hunt.py, test/unit/checks/bug-hunt-course.test.ts and bug-hunt-grader.test.ts: learner-facing grader
messages from #504, correct by design. A tester following the step reports a failure the change did not cause, or learns
to ignore the step.
Rule: Run every check a tester procedure dictates on the base tree before writing its expected output; scope a language
grep to the files the change touches.

### 2026-12-22: Dictated shutdown step list puts the server close after the grace it runs alongside (#479, judge_code round 1, architecture)
Design section 1 dictated main.ts:20-22 "end terminal sessions with 1001, give WebSocket peers
`TERMINAL_SHUTDOWN_CLOSE_MS` to answer, then close the server". The same design arms an unref'd timer and calls
`app.close()` at once, so the HTTP drain and the plugin's preClose start immediately and run during the 2 s; nothing
waits for the grace before the close. The header exists to state the shutdown order, and it now states a wrong one.
Rule: A dictated comment that lists steps with "then" is checked against the code's await points; a timer that is armed
and not awaited is written as "arm a deadline", never as a step the next one follows.

### 2026-12-22: The course-list context wrapped only the page, not the header that reads it (#530, judge_design round 1, architecture)
Section 3.1 and 3.2 put `FrameCoursesProvider` around `{children}` in `(app)/layout.tsx`, while `TopBar` (with
`MenuSheet` -> `FrameNav`, which reads `useFrameCourses()`) is rendered beside it, outside the provider. The design
still claims "the header's Sheet and the sidebar read the same value". Built as written, the "Меню" Sheet gets the
context default (no courses, or a throw), and no planned test compares the Sheet's items with the sidebar's (AC9
"the same items"), so the bug would ship green. Separately, section 9.3 listed the conformance report items without
the destructive button contrast that ADR-0006 item 5 names.
Rule: For every context a design adds, list each consumer and show it sits inside the provider in the layout tree;
copy ADR-0006 item 5's report items verbatim into the conformance plan.

### 2026-12-22: Spec edits moved "Главная" to the sidebar on pages that have none, and the commit series cannot build (#530, judge_design round 1, operations)
Section 8.2 replaced the banner's "Главная" with `sidebarLink(page, "Главная")` in `dashboard.spec.ts` :370 and in
`handover.spec.ts` `LINKS`, but both press it after arriving on a lesson page, which renders no sidebar; `handover.spec.ts`
`arrive()` also clicks the dashboard course block's h2 link, which the design deletes. CI's e2e-handover job runs on this
PR (`handover-scope.sh` matches `apps/web/*`) and the isolated command in 8.3 has no `--handover`, so the break shows
only in CI. Section 11 commit 4 replaces `toCatalogView`/`toDashboardPage` shapes that the pages rewritten only in
commits 5 and 7 still consume, and 3.5 requires `/courses` in the route list after commit 1, which adds no such page.
Section 9.4 asks for three e2e mutation runs with no command, while the only allowed e2e venue is a full isolated run.
Rule: For every locator a design moves, check each spec's starting page still renders it; run each commit's state
through typecheck before promising it builds; give every check its command and the commit it runs after.

### 2026-12-22: Consumer lists for the commit series came from a symbol grep, not a file-import grep (#530, judge_design round 2, architecture)
The round-1 fix promised "each old reader/builder/type deleted in the commit that removes its last consumer
(consumers named)", but section 11 commit 5 deletes `components/dashboard/course-progress.tsx` while
`components/account/my-courses.tsx:4` still imports `courseLineText` from it until commit 6, so commit 5 does not
typecheck. `lib/course/leak.test.ts` imports `toDashboardPage` (deleted in 6), `toCatalogView` and
`readOtherCourses` (deleted in 7) and is named as a consumer nowhere, so commits 6 and 7 break too. The per-commit
`git rebase --exec` gate would stop the push, after the series is already committed.
Rule: Before naming the commit that deletes a file or export, grep for every importer of the file path and of each
exported symbol (tests and e2e included) and assign each importer to a commit at or before the deletion.

### 2026-12-22: Commit series still does not build, and the run-A failure grep ignores turbo's prefix (#530, judge_design round 2, operations)
Section 11 commit 5 deletes `components/dashboard/course-progress.tsx` while `components/account/my-courses.tsx:4,100`
imports `courseLineText` from it until commit 6. Commits 4 and 5 also change `NextLessonView` (`firstOutcome` added,
`type`/`moduleTitle` removed) while the `toDashboardPage` section of `lib/course/view.test.ts` (:259-305, kept until
commit 6) still `toEqual`s the old card and block shapes, and no commit lists that edit. Section 9.4 run A greps
`'^ +[0-9]+\) \['`, but the isolated e2e stage runs `pnpm test:e2e` through turbo, which prefixes every line with
`@academy/web:test:e2e: `, so the grep prints nothing on a real failing log (the same miss as the #180 entry above).
Rule: For each commit, list every test expectation on a type that commit changes; anchor every log grep on a real
log of the same harness, turbo prefix included.

### 2026-12-22: A new banner button breaks an unnamed single-button query in a unit test (#530, judge_design round 3, operations)
Section 11 commit 2 adds the theme toggle (a Radix Toggle, role `button`) to `components/top-bar.tsx`, and commit 3
adds "Меню". `app/(app)/courses/course-retry-focus.test.tsx:121` finds the user menu by
`within(screen.getByRole("banner")).getByRole("button")`, which throws "Found multiple elements with the role
button" once the banner holds two buttons: 5 of its 11 tests go red (measured on a scratch copy of 3bd0b3b with a
Toggle added to the top bar). The design names the e2e twin (`course-unreadable.spec.ts:297`) but lists no edit of
this file in commit 2 and says "no edit expected" in commit 3. The importer grep found files that import a changed
symbol, not tests that query the changed markup.
Rule: When a commit adds an element to a shared region, grep the tests for unnamed role queries inside that region
(`getByRole("<role>")` with no name) and assign each to that commit.

### 2026-12-22: Red table named assertions that a hanging await never reaches, and the touched connect doc was left out (#480, judge_design round 1, architecture)
Design 7.1 bounds only T3. T1 and T2 `await client.closed` before releasing the held openShell or lock, and on the base
(and under the "do not refuse #opening" mutant) nothing closes that socket, so both die as "Test timed out in 5000ms"
with the blocker never released, not on the size/attached/destroyed or "not 1001" reds 7.2 lists. Under "remove check
4" the socket is already CLOSING from closeAll, so no `attached` can be sent either. Section 6 also skipped the
`connect` doc (registry.ts:67-71, "Attaches socket ... creating it when there is none"), which the new refusal makes false.
Rule: Every await on a client event that a mutant or the base can leave pending is a bounded race that releases the
blocker in `finally`, and each 7.2 red is walked against the mutant's real state; every doc of a function whose
behaviour the design changes is listed in the docs section.

### 2026-12-22: Design named a package lint command that runs nothing (#480, judge_design round 1, operations)
Design 7.3 step 2 tells the tester to run `pnpm --filter @academy/workspace lint`. The workspace package has no `lint`
script; pnpm prints "None of the selected packages has a "lint" script" and exits 0, so the step reports green without
running Biome. Lint is the root `pnpm lint` (`biome check .`), as the #479 procedure had it. The host base run also says
"killed by hand" with no bound, and the harness and its fix copy are described only as "two copies" of a scratchpad file.
Rule: Run every command in a tester procedure once on the base and confirm it can fail; state bounds and kill steps for a
process that is expected not to exit.

### 2026-12-22: Dictated closeAll doc says a late shell "is killed", which the design's own F9 contradicts (#480, judge_design round 2, architecture)
Section 1 (a) has the `closeAll` doc say "a shell that arrives after the close is killed without becoming a session".
Check 4 only starts the kill (`#releaseShell` -> `startShellKill`, fire-and-forget), and F9 / section 5 say that on this
exact path (kill within ms of `openShell`) KILL_SCRIPT can exit 3 before the wrapper wrote its pid file, so the shell
survives until the next start's sweep (research 3b: 12/60 misses under load). The existing sentence next to it says
"starts the kill of its shell" for the same reason. A faithful coder ships a doc that lies in the window the issue is about.
Rule: Read every dictated comment against the design's own failure-mode and "what NOT to build" rows; a residual there
means the comment says "starts"/"is released", never the absolute outcome.

### 2026-12-22: Breakage table built from the research's URL grep, not from what the specs assert; the retry across the new redirect left undesigned (#531, judge_design round 1, architecture)
Section 7.2 listed the specs that go to a lesson URL (research section 6) and marked the rest "expected to hold, run
as is". It never grepped what they assert about the lesson page that #531 changes: the h1 and `<title>` become
"Теория: <title>" and the lesson crumb becomes a link. So dashboard.spec.ts:368 and :423-424, several-courses.spec.ts
E4 (:213 title, :215 two crumb links) and course-unreadable.spec.ts R1t (:169) go red unplanned, and the unit
course-retry-focus.test.tsx (imports the bare LessonPage, :26, :248-270) breaks at C4, whose plan says unit tests pass.
Behind course-unreadable R1 is a state transition the design never walked: "Повторить" on the bare URL's course error
now ends in a 307 to a step URL, while RetryButton drops a flag set on another pathname (retry-button.tsx:56-58, 76-86),
so ia.md R2's move to the lesson h1 is lost. The same section 3.11 says the idle stop line "leaves with the page",
but Notifications lives in the persistent (app) layout and IdleWatcher reports continue, activity, `none` and stop
through the same `onWarning(null)`, so neither the clear nor the stop detection is designed.
Rule: For every page-wide change (title, h1, crumb, redirect), grep the e2e and unit tests for assertions on that
property (`toHaveTitle`, h1 names with `exact`, crumb link lists, imports of the replaced page), not only for the URL;
and for every new redirect, walk each existing control that reloads the redirected URL (retry, refresh) through it.

### 2026-12-23: Stack claim's post-token re-read has no test that can fail, and the docs say every dead claim is reclaimed (#653, judge_design round 1, architecture)
Design 653 step 7 makes the reclaimer that won the token re-read the link and remove it only if it still holds the
stale record S. The race table names the case this guards ("slow reclaimer that read S after it was already
reclaimed"), but no test sets it up and no mutation drops the re-read. T8 starts three reclaimers behind one barrier,
so a late one usually loses the token (rc 3) and does not win it after the first winner gave it back. A coder who
leaves out the re-read would most likely stay green, and that reclaimer then deletes a live owner's link, which is
the bug #653 exists to fix. Separately, the header sentence and the README sentence the design dictates say a claim
whose process is gone, or a claim left by a killed run, "is reclaimed". The design's own rc 3 row (a reclaimer killed
after it took the token) leaves that claim in place and needs a manual removal.
Rule: Every row of a race table that a branch of the algorithm guards needs a deterministic test that sets up that
interleaving (a shadowed command or a test hook, not a barrier and luck) and a mutation that removes the branch. A
dictated doc sentence that says "is reclaimed" or "always" is checked against the residual rows of the same design.

### 2026-12-22: The URL-change migration table missed specs and misread which lesson a helper picks (#531, judge_design round 1, operations)
The #531 design marked several-courses E4, course-unreadable R1t and dashboard's title walks "expected to hold",
while each asserts the exact lesson `<title>` or h1 that A525-16 changes to "Теория: <title>". It said `pathOf` to
the practice URL fixes terminal.spec and service-down.spec, but `terminalLessons().terminal` is the last lesson,
legacy-rollout, which has a quiz, so its practice is gated for the seeded user, and passing the quiz first writes the
lesson_progress row that E-echo asserts is absent. It sent handover.spec:89 to the practice URL, where the Card's bare
link lands on theory. It gave Q8 a "navigator stacked" body on ccd-exam-format, a 6-question quiz that becomes
ordinary mode with no navigator, under a title ci.yml:422 pins. It asked the tester for e2e JSON lines and a passed
E-check-pass from isolated-stack.sh, whose main run has the list reporter only and a workspace without python3.
Rule: For a URL or title change, grep every e2e assertion of the old URL, `toHaveTitle`, exact h1 name, crumb link
list and `aria-current`, resolve each helper's lesson choice against the course and the new gate, and run every
tester report step against the script's own reporter and image before listing it.

### 2026-12-22: A new beforeAll, an end literal, an evidence source and a stop signal were not traced to their runtime (#531, judge_design round 2, operations)
The #531 round-2 design has check-run.spec pass the seeded user's quiz in `beforeAll`, but the spec runs in mode
"default", where Playwright starts a new worker after any failed test and runs `beforeAll` again; the second pass
finds the quiz in review and fails every later test, E-check-pass included. It names E-check-pass's end text "two of
two and the lesson passed", while status-line.ts gives `lessonPassedStatus` alone when every check passed, and that
test runs only in CI. It asks the tester to read the R1t attachment from list-reporter output, which never prints a
passed test's attachments (the JSON report holds them). It tells an idle stop on theory and quiz by a `none` read,
which idleOf also returns for a running workspace the service has not re-adopted after a restart, so a restart under
a shown warning prints a false "Окружение остановлено" line that the deduplicated next read never clears.
Rule: For every new hook, literal, evidence source and signal, trace it once on its real runtime: worker restarts for
hooks, the producing function for literals, the reporter's actual output for evidence, and every producer of the
signal's value (including a service restart) for state detection.

### 2026-12-22: A new test that changes the seeded user's quiz state was not walked against the leak scan's quiz step (#531, judge_design round 3, security)
Round 3 has check-run.spec's `beforeAll` pass (or find closed) the seeded user's quiz on 00/03, and noted that leak.spec's
practice scan must branch because of it, but kept leak.spec's quiz-step scan as "no explanation before a pass" with no
branch. Both specs run as the seeded user against one database in CI's `pnpm test:e2e` (`ci.yml:410-415`), and with one
worker `check-run.spec.ts` runs before `leak.spec.ts`. The quiz page reads the quiz on the server (`readLessonQuiz`), and
a passed or closed view carries the explanations (`lib/quiz/view-data.ts:5`, `:88`), which `leak-fragments.ts:116-121`
lists as forbidden. So the 00/03 leak test goes red on correct behaviour, and the likely ad-hoc fix weakens the guard.
Rule: When a design changes the state of a shared fixture user, walk every spec that reads that user's pages (the leak
scan first) through each state the change can leave, and state the scan's branch and its exemption per state.

### 2026-12-22: The #530 seam section took one primitive from the frame contract and skipped the rest (#531, judge_design round 3, architecture)
Round 3 added 7.6 "#530 seam" against the final #530 frame contract, but carried over only `ui/sheet.tsx`, the header
buttons and the theme helper. Contract item 2 says `main.lesson-layout` stays a direct child of `[data-app-shell]` so
the `:has(> .lesson-layout)` 100vh rule works "until #531 replaces the lesson page"; the practice prototype nests
`.lesson-layout` in `main.step-main`, and `LessonLayout` renders `main#main` itself (`lesson-layout.tsx:215-219`), yet
2.2 leaves `lesson-layout.tsx` unchanged, limits `globals.css` to dead rules and 7.3 says `lesson-layout.test` holds
(its `main()` helper reads `#main`, :52-56). Followed as written, practice gets two `main#main` and loses its height
chain. Contract item 3 also gives the rail's module line, `moduleUncountedLessonsNote` and `LESSON_STATUS` "import,
not a copy"; 3.6 and `module-lessons.tsx` build their own and D3 says no copy exists.
Rule: A seam section walks the partner's contract item by item and says, for each, what this design imports, changes
or deletes; a layout move is traced to every CSS selector and component that assumes the old DOM parent.

### 2026-12-22: A test literal said to "stay" at a value it does not hold (#531, judge_design round 3, operations)
The check-run row of 7.3 says "`FAILED_RUN_TEXT = checksPassedStatus(1, 2)` stays". At 3bd0b3b `e2e/check-run-page.ts:36`
holds `checksPassedStatus(0, 2)`, because the quiz is open today. Once the new `beforeAll` passes the quiz, a failing run
ends on 1 of 2, so the literal must change; the breakage table lists `check-run-page.ts:61` and `:230` but not `:36`. A
coder who follows "stays" keeps (0, 2) and every failing-run assertion of check-run.spec goes red.
Rule: Before writing that a test literal "stays" or quoting its value, `grep -n` the literal at the base commit and quote
the line; a literal whose input the design changes gets its own breakage row.

### 2026-12-22: The gate reorders two writes that a derived flag compares, and the design never traced it (#531, judge_design round 4, operations)
The quiz send writes the `lesson_progress` row (`lib/quiz/send.ts:148`, `insertLessonStarted`). ADR-0007 as amended
by #150 reads that row as "started before" in `startEnvironment` (`lib/workspace/environment.ts:255`, `:311`), so a
first `PUT W` answering `created` with the row present gives `isVolumeRecreated` and the F10 note "Рабочая папка не
найдена, создано новое окружение из исходных файлов урока." (`lib/terminal/machine.ts:952`). Today the tabbed page
peeks and starts the workspace on open (`machine.ts:493-496`), before any quiz send. With the gate every quiz plus
practice lesson sends the quiz first, so every learner's first practice entry shows a false data-loss note. That
includes S-env, the "lesson-practice starting/default after a pass" shots, check-run's fresh user and the leak
open-practice users. No section of the design mentions it.
Rule: When a design changes the order in which a user reaches two writes, grep each reader that derives state from
one of them (here `readLessonStarted`) and walk the new first-visit order through it.

### 2026-12-22: V2 removes a volume right after a check run, while the run's capture helper may hold it (#531, judge_design round 5, operations)
The new V2 in volume-recreated.spec does one failing check run, closes the page and calls removeLessonWorkspace, which
runs `docker rm -f` on the container and then a plain `docker volume rm` (lib/stack-workspace-objects.ts:298-299). Every
finished run is followed by a detached transcript capture (driver.ts:208-211, transcript-capture.ts IS_CAPTURED), and
the service reads it through a helper container that mounts the lesson volume (runtime.ts:215-249, "the helper goes
before the volume, which it holds", :281-283). The e2e helper bypasses the service's helper lock, so the volume rm can
meet the helper and fail with "volume is in use"; V1 never hit this because it runs no check. The design said V2 "runs
where V1 runs" without tracing what a check run leaves behind on the objects the helper removes.
Rule: When an e2e step removes Docker objects directly, list every service process that may still hold them after the
preceding steps (capture helpers, detached jobs) and name the wait or the retry that excludes them.

### 2026-12-22: Dictated texts called an unmeasured window "measured" and left out the sweep for a pid file that appears after the bound (#542, judge_design round 1, architecture)
Design 1.1 dictates the `KILL_PID_FILE_WAIT_ROUNDS` comment "why 5: the measured window is milliseconds", but the
research (R5) says the open-to-pid latency under CPU load is not measured, and checks-exec I-c12 says `openShell`
resolves before the shell process may exist. K4's ADR-0011 residual and the section 3 "file never appears" row say a
shell whose file is missing 5 s after the kill "keeps running until the container stops"; when the file appears after
the bound (the container stalled at its CPU limit, the very case the bound exists for), the tag is no longer live, so
the next service start's sweep (#125) ends it. The ADR text would be false for the case that motivates the residual.
Rule: Every number a dictated comment calls "measured" cites the measurement; every residual "until X" is walked against
each later actor on the same file (here the startup sweep) before it is dictated.

### 2026-12-23: New answer rows walked from a kept connection only; the press from SE, the press window and unmount left out (#570, judge_design round 1, architecture)
The #570 design special-cased a press from state SE for the 401 answer (KA2) but not for the 409 (KA3). There, with no
connection to keep, the page stays in a dead session-expired state, although a 409 proves the session valid and the
base reopened the terminal. KP0 does not say what it does to an open #486 status-action press window. An "Open here"
ticket held through the call then makes `#enterSessionExpired` show the pressed state, not the current one that MK-7
and MK-9 promise. The new overlays outlive `unmount()`, so the status getter wraps the unmount snapshot a second time.
That falsifies the dictated `#maintain` doc. Tester step 7c's "exactly these fail" list left out the #486 MM-1 rows
that the same design rewrites, and they are red on base.
Rule: For every new answer row, walk each state the press is allowed from (`isEnvironmentRunning` lists them, SE whose
shown runs included) and each piece of #486 state still open at the press (press window, flags), plus `unmount`. Every
test the design edits goes into the base-red list with its base result.

### 2026-12-22: Negative-run swap backs up whatever is on disk, so a rerun after a hard kill overwrites the fix's only copy (#542, judge_design round 1, operations)
Design section 5 step 4 copies spec.ts to a fixed backup path, swaps in the base version and restores from an EXIT
trap. The trap does run on a non-zero exit and on SIGTERM (measured), but not on SIGKILL: the run is then left with the
base spec.ts in the worktree. A rerun copies that base file over `spec.ts.fixed`, swaps, runs the expected red test and
prints `RESTORED-OK` with the fix gone from both places (reproduced on a dummy repo). The coder's work is uncommitted at
tester time, so nothing else holds it. No preflight showed the file on disk was the fixed one.
Rule: A swap-and-restore procedure first proves the file on disk is the version to keep (it differs from the swapped-in
one), writes the backup to a path it refuses to overwrite, and says how to recover from the backup when the restore
line is missing.

### 2026-12-22: Round-2 residual split the cases by the file's state at the bound, so the general clause still covers the late file (#542, judge_design round 2, architecture)
Round 2 added "a shell whose pid file appears more than 5 s after the kill started ... until the next service start's
sweep ends it" but kept "a shell whose pid file is missing or empty when the wait ends ... keeps running until the
container stops". A file written after the bound is missing (or, with the wrapper stalled between the truncate and the
write, empty) when the wait ends, so the second clause still asserts the round-1 falsehood for it, and the section 3
"Empty file" row has no stalled-write case. The fix added a specific clause instead of narrowing the general one.
Rule: When a residual is split into cases, define the cases so they are disjoint (here by the file's final state:
written later vs never written or learner-edited), and check each clause's condition against every other clause.

### 2026-12-22: Language check scans whole files, and one of them already holds a Russian UI label (#542, judge_design round 2, operations)
Section 5 step 8 runs `rg '[а-яА-ЯёЁ]'` over every changed file and expects `rg-exit=1`. K4 has the coder amend
docs/adr/0011-browser-terminal.md, whose line 138 already quotes the UI label "Открыть здесь", so a correct
implementation prints a match and `rg-exit=0`, and the tester reports the step red. With an empty file list (run
before any change) the same command scans the whole repository.
Rule: A language check in a tester procedure scans added lines (`git diff -U0 <base> | rg '^\+.*[а-яА-ЯёЁ]'`) plus
untracked files, and is run once against the planned file list before the design is handed over.

### 2026-12-22: Step 8's untracked-file scan breaks in zsh with two or more files (#542, judge_design round 3, operations)
Section 5 step 8 runs `u=$(git ls-files --others --exclude-standard)` and then `rg ... $u`. The tester's Bash tool is
zsh, which does not word-split an unquoted `$u`. With two untracked files rg gets one path holding a newline, exits 2
with "No such file or directory", and a Russian line in either file is never reported. The step expects exit 1, and
says nothing about exit 2. The command came from the round-2 operations finding and was adopted as it was.
Rule: A file list in a tester command is passed NUL-separated (`git ls-files -z ... | xargs -0 rg`) or the command runs
under `bash -c`. Test it in the tester's real shell with 0, 1 and 2+ files, one name with a space.

### 2026-12-22: A timed-out run's duration used as the time the work took, and a comment whose sums do not add up (#493, judge_design round 1, architecture)
The budget for the starter-walk guard starts from "p15 took 5,490 ms". p15 was the run where the guard timed out
(orchestrator_mistakes.md, #455: "timing out in 1 of 20 after runs (p15-after, 5490 ms)"; research 3b: "the failing
p15 run"). vitest stopped the body at 5,000 ms, and 5,490 is the reported duration with hooks, so the guard's time
under that load is unknown and longer. The 75.3x slowdown, the 8.9 s projection, the 3.4x headroom and the 0.4 s
trigger all inherit that lower bound but are stated as measurements. The proposed comment also does not add up from
its own numbers: it gives 81 ms and 35 ms (116 ms) but its 1.62x uses the probe total of 118 ms, which it never
states (116 / 72.9 = 1.59), and it gives "about 0.1 s" quiet (the vitest-report median, 101 ms) next to a 0.4 s
trigger it calls 3.4x today (3.4x is relative to the probe's 118 ms; 0.4 / 0.1 is 4x). Design section 4 also wrote
"#106 saw 5 s timeouts in this file at load 52-54", while #106 recorded the timeouts at load 8-54 and 52-54 as the
load where the suite passed 6/6 with a 60 s timeout.
Rule: before deriving from a timing, check whether that run passed; a timed-out duration is a lower bound and is
written as one. Every derived number in a comment must be recomputable from the numbers in that same comment, from
one measurement basis.

### 2026-12-22: Per-test budgets cited the local 60 s gate as backstop, and the fallback rerun forwards nothing (#493, judge_design round 1, operations)
Section 3 said heavier load is covered by the local gates' `--testTimeout=60000` (#106). vitest 5.0.5 takes
`options.timeout ?? runner.config.testTimeout` (run.BPv-BBRv.js:2647), so an `it(name, fn, ms)` budget beats the CLI
flag: under that gate the two tests drop from 60 s to 30/15 s. The 7d fallback `pnpm --filter @academy/workspace test
-- --testTimeout=60000` runs `vitest run -- --testTimeout=...` on pnpm 10.28, and vitest ignores everything after
`--` (with `--testTimeout=1` all 1461 tests passed). Control (b)'s "duration above 5000 ms" is not printed by the
default reporter on a pass, and the done-when swap ("20/20 with the real timeouts") was never stated for the PR body.
Rule: Before naming a timeout backstop, check which setting wins in the runner's source; run every fallback command
with a value that must fail (`--testTimeout=1`) to prove the flag arrives; run each success line's command once and
quote its output.

### 2026-12-22: A passing run cited as proof without the course size it ran on (#493, judge_design round 2, architecture)
Round 2 calls 60 s "that proven gate budget" (comment), "proved sufficient under heavier load than p15" (section 4),
and says the comment "records the course size the budget was set against (88 YAML files, 40 starters)" (section 3).
The proof is #106's 6/6 at load 52-54 (architect_mistakes.md:1634-1641), run at e469b09 on 2026-11-10, before #503
(2026-12-17) brought the course to 88 YAML files and 40 starters. Research "Constraints" says the guard's work grows
with the course, so the pass proves 60 s at that load on that older course only; nothing was measured under load at
88/40. The comment also calls p15 "#493's p15 run", while p15 was a run of #455's batch (orchestrator_mistakes.md:2436)
that #493 reports. Same class as round 1's lower-bound lesson: a fact was kept and its condition dropped.
Rule: A passing run is written with every condition its result depends on (load, timeout and the size of the work it
ran on); never attach today's size to a budget that was proven on an earlier one.

### 2026-12-22: Dictated `}, LOADED_HOST_TIMEOUT_MS);` is not biome's format, so the lint gate fails (#493, judge_design round 2, operations)
Section 6 dictates two one-line edits, `  });` to `  }, LOADED_HOST_TIMEOUT_MS);`, and section 10 counts them as 2
changed lines, citing `checks.test.ts:120` and `egress/server.test.ts:608` as the same form. Those pass numeric
literals (`}, 2_000);`), which biome keeps hugged. With an identifier as the third argument, `biome format` on the
designed file rewrites both calls to the expanded `it(\n name,\n async () => {...},\n LOADED_HOST_TIMEOUT_MS,\n);`
form and re-indents both bodies (about 45 lines), so step 7d `pnpm lint` exits non-zero on the diff as written. The
repo's own named-constant precedent (`main.int.test.ts:343`, `terminal.int.test.ts:434`) already uses the expanded
form.
Rule: Before dictating an exact code edit, run the repo formatter on a copy with the edit applied and dictate its output.

### 2026-12-22: Verification step 7d asserts a line-width check that the unchanged file already fails (#493, judge_design round 3, operations)
Step 7d says `awk 'length > 100' services/workspace/test/unit/course/starter-walk.test.ts` prints nothing. At e9a59c5,
line 19 (the `FIXTURE_WRITE_BATCH` comment, from #494) is 101 characters, so the command prints it before and after the
change, and the tester must send a correct change back to the orchestrator. biome does not rewrap comments, so `pnpm
lint` stays green and never showed it. The line was in rounds 1-3 and no round ran it on the base commit.
Rule: Run every success-line command of the verification plan on the base commit first; a check meant for new lines is
scoped to the diff (`git diff -U0 | grep '^+' | awk 'length > 101'`) or names the pre-existing hits it allows.

### 2026-12-22: Moved a parameter before a defaulted one and dictated a base run that then times out (#481, judge_design round 1, architecture)
K8 puts `signal` before `timeoutMs` in `runShellSweep` and changes shell-sweep.test.ts:155 to pass
`undefined, SHORT_TIMEOUT_MS`. Step 4 swaps src to b64c495 and keeps the tests, so the base reads `undefined` as
`timeoutMs`, takes the 6 s default and the test hits vitest's 5 s timeout, against the design's own
"grep -c 'Test timed out' prints 0". U-engine-abort (nine 1 s rows) and a runtime-abort test that constructs the
new error class have the same blind spot: fix tests run against base sources.
Rule: For every test line a design changes or adds, run it in your head against the base sources (old signatures,
missing exports, defaults) and check it fails by assertion within the runner's timeout.

### 2026-12-22: Tester procedure left out the integration suite for an adapter change to the SIGTERM path (#481, judge_design round 1, operations)
The design changes `call()` in src/docker/engine.ts (every Docker call) and main.ts's `shutdown`, but section 9
runs only unit, typecheck, lint and scratch harnesses. CI's db job runs `pnpm test:integration`, whose
main.int.test.ts (I-main, I-main-sigterm) and shell-sweep.int.test.ts (I-main-sweep) spawn dist/main.js against
real Docker and assert exit 0 after SIGTERM: exactly the path this fix edits. tester.md step 5 asks for it when
adapters change.
Rule: When a design touches a Docker or DB adapter or main.ts, its tester procedure builds and runs that package's
`test:integration` and names the tests that cover the changed path.

### 2026-12-22: Abort log lines drop the workspace id that the replaced warn carried (#481, judge_design round 1, operations)
Section 3 rethrows `OperationAbortedError` out of `#idleStop`, the reconcile per-container catch and
`sweepWorkspace`, so the only line is the pass wrapper's `aborted at <operation>`, e.g. `idle sweep: aborted at
stop container`. Engine operation strings carry no id, while base logged `idle stop failed: <id>`. After a
shutdown the operator cannot tell which container may still be stopping or running.
Rule: When an error is rethrown past the catch that knew the entity, the line that finally logs it still names
the entity (workspace or container id).

### 2026-12-22: Integration step's test-name check cannot pass as written (#481, judge_design round 2, operations)
Section 9 step 7 expects `grep -E 'I-main:|I-main-sigterm|I-main-sweep' S/int-fix.log` to show the three tests
passed, but `pnpm --filter @academy/workspace test:integration` uses vitest's default reporter, which in a piped run
prints file and test counts only (the design's own `S/int-base-full.log` has no test name). The fallback "append
`--reporter=verbose` after `--`" is silently dropped: pnpm forwards the literal `--` and vitest ignores everything
after it (measured: `test:integration -- --reporter=verbose <2 files>` ran all 19 files in 235 s with no names).
`pnpm --filter @academy/workspace test:integration --reporter=verbose` (no `--`) prints the names (measured, 15 s
with the two files).
Rule: Every expected output a procedure greps for is checked against a real log produced by that exact command,
including the fallback flags.

### 2026-12-22: "Not covered, listener count 0" for Fastify's second server without reading its listen code, and an untested guard left off the not-tested list (#482, judge_design round 1, architecture)
Design F13 says neither the plugin nor the new marker listens on the second server Fastify opens for
`WORKSPACE_HOST=localhost`, so upgrades there stay normal requests. fastify 5.12.8 lib/server.js:206 does
`secondaryServer.on('upgrade', mainServer.emit.bind(mainServer, 'upgrade'))`: every upgrade there is re-emitted on
the main server, so the marker records it and the fix ends its refusals too, and after `preClose` an upgrade there is
emitted into a main server with no listener and gets no answer (base behaviour, unchanged). Section 1.2 therefore
misses a path the change touches. Separately, the `request.ws !== true` skip in the onResponse hook has no mutation
and is not on the "not tested, deliberately" list, while a cheap distinguishing assertion exists
(`serverSocket.writableEnded === false` on a plugin-destroyed refusal such as an unauthenticated `/healthz` upgrade).
Rule: Before claiming a library opens a path the change does not reach, read the library code that creates it; every
branch the design adds is either in the mutation table or on the not-tested list with its reason.

### 2026-12-22: Mutation M5 (drop `resume()`) is not caught by the test the design names (#482, judge_design round 1, operations)
Section 7 says deleting `socket.resume()` turns T2 red because the timer closes the socket and `readableEnded` stays
false. T2's client sends only the request head, and bytes that come with the head go into the upgrade's `head`
buffer, not the socket's queue. Measured with the research's own strategy script on macOS (Node 22.23.1) and in
node:22.23.4-alpine: `end()` alone with such a client closes the server socket in 1-8 ms with `readableEnded`
true. Only bytes the client writes after the upgrade (for example one byte in its first `data` handler) keep the
FIN unread without `resume()`. The research table already showed it ("end() only | normal client | closed").
Rule: For every mutation row, check that the named test's input reaches the mutated line's effect: re-read the
research's own measurement for the mutated variant with exactly that test's client behaviour.

### 2026-12-22: Dictated header splice duplicates text, and three added branches are neither mutated nor listed (#482, judge_design round 2, architecture)
Section 5 says main.ts lines 24-35 become the new block and lines 36-39 stay. The new block ends with
"(ADR-0013 item 9). A terminal's", and the unchanged line 36 begins "// item 9). A terminal's socket is
waited for", so following the design literally prints "item 9). A terminal's" twice. Separately, round 1
asked that every added branch be in the mutation table or on the not-tested list; revision 2 added only
M8, and the `if (socket.destroyed) return` early exit, the WeakMap `delete` on use (D7) and the timer's
`.unref()` are still in neither (F7 even says "covered by T4", which cannot see a missing `unref`).
Rule: When dictating a replacement for a line range, quote the first unchanged line after it and read the
splice; when a judge names one untested branch, list every added branch against the mutation table, not only the named one.

### 2026-12-22: Pin test T5 dictates a wait that the manager's per-key lock makes impossible (#482, judge_design round 2, operations)
Design 6 T5 has clients A and B both send `PUT W` on the same workspace and waits for `callCount 2` before the close.
`WorkspaceManager.ensure` takes `mutex.run(this.lockKey(key), ...)` before `readCourse` (manager.ts:120-121), so B's
read starts only after A's gate is released, and `vi.waitFor(callCount 2)` times out on base and on the fix alike.
Measured with a scratch copy of T5: same key stops at `expected 1 to be 2`; with B on `user-2` it is green on base
and on a prototype of the fix (A gets `[200, 503]`) and red under M7 (`[200]` only).
Rule: For every dictated test step that waits for a concurrent call count, check the code path for locks, queues or
single-flight on that key, and give each concurrent request its own key when they must run at once.

### 2026-12-22: Not-tested reason claims the suite sees a throw that Fastify swallows (#482, judge_design round 3, architecture)
Section 6 justifies leaving the no-entry return in `endIfRefusedUpgrade` unmutated with "without it every ordinary
request would throw in `onResponse`, which the whole existing suite would show". Fastify's hook runner catches a
throwing `onResponse` hook (fastify lib/hooks.js:241-245) and hands it to `onResponseCallback`, which only logs
"request errored" (lib/log-controller.js:65-66); the response is already sent and no test goes red. Only the
`frameworkErrors` `finish` listener would throw uncaught. The typecheck reason alone was correct and sufficient.
Rule: Every "a test or the suite would show it" in a not-tested reason names the test and the path by which the
failure reaches it; check how the framework handles a throw at that hook before claiming it surfaces.

### 2026-12-22: "No test would see" claimed while the design's own clause names a path existing tests drive (#482)
Revision 4 of plans/482-design.md section 6 says removing the no-entry return in `endIfRefusedUpgrade` is seen
by no test, and in the same sentence says the `frameworkErrors` `finish` listener would throw. errors.test.ts:252
and :263 inject `%zz` URLs into `frameworkErrors` without an upgrade, so there is no WeakMap entry; a probe on
fastify 5.12.8 shows the listener's TypeError rejects `app.inject` ("Cannot read properties of undefined (reading
'destroyed')"), so both tests go red. The onResponse half of the reason is true; the conclusion is not.
Rule: When a not-tested reason concedes a path that throws, grep the suite for tests that drive that path before
writing "no test would see it".

### 2026-12-22: Rewritten not-tested reason still claims no test sees the removal, while an uncaught throw fails vitest (#482, judge_design round 4, architecture)
Revision 4 of section 6 says of the no-entry return in `endIfRefusedUpgrade`: "No test would see its removal",
then names the uncaught throw from the `frameworkErrors` `finish` listener as if it were harmless. The fastify
citations (lib/hooks.js:241-245, lib/reply.js:1019-1020, lib/log-controller.js:65-66) are accurate for the
`onResponse` path. But errors.test.ts:252 and :263 inject `%zz` URLs that reach `frameworkErrors` with no record;
light-my-request 6.8.0 emits `finish` synchronously in `Response.end` (lib/response.js:129), the listener reads
`.destroyed` of `undefined`, and the TypeError escapes as an uncaught exception. Measured with a scratch vitest
file reproducing that path: the test passes, vitest reports "Errors 1 error" and exits 1, so `turbo run test`
in 8.2 goes red. The removal is caught by the existing suite through that path, not invisible.
Rule: When a not-tested reason says a removal is invisible, follow every path that reaches the code (each entry
point, real server and inject), and treat an uncaught exception during a vitest run as a red run.

### 2026-12-22: Revision 5 note quotes vitest output it never measured on the real suite (#482, judge_design round 5, security)
The new section 6 note says the TypeError from the `frameworkErrors` `finish` listener "escapes as an uncaught
exception" and that vitest reports "Errors 1". Measured on a scratch copy of services/workspace with the lookup
unguarded: errors.test.ts passes 30/30, vitest prints "Vitest caught 2 unhandled errors", classifies both as
"Unhandled Rejection", reports "Errors  2 errors" and exits 1 (baseline exits 0). The conclusion (red run) is right;
the mechanism and the quoted count were copied from the round-4 one-test probe, not from the suite the note cites.
Rule: Any tool output a design quotes is measured against the exact files it names, not copied from a judge's probe.

### 2026-12-22: A manual destructive DDL step named no target database (#543, judge_design round 1, security)
Section 11 asks the tester to force a hidden lesson_progress "by hand through a scratch tsx script against t31". The
helper's gates (switch, destructive decision, web container of a non-owner project, fresh-user identity check) bind the
DDL to the stack only inside the spec; a scratch script needs none of them, and in this checkout the root .env
DATABASE_URL names the owner's database on localhost:5432. The design also names DatabaseIsNotStackError without saying
its message must not quote DATABASE_URL, which locally can carry the owner's password into the Playwright report.
Rule: Every destructive step a design hands to a person or a script names its target by something only the disposable
stack has (`docker compose -p <project> exec db psql`), never by a URL from the environment; and every new error about a
connection says what it must not print.

### 2026-12-22: Listed the comments its own change would falsify, but only in apps/web (#543, judge_design round 1, architecture)
Section 1 fixes three header comments that name "the two specs" (course-stage.ts, stack-web-container.ts,
playwright.config.ts), but the same claim sits in ci.yml above the course_unreadable step ("The specs change only a web
container of the compose project", false once frame-states.spec.ts renames lesson_progress) and in isolated-stack.sh
(:10-11 and :419 list the stage's specs; :457 says the specs change the course root only). The design also justified
two new spec files by "a file-level test.use / test.skip would change every test of dashboard.spec.ts", while
Playwright scopes both to a test.describe, and the design's own frame-states.spec.ts uses that.
Rule: When a change widens what a stage does, grep every file that runs or describes the stage (ci.yml, isolated-stack.sh,
configs) for the old spec names and claims; and a reason given for a deviation from the issue is checked against the
library's docs and the design's own sections.

### 2026-12-22: Wrote a tester run plan that t31 cannot execute and a mutation run that cannot attribute (#543, judge_design round 1, operations)
Section 11 asks for the all-done results "in e2e.json", but isolated-stack.sh runs `pnpm test:e2e` without CI, so the
config's reporter is "list" (playwright.config.ts:23,114-116) and no e2e.json is written. Its forced-leftover check
hides the table "by hand, then reruns the gated stage", but isolated-stack.sh has no entry point that reruns one stage
and tears the stack down on EXIT. Run A applies every sweep mutation at once, while the dashboard all-done page renders
the shared course-line count form (page.tsx:148) that S-AD-C's mutation widens, so S-AD-D goes red whatever its End
Card mutation does. The two new always-run restore commands also run the ALTER with no lock_timeout or step timeout.
Rule: For every evidence item and rerun in a tester plan, name the exact command and output file of the stage script
and check the script and config actually produce it; mutations applied in one run must each land on an element the
other mutated tests do not render.

### 2026-12-22: Claimed a grep found "no Markdown doc" while its own pattern matches README.md (#543, judge_design round 2, architecture)
Section 6.2 of revision 2 says the grep `course-states|course-unreadable and|E2E_COURSE_UNREADABLE|...` over README.md
found no Markdown doc, but README.md:171-173 matches E2E_COURSE_UNREADABLE and says the switch "runs
course-unreadable.spec.ts, which makes course.yaml unreadable inside that stack's web container"; after commit 4 the
same switch also renames lesson_progress in the DATABASE_URL database. README.md:260-263 lists the isolated-stack.sh
--e2e lines and gains progress-restore. apps/web/lib/disposable-stack.test.ts:61-73 says it is "what ci.yml gives the
course-unreadable step", which commit 4 extends with DATABASE_URL. The 11.3 leftover check also left the spec's flag
semantics open, so its expected lines pass whether or not the stage-level restore repairs a hidden table.
Rule: Run the grep you cite and paste its hit list; a "found nothing in X" claim is checked by rerunning it. A check meant
to prove a restore works must expect output that only a still-broken state at the restore's start can produce.

### 2026-12-22: Rev-2 tester plan still not runnable as written in three places (#543, judge_design round 2, operations)
`plans/543-design.md` 2.2 mA4/mA5 write `className={cn(...)}` into `courses/[courseId]/page.tsx`, which does not import
`cn` (lib/utils.ts), so run A as written fails the web image build and costs a full isolated run. 11.2 sends the tester to
`test-results/course-unreadable/<test>/` for the `focused-element` attachment, but a body attachment is never written
there (Playwright 1.64.1 `normalizeAndSaveAttachment` copies only `path` attachments; a text body is printed in the list
failure output and kept in the JSON report). 11.3 expects `T31 OK progress-restore`, a line the restore prints whether or
not it found the table hidden: with the flag kept until a successful undo, the next test's afterEach renames it back, so
the check cannot show that the always-run restore repaired anything.
Rule: Before handing a tester a temporary edit, compile it in your head against the file's imports; name evidence where
the tool really writes it; a check of a repair step must expect a line only the repair of a broken state prints.

### 2026-12-22: Tester plan read "the script's final exit 0" through a pipe into tee (#543, judge_design round 3, operations)
Section 11.0 runs `bash isolated-stack.sh t31 --e2e 2>&1 | tee <log>` and 11.1 requires "the script's final exit 0".
The tester's shell (zsh, no pipefail) reports tee's status, so a run where an unlisted stage printed `T31 FAIL ...`
(web-log, fixture-root, e2e) would still read as exit 0, and 11.1 checks only a few named stage lines.
Rule: When a plan captures a command through a pipe, it writes the command's own exit status into the captured log
(`{ cmd 2>&1; echo "exit=$?"; } | tee log`) and names that line as the evidence.

### 2026-12-22: Mutation located by a line whose text is not unique, and a wrong claim about the GitHub step shell (#543, judge_code round 1, notes)
Design 2.1/2.3 placed mutation B4 at "(dashboard)/page.tsx:99", but the same `<Link href={MY_COURSES_PATH} ...>` also
sits at :150, so a tester applying it by text got an ambiguous match and had to pick by context. Design 4.2 said
GitHub runs steps with `bash -e -o pipefail`; a step with no `shell:` runs `bash -e {0}`, without pipefail.
Rule: A temporary edit handed to the tester names text that occurs once in the file (or the neighbouring line that makes
it unique). A claim about how CI runs a step is checked against the runner docs or the workflow's `shell:` setting.

### 2026-12-22: Dictated comment named a config flag as enough to send a Full prefetch (#489, judge_design round 1, architecture)
Design 1.1 dictated "only prefetch={true}, a FULL router.prefetch or experimental dynamicOnHover sends one" and cited
links.js:245 as "only under process.env.__NEXT_DYNAMIC_ON_HOVER". The guard at links.js:243 is
`process.env.__NEXT_DYNAMIC_ON_HOVER && unstable_upgradeToDynamicPrefetch`, and link.js:324/340 pass that argument only
from a Link's `unstable_dynamicOnHover === true`. The flag alone upgrades no hover, so the comment lists a necessary
condition as a trigger next to two sufficient ones.
Rule: For every "X sends/does Y" a dictated comment states, read the whole condition at the cited line and every
caller's argument to it, and name all the conditions that must hold together.

### 2026-12-22: Red proof and language check read a moving origin/main; section 7 kept the dropped docs commit (#458, judge_design round 1, operations)
Section 7 step 6 builds the base file with `git show origin/main:$f` and step 8 diffs `git diff -U0 origin/main`. The
refs are shared by about twenty worktrees, so any session's fetch moves origin/main during the task. Measured in a
scratch clone with main one commit ahead (a Russian line deleted from copy.ts): step 8 printed that line as added, a
false language failure, and step 6 would take main's status-line.ts (#528 edits its import block) instead of the base.
The same section also kept commit 2, step 9 (`rg -n '#458' design` expects the docs edits) and "Docs: 4 files" after the
orchestrator moved the docs table to #557, so a tester running it as written cannot pass step 9.
Rule: Tester commands name the base by a fixed sha or `git merge-base HEAD origin/main` captured once (diffs use
`--merge-base`), and section 7 is rewritten, not annotated, when a later decision drops a commit.

### 2026-12-22: Test plan repeats the #542 restore and language-check defects and leaves the isolated run unnamed (#528, judge_design round 1, operations)
Section 6 writes `git diff > "$SCRATCH/pre.patch"` with no guard against overwriting, no check that the tree holds no
mutation, and no recovery step. M-E1 keeps a mutation in the tree for a whole isolated e2e run, so a tester killed
mid-run and rerun records the mutated tree as the baseline, and `RESTORED-OK` then certifies the mutation. The
language check diffs against `origin/main`, which had already moved to 4b4351d (#550): `git diff --stat origin/main`
lists starter-walk.test.ts, a file the branch never touched, and a Russian content commit on main would show up as
added lines. Both isolated runs use the default run t31 while another session's academy-t31 stack was up, and the
design says nothing about a preflight refusal or about leaving that run's objects alone. U10's named red outcome
("answer is ticket") cannot happen: the test's fake workspace client rejects `get`.
Rule: Before handing over a test plan, check it against the operations entries of the same week (#542 here), diff
against the merge base, name the isolated run and what to do when its preflight refuses, and trace each named red
outcome through the test's real fakes.

### 2026-12-22: Isolated-run pass/red criteria never checked against the script's real output (#528, judge_design round 2, architecture)
Section 6.3 says a green base run has no `FAIL` line (`grep -F 'FAIL' <log>` prints nothing) and that any FAIL line
other than `<PREFIX> FAIL e2e` makes the M-E1 run inconclusive. isolated-stack.sh runs its network red runs on every
call and `red_run` prints their output (`NP S1 FAIL ... REACHABLE`, `NP D2 FAIL`, `NP E3 FAIL`, `NP DNS FAIL`, ...,
:614-634), and a failed run also prints `<PREFIX> RESULT FAIL`; so every green base run fails the criterion and every
M-E1 run is "inconclusive". M-E1 also expects the practice RSC URL and the practice document URL in the same failure,
but the step 3 `expect(...).toEqual([])` stops the test before step 4 loads the document.
Rule: A pass or red criterion over a log or a test failure is checked against the script's and the test's real
output: anchor greps to the run's own prefix (`^<PREFIX> FAIL`, `<PREFIX> RESULT OK`), and expect only what the first
failing assertion can contain.

### 2026-12-22: Round-2 run checks read the stack log by a pattern its passing runs print, and the retry reuses a noclobber log (#528, judge_design round 2, operations)
Section 6.3 expects "no `FAIL` line (`grep -F 'FAIL' <log>` prints nothing)" from a full isolated-stack.sh run, and
calls any other `FAIL` line in the M-E1 run inconclusive. Every complete run prints FAIL lines on purpose: red_run
echoes the probe output (`NP G1 FAIL ... REACHABLE`, isolated-stack.sh:269-270) and the OK line `NP DNS OK
api.anthropic.com ESERVFAIL` contains the string (seen in earlier T31 logs in the scratchpads). So the base can never
pass and M-E1 is always inconclusive. The same section writes each log with noclobber and then says to rerun "the same
command" and retry the pair every 10 minutes: the redirect refuses the existing log, the script never runs, and every
retry prints `exit=1` over the old STOP log (measured in bash and zsh).
Rule: A pass/fail pattern for a script's log is checked against a real log of a passing run (here the script's own
`<PREFIX> FAIL ` / `<PREFIX> RESULT OK` lines), and a log written with noclobber gets a new name per attempt.

### 2026-12-23: Retry assertions with the default timeout behind the queued environment start (#491, judge_design round 1, operations)
The design opens the practice step for a fresh user, which auto-starts a workspace container through the
startEnvironment server action (lib/terminal/machine.ts:598-600), and then presses "Повторить" and asserts the focus
and the rows with the default 5 s expect timeout. Next runs one client's server actions one at a time (the repo says
so at lib/check-bar/machine.ts:345), so the retry read waits behind the container start; F11 counted the container
only as idle cost. The same design anchors its green and red greps on `› check-state error › CSE-[12] `, while the
test titles it dictates in 5.2 do not start with `CSE-1` / `CSE-2`.
Rule: For every assertion after a press on a page that starts an environment, name what the press queues behind and
the timeout that covers it; and every log pattern in the tester procedure matches a title or line the design dictates.

### 2026-12-23: The queued retry also needs a per-test timeout that covers the container start (#491, judge_design round 1, architecture)
Same root as the entry above, from the architecture review. The page's EnvironmentRegion calls startEnvironment through
the terminal machine on mount (machine.ts:598-600), and openTerminal follows it in the same action queue. A start is
allowed 120 s (terminal-page.ts:22-23, ENVIRONMENT_START_TIMEOUT_MS). playwright.config.ts sets no `timeout`, so each
CSE test gets Playwright's default 30 s. Raising only the expect timeouts of (b) and (c) would move the flake from
the assertion to the test timeout. F3-F11 never list the action queue as a failure mode.
Rule: When a test presses a server-action control on the practice step, the design waits for the environment state the
queue needs first (or bounds the wait by ENVIRONMENT_START_TIMEOUT_MS), and sets `test.setTimeout` to cover that wait
plus the post-press assertions.

### 2026-12-23: 7.4 lists the progress-restore lines in an order the script never prints (#491, judge_design round 2, operations)
Revision 2 kept rev1's red criterion "attempts_hidden_before=yes ... then attempts_restored=yes,
lesson_progress_hidden_before=no, T31 OK progress-restore", and omits lesson_progress_restored=yes. The 5.4 script
prints lesson_progress_hidden_before, lesson_progress_restored, attempts_hidden_before, attempts_restored, then the OK
line, so a tester reading "then" as order sees a correct red run contradict the criterion.
Rule: A criterion that lists log lines with "then" gives them in the order the script emits, all of them, checked
against a simulated run of the dictated printf/sed.

### 2026-12-22: Key decision claimed the grader match "proves the checks dir exists at probe time" for a path it never matched (#407, judge_design round 1, architecture)
Section 12 justifies K2 step 4 with "path match on `checks/hold-check.sh` ... proves the checks dir exists at probe time
and rules out a probe against a slot that is not the grader's". The match is on a suffix, and step 5 probes the literal
`/workspace/.academy-grader/2000/checks`; the grader's real cmdline holds the full path
(`CHECK_SCRIPT` `d="$s/checks"`, `s="/workspace/.academy-grader/$u"`), which the design never compares. A moved scratch
root makes both probe halves fail with ENOENT, which prints the same `probe-denied-unread` as EACCES, so K2 cannot go red
on the case it exists for. Same defect the security judge recorded above, found independently from the "can the spec
fail" side.
Rule: Before a design says a step "proves" a precondition of a later step, name the exact value the later step uses and
show where the earlier step's oracle contains it; a suffix match proves nothing about the prefix.

### 2026-12-22: Job timeout sum added two step caps to a figure that counts capped steps only (#407, judge_design round 1, operations)
Section 6 kept `timeout-minutes: 75` with "59.75 + 3 + 10 = 72.75 < 75". The 59.75 of ci.yml:281-284 is the sum of step
caps on the cache-miss path; it leaves out every uncapped step, which took about 8.5 min in run 51093452416
(`pnpm test:e2e` 318 s, `compose up --build` 74 s, playwright install 20 s, course-unreadable 21 s, service-down 11 s,
several-courses 14 s, web recreate 10 s, others). With the two new caps the same path is about 81 min, so the job can
be cancelled first and the `if: failure()` artifact steps do not run. The ci.yml:165-166 and :281-284 comments, which
list the caps "59.75 in all", were left as they are and become false with the new steps.
Rule: A job timeout argument adds the new caps to the existing cap list and the measured time of every uncapped step,
and the design edits every ci.yml comment that enumerates the caps.

### 2026-12-22: Tester language check fails on the design's own K1 title and diffs against a moving origin/main (#407, judge_design round 1, operations)
Section 15's last static line must print nothing, but section 5 dictates the K1 title with "Время вышло", which that
line prints. It also uses `git diff origin/main`, which after a fetch turns main's later edits into `+` lines (the
#343 judge entry). A correct implementation fails the tester's own pass rule.
Rule: Run every tester check of the design against the design's own dictated text, and diff with `--merge-base`.

### 2026-12-22: Accepted a leak-scan coverage loss on a false claim about layer 1, and left the chunk loss unmeasured (#205, judge_design round 1, security)
Design 3.1 accepted that leak.spec stops scanning practice-page action answers "because the unit scan in
apps/web/test/fragment-scan.ts covers served strings by construction". fragment-scan.ts:171-173 says the opposite: its
inventory is hand-wired, a newly composed string "is missed here until it is added (e2e still scans the real bodies)",
and it holds no check-state strings at all. No other spec scans those answers (quiz.spec scans only page.content() for
explanations). Design 3.3 left practice-only client chunks "unmeasured" although the no-JS HTML lists their URLs and
the test can check whether each was captured and fetch the rest.
Rule: Before accepting a coverage loss in a defence layer, read the other layer's own scope comment and grep every spec
that could cover the lost surface; a loss that can be measured or closed in the same test file is measured or closed,
not recorded as information.

### 2026-12-22: "Comments that become false" left out the file header that the accepted coverage loss falsifies (#205, judge_design round 1, architecture)
Design section 3 accepts that the practice step's action answers (and maybe its own client chunks) are no longer
scanned, yet section 6 does not list leak.spec.ts:40-41, which says "every same-origin text body a signed-in learner
receives on each page kind is scanned". A learner with JavaScript receives those bodies on the practice step, so the
coder would ship a false header and nothing in the design tells him to touch it.
Rule: When a design states a loss (section "what is lost"), grep the touched file for every "every", "all" and "each"
claim about that scope and put each hit in the comment list with its new wording.

### 2026-12-22: Tester plan assumed installed deps and a persistent shell, claimed the slot in a private folder (#205, judge_design round 1, operations)
Section 9 starts at the build with no `pnpm install --frozen-lockfile`. The worktree has no apps/web/node_modules:
`playwright test --list` exits 254 ("Command playwright not found"), and typecheck "passes" only as a turbo cache replay
(FULL TURBO); with `--force` it fails TS2688. Every block uses `$S` set once, but each tester Bash call is a new shell,
so `> $S/list.txt` writes `/list.txt` (read-only file system). The t32 claim goes to the worktree's git-ignored plans/,
which no other session reads; the shared notes folder already holds a stale t32 claim in 205-notes.md. The green rule
"leak tests appear as passed" has no count, so skipped tests would also show the guard at 0.
Rule: Dry-run every non-stack block of the tester plan in a fresh shell per block in the target worktree; start with the
install, set every variable inside each block, claim slots in the shared notes folder, and give exact pass counts.

### 2026-12-22: Dictated coverage comments name "one gap" while other practice bodies are scanned nowhere (#205, judge_design round 2, security)
Round 2 fixed the action-answer residual, but the section 6 header text says every same-origin text body a learner
receives "is scanned ..., with one gap" (the practice action answers), and the fragment-scan.ts text says e2e scans the
served bodies "except the practice step's server action answers". The check-run event stream
(`/api/courses/.../attempts/<id>/events`, opened on practice mount when the initial state names a running attempt,
lib/check-bar/machine.ts:254-256, and after every check run) is not in leak.spec's TEXT_TYPE and is never read, and
neither are the terminal socket frames or text/css. Those gaps predate #205, but the new wording claims exclusivity, so a
reader takes the stream as covered. This is the #121 class: a dictated "only" comment without a counter-example grep.
Rule: Before dictating a comment that names the gaps of a scan, list every body the page kind can receive (actions, RSC,
fetch/SSE routes, sockets, every content type) against the capture filter, and either name each unread one or drop the
count.

### 2026-12-22: Chunk coverage claimed "covered, the test fails otherwise" on a regex whose name class was left open (#205, judge_design round 2, architecture)
Section 1 dictates "the matches of `static/chunks/<name>.js`" and a non-empty control; section 3.3 then says every chunk
the practice HTML names is in the capture "and the test fails otherwise". The built practice manifest names
`3v1p-ng2qfwlo.js`, `1_ewvycdf14q_.js`, `08pus-_c7gzbv.js`. A coder who writes `[a-z0-9]+` drops every name with `-` or
`_` (the `static/chunks/` anchor fails at the `-`), the list stays non-empty from the other names, and the test is green
with those chunks never scanned. The dictated parenthesis in the leak.spec header ("environment peek and start, terminal
open, check-state reads") also leaves out readAgentKeyStatus, which machine.ts:491-506 posts on every mount.
Rule: When a design's coverage claim rests on a pattern, dictate the pattern itself (bounded by delimiters, not by an
allowlist of name characters), run it over the real build's names, and give a control that goes red when the pattern
is too narrow, not only when it matches nothing.

### 2026-12-22: Green-run greps written from the --list format, not from a real isolated-stack log (#205, judge_design round 2, operations)
Section 9 step 5 counts `grep -E '✓.*\[chromium\] › leak\.spec\.ts:'` and expects 99. The --list output names the file
relative to testDir (`leak.spec.ts:392`), but the list reporter in the full `pnpm test:e2e` run prints
`[chromium] › e2e/leak.spec.ts:...` (530-e2e-final.log: 43 such lines, 0 for the design's regex), so a correct run
reports 0 and fails. The same step expects `grep -c 'T32 OK e2e'` to be 1, but every green log also has
`T32 OK e2e-cleanup`, so it is 2.
Rule: Every grep in a pass rule is run against a real log of the same script (a past isolated-stack log in a scratchpad)
before handover, and a stage name is matched whole (`grep -cx`), never as a prefix.

### 2026-12-22: Round 3 fixed the header parenthesis and dictated a new closed parenthesis in the guard message (#205, judge_design round 3, architecture)
Round 2 failed the leak.spec header for a parenthesis that read as the full list of practice actions. Round 3 put "such
as" into the comments, but the new dictated guard message reads "a practice-page server action (peek, start,
check-state or agent-key read) was posted (#205)", and 9.6 greps that literal, so the coder cannot reword it. The
practice page also posts openTerminal, restartEnvironment and readEnvironmentIdle (environment-region.tsx:66) to its own
URL, and the guard counts them. The section 1 rationale "every practice-page action (peek, start, openTerminal,
readLessonCheckState, readAgentKeyStatus)" leaves out readEnvironmentIdle in the same way.
Rule: When a round fixes a closed-list parenthesis, grep the whole design for every other "(a, b or c)" list in dictated
text (comments, messages, test names, tester greps), check each one against the code's full set, and write "such as"
or the complete set.

### 2026-12-22: Section 7 stated a reporter fact from the config's reporter list, not from Playwright or a CI log (#205, judge_design round 3, operations)
Round 3 added "GitHubReporter does not echo passing tests' stdout, so a green CI job does not show the `practice
actions posted: 0` lines". GitHubReporter alone is silent, but in Playwright 1.64.1 createReporters
(playwright/lib/runner/index.js:5417-5422) prepends a dot reporter when no configured reporter prints to stdio, and
github, html and json with an outputFile all return false. With CI set that is DotReporter, whose onStdOut (:3363-3366)
writes every chunk. The green main run 51084809423 (4b4351d) has 60 `scanned ... characters` lines in its
`pnpm test:e2e` step log. So the PR evidence the design gave up on is in the CI log.
Rule: A claim about what a tool prints in CI is checked in the installed tool's source or in a real CI job log
(`gh run view <id> --log | grep`) before it goes in a design, never read off the config.

### 2026-12-22: A file swap/restore procedure whose guards print but do not stop (#492, judge_design round 1, security)
Design 5.3 saved machine.ts to `$SCRATCH/492-machine.fixed.ts` with `cp -n`, then overwrote it with the base. Its guards
(`test ! -e ... && echo SAVE-OK`, `cmp ... && echo SAVED`) only print: run as one block, a stale copy from an earlier run
or an unset `$SCRATCH` (`cp` to `/492-machine.fixed.ts` fails) still lets `git show >| "$F"` run, and the restore puts the
stale copy (or nothing) back. Measured in a scratch repo: the fix was replaced by the stale file and `RESTORED-OK` was
printed. The design's own mutation step reuses the same save path, so its guard trips on the second use by construction.
Rule: A procedure that overwrites an uncommitted file aborts on a failed guard (`set -eu`, `: "${SCRATCH:?}"`, `|| exit 1`
before the overwrite), uses a fresh save path per swap, and is run once in a scratch repo with a stale copy and an unset
variable before it goes in the design.

### 2026-12-22: The red-run swap overwrote the fix after its own save guard failed (#492, judge_design round 1, operations)
Design 5.3 wrote "no SAVE-OK: stop" and "no SAVED" as comments, but every line ran unconditionally, so the `git show`
swap ran anyway. Simulated in zsh: with SCRATCH empty the uncommitted fix was replaced by base and nothing restored it;
with a stale copy from an earlier run the restore printed `restored=1` and `RESTORED-OK` over the older content. The
mutation step then reused "the same guarded steps", whose guard stops by design once the copy exists, and the green
rerun reused 492-green-1.log, which `tee` truncates (noclobber does not cover tee) before the counts are compared.
Rule: A destructive step in a tester block runs only through `&&` from the check that makes it safe (or `set -e` with
`${SCRATCH:?}`), each run writes its own log and save file name, and the block is simulated once with the guard failing.

### 2026-12-22: A new code comment cites a spec row for more than the row says (#492, judge_design round 1, architecture)
Comment C2 says "checks.md B30 counts the attach read as a re-read". B30 names only the read after a 409 attach (B5-B7)
and the read after a held reconnect (B13). The attach read after a `started` answer (B4), the one BL9k tests on a page
with a known baseline, is named by B29 ("the read after a start answer"), and B29 applies only after B28. Section 2a
quoted B30 precisely; the comment shortened it into a claim the row does not make, so a reader who checks B30 finds the
justification missing for the very case the scope decision adds.
Rule: A comment that cites a spec row says only what that row says; when the rule rests on several rows, name each row
with the case it covers, and check the comment against the row text, not against the design's own summary of it.

### 2026-12-23: Tester procedure skipped the lesson-schema build and ran isolated-stack.sh in a tree with no .git (#372, judge_design round 1, operations)
Section 8 steps 2-4 run `pnpm --filter @academy/web test` and vitest on six files in a worktree where
packages/lesson-schema/dist does not exist (git-ignored, built only by turbo's ^build); course-pages.test.tsx fails to
load with `Failed to resolve import "@academy/lesson-schema/schema"`, so the red set and "PG2/PG4 still pass" cannot
come out as written. Step 5 runs isolated-stack.sh in a `git archive | tar -x` export, and the script's line 71
(`git rev-parse --show-toplevel` under `set -euo pipefail`) exits 128 there before any stage. The step also gated a
shared slot on `docker compose ls`, which showed neither t31 nor t32 while both were held by other sessions.
Rule: Every command of a tester procedure is run once in the target tree (fresh worktree, archive export) before the
design is handed in; a shared slot is used only when the orchestrator assigns it, never by a self-check.

### 2026-12-23: A scratch patch pasted into the design lost its blank context line (#471, judge_design round 1, operations)
Section 7.5's hold.patch was copied from a verified file into a markdown fence; the hunk's last context line (a single
space) did not survive, so the block says `@@ -29,6 +30,9 @@` over five old lines and `git apply` of the file the tester
writes from it fails with "corrupt patch at line 22". The stack-timing stage also named only success lines: no rule for
an unrelated stage failing, an `up --wait` timeout or a noisy delta under host load, and `^T31 OK e2e` also matches
`T31 OK e2e-cleanup`.
Rule: Re-extract every pasted patch or script from the design text itself and run it (`git apply --check`), and give
every stage of a tester plan an anchored pass line, a rerun rule and a base attribution, not only the green path.

### 2026-12-23: A new test's "why it can fail" was never put to a mutation (#471, judge_design round 1, architecture)
Design 6.1 said T4 (retry focus with the answer's check-state read held) "fails if a boundary splits the retry commit
from the focus taker", but T4 was only ever red on base through the shared page deadline. Measured: a Suspense around
the theory text waiting on the read keeps T4 green, because the already revealed mark boundaries hold the whole retry
transition; a StepRow boundary that remounts on every render (no hold) keeps it green too; only both together redden
it, and then not on every run. The mechanism the design relies on (the transition is held) was not asserted at all.
Rule: Every new test in a design names a mutation of the change itself that reddens it alone, measured, and asserts the
mechanism the design claims, not only the end state.

### 2026-12-23: Design 2.3 dictated a false reason for `typeof` over `instanceof` (#471, judge_code round 1, architecture)
Design 2.3 said `typeof` narrowing is needed "because on the client the prop is React Flight's thenable", and 2.2 that
`instanceof` works on the server because the input is "not a Flight thenable". Every Flight client Next 16.4.5 ships
(`react-server-dom-{webpack,turbopack}` browser/edge/node) sets `ReactPromise.prototype = Object.create(Promise.prototype)`,
and a `$@` reference resolves to that chunk, so a streamed mark is `instanceof Promise` on the client too. The coder
copied both reasons into step-row.tsx and rail-view.ts, where they now misinform the next reader.
Rule: A design that dictates a comment stating a library's runtime behaviour cites the line in the installed package
that proves it; otherwise the comment says only what the code itself guarantees.

### 2026-12-23: A "scroll unchanged" assertion recorded before the test's own click scrolled the page (#373, judge_design round 1, architecture)
Design 5.1 `expectPressKeepsPage` records `scrollY`, then runs the press, then asserts the scroll position is the same.
In T2 the press follows the skip link: `/#main` scrolls the (tall) dashboard so `main` is at the top and the
non-sticky header with the brand link is above the viewport. Playwright's `click()` scrolls its target into view before
clicking, and `locator.focus()` (the Enter rows) scrolls too, so "brand link click on /#main" and "brand link Enter on
/#main" fail at `scroll position` on a correct fix: the test moved the page, not the app. R1 runs only base, where an
earlier clause fails first, so the red proof hid it; R2 and CI on the fix would have shown it.
Rule: For every "X unchanged" clause, list what the test's own actions do to X between the record and the assert
(auto-scroll on click, focus scroll, viewport changes), and record after them; walk each press row from each start
state (top of page, after a fragment link).

### 2026-12-23: Dictated frame-nav comment says the current link "does nothing" while D5 closes the Sheet (#373, judge_design round 1, architecture)
Design 4.2 dictates "so the link marked current is the one that does nothing" above NavLink. The same design's D5 keeps
the Sheet closing on that press (focus to "Меню"), T4 keeps Ctrl/Cmd and middle clicks opening a new tab, and F4 leaves a
pre-hydration press a document load. The #156 and #480 lessons again: a dictated absolute the design itself qualifies.
Rule: Read each dictated comment against every decision and failure row of the same design (D-items, F-rows, tests) and
state what the code decides ("the press PageLink cancels"), not what the user sees.

### 2026-12-23: Tester procedure never runs the real fix, and T3's hold is dictated as a bare path (#373, judge_design round 1, operations)
Section 6 runs R1 on base product files and R2 on a mutant page-link.tsx, so the coder's PageLink is never built by
`next build` nor run in a browser before judge_code; "green is CI's" comes after judge_code and the commit. T3 says
"`page.route` on `catalogPath(course.id)`": a string pattern is resolved against baseURL and anchored `^...$`
(playwright-core 1.64.1 coreBundle.js globToRegexPattern), so it never matches the RSC request `...?_rsc=...` and
nothing is held. Reruns on an unrelated failure are unbounded, at about 20 minutes a run, not the 10-12 stated.
Rule: A red-proof procedure also has one green run on the exact tree the judges review, with a cap on inconclusive
reruns; a route the design dictates is written as the URL predicate the repo's held helpers already use.

### 2026-12-23: Revision 2's attempt cap leaves R1 outcomes unassigned, and "prints exactly" is false under rg -n (#373, judge_design round 2, operations)
Section 6 lists R0's outcomes in full, but for R1 attempt 1 it names only "all as stated", "NV5 red as stated plus another
test" and a wrong clause. An infra fault (a stage before e2e, `isolated-stack exit` not 1, `teardown failed=1`, no e2e
summary) and an NV5 test green on base fall in neither the cap's stop list nor a rerun rule, so the tester must guess
between a 20-minute rerun and a stop. Separately, 6.5 step 4 and 6.6 step 7 say `rg -n '^T32 RESULT '` "prints exactly
`T32 RESULT OK`", while `-n` prints `<line>:T32 RESULT OK`.
Rule: Each run of a tester procedure gets an exhaustive outcome table (every outcome maps to pass, rerun or stop, with
an "anything else: stop" row), and a criterion that says "prints exactly" is checked against the command's real output.

### 2026-12-23: Revision 2's dictated `prepare` comment says every scroll and focus move of the test happens before the record (#373, judge_design round 2, architecture)
Design 4.3 dictates above the `prepare` field: "Everything the test itself does that can scroll or move focus (click and
focus scroll their target into view, ...) happens here, before the record". The same design's 5.1 makes `press` a
`click()` or an Enter after the record, and its 5.2 table has a column "Test's own moves after the record" listing that
`click()` (its scroll-into-view, predicted a no-op) and, implicitly, its focus move: Chromium focuses a clicked link,
which is why `focusAfter` is the pressed link. So the comment is false for every click row, and it also lists "click"
as a prepare action, which rows 1-4 do not have. The #156, #480 and round-1 #373 lessons again, in the revision that
fixed the round-1 comment.
Rule: After rewriting a section, read each dictated comment against the tables of the same revision that describe the
same steps (here 5.1 and 5.2), and phrase what runs before a boundary as "before the press", never "everything".

### 2026-12-23: Revision 3 passes every `teardown failed=1` as "left objects of the run behind", owner damage included (#373, judge_design round 3, security)
Rows R0-4 and R1-6 pass a run whose only defect is `teardown failed=1` and say it means the teardown "left objects of
the run behind". In `isolated-stack.sh` `failed=1` also comes from the owner checks after the cleanup: `tfail "owner
volume academy_db-data or image academy-web:local missing"` (:356), `tfail "owner volume academy_transcripts missing"`
(:364) and `tfail "owner container missing: <name>"` (:372). Those lines mean the owner's real stack lost an object
during the run, the exact event the protected-set check exists to catch, and the design sends it to "pass: go to R1",
pasted only among "own leftovers". The orchestrator's accepted deviation was about leftovers, not about owner damage.
Rule: Before a decision row passes on a script's aggregate flag, list every line that sets the flag (grep the setter)
and split the row by cause; a line that reports harm to objects the run does not own is always a stop.

### 2026-12-23: R0-4/R1-6 "Means" column states one cause of `teardown failed=1` as the only one (#373, judge_design round 3, architecture)
Found independently of the security entry above. The 29 `tfail` calls in `isolated-stack.sh` (:289-372, counted from
`grep -n tfail`) fall in groups: a failed removal or `left behind:` (:343, :349) means an object of the run is still
there; a failed `list of ...` means its state is unknown; `rm -rf of the temp directory` (:335) is a host directory; and
:356, :360, :364, :372 concern the owner's objects. The rows' "only the teardown ... left objects of the run behind" is
true of the first group only.
Rule: A "Means" cell for a flag is written from the setter's full list (grep `tfail`), and a row that passes names the
setter lines it accepts by their text.

### 2026-12-23: R0-4/R1-6 let a run that damaged the owner stack go on to a second stack run (#373, judge_design round 3, operations)
Same root as the two entries above, from the recovery side: after R0-4 passes on `teardown failed=1` the procedure
starts R1 on the other run name, so a run whose teardown printed `owner volume academy_db-data ... missing` or
`owner container missing: ...` (isolated-stack.sh:356, :364, :372) is followed by another 20-minute stack run
against a host whose main stack is already damaged, and the only trace is a pasted line in "own leftovers".
Rule: A row that continues to the next stack run after a teardown failure first proves, by an anchored grep run in
the tester's shell, that no teardown line names an object the run does not own; any such line stops all stack runs.

### 2026-12-23: The tester procedure had no Design conformance step for components the dashboard renders (#373, judge_code round 1, architecture)
Design section 6 (6.1-6.7) changes `top-bar.tsx` and `frame-nav.tsx`, rendered by `design/pages/dashboard/` (`Status:
ready`), and changes the press behaviour behind dashboard AC1, AC9 and Interactions :125-128, yet no step produces the
ADR-0006 item 5 section. The tester followed section 6 and reported it "not run"; judge_code had to FAIL on it. The
2026-11-17 #150 lesson again.
Rule: When the changed files are rendered by a page with `design/pages/<slug>/`, the tester procedure has a Design
conformance step that lists every AC id of its acceptance.md with the test that answers it or the reason it cannot
differ, and the raw colour grep of the diff.

### 2026-12-23: Run plan falls back to t32 but greps only `^T31` (#467, judge_design round 1, operations)
Section 11.3 says to rerun with t32 when the log has `T31 STOP`, then judges the run by `grep -c '^T31 RESULT OK'` and
`grep '^T31 FAIL '`. isolated-stack.sh prints its lines with `PREFIX=$(printf '%s' "$run" | tr a-z A-Z)` (:68), so a
green t32 run has no `T31 RESULT OK` line and the pass rule reports it red; run B's expectations name `T31` only. With
several worktree sessions sharing t31 and t32, the fallback path is a likely one.
Rule: Every log pattern in a run plan uses the run's own prefix (`<PREFIX>` = the run name upper-cased), on every
fallback path the plan offers.

### 2026-12-23: Dropped the machine's view publish with its status, so the panel stays "starting" (#563, judge_design round 1, architecture)
Design 2.3 said: on a `practice-locked` start answer, `CheckBarMachine` sets phase idle and calls `onPracticeLocked()`
"instead of `#publish`". But `#publish` does two things (machine.ts:799-808): it always calls `onView` with the new
view, and only then `onStatus`. `start()` has already published a view with phase `starting` (:273-281), and the
panel gates the button on that published view, not on the machine's private phase: `runChecksReason` returns
`waitForCheckReason` for `view.phase === "starting"` (status-line.ts:271-272), and `runChecks` returns while a reason
is set (check-bar-panel.tsx:187-191). Skipping `#publish` leaves the panel's view at `starting` for good, so in the
open-again case (F2, PL2) "Проверить" stays aria-disabled with "wait for the check" shown and no press starts a run.
The design's "phase idle keeps next press works" was reasoned from the machine's field, not from what its consumer
reads.
Rule: When a state change is moved off a notification path, list everything that path also delivered (views,
derived flags) and keep each one; prove "the next action works" through the consumer's own gate, not the producer's
internal field.

### 2026-12-23: An e2e guard counted requests that the router queues behind the held refresh (#563)
Design PL1 held the practice page's refresh, pressed "Проверить" twice more and asserted that the count of refused
start responses stayed 1 while held, citing it as F1's red proof. In next 16.4.3 a server action goes through
`callServer` -> `dispatchAppRouterAction` (sequential-call-server.js), and `dispatchAction` appends any non-navigate
action to the queue while the refresh is pending (app-router-instance.js:142-172). So without the `isPending` guard
the second start POST does not leave the browser until release: the count is 1 either way, the start publishes no
status text (machine.ts:273-281), and PL1 stays green on the unguarded code. The queued POST fires after release and
only then makes the count 2, which PL1 never measured.
Rule: A guard that holds one request must assert on what the unguarded code would do after the hold ends too; before
counting browser requests during a hold, check whether the client queues them behind the held one.

### 2026-12-23: PL1 counts Next's link prefetches of the practice path as refreshes (#563, judge_design round 2, operations)
PL1 steps 4 and 7 rely on `holdRefresh`'s `heldCount` being exactly 1, but `isRefreshOf` (held-refresh.ts:20-26) matches
any GET fetch of the path, and `router.refresh()` calls `invalidateSegmentCacheEntries` -> `pingVisibleLinks` (Next
16.4.5 segment-cache/cache.js:281-283, links.js:285-305), which re-prefetches every visible Link. At Desktop Chrome
1280 the rail (`xl:block`, step-frame.tsx) is visible and holds the "Практика" self link (step-row.tsx:31-34), so a
prefetch of the practice path (rsc 1, next-router-prefetch 1) is held and counted too, and step 7 goes red on correct code.
The repo already tells the two apart (`isNavigationRequest`, held-navigation.ts:37-46).
Rule: Before a test asserts an exact request count on a page path, list every client request to that path (prefetches of
visible self links included) and filter by headers, not by method and resource type.

### 2026-12-22: Dictated "press" comments contradict ia.md B38 and the design's own MB-3 rows; no conformance block (#486, judge_design round 1, architecture)
The START_PRESS_STATES comment says "a start that answers running ends the press", but ia.md B38 lists "after a start
that succeeded the ticket" as the press's own request (and the F2.1 re-set of #569 will need it). The dictated SE
`shown` doc "for a status action, the state whose action was pressed (B38)" is false for the design's own MB-3 rows
(start answered running then ticket 401, Open here's later try 401: shown connecting). The design also edits the lesson
page (AC117-AC125 bind #486) and has no Design conformance block, no tester conformance step and no PR-body list of the
ACs left red with their follow-up issues (ADR-0006).
Rule: When a design's record has a narrower lifetime than the spec term it is named after, its comments say what the
record covers and that the spec's term is wider; every page AC that names the issue gets a built / not-built row.

### 2026-12-22: Tester procedure assumed an idle host and stopped a half-done swap without restoring (#486, judge_design, operations)
Step 2 says "all pass" and step 6 "exactly these fail", but on base at load average 140 the step 2 command itself fails:
chunk.test.ts (fast-check, 30k strings) and lesson-layout.test.tsx time out at 5000 ms. Only step 3 carried a timeout
allowance, and only for two other files. Step 6 also prints `differs=` inside the swap loop and then says "else stop",
so a file that does not differ is found only after the others are already swapped to base, with no restore step.
Rule: Every "all pass" or "exactly these fail" step says how a "Test timed out" outside the named rows is handled, and a
precondition check runs before any destructive step, never inside it.

### 2026-12-23: Step 9 compares an rg count with a git grep -E count that cannot match `\b` (#486, judge_design round 2, operations)
Step 9 asks the tester to report the raw colour grep on the working tree (`rg`, Rust regex) and on BASE
(`git grep -nE`, the system ERE). On this host the clean BASE tree gives 307 lines with rg and 12 with `git grep -nE`,
because the macOS ERE does not treat `\b` as a word boundary; `git grep -nP` gives 307. The tester would report a jump of
295 hits that the change never made. Also, in steps 6c and 7 a named red row that times out under load has no action:
the load rule only covers rows outside the named ones.
Rule: Two counts meant to be compared use the same regex engine (`git grep -P` beside `rg`), run once on the clean base
before the design ships; every named-row expectation says what to do when that row times out.

### 2026-12-23: Rev 2 fixed the START comment but kept the SE doc false, waived ADR-0006 evidence on a misread source (#486, judge_design round 2, architecture)
The rev-2 SE `shown` doc says "while a status action's own request is pending (B38), the state whose action was
pressed". B38 counts the ticket after a successful start as Retry's own request, and the design's own section 0,
START_WINDOW_STATES comment and MB-3 row 1 show `connecting` there, so the doc is false in the case rev 2 was written to
fix. Step 9 also drops the screenshots, the token block diff and the destructive contrast that ADR-0006 item 5 requires,
citing "the changed states need a faked 401 (research 6)"; research 6 says a real 401 is reachable by revoking the session
server-side, and `isolated-stack.sh --e2e --design-shots=<dir>` already takes the shots and colours. Section 4 calls #570
a dev issue while it is labelled tier:design, and rev 2 dropped rev 1's note on the eight "Expected to fail until #486"
markers in acceptance.md, which `Closes #486` leaves pointing at a closed issue.
Rule: A fix to a comment is checked against every case the design itself names as the exception; an ADR evidence item is
dropped only as a listed deviation, and the reason quotes its source correctly.

### 2026-12-23: Rev 3 conformance covers one of the two design pages the diff touches and takes no prototype shots (#486, judge_design round 3, architecture)
The diff edits `app/(app)/courses/[courseId]/lessons/[lessonId]/practice/page.tsx`, the page of
`design/pages/lesson-practice/` (Status: ready, AC1-AC7; AC4 is the `starting` reason and "Действия items disabled",
which the new `actionsDisabledReason` branch sits next to), but section 4 lists only `design/pages/lesson` ACs, so the
tester copies a table without lesson-practice and judge_code must FAIL on ADR-0006 item 5 ("every AC<n>"). Step 10 takes
app shots only (app-recreated, and lesson-theory, a page the diff does not touch); ADR-0006 item 5 and tester.md step 7
ask for prototype shots too (`file://` prototype, 375/1280, light/dark), and the screenshots deviation row covers only
the new states, so the missing prototype pairs are neither taken nor listed.
Rule: List every `design/pages/<slug>/` whose route or components the diff touches (map each changed app file to its
page) and give each page's ACs rows; the screenshot step names both halves of each pair, prototype state and app shot.

### 2026-12-23: Step 10 dictated commands that do not work on the real script and JSON (#486, judge_design round 3, operations)
Revision 3 step 10c passes the colours JSON's `color`/`backgroundColor` to `design_tokens.py pair`, but Chromium
writes them as `lab(...)` and `pair` accepts only oklch/hex (ERROR, rc=2 on a real earlier run's JSON); the spec
records `colorOklch`/`backgroundColorOklch` for exactly this. `ls "$D" "$D/lesson"` cannot show the
`lesson-theory/app-*.png` files it is said to list, and the `^R FAIL` filter drops the script's `R TEARDOWN FAIL` lines,
so leftovers that block the next run go unreported.
Rule: Run every dictated command against the real script's output formats and a real artifact from an earlier run
before writing it into the tester procedure.

### 2026-12-23: Rev 4 pairs the practice shots in light only and lists no deviation for the dark half (#486, judge_design round 4, architecture)
Step 11b takes `lesson-practice/proto-{starting,default}-*-{light,dark}`, but the app half comes from step-shots.spec.ts,
which writes `app-<state>-<width>-light.png` only (it asserts `html` is not `.dark`). Step 11's pair list silently uses
`-light` alone, and section 4 has no row for the missing dark app shots, so the PR body rule ("every partly, red,
not-run and not-reachable row") leaves out an ADR-0006 item 5 requirement (375 and 1280, light and dark) and
judge_code must FAIL it.
Rule: For every screenshot pair the procedure lists, check that both halves exist in every width and theme ADR-0006
item 5 names; a half no spec produces gets its own section 4 row, so the PR body lists it as a deviation.

### 2026-12-23: E-keep-401 revokes the session from a second page of the same context, which also empties the held request's cookie (#570, judge_design round 1, operations)
Section 7 holds the restart's server action in the browser, signs out "through the user menu" on a second page of
the same context, then continues the held route and expects B37's 401. The cookie jar is shared by the context and
the sign-out action clears the cookie in it, and Chromium attaches cookies when a continued route is actually sent,
not when it was paused: a probe with Playwright 1.64.1 (hold a POST, clear the cookie from a second page of the same
context, `route.continue()`) showed `request.headers().cookie` set while paused and no Cookie header at the server.
So the released restart reaches proxy.ts without a session cookie and gets its 307 to /sign-in, never the data
layer's 401. #486's design had already named the working route ("revoke the session server-side while the page keeps
its cookie"); the research marked it "not tried". The same section's `release()` "unroutes and continues", and
`page.unroute` hands a held route on, so a `continue()` after it throws "Route is already handled!".
Rule: An e2e step that changes auth state mid-request runs in a separate context (or through an API call with the
cookie) from the page under test, and its arrange steps are probed once before the design is handed over.

### 2026-12-23: The fix for a double wrap was described as "unwrapped once" in a row that goes into the code header (#570, judge_design round 2, architecture)
Rev 2 fixed round 1's nested unmount snapshot by having `#baseStatus()` return `#unmountedStatus` first. Section 0
and row KE4 then say the getter returns that snapshot "unwrapped once". Nothing is unwrapped: the snapshot is the
wrapped status (`starting` with `connection`, or the KE session-expired status), and the getter returns it as it was
taken, with only `withAgentKeyNote` applied, as KP9 itself says ("keeps it as it was"). Section 2 copies the section 1
rows into the machine.ts header comment one line per row, so a faithful coder writes a false mechanism into the code.
Rev 2 also says #486 rev 2 "had no status-action window", which it had (486-design.rev2.md:12, :35, :55).
Rule: Before handing over, read every row and sentence a fix adds against the code path it describes, word by word.
Wrapped, unwrapped, cleared, kept: each verb is a claim about the code. A row that goes into a header comment is a
dictated comment.

### 2026-12-23: E-keep-401's revocation was probed in the browser jar only, never on the server's answer (#570, judge_design round 2, operations)
Rev 2 moved the sign-out to a second context and its E0b-1 probe checked that the held action still carries the cookie,
against a fake http server. Nobody checked what the real app does with a revoked cookie inside a server action. Better
Auth's getSession deletes the session cookie on a null session (session.mjs:153-156), nextCookies writes that through
`cookies().set` (next-js.mjs after-hook), and Next 16 then re-renders the page in the action's answer
(action-handler.js:926), where the lesson page's requireSession (page.tsx:48) redirects to sign-in. A minimal Next
16.4.5 app showed it: the action that expires the cookie lands the page on /signin, the same action without the cookie
write leaves it in place. E-keep-401 cannot pass as designed, and its failure would read as the fix's, not the arrange's.
Rule: An e2e arrange that makes a real server answer differently (401, refused, expired) is probed against the real
framework path the answer takes (auth library hooks, framework re-render, redirects), not only against a stub server.

### 2026-12-23: Stack procedure with no slot claim and a red-run table blind to dependent projects (#649, judge_design round 1, operations)
Section 8 says RUN is "assigned by the orchestrator" but has no claim and release step, although isolated-stack.sh
has no lock and two sessions collided on t31/t32 the same day (side-session notes, stack-collision-2026-12-23.md).
R0 expects "1 failed" and stops on "anything else", but a failure in the `terminal` project makes Playwright skip
`terminal-webkit` and `terminal-firefox` (runner/index.js:6757, hasFailedDeps), so the designed red also prints
"did not run" and the table can stop a correct R0. The background stack line also sets no variable and no `cd`.
Rule: A stack procedure claims the run name atomically before the first run and releases it after the last
teardown, and each red-run expectation lists every count the reporter prints, dependent projects included.

### 2026-12-23: Section 8 blocks rely on `set -e`, which the Bash tool's shell ignores (#649, judge_design round 2, operations)
Rev 2's C0, B5/B6 launches, C9 and the swap/restore blocks are written as one Bash tool call starting `set -eu;`.
The tool evaluates the call in zsh inside a construct where errexit has no effect (measured: `setopt` lists
errexit, yet `false; echo AFTER` prints AFTER). In that shell C0 run against another session's claim prints
`mkdir: File exists`, overwrites that session's owner file and prints CLAIMED; B5 with a foreign owner launches the
stack; C9 with a foreign owner removes the claim and prints RELEASED. The architect's fail-closed reasoning was
checked under `bash -c`/`zsh -c`, not in the shell the tester actually gets.
Rule: A dictated tester block that must stop on failure runs as `bash -eu <<'EOF' ... EOF` (or chains every guard
with `|| exit 1`), and its fail-closed path is executed once in the Bash tool itself before the design is handed on.

### 2026-12-23: Stack collision check built from two process snapshots, disk floor checked once, cleanup only on a full pass (#662, judge_design round 1, operations)
Design rev 2 section 7.2 S2 lists matching processes with one `pgrep -f` and the run's own group with a second, and
reads any difference as COLLISION, which S3 answers with SIGKILL of our own run and no teardown. Every bash
subshell of isolated-stack.sh (`$(...)`, a pipeline part, a fork before exec) carries the script's command line, so
one that starts or ends between the two calls is a false COLLISION: a subshell-heavy stand-in gave 93 of 200. The
5 GiB floor is checked only in S0, while free disk moved 7, 11.3, 10.05 GiB within minutes beside another session's
t31 run, and S2 runs mid-run without a disk line. S6 (shots and cleanup) runs only when the whole run passed, so the
known unrelated main-suite timeouts leave apps/web/test-results and .next in the worktree and the shots unharvested.
Rule: A collision test classifies one process snapshot (pid, pgid, command) and is rerun before any kill; a disk floor
is rechecked in every mid-run check with a stated action; cleanup steps run on every outcome, not only on a pass.

### 2026-12-23: Rev 3's SIGINT stop was proven on `sleep`, not on a stage child that handles SIGINT (#662, judge_design round 2, operations)
7.2 S3b sends one SIGINT to our run's process group and expects the EXIT trap, teardown and `RESULT FAIL`. The
measurement behind it (section 11, O-h 2) used `sleep 100`, which dies by the signal. Every stage of
`run_e2e_stages` is an `if <pnpm/playwright/docker compose>; then ... else status=1; fi`, and those children catch
SIGINT and exit with a code. Bash then waits for the child and goes on (wait-and-cooperative-exit), so the `if` takes
its else branch and the next stage starts. A stand-in with `node -e` that handles SIGINT inside `if` showed it in
/bin/bash 3.2: after one group SIGINT, `FAIL stage1`, `NEXT STAGE STARTED`, and the next stage's node running. The
low-disk stop does not stop the run in the e2e stages.
Rule: A stand-in that proves a stop signal runs the same shape as the real script at the moment it is signalled (a
foreground child that handles the signal, inside `if`/`||`), not a bare `sleep`.

### 2026-12-23: S3c claims errexit covers every docker call, but its image lines fail open (#662, judge_design round 3, architecture)
Rev 4's S3c says "A docker error ends the block (-e) at that line". Its two image lines (removal and final check,
plans/662-design.md:630, :646) are `if [ -n "$(docker image ls -q "$image")" ]`: the status of a command substitution
inside a `[` argument is discarded, so a failing `docker image ls` reads as "no image". Measured under `bash -eu` with a
`docker` shim that exits 1: `OK nothing left: image a:t99`, rc 0. isolated-stack.sh guards exactly this (`$? -ne 0`
at :352, and "A failed listing must be a TEARDOWN FAIL, not read as absent" at :319), and its preflight (:117-120)
STOPs on a leftover `<run>` image, so a false `CLEAN-OK` lets S5 release a slot that every later run then refuses,
with no claim left to explain it. The O-h (2) shim always exits 0, so it could not catch this.
Rule: In a fail-closed block, every listing whose result is tested is first assigned (`ids=$(...)`) on its own line,
never tested inline inside `[ ]`, and the shim check includes one run where that listing fails.

### 2026-12-23: S3c copied teardown's order under `bash -eu`, so a SIGKILL mid-probe dead-ends it (#662, judge_design round 3, operations)
Rev 4's S3c removes objects in the order of isolated-stack.sh teardown (:300-341), which removes the probe helper
after compose down because the probe normally removes its own helper in its EXIT trap. After SIGKILL that trap never
runs, so `probe-helper-academy-<run>-<run>` (no project label) stays on `wks-<run>-internal`; S3c's
`docker network rm` of the project networks then fails with "active endpoints" and `-e` ends the block before the
helper step, on every rerun. The teardown survives this because it continues past a failed step; S3c does not.
Measured with a docker shim: two runs, both rc=1 at the network step, helper still alive.
Rule: When a cleanup replaces a trap that was killed, list every object whose own trap was killed with it and remove
those first, or let the cleanup continue past a failed step, before copying the original order.

### 2026-12-23: Accepted latency on the result path, and read "same response" as "same commit" (#608, tester r1)
Rev 1 put `refresh()` from `next/cache` inside `sendQuizAnswers` and listed the extra page render as F4 "accepted: one
server render, no extra round trip". The render sits on the path the learner waits on: the result block cannot show until
the action response, now carrying the page, arrives. Under load, with StepIdleWatch's `readEnvironmentIdle` serialised
ahead of the send at hydration, Q1's result block missed its 5 s focus budget in 2 of 2 runs and S-back-stale's
`passByUi` once. The design also claimed the rail updates "in this same response", and the 1280 shot showed lesson 01
still not started: the result block committed before the refreshed tree, so one response did not mean one commit.
Rule: Latency is never "accepted" on a path a focus or visibility assertion waits on; put extra work after that path
(a background refresh after the result is shown) and keep the existing budget as the guard. A claim that two updates
land together names the commit that does it and the check that sees both in it, not the response that carries them.

### 2026-12-23: Test plan ran host commands in a worktree with no install, miscounted the setup project, chained a route with continue (#687, judge_design round 1, operations)
The #687 plan's 2.0 typecheck, the 2.1 `--list` check and the stack's host-side Playwright all need
`apps/web/node_modules` and `packages/{db,lesson-schema}/dist`; the fresh worktree has neither (`pnpm --filter
@academy/web exec playwright` prints `Command "playwright" not found`), and `pnpm --filter @academy/web typecheck`
skips turbo's `^build`. Section 2.3 expected 140 / 6+1 / 7 for the account blocks, but `--project=chromium` pulls the
setup project in once per invocation (measured with Playwright 1.64.1: `--repeat-each=2` on a 7-test serial file lists
15), so the reporter prints 141 / 7+1 / 8. The route delay used `route.continue()`, which skips the earlier
`useOwnBucket` handler, so the delayed delete-user request lost its X-Forwarded-For bucket.
Rule: A test plan for a worktree starts with `pnpm install --frozen-lockfile` and a turbo build of the package's
dependencies, every expected count includes the dependency projects' tests, and a diagnostic route added on top of
another handler of the same URL uses `route.fallback()`.

### 2026-12-23: Dictated code comment misstated the sweep it explains (#687, judge_code, architecture)
Round 3 (R3.2) dictated the K2 comment "The sweep ends at a size narrower than the shell prompt". AC13_SIZES
(check-run-page.ts) ends at 1280x800, which the CI trace itself shows at 43 columns, and the sweep then restores
1280x720. The narrow sizes are the 320 px steps before the last one; R3.1 says so correctly ("the sweep's last
narrow size"), the comment text dropped the qualifier. The coder copied it verbatim, so a false comment would ship.
Rule: Before dictating a comment, check every factual clause in it against the code it names (constant lists, order
of steps), not only against the analysis it summarises.

### 2026-12-23: The slot claim is released while a TERM-ed run's foreground child keeps working (#653, judge_design round 1, operations)
Research 3 recorded that SIGTERM to the script pid runs the EXIT trap at once with the foreground child still
running. The design carried only "the trap releases" from it. Measured: after `kill -TERM <script pid>` during a
foreground `sleep 7`, the trap ran, the script exited and the child lived on as an orphan. In isolated-stack.sh that
child is `compose up --build` or the e2e suite, so teardown frees the slot while the run's work continues, and the
next claimer collides with it exactly as in #471.
Rule: A lock released from a trap is released only after the holder's own children are stopped and gone; trace
every research note about what survives the trap into the release order.

### 2026-12-23: Slot claim design left out runs from worktrees that predate it (#653, judge_design round 1, operations)
Of 66 worktrees, only this one has the claim. A run of the old script takes no claim and the new one cannot see it,
so the #467 race (two runs seconds apart, both pass the preflight) is still possible until every active worktree
is rebased. Section 9 "Deploy awareness" and the README text ("a second run of the same slot stops at once") say
nothing about this.
Rule: A coordination change that only works when every participant runs the new code states the mixed-version
window and what covers it until then.

### 2026-12-23: Test harness spin-waits with no deadline and no kill of its claimers (#653, judge_design round 1, operations)
Step 4 of the claimer spins until `done` with no deadline, and the test's EXIT trap only removes `D`. If the test
stops before it creates `done` (set -e, a failed assert, Ctrl-C), the claimers busy-spin forever, burning CPU on a
Mac shared with running stacks. T11 also leaves an orphan `sleep 30`.
Rule: Every wait loop in a test has a deadline, and the test's EXIT trap kills every process it started.

### 2026-12-23: No safe tester plan for the isolated-stack.sh half of the change (#653, judge_design round 1, operations)
Section 5 tests only the library. The edits to isolated-stack.sh (source path, the two traps, the STOP line and rc,
the teardown release) have no check. The only way to run that script is against a real slot that other sessions use
right now.
Rule: When a change edits a script that touches shared resources, the design gives the tester a way to run it
against a stub, and that way cannot reach the real resource.

### 2026-12-23: The test's EXIT trap SIGKILLs recorded pids after they were reaped (#653, judge_design round 2, security)
Rev 2 section 5 has the EXIT trap `kill -KILL` every pid in `$D/pids` and `$D/child.*`. Claimers T3, T11, T13 and
T14 are `wait`ed in their case, and the `child.*` pids are reparented grandchildren that launchd or init reaps when
they die (T11 even kills its child before the trap kills it again). Once reaped, the pid is free. The test spawns
thousands of short processes (T2 and T8 at N=50), and macOS pids wrap at 99999, so the trap can SIGKILL an unrelated
process of the user, such as another session's compose or the editor. The design guards against exactly this pid
reuse in the claim itself (pid plus start time) and then drops the guard in its own cleanup.
Rule: A cleanup that signals a recorded pid either holds it unreaped (a direct child not yet waited) or re-checks its
identity (start time recorded with the pid) right before the signal.

### 2026-12-23: The I3 docker stub body expands `$*` when the stub is generated (#653, judge_design round 2, security)
Section 5b writes the stub with an unquoted heredoc (`<<STUB`), and escapes `\$*` on the log line, but the I3 body
`case " $* " in *" config "*) exit 1;; esac; exit 0` is not escaped. `$*` is expanded in the generating bash, which
has no arguments, so the stub always exits 0 with empty output. `compose config` then succeeds, the guard's node
fails on `JSON.parse("")` with `T32 FAIL guard base` (no `: compose config failed`), and I3's own check goes red on a
correct change.
Rule: Every literal placed into an unquoted heredoc is read once for each `$`, backquote and backslash, or the stub is
generated with a quoted heredoc and the run-time values are passed another way.

### 2026-12-23: Section 9 claim used a per-issue name, typecheck without built packages, R3 failing at the wrong line (#673, judge_design round 1, operations)
T0 claims `stack-claim-673-t31`, but every other session locks the slot with `stack-claim-<run>` (649-notes,
608-notes, stack-collision-2026-12-23.md), so the mkdir always succeeds and excludes nobody; it also runs the mkdir
in the same block as the busy checks. T1 runs `pnpm --filter @academy/web typecheck`, which bypasses turbo's
`^build`, in a worktree where packages/db and packages/lesson-schema have no dist/, so tsc cannot resolve
`@academy/db` types. R3 removes `arm()` but keeps `expect.poll(handled).toBe(1)` ahead of the status-line assertion,
so it fails on the handled poll, while T3 tells the tester to confirm a status-line failure.
Rule: A tester procedure uses the shared slot-claim name, builds what `pnpm --filter` skips, and states each red
proof's failing assertion by walking the instrumented body's assertions in order.

### 2026-12-23: Red proofs read from output Playwright never writes, and a pkill that kills the run's own wrapper (#673)
Rev 2 of plans/673-design.md section 9 runs R3 and R1 as `test.fail()` copies and tells the tester to confirm the
failing assertion "in the log or in apps/web/test-results/". Playwright 1.64.1 prints errors only for unexpected
outcomes (runner/index.js:1258, 1320) and keeps traces and failure screenshots only when status differs from
expectedStatus (index.js:500, 578; workerProcessEntry.js:1152), so an expected failure leaves no message anywhere and
R3/R1 pass on any failure. The collision line `pkill -TERM -f 'isolated-stack.sh t31 --e2e'` also matches the Bash
tool's background wrapper (`zsh -c ... eval 'cd ... && bash .../isolated-stack.sh t31 --e2e > log ...'`); a scratch
simulation showed the wrapper dies and `stack-exit=` is never written, so "wait for stack-exit=" never ends.
Rule: A red proof asserts its own failure site inside a passing test (catch the expected error and match its
message), and a stop command targets a recorded PID, never a pattern that also appears in a wrapper's argv.

### 2026-12-23: Red-proof copies defined as "the body minus X", keeping asserts that cannot hold there (#673, judge_design round 3, architecture)
Rev 3 section 9 defines R3 as "the body with three things removed" and R1 as "the full body" with only the status-line
assert replaced by a catch. Section 1's body continues after that assert with `shownTextValues` equal to
`[checkMaintenanceStatus]`, the run button not aria-disabled and a size sweep labelled summary 8. In R1 the recorder
holds `[checkRunnerErrorStatus]`; in R3 it holds the running text and the button is disabled while the granted run
goes. Read literally, both copies go red on a correct product, so the tally and the C2 run are red for no product
reason.
Rule: When a proof copy is derived from a test body, list what is kept as well as what is removed, and walk every
kept assert against the state the copy produces.

### 2026-12-23: Proof readout expected one log line to carry a multi-line Playwright message (#673)
Rev 3 section 9 logs `"673-PROOF R3 " + message` and reads it with a plain `grep -E '673-PROOF (R1|R3|tally)'`,
expecting that line to name the received text. A toHaveText message is multi-line: "expect(locator).toHaveText(expected)
failed" first, Expected/Received three and four lines down (run 51283491785, e2e job log lines 2047-2051). The grep
prints only the first line, so a correct run cannot meet the written expectation.
Rule: A log marker meant to be grepped is a single line (JSON.stringify the message); check the readout against a real
log of the same reporter before writing the expectation.

### 2026-12-23: The named stub errors are never printed, because the handled poll fails first (#673, judge_code round 1, architecture)
Design sections 1 and 9 order the asserts as `expect.poll(handled).toBe(1)`, then `errors` equal to `[]`, "each with its
own message", and section 6 rows 2-4 give "StartStubError names the body" as the mitigation. On every failure path the
stub records a StartStubError and aborts, so `handled` stays 0. The poll then times out after ACTION_TIMEOUT_MS with
"Expected: 1, Received: 0", and the `errors` assert on the next line never runs. A fetch timeout has the same 15 s
budget as the poll, and the poll started first, so that case is masked too. No failure output ever carries a
StartStubError text, and the class, its three messages and the cause wrap only matter if one is printed.
Rule: When a design gives a named error as a failure's mitigation, walk each failure path to the first assert that
goes red and check that this assert's output carries the error. A wait for the success counter comes after the error
check, or waits on success or error, with a timeout longer than every budget it can wait behind.

### 2026-12-23: Stack-run pass criteria and guards not read against the script's real log and every stop path (#640, judge_design round 1, operations)
Rev 1's R1 pass says "no `FAIL` line" and "no `failed`", but isolated-stack.sh always prints the red runs' probe
lines (`NP S1 FAIL ... REACHABLE`) and `<PREFIX> OK red <name>: failed as expected`, so the criterion cannot hold
on a correct run. B6 guards that the fix is in the tree, but B5 has no guard that the base is, so the red proof
depends on the tester's ordering. C9 releases the shared claim only after R1, so every stop after a clean R0 leaves
t31 claimed for other sessions, and C9 checks for leftover containers after the release instead of before it. The
5 GiB disk floor is checked once in C0, not before R1. B1's language check runs `git diff`, which skips the new
untracked spec.
Rule: Read every pass criterion against a real log of the named script, give each launch block a guard for the tree
it needs, release the claim after the last clean teardown on every stop path, and recheck the disk before each launch.

### 2026-12-23: CI red-proof and temporary-shot steps not read against the workflow's step conditions and env readers (#713, judge_design round 1, operations)
Rev 3 says C1's run shows the "must have passed" guard step red, but that step (ci.yml:426) has no `if:`, so it is
skipped once `pnpm test:e2e` fails; the tester could never record it. T1 sets E2E_DESIGN_SHOTS_DIR on the main e2e
step to write the history shots, but frame-shots.spec.ts:41, step-shots.spec.ts:74 and quiz-open-reason.spec.ts:190
un-skip on the same variable, so T1's run would add three unplanned shot specs (workspace starts, quiz passes, the
seeded learner) to the suite; the cited #662 precedent uploaded from the test output dir and set no variable. 7.7
also runs `turbo run typecheck --filter=@academy/web`, which builds web (turbo.json `@academy/web#typecheck`), with no
`.next` cleanup, and sends mutants to a scratch `git worktree add` without its ref, install, build or teardown.
Rule: For each CI step a proof names, read its `if:` against the outcome of the steps before it; for each env var a
temporary commit sets, grep every spec that reads it; for each tester command, list what it writes and how it is removed.

### 2026-12-23: A focus-guard test parks focus on a tab trigger that Radix activates on focus (#713, judge_design round 1, architecture)
AH-E4 starts the pointer-press row with focus on the Задание trigger and moves focus there in the moved-away row. LessonTabs
uses `activationMode="automatic"` (lesson-tabs.tsx:99) and Radix TabsTrigger calls `onValueChange` from `onFocus`
(react-tabs 1.2.1 index.mjs:143-147), so the focus selects Задание and Presence unmounts the Проверки panel. The pointer
row then clicks a detached "Повторить" (red on correct code), and in the moved-away row `#history-heading` is gone, so M27
(drop the guard) stays green: the row cannot fail on the mutant it names.
Rule: An "away" element in a focus test is one whose focus changes nothing else (the run button, the panel h2); read the
focus handlers of the element (roving tabs, automatic activation) before naming it, and walk the named mutant through the row.

### 2026-12-23: Deep link applied without the tab=checks condition; interface consumers and module mocks not listed (#713, judge_design round 1, architecture)
2.2.7 computes the deep link target and row 1's initial open id from `attempt` alone, so `?tab=task&attempt=<id>` expands
that attempt for a later selection of Проверки, against ia.md:1394 and AN:30-31 ("read only with tab=checks ... otherwise
ignored"); the existing row 6 got away with it only because its h3 is absent. 2.1.3 adds a required `readHistory` to
CheckReadDeps but lists one constructor (actions.ts) of five (reads.test.ts:29,85, check-reads.int.test.ts:49,
check-stream.int.test.ts:288, course-pages.test.tsx:87), and course-pages.test.tsx:83-98 mocks the actions module without
the new export, so PG2/PG4 (which render PracticePage with a readable state) throw on the page's history call.
Rule: For a URL parameter, copy every condition of the notes' read rule into the decision, not only the value test; for a
widened interface or a new export of a mocked module, grep every constructor and every `vi.mock` of that module and list them.

### 2026-12-23: Dictated PR deviation text has no "Design deviations" section and no DESIGN follow-up (#713, judge_design round 1, architecture)
Section 5 dictates "Deviations from design/pages/lesson (declared, follow-up #<new>)" with one feat(web) issue, and 8.5
says no DESIGN follow-up is needed. ADR-0006 item 5 (docs/adr/0006:57-58) allows a deviation only under "Design
deviations" in the PR body with a follow-up DESIGN issue; the #409 entry above already says a dev issue does not meet it.
The text also omits a deviation the slice causes: a quiz record id is row 1 in ia.md:1427-1430 and falls to row 5 here.
Rule: Dictate the PR section under its ADR title, one line per AC (or deep link row) not met, each with the DESIGN issue
the ADR asks for (a dev issue may sit beside it), and derive the list from every notes rule the cut scope touches.

### 2026-12-23: Mutant scratch as a registered git worktree, removal judged allowed by narrowing CLAUDE.md (#713, judge_design round 2, operations)
Rev 4 7.7 step 2 runs mutants in `git worktree add --detach <scratchpad>/713-mutants` and tears it down with
`git worktree remove --force`, reading CLAUDE.md section 7 ("worktree remove and prune are Stepan's") as process-repo only,
with "stop if a hook refuses" as the fallback. No hook gates `git worktree` at all, so the fallback never fires and the
tester runs a verb orchestrator_mistakes 2026-11-16 (#148) already named as Stepan's for exactly this scratch case. Worse,
a registered worktree outside main is an accepted checkout (checkout.py:126-157) with no state, so the write gate blocks
every Edit/Write of a mutant there ("no-pipeline", pl_write_gate.py:82-103): the procedure stops at its first mutant.
Rule: A scratch tree for mutants is a `git clone --local` under the scratchpad (not registered, so the tester's own
state applies) torn down by a path-checked `rm -rf "${M:?}"`, never `git worktree add`/`remove`; check a procedure's
file edits against the write gate's owner rule before dictating where they happen.

### 2026-12-23: Cleanup table listed one output of a build that writes four (#713, judge_design round 2, operations)
Rev 4's O3 table says `turbo run typecheck` writes `apps/web/.next` and removes it, but `@academy/web#build` is
`next build && tsc -p tsconfig.server.json` (package.json:7) and also writes apps/web/dist/server, next-env.d.ts and
tsconfig.tsbuildinfo (tsconfig.json:12 incremental). The closing check is `git status --porcelain`, which shows no
ignored file, so it cannot see any of them, `.next` included.
Rule: Derive a cleanup list by running the command's script chain to the leaf (package.json scripts, tsconfig outDir,
incremental), and verify cleanup with a before/after `git status --porcelain --ignored` diff, not plain porcelain.

### 2026-12-23: Consumer sweep listed the files to edit, not the existing assertions the dictated fakes break (#713, judge_design round 2, architecture)
Rev 4's 2.1.6 found every constructor and mock, but its dictated fakes turn two existing tests red. course-pages.test.tsx's
mock gets `readHistory: failingQuery`, the same file-level `vi.fn` PG5 counts (`toHaveBeenCalledTimes(1)`, :466); PG2 and
PG4 run first, read the history (readFirstCheckState is mocked to `state`, getSession to SESSION) and add two calls, and
neither the config nor the file clears mocks. The checks-tab harness default `initialHistory` is an empty loaded history
whatever the check state, a pair page.tsx never produces; CE-4a starts unreadable, its retry loads a state, the section
renders its h3 and `queryByRole("heading", { level: 3 })` (:1250) is no longer null.
Rule: For each fake or default a design dictates, grep the same file for call-count, `getByRole`/`queryByRole` and
`toBeNull` assertions over what the fake now adds, and make a harness default mirror the production pairing of its inputs.

### 2026-12-23: A "mount-only" focus test whose only view change happens while focus already sits on the target (#713, judge_design round 3, architecture)
Rev 5 names AH-AD6 as the red test for M21 ("put `checkView` in the effect deps"). Its sequence is load (focus moves to
the row 1 button), a run's end (the only `checkView` changes), then the tab switch and `page.rerender(true)`. Under M21
the effect re-runs at the run's end and focuses the button that already has focus, and nothing changes `checkView`
after the trigger takes focus, so the test passes on the mutant. The #662 precedent it cites, AD-4, moves focus to the
run button before the view change; AH-AD6 dropped that step.
Rule: For a "never re-applied" focus guard, the test moves focus off the target and then causes the change the mutant
keys on, while the target is in the DOM; walk the mutant through the dictated sequence step by step before naming it.
### 2026-12-23: The FU30 measurement dropped the research's "avoid other stacks running" (#646, judge_design round 1, operations)
Research :238-239 recorded that #449 run 1 at load 17-105 gave a 1008 ms LD3a miss while runs at load 2-16 were
clean, and said to avoid other stacks running. Design 3 and 5.3 keep only a per-build count rule (more than 20 of 200
runs above 16 triggers one rerun, and the rerun decides whatever its load), while STOP-2 and STOP-3 fire on any single
run with "no rerun to pass". Nothing makes an M run wait for the other isolated slot to be empty or for the host to
be quiet. During the review t31 was held by another session and the 10-core host sat at load 28-44, so a load spike
on one run could send the design back, or a loaded main could hide a fix regression behind STOP-1's "main under 100".
Rule: A measurement whose stop rules fire on one run states the host condition a valid run needs (other stacks down,
load inside the clean band at start and end), makes the runner check it before starting, and says what a stop hit on
a run outside that condition becomes (reported to Stepan, not a verdict).

### 2026-12-23: Tester steps need C1 and C2 as commits, but no step says who makes them before the tester (#646, judge_design round 1, architecture)
Design 5.4's clone prep takes `FIX=$(git -C "$WT" rev-parse HEAD)` "(must be C2)" and 5.2 pushes C1 with the file-level
`test.fail` lines that the C2 tree no longer holds, while section 6 only says the orchestrator drafts the commit texts.
In the pipeline the commit phase comes after tester and judge_code, so at M-fix time HEAD is still the base 72be80d,
the C1 content exists nowhere, and the orchestrator may not write it. T6's `git diff --merge-base origin/main` also
never sees the two new untracked files (request-watch.ts, home-links-prefetch.spec.ts).
Rule: A design whose tester steps read commits says who makes each commit and in which phase (here the coder: C1, then
C2), and every diff-based check names how it covers files that are new in that phase.

### 2026-12-23: T5's "only these lines" grep ignores the design's own dictated comments, and 1.1f's sums leave out the idle it names (#646, judge_design round 1, architecture)
T5 expects `rg -n 'prefetch' apps/web/components` to print the two call sites, the NavLink prop and its pass-through
"only". Comments 1.1a-c, dictated in the same design, contain "prefetch" on about five more lines, so a correct C2 fails
T5 as written. Comment 1.1f says the waits sum to 36 s / at most 45 s / 20-30 s "each hydration wait plus up to 1 s of
idle", but the derivation counts each hydration wait as 5 s; with the idle the figures are 37, 48 and 21-32 (2.1 counts
hydration as 6 for the same reason).
Rule: Run every expected-output check against the design's own dictated text, and add up every sum a dictated comment
gives with exactly the terms the comment names.

### 2026-12-23: Rev 2 reruns a build for an OUT-OF-BAND hit that its own summary rule keeps forever (#646, judge_design round 2, operations)
3.2 reruns every build with "a SHORT case or an OUT-OF-BAND hit" and then reads both files, but STOP-2 (and STOP-3 "on
the same conditions") is `not-measured` whenever "an OUT-OF-BAND line hit STOP-2", and OUT-OF-BAND lines are printed for
every such line in either file. A run-1 out-of-band hit is still there after the rerun, so a rerun triggered by it alone
cannot change the verdict: up to an hour of quiet wait, an image build and 200 throttled tests for nothing. The hand-made
JSONL sets do not include "out-of-band hit in run 1, clean rerun", so sum646.py's behaviour there is undefined.
Rule: For every retry or rerun a design adds, walk the verdict rules over "run 1 had the trigger, the retry is clean" and
check the verdict can change; add that case to the hand-made test set.

### 2026-12-23: Dictated timeout comments list goto and waitForURL as the only unbounded waits; every action is one too (#646, judge_design round 2, architecture)
Rev 2's 1.1f ends "On top come the waits with no timeout of their own (the config sets no navigation timeout): goto in
both, waitForURL in a client arrival", and 2.1's PREFETCH_CHECK_TIMEOUT_MS sum ends "plus goto". playwright.config.ts
sets no actionTimeout, and Playwright 1.64.1's default is "0 (no limit)" (types/test.d.ts:7942), so every click, focus,
hover and key press in these tests waits without a bound as well (#309: the sidebar link's click, focus and F6; handover:
the menu button's click, the link's click or focus and Enter; PF: hover and the Sheet's menu click). 2.1's terms also
add up to 33 s, not 36: the control link's action in step 6 is missing from the list. K7's new sentence "the same holds in
isolated-stack, where a failed e2e suite also skips the later stages" is false: run_e2e_stages sets status=1 and goes on
(isolated-stack.sh:429-431, :440).
Rule: A dictated comment that lists "the waits with no timeout" names every call with no timeout of its own, checked
against the config and the runner's defaults; every sum is recomputed from exactly the terms it lists.

### 2026-12-23: The places table of a new quiz state skipped the #517 view list (#698, judge_design round 2, consistency)
`plans/698-design.md` 2b gives `quiz-open-finished` the Квиз panel of `#state-quiz-row` (`QUIZ_STATES` question 1)
and lists the acceptance places that enumerate quiz states, but not `acceptance.md`:687-693, "each state shows one
view", which names every quiz state with a visible view ("question 1 in `#state-quiz`, `-row`"). The new state
would be the only quiz state with a view that the list does not name.
Rule: When a design adds a state, grep every list that names its model state (here `-row`) and decide each hit.

### 2026-12-23: Pass pattern for a test inside a describe omitted the describe title (#674, judge_design round 1, operations)
Section 7 steps 4 and 5 count `E-revoked-restart: ` with `\.spec\.ts:[0-9]+:[0-9]+ › E-revoked-restart: `. That test sits in
`test.describe("a session revoked elsewhere")`, and Playwright 1.64.1's list reporter joins every title of the path
(`formatTestTitle`, lib/runner/index.js:1458-1463), so its line reads `...:L:C › a session revoked elsewhere ›
E-revoked-restart: ...` and the count is 0 on a green run: G1 and R1 could never pass as written.
Rule: Before writing a list-reporter pattern for a test, check whether it sits in a describe and put every describe
title of its path between the location and the test title.

### 2026-12-23: Install guard checked the root node_modules only (#674, judge_design round 1, operations)
Step 1 ran `pnpm install` only when `node_modules` is missing. The #674 worktree has a partial root node_modules
(832 MB, no apps/web/node_modules), so the guard skips the install and typecheck and the stack's host-side
`pnpm seed` / `pnpm test:e2e` fail for a reason unrelated to the change.
Rule: A procedure runs `pnpm install --frozen-lockfile` unconditionally (it is a no-op when up to date), or guards on
a file of the package it needs (apps/web/node_modules/.bin/playwright), never on the root directory alone.

### 2026-12-23: Step 16's re-read justified by a late new socket that the test's own arrange makes impossible (#674, judge_design round 2, architecture)
Rev 2 added the step 16 re-read of the socket and attach "because a late reconnect (an `#openTerminal` scheduled after
the 401)" would show only after the gap, and its red-build row says "a new socket, a second attach". The test clears the
cookies, so a late `#openTerminal` gets `unauthenticated` from its ticket call (machine.ts:917) and enters SE, whose G5
drops `#current` (machine.ts:505-508): no new socket and no attach can appear, only a late close of the kept socket.
The one message dictated for all four reads ("a terminal socket opened or attached late") then names the wrong event for
the only failure the re-read can actually catch (`readyState` not OPEN).
Rule: For every red build a design names, trace it through the test's own arrange (cookies, held routes) to the first
observable it changes, and give each read a message that names the event that read detects.

### 2026-12-23: Stacked PR designed without its merge procedure (#718, judge_design, operations)
The #718 design stacks the PR on #725's branch but never says how it reaches main. The repo has
delete_branch_on_merge false, so after #725 squash-merges GitHub does not retarget the #718 PR: merged as is, the fix
lands on the dead fix/569-press-expiry-report branch and "Closes #718" does nothing (keywords act on the default branch
only). Merging origin/main into the branch after the squash conflicts in environment-panel.tsx and
press-expiry-report.test.tsx (checked in a scratch clone); rebase --onto origin/main with the old #725 head is clean.
Rule: A design that stacks a PR states the merge order, the retarget to main, the exact update command after the base
squash-merges, and that the stacked PR is never merged while its base is not main.

### 2026-12-23: Merge path written for an open base that had already merged (#718, judge_design round 2, operations)
Round 2 of the #718 design (written 15:18 UTC) keeps the PR stacked on #725 and opens it with base
fix/569-press-expiry-report, but #725 squash-merged at 15:16 UTC (49ea063 on main). Step 1 then opens a PR on a dead
branch with a "do not merge until #725 is merged" line that is already false, and defers to Stepan a retarget and
rebase that this session can do before the first push (none of the five touched files differ between 3389ddb and
origin/main, so `git rebase --onto origin/main 3389ddb` is clean).
Rule: Before writing or revising a merge path, read the base PR's live state (`gh pr view <n> --json state,mergeCommit`)
and design for the state found, not the one the brief describes.

### 2026-12-23: #718 merge path written for a base PR that had already merged
Round 2 of #718 added a merge path (open the PR on fix/569-press-expiry-report, retarget after #725 merges), but
#725 squash-merged at 15:16Z, two minutes before the design was saved (49ea063 on main). The header ("stacked on
#725"), section 9 step 1 and the section 5 row "the coder commits on top of 3389ddb and does not rebase" then
describe a state that no longer exists and would send the PR to a dead base.
Rule: Right before finalizing a design for a stacked branch, run `gh pr view <base PR> --json state` and write the
merge path for the state it prints; if the base already merged, move the branch onto origin/main before any commit.

### 2026-12-23: Tester plan built web in the shared worktree, had no source for the PID it stops, and cleaned up only on a full run (#714, judge_design round 1, operations)
Design 5.1 runs `pnpm turbo run typecheck --filter=@academy/web` in WT. `@academy/web#typecheck` depends on web's own
`build` (turbo.json), so it runs `next build` and leaves apps/web/.next, next-env.d.ts and a .turbo cache in the shared
worktree, which also has no apps/web/node_modules or packages/*/dist to run it with, and nothing removes them. C3 says to
record "the PID it prints", but the Bash tool's background mode prints a task id, not the script's pid, so the only
stop at hand is killing the task, which can take the script down with no teardown and leave t31/t32 objects that make
every later run's preflight STOP. The 15 GiB disk check comes after the clone, the install and a `next build`, and is
never repeated during an hour-long run beside another session's stack. The clone is removed only after `stack-exit=`,
so every STOP path leaves it with node_modules and .next.
Rule: A tester plan builds and typechecks only in its scratch clone, names where the stack script's pid comes from (the
claim link's `pid=` with its `worktree=` checked) and stops with `kill -TERM` on that pid only, checks disk before the
first build and again during the wait with a stated action, and removes the clone on every outcome once no run uses it.

### 2026-12-23: The TERM stop can fire while the teardown already runs, and the outcome table has no row for a run that ended without RESULT (#714, judge_design round 2, operations)
Rev 2's C3 sends `kill -TERM <claim pid>` when the disk falls below the floor or L is silent for 30 minutes, with no
check that the script is still in its main body. Measured on /bin/bash 3.2.57: a TERM while the script waits on a child
runs the EXIT trap at once (teardown sees rc=0 and can print RESULT OK, the exit is 143), but a TERM while the EXIT trap
is already running kills bash at once: no RESULT, `stack_release` never runs, the rest of the teardown (compose down,
image rm) is skipped and its current child is orphaned. The teardown frees disk, so the disk trigger is likeliest exactly
then. C5's table then has no row for "stack-exit= present, no `P RESULT`, no STOP line", and the nearest rows remove C
while containers that bind-mount it may still exist.
Rule: A plan that stops a script by signal checks that the script is not already in its exit trap (a teardown line in
the log) before sending it, and its cleanup table keys removal on the script's own completion line, with a row for an
exit code that arrived without it.

### 2026-12-23: Mutant M6's red list leaves out MM-R3, whose first event is a non-press 401 (#569, judge_design round 1, architecture)
Section 7.6 says M6 (`isMaintenanceCall || this.#pressRequestStates !== null` -> `true`) turns red exactly MR-4 (7),
MR-7, MM-R5, MM-R6 (2), MM-R7. MM-R3 runs in the same file (machine-maintenance.test.ts) and asserts `[[false], [true]]`
on the MK-19 setup, whose first event is the renewal ticket's 401 through `#enterSessionExpired()`. Under M6 that call
reports true, so MM-R3 reads `[[true], [true]]` and goes red too; by the design's own outcome rule ("an extra assertion
failure: stop, design finding") the tester stops at M6. The mutant rows were derived from "which tests assert false",
not by walking every new test's first and last assertion under each mutant.
Rule: For each mutant, walk every test in the files it runs and every element of each asserted call list (not only the
one the test is named for), and list every row that changes.

### 2026-12-23: The tester procedure cleans `apps/web/.next` only after the stack, but its typecheck step creates it (#569, judge_design round 1, operations)
Section 10 step 4 runs `turbo run typecheck --filter=@academy/web`, whose `next typegen` writes `apps/web/.next`
(BUILD_ID, manifests; seen in a dry run). The only removals are 10f, reached only when the stack runs, and step 12
"if a build ran". On the disk-floor and double-STOP paths, which go straight to step 11, the tree keeps `.next`,
against the host rule that it is deleted after every local run.
Rule: For every step of a tester procedure, list what it writes into the worktree (run it once and `ls`), and put the
cleanup right after the step that creates it, unconditionally, not in a later step a skip path can bypass.

### 2026-12-23: The diff-based gates of the tester procedure cannot see the new, untracked test file (#569, judge_design round 2, operations)
Section 10 steps 8 (Cyrillic), 9a (raw colour) and 9b (`--name-status`, expected `A` for
`components/environment/press-expiry-report.test.tsx`) all read `git diff <BASE> -- apps/web`. The tester runs before
the commit (step 0 expects the fix files "uncommitted", step 12 says "after the commit"), and `git diff <commit>` lists
no untracked file: in a scratch repo an untracked `new.test.tsx` holding Cyrillic and `#fff` gave `cyrillic-rg-exit=1`
and no `A` line, and both showed only after `git add -N`. So 8 and 9a pass on the largest new file whatever it holds,
and 9b's expected `A` never prints. Present since rev 1.
Rule: For every `git diff`-based gate, name the state of each file it must see at the step's time (committed, staged,
untracked), and either make new files visible (`git add -N <path>`) or scan them by path.

### 2026-12-23: Step 10b watches the 90-minute limit with the Monitor tool, which the tester role does not have (#569, judge_design round 3, operations)
Rev 3 moved the stack's 90-minute check into "the Monitor tool (`timeout_ms: 1800000` ...)", re-armed every 30
minutes. `.claude/agents/dev/tester.md` lists Read, Write, Edit, Glob, Grep and Bash only, so the step cannot be run
as written; the same class was raised for #309 on 2026-12-04. The 7.8 mutant runner also has no SIGKILL row, although
rev 3 gave 7.7 one for the same 600000 ms timeout: a killed mutant run leaves the mutant in the source, and the next
mutant's save then takes the mutated file as its restore point.
Rule: Before naming a tool in a tester step, read the `tools:` list of `.claude/agents/dev/tester.md`; a wait is a
bounded `run_in_background` Bash loop, and every swap script under a tool timeout gets the same kill-recovery row.

### 2026-12-23: The kill rows of 7.7/7.8 assume the Bash tool timeout kills the script; it backgrounds it (#569, judge_design round 4, operations)
Rev 4 step 7 says "a call ended by the tool timeout is its kill row", and the 7.7/7.8 rows send the tester to the
restore block and a rerun when `attempt.log` has MUTATED (or SAVED-OK) and no RESTORED-OK. A Bash call over its
timeout is not killed: it is "moved to the background", keeps running, runs its own restore and EXIT trap, and
notifies on exit. Run in a scratch repo: M1 under a 3 s timeout was backgrounded right after MUTATED; the restore
block printed `not-mutated`, `RESTORED-OK by hand`; the rerun (attempt 2) started; 20 s later, still inside attempt 2's
mutant run, attempt 1's own restore() copied the fix back over attempt 2's mutant. With real vitest that gives a
"listed row missing" design finding that is false, and the same race hits the red proof's four files.
Rule: Before a procedure names what a tool does at its timeout, run one call past the timeout and read what the tool
reports; a long script runs with `run_in_background` and its exit notification, and a restore block runs only when
no process of that script is alive (`pgrep -f`).

### 2026-12-23: Product mutants sent to CI with no binding run procedure on an unprotected main (#657, judge_design round 1, security)
Rev 1 of the #657/#658 design put four product mutants (guard removed, guard on location, no loading state, and M3, a
client component that shows the loading state after the content whenever `document.cookie` holds the read-hold
cookie) into "three CI runs on draft PRs", one line in section 0, and said nothing more about those PRs. main of
valmlord/academy has no branch protection and no ruleset (checked: protection 404, rulesets []), and the orchestrator
merges with `gh pr merge`; the draft state is the only thing that refuses a merge. M3 also bypasses the server's env
gate (checkReadHoldEnv), so a merged M3 would let any visitor who sets that cookie flip production's dashboard.
Rule: A design that runs product mutants in CI states the run procedure as steps: `--draft`, a branch and title
marked not for merge, no closing keyword in the body, never marked ready, closed with its branch deleted once read and
before the task PR merges, and what checks that.

### 2026-12-23: Red-proof pass rule named no readout and the timing-sensitive tests no repeat run (#657, judge_design round 1, operations)
Rev 1 of the #657/#658 design judged each mutant run "from the Playwright result per test" without naming where that
result is read (the e2e job's JSON report, uploaded only on failure in the `e2e-report` artifact for 7 days; the
github reporter's annotations are capped per step), left "contains the id" open for cells that name two ids, gave
P2's step-5 expect no message to match, and did not say that the `checks` and AC68 jobs go red on a mutant branch
without gating e2e. It also took one R0 run as the only evidence that seven per-frame and held-request tests are
stable, while the AC68 job repeats the same kind of test 5-10 times per PR.
Rule: A red-proof design names the file and artifact each verdict is read from, an exact match rule per cell
(all listed ids), which other jobs' results are ignored, and a repeat run (`--repeat-each`) for every new
timing-sensitive test before the task PR merges.

### 2026-12-23: Red-proof cells pinned to one assertion where timing picks it, a mutant effect read off another state, a timeout sum miscounted (#657, judge_design round 1, architecture)
Rev 1 of the #657/#658 design required BA under MG and ML to fail at "tab URL", but whether the tab URL, history or
request assertion fails first depends on whether the unheld "/" commit lands inside the 1 s STAY_WINDOW_MS, and the
run rule then calls a correct test a design error. It took "MG on P2 sends a second request" from page-link.tsx's note
about a loaded "/" (not a press inside a pending handover stream) without marking it unmeasured or giving a failure
row. It counted P3's bounded waits as "two 5 s expects" in total when each of three rows has two (44 s, not 29 s,
against Playwright's 30 s default).
Rule: A red-proof cell names one assertion only when no timing can reorder the failures, otherwise the set; every
mutant effect read from a different state is marked unmeasured with a failure-mode row; timeout sums count per row.

### 2026-12-23: The revert check of local mutant runs cannot pass while the task's tests are uncommitted (#657, judge_design round 2, security)
Rev 2 of the #657/#658 design made the local red-proof runs safe by a revert step ending in "`git status --porcelain
-- apps/web` must print nothing before anything else happens". The runs are the tester's, and the tester phase comes
before commit, so the five new or changed e2e files are uncommitted then and that command always prints them. A check
that can never print nothing gets read loosely, and the guard against a mutant (M3 bypasses the read-hold env gate)
reaching a commit is gone. "R0 is the same command on the task branch head" has the same hidden assumption.
Rule: A cleanliness check after a mutant run is scoped to what the mutants may touch (product paths outside the task's
own changes, tracked and untracked) and is repeated as a precondition of the commit phase, not only after a run.

### 2026-12-23: A clause's red proof read off a test's mark when the test asserts other clauses too (#657, judge_design round 2, architecture)
Rev 2 of the #657/#658 design judges runs by per-test marks only and says P2's "no second request" clause rests on R1
(MG), with F8's first observable "P2 marked passed in R1". P2 also asserts history length and handoverViolations
(LD4h, LD5a) after the request count. If MG makes a second press restart the handover without a second request (new
fallback Skeletons, or focus moved), P2 is marked failed, R1 passes, and the clause the design calls proven was never
red. The NV8 tests do not have this gap: nv8Violations collects every id into one message.
Rule: When a run's verdict reads only marks, a clause counts as red-proven only if the design names where the
failing assertion is read (the failure text in the log) and the failure row covers "red at another assertion", not
only "passed".

### 2026-12-23: The local red-proof procedure required an empty `git status -- apps/web` while the tests under proof live there (#657, judge_design round 2, operations)
Rev 2 of the #657/#658 design reverts each mutant and then requires `git status --porcelain -- apps/web` to print
nothing, and runs R0 "on the task branch head". It never says the new e2e files are committed first. With them
uncommitted the check can never pass, and the obvious way to make it pass (a broad checkout of apps/web) throws the
tests away. The same section left out the teardown result (every mutant run exits 1 anyway) and the host's free disk,
though each run leaves about 1.1 GB of build cache behind.
Rule: A procedure that mutates a working tree states what must already be committed, scopes its clean check to the
paths it wrote, and reads the tool's own leftover verdict, not its exit code, when the expected exit is a failure.

### 2026-12-23: A widened failure-mode trigger kept a response that the run verdict rule contradicts (#657, judge_design round 3, architecture)
Rev 3 widened F8's trigger to "P2 marked failed in R1 at an assertion other than navigation requests for /" and kept
the response "R1 fails and goes back to the orchestrator". Section 3 still says a run passes on marks alone ("no
assertion message ... is part of the verdict") and the new coverage note repeats "the run verdict itself stays
marks-only". With P2 failed at, say, step 7, R1 passes by section 3 and fails by F8, so the tester can carry on to R2,
R3 and the commit with the no-request clause unproven, the exact gap the round-2 fix was meant to close.
Rule: When a trigger is widened, reread its response against every general rule it overrides (verdict, repeat, stop)
and either state the exception in that rule or change the response, so one outcome cannot be read two ways.

### 2026-12-23: A new stop gate named a requirement for R0 with no consequence for the case it creates (#657, judge_design round 3, operations)
Rev 3 added "requires `teardown failed=0` (for R0, `RESULT OK` ...)" and gave a consequence only for "any other
teardown count". `isolated-stack.sh:420-421` prints `RESULT FAIL (... check status=1, teardown failed=0)` whenever any
stage fails, including the post-e2e stages section 3 says "do not decide a run". An R0 whose e2e marks are all as
expected but whose fixture-root or service-down stage fails therefore misses the R0 requirement, triggers no stop
(the count is 0), matches no repeat case, and contradicts the "post-e2e stages do not decide" sentence.
Rule: Every requirement a gate adds names what happens when it is not met, and is checked against each line the
script can actually print for it (here: RESULT OK, RESULT FAIL with failed=0, failed>0, no RESULT line).

### 2026-12-23: Rev 4 fixed the RESULT FAIL case of the teardown gate and broke its RESULT OK case (#657, judge_design round 4, architecture)
To let an R0 with a failing post-e2e stage through, rev 4 of plans/657-design.md section 3 replaced "(for R0,
`RESULT OK`, which the script prints only with no teardown failure)" with "requires `teardown failed=0` in it for
every run, R0 included". `isolated-stack.sh:424` prints a bare `<PREFIX> RESULT OK` with no teardown count, so the
most likely R0 line no longer meets the requirement as written, and "any other teardown count stops" gives no rule
for a line with no count. The happy path of R0 is now undefined or a stop.
Rule: When a gate is reworded to admit one printed line, recheck every other line the script prints for it
(RESULT OK, RESULT FAIL failed=0, failed>0, no RESULT line) against the new words before handing the revision on.

### 2026-12-23: A reworded gate dropped the case its own expected outcome produces (#657, judge_design round 4, operations)
Rev 4 changed the teardown gate to "requires `teardown failed=0` in it for every run, R0 included" and deleted rev 3's
"for R0, `RESULT OK`, which the script prints only with no teardown failure". R0 is expected to end with
`isolated-stack.sh:424` `<PREFIX> RESULT OK`, a line that carries no teardown count. Read as written, the expected R0
misses the requirement, and "any other teardown count" gives no action because there is no count, so the happy path has
two readings (pass, or an unmet gate with no consequence).
Rule: When a gate is reworded, recheck it against every line the script prints for it, the expected success line
first, and keep any clause that mapped a line without the checked field onto the requirement.

### 2026-12-23: A prescribed code comment claimed coverage no test has, and rev 6 left it stale (#657, judge_code round 1, architecture)
Design 2.1 told the coder to extend the NV5 describe header with "the press rows also run on /courses, a catalog,
inside a held handover and during held Backs". No test runs the press rows (`PressRow` / `expectPressKeepsPage`) inside
a held handover to /: P2 presses the sidebar home link itself and checks the handover record, and T3's rows run during
a held navigation away from /. Rev 6 then dropped BB, leaving one held Back (BA), but did not touch 2.1, so "held
Backs" and the bare "#658" (case B now a follow-up) went into the code as written (dashboard.spec.ts:581-583).
Rule: When a design dictates a comment's wording, check each claim against the tests that will exist, and recheck
every dictated comment when a revision removes a test.

### 2026-12-23: Tester procedure reused another task's stack blocks "verbatim" with a wrong count and an AND slot check (#723, judge_design round 1, operations)
Design 9.5 ran 714's C0/C3/C4/C5 "verbatim" with deltas, but left 714-only lines that cannot hold for #723 (C4's
714-PROOF greps, C5's `shasum -c "$S/714-spec.sha256"` of a file never written, C5's unguarded `rm -rf "$C"`, and a
pre-teardown STOP that removes the clone, here M with its install and builds, before a retry on the other slot). Its
slot check took t31 unless "a live lock AND containers", although 27 worktrees run a pre-#704 script that takes no
lock, and the preflight STOPs on any leftover object. The sweep promised 24 shots and marker lines for 9 states at 3
widths (27). 10 also dropped 713's "the feature is pushed after C1's run concluded", which ci.yml's
`cancel-in-progress: true` makes load-bearing, and the copied language gate has a dead `^` alternative that passes
JSDoc lines.
Rule: When a procedure imports another design's blocks, list every line kept, changed or dropped, recount every
expected number from the design's own list, and treat any one busy signal (live lock, any listed object) as busy.

### 2026-12-23: Rev 2 mutant walk named a row the section's own absence masks, and kept a redundant cause guard (#723, judge_design round 2, architecture)
plans/723-design.md rev 2 maps M24 (announce on every failed background read) to SW-5, a recovery read that fails while
the history is `unread`. ChecksPanel renders AttemptHistory only for a status other than `unread`
(checks-panel.tsx:53), so the container is not mounted at that failure and G1 returns: SW-5 stays green under M24
although 8.0 says "none left". The same fact makes `cause === "record"` in the announce condition redundant: a recovery
read starts only from `unread` (use-attempt-history.ts:80-82) and the status stays `unread` until it answers, so the
held-status condition ("loaded, no attempts") already excludes it; deleting the cause check fails no row (M14 only
mutates the argument the dead check reads). This repeats the round-1 lesson one guard further down.
Rule: For every mutant row, write down which component renders the mutated path's target in the row's arrange state
(here: is the section mounted in `unread`?), and drop any condition the other conditions already imply.

### 2026-12-23: Rev 2 stack readout greps a marker that is a prefix of another, and the sweep inherits a 30 s test budget (#723, judge_design round 2, operations)
plans/723-design.md rev 2 E3 counts `grep -F "$P OK e2e"` as "1 line" and reads `$P FAIL e2e` as "the sweep failed",
but isolated-stack.sh:629/:631 also print `$P OK e2e-cleanup` / `$P FAIL e2e-cleanup`, so a clean run gives 2 lines and a
cleanup failure reads as a sweep failure. The sweep tests (3 practice page loads, sign-up, 66 key presses, 3 full-page
shots each) get no `test.setTimeout`, while the same design budgets about 22 s per load for AH-2 (110 s for five). The
9.5 commands also rely on R, M and S being set in each Bash call; an unset R silently runs the default slot t31 (:57).
Rule: Grep every marker a readout uses against the script for longer markers it prefixes, give each dictated e2e test a
timeout from the design's own per-load budget, and make every dictated Bash fragment fail on an unset name (`${R:?}`).

### 2026-12-23: Rev 3 shot evidence is a full-page shot of a page whose history scrolls inside a pane (#723, judge_design round 3, operations)
plans/723-design.md rev 3 9.7 takes the prototype shots with `playwright screenshot --full-page` and 9.5 E1 takes the
app shots with a full-page `page.screenshot`, then compares the two "for structure, order, words, icons and spacing"
of the history. Both pages keep the document at the viewport height and scroll the lesson pane inside it
(globals.css `.step-main > .lesson-layout` height calc(100vh - ...) with overflow hidden above 30rem; all sweep heights
are above it). Running the 9.7 loop as dictated gave 10 files, and at 375 and 1280 none shows the history: the shot
ends at the first check row, and `history-quiz` and `history-quiz-open` are the same picture. The counts (10, 27) pass
on shots that cannot show what they are counted for.
Rule: Before dictating a screenshot as evidence for an element, take one and check that the element is in it; on a page
with an inner scroll pane, scroll the element into view or shoot the element (`locator.screenshot()`), not the page.

### 2026-12-24: Rev 4 compares the LP frame against a shot scrolled past the frame's top (#723, judge_design round 4, operations)
plans/723-design.md rev 4 9.7 compares the LP prototype shots (h1, crumbs, tabs with Проверки selected, check rows,
check bar) with the 9.5 heading shot `ah-history-<w>.png` "for the frame only (panes, check bar, rail, Проверки
selected)", and the LP AC1 row calls it "a viewport shot of the whole frame (checkBarRatio >= 0.99)". The heading shot
is taken after `scrollIntoView({ block: "start" })` on the history heading, which scrolls the lesson pane's ScrollArea;
practice/page.tsx:112-125 puts the header and PracticeTabs inside that ScrollArea, so the h1 and the tabs are scrolled
out of the shot. Running the 9.7 script showed it on the prototype: lesson-history-quiz-1280.png has no h1, no tabs and
no top bar. `checkBarRatio` guards only the bottom of the frame, so it cannot make the shot "the whole frame".
Rule: A guard that makes a shot valid evidence must cover every part the comparison names; when a scroll brings one
element in, list what the same scroll takes out and take a separate unscrolled shot for those parts.
### 2026-12-23: Stack reruns overwrite the first run's log, and the E1 rerun re-applies mutants still applied (#650, judge_design round 1, operations)
Section 3.4 writes every stack run to `e1-<run>.log` / `e2-<run>.log` with `>`, so a rerun on the same slot destroys
the first run's evidence, while E2-3 asks the tester to report both runs' failure lists and E1-7 to report after a
second infra failure. E1-1 and E1-7 also keep the mutants applied and say "rerun E1", but T6 starts with the apply
block, whose helper stops on the existing `.bak` under `bash -eu`. T8 also promised practice-step shots in dark,
which `step-shots.spec.ts` never writes (practice is light only).
Rule: Give every rerun its own log name and say exactly which blocks a rerun repeats, and check that each evidence
file a report must list is really written by the named spec.

### 2026-12-23: The design dictated a link.js line as evidence without opening that line (#729, judge_design round 1, architecture)
plans/729-design.md section 3 tells the coder to back the helper comment "Next 16.4.5 leaves a modified click to the
browser before preventDefault" with `link.js:45-59`, `:67`, copied from the research. In the installed
`next/dist/client/app-dir/link.js` line 67 is the comment of the non-local-URL early return; the local
`e.preventDefault()` is line 70 and the onNavigate call lines 71-79. The claim is true, the evidence pointer is wrong,
and the coder's claim list would carry it into the code report or a comment.
Rule: Before a design dictates a file:line as evidence, open the installed file at that line (grep -n) and check that
the line is the statement the claim names, even when the research already cites it.

### 2026-12-23: The tester procedure's success lines did not match what its own steps produce (#729, judge_design round 1, operations)
plans/729-design.md 5 R1 step 2 says the mutant diff of page-link.tsx "shows only the onClick destructure, the two
handlers and the marker comment", while the same section drops the real file's 8-line comment block on purpose; a run
of steps 1-2 in a scratch clone shows those 8 removed lines, so a tester who moves on only on named success lines stops
there. Step 4 asks the tester to confirm that the "did not run" tests are the terminal projects', which the list
reporter only gives as a count, and the stack rules treat every `<PREFIX> STOP` as a claimed slot, though the script
also stops on leftovers, a failed preflight listing and an absent postgres image.
Rule: Run every verify step of a tester procedure once against its own inputs (dry run or a real captured log) and
check that each success line names exactly what the output shows and that each criterion is readable from the log.

### 2026-12-23: Startup wiring pulled server-only modules into a module an integration test imports; comments cite the ADR commit that comes last (#78, judge_design round 1, architecture)
Design 4.4 makes `lib/startup-node.ts` import `lib/account/app-files.ts` (which imports `workspace/client.ts`) and
read `CAPTURE_TIMEOUT_MS` / `ENSURE_TIMEOUT_MS` from `transcript-client.ts` / `client.ts`, all `import "server-only"`.
The design checked only Next's build (V-build), but `test/integration/startup.int.test.ts:3` imports
`runStartupAfterMigrate` from `@/lib/startup-node`; under vitest `server-only` resolves to `index.js`, which throws at
import, so C5 turns the `db` job red. The same design dictates comments in C2 (schema.ts), C3 (deletion.ts), C4
(transcript-capture.ts) and C5 (deletion-sweep.ts) that cite "ADR-0007 item 6 as amended by #78" and "ADR-0013
residual 7 as amended by #78", while the amendments land in C6: the #331 lesson again. Its ADR-0013 text also calls the
late capture "the gap that stays" and ADR-0008 says the record is removed "unless another deletion of the same user is
running", while F6 (a refusal's DELETE reordered after a sibling's record write) is a second gap the design names in
4.5 as "stated in the ADRs" but no dictated ADR line states.
Rule: Before adding an import to an existing module, list every importer of that module (tests included, `rg -l
'<module>'`) and check each still loads under its runner; keep server-only wiring in a module only Next loads. For
every commit, a comment that cites an ADR amendment lands in or after the commit that adds it. Every residual named in
the failure tables appears in the dictated ADR text, or the ADR text does not claim to list the gaps.

### 2026-12-23: The design added server-only imports to a module a test imports, and called a refused rollback harmless (#78, judge_design round 1, operations)
Design 4.4 makes `lib/startup-node.ts` import `lib/account/app-files.ts`, which pulls in `workspace/client.ts` and
`transcript-client.ts` (`import "server-only"`). `test/integration/startup.int.test.ts` imports `runStartupAfterMigrate`
from `@/lib/startup-node` with no `vi.mock("server-only")`; with the marker added the suite fails to load ("This module
cannot be imported from a Client Component module", measured), so C5 is not green and the file is not in the plan.
Section 2 also said an older image ignores the new table "harmlessly", while the VPS schema guard (ADR-0014 item 5,
`scripts/vps/academyvps/guard.py`) refuses any release that lacks a migration the database holds, and a full
`git revert` would delete 0005, which the append-only CI step refuses. Mutant M1b ("delete the CHECK line") leaves a
trailing comma in the generated CREATE TABLE, so it fails at migration, not at the named assertion.
Rule: Before adding an import to a module, grep every test that imports it and check what the new graph loads there;
state rollback against the project's own deploy tool and CI guards, not against the image alone; apply each SQL mutant
to the real generated file and read the result before naming where it goes red.

### 2026-12-23: The new startup step can be dropped with nothing going red, and a quiet start logs nothing (#78, judge_design round 2, operations)
Design 4.4 adds the account deletion sweep to `runStartup` behind a dynamic import and says its wiring is covered "by
V-build and every CI e2e job (a throw in `register()` stops web)". That catches a throw, not an omission: delete the
two lines from `runStartup` (or never arm the passes in `deletion-sweep-start.ts`) and every test and CI job stays
green, because I-st calls only `runStartupAfterMigrate`, the sweep tests call `deletion-sweep.ts` directly, and the
sweep logs nothing at a start or pass with nothing to do. The operator has the same blind spot: `docker compose logs
web` cannot tell "sweep running, idle" from "sweep never started". The repo already guards this class: the CI step
"web swept stale attempts before the outcome recompute" (#342, ci.yml) greps the startup log for each step's line.
Rule: For a step added to a startup or wiring path that no test calls, give it an unconditional log line and a guard
that goes red when the call is removed (a CI log check like #342's), and name that removal as a mutant; "a throw stops
web" covers only a throw.

### 2026-12-23: Traces turned off, but the HTML report's step titles still carry the seed password (#708, judge_design round 1, security)
The design rewrites ADR-0008's residual (which names the seed password in traces) to "CI records no traces" and lists
the evidence left in `e2e-report`, but never asked what else the uploaded `playwright-report` holds. Playwright 1.64.1
titles every `pw:api` step with `renderTitleForCall`, and `Frame.fill` is `Fill "{value}"` (coreBundle.js:4275,
playwright/lib/index.js:102); the HTML reporter serializes every step of every test, passed ones included
(runner/index.js:3924, 4041, 4061). So `sign-in.spec.ts` / `sign-out.spec.ts` filling `credentials().password` put
`Fill "<SEED_PASSWORD>"` into the report uploaded on any failure, with traces off. The channel is neither closed nor
listed, and the amended ADR would read as if it were gone.
Rule: When a design closes one artifact channel for a secret, enumerate every file each uploaded path holds (reports,
step titles, attachments, snapshots) and the reporter code that writes it, and close or list each one.

### 2026-12-23: Tester commands skipped the workspace-package build a fresh worktree needs (#708, judge_design round 1, operations)
Section 6 runs `pnpm --filter @academy/web exec vitest run ...` and `pnpm --filter @academy/web typecheck` right after
`pnpm install --frozen-lockfile`. Neither goes through turbo's `^build`, and a fresh worktree has no
packages/*/dist: importing e2e/check-run-page.ts fails with `Cannot find package '@academy/lesson-schema/schema'`
and typecheck fails with TS2307 on `@academy/db`. The coder's "check the import first" (F-g) would hit the same
error and could take the fallback for an environment cause. Typecheck's `next typegen` also creates apps/web/.next,
which the cleanup line tied to a build only.
Rule: Run the dictated command list in a fresh worktree before handing it over, and build the package's workspace
dependencies (`pnpm turbo run build --filter='<pkg>^...'`) before any filtered exec, typecheck or test.

### 2026-12-23: The security-relevant config switch shipped with no guard and no observed evidence (#708, judge_design round 1, operations)
The whole artifact fix rests on `trace: isCi ? "off" : "retain-on-failure"`, yet section 6 checks it "by the diff"
and defers evidence to some later failing CI run, and section 7 drops a config unit test without a reason. Reverting
the ternary passes every check and quietly puts the cookie back into a public artifact; lib/disposable-stack.test.ts
already imports playwright.config.ts under stubbed env, so a guard is ten lines.
Rule: When a design's protection is a single config value, give it a test that can go red (import the config under
the env it protects) or name the reason it cannot have one.

### 2026-12-23: The artifact inventory marked test errors password-free by the log mask, and missed a password derived from the email (#708, judge_design round 2, security)
Rev 2's section 4a says the test-error rows (e2e.json, html report errors, error-context.md error part, `::error`
annotation) carry no password "because SEED_PASSWORD is add-masked in the log". The mask covers the job log only, not
uploaded files, and the errors do carry passwords: `toHaveValue("")` on a password field prints the received value
(sign-in.spec.ts:184 after filling `${password}-wrong`, account.spec.ts:157-158 with the throwaway password). Also,
`newTestUser` builds the password as `e2e-password-<id>` from the same UUID as the email `e2e-<id>@example.com`
(fixtures.ts:73-74), and that email is printed in the public annotation by `sign-in status of ${user.email}`
(fixtures.ts:94, :111), where no mask applies. K6 item 3 then names only the Fill titles and the page snapshot.
Rule: For each secret, check every channel by what the code prints (assertion "Received" values, custom expect
messages, values derived from printed ones), and never mark a file clean because of a log mask that does not apply to it.

### 2026-12-23: An "unchanged acceptance" sentence claimed more than the ADR accepts (#708, judge_design round 3, operations)
Rev 3's K6 item 3, the text the coder writes into ADR-0008, says "the acceptance above of the per-job seed password and
the throwaway users' passwords in uploaded artifacts and logs is unchanged". ADR-0008 :160-170 accepts only that run's
seed password, and only in the uploaded trace artifacts (`e2e-report`, `e2e-handover-report`). It says nothing about
throwaway users' passwords (fixtures.ts:74 `e2e-password-<id>`), and it accepts nothing in logs (:103 the seed never
prints the password; CI add-masks it). Recording the sentence would put an acceptance Stepan never made into the ADR,
labelled as pre-existing.
Rule: A sentence that says an earlier decision is "unchanged" quotes that decision's own scope (which secret, which
channel, which line); anything wider is a new decision and is either stated as one or left out.

### 2026-12-23: Wrapped the test error, but the html report keeps the failed API call's own step error (#708, judge_design round 3, security)
Rev 3 section 4a checks the html report's pw:api step titles and the test errors, and says the four guarded sites
"print line 1". A failed Playwright API call is also a pw:api step of the running test, route-handler calls included:
`csiListener.onApiCallBegin` adds the step for `globals.currentTestInfo()` (playwright/lib/index.js:84-112), the
client stores the full error, call log and cookie included, as `apiZone.error` (coreBundle.js:58913, after :65449
appended the call log), `step.complete({ error })` keeps it (workerProcessEntry.js:1018-1025), and the html reporter
writes `error: step.error?.message` for every step of every test (runner/index.js:4077). So the uploaded
`playwright-report` holds the cookie for each failed `route.fetch` / `page.request.*` at the guarded sites too, even
when the wrapper caught it and the test passed. The design never asked what else the reporter serializes per step.
Rule: When a fix rewrites the error a caller sees, trace the original error through every recorder the tool keeps
beside the caller (steps, events, traces) to each reporter's serializer, and close or name each one.

### 2026-12-23: A call site dismissed because "set-cookie is not in the call log", which the call log does hold (#708, judge_design round 4, security)
Rev 4 section 7 and 4a name the unguarded request sites of #715 from research F2, which ruled out e2e/auth.setup.ts:9
(`request.post` sign-in of the seeded user) with "the response's set-cookie is not in the call log". playwright-core
1.64.1 logs every response header into the same call log as soon as the headers arrive, before the body is read
(coreBundle.js:27927-27929, `fetchLog` = `progress.log` at :27832-27835). A timeout or socket reset while the sign-in
body is read throws an error whose call log holds `set-cookie: better-auth.session_token=<value>`, the very cookie
STORAGE_STATE saves, into the github annotation, e2e.json and error-context.md. The site is neither guarded nor named,
4a's "only from the unguarded sites of #715" row is false, and ADR item 2's residual list would be incomplete.
Rule: Before excluding a call site from a leak inventory, read what the tool logs on both sides of the exchange
(request headers and response headers, each redirect hop) in the installed source, not only what the request sends.

### 2026-12-23: Tester check prescribed an isolated stack that cannot be configured that way, and no disk cleanup (#574, judge_design round 1, operations)
Design 4.5 T4 asks for "an isolated stack started without --e2e and with ACADEMY_PUBLIC_ORIGIN in compose's
environment" and curl against it. isolated-stack.sh builds every compose environment with `env -i` from a fixed list
(:170-174) that has no origin and no option to add one, and its EXIT trap tears the stack down once its own checks end
(:636), so there is no stack to curl. Doing it by hand means a compose run on a t31/t32 slot outside the script, which
the script exists to forbid. T1, T2 and T4 also build apps/web/.next and T4 builds images, with no free-space check and
no step deleting .next afterwards (tester_mistakes 2026-11-04).
Rule: Every tester check that starts a stack or process names the exact existing command (or a proven new flag) that
can run it, says how it is stopped, and ends with the disk cleanup (.next, images) the tester rules require.

### 2026-12-23: Sign-up "off on the VPS" ignored that a rollback or older-commit deploy runs a release without the switch (#574, judge_design round 1, security)
The design closes sign-up by code in the release, and its ADR texts say the VPS's one account is the operator's, with
residual 16 covering only accounts "created before a release with #574 was deployed". ADR-0014 items 4-5 keep the
previous release and make `rollback` (and recovery by "a deploy of a commit the operator chooses", `--restore-db`) a
normal operation. Right after the #574 deploy the previous release is pre-#574, so a rollback runs a web with sign-up
open, and accounts made then (or brought back by a dump restore) arrive after #574 and are listed by no runbook step.
Rule: When a security property lives in the release's code, walk every way the deploy tool can run another release
(rollback, deploy of an older commit, restore of an older dump) and state each window in the residuals and runbook.

### 2026-12-23: ADR "Why" claimed every stack without a public origin is loopback-only, but `pnpm dev` listens on all interfaces (#574, judge_design round 1, security)
The dictated ADR-0008 amendment says "a stack without it is published on loopback only, so its accounts are its
owner's", and design 1.1 lists `pnpm dev` in that row. `next dev` (apps/web/package.json:6) passes no hostname, and
Next's start-server.js:251/430 calls `server.listen(port, undefined)`, i.e. every interface. Better Auth's
`allowedHosts` checks the client-sent `Host` header, which a non-browser LAN client sets to `localhost:3000`, so
sign-up there is reachable from the LAN. That is a DNS-rebinding defence, not access control.
Rule: Before an ADR sentence says a stack is reachable only from loopback, read the listen address of every way it
runs (compose publish, next dev, next start, custom server), and never count a `Host` allowlist as a reachability bound.

### 2026-12-23: U-signup-page (d) said it pins "env read after connection()" but leaves the build-time path unguarded (#574, judge_design round 1, architecture)
Design 4.2 (d) makes `connection` reject and expects the page to reject, and claims this pins that the env is read after
`connection()`. It does not: reading the env before the call also passes. Worse, (d) does not say which origin it runs
with. With the origin set, the mutant `if (isSignUpClosed(o)) { await connection(); redirect(...) }` passes (a)-(d). At
`next build` the origin is unset, so that page is prerendered static and the VPS serves the baked form (F1). Only the
one-off T4 route-table check would see it, and CI never would.
Rule: A test that guards a build-time or prerender failure runs in the state the build has (here the origin unset), and
its stated purpose is checked against a mutant that moves the guarded call into another branch.

### 2026-12-23: The conformance raw-colour grep diffs tracked files only, so new files are never scanned (#574, judge_design round 1, architecture)
Design 4.4 gives `git diff dd129fb -- apps/web | rg ...` as the empty raw colour grep. The tester runs before the commit
phase, so the new sign-up-gate.ts and page.test.tsx are untracked and `git diff` never shows them, which makes the check
pass whatever they hold. The same block marks AC6 ("no horizontal scroll at 375, 768, 1280") as passing on shots at
375 and 1280 only. This is the same gap as the #38 language-check entry in judge_mistakes.
Rule: Every diff-based check in a tester procedure also covers `git ls-files -o --exclude-standard`, and every AC marked
pass names evidence for each width, state or case the AC itself lists.

### 2026-12-23: Tester steps dictated by description, not by a command that was run (#574, judge_design round 2, operations)
Rev 2 of the #574 design left T9 as "a scratch Playwright script in the scratchpad". Node resolves imports from the
script's own directory, so such a script fails with ERR_MODULE_NOT_FOUND for `@playwright/test` even when started from
apps/web; it needs `createRequire(<worktree>/apps/web/package.json)` after T1's install. The same revision gave the
optional AC6 red as `min-w-[800px]` with the expected failure "/sign-up at 768, light", but the sweep measures 320 first
(scroll-sweep.ts SWEEP_WIDTHS, light first), so the first and only failure names 320.
Rule: Every tester step is a command with its real paths, and every red procedure's expected failure text is derived
from the order the helper actually iterates, not from the row the mutant was meant to hit.

### 2026-12-23: The excerpt boundary decision had no test that can fail, and the mutant table claimed one (#741, judge_design round 1, architecture)
Design 4.3 settled the research's open question (a space at index 160 is not a cut point; a space at index 159 is)
and 8 step 5 listed M4 `lastIndexOf(" ", MAX)` -> E3 red. E3 (`"a".repeat(160) + " b"`) has no earlier space, so the
rule and the mutant both keep 160 `a` and add "...": identical output, M4 stays green (run in node). No example has a
space at index 159 either, so an off-by-one the other way (`MAX - 2`) also survives E4 and P-EX1. The one boundary
the issue and the research singled out was unguarded on both sides.
Rule: For a boundary decision, write the two examples whose outputs differ across it (an earlier space plus a space
exactly at the boundary, and exactly one past it), and run the claimed mutant against each before listing it as killed.

### 2026-12-23: Tester procedure restores mutants with `git checkout` on files the clone does not track, and the local stack stop has no observable teardown marker (#741, judge_design round 1, operations)
Rev 1 section 8 step 5 restores each mutant with `git -C "$M" checkout -- <file>`, but the new modules (remark-excerpt.ts,
mentor-remarks.ts) are copied into the clone untracked, so 7 of 9 mutants (M1-M5, M7, M8) cannot be restored
("pathspec did not match", measured) and the next mutant runs on top of the last one. Step 7 sends `kill -TERM` "only
while the log has no teardown line yet", but isolated-stack.sh prints no line when teardown() starts (the first
teardown-only lines come after compose down), re-reads the claim link only once at 2 minutes and not at kill time, and
gives no action for a `T32 STOP ...` line or for objects left under the academy-t32 label, while step 9 removes the
clone anyway. The orchestrator's #662 rule already asks for the CI route first when the slots are shared. Step 6's
language grep covers new non-test files only (#569).
Rule: Walk every restore and stop command against the clone's real git state and the script's real log lines; when
the isolated slots are shared, make the CI draft-PR route primary and give every script outcome line an action.

### 2026-12-23: The CI draft-PR route has no place for the origin/main merge, no ready step, and a rerun that skips its own push (#741, judge_design round 2, operations)
Rev 2 section 8 step 9 checks the T1 restore with `git diff "$F4" HEAD`, fixed to the fourth feature commit. The
branch must merge origin/main before the final PR (three commits already on main, #744 still editing
dashboard.spec.ts), and the design never says where: a merge or a judge_code fix between F4 and the revert makes the
check non-empty, a default merge message lacks `#741` so `pipeline-advance.sh pr` refuses (rule 6, last commit), and a
conflicting PR gets no `pull_request` run, which step 4 waits for with no action. The fix rerun "repeats 2, 4, 5, 6",
so T1 is never pushed (the push is in 3), `$F4` is stale and `mkdir "$S/741-shots"` fails on the existing directory.
The PR stays a draft, which GitHub refuses to merge, and no step runs `gh pr ready`. The green proof cites
"MR-E passed in its JSON", a file a green run never uploads, and says the upload runs after every test step while
service-down, several-courses and fixture-check run after it and are skipped when it fails.
Rule: For a CI route on a draft PR, walk it once through a main merge, a fix rerun and the final merge: base each
restore check on the commit right before the temporary one, give each run-less, draft and stale-base state an action,
and cite only evidence the run actually uploads or logs.

### 2026-12-23: Rev 3 CI route leaves the clone on a red sha and a fix rerun that cannot pass step 1 (#741, judge_design round 3, operations)
Section 8 step 9.3 typechecks each feature sha in the clone, "then step 8's cleanup", and a red sha means "stop";
step 8 is scoped to "every outcome of steps 2-7", so a red sha leaves `$M` with its node_modules, and the next round's
step 2 (`[ ! -e "$M" ]`) refuses. The judge_code rerun "commits the coder's fix, then repeats 4-8": it never says the
fix gets steps 1-8 and 9.3 first, and if the tester runs step 1 anyway, `[ -s 741-new.txt ]` (and step 6's
`${#files[@]} -gt 0`) is false for a fix that only edits existing files, the likeliest kind, with no action given.
Rule: Give every cleanup a scope that names each step that creates the resource, and walk the rerun path through
each guard of the first run with a fix that adds no new file.

### 2026-12-23: Rev 4 guards the clone's `rm -rf` against an empty `$M` but not its `cd` and `git -C` (#741, judge_design round 4, security)
Section 8 guards the cleanup (`[ -n "$S" ] && [ "$M" = "$S/741-clone" ]`), but steps 3, 4 and the per-sha calls of
9.3 run `cd "$M" && git -C "$M" checkout --detach "$sha" && pnpm install ...`. Shell variables do not survive between
Bash calls and 9.3 is now one call per sha, so an unset `$M` is likely; `cd ""` succeeds in zsh, bash and sh, and
`git -C ""` means the current directory, which for an agent is the shared worktree `$T`. The call then detaches the
task branch's HEAD in `$T` and installs and builds there (#714); the guard that exists only fires afterwards.
Rule: Every Bash call of a procedure assigns its own path variables and validates them before the first `cd`, `git -C`
or write (`cd "${M:?}"`, or the same check the cleanup uses), not only before `rm`.

### 2026-12-23: R0's stop rule calls a slow host a product bug (#744, judge_design round 1, architecture)
plans/744-design.md r0-read.sh checks `late["second-press"]` (STOP-PRODUCT late) before `late["control"]`
(STOP-ENVIRONMENT), and the section 6 table says the same ("control > 8 000 (and no second press over it)"). On a
loaded host, the very condition #744 is about, both kinds run slow: a hand-made log with 3 late controls, 2 late
second presses and cost -45 ms prints `VERDICT STOP-PRODUCT late`. The cost rule has the same gap: it compares two
medians with no check of the controls' own spread, so load noise alone can print STOP-PRODUCT cost. A STOP-PRODUCT
goes to Stepan as evidence of a product bug.
Rule: In a measurement's stop rule, every environment check (the control misbehaving, the control's spread) comes
before any verdict that blames the product, and each verdict is run once on a log where only the environment is bad.

### 2026-12-23: CI fallback verdict counted skipped tests as unexpected, and started from a clone the stack path had already edited or removed (#744, judge_design round 1, operations)
plans/744-design.md ci-read.mjs prints `UNEXPECTED` for every test whose status is not "expected", and 5.3 CI step 6
needs exactly one such line. CI's e2e job always skips tests (the shot specs, handover.spec.ts): on a real CI
e2e.json (#714's artifact) the script prints 544 UNEXPECTED lines, 543 of them `(skipped)`, so the fallback can never
give a verdict. Its step 1 also edits "C" without saying which C: after a stack run C5 has removed it, or it still
holds C2's `test.only` and the appended proof block, which step 1 appends a second time. And Appendix A uses `P` and
`FLOOR`, which 714-design defined outside the copied section.
Rule: Run a report reader on a real artifact of the job it reads before writing its verdict rule, and give every
fallback path its own starting state (fresh clone, files copied, hashes checked) and every name it uses.

### 2026-12-23: R0 rev 2 dropped the cost rule instead of gating it, so a second press that alone reproduces #744 reads R0-OK (#744, judge_design round 2, architecture)
Round 1 asked for the cost rule to be gated on the controls; rev 2 removed it. The extracted `r0-read.sh` (hash
3189bbfa...) prints `VERDICT R0-OK` on a quiet-host log where every control has content at 3180-3300 ms and every
interleaved second press at 5100-5600 ms (each past the old 5 s window, so old LD4 fails LD1a on the second press
alone), and on one where every second press is 4.6 s slower (7750-7900 ms). The widened window then hides exactly
the delay section 2 says "R0 decides whether that delay is the second press's own" before the window is trusted;
section 6's residual admits the gap instead of closing it. "No stable spread of two medians under load" is an argument
against comparing medians, not against a paired rule on adjacent runs with the controls already in time.
Rule: When a judge says a product check is ungated, gate it (paired, after every environment check) and run it on a
quiet-host product-only log; never drop the check the design's own goal statement relies on.

### 2026-12-23: R0 rev 3 prints R0-OK on a host where its paired rule cannot fire (#744, judge_design round 3, architecture)
`paired-slow` counts a pair only when its control is within 5 000 ms, so with 2 or more controls past 5 s (but under
8 s, which no environment row catches) it cannot reach 9, and R0 falls through to `VERDICT R0-OK`, "the widened
window is trusted". The extracted `r0-read.sh` (840012e2...) prints R0-OK on a log where every second press is
exactly 2 s slower than its own control and the controls sit at 5100-5900 ms (0/10), on one with half the controls
past 5 s (5/10), and on the quiet-host product log with two control spikes to 5.6-5.9 s (8/10). The same R0-OK comes
from pure load (every run 5.9-7.2 s, pairs alike), so on a loaded host, the #650 condition, R0 says OK without having
looked. Rev 3 listed such a load log as correct evidence, and section 2 / section 9 / the residual still claim R0
decides whether the delay is the second press's own.
Rule: A verdict that a check passed is a verdict too: before printing OK, test that the check could have fired on
this log (enough decidable pairs), and send "could not decide" to an environment STOP, not to OK.
