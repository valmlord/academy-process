# Coder Mistakes

Methodology lessons for implementing. Seeded with coding-discipline lessons; append new
project-specific ones as they are found.

### Heavy object created per-request in a loop

Built an expensive object (connection, client, pool, model) on every call inside a loop instead
of once; it leaked resources until the host nearly crashed.
Rule: Never create heavy objects per-request in a hot path. Build once, reuse.

### Module-level use-before-definition

Referenced a name at module top-level before it was defined. It compiled (a runtime NameError,
not a syntax error) and unit tests passed (they lifted individual functions, never imported the
whole module), but the program could not start.
Rule: Verify every name exists in scope before use, especially at module load. Confirm the whole
module imports, not just that individual functions work.

### Patched a live target ad-hoc instead of edit-locally-then-deploy

Edited a running target in place (`sed -i`, heredoc, in-place edits) instead of editing the
source and deploying through the normal path; the change was untracked and hard to reproduce.
Rule: Edit source locally, then deploy through the project's deploy path. Never patch a live
target ad-hoc.

### Expanded scope beyond the plan

Added features and refactored surrounding code that the plan did not call for.
Rule: Follow the plan exactly. Small, focused edits. On judge feedback, fix ONLY the identified
issues; don't refactor around them.

### 2026-10-27: Reused a path-prefix list as a shell substring rule (#21)
bash-code-guard.sh built its core regex from `pipeline_core_files` verbatim. Those entries are
prefixes for relative file paths in the write gate, so `.claude/hooks/` carries a trailing slash.
In a shell command the directory is usually named without it. As a result `rm -rf .claude/hooks`,
`cp x.sh .claude/hooks`, `mv .claude/hooks .claude/hooks.bak` and `ln -sf /tmp/x .claude/hooks`
passed outside PIPELINE. Deleting or renaming the hooks dir makes every hook command exit 127,
which is a non-blocking error, so all the gates fail open. The design's 2.7 text listed the same
slash form, but D-4 ("core writable only in PIPELINE, shell writes too") is the requirement. The
D11 test only exercised the `.claude/hooks/x.sh` form, so it could not catch this.
Rule: When a prefix list for one matcher (relative paths) feeds another (free-form shell text),
match the bare directory name with a token boundary too, as well as any ancestor that contains it.
Add a test for the directory named without a trailing slash.

### 2026-10-27: A failed state write reported as success through `[ "$(cmd)" = x ]` (#21)
pipeline-advance.sh's vote branch ran `if [ "$(state_op vote ...)" = "vote-dup" ]` and otherwise
printed "Judge recorded" and exited 0. A failure inside a command substitution used as a `[`
argument is invisible to `set -e`, so state.py's lock timeout (75), phase race (3) or unreadable
state (1) became "Judge recorded ... exit 0". pl_record_vote then logged `vote-ignored:advance-rc-0`
with the wrong rc. This broke the design's rule that the CLI passes 1/3/4/75 through, and the
message misinforms. The A10 test called state.py directly, so it never ran this branch.
Rule: Capture a command's output and its rc separately (`out=$(cmd) || rc=$?`) before comparing.
Every error path of a CLI wrapper needs a test that goes through the wrapper, not just the library.

### 2026-10-28: A TypedDict cast justified by a comment that overstates the validation (#23)
`cfg._validate` ends with `cast(Config, data)` under the comment "The checks above are exactly what
Config declares", but `TierConfig` declares `team: str`, `requires_issue: bool`,
`edits_pipeline_core: bool`, `learner_writes_code: bool` and none of them is checked. A
`"edits_pipeline_core": "false"` passes `load()`, `has_flag` returns `bool("false")` = True, and
mypy, trusting the cast, sees a bool, so strict typing cannot flag it. The one cast in the hook
Python carried a false justification: exactly the hole the "no Any, casts justified" rule exists
to close, and a lying comment is a defect under the code-style rules.
Rule: Before casting to a TypedDict, check every declared field (nested ones included) or declare
the unchecked ones as `object`; the comment on the cast lists what was checked, and only that.

### 2026-10-28: A fix added an import edge and a behaviour change; the design record still denied both (#23)
The round-1 fix (58c1152) made `pl_gate.py` import `cfg` (for `cfg.ConfigError`) and made `cfg._validate`
reject wrong-typed tier keys. The design doc still said `pl_gate` "imports only the stdlib and
`pl_jsonshape`" (2.7) and listed `pl_gate imports pl_jsonshape` as its only lib edge in the 2.8 import
graph, the record used to order typing and to rule out cycles. 2.8 also still said `cfg.load()` checks
"the top-level types" and "Behaviour must not change" except AttributeError shapes, while a string or 0/1
flag in ANY tier now crashes every gate (fail closed). The fix to a lying comment left a lying design
record.
Rule: When a fix adds an import or changes behaviour, grep the design/ADR for the module name and update
every statement about its imports and behaviour in the same commit.

### 2026-10-28: A guard placed outside the try it was meant to sit behind became the only crash path (#23)
8aa48dd added `if not math.isfinite(parked_ts)` to `state._parked_at` BEFORE the
`try: time.localtime(...) except (OverflowError, ValueError, OSError)`. `math.isfinite` converts an
int to a float, so a JSON integer above ~1.8e308 (e.g. 10**309; 10**308 still converts; `json.load` returns it as an int)
raises `OverflowError: int too large to convert to float` outside the try: `parked` prints a traceback
and `status` (set -euo pipefail) exits non-zero. Without the isfinite line, `localtime` raises inside
the try for inf, NaN and that int alike, so the extra guard added the only uncaught path while design
2.3 claimed "instead of ... a traceback". The test row used 1e20, which converts to float fine, so the
boundary that breaks the guard was never exercised.
Rule: Every pre-check on untrusted input runs inside the same exception boundary as the call it
protects, and the test rows include the value that breaks the pre-check itself, not only the call.

### 2026-10-29: Added a code span in translation; V3 requires span multisets to be unchanged (#26)
Translating the last criterion of `backlog/20`-`25` ("отчёт агента-ученика приложен к PR, ...") as
"the report of the `student` agent ..." introduced a new inline code span that the original never had.
Design section 4, V3, requires the multiset of inline code spans of every translated file to equal
`main`'s, so the tester's span diff went red on all six files.
Rule: A translation neither adds nor removes code spans. Name a role in plain prose unless the original
already backticks it, and diff the span multiset against `git show main:<file>` before handing back.

### 2026-10-29: A test named for a check could not fail when that check was deleted (#27)
`test_color_token_missing_in_dark_is_an_error` removes `--accent`, a required token, so the required-token
check reports it and the separate theme-symmetry loop (`scripts/design_tokens.py:345-348`, "every colour token
present in one theme is a colour token in the other") is never what the test sees. Deleting that loop leaves all 44
tests green, although the design table names exactly that mutation for this row and the commit says every test was
watched going red. Custom tokens (the case the ui-designer seed warns about) are therefore unguarded.
Rule: Watch the named mutation go red for every row yourself; when two checks would report the same fixture, pick a
fixture only the guarded check can see (here a custom colour token in one theme only).

### 2026-10-29: A secret-leak canary flattened logger arguments with String(), so object leaks stayed green (#28)
`packages/db/test/integration/client.int.test.ts:72` (I8b) builds the logged text as
`consoleError.mock.calls.flat().map(String).join(" ")`. `String({ connectionString })` is `"[object Object]"`, so the
design's own I8b mutation, "log the pool options or the URL in the default logger" (e.g.
`console.error(prefix, error, pool.options)`), leaves the canary assertion green, while the real `console.error`
prints the object through `util.inspect`, password included. Design 4.11 says the tests assert on
`util.inspect(value, { depth: Infinity })` because that is what a logger prints; `test/assertions.ts` already exports
`inspected` for exactly this, and I4/I5/I12 use it.
Rule: A leak canary renders what the sink actually prints (`util.format`/`inspect` of every argument), never
`String()`, and the "log an object that holds the secret" mutation is watched go red before handover.

### 2026-10-29: Exported React components without explicit return types (#1)
`apps/web/app/layout.tsx` `RootLayout`, `apps/web/app/page.tsx` `HomePage` and
`apps/web/components/course-list.tsx` `CourseList` are exported with inferred return types. The author's
code rules (`~/.claude/rules/code-style.md` section 2) require an explicit return type on every exported
function, components included: inference at a boundary turns an implementation change into a silent
contract change. The non-component exports of the same diff (`register`, `runStartup`, `migrateOnStartup`)
were annotated, so the rule was known and skipped for TSX.
Rule: Before handover, grep `export (default )?(async )?function` over the diff and give every hit an explicit
return type (`React.JSX.Element` / `Promise<void>` ...), TSX components included.

### 2026-10-30: A credential form without `method` submits the password in the URL before hydration (#29)
`components/sign-in-form.tsx` renders `<form noValidate onSubmit={...}>` with no `method`. Server-rendered it is a
plain `<form novalidate>`; until React hydrates there is no submit handler, so Enter (the email field is
`autoFocus`, a password manager fills both) makes the browser GET `/sign-in?email=...&password=...`. The password
lands in the address bar, the browser history, same-origin `Referer` headers and any URL log or trace. Every test
ran after hydration, so none could see it.
Rule: Every form that carries a secret gets `method="post"` even when JavaScript handles the submit, with a test
asserting the rendered `method`; check the server-rendered markup, not only the hydrated behaviour.

### 2026-10-30: A stale why-comment, a skipped env-example block and unlisted design-system drift (#29)
`apps/web/test/integration/db.ts` justified raw SQL strings with "two copies of drizzle-orm ... whose SQL types do
not mix". That was the coder's belief before the pause (resume note, finding 2); after the resume the lockfile was
shown to hold one snapshot linked by both packages (design 6.6, tester section 10), and the comment stayed. In the
same diff `.env.example` never got the `SEED_EMAIL` / `SEED_PASSWORD` lines of design 6.2, although the file's
header says every variable the code reads is listed there. And the `radix-nova` defaults written by `shadcn add`
(32px inputs, 28px small buttons, a ring instead of the card border and shadow, a translucent dark input fill) were
left against `design/system/README.md` ("Controls: height 2.25rem, small 2rem", "shadows only on cards", "No
opacity on ... any container with text"), neither fixed nor listed as deviations.
Rule: When a finding is settled, grep the diff for every comment that states the old belief and fix it in the same
commit; before handover, diff `.env.example` against the design's env table; for every vendored shadcn component,
compare its sizes, borders, shadows and fills with `design/system/README.md` and `proto.css`, and fix or list each
difference.

### 2026-10-30: `.env.example` left out variables the new code reads, against the design's literal block (#29)
Design 6.2 gave the exact `.env.example` lines to add, ending with the commented `SEED_EMAIL` / `SEED_PASSWORD`
block and "Put them here, never on a command line". The commit added every line above it and dropped that block,
although `apps/web/lib/seed-cli.ts` reads `SEED_EMAIL`, `SEED_PASSWORD` and `SEED_NAME` and the file's first line
says "Every variable the code reads must be listed here". The README covered it, so no test went red; the file a
fresh checkout copies to `.env` did not.
Rule: Before handover, grep the diff for every `process.env.X` / `env.X` read and check each name appears in
`.env.example`; when the design gives a literal block for a file, diff the file against that block line by line.

### 2026-10-30: The shadcn alignment fixed only the items the judge named (#29, judge_code round 2)
The round-1 rule said to compare every vendored shadcn component with `design/system/README.md` and `proto.css`.
The fix changed the three named items (heights, card, input fill) and left, in the same class strings, `md:text-sm`
on `Input` (README: inputs `text-base`, "16px avoids iOS zoom on focus"), no `aria-disabled` style on `Button` (the
busy "Войти" stays solid primary; `proto.css` paints `muted` / `muted-foreground`), `hover:bg-primary/80` and ghost
`dark:hover:bg-muted/50` (translucent fills under text; proto uses an opaque 90 % mix and `accent`), and
`disabled:opacity-50`. A "design/system" comment was added above a class list that still contradicts it.
Rule: Aligning a vendored component means walking every class in its string (size, font size, every state: hover,
focus, aria-disabled, disabled, dark) against the matching `proto.css` rule, not only the classes a reviewer named;
compare each non-default prototype state (`#state-*`) with the app, not only the default one.

### 2026-10-30: A comment claimed parity with the prototype and a cause the built CSS does not have (#29, judge_code round 3)
`ui/button.tsx` said "when it is also aria-busy the progress cursor wins, as in proto.css", but in proto.css
`.button[aria-disabled="true"]:hover` outranks `[aria-busy]`, so the prototype computes `not-allowed`; the app's
`progress` is right and the prototype is the bug. The same comment said the `aria-disabled:hover:*` classes are what
keep the busy button muted on hover; the tester's mutation removed them and the computed paint did not change,
because `aria-disabled:` already sorts after `hover:`. A unit test then pinned those dead class names.
Rule: Before writing "as in X" or "so it is listed", check the claim against computed values (prototype in a browser,
a mutation on the app); when the app intentionally differs from the prototype, the comment says so and names the
DESIGN note, and a class that changes no computed value is deleted, not asserted on.

### 2026-10-31: A missing course root is logged with an empty file name (#30, judge_code round 1)
`nodeCourseFs.listDirs(root, "")` turns ENOENT into `CourseFileError("", "missing")`, so a wrong `COURSE_ROOT`
or an image without `/app/course` logs `web: course read failed: : missing`, and the image build would stop with
`export-course: CourseExportError: : missing`. The most likely misconfiguration of the feature produces the one
log line that does not say what is missing, while the empty-course case of the same reader already says `"."`.
The tester saw the line (F1) but every unit test exercised only files below the root.
Rule: For every error path that carries a "relative file" field, test the root itself (missing, empty, unreadable)
and check that the printed line names something an operator can act on; never let an empty string reach a log.

### 2026-10-31: A vendored component's link styles became reachable and were not walked (#30, judge_code round 1, architecture)
`components/lesson/prerequisite-alert.tsx` puts the prerequisite links inside `AlertTitle`, the first links any
Alert in the app holds. Design 8.4 "Links" says prerequisite links use `inlineLinkClassName`; they got a bare
`<Link>` instead, so the registry's `[&_a]:underline-offset-3 [&_a]:hover:text-foreground` on `AlertTitle` styles
them: 3px offset and no 2px underline on hover, where the prototype (`proto.css:117-118`) has 0.2em and 2px. Adding
`inlineLinkClassName` alone would not fix it: `.x a` (0,1,1) beats `.underline-offset-[0.2em]` (0,1,0). The catalog's
note links were done right, so the rule was known and applied to one of two call sites.
Rule: When new markup puts an element type inside a vendored component for the first time (a link in an Alert, an
icon in a Badge), read that component's descendant utilities (`[&_a]:*`, `*:[svg]:*`) against the design row for the
element, every state, and check the compiled selector's specificity against the class you add.

### 2026-10-31: A test-infra fix for specs of earlier commits landed in a later feature commit (#30, judge_code round 1, architecture)
The 429 flake from Better Auth's limiter comes from the many page loads of the catalog, not-found, lesson and leak
specs (commits 7 and 8), but their `useOwnBucket` `beforeEach` blocks were added in commit 9 (dashboard), found by
commit 9's three back-to-back runs. Commits 7 and 8 therefore leave a suite that is red on a rerun, and commit 9 mixes
the dashboard with a fix to four other specs; its body also says every page load "now" reads the session endpoint,
which has been true since #29.
Rule: A fix found late goes into the commit that introduced the failing code (fixup and rebase while the branch is
unpushed, with the author's approval of the rewritten history); run the multi-run check at every commit that adds e2e
load, not only at the last.

### 2026-11-03: Work before the lock and state from a stale listing broke the ordering the ADR promises (#31, judge_code round 1, architecture)
`WorkspaceManager.ensure` awaited a whole-course read before `mutex.run`, so a stop or DELETE that arrived later on
the same key ran first and the PUT then re-created the workspace; ADR-0010 item 8 (written in the same PR) says calls
on one workspace queue behind earlier calls. Reconcile's `keep` branch called `tracker.forget` without the lock, from
the container state of the list taken at the start of the pass, so a workspace a PUT started meanwhile ran untracked
(activity 409, `idle: null`). Both were recorded as deviations with a reason, and neither had a test of the order.
Separately, the never-started branch reported the spec's image while the docstring said "what the container was
created from".
Rule: Call `mutex.run` synchronously at the top of every locked operation and do all work inside it; never mutate
shared state (tracker, cache) from a snapshot taken before an await unless under the same lock with a freshness
check; a deviation that touches ordering needs a test whose start state makes the two orders diverge.

### 2026-11-09: ARGs declared at the top of each Dockerfile stage broke the layer-cache property a comment still claims (#33, judge_code round 1, architecture)
Design 3.4 orders the final stage so that "a Claude Code bump rebuilds only the last big layer", and
`images/workspace/Dockerfile:148` repeats it. Coder delta 1 redeclared `GO_VERSION`, `NODE_VERSION` and
`CLAUDE_VERSION` at the top of the final stage (`:121-123`) and declared every fetch-stage pin at the top of `fetch`
(`:31-41`). Docker's reference: every `RUN` after an `ARG` uses it implicitly as an environment variable, so a changed
value is a cache miss for all of them. A version bump therefore re-runs the apt RUN, the identity RUN and the Go and
Node downloads, and every final-stage layer is new. The delta recorded the scoping but not its cache effect, and the
only cache test was a CLI `--label` change, which no ARG touches. Separately, the build script header (`:7`) still
said "On every failure <image> keeps its previous Id" after revision 5 added FAIL lines where the tag has moved.
Rule: Declare each Dockerfile ARG immediately before the first instruction that reads it (label-only ARGs right
before `LABEL`); when a comment claims a cache property, prove it by changing that ARG's value and checking which
steps say CACHED. After changing behaviour, reread the file's header comment against every new path.

### 2026-11-09: The B1 fix added a cache comment that is false as written (#33, judge_code round 2, architecture)
The round-1 fix moved the label ARGs right before `LABEL` and commented them
`# Read only by LABEL, so declared here: a version bump changes no layer of this stage.`
(`images/workspace/Dockerfile:168`, copied into design 3.4 step 8). The placement is right and the cache evidence
is real, but the sentence is not: a `BASE_IMAGE` bump changes every layer of the stage, a Go bump the
`/usr/local/go` COPY layer, a Claude Code bump the `/opt/claude` COPY layer, which the comment at `:150` in the same
stage says outright. What the placement guarantees is narrower: these four declarations put no ARG into any RUN
of the stage, so they cause no cache miss by themselves. The fix was asked to make every caching comment true, and
the new comment was the one left unchecked.
Rule: A comment that states a cache property names the mechanism it covers ("no RUN of this stage sees these ARGs")
and is checked against every value it mentions; when two comments in one stage describe the same bump, read them
side by side before committing.

### 2026-11-09: A reworded cache comment kept the same overclaim (#33, judge_code round 3)
The round-2 fix of images/workspace/Dockerfile:168 replaced "a version bump changes no layer of this stage" with
"no RUN of this stage sees them, and a version bump re-runs none of them". The first clause is true; the second is
still false for three of the four ARGs it sits above: a BASE_IMAGE bump changes `FROM ${BASE_IMAGE}` and re-runs every
RUN of the final stage (apt, usermod, test -x); a GO_VERSION or NODE_VERSION bump changes the fetch output, so the
`COPY --from=fetch` of Go or Node misses and the later `RUN test -x` re-runs. Only CLAUDE_VERSION re-runs no RUN here.
The design delta that quotes the new comment lists "a base bump changes every layer of the final stage" two lines
above it. The rewording narrowed the noun (layer -> RUN) but kept the universal "a version bump", and nobody walked
the four values through the instruction order.
Rule: When fixing a false comment, check the replacement against every value it quantifies over, by tracing the cache
chain (FROM, COPY --from, then every later instruction), not only the mechanism that was wrong. Claim what the
declaration does ("declaring them here invalidates no RUN"), not what a bump does, unless every bump was checked.

### 2026-11-04: Edited a test after the last formatter run and committed a lint-red step (#32, spawn B)
Step 8 (b9b8092) was committed after a late edit to `apps/web/server/relay.test.ts`; `pnpm lint` failed on one formatter
diff, and amend was not allowed, so a separate formatting commit (73ad8fa) followed. The step commit alone is lint-red.
Rule: run `pnpm lint` as the very last command before every `git commit`, after any later edit, and do not commit if it
is red.

### 2026-11-09: Fixed a proven defect by adding a framework internal, with no automatic guard and no ADR entry (#32, spawn D)
0f3a7f9 fixed D1 (merge-blocking SessionReadError on the sign-out redirect) by setting `__NEXT_PRIVATE_ORIGIN` in
`start()`. That makes the custom server depend on a fourth Next internal, one Next's own source marks "TODO: Remove"
(`action-handler.js:143,280`). U-origin tests only the derivation; removing the assignment, or a Next bump that drops
the variable, brings D1 back and no check fails: the tester's mutation run ended `T32 RESULT OK` with sign-out green,
and only a manual grep of the web log showed the error. ADR-0011's "a Next upgrade must re-verify" list and design 8.2's
"R-SMOKE and the e2e guard them" were not updated, so both now claim more than is true. The coder notes recorded the gap
as a residual instead of closing it.
Rule: when a fix couples to a framework internal, add it to the ADR's upgrade-reverify list and the residuals in the
same commit, and give the fix an automatic check that goes red when the fix line is removed; watch it go red before
calling the defect fixed. "Guarded by reading the log" is not a guard.

### 2026-11-09: Merge fix updated "#33 will" sentences in README and ADR-0002 but missed ADR-0011 (#33 HOTFIX merge, judge_code)
f2cb73b rewrote #105's forward references to #33 in README, .env.example, config.ts and ADR-0002 item 13, but
docs/adr/0011-browser-terminal.md:98 (written by #105) still says "tmux/dtach in the container: needs the image
(#33); revisit there". #33 now ships the image without tmux and records no revisit; the follow-up that weighs tmux
is #110. A reader of ADR-0011 is sent to #33 for a decision that is not there. `rg '#33' docs/` lists the line.
Rule: When a merge lands the issue another branch pointed forward to, run `rg '#<issue>'` over every file the other
branch touched (docs/adr included) and make each hit state a current fact or point to the issue that now owns it.

### 2026-11-09: Fallback undo step placed in another section, not in the runbook step that must undo it (#33, judge_code round 2, operations)
2e32272 told Stepan, in "Browser terminal", to add `TERMINAL_SHELL=/bin/sh` to `.env` while on the Alpine override
and to "delete that line together with the override in step 4b". Step 4b's block deletes only `^WORKSPACE_IMAGE=`,
its expected output and prose never mention `TERMINAL_SHELL`, and 4c checks only `printenv WORKSPACE_IMAGE`. Someone
following 4a-4e in order keeps the line, and the lesson image's terminal silently runs dash instead of bash.
Rule: When a runbook gains a temporary workaround, put its undo inside the numbered step that ends it (command,
expected output and a check in the verify step), not only in prose elsewhere that points at that step.

### 2026-11-09: Revert guidance names a subset of the conflict hunks, and following it breaks the build (#33, judge_code round 2, architecture)
2e32272's README rollback note for #32 says to resolve the revert conflicts by removing "the `TERMINAL_SHELL` lines
(`docker-compose.yml`, `.env.example`, `services/workspace/src/config.ts` and its unit tests)". The simulated revert
(`git merge-tree --write-tree --merge-base=a2cef86 HEAD a2cef86^`) shows every one of those hunks also holds the
#32 `TERMINAL_SCROLLBACK_LINES` / `terminalScrollbackLines` lines, and the conflict in
`services/workspace/test/unit/compose.test.ts` is a compose test, not a config.ts test. Kept as listed, the revert
leaves `TERMINAL_SCROLLBACK_LINES` in `CONFIG_DEFAULTS` (typed by a `ConfigVariable` that no longer has it) and
`terminalScrollbackLines` in `Config` with no parser filling it: tsc and config.test.ts go red. The kept ci.yml hunk
also keeps #32's comment about terminal specs that no longer exist.
Rule: Guidance for resolving a revert lists the conflicting files and hunks from the simulation itself, every
line of each hunk, and is checked by finishing the simulated resolution and running typecheck and tests.

### 2026-11-17: A copied design comment was widened into a claim nobody checked (#163 A1, judge_code round 1, architecture)
Design 5.1 says of `CHECK_UID_BASE = 2000` "no image user has it" (the slot uids). 9bec182 wrote
`services/workspace/src/identity.ts:75` as "no image user has a uid from here on", a claim about every uid from 2000
up. Both base images (ubuntu and alpine) ship the standard `nobody` user at uid 65534, so the sentence is false as
written, in the constant a later reader consults when picking a uid.
Rule: When a comment restates a design sentence, keep the design's quantifier or narrower; widening "it" to "every
value from here on" is a new claim and needs its own evidence.

### 2026-11-17: The round-1 fix added a new clause with a wrong label and no evidence (#163 A1, judge_code round 2, architecture)
4685af4 rewrote `services/workspace/src/identity.ts:75-79` as "held by no user of the lesson image or of the node Alpine
fallback image". Nothing falls back to `node:22.23.4-alpine`: it is the integration tests' `TEST_IMAGE`
(`test/integration/docker-cli.ts:14`) and a possible `WORKSPACE_IMAGE` override, which "replaces every lesson's image"
(`manager.ts:49`); no code path, ADR or design calls it a fallback. The evidence the fix rests on (Dockerfile:152-155,
design :302, P2c) covers only the academy image, so the Alpine half was again a claim without a cited check.
Rule: A fix that narrows a comment adds no new noun or clause unless the same commit names its source; check every
label (fallback, default, override) against the code that picks the value.

### 2026-11-16: A tracked comment cited the local design, and a commit body repeated an unchecked claim (#162, judge_code round 1, architecture)
schema.int.test.ts (I15 accepted rows) says "node-pg returns the elements only (design 1.3)". `plans/` is ignored
by git, so the reference points at nothing for any reader of the repository; #86 already spent a round removing
"(design Dn)" comments from tracked files. The body of `fix(web): quote stored values in StoredFactError` says the
old message printed a stored NULL as "null"; the old `checkKindOf` passed `value ?? "<missing>"`, so a stored NULL
printed `holds "<missing>"`, the same as a missing kind. The claim came from research 5 and was not checked against
the code being replaced, which was in the diff.
Rule: Before handing back, grep the added lines for "design", "research", "plan", "round" and section or decision
ids and keep the reason without the citation; check every "before" claim of a commit body against the old code in
`git show main:<file>`.

### 2026-11-16: Comment stated a step order that the cited ADR does not have (#148, judge_code, architecture)
The I-out-7b holder comment says #34's per-check commit is "lock the progress row, write the result, commit".
ADR-0007 rule 7 has the opposite order: the transaction writes the result first, then applyLessonOutcome takes
FOR NO KEY UPDATE as its last step. The holder locks first only so the test knows when the lock is held; the comment
presents that test convenience as #34's shape.
Rule: When a comment says "the shape of X", check X's spec for the order of steps and say where the test departs from it.

### 2026-11-16: A test header claimed more isolation than its test checks, and a doc line restated the config rule loosely (#115, judge_code round 1, architecture)
terminal-exec.int.test.ts:13-14 says the file proves "the agent key reaches the shell and nothing else in the
container". I-exec-agent-key checks only a sibling exec's environment and `/proc/1/environ`. ADR-0002 item 14, in the
same commit set, says every uid-1000 process in the container can read the shell's `/proc/<pid>/environ`, and the
shell's children inherit the key, so the header contradicts the ADR. Separately, `.env.example` gives the rule as
"1-1024 printable characters without space", while config.ts accepts only 0x21-0x7E: a printable non-ASCII character
is refused although the line allows it.
Rule: A test file's header states what its assertions check (which process, which file), never a wider "nothing
else"; a doc line that restates a config rule copies the rule's charset and range from the code.

### 2026-11-17: A module header dropped the narrowing the design made for the mounts check (#96, judge_code round 1, architecture)
stack-web-container.ts:1-4 says the lookup accepts a container "with no mount at, under or above the course
directory" and that "a chmod there changes only that container's writable layer". The code checks only the entries
of `docker inspect .Mounts` (binds, volumes, `--mount type=tmpfs`). Design D2 step 4 and r3 N5 state that a
`--tmpfs` mount lives in `HostConfig.Tmpfs`, is not listed there and is not checked; over `/app/course` the chmod
would then land in that tmpfs, not in the writable layer. The safety conclusion (no host file, no other container)
holds; the header's two claims are wider than the code.
Rule: When the design narrows what a check covers, the comment on that check carries the narrowing (which source
it reads, what it leaves out) and states the guarantee that actually holds, not the broader summary sentence.

### 2026-11-17: Script header stated Chromium's address rule as an absolute the research qualifies (#201, judge_code round 1, architecture)
scripts/netlink-guard.sh:3-4 says Chromium flushes "on every RTM_NEWADDR / RTM_DELADDR on any non-loopback interface,
link-local included". R2 (the source the design cites): a NEWADDR counts only when the address is new or its ifaddrmsg
differs, a DELADDR only for a known address, IPv6 temporary addresses are excepted, and Chromium filters no interface by
type, loopback included; lo is exempt by the guard's scope (line 22 says so correctly). The header therefore wrongly
implies Chromium ignores lo and that every line the guard counts caused a flush, the question design F3 leaves open.
Rule: A header that explains why a guard fails states the vendor rule as the research gives it, conditions and
exceptions included, and says separately where the guard is a deliberate superset of it.

### 2026-11-24: A doc comment justified a missing log line by a report that never covers its case (#220, judge_code round 1, architecture)
apps/web/lib/course/courses.ts:154-155 says the non-slug failure and the `.: no course` result built in
firstReadableCourse log no per-request line because "the startup recompute and the image build's export report such
a root". `.: no course` comes from line 176 only when every listed slug answered not-found, which the code's own comment
at :173 places in a `pnpm dev` race after the listing: the image never reaches it (immutable root) and the startup
recompute ran before the directories went away, so neither reports it. What does cover it is the next request's
`listNames`, which logs W2. Separately, test/course-server-fake.ts:30-31 exports `logLines` and fills it, but no test
reads it: dead code with a doc comment that suggests the lines are checked.
Rule: A comment that explains why a signal is absent names the place that does emit it for each case it lists, checked
against when that case can occur; a test helper exports nothing no test reads.

### 2026-11-25: Two added comments state a reason or an "only" that the code and the cited notes contradict (#251, judge_code round 1, architecture)
apps/web/lib/course/view.ts:99-100 says an error block falls back to the course id "since no title was read". For the
id-mismatch failure (courses.ts:113) course.yaml parsed and its title was read; the design (4.1 Q1) drops it on
purpose. Design 7 asked only for the two cases and their lines, not a reason. apps/web/components/dashboard/
load-error.tsx:17-19 says "only the two containers of the notifications region are live (ia.md R2)", but
acceptance.md:498-499 lists the dashboard status container (ES6, ia.md:829 "under R2's first bullet") as a third live
container, so the cited source says otherwise and the comment turns false when #255 adds ES6 without touching this
file. Design 7 asked only for "static (role removed, alert.tsx:33-38)".
Rule: A comment states the guarantee the design dictates and its code line; any added reason or "only" is checked
against every case the code takes and against the cited document, including the parts scheduled for a sibling issue.

### 2026-11-25: #251 round-2 sweep kept "every dashboard retry" on the Card heading, false once #255 lands (judge_code round 2, architecture)
The r2 sweep (plans/251-code-r2-sweep.md) kept apps/web/components/dashboard/next-lesson-card.tsx:11 "The Card
heading: the success target of every dashboard retry, in the root error and in a block's error form", backed by
"LoadErrorAlert is the only dashboard retry" (true today, load-error.tsx:44). #255 implements RO1 (block retry
succeeds: focus the block's h2, ia.md:853) and RO4 (root retry succeeds with no Card: the first block's h2,
ia.md:856), so after #255 the block retry no longer targets the Card heading. #255 edits load-error.tsx, not
next-lesson-card.tsx, so this remote "every" turns false without its file being touched: the same class as
round-1 F2. The wording came from design 7 (plans/251-design.md:241-242); the sweep was the check that should
have caught it.
Rule: A sweep backs every "every"/"only" claim against today's code and against each sibling issue that changes the
code the claim names; a claim about another file's behaviour is stated so it survives that issue, or not stated.

### 2026-12-01: New log builders printed our error fields directly, and the log-fields index was not updated (#196, judge_code round 1, architecture)
`services/workspace/src/log-fields.ts:4-6` lists every place where our own error classes' fields are printed
directly into a log line (http/errors.ts, reconcile.ts, main.ts), and that list was complete on main. The new
`src/checks/lines.ts` prints `CheckNotStartedError.stage`/`.reason` and `ChecksRefusedError.reason` directly
(`lines.ts:118-121`, `:134`) and was not added. So the audit index for ADR-0010 item 6 now misses the one place next
to a class whose `path` is grader data. The #121 round failed the same header.
Rule: When new code prints a field of one of our error classes (or a thrown value) into a log line, grep for the
comment that indexes such prints (`log-fields.ts` header) and add the new file in the same commit, even if the
design's "comments touched" list does not name it.

### 2026-12-01: A gate run of Playwright hit the owner's web port (#192, orchestrator, from the security judge's note)
To check that the new spec skips without its switch, the coder ran Playwright without `--no-deps` and without
`E2E_BASE_URL`. The `setup` dependency project signed in against the default base URL 127.0.0.1:3080, the owner's
running stack. It failed only because no SEED_* was set; with them it would have created a session there.
Rule: a coder never runs Playwright against a port; for a skip or list check use `playwright test --list`, or
`--no-deps` with `E2E_BASE_URL` set to an unused port. Real runs belong to the tester, on the isolated stack.

### 2026-12-01: Lesson container lookup dropped `-a`, unreported, while the comments still say "exactly one container" (#192, judge_code round 1, architecture)
Design 2.1 step 3 says `docker ps -a -q --no-trunc` with the six label filters for the lesson's container. The
coder reused `onlyContainerId` (written for the running-only service lookup) for it, so the lookup counts running
containers only, and the unit test's CONTAINER_PS encodes the same call. The header comment of
stack-workspace-objects.ts and commit 1's body still say exactly one container carries the six labels, which is not
what the code checks, and a stopped workspace container (the service stops idle ones) gets the refusal
"0 workspace containers of the lesson found", which misinforms. The deviation was missing from the coder's list.
Rule: When a shared helper is reused, diff its exact docker arguments against the design for each caller; every
argument that differs is either fixed or listed as a deviation, and the comment/commit text is reread against it.

### 2026-12-01: Added comments claimed other files' behaviour and a doc dropped the function's condition (#170, judge_code round 1, architecture)
The new apps/web/e2e/running-status.ts header says "Not a spec file, so neither Playwright project matches it ... so
a unit test checks the pattern (test/running-status.test.ts)": the first clause is playwright.config.ts's testMatch,
the second another file's existence; both turn false without this file changing. The coder copied the pattern from
terminal-page.ts:7-8 instead of checking it against the rule. The `withAgentKeyNote` doc (machine.ts:944) says
"Connecting and running carry the flag" while the function returns them unchanged when `isAgentKeyMissing` is false.
Rule: Every added comment states only what its own file makes true, with the condition the code checks; a pattern
copied from a neighbour file is re-checked, not inherited.

### 2026-12-01: A field doc comment described one throw site's value as the field's meaning (#144, judge_code round 1, security)
services/workspace/test/integration/docker-cli.ts:27 adds `/** The CLI's stderr as printed, untrimmed: readers match
substrings of it. */` on `DockerCliError.stderr`. That holds only for the integer-exit path of `docker()`. The same
field holds `String(error)` (Node's whole error text) from `docker()`'s fallback (:60) and from `dockerResult()` (:81),
and harness text from `stopOwnContainer()` (:134, "not a container of instance ...") and `inspectObject()` (:215,
"inspect printed nothing"). The design did not dictate this comment (K3 only says the field stays untrimmed). The
neighbouring `exitCode` comment on the same class lists its null cases correctly, so the class was walked for one
field and not the other.
Rule: A doc comment on a field is checked against every constructor call that sets it (grep `new <Class>(`), not only
the path the task changed; if the field's content differs by site, the comment names the cases or says less.

### 2026-12-01: Same `DockerCliError.stderr` doc comment, found independently by operations (#144, judge_code round 1, operations)
Operations reached the finding above on its own: the comment at docker-cli.ts:27 says "The CLI's stderr as printed",
while :60 and :81 can store `String(error)` and :132-136 and :215 store the harness's own text. For an incident reader
that matters: a message from `dockerResult()` or the fallback looks like CLI output but is Node's error text.
Rule: Before writing what a field "is", grep every `new <Class>(` and read the argument each site passes for it.

### 2026-12-01: Commit bodies the coder extended state an "always" and a "them" the tests and code contradict (#259, judge_code round 1, architecture)
Commit 2 (da66e17) body: "a property test checks that the result is always a shown id". P1 asserts a shown id only
`if (result !== null)`, and null is a correct result (rule 3; V6, V16, V17), as design 6.1 says ("the result is `null`
or a shown id"). Commit 1 (b907013) inserted "the retry flag now carries errorTargetId, takePendingRetry() hands over
... and isFocusLeftToRetry is exported" before the design's "takeRetryFocus and takeAnyRetryFocus do not read them",
so "them" now covers isFocusLeftToRetry, which takeRetryFocus calls (retry-button.tsx:81). Commit bodies are the
history; once merged they cannot be fixed.
Rule: A sentence the coder adds to a commit body is checked like a comment: every "always"/"every" against the test's
own assertion, and every pronoun of a dictated sentence re-read against what the insertion made its nearest antecedent.

### 2026-12-01: A "never quote" comment dropped the design's own exception, and a test header claimed an untested case (#255, judge_code round 1, architecture)
apps/web/lib/course-stage.ts:18-21 says the three errors "never quote ... the docker command or its output". The
restore mismatch at :109 quotes `stat`'s output twice (`recorded ${mode}, found ${shown}`); design item 9 (A1) allows
exactly that, "the found one only when it passed the octal check", and the comment left the exception out. Separately,
app/(app)/dashboard-retry-focus.test.tsx:25-26 says the file shows where focus lands "when a block or the root error
loads or fails again"; no test in it presses the root retry with an answer that fails again (RO5 stays in
dashboard-page.test.tsx).
Rule: When a comment paraphrases a design rule as "never X", copy the rule's exceptions too and grep the code for each
X it names; a test file's header lists only the cases its own tests run.

### 2026-12-02: An error class's why-comment generalised the design's `undefined` reason to every refused kind (#92, judge_code round 1, architecture)
`services/workspace/src/docker/spec-digest.ts:6` documents `SpecDigestValueError` as "hashing it anyway would make a
covered field invisible to the digest". Design K2 gives that reason for a serialiser that skips `undefined` only. The
class also refuses a `Date` (D7), whose JSON form (an ISO string) changes when the date changes, so the field stays
visible, and a bigint, which `JSON.stringify` refuses, so it cannot be "hashed anyway" at all. Separately,
`test/integration/recreate.int.test.ts:39-41` says an ensure "leaves it as it is otherwise" for a container that does
not differ; the ensure starts it (ADR-0002 item 5 as amended by #92: "starts it as it is otherwise"; I-reuse asserts
`started`).
Rule: A why-comment on a class or a function that handles several kinds states a reason that holds for every kind it
handles; check each one (here each D7 case and the kinds `kindOf` names) against the claim before committing. A
header that paraphrases an ADR rule keeps the ADR's verb.

### 2026-12-06: Deploy hides why a build or compose up failed (#313, judge_code round 1, operations)
`run.Runner` captures stdout and stderr of `compose build`, `build-workspace-image.sh` and `compose up --wait`, and
`CommandFailedError` keeps only the first stderr line. For compose that line is progress (measured: ` Image <name>
Building`, ` Image busybox:latest Pulling`), while the cause (`failed to solve: ...`, `container ... is unhealthy`)
is on the last lines; the build log is dropped and nothing is printed for the ~25 min of a first build. The way out
of 6.6 C1-C3 ("rerun") cannot work for a build that fails every time, and the operator cannot see why.
Rule: For a long child command whose failure the operator must diagnose, stream or keep its output (a log file whose
path the failure line prints) and quote its last error line, never its first stderr line; measure which line the
real tool prints the cause on.

### 2026-12-06: Runbook K10 dropped the check that ADR-0014 residual 14 cites (#313, judge_code round 1, operations)
Design 13 K10 has two parts: the public Caddy answers 000/404 for the app name, and `grep -rnE ':3080|127\.0\.0\.1:<WEB_PORT>' <public caddy config dir>` finds nothing. The runbook kept only the first, while the same diff made
residual 14 say "runbook K10 shows it does not serve web"; a host-networked public Caddy can proxy another name to
web's port. K11 also lost its expected answer and K7 its second half, under a preamble that says every check has one.
Rule: When a doc text cites a runbook check for a claim, open the check and confirm it tests that claim; carry every
part of an accepted K item from the design into the runbook or say where it went.

### 2026-12-06: deploy --restore-db re-implemented restore's dump check and lost its Docker-root floor (#313, judge_code round 1, architecture)
`scripts/vps/academyvps/deploy.py:136-141` `_check_dump` copies the `pg_restore --list` half of
`cli._check_dump_and_room` (cli.py:185-193) and drops the other half: the 2 GiB floor under DockerRootDir that #345
added because `<db>__restore` sits beside `<db>` while it runs (ADR-0014 item 8). `phase_b` (deploy.py:123-126)
checks Docker's root only when an image must be built, so `rollback --restore-db`, whose images are always kept, runs
the same `replace_database` as `restore` with no floor on the filesystem the live database and the host's other
services share. Separately, runbook part 2 step 6 says the refusal prints the `rollback --restore-db` command "for
each" dump; `guard.advice` (guard.py:63-70) prints it for the newest only.
Rule: When a new command runs an existing operation (here `restore_into`), reuse that operation's phase-B check
whole instead of copying the part you noticed; diff the copy against the original before keeping it. A runbook
sentence about printed output is checked against the function that prints it.

### 2026-12-06: Round-1 fix guarded one half of the shared check and left deploy's copies of restore's steps (#313, judge_code round 2, architecture)
`deploy.phase_c` runs `backup.check_dump_and_room` at C8 when db was not running in phase B (deploy.py:215-216): the
fresh-host `deploy main --restore-db` path the runbook (part 2 step 8) and restore's own hint send the operator to.
Deleting those two lines leaves the whole suite green, so the 2 GiB Docker-root floor that round 1 failed is again
unguarded on that path; the same holds for logging `build-workspace-image.sh` (deploy.py:182, the 25-minute build).
The C4 web stop (deploy.py:186-190) is a second copy of `cli._restore`'s stop loop (cli.py:195-202) writing the same
`Progress` fields; `deploy._require` copies `backup._require_success`; the Docker-root "not measured" branch exists
twice (backup.py:112-114, deploy.py:128-130). The failure line says "e.g. the last successful one: ... deploy main"
when no deploy ever succeeded (cli.py:249-254, runbook step 7), and deploy.py:199 prints "found 1" for one stopped db.
Rule: A fix that adds a branch ships a test that goes red when that branch is deleted, for every branch, not the one
the original finding named; and when one copied step is found, list every step the new command shares with the old
one and route each through one function before reporting the class closed.

### 2026-12-06: Round-2 mutants covered the named branches; the failure-output and seed branches stayed unguarded (#313, judge_code round 3, architecture)
The round-2 rule asked for a red test per branch. The 12 new mutants hit the lines round 2 named, but deleting any of
these still leaves the whole suite green: the database-state line of a failed deploy (cli.py:240-241, design 6.5,
runbook part 2 step 7), the guard's dump lines after a C8 refusal (deploy.py:209 or cli.py:239), the exit check of
`build-workspace-image.sh` (deploy.py:176, the failure then names the label read instead of the build and its log),
and both exit checks of the seed (seed.py:55, seed.py:75; without the second a failed seed exits 0 and prints
nothing). The deploy's B2 proxy check (deploy.py:92) is also never exercised by a deploy test.
Rule: Before reporting a mutant round done, list every `if`, `raise`, `require_success` and failure-line part in the
changed modules, delete each once against the whole suite, and add a test for every survivor that is not provably
equivalent; listing only the branches a judge named leaves the rest of the same class open.

### 2026-12-06: "holds only the data part for the cookie's milliseconds" stays green with no hold at all (#334, judge_code round 1, architecture)
`dashboard-page.test.tsx` "streams the shell at once and holds only the data part for the cookie's milliseconds"
checks the hold by racing the data part against one `setImmediate` after `advanceTimersByTimeAsync(2999)`, and checks
the release with an unbounded `await expect(data).resolves`. The data part reads the fixture through real fs calls,
which take longer than one `setImmediate`, so the race reports "tick" whether the data part is held or not. With
`await holdDashboardReadForE2e()` removed from `DashboardData` the test passed 5 of 5 runs. Design 6.2 asked for "not
settled after 2999 ms and settled after 1 more ms", which that mutant breaks; the implementation cannot see it.
Rule: A "not settled yet" assertion must be one that the unheld code fails: check a state only the hold creates (the
pending timer, a flag set past every real I/O) rather than a race against one event-loop tick, and run the
remove-the-guarded-thing mutant before calling the test a guard.

### 2026-12-06: Branch comments named one cause of a shared path, and a domain noun named a try's result (#348, judge_code round 1, architecture)
`apps/web/lib/check-run/result.ts:75` says a `check_results_pkey` duplicate means "Another writer stored this check's row
first". `tryCommit` serves both tries, and on the retry the design's F5 case (the first try's COMMIT applied, its answer
lost) meets this writer's own row. `finish.ts:102` says a zero-row UPDATE means "another writer finished the attempt
first, and its stored end stands"; design 2.2 and F24 name this writer's own earlier call, and the same branch also takes
a deleted attempt (F11) and a skipped running row (F21), where nothing "stands" and the guards throw. Separately,
`result.ts:107-136` names the `TryResult` variable `attempt`, the module's own domain noun (`run.attemptId`, the
attempts row): `switch (attempt.kind) { case "failed": // ... the attempt stays running` reads as a contradiction.
Rule: A comment on a branch that several design failure rows reach names every row (grep the design's F table for the
branch's condition), and a local variable never takes a domain noun of the same module for another thing.

### 2026-12-04: A config refusal row passed on another rule, and rule texts restated their regexes (#332, judge_code round 1, architecture)
`scripts/vps/test_config.py:40` refuses `ACADEMY_BACKUP_DIR=<tmp>/x/../backups` to guard the normalized-path rule,
but `x` never exists, so with `normpath(value) == value` deleted from `_normalized_absolute` the row stays green: the
lstat in `_check_location` refuses "does not exist" instead. No other row guards that clause, and #345's dump-path
check (`os.path.dirname(path) != backup_dir`) relies on it. The refusal rows assert only "refused", so the same holds
for the `REFUSED_KEYS` branch (a `SEED_PASSWORD` line is then refused as an unknown key). Separately, nine `Rule`s in
`config.py` type their regex twice, once for `_matches` and once in the message text, so a changed pattern leaves a
message that misinforms.
Rule: A refusal row asserts the message of the rule it is named for, and its input breaks that rule alone (every
other check, filesystem ones included, passes); before calling it done, delete the rule and watch the row go red. A
message that quotes a pattern is built from the same constant as the check.

### 2026-12-04: The round-1 refusal-row sweep left a row refused by another clause and a branch with no row (#332, judge_code round 2, architecture)
`scripts/vps/test_config.py:48` "privileged web port" writes `WEB_PORT=80`, which `_web_port`'s shape regex
`[1-9][0-9]{3,4}` already refuses, so with `FIRST_UNPRIVILEGED_PORT <=` deleted from `config.py:112` the row stays
green (1000-1023 are then accepted). The message is shared by both clauses, so asserting it exactly does not help.
The `key not in RULES` branch (`config.py:215`) has no row at all: deleted, the suite stays green, and an unknown
key then ends in a KeyError traceback, though the runbook promises "An unknown key is refused by name". The round-1
rule asked for exactly this sweep ("delete the rule and watch the row go red"); it was run for the named mutants only.
Rule: When a rule has several clauses, each clause gets a row whose input passes every other clause (for a bound,
the value just past it, e.g. 1023), and every `errors.append` branch has a row; run the delete-the-clause mutant for
each before reporting the sweep done.

### 2026-12-04: Equivalent mutants reported and left in place, and a guard that is red only by hanging (#332, judge_code round 3, architecture)
The round-3 sweep found `host != "localhost"` (`config.py:115`) unreachable, since ORIGIN_PATTERN needs a dot in the
host, and `path == directory or` (`config.py:166`) redundant, since `commonpath([p, p]) == p` for the realpaths it
gets; both were kept and handed to the reviewer instead of deleted. Mutant #99 (LOCK_NB dropped) makes
`test_a_second_acquire_is_refused_with_the_holder_line` block forever in flock: locally the suite never ends, in CI the
vps job is cancelled at 5 minutes with no failing assertion.
Rule: A clause the sweep proves dead is deleted in the same round (with a comment if the reason is not obvious), and
a test whose mutant blocks bounds itself (signal.alarm or a timeout) so the mutant fails with a named assertion.

### 2026-12-06: A docstring fixed in a follow-up commit, still false after the fix (#345, judge_code round 1, architecture)
Commit 721c147 shipped the `backup.py` module docstring "No function here wraps, replaces or swallows an exception",
false at that commit (`replace_database` catches `Exception` from the `<db>__old` drop). Commit af2b21b corrected it
to "only replace_database swallows one", which is still false: `dump`'s cleanup runs `os.unlink(partial)` under
`contextlib.suppress(OSError)` (backup.py:194). The 721c147 body also says `--timer` skips when "no db container
runs", but a stopped db container is refused with exit 1, timer or not (`cli._db_container`).
Rule: Before writing a module-level claim about every function ("no function ...", "only X ..."), grep the module for
`except`, `suppress` and `finally` and check each hit; a correction to an unpushed commit's own text is folded into
that commit, not added as a fixup, and the commit message is checked against the code branch by branch.

### 2026-12-06: A move commit left an import that only the moved function used (#342, judge_code round 1, architecture)
Commit 19c7c32 moved `readyLesson()` and `tree()` out of `recompute.int.test.ts` and called the move unchanged, but
kept `lessonWith` in the file's import from `@/test/progress-facts`; `readyLesson` was its only user, so the import
is dead from that commit on. Biome runs with `preset: "none"` and tsconfig has no `noUnusedLocals`, so lint and
typecheck stayed green and nobody saw it.
Rule: After moving code out of a file, grep every name the file still imports and delete each one with no use left,
in the same commit; do not rely on lint for unused imports in this repo.

### 2026-12-07: it.each names were design ids plus inputs, and a header "only" left out the normal end (#343, judge_code round 1, architecture)
`check-run-client.test.ts` names its rows `"U-cr-<block> row $row"` with the row's input only. Under that scheme
"U-cr-oversize row 2 64 bytes and LF" and "row 5 the worst legal line at the default cap" assert a parsed `end`, not an
oversize; "U-cr-inactivity row 4 ... then an end line" asserts `end service-stop`, not inactivity; "U-cr-rst row 3 FIN
after started" is no RST; "U-cr-end row 2 exit 1" and the U-cr-chunks rows name no outcome at all. A red row then does
not say what was expected. The neighbour `client.test.ts` names every case by its answer. Separately, the module
header (`check-run-client.ts:13-15`) says "only the inactivity timer below and the caller's signal end a check that runs
for minutes", while such a check normally ends by its end line, and also by a reset, a cut or a bad line.
Rule: A design id is a prefix, not a test name: every it.each template prints the behaviour asserted (outcome and
condition), true for each row under it; and an "only X ends Y" comment is checked against every settle path of Y.

### 2026-12-07: A concurrency test assumed which of two actions reaches a fake first (#377, tester round 1)
E4 started two resets back to back and settled `removals[0]` as the first one's. Both await `readCourseById` (disk), so
either can push first; the test timed out 3 of 20 runs alone and failed the full unit run at one commit. The fix waits
for the first push (`vi.waitFor(() => expect(removals).toHaveLength(1))`) before starting the second.
Rule: a test that runs two operations concurrently and indexes a shared fake array forces the order it relies on
(wait for the first to reach the fake before starting the second), and the coder runs every such test 20 times alone
before calling the commit done.

### 2026-12-07: An edited comment line was left with the old line's tail appended (#387, judge_code round 1, architecture)
client.ts:136 became a 138-character comment line: the edit replaced the middle of a three-line comment and joined
the next line's text onto it instead of rewrapping. biome does not wrap comments, so lint passed.
Rule: After editing a comment block, rewrap it to the 100-column width and run
`awk 'length>100' <file>` on every changed file before handing back.

### 2026-12-07: New record fields made the module header's list of field kinds false (#396, judge_code round 1, architecture)
`log.ts:6-10` says "every field is a closed string union, an id or a count". #396 added `hasStarted: boolean` and
`httpStatus: number` (an HTTP status, not a count) to the union, so the sentence is now false for two of the nine
fields. The design did not list the header among the changed or unchanged parts; the coder edited the union and FIELDS
right below it and did not reread it.
Rule: When a change adds a member to a set (fields, events, cases), grep the file's comments for every sentence that
enumerates that set's kinds ("every field is", "only", "each") and update each in the same change.

### 2026-12-09: A measured departure changed a pinned kind but not the comment naming it, and its cause was not traced (#367, judge_code round 1, architecture)
Departure 1 found that a mid-entry cut logs `kind StreamError`, and the test pins it, but capture.ts:211-212 still says
the kind tells "a cut archive (Error)". The test comment (capture.test.ts:852-853) gives the cause as "cut inside an
entry"; the real cause is that the entry was destroyed while the capture awaited its `open`, before the entry's
iterator (and its `error` listener) existed. Traced, the same window answers a Docker ECONNRESET as 502 tar instead of
503, which the departure note did not raise.
Rule: When a measurement departs from the design, grep every comment that states the old value and fix it, and trace
the mechanism to the line before writing it down: ask which other inputs reach the same branch.

### 2026-12-09: answerOf's doc says "only an error that left the extract is read as Docker's" (#367, judge_code round 2, architecture)
capture.ts:213. answerOf has two callers' worth of input: the settle block, and the pre-pipeline check at :418-419,
where `failure = archive.error()` is the archive stream's own error, read before `extract()` exists. An ECONNRESET there
goes through the errno branch (:221-225) and is answered as Docker's 503 (CA3 row 1, pinned by early-error[reset]). So
the "only" is false on a tested path; round 1 missed it too.
Rule: For every "only X" in a function's doc, list each call site's input to that function (here: each assignment to
`failure`) and check the sentence against all of them, not only the path the change is about.

### 2026-12-09: A test helper's comment gave a false reason for `async` (#432, judge_code round 1, architecture)
route.test.ts:230-233 says "Async, so the inject starts here even when the caller does not await it yet." Fastify's
`app.inject()` without a callback returns a light-my-request Chain that starts itself on the next tick (autoStart,
light-my-request 6.8.0 index.js:108-112); a scratch script showed a plain (non-async) wrapper, not awaited, reaching
the handler just as the async one does. The design dictated a plain `app.inject(...)`; the comment invented a cause,
and a reader would think dropping `async` makes the lock test's POST lazy.
Rule: A comment that explains why a keyword or construct is there states a cause you checked by removing it (or by
the library source); if removing it changes nothing, drop the construct or the comment.

### 2026-12-14: A branch comment explained a null path by one of the two outcomes that give it (#344, judge_code round 1, architecture)
transcript-capture.ts:103 says "Null: the workspace holds no session to keep". The client folds `no-sessions` and
`no-container` into null, and `no-container` means that only the volume exists (runtime.ts:201): the sessions live on
that volume, so the workspace can hold some that nobody read. The ADR and schema.ts of the same PR say that NULL does
not prove this.
Rule: A comment on a value that several outcomes fold into names each of them, or states only what holds for all; check
it against the schema or switch that does the folding.

### 2026-12-15: The h2 comment states one guard case as the only one, in the past tense of the old code (#473, judge_code round 1, architecture)
lesson-text.tsx:46-48 says "Focus is already on the button at that point, so moving it there announced nothing."
The guard (retry-button.tsx `isFocusLeftToRetry`) also lets the fail-again move run with focus on `body` or anywhere
inside the tab panel, and the comment two lines below says one Shift+Tab from the button lands on the panel, inside
the block. In those cases the old target would have moved focus to the button and announced it. "announced" also
describes code that no longer exists, so the reader of the new tree gets history instead of a reason. The design's
"(focusing the button, the old target, moved nothing)" was a rationale, not wording to copy.
Rule: A comment on a guarded move states only what holds in every case the guard allows (check each branch of the
guard), and gives the reason in the present tense against the current code, not as a story of the previous version.

### 2026-12-18: Exam screen ported by class name but not checked against proto.css rules for the same markup (#521, judge_code round 1, architecture)
Four drawn details of the exam screen did not reach the app. Option and review-option text is a bare
`span.min-w-0.wrap-anywhere`, not proto's `.choice-text`, so `.prose code, .choice-text code` (proto.css:977) gives
inline code no chip. The result block's StatusIcon carries `text-success` / `text-destructive`, but the Alert base
class `*:[svg]:text-current` (alert.tsx:10) outranks it, so the icons draw in foreground. The error summary lays its
entries out as a wrapping row, while the proto shot shows one per line (round 2: proto.css:348-352 lets them flow into
rows, so this one was the judge's reading, not a port mistake). The quiz-shots spec reached every focus state by pointer
clicks, so no shot could show the `[tabindex="-1"]:focus-visible` ring the proto shots show. Its full-page shots were
one viewport tall, so no review card was ever shot.
Rule: For every proto element you port, grep proto.css for each class on it and its children (`.choice-text`,
`.status-icon`, `.alert-links`) and check that the app sets the same properties. Check the computed colour of an icon
inside a vendored wrapper. Reach a focus state in a shot by keyboard when the design draws its ring, and make sure every
drawn state you claim to cover is actually visible in a shot.

### 2026-12-21: A drawn mark was tested by its classes, so a hollow dot passed (#521, tester round 3)
The "chosen" mark widened lucide's r=1 dot with a stroke of 7. Chromium and WebKit leave a hole in the middle of such a
circle, so the dot was a small ring. The unit test checked the class and the radii and stayed green.
Rule: draw a solid shape as a fill, never as a stroke wider than the shape. For a new drawn mark, render it in a real
browser next to the prototype and measure pixels before the commit; jsdom cannot see paint.

### 2026-12-15: A cut ADR amendment stayed cited in code, and a timeout comment summed caps it did not add (#462, judge_code round 1, architecture)
The coder cut the ADR-0002 amendment (design section 11's last cut) and moved its facts to ADR-0013 item 10, but
runtime.ts `removeCaptureHelper` still says "GC primitive (ADR-0002 item 8 as amended by #462)": no such amendment
exists, so the comment sends a reader to a text that is not there. In capture-vs-check.int.test.ts, SETTLE_CAP_MS's
doc says a red run's worst case "(PUT, the entered wait, the held caps and this)" stays under the 60 s test timeout,
while those caps add up to 30 + 15 + 1 + 5 + 20 = 71 s; it holds only for a PUT and an entered wait as measured.
Rule: After cutting or moving an ADR text, grep src/ and test/ for every citation of it (`rg 'ADR-000N item M as
amended by #<n>'`) and repoint each; a comment that claims a sum under a bound adds the actual constants.

### 2026-12-22: Test comment renamed the design's `wsHandler` to "the route's handler", which is false (#479, judge_code round 1, architecture)
Design section 4 says ws writes the 101 before `wsHandler` runs. drain.test.ts:338 says "before the route's handler
runs". The route declares both `handler` (the 404 for a plain GET, never run for an upgrade) and `wsHandler`, and
@fastify/websocket replaces `handler` with a wrapper that calls `wss.handleUpgrade`, which writes the 101 (index.js:194-198).
So under either reading of "the route's handler" the 101 is written during it, not before it.
Rule: When a comment names a callback of a library-wrapped route, use the property name the code uses (`wsHandler`), and
copy the design's identifier instead of paraphrasing it.

### 2026-12-22: The shared Sheet's comment kept a focus claim the coder had disproved one file over (#530, judge_code round 1, architecture)
`components/ui/sheet.tsx:13-14` says the close button is "last in DOM so Radix's auto-focus lands on the first
link". Radix FocusScope auto-focus runs `focusFirst(removeLinks(...))`, so it skips links and lands on the close
button wherever it sits. The coder found this and wrote it in `components/frame/menu-sheet.tsx:18-19`, which works
around it with `onOpenAutoFocus`, but left the false claim in the primitive. The primitive is the shared API #531
imports for its own Sheet, so a reader of `sheet.tsx` is told focus goes to a link and gets the close button.
Rule: When a library behaviour you measured contradicts a comment or design claim, fix every comment that states the
claim (grep the claim's words across the diff), above all in shared primitives another task imports.

### 2026-12-22: Public-repo trace acceptance named one of two trace artifacts (#468, judge_code, operations)
ADR-0008's rewritten bullet accepts the uploaded Playwright traces for a public repository but covers only `e2e-report`
("uploaded only on failure"). The `e2e-handover` job (ci.yml:657-664) uploads `apps/web/test-results` with the same
retain-on-failure traces (playwright.config.ts:120), the same per-run seed password and cookies, as `e2e-handover-report`
on `failure() || cancelled()`. A public reader gets that artifact too, and the ADR says nothing about it.
Rule: When an ADR accepts a risk for an artifact, grep the workflow for every upload of the same paths and cover each one.

### 2026-12-22: A new frame around shared components overflowed a row at 320 px (#531, found by the tester)
The step frame (p-4) and the practice box border took 34 px from the practice pane, and the shared check row's
`minmax(8rem,1fr)` title floor then pushed the status word 4 px past the row at 320 px. No unit test can see it
(jsdom has no layout); only the e2e AC1 guard did, and it sat in a skipped project.
Rule: when a change wraps existing components in new padding or borders, recompute the width budget of every
min-width or minmax floor inside them at the smallest supported width (320 px) and name the e2e test that guards it.
An e2e helper that waits on a browser scheduler (requestIdleCallback, rAF) always carries a timeout.

### 2026-12-22: OperationAbortedError doc names only one of the two places that set `subject` (#481, judge_code round 1, architecture)
services/workspace/src/errors.ts:219-221 says `subject` is the id "when the catch that rethrew it knew one". Two of the
places that set it are not catches: reconcile.ts:129 (`throwIfAborted(signal, "apply", container.containerId)` at the
loop head) and manager.ts:282 (`throwIfAborted(signal, "lock", due.id)` inside the lock task) pass the id directly, as
design 1 says ("checks made where the id is in scope pass it directly"). A reader who trusts the doc looks only at the
per-item catches and misses two sources of the abort line's id.
Rule: A doc comment that says where a field comes from lists every place that sets it; grep the constructor and
helper calls before writing "when X".

### 2026-12-22: A catch comment listed the failures it handles as two reset cases (#205, judge_code round 1, architecture)
The onRoute fix in apps/web/e2e/leak.spec.ts:170-172 says the catch is reached when the page went away "or the fetch
failed for good (a server action on a stale socket, or a GET whose one retry failed too)". The catch takes every
throw of route.fetch, response.text() and route.fulfill: a server action failing for any reason, and a GET failing
with no reset at all (refused connection, the fetch timeout), which is never retried. The helper above it is named
`isStaleSocketReset` and justified by "a GET failing that way was never served", but it matches every
ECONNRESET / socket hang up, including a reset after the server answered. Playwright 1.64.1 already has
`route.fetch({ maxRetries })`, which retries exactly ECONNRESET by error code, so the 13 hand-written lines and the
message-text match were not needed.
Rule: A catch comment names the calls whose throws reach it and gives examples as "such as", never a closed list
that only covers the case being fixed; before hand-writing a retry, check the library call's own options.

### 2026-12-23: Copied a design's library claim into a comment without checking it (#471, judge_code round 1, architecture)
step-row.tsx says a streamed mark is "React Flight's thenable, not a Promise"; the installed Flight client's chunk
inherits `Promise.prototype`, so it is `instanceof Promise`. The claim came from design 2.3 (see architect_mistakes.md).
Rule: Before writing a comment about a dependency's runtime behaviour, grep the installed package for it, even when the
design dictates the sentence.

### 2026-12-23: A route tracker cut the 120 s workspace start to route.fetch's 30 s default (#563, judge_code round 1, operations)
`trackPracticeActions` in e2e/practice-locked.spec.ts is registered before `page.goto`, so every server action of the
page goes through `await route.fetch()`, startEnvironment included. Route.fetch has a 30 s default timeout (Playwright
1.64.1 types.d.ts, interface Route, `timeout` "Defaults to 30000"), while the spec's own budget is the 120 s PUT
(`test.setTimeout(240_000)`, `waitUntilRunnable` with ENVIRONMENT_START_TIMEOUT_MS). A fresh user's start slower than
30 s on a loaded CI runner is aborted by the spec itself, the page shows a failed start, and the test fails 120 s later
at waitUntilRunnable with the real cause hidden in `unreadable`, which nothing prints at that point. The design text
dictated a bare `route.fetch()` and the existing `countCheckStateReads` has the same call, but there it only sees a
worker user's already running workspace.
Rule: A route that passes requests on with route.fetch sets `timeout` to the budget of the slowest request it can
see (or 0 under a test timeout); never inherit the 30 s default for a path that carries a workspace start.

### 2026-12-23: An unquoted `<pid> <start>` pair made a test guard unable to fail (#653)
stack-claim.test.sh passed `kill_child $pair` and `child_gone $pair` with `pair="<pid> <start>"`. The start time holds
spaces, so the function saw only its first word: `child_gone` always answered "gone" and T11's kill never killed. A
`# shellcheck disable=SC2086` line above each call hid it, and the suite was 14/14 green. The tester caught it because
mutation M8 did not turn T13 red.
Rule: never pass a multi-word value through word splitting into positional arguments; split it explicitly
(`"${pair%% *}" "${pair#* }"`). A new SC2086 disable needs a comment saying why the split is wanted, and the guard it
sits in must be shown red by a mutation before the hand-back.

### 2026-12-23: A timeout margin comment named a step the wait never waits for and left out the one it does (#673, judge_code round 2, architecture)
check-run.spec.ts:150-151 says the extra 5 s of STUB_OUTCOME_TIMEOUT_MS "cover response.text(), route.fulfill and the
abort". In answerNextStart (check-run-page.ts:505-520) every failure is pushed to `errors` before `await route.abort()`,
so the poll on `handled() + errors.length` ends before the abort starts; the abort is never on the wait's path. The
comment leaves out what the margin is really for, the round-1 finding itself: the poll's clock starts at the click's
return and route.fetch's 15 s starts only when the route handler reaches it, after the request is intercepted and its
body checked.
Rule: A comment that justifies a timeout margin lists the steps between the wait's start and the event it waits for,
traced in the code, and nothing that runs after that event.

### 2026-12-23: A margin comment stated an order between the click's return and the route handler that nothing enforces (#673, judge_code round 3, architecture)
bd20934's check-run.spec.ts:151-152 says the press reaching the route and its body check "run after this wait starts".
The wait starts when `runButton(page).click()` returns; Playwright 1.64.1's click waits only for initiated navigations
(types.d.ts:2318), and the start is a server action fetch issued inside the press (lib/check-bar/machine.ts:296), not a
navigation. The route handler runs when Playwright receives that request, so it can start before or after the click
returns. The margin arithmetic holds either way, but the sentence asserts an order the code does not have.
Rule: A comment that places two events in order names the call that orders them; if none does, it says "can".

### 2026-12-23: Two timeout comments list "the waits with no bound" but leave some out (#646, judge_code round 1, architecture)
Design 1.1f said to recount the unbounded calls against the final files and name any it missed. The coder added the
handover's two page.evaluate calls to HELD_TEST_TIMEOUT_MS (held-navigation.ts) but kept "In #309 these are goto and
the sidebar link's click, focus and F6", while #309 ends in expectFocusKept (held-refresh.ts), which makes eleven
locator.evaluate reads. Locator.evaluate's timeout is the wait for the locator and "Defaults to 0 - no timeout"
(Playwright docs, locator.evaluate). The same gap is in PREFETCH_CHECK_TIMEOUT_MS (request-watch.ts): its list for
home-links-prefetch.spec.ts names goto, the actions and the CDP touch events, not page.clock.install,
page.clock.fastForward or the CDP session's newCDPSession and detach. A list written as "these are" reads as complete;
an incomplete one tells the next reader that the rest is bounded.
Rule: Before writing a list of unbounded waits, walk every await of the test and its helpers (one level into
e2e helpers such as expectFocusKept and waitForHydration) and check each call's timeout default; name every one.

### 2026-12-24: N1's retry snapshot is consumed by whichever effect runs next, so the stale effect N1 targets eats it (#723, judge_code round 1, architecture)
Plan note N1 said: store the press snapshot at the retry answer and compare it "in the effect of the `loaded` render".
use-attempt-history.ts:128-129 reads and nulls `retryAnswerBaselinesRef` on every effect run, whatever `statusKind`
is. N1 exists because a view commit's passive effect can still be pending when the retry's promise resolves: in
react-dom 19.3.1 only sync-lane commits flush passive effects at the end of commit (`pendingEffectsLanes & 3`,
react-dom-client.development.js:20016); others flush in a scheduler task or at the start of the next render
(`flushPendingEffects()` in performWorkOnRootViaSchedulerTask :20653 and performSyncWorkOnRoot :20677). That pending
effect has `statusKind === "error"` in its closure, runs before the `loaded` render's effect, takes the snapshot,
updates the baseline refs and reads nothing (error). The `loaded` effect then sees no snapshot and no new record, so the
AC66 follow-up read is lost in exactly the window N1 was meant to close. act/jsdom flushes effects inside act, which is
why no test sees it. The comments at :102-104 and :131 ("compared by the effect of the render that shows it") describe
the prescribed behaviour, not the built one.
Rule: When a fix exists to survive React's effect ordering, write down which effect runs first in the window it
targets (read the installed react-dom's commit and flush code) and make every other effect run leave the shared ref
untouched; a ref meant for one render's effect is read and cleared only under that render's condition.
### 2026-12-23: A Python test change was verified with unittest only (#574)
test_config.py called `self.write_config(**{key: None})` to drop one key per subtest. unittest was green, but the CI
`vps` job also runs `mypy --strict` over scripts/vps, and `write_config` has typed keyword parameters (`extra_lines`,
`line_end`) besides `**overrides`, so a `**dict[str, None]` fails with two arg-type errors.
Rule: before handing back a change under scripts/vps, run the vps job's mypy line from .github/workflows/ci.yml, not
only unittest; pass overrides as explicit keywords instead of unpacking a dict built at runtime.

### 2026-12-24: Deleting components made two surviving comments false, one of them reworded in the same diff (#793, judge_code round 1, architecture)
lib/course/line-text.ts:3-5 was narrowed from "the course, module and lesson lines" to the course line, but kept the
reason "Playwright's loader cannot load a component module: it resolves `next/link`". That reason belonged to
lesson-line.tsx, which the diff deletes; course-line.tsx and what it imports (icon-note, status-icon, ui/progress) import
no `next/link`. components/course/course-line.tsx:22-23 still calls its bar "the only exposed progressbar of a course",
while the new LeadCard draws an exposed "Прогресс курса" and "Прогресс проекта" bar.
Rule: when a diff deletes or adds a component, reread the comment of every file that served it or its sibling, and check
each "because" and each "only" against the code that is left, not only the nouns that changed.
