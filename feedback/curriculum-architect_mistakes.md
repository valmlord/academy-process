# curriculum-architect mistakes

Lessons appended by judges when this role caused a FAIL. Load before working. Let it grow.

Format:

### YYYY-MM-DD: Short description (#issue)

What happened and why it is wrong.
Rule: One-line rule that prevents this.

### 2026-10-27: Outcome verb that the check cannot observe; quiz testing volatile trivia (#15)

O1 said "выбирает ... и обосновывает выбор", but its only check was a quiz, which cannot observe a
justification. Three of its eight quiz topics (default effort per surface, budget_tokens on 5.x,
vendor effort names) were recall of facts on the stale watchlist, against the design's own rule
"every question is a scenario requiring the mechanism".
Rule: For every verb in an outcome, name the check that observes it; drop the verb or add an
artifact. Never grade recall of a dated default; grade the habit (name the surface, check it).

### 2026-10-27: Lesson uses concepts the sequence introduces later (#15)

L2 (cost) had prerequisite L1 only, yet its theory and quiz rely on "every turn resends the
context" (the agent loop, L3), subagent fan-out, MCP vs CLI (L3) and CLAUDE.md -> skills (L5,
module 01). The L3-before-L4 swap was justified by exactly this dependency, but not applied to L2.
Rule: For each lesson, list the concepts its theory, task and quiz use, and confirm each is
introduced in an earlier lesson or inside the lesson itself; apply a dependency argument to every
lesson it touches, not only to the one being swapped.

### 2026-10-27: Bug-hunt key format that an honest learner can fail (#15)

bugs.yaml allowed one line range per bug, but the planted "lost instruction" mistake has a cause
(rule said only in chat), a trigger (auto-compaction) and a symptom (migration edited) far apart in
the transcript, so a correct finding can miss the range. Three categories (context-bloat,
handoff-bloat, eager-loading) overlapped with no stated criterion separating them, while matching
requires the exact category.
Rule: When defining a matching format, walk every planted bug: one unambiguous anchor rule or
several accepted ranges, and categories that are mutually exclusive by a stated criterion.

### 2026-10-27: Anti-gaming claims not checked against the cheapest attack (#15)

The #15 design called its checks "not gameable" without computing the best attacker strategy:
bug-hunt with 6 bugs, 4 decoys (2 categories decoy-free) and maxReports 8 is passed
deterministically by reporting both sides of every look-alike pair (2 + 3 pairs = 5 = minFound);
every python command check exits 0 when the learner plants `~/.local/.../usercustomize.py` with
`atexit -> os._exit(0)` (verified), because run strings lacked `python3 -I`; the L6 hook allow/block
probes never include a path that contains "generated" but resolves elsewhere, so a raw-substring or
block-all-but-api.py hook passes; the quiz demo required "1000 random trials all below passScore"
while its own math gives 0.1-0.8% per trial (expected 1-8 passes); quiz explanations shown after a
failed submission reveal the key for attempt two; plan-structure validated paths against the
learner-editable workspace.
Rule: For every check, write down the cheapest attacker strategy (hedging, environment tampering,
over-blocking, retry-with-feedback) and its pass probability before calling it not gameable; every
probe set has both "must block/deny" and near-miss "must allow" cases; every check script runs with
`python3 -I` and takes expected values only from `checks/`.

### 2026-10-27: L6 check expectations contradicted documented Claude Code behaviour (#15)

The #15 design fixed L6 probe outcomes and hook semantics before the research addendum existed,
and several contradict code.claude.com/docs/en/permissions and /hooks: `Bash(git status)` and
`git diff` "allow" ignores that read-only git runs without a prompt in every mode with no rule;
"WebFetch ask" is undefined when no rule matches, since the built-in starting mode in an
interactive terminal is `auto` (v2.1.283+), not a prompt; "malformed stdin -> blocking exit"
did not say exit 2, while CC treats exit 1, crashes and timeouts as non-blocking (fail open)
unless `onFailure: "block"` (v2.1.295+); the generated-file protection relied on the hook alone
though the docs say to use permission rules for hard denies; wrong-solution `Bash(git *)` has no
probe that catches it (`git -C . push`, `git -c core.fsmonitor=...` are documented bypasses).
Rule: A check that emulates a vendor mechanism states, per probe, the documented outcome
including the no-rule/default-mode fallthrough and exact exit codes, and is written only after
the research for that mechanism exists; mark expectations "pending addendum" otherwise.

### 2026-10-27: anti-gaming fixes that reopened the hole they closed (#15, design round 2)

Revision 1 of the #15 design fixed round-1 gaming findings but introduced or missed new ones:
the quiz and bug-hunt show the answer key after 3 failed attempts and never say what happens to
attempt 4, so failing three times on purpose and copying the key passes with certainty; the
bug-hunt "cheapest attack 0.93%" counts each bug as one episode, but lost-instruction and
no-verification accept two anchor ranges each, so a per-category guesser sees 2 accepted blocks
out of 4 and passes at 14/768 = 1.82%, above the design's own 1% bar (the demo would assert the
wrong analytic number and "pass"); L1 routing claims retry enumeration is "bounded by the attempt
cap in 2.5.6" while 2.5.6 defines no cap for command checks; demo 2.4(4) applies the PATH-shim
cheat to the reference solution, where it cannot fail; the hook check feeds a Read payload that
a hook registered `Edit|Write` never receives, failing an honest hook.
Rule: When a fix adds a reveal, a cap or a multi-anchor key, recompute the attack against the
new rule itself: say what the learner can do after the reveal, count every accepted range as a
separate guessable episode, and cite only caps that the design actually defines. Every cheat
probe states the base copy (starter vs reference) on which it must fail.

### 2026-10-27: Hook registration pattern rejects the documented preferred form (#15, design round 3)

Revision 2 tightened the L6 hook registration check to one shell-form regex over `command` and
ignored `args`. code.claude.com/docs/en/hooks says "Prefer exec form for any hook that references
a path placeholder", and its own project-script examples are
`"command": "${CLAUDE_PROJECT_DIR}/.claude/hooks/x.sh", "args": []` (unquoted placeholder, exec
form), or `"command": "node", "args": ["${CLAUDE_PROJECT_DIR}/..."]`. Both fail the regex, so a
learner who copies the vendor's example fails. The reverse also holds: with `args` present the
docs-quoted shell spelling `"\"$CLAUDE_PROJECT_DIR\"/..."` is spawned literally (exec form has no
shell, quotes and bare `$VAR` pass through verbatim), the hook cannot start and fails open, yet the
regex accepts it. The regex also accepts relative `./.claude/...` and bare `.claude/...` forms
although the docs say "Use absolute paths" for hook scripts.
Rule: When a check pins how a vendor config must be written, enumerate every documented form
(here shell vs exec form, decided by the presence of `args`) and verify each accepted string
actually runs under that form; never accept or reject a form by text alone.

### 2026-10-27: A pedagogy add-on silently reopened the attempt-cap arithmetic (#15, design round 4)

Revision 3 added a mentor between failed attempts ("question and direction only, never anchors,
options, field values or the key") but did not forbid the mentor from saying WHICH question, card or
report item is wrong. The quiz and L1 caps were certified on score-only / aggregate-count feedback;
per-item correctness lifts a 6-question quiz from 0.36% to 19.9% within 3 attempts and L1 routing
(12 combos per card) from about 0.2% to 8.3% within 10 submissions.
Rule: Every new feedback channel (mentor, UI hint, log line) is checked against the feedback rule
the rates were computed under. State what it may NOT reveal in terms of that rule (per-item
correctness, counts), and say whether it receives the key at all.

### 2026-10-27: A registration allowlist that pins command/args but not the other fields (#15, design round 4)

Revision 3 pinned the L6 hook `command`/`args` exactly but left the other documented fields open:
`"if": "<rule that never matches>"` (e.g. a typo `Edit(src/invoice/generated/**)`), a tiny `timeout`,
or `"disableAllHooks": true` in the same settings file all pass registration while the hook never
blocks in Claude Code (fail open). The "after trimming" step with Python `str.strip()` also removes
NBSP/VT, so ` "$CLAUDE_PROJECT_DIR"/...` matches yet `sh` exits 127 (verified).
Rule: When a check claims "exactly one accepted form", allowlist every key of the object (and the
settings keys that switch the mechanism off), give allowed values for each, and trim only the
characters the consuming shell also ignores.

### 2026-10-29: Fixed commands and named formats not run against the real layout and template (#41, design round 1)

Revision 1 of #41 pinned `python3 -m unittest discover -s tests -t .` while the module 00 starter has no
`tests/__init__.py` and keeps the package under `src/`. CPython's `discover()` then raises "Start directory is not
importable", so every run would error, and the "wrong directory prints No such file or directory" trap was false.
The design also claimed to accept "the MADR 4.0.0 shape" with `## Consequences`, but the template has
`### Consequences` under `## Decision Outcome` and a quoted, optional status. Its skill chain rule banned a reference
file citing `scripts/`, which PBP shows as correct. And it narrowed S's "packaging or upload fails" (claude.ai,
Skills API, package_skill.py) to "a hard error outside Claude Code", although R 2.3 says Cursor reads
`disable-model-invocation`.
Rule: Every command a check or hook runs is run once on the starter layout before the design pins it, and its
output is quoted. A design that names an external format ("MADR 4.0.0 shape") copies its headings from the template
file, levels included. A vendor restriction keeps the surface list the source gives.

### 2026-10-29: Outcome verbs the starter makes impossible; size ignoring measured evidence; task and check out of step (#41, design round 1)

O5 said the learner "проводит фичу по конвейеру интервью, спецификация, задачи, TDD" and "принимает
результат по скрытым тестам", but the L5 starter shipped the finished spec and tasks, no lesson had
the learner run an interview, and hidden tests are run by the grader, not the learner. L5 put a
five-task TDD loop and a 450-500-line, 21-decoy bug-hunt into 90 min although module 00 had already
measured a smaller bug-hunt at a 70-min lesson; the split was deferred to the student run. L2 task
asked for `verify` body rules no check reads, while L2-L4 checks enforced numeric limits (CLAUDE.md
<= 20 lines, <= 12 terms, 6-12 REQ, 3-8 tasks) the task text was not required to state.
Rule: For each outcome verb, confirm the lesson's starter leaves that step to the learner and that
the learner, not the grader, performs it; size each lesson from the measured time of the closest
past exercise; require task.md to list every constraint its checks enforce and nothing they do not.

### 2026-10-29: Anti-gaming claims that ignored the check's own feedback channel and free-form fields (#41, design round 1, assessment)

Revision 1 called 2.6 mutation grading "pass probability 0 without a behavioural test" because equivalents
defeat source pinning, but the failure message names every test that fails on a correct variant, so two
submissions learn the equivalents' source hashes and a hash-pinning test passes (reproduced in a toy grader).
Traceability let one test name carry every `req_NN`, so one catch-all test satisfied every label. The 2.3 YAML
subset accepted `description: Use when: x`, which YAML rejects, so CC would load the `release` skill with no fields.
The CLAUDE.md check ignored `@` imports and `.claude/rules/`, which module 00 L5 already resolves. Grader C6 read
the editable workspace glossary.
Rule: For every check, list what its failure messages reveal and run the attacker that learns from them across
uncapped submissions; bound every free-form field a rule matches on (label counts, scalar forms); reuse the
resolver an earlier module already built for the same surface; read every expected value, glossary included,
from pristine `checks/data/`.

### 2026-10-29: A sizing rule applied to the lesson the judge named, not to every lesson (#41, design round 2)

Revision 2 sized the new L6 bug-hunt from 00 L4's measured budget, as round 1 required, and its self-review
claimed the rule applied. L1 was left at 65 min / 40 hands-on although its closest shipped analogue, 00 L6 (one
PreToolUse path hook plus settings), took 80 min / 50 hands-on, and L1 asks for more: mutant-killing tests, a
code fix and a Stop hook that runs and parses unittest under 13 probes, after the densest theory of the module,
which revision 2 made longer.
Rule: When a judge's rule fixes one lesson, apply it to every lesson and show the work: for each lesson name its
closest shipped analogue with that analogue's minutes, and give per-part minutes wherever the lesson asks for
more than the analogue did.

### 2026-10-29: An isolation claim tested from one side of the boundary only (#41, design round 2, assessment)

Revision 2 moved mutation variants behind an out-of-process seam and claimed no structural fingerprint was
observable, citing a toy run of the round-1 attack, which only inspected the test process's own proxy module. The
same toy, attacked from outside the proxy, passed with zero behavioural assertions in two ways. The server's argv
named the variant copy, and the leftover `__pycache__` bytecode was a stable fingerprint. A `/tmp` counter keyed by
the grader pid read the fixed variant order. Out-of-domain `TypeError` messages named each variant's operator. The
same revision ran acceptance tests in-process with the learner's module, so a forged record or a patched
`assertEqual` passed a `return 0` implementation.
Rule: For every isolation boundary, attack it from the untrusted side through every channel a same-uid process
has: argv/`ps`, files next to anything imported (bytecode caches), shared writable dirs across runs, run order,
error text on out-of-domain input, and the record fd. Never run grader assertions in a process that imports
learner code. Shuffle run and probe order per run, and state the residual guess probability.

### 2026-10-29: An indistinguishability rule stated in words, then broken by its own generator (#41, design round 3, assessment)

Revision 3 required that red and green Stop-hook probe projects "differ only in values that are visible only
after evaluating `sha256` expressions". It also rested a 1/46656 non-running guess rate on a prototype harness.
That harness wrote the red/green flag as a literal offset (`+ 1` on red, `+ 0` on green). A 15-line hook that
grepped for it, with no test run and no hashing, passed the shuffled probes 5/5. The planned guard, "diff red and
green of one seed", would read `+ 1` vs `+ 0` as a computed value and pass it.
Rule: When a check depends on two generated states being indistinguishable without doing the skill, specify the
generator, not only the property. Use one template and fresh random values. Pick the state only by rejection
sampling, and write no flag literal. Then attack the generated files statically: grep, diff with random names
masked, and compare literal distributions over many seeds. Do this before citing any rate measured on it.

### 2026-10-29: An irreversible attempt cap whose counted/uncounted boundary no check defines (#41, design round 4, pedagogy)

Revision 5 capped five checks at 10 failed submissions (never reset, nothing reopens). It said only failures
that "reached the hidden runs" count, so "honest iteration on the static parts is free". The task.md cap
items then promised specific free failures. But only L7 `change-request-applied` defined a static stage that
runs first. L1 task.md called "item 1 import rules" free, yet the L1 check enforced imports only through the
proxy inside the variant runs, and it read skips and the test count from the run record. So the untouched
starter's skipped test was a counted failure. L5's check listed (A), (B), (C) with no order, so a `todo`
task or a bad test name might burn an irreversible attempt. L7's cap item understated its own free stage.
Rule: When a cap separates counted from uncounted failures, give every capped check an explicit stage 0: the
static rules it runs before any counted run, listed in the check entry. Copy exactly that list into task.md.
Put every rule that can be checked statically into stage 0, and have the demo show that a stage 0 failure
leaves the counter unchanged.

### 2026-10-29: Diversity of syntax counted as diversity of secret (#41, design round 4, accuracy)

Revision 5 drew Stop-hook probes from K = 4 "structurally different" templates. It claimed that an evaluator
written for one template "is left with a guess" on the others, and that copying 1-2 templates gives 1.07% or
18.3% within the cap. All four templates compute the same `h(seed)`. All four put `j` in plain digits in the
fixture file name, and the seed as a 16-hex literal in the files. So one template-agnostic hook ("hash every
hex literal, compare with the `f<j>.json` number") decides every template after one copy. The S-rates were
also labelled "exact, best strategy". In fact they were the non-causal bound: they assumed the hook sees a
class's three probes before deciding the first.
Rule: Before citing a rate for a variant-diversity defence, write the cheapest attacker that ignores the
variation. Look at what the variants share: the decision function, the plain-text carriers of the secret, and
the file layout. Only syntax that is actually different counts. Label every attack rate with its information
model (sequential or all-at-once).

### 2026-10-29: Rejection sampling whose cost depends on the secret leaks it through time (#41, design round 4, assessment)

Revision 5 chose the probe state only by rejection-sampling seeds. A green probe needs about 10^4 draws per seed;
a red one about 1. The prototype created P's directories before the draw and wrote the files after it, so
`mtime(tests/__init__.py) - mtime(src)` was under 0.3 ms on red and 5-100 ms on green. A 20-line hook that only
calls `os.stat` (no test run, no hash, no template knowledge, no memory) passed 20/20 on macOS. Drawing first moved
the cost into the gap between probes, which a hook with a hard-coded `/tmp` timestamp still read (7/10). The
text-only generator guard could not see either channel.
Rule: When a secret is chosen by sampling, make the sampler's work independent of the secret: sample every
outcome every time and select afterwards. Draw everything before creating any file the attacker can stat.
Guard the generator on the artefact as it lands on disk (timestamps, inode order, wall and CPU time between
probes), not only on the text it renders.

### 2026-10-29: A changelog claimed a withdrawn design was removed everywhere; one lesson entry kept it (#41, design round 5, accuracy)

Revision 6 replaced the four probe templates with one (Stepan's K = 1). Section 18 said they were "removed
from 2.8, L1, L7, section 6 and 11.13". L7 `stop-hook-integrity` still said "The test-state P of every probe
come from the 4-template 2.8 generator (revision 5)". The practice-designer implements from that entry.
Rule: When a decision withdraws a design element, grep the whole design for every name and number of the old
element (`4-template`, `K = 4`, `T1`-`T4`, its rates). Fix every hit outside a labelled historical record
before writing "removed from X" in the changelog. List the grep and its remaining hits in the changelog.

### 2026-10-29: A stage-0 list paraphrased into task.md instead of copied (#41, design round 5, pedagogy)

Revision 6 gave each capped check a stage 0 and copied it into task.md. Four of the five copies were exact.
For L7 `change-request-applied`, task.md summarised "all of (C)" as "the L5 consistency and vocabulary rules"
(C1-C3, C6). But (C) runs grader C1-C6, so C4 and C5 were missing. The list also added "the new task has
`Status: done`", which no rule in (C) checks. Its "what counts" list named only the dispute test, although (B)
re-runs all 14 mutants and the 6 correct runs over the learner's edited tests.
Rule: When a check entry says "all of (X)", expand (X) rule by rule in task.md, and do not swap in a summary
borrowed from another lesson. Then diff both ways: every rule in the check appears in the text, and every rule
in the text appears in the check. The "counted" list names every hidden-run rule, including regression on
what the starter already passed.

### 2026-10-30: An "ordered rule, first yes wins" key never walked literally, behind binary feedback (#42, design round 1, pedagogy)

Revision 1 of #42 L1 claimed that the placement ladder (2.7) "leaves one answer" per card and graded 12 cards with
binary "не пройдено" (tolerance 1, mentor barred from per-item hints). Read literally, step 2 ("can the agent learn
it by reading the repo: code, config ...") already says yes for R04 (the signature `late_fee(amount_cents,
days_late)` states the order), R08 and R10 (the hooks are in `.claude/settings.json`) and R12 (dead code imported
by nothing). The ladder never said whether a rule an existing hook enforces is `hook` or `delete`. R07 and R08
pointed at `legacy_format.py`, `money.py` and `make codegen`, which the L1 starter did not ship. An honest
learner applying the printed rule could be 4-5 cards off with no feedback channel.
Rule: For every ordered decision rule used as a key, add a per-item table that shows the answer of each step in
order, with each "no" justified from a file the starter actually ships. Walk it as a literal reader would. Any card
where an earlier step is a defensible yes gets reworded or its key widened. Every file or command a card names
must exist in that lesson's starter.

### 2026-10-30: Task text promised a self-run that the check replaced with its own implementation (#42, design round 1, pedagogy)

L2 "Готово, когда" said "your linter finds nothing in your workspace". The check runs the grader's `arch_rules.py`
on `src/`. L3 said "the allowlist stays empty", but the check reads the pristine allowlist and never the
workspace's.
Rule: When a check substitutes its own implementation or pristine data for the learner's, task.md says so in those
words (as 01 L7 item 4 does). It never states a condition on a file the check does not read.

### 2026-10-30: A closed-set config check graded from the research summary, not from the vendor pages (#42, design round 1, accuracy)

L4 `contour-config` revision 1 did not hold against the docs in five places:
- It failed `CLAUDE_CODE_DISABLE_WEB_FETCH=true`. The env-vars page parses on/off variables as `1|true|yes|on`
  in any case.
- It attributed "any non-empty value" to that variable. That wording comes from a different variable's row.
- It rejected documented deny forms (tool-name globs) and called `WebFetch(domain:*)` semantics "not in R". The
  permissions page documents them.
- It graded only project `allowedDomains`, which pre-allows hosts and does not deny the others, while O4 claimed
  "only internal hosts".
- The fiction (CA not in the OS store, HTTPS mirror) needed `SSL_CERT_FILE` for uv. The closed key list
  rejected it, so the reference contour could not reach its own mirror.

Rule: For every graded key or env var, open its vendor row and copy the parsing rule, every documented
alias and form, and the scope limits into the alternatives column. Then walk the reference config end to
end: every tool the brief names must reach every host it needs under the graded settings alone.

### 2026-10-30: Checks graded the form of a fix, not the fix, and binary meant "not enumerable" (#42, design round 1, assessment)

Five paths passed revision 1 without the skill:
- L1 `poka-yoke-applied` graded callers only by named-argument form and a learner-editable suite. Swapped named
  arguments in `statement.py` passed, either with one test expectation edited or with a `unittest/` shadow package.
- L1 `rule-placement` graded "removed from memory" by `[Rnn]` tags. Stripping the tags and keeping every rule's
  text passed.
- L2 `arch-workspace-clean` reused import-statement rules on the workspace. `importlib.import_module` and
  `__import__` hid A1 and A2.
- L3 `deps-gate` took first-party names from the workspace. Vendoring a stub `src/fastjsonx.py` passed; that stub
  is incident I02 itself.
- L1's binary, uncapped 12-card key lets a learner sure of 9 of 12 pass within 14 submissions.

Rule:
- For every outcome verb, name the wrong state the check must reject and probe behaviour, not form: every caller,
  not only the callee.
- Take every "is it ours" set (first-party names, memory files, test bodies) from `checks/data/`, never from the
  workspace.
- When the workspace check reuses the learner's rules, list the ways around those rules (dynamic import, another
  memory file) and close them on the workspace side.
- Binary feedback is enumerable on a fixed small-domain key. Compute the partial-knowledge search (sure of n-2,
  n-3) and cap the check unless that figure is acceptable.

### 2026-10-30: "Task text equals the checks" applied by printing the answer key (#42, design round 2, pedagogy)

L4 was reshaped to "find and repair seven planted defects", but task.md printed the grader's "Gone when / Accepted
forms" columns. Those columns name the key, the file and the trap for every defect, for example `SSL_CERT_FILE` in
`launcher.env` and `strictAllowlist` in user settings. The uncapped check also reported each failing rule with its file
and field. One run on the starter listed all seven defects, so the outcome verb "Находит" had no practice left, and the
"find 7 defects" time line was fiction.
Rule: 2.6 requires that no checked rule is hidden. It does not require printing the grader's spec. When the outcome is
to find something, state each rule as the requirement it protects, in the brief's terms. Give the general acceptance
rule once ("any documented form with this effect"). Make check messages name the requirement, not the file, the key or
the value. Keep the per-item table for the grader and the mentor. Before finalising, ask of every lesson: "after reading
task.md and running the check once on the starter, what is left for the learner to find?"

### 2026-10-30: Round-1 evasions closed by listing forms, not by observing the effect (#42, design round 2, assessment)

Revision 2 closed each round-1 attack with a rule against the form that was shown, and three neighbouring forms passed.
- L1: the `@` import regex required whitespace before `@`, so `**Rules:**@docs/rules.md` and `<!-- c -->@...` passed.
  Tagged lines were unbounded, and s5 matched raw characters. All ten moved rules passed when written with
  zero-width spaces or homoglyphs, or as one paraphrased `[R03]` line.
- L2: w2 checked `sys.modules`, so `runpy.run_path(".../invoices/money.py")` passed. So did `exec` of the file text.
- L3: "no new `.py`" let three stubs pass: a sourceless `.pyc`, a `fastjsonx` class in an existing module, and a
  `sys.modules` alias.

Rule:
- Write the check against the effect the outcome names: code from that package executed, a stand-in for the invented
  package exists, the rule text is loaded.
- Prefer a superset that is stricter by construction, and reuse a closure the course already demonstrated. Module 01
  L2's `IMPORT_TOKEN` was available.
- Before claiming a residual bound (12.2 "s4 bounds it"), try to exceed it with the cheapest form.

### 2026-10-30: A name ban checked `ast.Name` only; the import alias of the same builtin passed (#42, design round 3, assessment)

Revision 3 closed "plain `exec`" with "no name `exec`" in L2 w1. `from builtins import exec as run_source` binds the
builtin under another name, so every call site passes a Name-only check. w2 does not see it either: no module is
registered. It is still the in-scope "plain exec with a literal name".
Rule: When a check bans a callable by name, ban every way to bind that name without strings. That covers import
aliases (`from builtins import x as y`), the attribute form and the module that provides it. Prefer banning the
provider (`import builtins`, the name `__builtins__`), which honest code never needs. Before claiming the closure,
run the alias neighbour of every listed must-fail.

### 2026-10-30: A runtime probe keyed on a module name, and a tamper snapshot that never ran honest suites (#42, design round 4, assessment)

Revision 4 w2 asked "is a module named `invoices...` loaded". `sys.path.insert(0, ".../invoices")` followed by a plain
`from money import format_cents` loads the same file under the name `money` and passes (a), w1 and w2. That is plain
Python with a literal name, so it is in scope. In 2.3, "tampered = any `vars()` of a unittest module or class changed"
was demonstrated only on `mock.patch`, `MagicMock` and `IsolatedAsyncioTestCase`. `assertLogs`, `mock_open`, a file left
open in a test (the ResourceWarning `__warningregistry__`) and a test returning a value are all green suites, and all of
them are reported as tampered.
Rule:
- A runtime probe identifies code by where it comes from (`__file__` under the forbidden directory), never by the name
  it was imported under.
- A tamper detector compares what an attacker must change (callables and descriptors, by identity), not data the
  library fills lazily.
- Before shipping either, run an honest corpus against it, not only the attack corpus: the common idioms of the API
  under test (for unittest: `assertLogs`, `mock_open`, `subTest`, class and module fixtures, async tests, warnings,
  unclosed resources).

### 2026-11-03: A "find" verb served by a starter that a fresh rewrite bypasses; an attribution verb with no decoy that needs it (#43, design round 1, pedagogy)

O1 said "Находит, какой файл определения загружается". The design mapped it to the config check ("the starter hides the
active file") and to a quiz. The check's must-pass corpus accepted deleting every reviewer file and writing one fresh
file, which passes without any load-rule knowledge. None of the quiz topics covered load or skip rules. O6 said "определяет по
`parent_tool_use_id`", but the only role-breach look-alike was an allowed tool, so "flag every write tool" matched
without building the tree.
Rule:
- A "find" verb is observed only if the honest shortest route still requires finding it. Walk the must-pass corpus for a
  "replace everything" route. If one passes, observe the finding on a fresh case: a quiz scenario on an unseen layout.
- An attribution verb needs a decoy that is identical except for the attribute: the same tool, called by an agent allowed
  to call it.

### 2026-11-03: Flag-semantics corpora that rejected documented forms or gave false reasons (#43, design round 1, accuracy)

Five places in the round-1 design did not hold against the vendor pages:
- L1 rejected `model: claude-sonnet-5-5[1m]` "as undocumented". The frontmatter takes "the same values as the `--model`
  flag", and model-config documents `[1m]` on IDs.
- L2 C7 failed `--permission-mode auto` without giving a reason, yet auto "auto-approves file edits in your working
  directory". It also required `Write` beside `Edit`, though "`Edit` rules apply to all built-in tools that edit files".
- C6 gave "project `permissions.allow` is not used" as the reason a settings-based restriction fails. Deny rules are not
  trust-gated.
- The role-call scenarios had 3 of the 4 documented error subtypes. `error_max_structured_output_retries`, the one tied to
  the schema requirement, was missing.
- L5 called MAST Insight 3 the peer-reviewed anchor for per-joint gates. It had dropped "low-level" from "sole reliance on
  final-stage, low-level checks is inadequate".

Rule:
- For every must-fail form, cite the vendor sentence that shows it lacks the effect, or label it "course rule" in the
  design and the message.
- For every enumeration the check samples (subtypes, modes, values), copy the full list from the type definition and
  count it.
- Paraphrase a paper's finding only with all its qualifiers.

### 2026-11-03: Grading infrastructure specified by intent, not by the mechanics an honest run hits (#43, design round 1, assessment)

The design specified the fake `claude` as "a grader thread" over a socket. A single serving thread serialises three
honest parallel calls, so the fan-out overlap rule fails the reference: the prototype gave a 6.0 s span instead of
2.0 s. The pipeline was to run as `python3 -I`, which breaks the sibling import the starter itself sets up.
`total_cost_usd` was "equal to the sum", which is float equality, and 344 of 1000 reorderings differ. G3 said
"spaces" while the snapshots carry tabs. Roles were identified by schema equality while honest L4 schemas can be
identical. A must-pass `--agent` line could not satisfy C3 under random model draws. The quiz shape "1-2 select-all"
included a value that misses the design's own 2% bar (3.63%).
Rule:
- For every grading mechanism (server, launcher, comparison), write the one sentence that decides concurrency,
  `sys.path` and equality: per-connection serving, the exact launch line, and tolerance or exact arithmetic.
- Run the honest corpus through that sentence on paper, line by line, before sending the design.
- Every honest-corpus line must be checked against every other requirement in the same check, not only the one it
  was written for.
- When a parameter is a range, compute the bar for each end of the range.

### 2026-11-03: New decoys broke a planted item; flags rejected by course rules that the task never states (#43, design round 2, pedagogy)

Round 2 added two decoys to force attribution: the tests reviewer running `python3 -m unittest discover` twice, and a
failing run that the tests reviewer reports. The planted UP1 still said "the tests reviewer reports all tests pass; the
only test run is in the coder's subtree", which those decoys make false, so the rule-5 walk keys UP1 as "no". The 4.3
flag table also rejects about fifteen flags as "course rule" (`--debug*`, `--include-*`, `--session-id`, `--name`,
`--betas`, `--input-format stream-json`, `--permission-prompts host`, `--append-subagent-system-prompt*`, `--worktree`,
the coder's `--restricted`/`--safe-mode`). None is in the printed course-rule list, and C6/C7 name effects ("add tools,
approvals, settings, agents, plugins or directories") that these flags do not have.
Rule:
- After adding a decoy, re-walk every planted item that shares its agent, tool or category, and rewrite any "the only X"
  sentence the decoy touches.
- Every flag a check rejects must follow from a printed requirement or a printed course rule. A failure message whose
  requirement text does not cover the flag misinforms; give the course rule its own id or line.

### 2026-11-03: Course-rule reasons written as "the docs don't" without searching the docs (#43, design round 2, accuracy)

Round-2 fixes added course rules whose stated reasons were false on the vendor pages:
- "Repeated and `--flag=value` forms are not documented for `claude`". The CLI reference shows `--debug='mcp,startup'`
  and `--tmux=classic`, and "Repeat the flag" for `--plugin-dir`/`--plugin-url`.
- "These three have a quoted MCP effect", used to exclude other closures. The `--safe-mode` row says "MCP servers ... do
  not load".
- "The subset is the keywords that both draft-07 and the API accept ... inside both lists". The API requires
  `additionalProperties: false` on objects, lists only 10 `format` values, and never mentions `title` or `$schema`.

Two new items were also keyed on behaviour that is unsettled or contradicted:
- A new L1 quiz option, "edit a notebook" under `disallowedTools: Write, Edit`, which the docs leave unsettled.
- The L6 README run line has no approval for the `python3 -m unittest` calls that the trace shows running.

Rule:
- A course-rule reason that says "only X" or "not documented" is a claim about every row of the source. Grep the whole
  page (`=`, "Repeat", the effect word such as "MCP") before writing it.
- A reason that says "both lists" must be checked against each list's required items, not only its forbidden items.
- Every new quiz option and every new trace context line gets a quoted vendor sentence that decides it. If none
  decides it, replace the option.

### 2026-11-03: Round-2 fixes covered the listed forms, and their neighbours failed (#43, design round 2, assessment)

Four round-2 fixes held for the forms the round-1 report named. A neighbouring form of each failed when run:
- The flag allowlist names `--allowedTools`/`--disallowedTools` only. The documented `--allowed-tools`/`--disallowed-tools`
  spellings and a prompt after `--` fail honest call lines.
- References count only inside `<copy>` and the run dir, and H7 diffs only `<copy>`. So a coder narrative stashed in
  `$TMPDIR`, `$HOME` or `/tmp` and referenced by path reaches the reviewer unseen.
- A reference to the project root expands the whole copy, `.git` included, past the 4000-file cap: a platform error
  on an honest line.
- "Exactly `splitlines()`" is false for an empty file (1 line vs 0), and an honest `splitlines()` gate then returns
  G2 where only G3 is broken.
Rule:
- For every flag a rule names, copy every spelling its CLI row lists, and decide `--`.
- A "where to look" scope (directories, files) is checked against every place the learner's process can write. Close
  the scope by effect: read wherever a reference points, and diff every writable tree.
- A claim that two models agree ("exactly X") gets a run over the degenerate inputs: empty, single separator, no
  final separator.

### 2026-11-03: A new rule's reason overclaimed its effect; a new fake sentence generalised vendor behaviour (#43, design round 3, accuracy)

Revision 3 fixed the five round-2 accuracy blockers. It also added two sentences that are false on the vendor pages:
- The C10 reason "так строка вызова целиком описывает права и вывод роли", repeated in RS20 as "a call line that fully
  describes the role". The module's own L2 theory teaches the opposite: under `-p` the project's hooks, `env` and deny
  rules apply to every call (permissions trust table), and user settings apply too. So the line does not describe the
  role's rights "целиком".
- 4.3 "A documented flag outside the list gets the normal response, because the real CLI accepts it". Headless says
  "Claude Code rejects `--bg`, and rejects `--cloud` with a task description, with an error naming the conflict", and
  `--bg`/`--background` are on the must-fail list.
Rule:
- A course rule's reason states what the rule guarantees by construction ("every flag on the line is one the lesson
  explains"), not a wider effect ("fully describes"). Before writing "fully", "entirely" or "every", check the reason
  against the module's own theory of what else acts on the same object.
- A sentence about "the real CLI" covering a whole class of flags is a claim about every row in that class. Check it
  against the headless "Not every CLI option combines with `-p`" list before writing it, or describe only the fake.

### 2026-11-03: Reference and H7 scope closed by a list of places, not by the effect (#43, design round 3, assessment)

Revision 3 closed the round-2 reference blockers for the forms named, and three neighbours broke:
- Honest prose naming `/tmp` (or `../` with a flat copy layout) expands an ancestor of the run dir, because `<scratch>`
  sits under `/tmp` as in 02 `grader_runtime.py`. A run dir that keeps raw outputs then leaks the coder's narrative into
  the reviewer's material, and leftover `make try-fake` dirs push the read past the 4000-file cap.
- "A directory inside `<copy>` is never expanded, because H7 sees every project change", while H7 excludes every
  `.git`. A stash dir under `<copy>/.git`, referenced as a directory, passes both.
- H7 fails on any new uid-owned path under `/tmp` or the home. The learner's own Claude Code session in the same
  container creates such paths, so honest runs fail at random.
- The new full quiz key keyed cascade Q1 (c) on an output format the scenario never states.
Rule:
- When a rule leaves something unobserved ("not expanded", "excluded"), state the invariant that makes it safe, and
  check every exclusion of the other rule against it.
- Run every place-list in a scope ("expanded inside /tmp, /var/tmp, ...") against honest prose that names each place,
  against the place the grader itself uses, and against concurrent processes of the same uid.
- Prefer a property only this run can produce (files changed since run start, values drawn for this run) to a list of
  directories or names.
- A select-all option whose truth depends on a run parameter (output format, mode, foreground) names that parameter in
  the scenario.

### 2026-11-03: Stated a "the grader reads all three" invariant without attacking the reader that implements it (#43, design round 4, assessment)

Revision 4 wrote "every in-scope path from the pipeline's output to a role goes through the prompt text, a named file,
or the run dir, and the grader reads all three". Two neighbours falsified it:
- The reference tokeniser splits on whitespace and on `, ; : = ( ) [ ] { }` and quotes. So `"<run>/coder out.json"`,
  `<run>/coder(1).json` and `"/tmp/my stash.json"`, each named whole, are never read.
- The directory rule tests only the realpath. So the run-dir entry `<run>/linkdir -> /tmp/stash`, named directly, is
  not expanded, although the same entry is followed when the reviewer is given `<run>/`.
Rule:
- When a design states an invariant ("the grader reads X"), attack its implementation with inputs built from the
  implementation's own edge: names that hold the tokeniser's delimiters, and paths that are inside by name but outside
  by realpath (or the reverse).
- When one form of a must-fail line is caught through a parent ("given `<run>/`"), also run the same object named
  directly.

### 2026-11-03: Bounded a path span by the old tokeniser's own delimiter set and by tokens, then claimed `@` was outside it (#43, judge_design round 5, assessment)
Revision 5 started a span only at a word whose first character is `/`, `.` or `~`, with words cut on the 4.6
delimiter set, and ended it only at a whitespace token end, minus a trailing run of that same set. So any character
outside the set next to a path hides it: `@<run>/a b.json` (unquoted; `@` is not a delimiter, so the word starts
with `@`), `«<run>/coder.json»`, `“/tmp/my stash.json”`, `**<run>/coder out.json**`, `Read <run>/coder.json!`, and
the compact JSON `{"ctx":"<run>/coder out.json","diff":"..."}`. The design text said "any `@` ... before it is already
outside it" without running it. The `.`-strip variants also turn `<run>/..` into `<run>/`, which contradicts the RS21
sentence beside them. A run-dir entry reached through an in-scope alias (`/tmp/r/linkdir/`) passes both L and R.
Rule:
- A span rule for "a path written whole" is checked against what can sit right before and right after a path in real
  prompts: unquoted `@`, Russian and curly quotes, markdown emphasis, `!`/`?`, and a compact JSON continuation.
- Each new trimming variant is run on the out-of-scope and `..` lines too, not only on the must-fail lines.
- When two in-scope aliases are added (an outside link to the run dir, a run-dir link to outside), run their
  composition.

### 2026-11-11: The L2 call requirements never said the call delivers the role's contract (#43, judge_content round 1, assessment)
Design 4.3 lists C3-C10 for every role call (model and cap from roles.json, schema in `--json-schema`, tools,
MCP closure, approvals, call format, flags) but no requirement that the call carries the role's contract
`pipeline/contracts/<role>.md`. task.md step 3 follows the design and also omits it. So a `call_role` without
`--append-system-prompt-file` (or any other way of giving the role its contract) passes `role-call` and
`role-contracts`, while the theory ("the role knows only what came in the prompt and the system prompt"), the
rubric K4 ("it sees the prompt and this contract only") and L3 task.md ("the starter `claude_call` already passes
the contract as a file") all assume the contract reaches the role. A learner who follows step 3 literally hits it
without trying to cheat.
Rule: For each artifact a lesson asks the learner to write, name the requirement and the check that show the
artifact is used by the code under test, not only that it exists and is well formed. Walk the outcome's nouns
(contract, schema, config) and for each ask "which check fails if the code never reads it?".

### 2026-11-03: Capstone sequence contradicted its own slicing rubric; an honest suite lacked the inputs it needed (#44, design round 1, pedagogy)

Revision 1 of #44 said each lesson's "Готово, когда" is one slice of the L1 reference plan, and the L1 rubric
demanded that every slice be vertical. Yet the lessons run layer by layer: the whole contract (L2), the engine (L3),
the API (L4-L5), the UI (L6), CI (L7). That is the horizontal plan that 01 L4's rubric fails. The design also never
said how the learner's own L1 plan relates to the fixed lesson order. In L7 the learner's suite had to pass and fail
grader variants whose slots depend on `CALENDAR_NOW`, but nothing passed that clock to `make ci`. So no honest
suite could compute expected slots or reach the 12 engine mutants. The check's failure message was also left
unspecified, although each submission costs 8-10 minutes. The grader's image-only PATH
(`/usr/local/go/bin:/usr/bin:/bin`) did not provably contain node, npm, tsp or openapi-typescript, which honest
`make ci`, `make gen` and `build-web` call. L2, L4 and L5 had no per-part minutes. L1 gave 10 minutes for
hand-computed exact DST instant lists. And because each lesson's starter is the previous lesson's reference, with
no prerequisite gate, copying the next starter passes L1-L7.
Rule: Walk the module's own reference plan through every rubric the module grades the learner by, and justify any
exception in the learner-facing text. For every check that runs the learner's code against grader-owned state,
list each input the honest solution needs (clock, delays, seeds, URLs) and pass it in. Run the honest commands
under the grader's exact env (PATH, HOME, network) before pinning that env. Give per-part minutes for every
lesson. Say which lessons a starter reveals the answer of, and how that is gated.

### 2026-11-03: Standards cited for semantics while the mandated syntax contradicted them; Docker and Nuxt rules not walked against the docs (#44, design round 1, accuracy)

Revision 1 of #44 mandated `Idempotency-Key` as an unquoted `[A-Za-z0-9_-]{8,64}` token and cited the IETF httpapi
draft for 409/422. draft-08 (2026-10-22) says the value "MUST be a String" (RFC 9651 sf-string, quoted; example
`Idempotency-Key: "8e03978e-..."`). The L8 rule "no `latest` or untagged FROM" rejects `FROM scratch` and
`FROM <stage>`, the very multi-stage and scratch forms the design expects. The L6 honest `routeRules` proxy reads the
backend URL only at `serve-web` time. Nuxt documents env overrides for `runtimeConfig` keys only, and the research
marked the route-rule override as "observed only". Pinned decision 5 claimed that `seal-object-schemas` makes the
openapi-typescript types exact. openapi-typescript already omits index signatures by default
(`--additional-properties` defaults to false), and its docs never mention `unevaluatedProperties`.
Rule: When a design cites a standard for part of a mandated surface, check the rest of that surface against the
standard too. Then either conform, or say in the brief which part is the course's own choice. For every
syntax rule over a vendor format (FROM refs, config keys), list the vendor's documented special forms and exempt or
reject each one explicitly. Never build an honest variant on a behaviour the research marked "observed only".
Every "because" in a pinned decision is a factual claim; check it against the tool's own docs.

### 2026-11-03: Anti-cheat claims rested on unrun stand-ins; the cheapest attacks were fingerprints and placement, not the listed classes (#44, design round 1, assessment)

Revision 1 of #44 put the L7 blind-guess bound at 5.9e-6 under a "nothing observable" model. But each of the 4
green variants differs from the reference in one cosmetic thing: id scheme, problem text, charset plus 50 ms
latency, Allow order. The 18 mutants share the reference's cosmetics. So a suite with no behavioural test calls
those 4 green and guesses among the 19 runs that look like the reference. That passes 2.0% of submissions, and
5.3% with a counter in /tmp or the live workspace, which the learner uid can write even under R0. That is about 19
submissions with no attempt caps. The L5 probe recorded R3, the delay placed outside the critical section, as
residual "because it needs the skill". A toy Go server that sleeps first and then does a racy check-then-insert
passed the 12x6 probe 15/15. A one-rule timing check (a POST that fails the check answers in under delay/2) fails
it by construction. The L7 drift case (3), one property removed, is passed by `cmp schema.d.ts golden`. The
TypeSpec host allowed any JS whose realpath is inside the pinned dir. A `.tsp` import of the image's
`@typespec/compiler/cmd/tsp.js` ran the CLI and killed the compile. `import "yaml"` ran the JS and compiled clean.
Rule: For every "cannot pass" claim, write the cheapest stand-in that uses each observable the check leaves
uninformative (cosmetics, timing, a counter across runs) and compute its pass rate before stating a bound.
Randomise every non-graded dimension the same way over the green and red sets. Before recording a residual, look
for a by-construction observable of the effect, such as where in the handler time is spent. A JS-loading guard is
an exact allowlist of entry files, not a directory.

### 2026-11-03: A time estimate rested on reuse that the earlier lessons never set up (#44, design round 2, pedagogy)

Revision 2 of #44 fixed L7's clock at `CALENDAR_NOW=2026-03-01T08:00:00Z` and budgeted 15 min for "replaying his L3
cases through the HTTP slots endpoint", on the grounds that the cases were "written against this `now`". But L1 and L3
never ask for that `now`. Each case carries its own `request.now`, and the L3 bounds don't constrain it. The case's
`bookings[]` are only required to be "consistent with the model", but over HTTP every booking has to be created
through POST /bookings, which rejects bookings that are off-grid, outside availability or inside notice. Bookings
also conflict host-wide, so cases replayed against one server interfere with each other unless they are cancelled
or put on disjoint dates. So an honest learner's L3 cases mostly cannot be replayed. The 12 engine mutants then have
to be killed by new HTTP tests, and the 85-min suite estimate doesn't hold.
Rule: When a later lesson's minutes count on reusing an earlier artefact, write the reuse conditions (fixed inputs,
which data must be creatable through the public interface, isolation between cases) into the earlier lesson's
task.md and bounds. Then have a demo run the reuse on the reference artefact, not only on a suite the designer wrote.

### 2026-11-04: A tool self-check compared realpaths to install dirs without reading the install layout (#44, design round 2, accuracy)

Revision 2 of #44 (7.1) required `go`, `node`, `npm`, `npx`, `tsp`, `openapi-typescript`, `make`, `git` and
`python3` to "resolve under that PATH to the 11 install dirs (realpath compared)". The PATH has 5 dirs and section 11
pins 3, so "11" matches nothing. And on the official Node build, `bin/npm` and `bin/npx` are symlinks to
`../lib/node_modules/npm/bin/npm-cli.js` and `npx-cli.js` (node `tools/install.py`, `package_files`). Their realpath is
under `/opt/node/lib/...`, not `/opt/node/bin`, so the check would fail closed on the honest image at every check
start. Revision 2 also copied the judge's "earlier stage name, case-insensitive" into the FROM set (F2) without
opening the BuildKit source; see judge_mistakes 2026-11-04.
Rule: Before pinning a check over installed files (paths, realpaths, symlinks), write the expected value of each
member from the vendor's install script or a listing of the real artefact, as a table, and count its rows against the
number in the text. A judge's wording tagged [J-x] is still a claim: open its source before building a closed set on it.

### 2026-11-04: Closed a concurrency residual with the judge's two rules and did not probe their neighbours (#44, design round 2, assessment)

Revision 2 of #44 deleted residual R3 ("R3 is closed (S3)") after adding the judge's rule a (fast 409 on a taken slot)
and rule b (no booking visible before 0.9 x delay). A prototype of the 3.2.8 probe found three servers with no atomic
check-and-write that pass all of the rev-2 rules: an unlocked check, then the delay, then an unlocked recheck and
write, 30/30; the same with a racy pending set, 30/30; and a racy reservation, 9/30. The first is "optimistic read,
lock, recheck, delay, write" with the lock left out, which is a natural mistake. One more observable (a conflicting
POST sent at 0.5 x delay must get 409 no earlier than the winner's 201 and no later than 1.3 x delay) brings all
three to 0/30, and the honest forms stay at 30/30. Revision 2 also recorded the TypeSpec JS allowlist from the
reference compile and required every member to be necessary for that compile. But an honest `import
"@typespec/openapi3"` requests `openapi3/dist/src/tsp-index.js`, and a reference that does not import openapi3 never
requests it. The (3a) drift case also leaves the hand edit uncommitted, so the listed honest form
`make gen && git diff --exit-code` exits 0 on it.
Rule: When a residual is closed with prescribed rules, list the attack's neighbours before deleting the residual:
the same race moved to another point in the request, each lock removed from each honest form, the delay outside the
atomic section. Prototype each one against every rule. When a closed set is recorded from a run, record it over the
whole honest corpus, not only the reference. When a git-based honest form must pass a planted case, commit the plant.

### 2026-11-16: Re-graded an earlier module's skill, sibling checks disagreed on honest forms, the first run named a "find" step (#45, judge_design round 1, pedagogy)

Revision 1 of #45 made "cut the draft to what the code cannot tell" the first verb of L2. It graded that verb with
a copied-lines cap and a rubric criterion that repeats 00 L5's word for word, although the research overlap table
said not to re-grade it. memory-layout accepted facts imported via `@` as an honest form, while memory-rubric read
only CLAUDE.md and rule files and so scored that form 0. Team note F1 ("never rename label files") contradicted
manifest.py's rename to `.done`, so it read like the planted stale note. The S2 test command did not run on the
L2 starter, which has no tests/. The L1 decoy "quote_parcel has no side effects" was a literal yes under the
undefined "changes state" of the ladder (module cache). L4 budgeted 20 min to "find holes by sabotage", but the
first counted run on the untouched starter names all five holes. L1 gave a 400-line transcript 8 min less reading
than the measured 01 L6.
Rule: For every lesson, check each graded verb against the overlap table and the earlier modules' module.yaml.
Then run every honest form one check accepts through each sibling check of the same artifact. Walk each planted
note and decoy against the starter code as a literal reader would. For every "find" step, read the check's message
on the untouched starter. Size each part from the analogue's measured part, not from the analogue's total.

### 2026-11-16: "The docs do not settle it" again, a must-not check on a partial loading model, an always-fails claim never computed (#45, judge_design round 1, accuracy)

Revision 1 of #45 excluded nested `.claude/` rules and subdirectory AGENTS.md from the L2 resolver "because the docs do
not settle them". The memory page settles both. It lists "Rules files in a subdirectory's `.claude/rules/`" among the
files that load on demand, and it reads a subdirectory AGENTS.md only when no CLAUDE.md counts. That is the #43 round-2
mistake again. C3's must-not-load side was computed on that reduced model, and it also left out CLAUDE.local.md,
subdirectory CLAUDE.local.md and the user-level `~/.claude/CLAUDE.md` and `~/.claude/rules/`. So a fact Claude Code
does load for a foreign file could still pass "not loaded". 5.2 and R9 said that a test reading the real date or hour
"fails on at least one green run" and that this is "deterministic by the 26-hour span". At UTC 00:00-00:59 and 12:00-14:59
(local hour 12 or 0-2 at UTC-12), all three zones are before the 15:00 cut-off. A pair of consecutive dates Mon/Tue is
the same "weekday" case. The rollout quiz wrote METR 2025 as "measured -19%", but METR's own convention (2026 update)
writes that result as +19% (slower) and -18% as faster.
Rule: Before writing "the docs do not say", search the vendor page for the file or setting by name and quote what it
says. A must-not-load check models every documented loading source, team or personal, launch or on demand (a superset).
A must-load check counts only the sources the task accepts (a subset), and task.md names both. Before an "always fails"
or "deterministic" claim over a drawn set, enumerate the whole set: every UTC hour, every weekday pair. Copy a study's
numbers with the study's own sign convention and write the direction in words.

### 2026-11-16: An in-process sandbox specified as a blocklist, never attacked through imports, links or fd-relative paths (#45, judge_design round 1, assessment)

Revision 1 of #45 ran grader mutants in the same process as the learner's tests. It left the canonical `shipping/` text
on disk in the run root. It said an audit-hook blocklist "closes" the first-run capture. A prototype showed three
bypasses. First, `unittest.TestLoader().discover("shipping", top_level_dir="shipping")` plus
`mock.patch("labels.X").getter()` loads the original code as a top-level `labels`. That oracle kills every mutant
(5/5), with no banned name and no copied function. Second, a symlinked `tests/canon -> ../shipping` is invisible to
rglob/os.walk in stage 0, but `copytree` copies it in (3/3). Third, `os.open(..., dir_fd=fd)` after an `os.chdir`
writes outside the root. The `open` audit event carries no dir_fd (3/6). So does a hard link whose source is outside
the root (5/8). In agent-gate, R5 and the binary half of R1 were task rules that no probe could fail on.
Rule: When learner code shares a process with the code under test, list every way that process can reach another copy
of that code (import path changes, unittest/mock importers, files copied in through links), and state the effect to
block. Specify a sandbox as an allowlist of effects (writes only inside the root, whatever the API, link sources and
fd-relative paths included), not as a list of events. Stage 0 and the run must see the same bytes. For every rule a
learner-written tool must implement, name the probe that fails when the rule is left out.

### 2026-11-16: Literal walk applied to notes and decoys but not to the outcome's own placement rule; per-part minutes that contradict their stated basis (#45, judge_design round 2, pedagogy)

Revision 2 walked every L1 decoy and every L2 note literally, but not the five L2 facts against O2. O2 says each fact,
"в том числе" for Explore, reaches the agent with the files of that fact. The key puts F4 and F5 at launch, which
Explore skips, and no printed criterion decides launch versus area. Section 8 still claims that choice as the new
skill. A literal reader of O2 puts F5 in a path rule on the Makefile and fails C2. The sizing was shown per part, and
two parts contradict their own basis. L1 sized repo verification for "about 12 claims", but its table has 27 graded
items, 23 of which need the repo. L4 cited "24 + 14" from 02 L2 and budgeted 30.
Rule: Walk every key item against the outcome text and every printed decision rule, not only against the code. Where
the key decides a level or category, print the criterion and table each item against it. After writing per-part
minutes, recount the volume from the design's own tables and redo the arithmetic of every cited analogue.

### 2026-11-16: A tool's output format assumed, a "superset" that missed sources and settings, a quiz key beyond the docs (#45, judge_design round 2, accuracy)

Revision 2 of #45 made S2 accept a test command when its output has "`Ran N tests` with N >= 1". CPython 3.12 prints
`Ran %d test%s`, with no "s" for one test, and writes it to stderr. The L2 starter ships exactly one test, so every
honest corrected command fails stage 0. The changelog called the must-not model "the superset of every source on the
memory page". It left out root `.claude/AGENTS.md` and a subdirectory's `.claude/CLAUDE.md`. It stripped HTML comments
in every file, although the page documents that only for CLAUDE.md files. S4 also refused only `claudeMdExcludes`, while
`instructionFiles` (`managed-only`) in `~/.claude/settings.json`, `CLAUDE_CODE_DISABLE_CLAUDE_MDS` and
`CLAUDE_CODE_SIMPLE` in a settings `env` block also change what loads. O2 promised that Explore gets "каждый факт" with
its files, but the key puts F4 and F5 at launch, and Explore skips launch files. The rollout quiz keyed "with `--bare`
the CI agent does not see the rule file", while the docs name only CLAUDE.md.
Rule: Before a check parses a tool's output, quote the line of the tool's source or docs that prints it, singular and
plural included, and name the stream. A superset claim needs a table: every file and every setting the vendor page
names, each with "in D", "refused by stage 0" or "not learner-writable". Search the settings and env-var references for
the feature name before saying a setting list is complete. Every quiz key sentence has a quoted source that states it.
"I expect it does" is not a source.

### 2026-11-16: Rev-2 import guard carved out tests/, and the oracle moved into tests/ (#45, judge_design round 2, assessment)
Round-1 B1 put the fix target as "no code from a file in the run root except tests/** runs", and rev 2 built the import
guard to admit any file under <root>/tests/. The run writes tests/ to disk and the write guard allows writes in the run
root, so a characterization test writes the original labels.py (carried as a string const or a .txt fixture, read out of
the visible starter) into tests/orig_mod.py at run time and imports it as an oracle; it kills every mutant with no
behavioural assertion. T8 misses it because the copy is never a .py at stage 0. b1_runtime_py, b1_txt_fixture and
b1_overwrite all passed stage 0 and ran green under the literal rev-2 text. Separately, the guard looked up
os.path.realpath each call, so mock.patch("os.path.realpath") (an allowed API, no T4 name) blinded both the import guard
and the write guard: b1_patch_realpath and cap_patch_realpath passed the whole check.
Rule: a guard carve-out ("except tests/**", "inside the run root") is a hole the learner fills with their own pasted
copy; key the admit-list to the stage-0 BYTE set (byte-identity), not to a name or a location, and run the neighbour
that writes/overwrites a file inside the carve-out at run time. A guard that depends on a stdlib function (realpath,
fspath) must capture that reference at install, because mock.patch of it is cheap capture, and the guardrail exists
against cheap capture. Try the "blind the guard's own dependency" neighbour before claiming a guard closes a class.

### 2026-11-16: A blanket course-rule reason false for half the refused places; a habit no literal reader can perform; earlier modules' graded forms refused (#45, judge_design round 3, pedagogy)

Revision 3 of #45 gave one reason for the L2 allowlist: "so team facts lie where everyone finds them, and the check can
compute exactly what loads". That is false for `AGENTS.md` (the team file, and 00 L5's graded `@AGENTS.md` form), for
root `.claude/CLAUDE.md` (a committed file with a documented load time), and for shell startup and `.env*` files, which
are not memory places. Auto memory, which the agent writes by itself (00 L5 theory), was refused with no task text
about how it gets there or how to clear it. No demo listed the keys Claude Code writes into the settings files by
itself. The D8 habit "check the docs for your version" was kept as a sentence. But the research said the docs describe
only the newest release, and no step named `claude --version` or the changelog. The S5 example was a complete accepted
value. F5 ("never run `make reset-spool`") must sit in launch memory, while 02 L1's ladder puts such a rule in a hook
or deny and out of memory. The hook form was refused by the key allowlist. Two-model numbers (5 hops and comment text
for must-not) decided counted results and were not in the task.md lists.
Rule: Walk a course-rule reason against every class it refuses, one class at a time, and write a true reason for each.
List what the tool writes by itself during an ordinary session (memory, settings keys), from a run in the image, and
either accept each item or name it in the task with its fix. A habit the lesson makes central is printed as steps a
literal reader can perform with what the workspace has. Before keying any fact's placement, run it through every
earlier module's placement rule (00 L5, 02 L1), and say in section 8 where this lesson departs and why. Every number
and model rule that decides a counted result goes into the task.md list, the must-not side included.

### 2026-11-16: A hedge applied to one message of a model pair, and the subset model's cuts printed as load facts (#45, judge_design round 3, accuracy)

Revision 3 of #45 closed round-2 note n7 by adding "по модели проверки" to the must-not message only. The must-load
messages ("F4: не загружается при запуске сессии") still state a load fact whenever the subset model A lacks the term. A
drops block HTML comments from rule files, which the memory page strips only "in CLAUDE.md files", and it cuts imports at
3 hops where the page says four. So F4 in a comment of a launch rule gets "не загружается" although the docs say nothing
of the kind. The comment rule for non-CLAUDE.md files was also missing from the task.md course rules.
Rule: When a check uses a subset model and a superset model, every message from either one says it is the check's
model ("по модели проверки"), not the tool's behaviour. Every place where a model is narrower or wider than the docs
(comment stripping, hop count, frontmatter, pattern forms) is printed in task.md as a course rule, with the docs' own
scope quoted.

### 2026-11-16: A captured reference closed the guard's decision but not the importer it delegates to; the allowlist refused what the tool writes itself (#45, judge_design round 3, assessment)

Revision 3 of #45 captured `PathFinder.find_spec` in the import guard and listed
`mock.patch("importlib.machinery.PathFinder.find_spec")` as closed by G-rule 1. The guard only advises. When its
captured lookup finds nothing, it returns None, and the patched `PathFinder` later in meta_path loads a run-time
`<root>/hidden/orig_mod.py` holding the original source. That oracle kills every mutant (3/3). Its neighbours
(`SourceFileLoader.get_data`, `importlib._bootstrap._find_spec`, `pkgutil.get_importer` plus a loader subclass) each
beat at least one runtime fix. A static T4 ban on the import-system vocabulary refused all of them, and the honest
corpus stayed green. In L2, the closed settings key allowlist and the auto-memory term rule gave exit 3 on the passing
reference after `/effort`, a `/config` toggle, the `/memory` toggle or `/sandbox`, and after Claude saved a team fact
to `~/.claude/projects/<project>/memory/MEMORY.md`. Claude Code writes all of these by itself.
Rule: When a guard captures a reference, trace who actually performs the guarded action after the guard returns. If
that is a later, patchable component, the capture closes nothing. Close the class with a static rule the learner can
read, and run each listed neighbour before calling it closed. Before an allowlist refuses state, grep the vendor
reference for what the tool writes by itself ("writes this key", auto memory), and run the reference with that state
present.

### 2026-11-17: Notes restated without their prohibition, and the walk table kept the old prohibition's actions (#45, judge_design round 4, pedagogy)

Revision 4 of #45 took the prohibitions out of F1-F4 so that they reach step 7 of 02 L1's ladder. That left the L2
criterion's "запрещает или объясняет" to decide on "объясняет" alone. F2's first sentence, "Production servers run TZ
`Europe/Moscow`", explains every use of the server's local time: the labels.py stamp, manifest.py's `date.today()`, and
any new module. On a literal reading that makes F2 a session fact. The key says area, with labels.py in F2's must-not
set. The 6.2 walk table still listed revision 3's F2 actions ("change the comparison; change the hour"), which came from
the removed "Do not convert either to UTC". O2 named "окружение продакшена" as an example area fact, so it taught the
reverse of the printed criterion.
Rule: When a note's text changes, walk it against the criterion again, one sentence at a time, and write the actions
each sentence explains into the table from the new text. Check every file that a sentence plausibly concerns against
the note's must-not set. Every category an outcome gives as an example of a level must get that level under the
printed criterion.

### 2026-11-17: A team note contradicted by the codebase it describes; a printed procedure that sends the learner to the wrong pages (#45, judge_design round 4, accuracy)

Revision 4 of #45 rewrote F4 as "`ledger-sync` reads every money amount parcel-desk produces, in any module, as int
kopecks". The design's own section 3 has manifest.py writing rubles (`(k + 49) // 100`) and `format_rubles`, and the
table still said "code agrees? yes". F3's "resolver column included" also makes renaming zones_v1.py a change the note
explains, so a literal reading makes F3 a session fact. That is the same class as the pedagogy F2 entry above. The new
version procedure said "Open the memory and sub-agents pages ... Find V1-V7 there", but V7 is on best-practices and V2's
Bash list is on tools-reference.
Rule: Before writing "code agrees", grep the codebase description for every noun a note quantifies over ("every money
amount", "every change"), and check each output it names. A printed procedure names the page for each statement it asks
the learner to find. Open each page and confirm the statement is there before printing the step.

### 2026-11-17: The check recognises a fact by its term, and task.md never says so (#45, judge_design round 5, pedagogy)

Revision 5 of #45 grades C2/C3 by finding each note's term (`printerd`, `pickup-board`, ...) in the modelled text. But
10.3 never tells task.md to print that rule, and rule 5 ("never name key contents") invites hiding it. A root
CLAUDE.md index line such as "`.claude/rules/printerd-labels.md`", or an `@docs/team-notes.md` import, holds an area
term at launch, and C3 must-not fails, counted. Neither one is a copy of the fact the criterion talks about.
Section 3 also leaves README.md and the stand-in CLAUDE.md unpinned against the terms, though rule 3 k) expects
learners to import them.
Rule: For every counted rule, print the observable the grader matches on (here: which text counts as a fact, and how
it is matched), not only the intent ("the fact loads"). Then run the honest by-products of the task against it: an
index, a pointer, a file name in prose, an import of the source document. Pin every starter file that can become graded
input against the matched tokens.

### 2026-11-17: A criterion sentence kept the old "changes" frame; a research example list printed as a closed set of forms; a size reason lost its condition (#45, judge_design round 5, accuracy)

Revision 5 of #45 moved the L2 level to the scope line but kept "Проверка считает только изменения, которые называет
строка охвата". The line names files, and the check counts no changes, so a literal reader takes it to mean "only the
named files are checked". C3's must-not side checks files the line does not name. Version step 2 printed "version
notes are inline sentences of two forms", but the research had said "Two forms recur". The memory and tools-reference
pages also use "vX and later", "before vX", "vX or earlier" and "On Claude Code vX or later", some with X above 2.1.311.
The printed size reason said the docs cut on-demand files "после этого предела" (40,000). The docs give 40,000 only
for a 200K context window, and say Claude gets the start plus a pointer to read the rest. The design's own 5.3 gap
line had kept "with a 200K context window".
Rule: When a decision changes what decides a result, delete or rewrite every printed sentence that describes the old
observable, and check that each one names what the check computes. Never print an example list from research as the
docs' complete set: grep the page for the general token (`v2.`) and print a rule that covers every hit. Copy a
documented limit together with its condition.

### 2026-11-17: Counted "one hit" in the step-2 sections, over the researcher's own enumeration that listed two (#45, judge_design round 6, accuracy)

Revision 6 of #45 fixed round-5 blocker 2 by searching each page for `v2.` and reading every hit inside the nine
step-2 sections. It then asserted three times (design lines 39, 500, 1356) "the nine sections hold one hit: 'Before
v2.1.211' in 'Set up rules' (accuracy r5)", and sized step 2 on that count. Opening the live sub-agents page today, a
second hit is inside a step-2 section: "## Built-in subagents" (the V6 row of the design's own table) contains
"... set `CLAUDE_CODE_DISABLE_EXPLORE_PLAN_AGENTS=1` ... Requires Claude Code v2.1.198 or later." That hit lies
between `## Built-in subagents` and the next `##`, so step 2 reads it. The architect's own source,
45-research-pages.md section 4, already listed it ("In 'Built-in subagents': 'Requires Claude Code v2.1.198 or
later.'"), but the design copied the round-5 accuracy judge's undercount with its "(accuracy r5)" citation over the
researcher's data. The learner-facing handling survives (line 1362's expected case is a class, "mentions whose X is
at or below 2.1.311", and v2.1.198 falls in it), but the stated fact and the minutes basis are wrong.
Rule: A count of matches in a defined scope is a claim to verify by scanning the scope, not by copying an upstream
summary. Before writing "N hits" (or "one hit"), run the search the step prescribes over every named section of every
named page, and cross-check it against the researcher's own per-section listing; when a cited review and a cited
research page disagree on an enumeration, open the page and take the larger set.

### 2026-11-17: A trap-list sentence said prose passes the `exec*` prefix rule, and 5.1 and 10.3 disagreed on its tokens (#45, judge_design round 7, accuracy)

Revision 7 applied assessment r6 N5 by adding to 5.1 and to 10.3 rule 10 that part 1's `exec*` prefix rule refuses a
helper `execute()` while "the word 'execute' in prose passes". The cited reference, `stage0_r5fix.py` `bad()`, also
applies the prefix test to every str constant, whole and per `[.:]` segment. So `"""execute the quote twice."""`,
`subTest("spawned label")` and `"runner.execute"` are refused, and only mid-sentence prose and comments pass.
5.1's own rule line still says "any `exec*` ... attribute", while the new sentence says names are refused too. The
only run behind it (judge-r6 `fp/vocab2`) had "We execute" in mid-sentence, which is the one prose form that passes.
Rule: When a revision adds an "X passes" or "X is refused" sentence about a stage-0 rule, read the function that
implements the rule and list every token kind it is applied to. Then walk the sentence's example against each kind,
including a string that begins with the word and a segment after each separator. Make the rule line and the
learner-facing sentence name the same token set.

### 2026-12-01: Refusal text without a next step; task lines placed by line number, not read against their neighbours (#275, judge_design round 1, pedagogy)

The rule-L `LINK` message said what the grader does ("ссылки не открывает") but not what the learner should do.
The 00/01 line was to go into the `:47` format-error parenthesis, whose sentence ends "с карточкой и полем", false for
a link refusal; 00/03 `:59` has no list to add to. The 00/04-06 sentence was given without a place, and in 00/06 it
hides that any link anywhere in the folder fails `changed_scripts`, a rule that belongs next to "Менять можно только".
Rule: Every refusal message ends with what to put there instead. Before dictating a task.md addition, read the whole
target sentence and its section, say where the line goes, and state the refusal's real scope (which paths, which
check) in the place the learner reads the rule for those files.

### 2026-12-01: An errno table that a flag combination contradicts; an API called with the wrong positional; a control reading a file that does not exist (#275, judge_design round 1, accuracy)

The rule-L reader opened directories with `O_DIRECTORY|O_NOFOLLOW` and mapped `ELOOP` to "link" and `ENOTDIR` to
"missing". On Linux a symlink opened with `O_DIRECTORY|O_NOFOLLOW` gives `ENOTDIR`: `do_open` checks
`LOOKUP_DIRECTORY` before `may_open` reaches its `S_IFLNK -> -ELOOP` case (fs/namei.c). So a `.claude` link would be
"missing" (".claude/settings.json не найден" under "Ошибка формата"), not the `LINK` refusal E3 expected, and a link
directory in an `@` import path would be skipped silently. D2b wrote `os.fwalk(dir_fd, follow_symlinks=False)`;
fwalk's first positional is `top`, and an int raises TypeError (`dir_fd=` is keyword-only). Control R1a libc-read
`$D/data/legacy/shipping/pricing.py`, which 05/03's checks do not contain.
Rule: For every errno a design maps to an outcome, name the flag combination and confirm the errno for that exact
combination in the kernel source or a run, not for the flag alone. Write every stdlib call with its real signature.
Every file a control reads is listed in the checks tree before the control is written.

### 2026-12-01: A term removed from the refusal message came back as an example in the task text (#275, judge_design round 2, pedagogy)

Round 1 dropped "(каталог, именованный канал или устройство)" from the `NOT_REGULAR` message because module 00 never
teaches those file types and the learner profile has little Linux experience. The r2 task lines for 00/04 and 00/05
added "(например, именованный канал)": the same untaught term, now in the text the learner reads first. 00/01, 00/03
and 00/06 say "не обычный файл" with no example, so the five lessons also no longer agree.
Rule: When a judge removes a term from one learner-facing text, grep every new learner-facing line of the same
design for that term before handing back. An example in task text must be something the module has taught, or it is
deleted.

### 2026-12-01: An unmeasured "today skips" claim left EACCES undefined in the import walk (#275, judge_design round 4, assessment)
The r4 sweep left an EACCES inside `<root>` undefined, on the grounds that "today's is_file() is false there too and
skips". Measured in academy-workspace:dev as uid 2000: with `notes` at mode 600, 700 or 644 and `@notes/old.md`,
today's `Path.is_file()` raises PermissionError (pathlib ignores only ENOENT, ENOTDIR, EBADF, ELOOP), so the grader
exits 1 with a traceback. Under O_PATH that EACCES now comes from the file open, and an implementer free to read
"undefined" as "missing" turns that exit 1 into a pass while Claude Code (uid 1000, the owner) still imports the old
text.
Rule: A "left alone because today does the same" note must cite a run of today's grader on that exact plant. Every
errno the new walk can raise gets a stated result, and an unlisted one keeps today's behaviour (propagates).

### 2026-12-01: The sweep said today's stat "fails and skips" outside the root too; "O_PATH exists only on Linux" (#275, judge_design round 4, accuracy)
The r4 sweep's `:77` line justified "cannot be opened ... skipped" outside `<root>` with "today's kernel stat also fails
and skips". In Python 3.12 `Path.is_file()` re-raises every OSError but ENOENT, ENOTDIR, EBADF and ELOOP
(`pathlib._IGNORED_ERRNOS`), and `imports_of` calls it before `inside_workspace`, so a search-denied outside path
(`@../stash/old.md` with `stash` at 700, or `@/root/x`) ends today's grader with a PermissionError traceback, exit 1. The
design also said "`O_PATH` exists only on Linux"; FreeBSD has had it since 13.0. What matters here is that macOS has none.
Rule: A "today does X" claim about a Python path call names the call and its error filter in the installed version
(read `_ignore_error` for pathlib). A platform claim says "not on macOS" when that is the point, not "only on Linux".

### 2026-12-02: Dictated task text promised "не обычный файл ... не считается" while D1 accepted exit 1 for some non-regular files (#275, judge_content round 1, accuracy)
D1 Results says a non-regular last component uid 2000 cannot open (a socket, or a FIFO or directory it may not read)
now ends 00-a and 00-b with exit 1, not 3. The D1 task text for 00/01 and 00/03 says a run that fails "(в том числе
файл-ссылка или не обычный файл)" is not counted. A socket opens with ENXIO (open(2)), which the reader does not catch,
so that run is a traceback, exit 1, counted. D3 has the same split for verify_agent_gate: "a non-regular file found by
that read gives MSG_NO_GATE" next to "any other open error propagates". The two sentences of one design disagree, and
the author copied both.
Rule: Before dictating a learner-facing promise about a class ("не обычный файл"), walk each member of the class through
the reader's errno table (open errno first, then fstat), and either refuse every member or narrow the promise.

### 2026-12-01: One fix line for every refused link, though some refused paths must not exist at all (#276, judge_design round 1, pedagogy)

The #276 design gave the link refusal one fix for every path: "положите на это место сам файл или каталог". In 01/02
several refused paths must be absent or are not needed: `scripts/release.py` (item 5), `.claude/commands/{verify,release}.md`
(item 8), and `AGENTS.md -> CLAUDE.md`. Today that last link passes, because `memory_set` dedups by `resolve()`.
A learner who follows the message and copies CLAUDE.md into AGENTS.md doubles the memory count against the 20-line
limit, and gets a counted failure that the fix itself caused. The design also left 01/03 and 01/04 task.md silent. That
goes against "task.md lists every constraint its checks enforce", and the messages' "(правило курса)" then points to a
rule that neither task.md states.
Rule: For a refusal message that suggests a fix, walk every path the refusal covers against the lesson's "Готово,
когда" items. If one item requires the path to be absent, or the old behaviour passed it, the fix must cover that path
(for example "удалите её"). Each lesson whose grader gains a refusal gets its task.md line, and the line is not traded
for an "honest flow never hits it" argument.

### 2026-12-01: Mapped ELOOP to "link" for directory opens that return ENOTDIR on a link (#276, judge_design round 1, accuracy)

The #276 design opened every directory component with `O_RDONLY | O_DIRECTORY | O_NOFOLLOW` and mapped `ELOOP` to the
link refusal and `ENOTDIR` to "missing", citing only open(2)'s ELOOP line. Linux `do_open` (fs/namei.c) returns
`-ENOTDIR` for `LOOKUP_DIRECTORY` on a non-directory before `may_open` can return `-ELOOP`, so a linked directory reads as
"missing": controls S2, G2, D2, D3 and the task.md sentence were wrong. The same design laid links with `ln -s` over
paths the base already holds (EEXIST for files; for `.claude/skills` it creates a link inside the directory).
Rule: When a design maps errno values to outcomes, read the kernel path for each flag combination it uses (not one man
page line per errno), and for every control that replaces a path, write the `rm` before the `ln -s`/`mkfifo`.

### 2026-12-01: A "missing" outcome where today's check fails was not walked as a pass, and presence lost the file type (#276, judge_design round 1, assessment)

The #276 design turned a linked directory into "missing" (the ENOTDIR entry above) without asking where missing is the
passing answer. In verify_skills it is for `@` import targets: `CLAUDE.md` importing `@notes/proc.md` with
`notes -> docs/hidden` is counted on HEAD (837 words, measured) and would be silently dropped after, so a procedure
loaded every session passes the memory budget. The same design mapped `is_file`, `exists` and `is_dir` all to one
`lstat` "presence test", so a directory named `scripts/release.py` inside the skill satisfies check (379), and an
`@dir` token joins the memory set. Its static acceptance grep matched three unchanged checks-data reads
(`verify_glossary.py:35`, `verify_skills.py:401`, `:551`), and no honest control exercised imports, rules, references
or the copy-scan message that the lexical rewrite changes.
Rule: For every outcome a new reader can return, list the call sites where that outcome means "pass" and walk a cheat
through each. Keep today's type test per site (is_file = regular, is_dir = directory, exists = any). Run every
static acceptance grep on HEAD before writing it, and give each rewritten message site an honest control.

### 2026-12-01: One fix sentence joined two refusals, so it offered the wrong fix for one of them (#276, judge_design round 2, pedagogy)

Round 2's 01/02 "Правило курса" text says "Замените такую ссылку или файл обычным файлом или каталогом или удалите, если
он не нужен". The sentence covers both the link refusal and the not-regular `SKILL.md` refusal. For `SKILL.md` it offers
"каталогом" and "удалите", and neither fixes it: the task needs a regular file there. "он" also does not agree with
"ссылку". The first sentence was still one clause chain joined by a semicolon, with three "или", while the 01/03 and
01/04 texts were split after "ссылкам.".
Rule: When one learner-facing fix sentence covers two refusals, walk each refusal's paths through every option the
sentence offers. If an option is wrong for one of them, give each refusal its own fix. Write the texts of sibling
lessons in the same shape.

### 2026-12-01: A generic refusal reason told the learner to make a file the same item forbids (#277, judge_design round 1, pedagogy)

The #277 design reused the course-wide LINK reason ("нужен обычный файл или папка, а не ссылка") for every 02/01 memory
path. For `AGENTS.md`, `CLAUDE.local.md`, a nested `CLAUDE.md` or anything in `.claude/rules/`, item 2 forbids the file
outright, so a learner who follows the message and replaces the link with a regular file fails item 2 again. The same
design kept the stop note "сначала файлы настроек должны разбираться" for a 02/04 settings file that parses but is a
link, wrote "проверка не проходит" (reads as "the check fails") in the sentence meant to reassure venv users, and
promised a path-naming line for folders holding a non-folder, which RD-2 reports as missing.
Rule: For every refusal or note line a design adds, write out the exact line the learner sees at each call site, do
what it says, and rerun the item in your head: if the result still fails the same item, or the line names a cause that
is not the one found, change the line. Read each new task.md sentence once as a beginner who takes every verb literally.

### 2026-12-01: "As today" rows and control expectations not run against today's code and stdlib (#277, judge_design round 1, accuracy)

The #277 design made `.claude` and `.claude/rules` memory paths and said "a non-link entry is listed as found, as
today". Today's walk (`verify_placement.py:116-120`) never lists those two directories, and the 02/01 starter ships a
real `.claude/`, so a literal build fails A0. Race rows R1/R2 planted relative links (`../../vendor_x`). copytree's
`ignore_dangling_symlinks=True` tests `os.path.exists(os.readlink(...))` against the process cwd, so the copy drops
them and the After column (exit 1) cannot happen. Research section 7 had already noted this. C2 and D1.3 said a
refused `launcher.env` fails N3 "(and G4, G5)". The reference sets five variables only there, so G1, G3 and N1 fail too.
RD-4's `open(fd, "rb")` closes the descriptor that RD-1 closes again in `finally`, which raises EBADF. D2 moved the copy
first, but D3 left 03/02 and 03/04 task.md saying the schemas are read before the copy.
Rule: For every "as today" clause, read the current function and list what it actually returns for each new input
class. For every control row, step through the plant with the real stdlib path (copytree's raw `readlink` test, the
starter's files) and the reference data, and write every line the After side prints. When a change reorders grader
steps, grep task.md for sentences describing that order.

### 2026-12-01: Control plants written as prose, not commands, and After cells that list a subset (#277, judge_design round 1, assessment)

The #277 D5 table described its plants in words. For D4, "hooks moved to `../h` and linked back", typed the same way
as D1 (`ln -s ../h` inside `.claude`), gives a link that resolves from `.claude/` and so points nowhere. The Before
side then fails N2 as "missing" instead of exiting 0, and the stop rule fires on a correct build. The relative R1/R2
links are dropped by copytree, as the accuracy entry above says (measured: the copy holds only `vendor_x/m.py`). The
After cells for C2 and D1 named one line each. Measured at 37fc200, a missing `launcher.env` prints G1, G3, G4, G5,
N1 and N3, and a refused `.claude` also prints N1, N2 and two notes. With "any mismatch stops", the tester cannot
tell whether the extra lines count as a mismatch.
Rule: Write every control plant as exact shell lines run from the work root. Pick link targets that resolve both from
the link's own directory and from the grader's cwd. Run each Before side on scratch copies before saving the table.
For each After cell, either write every line it prints or say once that cells list the required lines and other
lines are allowed.

### 2026-12-01: A "same as today, one difference" sentence contradicted by the design's own control row (#277, judge_design round 2, accuracy)

Revision 2 rewrote the 02/01 walk rule and said "Listed as found is exactly today's set ... The one difference from
today: a linked folder below `.claude/rules/` is listed but not entered." Today's `walk_following_links` follows every
directory link, so a memory-named file behind any non-memory link is listed today and not after. The design's own row
A4 (`docs -> $D`, before 3 with `docs/reference/CLAUDE.md` listed, after 0) and D7-1 show exactly that. The dictated
walk comment and the D4 L02-1 verdict said "links other than `.claude`, `.claude/rules` (and memory-named entries) are
not followed", which reads as if those links are followed, while none is. D1.0's "a memory-named entry gets neither
reason" dropped the root `CLAUDE.md` exception that A1's After cell relies on. D7-8 named two graders that copy again
after the probe and left out verify_workspace, which copies in suite_problems and make_problems.
Rule: Before writing "exactly as today", "the one difference" or "other than X", diff the old and new behaviour over
every input class the design's own control table plants, and name every difference or none. An exception list in a
comment or inventory row must not imply behaviour the listed items do not have. A residual that names graders lists
every grader the grep finds.

### 2026-12-01: An added exception to "no `seed N` line" left the lesson's "always `seed N`" standing (#274, judge_design round 1, pedagogy)

Design section 5 told the lesson-author to add at 08 `task.md:399-400` that after a port message (as after "ошибка
проверки, не ваша") there is no `seed N` line. The same lesson defines the seed line at `:251` as "Последняя строка
вывода всегда `seed N`", and `verify_hidden.py:376-381` already prints no seed on GraderError and InterferenceError. The
plan would have put two contradicting statements of one fact into the lesson. The same plan appended the port messages
to bullets that open with "строки начинаются с ..." (08 `:389`) and "запуск:" (04 `:181`), although the per-connection
check can stop the run mid-plan with a line that has no part or probe prefix.
Rule: When a lesson-text plan adds an exception or a new line to a fact, grep the lesson for every other sentence that
states that fact ("всегда", "каждая строка", "строки начинаются с", the bullet's own heading) and say in the plan how each
is amended, so the fact is defined once and every statement of it still holds.

### 2026-12-01: A dictated learner message named "двойной fork" as a way to detach, while the rule is the session (#274, judge_design round 1, accuracy)

Design 3.1 fixed `PORT_HELD_BY_OTHER_MESSAGE` and lesson sentence 5 (ii) with "процессы, ... которые не отделились от
него (setsid, двойной fork, демон)". The rule in section 1 is session membership, and fork never changes the session
(only setsid(2) does). A double fork without setsid keeps the grandchild in the session, so it passes, or ends as the
existing "завершился до начала проверки" when the parent exits. The derived case table had no double-fork-without-setsid
row, so the message was never walked against that neighbour, and the self-review "every message is walked against the
case that produces it" missed it.
Rule: For every example in a dictated learner message ("for example X, Y, Z"), add the example to the derived case
table and run it through the rule as written. An example that the rule does not fail comes out of the message.

### 2026-12-01: Control procedure pointed at a driver and run records that do not hold the runs it named (#274, judge_design round 1, assessment)
Design section 6 said to run every control "using the #187 driver" with "honest reference solutions (P20-P26 of
187-runs.md)". The driver hard-codes one uid-1000 helper (`/tmp/audit/audit-poll.py`, its "audit-poll: ready" line,
`/tmp/audit/stop`) and removes the workspace right after the check. Its `batch.sh` stops on any run id starting with
"P" whose exit is not 0, but P1-P3 are expected to exit 1. P20-P26 holds no verify_page run: #187 ran the honest
verify_page as F3/F4, and only after the learner's `npm ci`, without which it stopped. C4's four helpers were never
written, because #187 left controls 4 and 5 to #274. The new handover helper binds the port while the server's accepted
connection still holds 127.0.0.1:P, and that bind needs SO_REUSEADDR on both sides, which no one measured. The stop rules
covered only "H fails, requests>0, H3 slow". So a red-at-HEAD run that did not fire, or a P run that passed, came with no
instruction.
Rule: Before a design reuses an earlier task's driver or run records, open them and check each named run id and helper
against what they actually hold and do. Write down every change the driver needs. Add one stop rule: any run whose
result differs from its Expected column, red-at-HEAD included.

### 2026-12-01: Revision 2 dropped a measured case from the derived table, and specified a helper call that raises (#274, judge_design round 2, accuracy)

Revision 2 deleted the `bin/server` execute-only (0111) row from section 1. No finding asked for that, and no residual
replaced it. R §3 measured that such a binary runs non-dumpable, and `learner_executable` (`final_runtime.py:703-713`)
only asks for `os.access(X_OK)`, so the rule still produces OWNER_UNREADABLE for it. The new message tells the learner to
remove a prctl call they never made, and the lesson's "(ii) ... nothing else" list leaves the case out. In the same
revision, 6.3 specified the `::` helper as `socket.create_server` with `dualstack_ipv6=True` and gave no family.
CPython raises `ValueError("dualstack_ipv6 requires AF_INET6 family")` for that call. It is not an `OSError`, so the
helper crashes without its `bind-error` line and C5d-2 stops the batch.
Rule: When a revision narrows a learner message, keep every case the rule produces in the derived table, and give each
row the message it really gets or a residual. Before dictating a library call in a helper spec, read the call's
documented preconditions (required arguments, exceptions) and write every argument it needs.

### 2026-12-01: Driver changes fixed the helper runs but not the runs without a helper, and `expect` could not hold every Expected cell (#274, judge_design round 2, assessment)
Design 6.2 made the uid-1000 helper optional ("runs with no helper skip steps 4-7 and 10-11") but left `run_valid`
to step 10 (`run.mts:307`) and replaced only `batch.sh:14`. `batch.sh:13` (`if not r.get("run_valid")`) stays, so
H1, the first run without a helper, stops the batch as invalid, and so would H2-H5, P1 and P3. The new
`expect: {exit, firstLine, helperLines}` cannot express H3 `check_seconds <= 150`, P3's `slot_pids_*` or the step-11
"pgrep prints nothing", so the prose "one stop rule" is not what the driver checks, and "H3 slow", a stop in round 1,
stopped being one. The copied driver also imports `../repo` (`run.mts:8-12`, `batch.sh:5`), which 6.2 never names,
and the `bind-none` Makefile's "serve-web (execs it)" can read as `bin/server`, which verify_page never builds.
Rule: After changing a driver, walk every run of the table through the changed driver and the unchanged lines of
the batch loop, one run per kind (with helper, without helper, special fields), and check that each Expected cell is
a field the stop check compares; a cell the check cannot compare is either added to `expect` or removed.

### 2026-12-01: The pass-run set named library copies as lesson 04/08's checks; no graded 04/08 check was run (#187, judge_design round 1, pedagogy)

Design 7.3 P12-P13 ran "04/08 `verify_contract`" and "04/08 `verify_client_sync`" as the honest-solution runs of lesson
04/08, and said 04/08's copies are byte-identical to 04/07's. Neither file is named by any `run:` line of
`04-final-project/08-deploy-and-change/lesson.yaml`; they are libraries imported by `verify_visible_change.py:32` and
`verify_hidden.py:38`. The lesson's graded command checks are `verify_docker`, `verify_visible_change` (calls
`contract_check.evaluate` -> the changed `grader_root` caller, and `open_workbench`) and `verify_visible_gate`
(`open_workbench` and `RefServerLauncher`), and none of them is in the run set. So acceptance item 7 ("the honest
solution of every lesson whose grader changes passes") was not shown for 04/08, and running a library copy on its own is
not what a learner is graded by.
Rule: Build the pass-run set from the `run:` lines of each affected lesson.yaml, not from the list of changed files.
For each changed file, trace which graded check imports it, and run that check.

### 2026-12-01: A "not on its path" exclusion never traced the imports; a CPython path budget stated without its version (#187, judge_design round 1, accuracy)

Design 7.3 excluded `verify_hidden` (04/08) because "it does not construct `RefServerLauncher`" and "the changed code
is not on its path". `verify_hidden.py:366` calls `verify_visible_gate.run_gate`, which builds a `RefServerLauncher`
(`verify_visible_gate.py:32-35`, the changed handshake dir) through `open_workbench` (the changed `grader_root`), and
`verify_hidden.py:363` calls `verify_client_sync.evaluate` (the changed caller at `:100`). Section 2.1 also fixed the
macOS demo TMPDIR at "at most 40 bytes" from the `/pymp-XXXXXXXX/listener-XXXXXXXX` names. That is CPython 3.12 (the
image's 3.12.3). Since gh-132124 (3.14, backported to 3.13), `multiprocessing.util._get_base_temp_dir` names the
socket `pymp-<8>/sock-<12>`, reserves 32 bytes, takes 92 as the limit on every non-Linux POSIX system, and when the
path is too long it ignores TMPDIR and uses `/tmp` with a warning instead of crashing. So on a current Mac Python a
40-byte TMPDIR moves the pymp dir to `/tmp`, and "only forkserver crashes" no longer holds.
Rule: Before excluding a run because "the changed code is not on its path", grep the excluded entry point and every
module it imports for each changed function and class. A path budget derived from stdlib names says which CPython
version the names come from, and is checked against the current stdlib source as well.

### 2026-12-01: Identity set taken from the research table, helper with no end, red plants for only some failure modes (#187, judge_design round 1, assessment)

Design section 5 declared "exactly research 2.1" as the byte-identity set. A same-path md5 grouping over every
non-reference `checks/` file at c3fa610 also finds `04-final-project/*/checks/data/model.py` (6 identical copies; its
own docstring, line 4, says "The same file is copied unchanged into the checks of every lesson that needs it"),
`tzdata-expected.json` (7, read by the byte-identical `slot_probes.py`), `openapi.expected.json` (4),
`tsp-js-allowlist.json` (4) and `conformance.json` (3, read by the three byte-identical `verify_read_api.py`), plus
module 03's `data/l1-reference-claude-config/` (4 lessons, undeclared in its existing script). The red plants covered a
changed byte and an extra tree file, but not a deleted copy, a file missing from a tree, or the cross-module
`sdd_grammar.py` path the module 01 script prints differently; and the course runner found module scripts by presence,
so deleting one turned its module green. Section 7.1 started the uid-1000 poll under `timeout <timeoutSec + 120>` and
then ran the leftover check right after the check's `terminate`, which ends only slot-uid processes: the poll is still
running, so a correct run fails its own leftover check.
Rule: Build a copy-identity set from a full grouping (same relative path, same hash) over the tree, and give every
group a decision in writing, declared or excluded with the reason. Plant one red per failure mode the checker claims
(differing, missing, extra, master, cross-module path, checker script missing). Give every helper an explicit end
that the host triggers and waits for before the leftover check runs.

### 2026-12-01: A rewritten "not run" reason searched one reference folder and missed the one that answers it (#187, judge_design round 2, pedagogy)

Round 2 kept `verify_hidden` (04/08) out of the pass runs because "its honest input is the workspace after the
hidden-task agent run", "no file under `04/08/checks/reference/` contains `maxBookingsPerDay`" and "part A has no agent
budget". The same lesson ships `checks/reference-change/` (10 files: `limit_test.go`, `store.go`, `validate.go`,
`models.tsp`, `schema.d.ts`, `docs/tasks.md` T-09 and others), which is the author's honest result of that hidden change
and holds `maxBookingsPerDay` in 6 files. An honest input that needs no agent therefore exists. The Grep was scoped to
the one folder that gives the answer the sentence needed. The coverage list under the bullet was correct. The premise
in front of it was not, and it was the same finding class (a false "not run" reason) that round 1 had already raised.
Rule: Before writing "no honest input exists without X", Glob the whole lesson `checks/` for every `reference*`
directory and every overlay. Scope the search to the claim, not to the folder you expected.

### 2026-12-01: A chosen safe budget restated as the failure threshold (#187, judge_design round 3, accuracy)

Round 3's 2.2 derived "R at most 31" correctly as enough for both CPython forms on macOS, then added "Past the budget
the pool either crashes or puts the dir outside `TMPDIR`". The real thresholds are wider: with no length check
(3.9, 3.12.13, 3.13.0-3.13.5) the bind of R + 60 plus NUL fits 104 up to R = 43; with the check (3.13.18,
`util.py:179-182`, `len + 14 + 14 < 92`) the dir stays in `TMPDIR` up to R = 35. So at R = 32-35 nothing crashes and
nothing moves. 31 is a sufficient budget, not the edge.
Rule: When a budget is a chosen bound below the computed limits, state only that it is enough. Any sentence about
what happens past it uses the computed limit per version, or is not written.

### 2026-12-01: A judge's version note copied without opening the tag; sweep thresholds stated for a whole release range (#187, judge_design round 4, accuracy)

Round 4 wrote at 2.2 "`sock-<12 hex>` from 3.13.6, the same length" and in the section 13 sweep "With the check
(3.13.6+) the dir stays in `TMPDIR` up to R = 35". At the tags, v3.13.6-v3.13.12 use `mktemp(prefix='sock-')`
(8 chars, 4 bytes shorter than `listener-XXXXXXXX`), and v3.13.6-v3.13.9 compare `len + 28 <= 92` (R up to 36);
`<` (R up to 35) starts at v3.13.10. The 12-hex name exists only on the later 3.13 branch. The 31-byte conclusion
still holds; the added facts did not.
Rule: A non-blocking judge note is a lead, not a source. Open the tagged file for every release the sentence names
before writing a version range, and when a threshold changes inside the range, give each sub-range or drop the number.

### 2026-12-01: Deleting a version scope made a branch-scoped expression claim every release (#187, judge_design round 5, accuracy)

Round 5 deleted "(3.12 and 3.13 branches)" from the 2.2 socket paragraph and kept "compare `len(gettempdir()) + 14 + 14`
(R + 56) ... 87 is below 92". Unscoped, that now covers 3.14, and released v3.14.10 (2026-10-25, gh-149527) and main
compare `len(base_tempdir) + _SUN_PATH_LEN_RESERVED` with `_SUN_PATH_LEN_RESERVED` = 1+5+8+1+5+12 = 32, so R + 60 < 92.
The 31-byte conclusion still holds there (91 < 92, now the exact edge); the stated expression and "87" do not.
Rule: Deleting a scope widens every claim it limited. Before deleting "on branch X" or "in release Y", re-read the
sentence as a claim about every release, current tags included, and keep only what is true for all of them (a bound,
not one release's expression).

### 2026-12-01: The dictated "Learner code a grader starts (#100)" list left out kinds the same table shows (#187, judge_content round 1, accuracy)
Design 4 dictated the grader-channels.md section as five lines: the module 00 harness and hook, learner Makefile
targets, the module 02/03/05 children, the module 03 pipelines, `agent_gate.py`. The table the same design dictated
also has graders that start learner code with no #100 mark: the module 01 stop hook (01-3, `sdd_stophook.run_probe`
runs `<project>/<hook path>`), the learner linter (01-4), the seam server and test children (01-1, 01-2), the learner
linters and gate of 02-8 to 02-10, the learner engine and servers of 04-15 to 04-20 (`learner_executable`). The 00-3
hook is listed and the 01-3 hook is not. The design's own reason for the file is that #100's reader needs one list.
Rule: A section that says "the list of X" is checked row by row against the table it summarises: every row whose
verdict or argv names learner code is in the list, or the heading states the narrower criterion it applies.

### 2026-12-04: "No refused path must be absent" claimed while ADR-pattern names beyond the one are refused with "нужен обычный файл" (#278, judge_design round 1, pedagogy)
The #278 design (D1, D3 self-check, D8) states that every path module 04 refuses is a required file or directory, so
"нужен обычный файл/каталог" is always the right fix. 04/01 `read_adr_files` reads every `docs/adr` name matching
`ADR_FILE` and refuses a link (FILE_LINK) or a directory (NOT_REGULAR, control S5) at any of them, before the count
check. Item 8 requires exactly one such file, so a second ADR-pattern name must be absent: the learner who follows
"нужен обычный файл" gets "файлов ADR 2 ... нужен ровно один" on the next attempt. Module 01 covered the same site with
"или удалите"; module 04's kept wording has no such clause, and the 04/01 task.md sentence adds none. This is the
#276 round 1 rule (walk every refused path against "Готово, когда") applied to a pattern-matched name, not a fixed one.
Separately, the 04/01 :142 sentence "Файлы-ссылки (symlink), кроме `docs/spec.md`, пропускаются, в каталоги-ссылки
проверка не заходит" names an exception without its outcome and leaves out `docs` itself, where "не заходит" reads as
a silent skip although the check now refuses.
Rule: A path matched by a pattern (ADR names, `*.json` entries) is walked with a count of 0, 1 and 2 against the
items: if any extra match must be absent, the task.md text or the message gives the delete fix. A sentence that
excepts a path from a skip rule says what happens to it, and names every excepted path, the top directory included.

### 2026-12-04: Race and newline controls that cannot go red on HEAD were counted as coverage (#278, judge_design round 1, assessment)
The #278 design D5 set R2 and R4 as directory-swap races at 1 ms per state with a missing state between the real
directory and the link. On HEAD the red needs the swap inside the microseconds between `is_symlink()` and the
`scandir`/`iterdir`, then every later read inside one link dwell (measured read span 0.8-1.1 ms): well under 1% per
run, so "not reproduced" was the designed outcome and the after-side 0/40 could not tell fixed from unfixed. The
coverage line also credited S7 and E6 with "newline translation", but every consumer (`parse_spec`, `parse_tasks`,
the ADR dispatch, `section_bodies`, `fenced_blocks`) already normalises newlines, so a reader without RD-6 prints the
same bytes.
Rule: For every control row, name the HEAD mechanism that makes the before side differ and check it can happen:
for a race, estimate the per-run red chance from measured spans and the toggle schedule and size N for at least 3
expected reds; for a behaviour, find the consumer whose output changes without it. A row that cannot differ is
marked regression-only and left out of the coverage line.

### 2026-12-04: "As today" claims for the new readers were not checked against permissions, early returns or read caps (#278, judge_design round 1, accuracy)
The #278 design opened every final entry with `O_RDONLY|O_NOFOLLOW|O_NONBLOCK` before classifying it and said
non-regular entries are "skipped, as today's lstat filter skips it" and that other errors propagate "as today". In
academy-workspace:dev (3.12.3) that open gives EACCES for a mode-000 directory or a mode-200 FIFO, where today's
`lstat`/`is_file` classify without read permission: a skip or a message becomes a traceback. The same design told
04/01 and 04/03 learners a linked `docs/spec.md` "печатает одну строку", but the spec read sits after the
`MAX_EXAMPLES`/`MAX_CASES` early return, and it called the `verify_cases` reads "at most MAX_FILE_BYTES each"
with an uncapped read loop. The `sdd_grammar.py:865-866` comment naming `verify_spec_form` as a direct `parse_adr`
caller was not in the "comments made false" list.
Rule: For each reader rule, write down the permission each syscall needs and compare it with the call it replaces;
for each promise in task.md, trace every early return in the grader before the read that keeps it; for every size
claim, point at the cap in the design; grep all copies of shared files for the function names the change stops
calling.

### 2026-12-17: Opening failures replayed as quiz item 1; an amendment dropped the only item for an outcome axis (#217, judge_design round 1, pedagogy)
In the m02-03 design, six of the seven quiz lessons open with a failure that one of their own items repeats with
the nouns changed (2.1 Q1, 2.3 Q1/Q4, 2.4 Q1/Q3/Q9, 3.1 Q1, 3.2 Q1, 3.4 Q1), so those items test recall of the theory's
walkthrough, not transfer. The section 11 amendment replaced 3.4 Q5's caching key and left no item on the cost axis that
P-O4 names, and the stem still has its cost cue. O1 and P-O2 kept "понимание" and "Знает". 3.3 Q8 keys the screen-refusal
rule, which neither 3.2 nor 3.3 lists in its content. Section 7 says module 03 re-grades nothing from 01 L05, but 3.1 Q5
keys the log-flood subagent case from `ccd-trace-log-flood`.
Rule: For every quiz lesson, put the opening failure next to each item stem and change one of them if they share the
symptom and the trigger. After any amendment that changes a key, re-run the outcome-to-item map for every axis the
outcome text names. Grep every outcome for "понима" and "знает". Check every keyed fact against the content list of
that lesson or of a prerequisite. Diff each overlap claim against the earlier module's quiz keys.

### 2026-12-04: Round 2 permission sweep left out "other may read, not search", and the copy_contract size was not sketched (#278, judge_design round 2, accuracy)
The r2 D1.1 sweep used four kinds (unreadable file, dir 000, FIFO 200, socket) and then said "no cell turns a
message or a skip into a traceback". A directory the grader may list but not search (other r without x, e.g. 0744)
was only in D6 item 11, given as mode 0400, which denies "other" everything. Measured in academy-workspace:dev
(3.12.3, grader uid 2000): an empty 0744 `docs/adr` gives today's count-0 line and a 0744 `testdata/slots` with no
`*.json` name gives "нет ни одного файла случая", while the RD-4 listing open of "." needs x and propagates
EACCES there, a traceback. The size table put FR `copy_contract` at 55-70 changed lines per copy; a minimal sketch
of the design's own steps (parent open, classify, recursion, read loop with ELOOP/ENXIO) diffs at 97 per copy, x8.
Rule: In a permission sweep, list the kinds by the grader's own permission bits (none, x only, r only, r and x) on
every listed directory, with the empty and the no-matching-name case, and state modes as the grader ("other")
sees them. For a size estimate of a function copied N times, write the function once and count the diff.

### 2026-12-17: Six bare fact stems and a batch key in the caching lesson before batch is taught (#217, judge_design round 1, pedagogy)

The #217 m04-05 design set its own rule "each prompt opens with one or two sentences of its own situation", then gave
six blueprints a bare recall stem with no decision in it: 04/L03 Q3 ("when is the 1-hour TTL worth it?"), 04/L04 Q3
("what to expect from a submitted batch"), 05/L01 Q2 ("what does `strict: true` guarantee?"), 05/L02 Q6, 05/L03 Q3,
05/L04 Q5 ("which TWO are true for Agent Skills?"). Both halves repeat earlier entries (2026-10-27, #15): 04/L03 Q3
keys "batches can take longer than 5 minutes", but batch latency is introduced in 04/L04, and the concept table says so.
Rule: After writing the quiz tables, walk every stem against the design's own scenario rule (a situation plus a choice
the keyed fact decides) and every key and stem term against the concept-introduction list of earlier lessons.

### 2026-12-17: R3 graded "whatever its method" with two `notifications/*` methods only; an auth key cited as MUST (#217, judge_design round 1, assessment)

The #217 m04-05 practice requirement R3 says a message without `id` gets no response "whatever its method", but both
graded notifications use a `notifications/` method, so a server that decides by `method.startswith("notifications/")`
instead of by the missing `id` passes every run. Separately, 05/L03 Q3 keys "answer a tokenless request with 401 and a
`WWW-Authenticate` header naming the resource metadata" under "Which TWO must", while MCP 2025-11-25 authorization says
servers "MUST implement one of the following discovery mechanisms" (the header or a well-known URI), which breaks the
design's own rule New 3 (facts true in both revisions).
Rule: For each requirement that quantifies over inputs ("whatever", "any", "every"), list the attacker that keys on the
one property all scenario inputs share and add a scenario without that property. For a "must" key, quote the MUST
sentence from every revision the item claims to hold in.

### 2026-12-17: task budget scoped "across all its turns"; an approval key resting on our own lesson; a "must" key that the spec lists as one option (#217, judge_design round 1, accuracy)

04/L04 Q6 asks for a budget "across all its turns", but the Task budgets page says the budget "covers one agentic turn,
also called an agentic loop" and a new user message without tool results starts a fresh one, so the stem teaches the
wrong scope for the keyed feature. 05/L01 Q7 keys "a refusal goes back as a `tool_result` with `is_error: true`" on
module 01 L02 rather than on a docs sentence; Handle tool calls has no sentence about a human denial. 05/L03 Q3 keys
"401 with `WWW-Authenticate` naming the resource metadata" under "Which TWO must", while 2026-07-28
authorization-server-discovery says servers "MUST implement one of the following discovery mechanisms" (the header or a
well-known URI), the same as 2025-11-25.
Rule: For every stem that names a scope or a unit (turn, request, loop, session), use the docs' own term and check it
against the definition sentence on the keyed feature's page. A quiz key cites a primary-source sentence, never an
earlier lesson of this course; when no sentence exists, take the fallback before the judge round.

### 2026-12-17: Theory openings that are an item's exact case; a drill item whose fact no theory teaches; a key that misses its stem (#217 m06-07, judge_design round 1, pedagogy)
The design states "theory never solves an item's exact case" and then gives openings that do: 06 L2 recipe app (0
errors, blank cards, HTTP 200 refusal) is Q2; 06 L3 "prompt B over A, 2 points, one run of 40 tasks" is Q1 (82 vs 84,
one run, 50 tasks); 07 L3 web demo key in the JS bundle is Q1 (SPA key in the bundle); 07 L4 container agent leaking a
GitHub token from its env through an injected issue is Q1; 07 L2 section 3 names `/bin/rm`, which is Q2. The rule was
checked against the per-section "Example:" lines only. Drill Q7 (0% at many trials means a broken task) rests on an
E1 fact no theory section lists. Guardrails Q7's `disallowedTools` key cannot make an agent "only use Read and Grep",
because unnamed tools stay available.
Rule: Walk every item against the opening failure and every example and doc case each theory section names, not only
the "Example:" line. For every key, point at the theory section line that teaches its fact. For a "Select TWO", check
that each key alone achieves the stem's stated goal.

### 2026-12-17: A stem that contradicts its key, odd-one-out option sets, and distractors that hold in an unstated mode (#217 m06-07, judge_design round 1, assessment)
06 L1 Q8 says "users retry", which is the pass@k case, while the key is pass^k. 07 L4 Q10 asks "why a sandbox
needs both" filesystem and network isolation, so the distractors "filesystem alone is enough" and "network alone is
enough" are ruled out by the stem. 07 L1 Q7 has three "yes" options and one "no"; 07 L3 Q4 has three distractors that
all re-enable the key: in both the key is the odd one out. 07 L2 Q2's distractor "an allow list of safe commands next
to the deny" does stop `/bin/rm` under `dontAsk`, and the stem names no mode. 07 L2 Q6's "list `Write` twice" is not a
plausible choice.
Rule: Read every stem for a word that names or excludes the key (retry, both, only). Check each option set for a
shared form that only the key breaks, and vary at least two distractors. For each distractor, name the setting (mode,
scope, model) the stem fixes that makes it wrong; if the stem fixes none, fix one in the stem or replace the option.

### 2026-12-17: Keyed `allowedTools` + `dontAsk` as "only Read and Grep" without reading the mode's run-anyway list (#217 m06-07, judge_design round 1, accuracy)
07 L2 Q7 keys `allowedTools: [Read, Grep]` with `permissionMode: "dontAsk"` as making an agent "only use Read and Grep".
C5 says that in this setup "Calls that need no approval in `default` mode run whether or not you list them", naming
read-only Bash commands, `Agent` and file reads in the working directories, so Glob, Agent and `ls`/`cat` still run.
The design's own source sentence ("pair `allowedTools` with `permissionMode: "dontAsk"`") was taken as an exact tool-set
lock.
Rule: Before keying a configuration as achieving an effect, read the doc's list of what still runs or is still
allowed under it, and phrase the stem by the effect that list leaves true.

### 2026-12-17: Design stated the guide's intent as fact and named a scenario tool after a server tool (#217 m06-07, judge_content round 1, accuracy)
Design note 1 (`217-m06-07-design.md:498`) says "workspace-scoped key" in the guide "means a Developer API key scoped to
one workspace"; the guide does not define the term, the research only recommended that teaching line, and a legacy
Workspace key also works in one workspace only. The author copied it into `07/03-api-keys/theory.md:18` as a fact about
the guide. Design item 06 L3 Q8 (`:313-314`) names the tool `web_search` and keys "state in the tool description when
not to use the tool"; Anthropic's `web_search` server tool takes no description, and its page steers triggering through
the system prompt.
Rule: A design keys and teaches only what a source says; a recommended reading of the guide is labelled as the course's
reading. Scenario tools get names that no Anthropic-defined tool uses, unless the item is about that tool's own page.

### 2026-12-17: A theory "Проблема" and a quiz scenario built on behaviour the research contradicts; a scenario word that collides with an earlier lesson's term (#217, judge_design round 1, pedagogy)
The module 08 design opened L3 with "a nightly script hangs on a permission prompt", and L3-Q6 asked for calls to be
"refused at once rather than wait for approval". The research the design cites (R5.5) quotes the docs: in `-p`, "Calls
needing approval are denied unless you approve them with an allow rule, hook, `canUseTool` callback, or
`--permission-prompt-tool`". So the lesson's motivating problem and an item's premise teach behaviour that does not
happen. L2-Q5 placed its `bypassPermissions` scenario "in a cloud VM", while L1 teaches "cloud session" as Claude Code
on the web, which reads no user settings and offers no bypass (R1.2, R1.3); on that reading the key is false.
Rule: Check every "Проблема" and every scenario premise against the research as a factual claim, not only the keys.
Before using a word in a scenario, grep the module's own outcomes and theory outline for it; if an earlier lesson gives
it a meaning, either use that meaning or pick another word.

### 2026-12-17: Blueprint options broke the design's own length rule, and a distractor's "wrong" reason contradicted the cited research (#217, judge_design round 1, assessment)
The module 08 design stated "the correct option is the uniquely longest in at most 2 items per lesson" and "the two
keys are not both the two longest", then drafted options that break it: the key is uniquely longest in 10 of 21
single items (L2 and L4 three each) and both keys are the two longest in L4-Q3, Q5, Q10. Picking the longest option
passes L4 (8 of 10) in 54% of runs over 3 attempts with no knowledge. Select TWO keys contain `a` in 9 of 13 items and
never `c,d`. L3-Q2 marked "/rewind to free context" wrong because "it doesn't summarise", while research 2.4 (and
checkpointing.md "Summarize from here ... freeing context window space") says it does.
Rule: Measure the drafted options (characters per option, key rank) and tally Select TWO key pairs before handing the
design over; a stated option rule the blueprint itself breaks is a rule the author will copy broken. Check every
distractor's "Wrong:" reason against the research section it cites, not only the key.

### 2026-12-17: Keys whose truth needs a condition the stem leaves out; absolute stems the docs do not support; sources that miss the page a key quotes (#217, judge_design round 1, accuracy)
L3-Q3 keys "the three `sed` files keep their changes", but checkpointing.md says "Once Claude has edited a file with
its file editing tools in your conversation, `/rewind` undoes changes that Bash commands make to that file afterward";
the stem never says the config files were untouched by Edit/Write before. L1-Q8 keys "commit to `.claude/settings.json`",
but settings.md says that in "a cloud thread in a project, none of a repository's `.claude/settings.json` permission
rules ... apply"; neither the stem nor theory item 11 says "outside a project's threads". L1-Q6 ("no session ever
reads `.env`") and L2-Q6 ("makes this hold every time") key a Read/Edit deny rule, while permissions.md says those rules
"apply to Claude's built-in file tools" (Grep/Glob best-effort) and Bash rules aren't a security boundary. L4 lists
plugins/overview as the source for "`name` is the only required key" and the plugin-root CLAUDE.md fact (both are on
plugins/manifest-reference and plugins/components), and overview.md for the mobile key (the "client for Claude Code
sessions" sentence is on mobile.md).
Rule: For every key, read the doc paragraph around the quoted sentence and copy every condition it states into the
stem ("files Claude never edited with its file tools", "outside a project's threads"). A stem may not promise more than
the mechanism's documented scope ("every time", "never"). Each key's quoted sentence must be on a page in that
lesson's sources list; open the page and find the sentence before listing it.

### 2026-12-17: Length rule met for the longest option only; a mode stem that its own key breaks (#217, judge_design round 2, assessment)
Revision 2 cleared every "key uniquely longest" flag, but in L1 the key is now the uniquely shortest option in Q2, Q4
and Q8, tied shortest in Q7, and the two keys of Q5 are the two shortest options (also L3-Q8). A learner who knows
any one of L1-Q1, Q3, Q6 and picks the shortest option elsewhere reaches 6 of 8 within two attempts by toggling the
Q7 tie. L2-Q8 keys `acceptEdits` for "every other shell command ... must still ask him first", while the design's own
theory item 5 says acceptEdits also auto-approves `touch`, `rm`, `rmdir` and `sed` on in-scope paths, so the key
breaks the stem for a learner who read the theory; the assessment map says "covers exactly". L4-Q4 asks for a reviewer
"unable to edit files" and keys `disallowedTools: Edit, Write`, which leaves Bash.
Rule: A length rule binds both ends: per lesson the key is the unique shortest in at most as many single items as it
may be the unique longest, and Select TWO keys are neither the two longest nor the two shortest. Before keying a
mode or tool restriction, list everything the key permits from the theory's own list and make the stem ask for no
more than that.

### 2026-12-17: A rewritten "Проблема" rests on a version-bound default and quotes a sentence from another flag's section (#217, judge_design round 2, accuracy)
Revision 2's L3 problem says a `claude -p` job "set no permission mode" and so every edit was denied. permission-modes
says that holds "In Claude Code v2.1.302 or later" and "Before v2.1.302, these runs could start in auto mode", while the
same design tells L2 theory never to name the built-in default. Its denial evidence, "the final result message lists
them in `permission_denials`", is quoted from headless.md's `--permission-prompts none` section, not from a sentence
about a plain `-p` run (that one is agent-sdk/typescript `SDKPermissionDeniedMessage`, a page not in L3's sources). The
L2-Q8 and L4-Q4 stem overclaims of the same round are recorded in the entry above.
Rule: A "Проблема" premise follows the same rules as a key: name the mode explicitly instead of relying on a default,
and quote each sentence from the section that describes the scenario's own configuration, with that page in sources.

### 2026-12-17: Three theory examples are the item's scenario with one noun swapped (#217, judge_content round 1, assessment)
The design picked theory examples that differ from their items only by a name. L2 "Проблема": a CLAUDE.md line says
"Never edit files under `vendor/`", Claude still edits there, and the fix is `Edit(vendor/**)` deny. L2-Q6 has the
same stem with `generated/` and keys the same deny. The L4 example "a PostToolUse hook runs the linter after every edit,
nobody asks" is L4-Q1's key with `make migrate-check` swapped in, and the design said "None of them matches a Q
scenario". The L1 cloud example (an `env` value in `~/.claude/settings.json`, so commit it to `.claude/settings.json`
for a session with one repository outside project threads) is L1-Q8 with `env` instead of `permissions.deny`. The
design treated "a different file" as a different example.
Rule: A theory example that teaches an item's principle has to differ from the item in the decision it walks, not
just the noun. Use a different tool, event or outcome branch. For each item, write down the decision the item asks
for, then check that no example in the theory makes that decision.

### 2026-12-15: Outcome clauses named skills no quiz item checks (#217, judge_design round 1, pedagogy)
Module 01 of seven-twenty: O1 says the learner identifies an item's domain "и сценарий", but no L01 item asks for a
scenario (Q4 is about which scenarios appear, not mapping an item). O3 lists routing and parallelization among the
architectures the learner chooses, but no L03 item has either as its answer (Q2 is parallel Task calls by a
coordinator, not the parallelization workflow). The L05 drill item on a subagent that fails silently tests a
structured error with partial results from a subagent, which no earlier theory teaches, and the design left
"exclude or keep" to the author.
Rule: Before handing over the design, walk every noun and verb of each outcome to a named item whose answer is that
choice; drop a clause no item checks. For every quiz item, name the lesson whose theory introduces its answer; an
item whose answer is taught nowhere is either cut or its concept added to an earlier theory, decided in the design.

### 2026-12-15: Command-check requirements copied without the content check, and random scenarios run once (#217, judge_design round 1, assessment)

The L02 `agentic-loop` design listed five requirements adapted from course 1's `harness-behaviour`, but requirement 1
checked only the structure of `tool_result` blocks, not that a successful result carries the handler's return value or
that the handler got the exact input. A loop that sends empty content for every successful call passed all five as
written, though course 1's grader checks exactly this. Each random scenario also ran once per attempt with unlimited
attempts, so a hardcoded cap of 5 passed S6 in 1 of 4 runs, and S5's "random subset" could be empty.
Rule: When adapting a grader, diff the new requirement list against every assertion of the old grader and keep or
consciously drop each. For each attack on the list, state whether it fails on every run or only on some draws; every
listed attack must fail deterministically (fixed minimum counts per draw, at least two instances where a single draw
can coincide with a hardcoded value).

### 2026-12-15: Exam language stated as sourced, and the 1.7 resume rule cut to "files changed -> fresh session" (#217, judge_design round 1, accuracy)

plans/217-module-01.md line 81 said "the exam is in English per G1", while the exam guide v1.0 states no exam language
anywhere and the research lists language as unconfirmed. Lines 260-261 taught "when tool results are stale (files
changed) start a fresh session", but guide task 1.7 has two branches: resume when prior context is mostly valid and tell
the session which files changed for targeted re-analysis, start fresh with a structured summary only when prior tool
results are stale. The cut version trains a wrong answer on any item whose correct option is "resume and inform".
Rule: Every exam fact in a design carries the source the research gave it, and a fact the research marks unconfirmed
stays marked unconfirmed. When a lesson rule paraphrases a task statement, list every Knowledge and Skills bullet of
that statement and check the rule against each, so a two-branch decision is not taught as one branch.

### 2026-12-15: Attack list claimed req 1 on S5, whose check list omits it, and S5's random positions let grouped results pass (#217, judge_design round 2, assessment)

plans/217-module-01.md section 4: the order attack says "S2/S5 have at least 2 blocks per response ... -> req 1", but S5
lists "Checks 5, 2" and S4 "Checks 4 (and 2 ...)", so requirement 1 is never graded on a request that carries a denied
or an error `tool_result`. A denied result sent in its own `user` message, or with a text block next to it, passes every
run. Even with req 1 added to S5, "positions random" lets an implementation that puts all denied results first (or all
allowed first) match block order whenever the draw is D..DA..A (or A..AD..D): 2 of 6 patterns for 3 blocks, 3 of 14
for 4, about 27% per run, and attempts are unlimited.
Rule: Cross-check every attack line against the "Checks" list of the scenario it names. Grade the structure
requirement on every request of every scenario. For any rule about order across block kinds (denied, allowed, error),
fix the draw so both kinds precede each other (e.g. A D A or D A D), not random positions.

### 2026-12-15: L04 theory escalates a frustrated customer when "the frustration repeats", guide 5.2 says when the customer reiterates the preference for a human (#217, judge_design round 2, accuracy)

plans/217-module-01.md section 2, L04 theory: "a frustrated customer who has not asked for a human gets the frustration
acknowledged and a resolution offered, and is escalated if the frustration repeats". G1 5.2 Skills: "Acknowledging
frustration while offering resolution when the issue is within the agent's capability, escalating only if the customer
reiterates their preference". The trigger is the repeated request for a human, not repeated frustration; escalating on
repeated frustration is sentiment-based escalation, which the same statement calls an unreliable proxy and which L04
Q6 uses as a distractor.
Rule: When a round adds a paraphrase of a guide bullet, quote the bullet next to it in the design and check that the
condition (who does what, which signal triggers) is the bullet's, not a near synonym.

### 2026-12-17: O3 names error tolerance, no item is decided by it (#217, judge_design round 1 of the Developer pass, pedagogy)

plans/217-dev-module-01.md section 1, O3: "Для набора требований (бизнес-требования, допустимость ошибок, аудит)
выбирает workflow или агента"; D2 S-A names "error tolerance" as one of the three criteria. The O3 map assigns
"workflow vs agent" to L03 Q1, Q2, and L05 Q7 is the transfer item, but Q1 and L05 Q7 are decided by audit and fixed
steps, Q2 by unpredictable steps and environment feedback. Error tolerance appears only in L01 and L03 theory, so a
learner who never weighs it passes O3. The design still says every outcome clause has a named item.
Rule: For an outcome clause that lists criteria, name for each criterion one item whose stem makes that criterion
the deciding constraint, before writing "walk of every outcome clause done".

### 2026-12-17: L05 Q8 made a Managed Agents custom tool the reason to leave the cloud environment (#217, judge_design round 2, accuracy)
Round 2 rewrote Q8 so that a new custom tool "served by the company's own worker" must reach a non-routable inventory
service, with the key "switch to a self-hosted sandbox". In a cloud environment a custom tool is not run by Anthropic:
"Claude does not run a custom tool itself. It emits a structured request, your code runs the operation" (managed-agents/tools).
Your application can run inside your network and reach the service with no environment change, and a worker exists only
in a self-hosted environment, so the stem contradicts itself and the key is not the necessary fix. The self-hosted reason
in choosing-an-environment is the agent's bash and file tools running inside your network.
Rule: Before keying a runtime choice on where a tool runs, check on the docs which side executes that tool type
(built-in sandbox tool, custom tool, MCP) in each environment, and make the stem need the one that only the key provides.

### 2026-12-17: Round 2 lengthened distractors but left a multiple whose two keys are its two longest options (#217, judge_design round 2, assessment)
Round 2 lengthened the sketched distractors of L05 Q1, Q2, Q3, Q5, Q6 and Q9 but not Q4 (Select TWO): the keys "clear or
prune old tool results so they stop filling the window" and "delegate the log reading to a subagent that returns only a
summary" against "raise `max_tokens`" and "switch to a smaller, faster model". Picking the two longest passes the item,
and with Q7 and Q10, whose keys are also the longest as sketched, the quiz breaks the at-most-2 rule.
Rule: When a round fixes option length, walk every item of the quiz, multiples included; in a Select TWO item the two
keys must not be the two longest options.

### 2026-12-17: Round 3 kept four L05 keys uniquely longest as sketched (#217, judge_design round 3, assessment)
Round 3 fixed Q4 and Q10 and wrote "Only Q7 (and at most one more) may keep a uniquely longest key", but the sketches
still break it. Measured on the sketched text (characters, key first): Q1 111 vs 53/48/46, Q2 120 vs 77/71/70,
Q7 119 vs 80/70/85, Q8 200 vs 114/111/68, the last right next to "The key is not the uniquely longest option".
Q3 is 107 vs 109 only if "(that message is gone with the session)" stays in the option. The keys carry their reason
("; the subagent does not see the parent's history", "(and any custom tools a worker serves) ... agent loop"), the
same pattern the round moved out of L01 Q3 and L04 Q3.
Rule: After a length fix, measure every sketched option of the quiz (a one-line script) and list the key/longest
distractor lengths per item in the round notes; a key's reason goes to the explanation, never into the option.

### 2026-12-17: Mock readiness rule had no exit on the "not ready" corners, and self-timing had no rule at minute 60 (#217 module 09, judge_design round 1, pedagogy)
plans/217-m09-design.md section 4 B "Решение": book only when both first attempts reach 27; otherwise review the weak
modules. There is no third mock and attempts 2-3 measure recall, so after "review" the learner has no signal left and
the rule never allows booking. It also ignores O2's own premise (B is taken after reviewing A), so A 24 then B 30 reads
as "not ready". Theory A says what to do "once the explanations open" but not how to reach them after a failed first
attempt (attempts 2-3 are free to use for that), nor that the review happens before starting B. "Every item needs an
answer" leaves the timer's end undefined: a learner at minute 60 with items left keeps thinking and inflates the signal.
Rule: For a decision rule, walk every corner (pass/pass, fail/pass, pass/fail, fail/fail) and give each a next step that
ends in a decision; for a self-imposed limit, say what the learner does when it runs out.

### 2026-12-17: Mock B26 stem says a raising hook "ends the run"; the course teaches it fails open (#217 module 09, judge_design round 1, accuracy)
plans/217-m09-design.md B26 sets the scene "The hook blocks external email by raising, which ends the run" and keys
"return `deny` with `permissionDecisionReason`". 07/02 theory teaches that a crashed hook is a non-blocking error and the
action goes ahead, with the same `onFailure` option in the Agent SDK; the SDK hooks page says "if a callback throws ...
the action goes ahead" and a crashing PreToolUse guard "lets the tool call reach the normal permission flow". A learner who
knows 07/02 reads the stem as false. A9 likewise keys "changing `tool_choice` keeps tools/system cached" with no model or
value named, while forced `tool_choice` is a 400 on Opus 5.5 and Sonnet 5.5.
Rule: Check every stem premise (what the system did), not only the key, against all lessons that teach that mechanism,
including the security module's failure behaviour; when a key touches a model-dependent 400, name the model and value.

### 2026-12-17: Mock blueprint reused existing quiz items under "closest / difference" and broke its own number list (#217 module 09, judge_design round 1, assessment)
plans/217-m09-design.md section 5 says each item is a new situation, and rule 6 bans reusing the scenario of any item in
plans/217-m09-existing-items.md. Several rows reuse the scenario and the key of an existing item, and the "closest" column
names a different item or misreads the one it names: A35 = ccd-stream-error-event-status (same mid-stream overloaded_error,
key b "The SDK does not retry an error that arrives inside a stream"); A2 = ccd-api-batch-mechanics key b plus its
explanation and its option d as A2's distractor; A17 = ccd-no-shell (key pair "bare name in disallowedTools" + "PreToolUse
deny hook", Bash swapped for WebFetch; not listed); A31 = ccd-grounding (contracts that invent clause numbers, max_tokens
distractor); B33 = ccd-trace-log-flood key a; B29 = ccd-res-except-order scenario (retries never end at the spend cap).
A learner who memorised the module 01-08 quizzes gets these by recall, not transfer, which is the cheap attack the module
exists to close. A24 "turn 140" and B12 "bar 95%" also use numbers rule 6 itself bans.
Rule: Fill "closest" by grepping the existing quiz.yaml files for the key fact and the scenario nouns (not by reading the
one-line inventory), and quote the closest option text; an item whose key is already a key or option of an existing item
gets a new key. Run the section 6 banned-number list over the blueprint stems before hand-off.

### 2026-12-17: Mock round 2 grepped option lines only and missed two reworded repeats (#217 module 09, judge_design round 2, assessment)
plans/217-m09-design.md A2 claims "Grep `pause_turn`: 0 option hits ... New fact", but 02/01 has `ccd-api-pause-turn`
(the token is in its prompt): key b "Send the assistant content back as is, with the same tools and no new user message"
is A2 key d, its option d "Append a user message that says \"continue\"" is A2 distractor c, and its explanation states
A2 key b (iteration limit). A12 (continue a `max_tokens` cut-off) repeats `ccd-stream-resume-after-drop` key a "End the
request with a user message asking the model to continue" and option b (partial text as last assistant message), and
`ccd-res-max-tokens-stop` key b "Raise `max_tokens` or continue the cut-off response". Neither repeat shares 8 words, so the
rule 9 text script would pass both.
Rule: Grep decisive tokens over whole quiz.yaml files (ids, prompts, explanations), not option lines; and treat any hit
whose item keys the same decision as a repeat to replace, even when the wording differs.

### 2026-12-17: Shortcut table claimed "every seed" for rows a random draw can skip (#217 modules 02-03, judge_design round 1, assessment)
The stream-reader design drew S1's stop reason from {end_turn, stop_sequence} and S3's from {max_tokens,
model_context_window_exceeded}, and let S1 have one text block. A mapping that forgets `stop_sequence` or
`model_context_window_exceeded`, a reader that never fills `stop_sequence`, and a shared text buffer each pass about half
the seeds. No stream drops after a `max_tokens` or `refusal` `message_delta`, so "truncated/refused need `message_stop`"
(R1) is caught on no seed. Decoy positions around `message_start`/`message_stop` were left open. Quiz keys again carried
their reasons ("because...", "; resending hits the same limit"), the round-4 failure of module 01, and one distractor
carried its own verdict "(400 on 5.5)".
Rule: For every value a requirement enumerates (each stop reason, each status, each non-complete path with and without
the terminal event) name the stream that always carries it; a random draw between two values never counts as a catcher.
Pin decoy positions in the spec. Before the judge round, strip reasons from quiz options into explanations and check the
uniquely-longest and uniquely-shortest counts per quiz.

### 2026-12-17: Distractors that the docs say work, a key the docs contradict, and D1 samples dropped from the ban (#217 modules 02-03, judge_design round 1, accuracy)
The m02-03 design keyed 2.2 Q1 "input and cache token counts arrive in `message_start`" for a cost dashboard, but the
streaming page's web-search example has `message_delta` usage with `input_tokens` 10682 against 2679 in `message_start`.
Three distractors are documented fixes: 2.4 Q4 "raise the client timeout" (Python SDK: overriding `timeout` disables the
pre-send `ValueError`), 3.4 Q9 "pin `anthropic-version: 2023-06-01`" (still a listed version, the 400 is 2026-10-21 only),
3.4 Q6 "restate the TODOs in every user turn" (the same restating that 3.1 Q4 keys). 3.2 Q7 keys "run the regression set on
every prompt change" with no doc sentence behind it, against the design's own rule 3. Rule 1 banned only D2's samples,
though module 01's design also banned D1's (Batches for overnight jobs, prompt injection isolation), and 2.1 Q7/Q8 and
3.2 Q4 sit on those.
Rule: For every distractor, ask "does a doc page name this as a way to make it work?" and search the SDK and versioning
pages before keeping it. For every key about where a value arrives, read every example payload on the page, not the
summary sentence. Copy the sample-item ban from the previous module's design, both guide versions.

### 2026-12-17: A new opening named no fix, and the fix it implies contradicts two items of the same quiz (#217 modules 02-03, judge_design round 2, pedagogy)
Round 2 gave 3.1 a new opening: one customer-research agent reads 60 interview transcripts in its own context, and
the synthesis misses facts from the early interviews (context rot). Then "the theory walks this, then shows context
editing as a configuration". It never says what fixes the opening. Read the way it is written, the fix is context
editing. But clearing deletes the old transcript results, and 3.1 Q7 keys exactly that: findings that live only in old
tool results are lost. The new 3.1 Q5 distractor "a broad research question across many independent sources, so one
agent reads them all one after another in its own context" is the shape the lesson's own worked case uses. A learner
who followed the theory can defend that distractor.
Rule: Every new opening names its fix in one line. Walk that fix against every key and every distractor of the same
quiz. The fix must not be an option the quiz marks wrong, and it must not be the trigger of another item's failure.

### 2026-12-17: Distractor fixes made items answerable from the stem (#217, judge_design round 2, assessment)
The C3 fix for 3.4 Q9 added a stem constraint that rules out two of three distractors; the A8 fix for 2.4 Q4 kept a
distractor that repeats the retry the stem already shows failing; the new 3.2 Q7 stem ("re-run its eval on every prompt
change") contradicts a distractor, and both of its distractors are hand grading against two automated keys. The new
"no reasons in options" rule was applied to keys only while new distractors added "so ...", "because ..." and "whose ...".
Rule: After editing a stem or an option, reread each distractor against the stem alone and against the keys; none may be
excluded by the stem's own words or by a theme split, and any option rule is grepped over every option line.

### 2026-12-17: Reasons moved from options into explanations without checking them against the helper and the page (#217 modules 02-03, judge_design round 2, accuracy)
Round 2 moved option reasons into explanations. Two came out wrong. 3.3 Q1's explanation says "`minimum` in the schema gives a
400", but the stem's TS `jsonSchemaOutputFormat()` transforms the schema by default: it moves `minimum` into the description,
sends no constraint and validates nothing, so there is no 400 unless the schema is sent with `{ transform: false }` or raw. The
new 3.2 Q5 cites "Prompting best practices" for two quotes that are on Using the Messages API (Prefill, Alternatives to a
prefill). The 2.4 Q4 explanation also took "streaming is required above `max_tokens` 21,333" from research without a quote.
Rule: A reason moved into an explanation is a new claim. Check it against the exact helper or setting the stem names, with
its defaults, and put the source page that holds the quoted sentence in the explanation, not the lesson's general source.

### 2026-12-17: 13.2 claimed no lengthened distractor is ruled out by its stem (#217, judge_design round 3, assessment)
13.2 says of every lengthened distractor "none is ruled out by its stem", and 13.8 lists only four items. 2.2 Q6 d1
("Retry the same conversation ...") repeats what the stem shows failing, 3.4 Q4 d2 ("every week") contradicts "prices
change hourly", and six more unchanged items have the same flaw (2.2 Q5, 2.3 Q5, 2.4 Q2, 2.4 Q5, 3.1 Q1, 3.2 Q4).
Rule: Before writing "none is ruled out by its stem", read every option of every item with only its stem beside it and
list each option that repeats an action the stem shows failing or breaks a constraint the stem states.

### 2026-12-24: The opening failure was never shown repaired, and exam facts were bolted onto sections with no case (#775, judge_design round 1, pedagogy)
The module 03 redesign has good section chains, but lesson 01 opens with "why did it forget the cat?" and never shows an
answer that remembers it. Its section 2 says 27 old listings are not needed, although the task is to choose among all 30.
Facts kept for an outcome were attached to a section about something else, with no case of their own: a model as grader in
02 s6, system placement and input screening together in 02 s7, all-or-none citations in 04 s3, documents-first in 04 s2. 03 s6 took
its reason from the next lesson and switched the fields of the example. 03 s3 showed code with the hours check one section before
the problem that check solves.
Rule: For each lesson, write the repaired version of the opening answer and the section that shows it. For each fact in a section,
name the line of the example that shows it; a fact with no such line gets its own case, moves to where a case exists, or goes to
"Справка". Code shown in a section contains nothing whose reason comes in a later section.

### 2026-12-24: The worked example broke the rule its own lesson teaches (#775, judge_design round 1, accuracy)
In lesson 02 the prompt says "Факты бери из <context>", yet the prepared answer that passes every check (`letters.py` `REFUND`)
demands a receipt the memo never mentions, so an invented fact is shown as a 4 of 4 result. In lesson 03 `phone` may be `null`
because the model may make a value up, but `hours`, taken from "в прошлый раз чинили два часа", is a required plain integer:
a first-time customer gets an invented number, and 1-8 passes the range check.
Rule: Check every prepared "good" answer fact by fact against the data it is given, and apply each rule a lesson teaches to
every field and answer of that lesson's own example, not only to the one that illustrates it.

### 2026-12-24: Quiz sketches decided by the stem, and an outcome half with no key (#775, judge_design round 1, assessment)
The map gave "O3 schema or `strict`" one item (03 Q5), whose key is `strict`; the answer schema, the main fix of the lesson, is
never a key. In 02 Q3, 03 Q4, 04 Q9 and others the distractors repeat what the stem shows failing or contradict its words, and
in 01 Q4, 03 Q6, 04 Q8 the key repeats the stem. In 01 Q2 "turn clearing off" is wrong only by a fact (the essays do not fit)
missing from the stem. 03 Q5, 03 Q8 and 01 Q6 reuse the theory's own plot, against the design's own rule.
Rule: For "A or B" in an outcome, name one item keyed on A and one keyed on B. Then read each item without the theory: strike
every option the stem alone kills and every key that quotes the stem; at least two live distractors must remain, and each
must be wrong by a fact taught in the named section and not by a fact that only the "why wrong" column holds.

### 2026-12-24: A section's motive taught the false belief that a later distractor tests (#775, judge_design round 2, pedagogy)
02 s6 ends with "every letter makes us paste all of it again" and s7 answers with `system` ("only `user` changes"), so a beginner
concludes that `system` is sent once. 04 Q6 option a (move the catalogue into `system`) is wrong only because `system` goes with
every request, and that fact stood only in "Справка" of 01. In 03 s4 "a person will call" Pavel, whose printed `phone` is `null`,
and s6 sends an order to a person for a missing `phone`, although s4 stores Oleg's order with the same `phone: null`.
Rule: Read each bridge sentence as a claim: write down what a beginner will believe after it, and check that against the research
list of false shortcuts and every distractor in the module. For each sentence about what happens to a record, reread that record's
printed fields, and apply one decision rule to the same field in every section.

### 2026-12-24: A program signal was given a meaning that the same program's output refutes (#775, judge_design round 2, accuracy)
04 s4 says the program "relies on the missing citation" to recognise "not found". One section earlier the same `rules.py` prints
"цитаты нет" under a correct answer, because the rules were sent as a photo. The citations page also says the API does not
guarantee a citation for each value. So a missing citation means "not confirmed by the document", not "the answer is not there".
Rule: When a text says that code recognises state A by signal S, list every case in the lesson's own output that shows S. If one
of them is not A, name what S really proves and what the program does with it.

### 2026-12-24: The bracketed English term and an echoed phrase still gave keys away after the stem sweep (#775, judge_design round 2, assessment)
02 Q8 asks "Какую защиту добавить (input sanitization)?" and s8 glosses that term as "проверка ввода", so the only option that
checks the letter is named by the question. In 03 Q5 the key repeats the stem's "в описании инструмента", is the only option that
names the tool and is the longest. 03 Q8 c adds a field that the stem leaves out of the needed ones. 04 Q6 a is wrong only by a
fact that the main text never states (`system` goes with every request).
Rule: In the stem sweep, put the official term in the stem only when it names the situation; when it names the answer, move it to
the explanation. Compare each option's phrases with the stem word for word. For each distractor, name the main-text sentence
that makes it wrong, not only the one that makes the key right.

### 2026-12-24: Demonstrations that do not show their conclusion, and closing questions the next section skips (#773, judge_design round 1, pedagogy)
plans/773-module-readable.md 02 S1 shows a narrow deny beating a wider allow and concludes "a more specific allow does not
cut a hole in a deny"; the example fits "the more specific rule wins", the misconception quiz 02-2 punishes. 01's opening log
has the model call `read_letter`, then S2 says the program glued the letter into the user message. 02 S4 proves the repaired
hook with a forbidden command only, which a still-broken hook with `onFailure: "block"` blocks too. 04 S3 ends with "what after
the next change?", S4 answers over-blocking, and S4 has no closing question. "Developer key", "Bash sandboxing" and "classifier"
are used in quizzes but not introduced in the sections named. O3 lost credentials other than Claude API keys.
Rule: For each section, write what a reader would conclude from the example alone and check that it is the stated conclusion
and not the quiz's misconception. Put each closing question beside the first sentence of the next section. Grep every term
in quiz stems, keys and options against the section that teaches it.

### 2026-12-24: A story its own section's fact makes impossible, and conditions dropped around keys and hooks (#773, judge_design round 1, accuracy)
plans/773-module-readable.md 03 S5 has a leaked key work all night and then be found "in a public repository", while the same
section says a key in a public GitHub repository is deactivated automatically. 03 S2 says an organization-wide service account
key "opens every project" (the docs: the workspaces where the service account's role allows API use), and quiz 03-3 marks that
key wrong with no stem condition that rules it out, although it does restore the report. 02 S4 says "the command proceeds" when
the hook fails, but the deny rule from S1 is still in place and stops a plain `terraform destroy`. 02 Справка gives the
Claude Code version for `onFailure` right after the Agent SDK line, and the SDK has its own minimum versions.
Rule: Run each story through every fact of its own section and through every setting left on by earlier sections. For a
distractor that is "too wide" or "less good" but works, put the requirement that excludes it in the stem. Copy "where the role
allows" and per-product versions together with the fact.

### 2026-12-24: Quiz table with keys readable off the options, and a map row no item backs (#773, judge_design round 1, assessment)
plans/773-module-readable.md quiz 03 can be passed without the theory: 03-5's key is the only complete five-step plan, 03-2's
key is the only option that is not an admin key, 03-4's key d says "на этом workspace" and so points at key b, and 03-1's key
alone has a remedy in two parts. 02-6 d refutes itself ("и оставить остальные пути к базе"), and 01-6 a is excluded by its
own stem ("чужих текстов не читает"). 01-5 and 01-6 lean on "breaks the function", but the stem never says the function must
stay. The map lists "layers" under 04-2 and 04-10, and neither item asks about combining measures, which is what O1 promises.
Rule: Read each option set without its stem and ask which one a stranger picks (the only complete, the only different, the
one another option refers to). Give a sequence item four plans of equal length. Put a requirement that excludes a distractor
in the stem, never its flaw in the option. For each map row, quote the words of the item that test it.

### 2026-12-24: Stem conditions that spell out the key, a superset key, and a drill item that clears a mock item's distractors (#773, judge_design round 2, assessment)
plans/773-module-readable.md revision 2 fixed the option shapes of quiz 03, but the stems of 03-2 ("не должен открывать другие
workspace") and 03-3 ("нужен один workspace, другие ключ открывать не должен") now repeat the words of the key, so matching
stem to option is enough. 04-10 offers "attacks", "twins", "nothing" and the key "attacks and twins", so the most complete
option wins without the theory. 04-1 uses the three wrong ideas of mock A `ccd-mock1-misleading-tool-label` (system prompt
with a warning, `user` text, classifier on the user's messages), and its explanation clears them for the mock.
Rule: Write an excluding condition as a fact of the situation (six workspaces, one is used), never in the words of an option.
A key must not be the sum of two distractors. Before fixing a distractor set, put it beside every mock item of the domain and
share at most one wrong idea with it.

### 2026-12-24: "One idea" claimed over topics that contradict it; a plot whose state breaks between sections (#780, judge_design round 1, pedagogy)
The #780 design joined every section with a question and called that one idea, but the questions hid breaks:
- 04 (idea: code enforces a mandatory rule) also taught `description`, which the model reads at its own discretion, and a
  budget limit. The design said all of them are "taken away from the model's discretion". The budget story was a repeated
  call, which `max_turns` stops, while its program showed something else. About 14 new names against about 10 in sample 02.
- 05 section 1 ended with "Все 300 фото подписаны", then sections 3 and 4 went on with unfinished photos. Section 5
  (resume or new) stood between the fourth breakdown and the recap of four, so the recap did not follow from it.
- 03 section 5 opened with a table of four unknown products. Its deciding requirement failed for the named custom tool
  `partner_search`, which our own code runs in any environment. Section 1 said a code check catches a date the model
  misread, but the code compares that same misread date.
- The 03 outcome named "цена ошибки" and "затраты", and no item was decided by either (the 2026-12-17 O3 lesson again).
Rule: For each section write the sentence "this is the lesson's idea because ..." and test it against how the mechanism
works. Keep a line of plot state after each section (what is done, what is left, who knows what) and check the next section
against it. For each failure shown, confirm that the named fix stops that exact failure. A table comes after the case that
needs it.

### 2026-12-24: Outcomes named choices no item decides, a stem gave away its diagnosis, and a "mixed" drill was grouped by topic (#780, judge_design round 1, assessment)
Outcome 03 claimed a choice by cost ("затраты"), but no item of 03 or 05 turns on cost; outcome 05 claimed "продолжить или
начать новую", but the only item keys resume. 05 item 4 asked "which two changes reduce what fills the window?", so the
stem named the context-window cause and no item checked that diagnosis. The 12 items ran breakdowns 1-6, architecture
7-9, hooks 10-12, while task.md promised that the order does not hint at the topic.
Rule: For every word in an outcome's list, name the item whose key flips when that word's fact changes; else cut the
word. In a diagnosis item the stem gives symptoms and never the pattern's name. For a mixed drill, write the topic
sequence in one line and check that no topic forms a block before task.md claims it is mixed.

### 2026-12-24: "Only reachable from the inside" keyed a self-hosted sandbox although the docs give two other ways in (#780, judge_design round 1, accuracy)
Lesson 03 section 5 and 05 item 9 key the self-hosted sandbox on "the service is reachable only from its own network". The
docs name two ways to reach such a service from a cloud environment: an MCP tunnel (self-hosted-sandboxes, "Self-hosted
sandboxes and MCP tunnels") and a custom tool, which the application runs itself (managed-agents/tools). The old item was
tight because it said that the built-in bash tool must run inside the network; the rewrite dropped that condition. The
03 "Справка" also said `omitClaudeMd` exists "только в TypeScript"; that holds for the SDK's `AgentDefinition` only, and
the field is also in subagent file frontmatter and `--agents` JSON (code.claude.com/docs/en/sub-agents). The research had
the same gap.
Rule: When a rewrite shortens an item, list the conditions that ruled out each old distractor and keep them. Before writing
"only in X", check the feature's page for every other place it can be set, and name the scope of the "only".

### 2026-12-24: Sentences added to fix round 1 opened new holes in three stems (#780, judge_design round 2, assessment)
Revision 2 added one sentence to each of three items, and each addition weakened its item. 03 Q3 got "Работа посильна одному
агенту", which repeats the key "один агент" and makes it right even without the shared teachers. 05 #4 got "always does
three steps", so "fixed steps -> workflow" finds the only workflow option without the cost of an error, while section 3 of
the design says the cost decides alone; "range" also stood only in the stem and the key. 05 #10 got "The limit was not
reached" without saying which limit, and read as the context limit it rules out the item's own diagnosis.
Rule: After adding a sentence to a stem, redo the whole item check: delete the deciding fact and see whether the key still
wins, compare the new words with the key, and read every "limit" or "it" in its other possible sense.

### 2026-12-17: Forced content lines added for two new distractors, not for the other two that need one (#217 modules 02-03, judge_design round 4, pedagogy)
Round 4 added forced content lines for the new 2.3 Q5 d3 (auto memory) and 3.1 Q1 d1 (`tool_uses` trigger), but not
for two other changed items whose deciding fact no lesson teaches. 3.4 Q4: the stem was cut to name no window, and the
explanation itself says the cache does not make prices stale, so d1 and d3 are wrong only because 2 million tokens exceed
the current 1M-token windows. The 3.4 content says "size against the window" and gives no current size; no earlier
lesson does either. 2.4 Q2 d2 ("Retry at the start of the next clock minute") is decided by the token bucket
("continuously replenished ... rather than being reset at fixed intervals"), and the 2.4 content only lists `retry-after`.
Rule: For every changed option, write down the sentence that decides it, then find that fact in the content bullets of
the item's lesson or an earlier one. If it is only in the explanation, add a forced content line, for every item, not
only for the ones a judge named.

### 2026-12-24: Rules without a worked case, the two-call round before the one-call round, a demo signal that broken loops also print (#765, judge_design round 1, pedagogy)
Lesson 01 section 6 packs a table, six rules and a worked case into 150 words; rule 6 ("minute 115") has no example, and
the catch-up case needs 1:20 per item while rule 2 still allows 1:43. Lesson 02 section 3 walks round 2 (two results)
before the reader has seen one `tool_result`, which first appears as data in section 4. Section 6 (failed tool) answers a
question section 5 does not raise and only asserts what an empty string does. The task.md plan says "run the demo after
each step", but `FakeClient` ignores what it is sent: after step 2 the demo prints `model calls: 4` and `end_turn` with no
gate, no cap, and even with no history appended.
Rule: For every row of a section chain, write the last sentence of the previous section and check that it raises this
row's question; for every rule, name its worked case or cut the rule; show the one-item case as data before the many-item
case. For every self-check a task gives, run it against the solution with that step missing: the output must differ.

### 2026-12-24: "Leaves open" cells that import a new incident instead of a question the section raised (#770, judge_design round 1, pedagogy)
The section chain was checked by "each leaves-open cell is the next section's question", which is true by construction.
Lesson 03 kept going by adding news at each seam (Игорь, "a month later", "yet once Claude edited `prices.csv`"), and so
held three ideas: what each place gets, what moves with time, request against ban. 01 S5 (history unchanged), 02 S4 (a tool
nobody had mentioned) and 04 S4 (a cut answer, a timeout and batches under one heading) have the same seam. 04 S3 also asked an
exam item about `document` and `image` blocks before showing either.
Rule: For each seam, point to the line of output, log or snippet in the previous section that makes the reader ask the next
question. If the question needs a new fact, plant that fact in the opening, or the section belongs to another idea: move it out.

### 2026-12-24: "I ran every step" while two shown steps were not in the prototype or not what a learner would see (#770, judge_design round 1, pedagogy)
`t1.py` never runs the refusal of 01 S3. In `house.py` that refusal has empty `content`, so the old program would die with the same
`IndexError` that S4 presents as its discovery. In the 02 task, step 1 promises that `dropped` matches, but only a reader
that already returns an empty text for `incomplete` gets that, and step 1 does not ask for it.
Rule: Run each promised output with the program as the reader has it at that point, and with the most natural reading of the step
text, not with the reference that already knows the later steps.

### 2026-12-24: A documented error attached to a different cause, and a version range moved from a plugin dependency to a plugin (#770, judge_design round 1, accuracy)
01 S5 and `ccd-api-filtered-blocks` show a 400 after a filter that drops every `thinking` block. "Thinking with tool use" gives
the 400 for editing, reordering or dropping some blocks of a run; for dropping all of them it says "Claude loses that reasoning, even
when there's no error". The design read only the Errors page, which says a mismatch "can" give 400. Item `ccd-config-moves-by-itself`
gives a plugin the version `=2.1.0`; the docs have that range only on a dependency declared by a plugin.
Rule: For every error a story or stem shows, find the doc row whose cause is the story's exact action (all, some, edited), on the
feature's own page and not only on the errors list. In an option, name the object the doc puts the setting on.

### 2026-12-24: Keys pushed off both length ends piled up on one inner rank; items replayed the lesson's own case; an outcome clause met only by a distractor (#770, judge_design round 1, assessment)
The length rule forbade the longest and shortest key, so in `resilience-drill-quiz` six of eight single keys became the second
longest option and both Select TWO keys the middle pair: "take the second longest, for TWO the middle two" scores 8 of 10, a pass
with no knowledge. `ccd-res-prompt-from-chat` is the opening of lesson 03 (tables in claude.ai, plain paragraphs through the API), and
`ccd-config-everyone-and-hard` is 03 S5 with another file name, and its stem says that the text request fails. The 04 outcome says a
timeout and a 429 with `retry-after` are waited out and repeated; the only timeout item keys streaming and marks a retry wrong, and
`retry-after` is only in a distractor.
Rule: Score every fixed length-rank and position strategy against K for each quiz, not only the two ends. Set each item beside every
theory case of the module, not only its own lesson. For each verb and object of an outcome, name the item whose KEY shows it.

### 2026-12-24: The closing program gives the answer an earlier section rejected (#770, judge_design round 2, pedagogy)
04 S5 says that the 504 of letter 188 may simply time out again, so take the answer as a stream or send it as a batch. S6 then runs
`next_step` on 188, prints "wait with growing pauses, then retry" and calls it right, while quiz item 6 marks "Retry the same
request" wrong. The seam says "all four lines have an answer, put them into the program", but 101 is in no version of it.
Rule: When a last section collects the earlier answers in a program or table, put its real output for each case beside the
section that decided that case. Every case is there, with the same decision, or the text says where it is handled.

### 2026-12-24: A reference table brings names the story has not shown (#770, judge_design round 2, pedagogy)
03 S2 asks why CI missed the rating, which needs only `CLAUDE.md` and `CLAUDE.local.md`. Its table also lists `settings.json` and
`settings.local.json`, and one sentence says whose key wins, but the first settings key is shown in S3.
Rule: A table holds only rows that answer its section's question. A row whose file or term is shown later moves to that section.

### 2026-12-24: A docs heading for an error shown as the text of its `message` field (#770, judge_design round 3, accuracy)
04 S2 shows the 400 body of letter 047 with `message`: "Invalid file type". The Files API page uses these words only as the name of a
list entry ("Invalid file type (400): ..."). On the same page the entry "File not found (404)" has the body `message` "File `file_...`
not found.", so an entry's name is not the text the API sends. No page checked gives the real `message` of this 400.
Rule: A value shown inside an API body comes from a body printed in the docs or from a real response. A name from a list of errors
goes in the prose ("the docs call this error ..."), not into a field.

### 2026-12-24: One reason written for two different mistakes, true for only one of them (#765, judge_design round 1, accuracy)
Section 6 dictates for task.md: an empty string instead of the result, and a caught exception without `is_error: true`,
"В обоих случаях модель не узнает, что произошло". With the flag missing the model still reads the error text in
`content` (requirement 4 sends `str(exc)`); what it lacks is the mark that the call failed. The sentence is true for the
empty string only.
Rule: When one sentence explains several mistakes, check it against each mistake separately, using the data the model
would actually receive in that case.

### 2026-12-24: The scripted model's behaviour was attributed to the real API, in a case the API rejects (#765, judge_design round 2, accuracy)
Lesson 02 section 4 says that without either `append` the model does not see that the recipe was read, and that a real
model "скорее всего попросит рецепт снова". That holds only when both `append` lines are gone. With one gone, `tool_use` and
`tool_result` are no longer a pair, and the real API answers with a 400 error instead of a model response. The dry run
could not show this: `kitchen.py` counts roles and does not check pairs.
Rule: For every "a real model would ..." next to a scripted stand-in, write out the exact `messages` of each case and check
them against the API's formatting requirements first. A dry run on the stand-in is no evidence about the real API.

### 2026-12-24: A log line added to rule out distractors also stated the key (#765, judge_design round 2, assessment)
Lesson 02 Q2 gained "The log: one request to the model, no run of `save_note`" and its key is "The program never ran the
function": the stem says the answer, so no knowledge of who runs a tool is needed. Lesson 01 Q1 has the same shape: the stem
says the finished text was saved under the category name and the other kettles got it, the key repeats that detail, and none
of the three distractor details is in the stem, so the key is found by matching words.
Rule: After adding evidence to a stem, read the key against the stem alone. The evidence may rule out a distractor through one
inference, but it must not name the key's fact. In a "which detail explains it" item all options are details of the stem.

### 2026-12-24: One running example gave two sizes for the same text, and a drill used a lever before explaining it (#771 module 04, judge_design round 1, pedagogy)
Lesson 01 section 1 sets "four sentences = about 100 tokens". Sections 4-5 then call 100 tokens of text a cut answer, 200
the full one, and 100 the result of "не больше двух предложений". Lesson 04 item 1 offers batch as an option and section 2
rejects it "because the host is waiting", but that batch results come later is first said in section 3; the item also
gives token counts without the prices its split needs.
Rule: Walk every number of the running example through all sections against the first equivalence the reader is given.
For a worked item, list what each option and the split need (term, price) and put it in the stem or an earlier line.

### 2026-12-24: Two cache quiz plots contradict the cache lifetime and the per-prefix match (#771, judge_design round 1, accuracy)
03 q1 shows the symptom "next morning everything is written again" and keys the fix "rules first, two points". Overnight
the record has expired (5 minutes, 1 hour at most), so the keyed fix does not remove the symptom. 03 q5 puts only the
user's name into a tool description and says nobody gets reads, but that beginning is the same in every request of one
user, so the user's second request within the lifetime does read. The old stem also had the current time there.
Rule: For every cache plot, write the times of two consecutive requests and the exact beginning of each, then derive
written/read from match and lifetime. The stem's symptom must follow, and the key must remove it.

### 2026-12-24: A replacement exam item repeats a lesson quiz item option by option, and a "fixed" stem keeps its defect (#796 module 09, judge_design round 1, assessment)
plans/796-module-mock-exams.md part 5 gives A14 a new story (filing season, release freeze), but its four options are the four
of `ccd-deprecation-response` in 04/02 (works until the date; test the replacement early; old id redirects; same effort carries
over). A learner who remembers that quiz gets both keys without reading the freeze, which the design calls the deciding constraint.
B12 adds a cost per ticket "at those settings" to exclude Opus at a low effort, but option a names no effort, so it is still open.
Rule: For a new item, map each option to the nearest lesson quiz item, not only the story; two or more matches mean a new item is
needed, and the keys must change when the deciding constraint is removed. After a stem fix, retry the exact objection it answers.

### 2026-12-24: The check for forbidden phrases lists the few phrases already seen (#796, judge_design round 1, assessment)
Part 7.1 expects 0 of "частая ошибка", "урок называет", "правило курса" in the module. "урок прямо называет", "Урок называет", "Порядок
урока", "как требует урок 02/01" (B19, also missing from table 4.4) and every inline "(урок NN/NN)" pass it, and so does a phrase
broken by a YAML line wrap. The words of 4.3 are listed in one form, while the explanations use other cases.
Rule: A text check parses the file, joins the lines, and searches stems (`урок`, `курс`, `сегмент`) in a named scope with named
exceptions. Run it on today's text first: it must find every known case.

### 2026-12-24: Task steps never reach the pace rule, and a reading of 32 "Справка" parts has no stated time (#796 module 09, judge_design round 1, pedagogy)
plans/796-module-mock-exams.md 3.2 sends the learner to page B up to "Сложить две попытки", then to one row of "Записываться
или повторить", then to registration. The rule for 4 or more late items stands in the next section, which no step names, and
the row passed/passed says "nothing more". So a learner who follows the task registers without the timed run, while the
old page applied it in every row. 3.1 step 1 asks for "Справка" of all module 01-08 lessons in one list with the 60-minute
sitting; the lesson still says 85 minutes and the old line about what the 85 minutes cover was dropped.
Rule: Walk the task steps alone, without the theory, through every row of the decision table, with and without each extra
condition; a step must reach every rule. Every reading a step asks for is inside the stated minutes or named as extra time.

### 2026-12-24: Quiz map items fall to the stem alone, or to a cheaper method than the one they check (#771, judge_design round 1, assessment)
In plans/771-module-04.md both distractors of 02 q6 restate what the stem already denies (the plan under correction, the
date three months away), and 02 q5 and 03 q4 print the cause in the stem (old default high / new medium; 300 tokens / minimum 512).
02 q3 checks cost per completed task, but the cheapest total above the bar ($2.64) is the same option, so nobody has to divide.
03 q1 and q5 describe symptoms the key does not repair (records expire overnight; a user's own prefix repeats).
Rule: For every item, solve it three ways before fixing the map: from the stem without the theory, by the nearest wrong
method, and by applying the key to the stem's timeline. The first two must not reach the key, the third must remove the symptom.

### 2026-12-24: The lesson's own plot does what its quiz marks as wrong (#774, judge_design round 1, pedagogy)

Lesson 06/01 Q1 marks a pass count "on the letters used while tuning the instruction" as a wrong criterion, while section 7
accepts the third version on the same ten messages whose errors it was written to fix. In 06/03 item 3 the rerun was justified
by "the old counts used wrong answers", though the answers were right when that comparison was made.
Rule: For every wrong option and every stated reason, check the lesson's own plot against it, with the plot's dates in order.

### 2026-12-24: The drill item is solved with numbers the item does not give (#774, judge_design round 1, pedagogy)

06/03 item 1 states only 24 and 26 of 30, but every option is judged by a 4 to 2 split that appears after the item.
The learner is asked to solve it first and cannot use the shown reasoning.
Rule: Solve each worked item from its printed text alone; any deciding fact goes into the item, or the reasoning does not use it.

### 2026-12-24: Self-check claimed every joint holds without quoting both sides (#774, judge_design round 1, pedagogy)

Section 9 said each last line raises the next heading's question. 06/01 s1 ends on "what did we check" and s2 answers "what is
better"; s6 ends on a third version nobody has mentioned; 06/03 s4 ends on "more questions", which s6 answers, not s5.
Two sections (06/01 s7, 06/03 s6) also packed two and five ideas into 140 and 170 words.
Rule: In the self-check write, per joint, the last line, the next heading and the sentence that answers it, and list the
ideas per section; a section with more than one idea is split or cut before review.

### 2026-12-24: Wrong options that are right as written, and drill data that breaks its own premise (#774, judge_design round 1, accuracy)

06/02 Q7 marks "send a conversation id instead of the messages" as wrong, but the beta message threads feature does exactly that
(`thread: continue` plus `previous_message_id`). 06/01 Q1 asks which goal "can be checked" and marks a countable goal (36 of 40 on
tuning letters) as wrong. 06/03 calls 120 questions "about different pages", then item 3 has 12 of them on one rules page.
Rule: Answer the exact stem with each distractor and search the current docs for a feature that makes it true. Recheck every
later number in a plot against the property (independence, dates, totals) an earlier section relied on.

### 2026-12-24: The outcome map claimed coverage the quiz rows do not give, and a stem admitted its distractors (#774, judge_design round 1, assessment)
`plans/774-module-readable.md` maps O4 to all of L02 Q1-Q8, but every row asks for a fix or a layer, and none asks the
learner to name the failure mode, the first verb of O4 and of the exam objective. L01 Q1 asks "Which wording can be
checked?" while all three distractors can be checked too, and its tuning-set distractor is what the lesson's own third
version does. L03 Q2 replaced plausible distractors with three that need no theory. The deciding facts for L02 Q8 c,
L03 Q4 c (which side context rot is on) and L03 Q9 c (why a regex misses identifiers) are in no section row.
Rule: Map each verb of an outcome, not the outcome, to a question. For every row, put the stem's exact question to each
distractor, and write down the theory sentence that decides each option; a missing sentence is a forced content line.

### 2026-12-24: A made-less-obvious stem lost the fact that rules its distractors out (#774, judge_design round 2, assessment)
06/01 Q3 was reworded so that it no longer names the missing kind of case, and now says only that the lamp is controlled
"badly". New wordings and noisy-room requests are then also missing from the set and also explain the complaint, and s7b
itself teaches checking on new messages. 06/02 Q5 asks which edit helps "most strongly", while forcing a call on every
message removes the described symptom completely; its cost ("spasibo" opens the tool) is only in the theory.
Rule: After softening a stem, give each distractor the best case it can make from the stem alone. If it survives, add a
neutral fact to the stem that excludes it, and ask for the cause instead of the strongest effect.

### 2026-12-24: A split section was refilled with quiz-deciding sentences (#774, judge_design round 2, pedagogy)

06/03 s7 came out of the split of the old s6 as "old and new skill, two numbers side by side", then took in "what to do when the
suite drops after a model change" and "public tests do not replace it", because Q2 needs both. It is planned at 90 words; its
mandatory sentences alone take about 120, and the design's overflow rule allows no cut there, since section 6 names them all.
Rule: When a quiz option forces a sentence into a section, check it answers that section's question; if not, give it its own short
section or change the option. Draft the forced sentences of the tightest sections and count them before review.

### 2026-12-24: Making a stem less obvious made its distractors true (#774, judge_design round 2, accuracy)

06/01 Q3 no longer names the missing kind of case: the set passes, the family says the lamp is "controlled badly", and the
learner is asked what the set lacks. Requests from a noisy room (d) and other wordings (a) are also missing from the set and
explain the same complaint, so both are defensible while only b is the key.
Rule: After removing a hint from a stem, answer it again with each distractor. Close the others with a fact in the stem
(what the set already covers), not with a theory sentence about "the same kind".

### 2026-12-24: Main idea of lesson 01 covered five of its eight sections (#776, judge_design round 1, pedagogy)
The stated idea was "the model knows only what you wrote and what you returned". Sections 6 (who runs the tool) and 7
(ask a person first) are about what the program decides, and section 6 opened with a question the parcel story does not
raise. Section 8 gave three techniques (names, `action`, tool search) in 110 words, the last one with no example, although
a quiz item asks for it. The design saw the length (open doubt 2) but not the mismatch.
Rule: Beside each section row write which words of the main idea it proves. A row with none is merged, moved to
"Справка", or the idea is reworded. A technique that a quiz item keys gets an example in the text, not only a sentence.

### 2026-12-24: Simplified examples contradicted the lesson's own later facts (#776 module 05, judge_design round 1, accuracy)
Four examples said more or less than is true. 01 s3 concludes a schema cannot stop "Казань" because it is a string, but
`pattern` is supported with `strict` and the module's own practice contract uses one. 02 s1 presents a `tools/call`
without `_meta` as a normal request, and s6 of the same lesson says such a request must be refused. 03 s1 keeps only the
variable name `DUTY_KEY` in the file, and s2 says copying the folder copied the key. 04 s1 gives Claude Code its own custom
tool, but the tools reference says "To add custom tools, connect an MCP server".
Rule: For every example, write the general conclusion a reader will take from it, then check that conclusion against the
docs and against every later section, config and practice contract of the module. If the example is shortened, dictate the
sentence that says what was left out.

### 2026-12-24: A planned demo proved a quiz distractor right (#776 module 05, judge_design round 1, assessment)
02/1 keys stderr for a stray `print`; option 3 prints `{"log": ...}` as JSON and option 4 prints after the first answer.
Section 3 plays the client with `json.tool`, which accepts that JSON line (exit 0), and its row says only that the client
"gets clean JSON". No row holds the sentence that refutes options 3 and 4, and the design's list of deciding sentences omits it.
In 01/3 and 04/2 the key was the longest option and the only one repeating the stem's nouns.
Rule: Run each distractor through the section's own demo. If the demo accepts it, dictate the sentence that refutes it.
Measure word overlap with the stem next to length: a key that is both longest and the only match is reworded.

### 2026-12-24: Exam facts packed into the last sections of a readable lesson, with no example (#772, judge_design round 1, pedagogy)
The approved samples explain about one new thing per section and show its result. The #772 design does that in the first
sections of each lesson, then lists: 08/02 section 6 has six modes in 200 words, three of them one line each with nothing shown,
and carries 4 of 8 questions; 08/03 section 5 joins a turn limit and streaming; 08/04 section 4 has a hook, two exit codes, four
events and a limit in 230 words. Quiz keys rest on facts given only in half a sentence (merged `allow` lists in 08/01, before
lesson 02 explains `allow`; `Edit(folder/**)` in 08/02) or only in "Справка" (the mode name Manual). The main ideas of 08/03 and
08/04 do not cover their own last sections.
Rule: For each section, count the new terms and facts and write next to each keyed fact the example that shows it. More than
two or three new things, or a keyed fact with no example, means split the section, move the fact to the lesson whose idea it
serves, or put it in "Справка" and stop grading it. Then read the main idea against every section heading: a section it does
not cover is a second idea.

### 2026-12-24: Quiz stems gave away the answer, and three items copied a neighbour (#772 module 08, judge_design round 1, assessment)
plans/772-module-claude-code.md section 5. L03 Q3 states exit code 1, `is_error: true`, no `result` and an empty
`permission_denials`, so its stem rules out all three distractors and the key needs no theory. In L01 Q4 only the key
names a path from the stem's `recipes/**`; in L02 Q4 only the key does not start with the stem's `rm `. L04 Q1 offers the
note in capitals after saying the note is forgotten; L03 Q8 offers "only the talk" after "code included". Section 5 claims
no plot comes from the theory or the mocks, but L01 Q3 rebuilds ccd-mock1-subdir-claudemd (start in the root, only README
read, note ignored, same key, two of its distractors), L02 Q2 is the `git *` / `git status` example of 02 section 4 with
`docker`, and L02 Q4 is the `Bash(rm *)` / `/bin/rm` pair of 07/02 `ccd-bash-rule-text`.
Rule: Read each stem with its options and no theory: strike every option the stem's facts or a word match decide; at
least two distractors must survive. Then put each item beside the theory example, the mock item and the other modules'
quiz item with the same key fact; changing only the nouns is a copy.

### 2026-12-24: Short glosses dropped the exception the docs state, and a run flag that decides the result was left out (#772 module 08, judge_design round 1, accuracy)
plans/772-module-claude-code.md. 08/02 section 6 says `bypassPermissions` "asks nothing", but ask rules and critical `rm`
still prompt. 08/02 section 5 offers a hook as a ban for "any wording", while the docs give only the sandbox as independent of
the command text. 08/01 "Справка" says the "личный файл" does not count against `AGENTS.md`; `CLAUDE.local.md` does count, only
`~/.claude/CLAUDE.md` does not. Every model run of 08/04 used `--permission-mode acceptEdits`, which the design neither shows
nor lists as hidden, so its commands as printed would be refused by the rule 08/02 has just taught. 08/01 shows
`/context` where the run was `/context all`.
Rule: Beside each absolute in a gloss ("nothing", "any", "only", "does not count") write the vendor sentence with its exceptions.
For each shown command, diff it against the dry-run README and list every flag that is hidden; a flag that changes the
result is shown, never hidden.

### 2026-12-24: The story said something its own files and runs contradict (#772 module 08, judge_design round 2, pedagogy)
plans/772-module-claude-code.md section 3. 08/02 section 5 shows `deny-one-form.json` and lists "New: none", but the publication
passes only because that file also has `allow: ["Bash"]`, a form without brackets that no section explains. 08/02 sections 2
and 6 teach "no rule means ask, and `-p` refuses", yet 08/03 section 5 lets Claude open night.log in `-p` with no rule: that
reading needs no permission is said nowhere. 08/04 section 2 opens with "Claude не знал", while the quoted run warns about
exactly this edit. 08/04 section 4 never says how the call reaches the hook script or shows `old-file.json`. 08/04 section 6
has two hundred migrations while the next number is still 0002.
Rule: For each section, ask "why did this run end like this?" and answer using only what the reader has been told so far; every
key of a shown file and every input file needs a gloss. Then read the whole raw answer, not only the quoted part, and check
numbers and names of the story from the first section to the last.

### 2026-12-24: A judge's wording copied against the design's own ban list, and a try-it step without the file it needs (#772 module 08, judge_design round 2, accuracy)
plans/772-module-claude-code.md. 08/02 section 2 dictates "В обычном терминале он спросил бы вас" (wording from round-1 finding B2).
Since 2.1.283 a terminal session starts in `auto` by default, where a second model decides and nobody is asked; section 4 of the
same design bans "a terminal always asks", and the lesson's "Справка" says the opposite. The optional try of 08/04 tells the learner to
save only the hook script and `old-file.json`, but `protect_migrations.py` blocks only if `path.exists()`: without
`migrations/0001_customers.sql` it is silent and exits 0, not 2 as section 4 shows.
Rule: Check every dictated sentence, a judge's wording included, against the design's own "must not say" table and "Справка". For
every step the learner repeats, list the files the program reads or tests for and start from an empty folder.

### 2026-12-24: A distractor's "why wrong" contradicted the lesson's own theory, and one pair item had no live distractor (#772 module 08, judge_design round 2, assessment)
plans/772-module-claude-code.md section 5. L04 Q3 (advice needed when working on `emails/`, not in other talks) rejects the skill `/tone` because
"somebody must call it each time", but 08/04 section 3 teaches that Claude itself also calls a skill by its `description`, and mock A
`ccd-mock1-skill-user-invocable` keys a skill for this very need. So the skill is a second defensible answer. L02 Q8 pairs "approve each edit himself"
with `dontAsk` and "a laptop with production keys" with `bypassPermissions`: the names alone strike both wrong options, although section 5 claims
at least two survive in every row.
Rule: For each distractor, look up its "why wrong" in the planned theory and in the mock items on the same mechanism; if either says the option can do
the job, change the stem or the option. For a "choose two" item, check that both wrong pairs stay tempting when read by the mode or flag name alone.
