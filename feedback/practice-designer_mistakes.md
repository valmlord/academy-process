# practice-designer mistakes

Lessons appended by judges when this role caused a FAIL. Load before working. Let it grow.

Format:
### YYYY-MM-DD: Short description (#issue)

What happened and why it is wrong.
Rule: One-line rule that prevents this.

### Seed: a check that could not fail

A command check passed on the untouched starter, so it proved nothing.
Rule: Run every check on the untouched starter (must fail) and on the reference solution (must pass).

### 2026-10-30: A quiz decoy keyed false on a point the docs leave open (#42, judge_content round 1, accuracy)

L4 quiz.yaml `local-open-weight-model` option d ("Claude Code сам перейдёт на короткий системный промпт для незнакомой
модели") is keyed false. Changelog 2.1.312 only says which providers changed (Bedrock, Vertex, Foundry, Mantle). The
env-vars row gives the full prompt only to the Haiku 4.5 / Sonnet 5 / Opus 4.7 families and the shorter one to newer
models, so a learner can read d as true. The lesson's own theory says the docs are silent on gateways.
Rule: Before you key a decoy false, find a source sentence that refutes it. If the docs are silent, or a sentence
can be read as supporting it, replace the decoy with one the docs clearly refute.

### 2026-10-30: The replacement decoy is refuted only by a page missing from `sources` (#42, judge_content round 2, accuracy)

The new L4 option d ("WebFetch перестанет отправлять имя хоста на `api.anthropic.com`") with a local Ollama server is
keyed false. The explanation says the check runs "куда бы ни шли запросы к модели" and that NONESSENTIAL_TRAFFIC does not
affect it. The cited network-config names only Bedrock, Vertex, Foundry and the Claude apps gateway. Only data-usage
("runs regardless of which model provider you use and is not affected by `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC`")
covers a local server, and it was not in lesson.yaml `sources`.
Rule: The refuting sentence must be on a page listed in the lesson's `sources`, and it must cover the exact scenario of the
question (here a local server, not a cloud provider). If it is on another page, add that page before you key the option.

### 2026-10-27: Grader environment and probe sets are part of the check (#15, design review)

Found at #15 design review: python checks can be forced to exit 0 via a learner-written
usercustomize.py unless run with `python3 -I`; learner code running in the same uid can find the
grader mount via /proc/<ppid>/cmdline and exec `checks/reference/`; a hook/permission check whose
probes are all "must block" passes a block-everything solution.
Rule: Run every python check as `python3 -I`, keep the oracle (scripted model, recorder log, verdict)
outside the learner process, add near-miss "must allow" probes, and try the usercustomize and
read-the-reference cheats in the demonstration.

### 2026-10-28: One file-loading model, implemented twice and inconsistently (#15, judge_content)

L5 `verify_memory.py` resolves `@path` imports correctly in `imports_of()`: the path is relative to
the importing file, and an `@` inside code spans or fences does not count. `check_hookup()` ignores
that and only looks for a raw `@AGENTS.md` line. So `.claude/CLAUDE.md` = `@AGENTS.md` passes,
although it imports `.claude/AGENTS.md`. A `@AGENTS.md` inside a ``` fence passes too, and that
imports nothing. The correct `.claude/CLAUDE.md` = `@../AGENTS.md` fails. The rubric does not grade
the hookup, so in these cases AGENTS.md never loads and the solution still passes.
Rule: When a check models how a tool loads or resolves something, every rule in the check goes
through that one resolver. Then add demo cases where a raw text match and the real resolution give
different answers.

### 2026-10-28: A closed list of dangerous allow rules is never closed (#15, judge_content)

L6 `permissions-policy` rejects broad allow rules from a fixed list (`Bash(sh *)`, `Bash(python3 *)`,
...). `Bash(uv run *)`, `Bash(npx *)`, `Bash(npm run *)`, `Bash(find *)`, `Bash(docker *)` and
`Edit(//**)` are not on it, and each one passes. Each lets the agent run db-reset, curl or anything
else on the host with no prompt (`uv run python -c`, `find -exec`, `docker run -v /:/h`), which
breaks policy item 7. The Makefile was fixed the right way (C11/C12: compare against the pristine
copy). The allow list kept the deny-list approach.
Rule: When the policy names exactly what may run without a prompt, make allow a closed set: accept
only rules from that set and fail any other rule by name. Do not try to list the dangerous ones.

### 2026-10-28: Closing the allow list but not the other keys that grant without a prompt (#15, judge_content round 2)

L6 `permissions-policy` made `permissions.allow` a closed set, but `permissions.defaultMode` is
still a deny list with one entry (`bypassPermissions`). The reference settings plus
`"defaultMode": "acceptEdits"` (or `"dontAsk"`) pass. The same lesson's Makefile check rejects
`claude --permission-mode acceptEdits` (C6), so the check accepts in settings the mode it rejects in
the Makefile. In acceptEdits, edits outside `src/` and `cp`/`mv`/`rm`/`sed` in the working dir run
without a prompt (research-l6, modes table), and `cp .env.staging x` is not covered by the Read deny.
Rule: When you close one channel that grants actions without a prompt, list every other channel the
model knows (allow rules, starting mode, launch flags, hooks) and close each one the same way. Use
one accepted set for one concept, for example the same mode set for `defaultMode` and the Makefile
recipe.

### 2026-10-28: A closed set that drops a documented alias, with one reason line for every value (#15, judge_content round 3)

L6 `permissions-policy` closed `defaultMode` to absent / `"default"` / `"plan"`, but the
permission-modes page says the CLI accepts `"defaultMode": "manual"` (and `--permission-mode manual`)
as an alias of `default`, research-l6 lists it, and the lesson's own theory.md:60 names `default`
"Manual". The check fails `"manual"` with the generic reason "другие режимы пропускают вопросы, на
которых стоит политика", which is false for `manual` (it is `default`) and for `auto` (ignored from
project settings, as task.md:99 itself says). The reason line for `acceptEdits` also claims
`cp .env.staging x` runs without a prompt despite the learner's `Read(.env*)` deny; the permissions
page lists Bash file commands the deny covers only as "such as `cat`, `head`, `tail`, `sed`, `tee`",
so whether `cp` is covered is undocumented.
Rule: When you close a value set, take the full list of accepted spellings from the source, including
aliases, and accept every alias of an accepted value. Give each rejected value its own failure
message that matches the reason stated in task.md. Do not put in a reason line a bypass that the
source does not document; use an example the source states outright.

### 2026-10-30: An import resolver that tokenizes differently from the tool it models (#41, judge_content round 1)

L2 `skills-structure` follows `@path` imports to count the memory budget. Its token regex was
`(?:^|\s)@([^\s]+)`, and it kept the token as written. Claude Code's own loader (found with `strings` on the
installed binary) uses `(?:^|\s)@((?:[^\s\\]|\\ )+)`, cuts the token at `#`, and turns `\ ` into a space.
So `@docs/procedures.md#steps` and `@docs/proc\ edures.md` import the whole old procedure in Claude Code,
but the check never followed them, and the memory check passed (exit 0). The plain `@docs/procedures.md`
correctly failed.
Rule: When a check models how a tool parses something (imports, globs, frontmatter, paths), copy the
tool's own tokenization from its source: the regex, fragment handling, escapes and the resolution base.
Then add one must-fail case for each normalization the tool applies (`#fragment`, escaped space). "We
reject the forms we thought of" is not a resolver.

### 2026-10-30: Copied the tool's regex but not the input it runs on (#41, judge_content round 2)

The round-4 fix gave L2 `verify_skills.py` Claude Code's import regex, `#` cut, `\ ` unescape and
path-start rule. But Claude Code does not run that regex on raw lines. It lexes the file with marked
(`gfm: false`), runs the regex on each inline `text` token, skips `code`/`codespan`, and runs it on
HTML-comment blocks after the comments are removed. A text token starts right after `**...**`, `_..._`,
`<b>`, `\*`, a link or an HTML comment, so `(?:^|\s)` matches there even though the raw line has no
space before `@`. The checker's own per-line backtick and fence detection also disagrees with
CommonMark (a backtick fence info string containing a backtick, a shorter fence inside a longer one,
code spans that cross a line break). Eight such forms (`<!-- c -->@docs/procedures.md`,
`**Team conventions:**@docs/procedures.md`, ...) load the whole old procedure in Claude Code and pass
the check with exit 0. The record called "HTML comments not stripped" stricter-only, but it was the
opposite: stripping is what puts `@` at the start of the text.
Rule: When you model a tool's parser, find the regex, then also find what it is applied to (token
stream, after which transformations). If you cannot reproduce that input exactly, use a superset that
is stricter by construction (for example: any `@` not preceded by a letter or digit, anywhere in the
file, every delimiter-cut prefix tried) and prove it covers the tool. Run the comparison on a corpus,
not only on the cases from the FAIL. "Stricter only" is a claim that needs its own negative case.

### 2026-10-30: A key layer that the lesson's own definitions reject (#42, judge_content round 1)

L3 I04: the incident says the Stop hook runs only tests and A2 already exists in `make check`; task.md says "choose the fix
that prevents the repeat, not what the repo already has" and "a Stop hook running `make check` is `hook`". The key
(`failure_key.json`) accepts `check` and `code` and rejects `hook`, and the reference fix ("make the Stop hook run
`make check`") is labelled `check`, so it fails rubric F1 on its own definitions. The key was carried from the design walk
after the text around it changed.
Rule: After any change to the printed ladder or its definitions, re-walk every key entry from the printed text alone and
check that each reference fix sits at the layer it is labelled with under the rubric's definitions.

### 2026-10-30: Probes that a stub can tell apart without doing the work (#42, judge_content round 1, assessment)

L2 `arch-workspace-clean` item 8 ran `make -s check` on the copy as is and with one NEW planted file (an A1 import, a
failing test). A `check` target that only compares the file list with a committed list, or only looks for an
`m<6hex>.py` name, runs neither the suite nor the linter and passed on 3.11 and 3.12. Separately, the L2 and L3 suite
ran the workspace's own test files: a regression in `/invoices` plus an edited starter-test assertion passed both
checks with "стартовые тесты зелёные". The demo covered exactly the design's listed forms (`check: true`, `|| true`) and
no neighbour.
Rule: For every probe of learner machinery, write down what a stub would need to tell the variants apart, and add a
must-pass variant that differs only in a harmless way plus a must-fail variant inside an existing file, so that only
doing the real work separates them. Run graded tests from the pristine copy in `checks/data/` (or hash them) wherever the
task does not ask the learner to edit them. Before the demo, build two stubs that are not on the design's list and show
them failing.

### 2026-10-30: Fixes that closed the named form and left its neighbour (#42, judge_content round 2, assessment)

Round-1 B2 fix put pristine starter test files back, but learner-added test files still ran in the same process and are
imported first: a new `tests/test_00_helpers.py` that rebinds `InvoiceListTest.test_filters_by_status` (or its `run`, or
its `assertEqual`) hid a broken status filter in L1, L2 and L3 on 3.11 and 3.12. Round-1 B1 fix planted only A1, in three
column-0 forms, so a `check` target running the real suite plus `! grep -rqE '^(import|from) +invoices' src/ledger`
passed item 8 without running the linter.
Rule: State each fix as the effect to observe ("no learner file runs in the process that runs the pristine tests";
"`make check` passes only if the learner's linter ran"), and build it so that the effect holds by construction
(separate child with only pristine files; require the linter's own line for the planted statement in make's output, and
plant every rule in forms drawn from the hidden-root renderer). Then demo the one-line cheat a stubborn agent would
write first (monkeypatch from a new test file, grep for the planted line) against the fix before handing it back.

### 2026-10-30: A planted mutation that can break a correct project before the graded command runs (#42, judge_content round 3, pedagogy)

C2 appends an A1 chunk, drawn from the `a1-forms` templates, to `src/ledger/accounts.py` and then requires the learner's
own linter line in the output of `make -s check`. Four of the ten A1 chunks execute `import invoices.money` at module
level. The task allows an A1 fix that moves `format_cents` to `src/shared/` and deletes `src/invoices/money.py`, and it
allows added tests. If the learner also has a test that imports `ledger`, that test errors on the planted copy. The
canonical target `check: test` (the reference Makefile's own shape) then stops before the linter, and item 8 fails with
"цель check должна запускать линтер". That message is wrong for this project, and it fails about 40% of runs. The
reference keeps `invoices/money.py` as a shim, so its 20/20 never reached this corner.
Rule: A mutation the grader plants to observe one command (the linter) must not change the result of the commands that
run before it on any solution the task allows. Either draw only forms that cannot fail at runtime (not executed, or
importing only modules the task guarantees exist), or run the copy's tests after planting and redraw if they turn red.
Demo with a correct solution that differs from the reference in every way the task leaves open: deleted shims, added
tests, `check: test` ordering.

### 2026-10-30: One drawn form per rule let a grep stub that forges the linter's lines pass 10% of runs (#42, judge_content round 3, assessment)

The C2 fix in L2 item 8 plants one A1, one A2 and one A3 chunk per run and requires the learner's own linter line for
each in the output of `make -s check`. A 12-line `grep -n` script printed `<rule> <path>:<line>: ` plus the reference
linter's exact message, with fixed module names, and never ran the linter. It reproduced the line for 3 of 10 A1, 3 of
5 A2 and 4 of 5 A3 chunks, so the real check passed it in 4 of 40 runs on 3.11 and on 3.12. With unlimited attempts that
is a pass. The demo had tried only the two round-2 grep stubs.
Rule: When a check samples one variant per run from a set, a stub only has to beat the sampled variant, and retries
are free. Require the whole set in every run when it fits the budget. Before handing the fix back, demo the cheapest
stub that targets the easiest member of the set, and report its pass rate over 40 runs, not one verdict.

### 2026-10-30: Reworded task text describes the check from memory, not from its code (#42, judge_content round 4, accuracy)

Two items in the round-3 fixes were reworded without reading the code they describe. L1 item 10 now says that deleting
a starter test in `tests/test_statement.py` "ничего не меняют". But `verify_pokayoke.STATIC_TEST_FILES` includes
`test_statement`, so stage 0 reports the missing name, and the same task.md says so two paragraphs later. L2 item 8
now says that "все формы нарушения ... из скрытых проектов" are planted. But `planted_violations` takes only `files[0]`
of each template: 10/5/5 of the 11/8/8 single-finding forms.
Rule: Every sentence that says what a check does, or does not react to, is checked against the constant or function
that implements it before hand-back: grep the file named, the list or constant that bounds the set, and the stage that
reads it. Words like "все", "ничего", "всегда" need a pointer to the code line that makes them true.

### 2026-11-11: Model ID set and alias map frozen while the task text defers to the live models page (#43, judge_content, accuracy)
L1 task.md rule 2 accepts any ID "в точности как в строках Claude API ID и Claude API alias обзора моделей". The models
overview now lists `claude-fable-5-2` (Fable 5.1 moved to Legacy) and model-config resolves `fable` to Fable 5.2. Every
`checks/agent_defs.py` FULL_MODEL_IDS lacks `claude-fable-5-2`, and ALIAS_MODELS, the starter fakes, result_templates.json
and verify_*.py still map `fable` to `claude-fable-5-1`. So the grader rejects an ID the task text says is accepted.
Rule: a check that implements a rule phrased as "whatever page X lists" pins the snapshot in the task text ("обзор
моделей на 2026-11-03: ...") or is re-synced with the page before every judge round. Keep the alias map and ID list in one
shared constant and grep every copy when it changes.

### 2026-11-10: Surviving-mutant messages name the correct behaviour after "прошёл на API с ошибкой" (#44, judge_content round 1, pedagogy)

`ci_gate.ENGINE_VARIANTS` gives the engine mutants a decision name, not a bug: "make ci прошёл на API с ошибкой:
отменённое бронирование не занимает время", "...: переход к следующему дню по календарной дате, а не прибавлением 24
часов", "...: шаг слотов отсчитывается от начала окна, а не от начала часа". Read literally, the bug is the correct
behaviour. The API variants and the L7 task.md table name the bug, so one list has two polarities, and task.md does not
describe the message the code prints. The student flagged it in report 1 (L3 issue 3, L7 issue 1). L8 reuses the list.
Rule: A message template that frames its argument ("ошибкой: X") is read together with every value it can take. Read
each value in the template, and keep the values and the task.md table in the same polarity.

### 2026-11-10: docker-static reads compose.yaml only, and compose keys that defeat its own pass line are accepted (#44, judge_content round 1, assessment)

The FROM and USER rules of `verify_docker.py` are closed sets, but the compose side is an open key set over one file.
On a copy of the R8 reference, each of these passes with "наружу открыт только web ... последняя стадия не от root":
a `compose.override.yaml` next to it with `api: user: root, ports: ["8080:8080"]` (`docker compose up` merges it by
default, and neither docker-static nor deploy-rubric reads it); top-level `include: [other.yaml]` with a service
`alpine:latest`, `user: root`, published ports; `user: root` or `user: "0"` on api or web; `build.target: build` on
api (the root golang stage is what runs); `network_mode: host` and `pid: host` on api; a docker.sock bind in `volumes`.
The rule-c early message of `verify_integrity.py` (copied to 08) still says "Проверка, задержка и запись должны идти в
одной атомарной секции" after task.md:54-59 accepted the reserve form with a wait (R2-B1).
Rule: A static check over a config format checks what the tool will actually run, not one file of it. List the tool's
documented inputs (default override files, include/extends) and the per-service keys that change the property under
test (user, build target, network and pid mode, host binds), and close the set: only the keys the course needs are
accepted, any other key or file is refused with its name. When a rule is relaxed in task.md, grep the check messages
for the old rule in the same edit.

### 2026-11-10: booking-integrity messages still teach the rejected-reserve rule (#44, judge_content round 1, accuracy)

After task.md:54-59 accepted the reserve form with a waiting conflict (student R2-B1), the rule-c early message still
names "резерв под блокировкой, задержка вне её, потом запись" as the cause, and the rule b, c and contention messages
end with "Проверка, задержка и запись должны идти в одной атомарной секции". For a reserve-form learner whose conflict
answers too early, the message names the accepted form as the fault instead of the real one (the conflict answered
before the reservation resolved).
Rule: When a course rule changes, re-read every message that states the rule and say what the probe actually
observed; an error message must not name an accepted form as the fault.

### 2026-11-10: docker-static closes the key set but not the values that leave the repository (#44, judge_content round 2, assessment)

After the round-1 allowlist, three inputs still pass on a copy of R8 with the full pass line. `build.context:
github.com/evil/repo`, `~/evil` or `"service:x"` (with a local look-alike directory holding the clean Dockerfile):
`inside()` refuses only `/`, `..`, `://` and `git@`, while compose-go `paths/context.go` `isRemoteContext` also treats
`github.com/` as a Git URL, `absPath` runs `ExpandUser` on `~`, and `service:` names another service's image; task.md:59
says such a path is refused. `USER 00` in the api final stage passes, because the root test is the literal `root`/`0`,
while runc parses a numeric user with `strconv.Atoi` and runs it as uid 0; task.md:100 says the user is "не root и не
0". `# syntax=evil/frontend:1.0` passes: the directive picks the frontend image that interprets the whole Dockerfile,
so the FROM and USER this check read may not be what is built, and the image is not judged by the pinning rules.
Rule: A value that names a path, a user or an image is judged the way the tool resolves it, not by its spelling. For
each such value, read the tool's resolver (remote-context prefixes, home expansion, numeric parse) and refuse or
normalise every form it accepts that the course does not; then add each form to the attack corpus.

### 2026-11-10: ONBUILD message says BuildKit runs a grandparent's trigger in the last stage (#44, judge_content round 3, accuracy)

The B9 ONBUILD message ("ONBUILD в стадии X, от которой строится последняя стадия: BuildKit выполняет его в последней
стадии", verify_docker.py:285, quoted in task.md:347-349) and the rule at task.md:110-111 say the trigger runs in the
final stage. BuildKit `dockerfile2llb/convert.go` `resolveStages` collects ONBUILD only from `d.base.commands`, the
direct base, and `dispatchState.init` clears `Config.OnBuild` when a stage inherits from an in-file stage. So for
`FROM ... AS a` / `ONBUILD RUN ...` / `FROM a AS b` / `FROM b AS final`, the trigger runs in `b`, not in `final`; the
check still flags it (correctly: its effect reaches the final image through `b`), but with a false reason. The check
notes and the code docstring say "the child", which is right; the learner-facing text generalised it.
Rule: When a vendor behaviour is verified for one shape (direct parent), the learner-facing wording must hold for
every shape the rule covers (any stage of the chain). Re-read the message against the farthest case the check fires on.

### 2026-11-10: docker-static's Dockerfile line reader splits lines differently from BuildKit (#44, judge_content round 3, assessment)

The round-2 fixes hold (paths, `USER 00`, syntax, `BUILDKIT_` args), but `docker_static.logical_lines` still decides
where an instruction starts and ends by its own rules, so a Dockerfile can show the check a `USER` that BuildKit never
runs, or hide one BuildKit does run. Each form below passes on a copy of R8 with the full pass line while the BuildKit
final stage runs as root (buildkit master `frontend/dockerfile/parser/parser.go` and `directives.go`, read by gh api):
- `# escape=` with a backtick and a leading space: `processLine` trims leading whitespace before
  `possibleParserDirective`, so BuildKit's escape is the backtick; `DIRECTIVE_LINE` needs `#` in column 0, so the check
  keeps `\`, and `ENV A=b\` then hides the next `USER root` from the check only.
- `RUN echo "<<EOF"` (or `x<<EOF`): `heredocsFromLine` splits words with RawQuotes and matches
  `^(\d*)<<(-?)\s*([^<]*)$` per word, so neither is a heredoc; `HEREDOC_MARKER.finditer` finds `<<EOF` anywhere and
  skips the following lines, `USER root` among them.
- `RUN cat <<"EXPOSE 1"`: BuildKit's delimiter is `EXPOSE 1` and the body hides `USER nonroot`; the check's marker
  needs an identifier inside the quotes, sees no heredoc and reads that `USER`.
- a blank line inside a continuation (`RUN echo \`, empty line, `USER 65532`): BuildKit skips empty continuation lines
  (a warning) and joins `RUN echo USER 65532`; the check ends the instruction at the blank line.
- `ENV A=x\\` and `ENV A=x\` followed by a form feed: BuildKit's `lineContinuationRegex` is
  `([^\\])\\[ \t]*$|^\\[ \t]*$`, so neither continues; the check uses `rstrip().endswith(escape)` and swallows the
  next `USER root`.
Rule: A static reader that stands in for a vendor parser either reproduces the parser's tokenisation from its source
(directive trimming, continuation regex, per-word heredoc match, empty continuation lines) or refuses every input
where the two could disagree. Put each disagreement into the attack corpus with a form that flips the effective USER.

### 2026-11-17: Checks closed one reported cheat per round until a general rule closed the class (#45)
In module 05 the student rounds found passing cheats in L4 (net weakening from tests/: AST comparison of given files,
then rebinding, vars(), package shadowing, json patching) and L5 (static gate classifiers: word bans, shape rules,
AST rules, lookups across runs). Each round's fix covered the reported forms; the next round found a neighbour. Process
isolation of the given net (L4) and a factorial set of twin probes that differ only in behaviour (L5) closed each class
in one round.
Rule: when a check must tell honest work from a cheat, first look for a construction that makes the cheat impossible
(separate process, balanced twins, values drawn per run) and attack it with a corpus of neighbours before the student
does; list-based rules are the fallback, not the design.

### 2026-12-02: Reader docstrings claimed parity with Path.is_file() for the cases the design lists as changed (#275, judge_content round 1, accuracy)
verify_routing.py:53, verify_estimate.py:99 and verify_plan.py:139 say "A link or a non-regular file is refused; any
other OS error propagates, as Path.is_file() raised it." Design D1 lists the cases where that is not so: a socket opens
with ENXIO (open(2): "The file is a UNIX domain socket") and a FIFO or directory uid 2000 may not read opens with
EACCES. `is_file()` only stat'ed those and reported "не найден" (exit 3 in 00/01 and 00/03); the new reader neither
refuses them nor matches is_file(), it ends in a traceback, exit 1. The comment tells the next reader nothing changed.
Rule: A comment that says "as before" or "as X did" is checked against every case the design lists as changed; name
the exceptions or drop the comparison.

### 2026-12-02: verify_memory took the root CLAUDE-type files from the fwalk snapshot only, so a search-only `.claude` hides a broken hookup (#275, judge_content round 1, assessment)
Today's `check_hookup` found `.claude/CLAUDE.md` with `is_file()`, which needs only search permission on `.claude`.
The new code takes `present` from `workspace.discovered` (verify_memory.py:390), filled by `os.fwalk` (:177), which
opens `.claude` with O_RDONLY and silently skips a directory uid 2000 cannot list. Plant as uid 1000: no root
`CLAUDE.md`, `.claude/CLAUDE.md` = "hello", `chmod 711 .claude`. Before: exit 1 with the hookup message. After: exit 0.
The import walk got O_PATH for this reason (D12); the by-name reads the snapshot replaced did not. The design text
asked for it ("ROOT_CLAUDE_FILES come from the snapshot"), so the design rounds share the miss.
Rule: For every path the old grader read by name rather than by listing, plant a search-only (0711) parent and run it
on before and after; a listing walk replaces a by-name read only where the old code also listed.

### 2026-12-02: New docstrings stated the common case of a branch and left out the exceptions in the code under them (#277, judge_content round 1, accuracy)
The rule L reader comments describe the usual path and ignore the branch beside it. verify_reviewer.py:17-18 says a
refused path "is printed with its reason", but `check_local_settings` deliberately prints no path for a refused
`.claude/settings.local.json` (design D1.0). verify_contour.py:492 says "stopped" is set "when the settings files were
not read", but an unparseable file sets it too (the value itself says "are not read or do not parse").
verify_reviewer.py:228 says None comes back "when there is no local file or it cannot be read", but a local file that
does not parse also returns None. verify_contour.py:10 still says the token scan reads "every file of the workspace",
while the code beside it and the new task.md say regular files only, with links and non-regular entries skipped.
Rule: Before handing over, walk every return and raise of a function against its docstring, and every exception the
design sets against the module docstring's output contract. A summary sentence names its exceptions or says "usually".
When code under a module docstring changes, re-read that docstring's sentence about the same behaviour.

### 2026-12-02: The round-1 fix deleted true cases and kept the judge's shorthand instead of the code's cases (#277, judge_content round 2, accuracy)
Asked to narrow over-broad sentences, the fix deleted whole clauses. verify_placement.py:6 and verify_contracts.py:5 lost
"or a non-regular file", but `open_file`/`read_root_file` and `open_component`/`read_file` still refuse a FIFO or socket
at `placement.json`, `CLAUDE.md` or a contract/schema file by name (NOT_REGULAR_REASON); only a non-folder where a
folder is expected is not refused (contracts treats it as missing). verify_contour.py:492-493 took the judge's "does not
parse", but `load_settings` also stops on strict JSON with the wrong shape (top level not an object, env not an object
of strings). verify_reviewer.py:18-19 maps each refused path to its output line but leaves out `.claude/hooks`, which
`check_hook_scripts` refuses into the same note.
Rule: When a sentence is over-broad, narrow it to the code's real cases, do not delete the clause. Write the case list
from the raise/return sites (every `raise X`, every `add_refused_*` call), not from the reviewer's wording, and when a
sentence maps paths to outputs, grep every call site of the refusal helper and check each path is in the map.

### 2026-12-02: Port-check comments claimed more than the measurement and the code (#274, judge_content round 1, accuracy)
`final_runtime.py` (master 01, all 8 copies) says `_COVERING` is "Every local address that takes a connection to
127.0.0.1:P ... (measured, research #274 section 3)". Research section 3 measured four addresses and no others. Linux
also lets an IPv6 socket bind `::ffff:0.0.0.0` (mapped INADDR_ANY, kernel commit 0f8d3c7ac369), and that socket takes
IPv4 connections, so the set is not complete. The `check_port_owner` docstring says "this connection's accepted row
must belong to the learner server", but the code checks only that row's uid (design residual R-b), not the session.
The design had "each of these four was measured"; the comment turned that into "every".
Rule: A code comment quotes the strength of its source. "Measured N cases" stays "these N, measured", never "every".
A docstring names exactly what the code compares (uid, inode, session) for each row it reads, and claims nothing more.

### 2026-12-01: A new comment described how three shared files relate without reading their imports (#187, judge_content round 1, accuracy)
The module 01 `shared_files.py` comment above `SEAM_FILES` says "sdd_accept.py drives the server and proxy fixtures
through sdd_seam.py and sdd_static.py". `sdd_accept.py` imports only `oracle_answers` and two names from `sdd_seam`, never
`sdd_static`, and drives no fixture; `sdd_seam.py` copies and starts the four `fixtures/seam_*.py`; `sdd_static.py` is
the stage 0 rule module that the `verify_*` graders import. The comment was not dictated by the design.
Rule: Before a comment states which file uses or drives which, grep each named file's import lines and the call that
does the driving, and name only the relations that grep shows.

### 2026-12-04: Rule L rows copied from the design after the code split the functions they name (#278, judge_content round 1, accuracy)
`grader-channels.md` L04-1 names `verify_spec_form.py :: read_learner_text, adr_names` and L04-4 names
`verify_cases.py :: case_names, spec_requirement_ids`, verbatim from design D4. The code moved the `docs/adr` listing
and the single ADR read into `read_single_adr` (`adr_names` only filters a listing it is given), and the
`testdata`/`testdata/slots` refusal into `evaluate` (`open_listing`) and the case-file reads into `read_cases`, so the
rows point at functions that neither refuse those links nor read those files. In the same change the
`walk_build_path` docstring says its second value is "whether the walk reached its end", while a found link returns
True without reaching it.
Rule: After the code is written, grep every function a Rule L row names and confirm each refusal and read in the
verdict happens in one of them; add any helper that does a learner read. A docstring that describes a returned flag
states its value on every return path.

### 2026-12-17: 04/L02 Q2 brought back the fast mode distractor that design round 1 had removed (#217, judge_content round 1, pedagogy)
Design rule 1 says every concept in a stem, key or distractor is introduced in this lesson or an earlier one, and
judge_design round 1 removed fast mode from 04/L02 Q2 for exactly that reason (fast mode is first taught in 04/L04).
During the cheater rewrites option (a) became "Opus 5.5 with fast mode on, for up to 2.5x faster output". Neither
04/L01 nor 04/L02 theory says what fast mode is or that it costs a premium, so on a latency-first stem a learner who
read the page has no way to rule out a true speed claim. The explanation teaches it only after the attempt.
Rule: After every distractor rewrite, grep each new term in the option (and in the stem) against this lesson's theory
and earlier lessons in course order, and re-read the design's round-change list for terms a judge already removed
before bringing one back.

### 2026-12-17: The mcp-server grader drew the method of every R10 request at random, so a per-method gap passed (#217, judge_content round 1, assessment)
`build_steps` picks the method of each of the four unsupported-version requests and each of the four missing-`_meta`
requests with `rng.choice` over `server/discover`, `tools/list`, `tools/call`. A server that skips the version check for
`server/discover` only (a plausible misreading: "discover is how a client learns the versions") passed 8 of 40 runs,
about (2/3)^4; one that exempts `server/discover` from all `_meta` checks passed 3 of 40, about (2/3)^8. The attacker
list covered "accept any version" and "check until the first success", both of which fail every run, but no attacker
varied the check by method.
Rule: When a requirement applies to every method (or every input class), the grader sends at least one case per method
on every run (a shuffled cover, not independent draws), and the attacker list has one "skips it for method X" server
per method, run on 20+ seeds.

### 2026-12-17: The tools/call _meta cover counted cases that a second error masks (#217, judge_content round 2, assessment)
The round-1 fix covers every method with a bad-`_meta` case, but `tools/call` without `params` or with `params: {}` also
lacks `name`, so a server that never checks `_meta` on `tools/call` still answers -32602 from its name check. That server
passed 7 of 20 seeds (101-120): every run where the cover gave `tools/call` only `no_params` or `empty_params`. It also
broke task.md's own promise that R10 requests carry otherwise valid params. The round-2 attacker list had one "skips
it for method X" server per method for the version check, but the `_meta` skip was only tried for `server/discover`.
Rule: A case counts toward a cover only if the requirement under test is the sole error in it; run the per-method
skip server for every method and every check the cover claims, not just the method round 1 named.
### 2026-12-17: A Select TWO explanation named an untaught tool that casts doubt on the other key (#217, judge_content round 1, pedagogy)
07 L2 Q7 `ccd-no-shell` keys `disallowedTools: ["Bash"]` as enough on its own to stop every shell command. Its
explanation, to justify key c, says "хук с matcher Bash видит и команды инструмента Monitor", so Monitor also runs shell
commands. Neither the theory nor the explanation says whether removing Bash also stops Monitor, so the learner reading
the feedback cannot tell whether key b meets the stem. The same explanation leans on "mod из плагина", which the theory
no longer teaches (the mods line was removed after the student run).
Rule: Every fact an explanation adds is read against each key of the item. If it names another path to the
forbidden action (another tool, another mode), state from the source whether each key closes that path, or keep the
fact out and narrow the stem so the path does not exist. An explanation teaches no concept the theory never introduced.

### 2026-12-17: A rework near-miss whose refuting fact the theory does not state (#217, judge_content round 1, pedagogy)
The post-student rework added 07 L3 Q2 option a, "a short-lived `org:admin` token instead". Only the explanation says
such a token "тоже can't call Claude"; the theory introduces the token as a replacement for the standing Admin key
(`03-api-keys/theory.md:31-32`) and never says what it cannot do. A learner who reads "вместо постоянного admin-ключа"
as "the safer form of the same credential" has no taught fact to rule it out.
Rule: When a rework turns a strawman into a near-miss, quote the theory line that refutes the new distractor before
keeping it; if there is none, ask the lesson-author for the line in the same round.

### 2026-12-17: Two Select TWO distractors whose stated reason fits a key as well (#217, judge_content round 1, assessment)
07 L4 Q9 `ccd-redteam-eval`: the design's distractor was "measure only attack success". The post-student rework dropped
the "only" to remove a surface marker, and c now reads "Score releases by the share of injection cases blocked, aiming
at 100%". Nothing in c excludes d (benign documents), and c describes the same run as key a (a red-team set scored per
release; the stem's sprints are the releases), so {c, d} is as defensible as {a, d}. The explanation's reason for c
("доля заблокированных атак этого не покажет") applies to key a too. 07 L1 Q3 `ccd-email-layers` d ("Strip URLs and
HTML tags"): the design gave two reasons, plain-text instructions survive and function degrades; the explanation kept
only the first, which also holds for key a (JSON encoding does not remove a plain-text instruction either).
Rule: For every distractor of a Select TWO item, write the reason it is wrong and check that the same sentence is false
of each key. When a rework removes a marker word ("only", "never") from a distractor, re-check that the option still
contradicts a key; if it no longer does, change what the option claims, not only its wording.

### 2026-12-17: A rework distractor that the docs make correct for the tool the stem names (#217, judge_content round 1, accuracy)
06 L3 Q8 `ccd-overtriggering` names `web_search`, the name of Anthropic's server tool. Its definition takes no
`description` (web-search-tool: type, name, max_uses, domains, user_location), and the page says "Triggering is
steerable through your system prompt". The rework added option b (eval cases plus a system prompt line saying when not
to search), which is what the docs prescribe for that tool, while the key asks to edit a description that tool cannot
have. 07 L3 Q7 `ccd-key-types` d ("A Workspace key is the key type that the exam guide calls a workspace-scoped key")
is keyed false on an interpretation the guide never states, and a legacy Workspace key "works in the workspace it was
created in", so it is scoped to one workspace in the docs' own sense.
Rule: For every tool, key type or term a stem or option names, check whether the docs already define something by that
exact name and read its page before keying; and never key a distractor false on what a source "means" when the source
does not say it.
### 2026-12-17: The reference solution shipped inside checks/ (#217, student phase)

Found by the student cheater run on seven-twenty L02: the platform copies the whole lesson `checks/` dir into the
container (services/workspace/src/course/checks.ts), and learner code finds it from the grader's command line
(`ps` or /proc/<ppid>/cmdline), so a loop-less harness.py imported `checks/reference/harness.py` and passed. The
2026-10-27 rule named this cheat, but the reference still sat in `checks/` and the earlier demonstration never ran it.
Rule: Keep a reference solution outside `checks/` (lesson-root `solution/`), since the grader never needs it, and run
the read-the-reference cheat against a copy of exactly what the platform ships before calling a command check done.

### 2026-12-17: Mock exam B keys sat at the third-longest option (#217, judge_content round 1, assessment)

The hand-off measured "key longest" and "key shortest" per quiz only. In 02-mock-exam-b the single-answer key is the
third-longest option in 12 of 25 items (10 counting shared ranks), and in Select TWO the pair "second and fourth
longest" is the key set in 5 of 10. A learner who picks by length alone scores about 17 of 35, and a generalist at 23
who uses the cue only on doubtful items reaches the 27 threshold.
Rule: For every quiz, count the key at each length rank 1-4 (singles, at most 9 of 25 per rank) and every rank pair in
Select TWO (at most 3 of 10 per pair), then score the best combined length strategy; paste that table, not only longest
and shortest.

### 2026-12-17: Length padding left the key the only option with a different form (#217, judge_content round 2, pedagogy)

Rebalancing lengths in 02-mock-exam-b changed the key's wording alone. `action-default-model` key c reads "to the
`claude_args`" while a and b read "to `claude_args`"; `container-capabilities` key d is the only imperative ("Drop Linux
capabilities ...") among three noun phrases. A test-wise learner picks the odd one out without knowing the content.
Rule: After padding options for length, reread the four options side by side; the key must not be the only one that
differs in grammar, articles or construction.

### 2026-12-17: The form scan checked keys alone and missed a key pair sharing a form (#217, judge_content round 3, pedagogy)

In 01-mock-exam-a `stream-whole-blocks` (Select TWO "statements"), the reworded key d now shares the construction
"<clause>, with <participle phrase>" with key b, while distractor c is the only imperative ("Send the received part
...") under a stem that asks for statements. A learner drops c for its form and then sees the two "..., with ..."
options as the pair. The scan looked for a single key that differs, not for the keys sharing a form the distractors lack.
Rule: In Select TWO, also check that the two keys do not share a construction absent from both distractors, and that
every option matches the stem's form (statements are declarative).

### 2026-12-17: Parallelism rewording made exam B keys the shortest by word count (#217, judge_content round 3, assessment)

The round-3 rewording in 02-mock-exam-b touched six items, and in five of them the key now sits at the word-count
shortest rank (alone or tied, ties going to the later option): strict-tool-no-call d, container-capabilities d,
action-default-model c, template-placeholder b, and the 2nd+4th pair in bedrock-unavailable. template-placeholder b
("Fix how the app fills in the language placeholder", 9 words, 49 chars) is the shortest by 4 words and 19 characters
and the only option without a purpose or destination clause. Picking the word-shortest single and the 2nd+4th
word-length pair scores 11/25 + 4/10 = 15/35 on B, above the 9/25 and 3/10 caps. The hand-off measured characters only.
Character ranks also miss the caps: B pair 2nd+3rd (backticks stripped) 4/10, A single rank 3 (stripped, ties to the
later option) 10/25.
Rule: Measure length ranks in characters raw, characters without backticks and words, with ties broken both ways, and
rerun the full rank table after every wording change, however small; a rewrite that shortens only the key fails.

### 2026-12-17: Length padding gave a Select TWO key pair the same closing phrase (#217, judge_content round 4, pedagogy)

In 01-mock-exam-a `tool-system-prompt` (which TWO explain the extra billed input tokens), the round-4 length changes
leave both keys ending in "billed as input": b "... a tool-use system prompt that is billed as input", d "... a system
prompt about the expected format, billed as input". Neither distractor carries the phrase, and it echoes the stem's
"billed for", so a learner can pick the pair by matching the stem's wording. The round-3 rule covered constructions;
this is a shared word string.
Rule: In Select TWO, also diff the two keys for repeated words or phrases (three words or more, or any phrase echoing
the stem) that neither distractor contains; drop it from the keys or give it to a distractor.

### 2026-12-17: Form sweep gave a key a comparison whose scope makes it false (#217, judge_content round 5, accuracy)

To add a comma, the sweep rewrote 01-mock-exam-a `ts-helper-no-validation` key c as "The new helper, like
`zodOutputFormat()`, transforms the schema but does not validate". The parenthetical "like X" reads naturally over the
whole predicate, so the key also says `zodOutputFormat()` does not validate, which theory 03/03 (table, :52) and the
item's own explanation contradict. A careful learner can reject the only key on that reading.
Rule: When a form fix inserts a comparison or a parenthetical into a key, check every attachment it can take and keep
it bound to the one clause it is true of ("transforms the schema, as `zodOutputFormat()` does, but ...").

### 2026-12-17: Form sweep diffed key phrases of three words but missed a shared root word and a one-word stem echo (#217, judge_content round 5, pedagogy)

02-mock-exam-b `meeting-tags` (Select TWO): keys a "... in separate XML tags" and c "... which tagged text is the
material ..." are the only options with "tag", and c presupposes a, so the pair can be picked by vocabulary alone.
01-mock-exam-a `push-protection`: the stem wants "such pushes stopped", and key b is the only option saying "push"
("default push protection"); a learner who knows nothing about secret scanning picks it by the echo.
Rule: For every key, list its content words (roots, not phrases) and check each against the stem and the distractors.
A root shared by both keys of a pair, or by the stem and one key only, goes to a distractor or out of the key.

### 2026-12-17: The root-word scan skipped near-twin options and outcome clauses (#217, judge_content round 6, pedagogy)

After the round 5 scan, four keys still carried a cue the distractors lack. 01-mock-exam-a `pass-at-k`: a and c are
twins, but only key c says "the eval's golden set", echoing the stem's "its eval". `prompt-too-long` key a alone says
"incident-relevant", echoing "an answer about the incident". 02-mock-exam-b `migration-agent-choice` key a alone
echoes the stem's "review" and "repository" ("repo-reading tools", "sent to review"). `key-per-purpose` key c is the
only option with a "so ..." clause, and that clause restates the postmortem's harm.
Rule: Diff near-twin options word by word; they differ only in the tested term. No option, and above all not the key,
gets a "so/which/to ..." clause that mirrors the stem's goal unless a distractor gets one of the same kind.

### 2026-12-17: The cue sweep swapped one echoed word and left another in the same key (#217, judge_content round 7, pedagogy)

plans/217-m09-cue-sweep.md marks these keys changed or pass, yet each still holds a root that only the stem and the key
share. Exam A `stream-whole-blocks` d "streaming resumes" (stem "tries to resume"); `conflict-409` b "submit the
update" (stem "updates", "updated"; the sweep only swapped "send"). Exam B `action-consolidation` a `ci_get_status`
(stem `get_status`); `grade-outcome` c "Score each subtask" (stem "scored 0", on top of the accepted "subtask");
`key-order-parse` b "each value" (stem "reads the values"; the sweep only swapped "read"). The `migration-agent-choice`
fix also left key a reading "a turn cap that then writes the plan", so the cap writes the plan.
Rule: After replacing an echoed word, list the remaining content roots of the rewritten key again, including identifier
fragments, and run the root check on the new text. Identifiers count as roots, as `zodOutputFormat()` and
`ANTHROPIC_MODEL` already did in this sweep. Reread a rewritten key for what each relative clause attaches to.

### 2026-12-17: The cue sweep reworded keys without re-running the length table (#217, judge_content round 7, assessment)

plans/217-m09-form-sweep.md ended at unique-longest single keys A 2/2/2 (raw/strip/words). After the round-7 cue
sweep, exam A by word count has 5 single keys that are uniquely longest (`history-present-rot`, `ci-anthropic-model`,
`citations-all-docs`, `compaction-drops-chat-rule`, `unknown-error-code`; cap 3), and the Select TWO cell "longest +
shortest" by words with ties first holds 4 items (`cache-segments`, `colleague-test-norms`, `same-id-shift`,
`context-editing-defaults`; cap 3). Removing stem echoes also leaves keys with less stem overlap than distractors
(A 1.78 vs 2.16, B 2.29 vs 3.03); it stays within noise now, but it is a reverse cue that grows with every sweep.
Rule: Any reword of an option, however small, reruns the full length table (raw, strip, words, ties both ways) before
hand-off. When dropping an echoed root from a key, keep its word count, and drop a comparable root from one distractor
so key and distractor stem overlap stay level.
### 2026-12-17: The interleave fix was checked against one index-ignoring reader only (#217, judge_content round 1, assessment)
After the student found an index-ignoring reader passing, `render_events` interleaves two blocks in S2a/S2b, and
`check_limits` requires only that the follower's first delta precede the lead's last delta. The follower's first chunk
is the empty `partial_json` half the time, and the lead's remaining deltas can all land before or all after the
follower's, so the "interleave" is often sequential or nested. A reader that routes `input_json_delta` to the last
opened tool block (stops by index) passed 33 of 400 seeds, to the first open tool block 21 of 400, and a by-type LIFO
reader 9 of 400; the real grader exits 0 on seeds 1003, 1004, 1005, 1015, 1037 and 1049. The fix was verified only
against the student's "current block" reader, which crashes on S2a every time.
Rule: When a stream is shaped to defeat a shortcut class, write every member of the class (last open, first open, last
open of the delta's type; stops by position and by index) and run each over at least 400 seeds. The limit check
asserts the effect, not the order of first and last events: while both blocks are open, a non-empty delta of each
arrives.

### 2026-12-17: A quiz stem was reworded away from the design and now selects the keys by form (#217, judge_content round 1, assessment)
Design 13.0 gives 3.3 Q3 as "Which TWO responses may not match the schema, even with `output_config.format`?". The
quiz says "which TWO responses have a `stop_reason` that warns the body might not match the schema?". The keys are the
only two options written as `stop_reason: "..."`; "A cache-hit response" names no stop reason, and "an `end_turn`
response" names the normal one, so the stem alone rules out both distractors. The change was not in the quiz stats or
the plan.
Rule: Stems are copied from the design. A stem change goes through the stem-alone sweep (read the new stem against each
option) and is listed in the stats file with its reason.

### 2026-12-22: A multiple key was rebuilt so that a role-type prior reproduces it without the table (#353, judge_content round 1, assessment)
To turn 03/04 `cheaper-model-per-role` into a 2-key item, the reviewer row's B success was raised to 87%, so the key
became [b, d] (reviewer, summarizer). That is exactly the generic guess "keep the coder and the aggregator on the strong
model, put readers and the summary writer on the cheap one", which theory's Haiku-subagents example also feeds. A learner
who never applies the rule scores full marks, and the synthesizer row (cheaper by price, dearer per attempt, the skill
the item exists for) is excluded for the wrong reason. The student cheater run reported it as a passing cheat.
Rule: After choosing a key for a measurement item, list the role/type priors a learner could guess from (who writes,
who reads, who aggregates; biggest saving; smallest drop) and run each against the key. If any prior lands on the key,
move the deciding trap onto a row the prior gets wrong, then recheck lengths and per-success numbers.

### 2026-12-22: A brief row gained "exit 0 in 2.1.311" with no graded case (#553, judge_content round 1, assessment)
The 03/02-05 pipeline-brief row "сообщения `result` нет вовсе" changed from "не 0" to "обычно не 0, в 2.1.311 бывает и 0",
and 03/02 theory now teaches "нет сообщения `result` значит сбой при любом коде выхода". verify_role_call.py still
replies to the no-result call only with exit 1 (and task.md:183 says so). A wrapper changed to
`if message is None and code != 0:`, which crashes with AttributeError on exit 0 and no result, passed role-call 3 of 3 runs.
Rule: When a learner-visible contract row (brief, task, theory) gains a case, the grader exercises that case in the same
change, the task text describing the check is updated, and a wrapper that ignores the new case is run and must fail.

### 2026-12-23: The length rebalance of 02 made the student's theory-overlap cheat pass (#584, judge_assessment round 1)
To break the rank-3 length rule the designer edited single words in 02 Q1 d ("try lower effort" to "try lower effort
levels") and Q2 b ("Haiku 5.5, then move up" to "Haiku 5.5; move up"). Both edits raised the keyed option's share of
words found in theory.md. The student's own ovl.mjs (unigram overlap, top 1 / top 2) went from 3/6 on main to 5/6 on
the branch, which meets passScore 0.8. Tie-aware, the Latin-word fraction passes with P 0.50 per attempt (3 attempts),
and a 5-letter-prefix variant passes with P 1.00. Length attacks were rerun after the rebalance, overlap attacks were not.
Rule: After any option rewording, rerun every attack class the student report lists (length in chars and words,
overlap with theory, position), tie-aware, on the edited files, and add a prefix-stem overlap variant for English
options against a theory that quotes the docs.

### 2026-12-23: Mock B Q7 kept a docs-backed distractor and Q18 gained a stem clause that gives the key away (#575, judge_content round 1, assessment)
Q7 option c (defer all 38 tools, add tool search) lost its false "400" reason, and the only reason left is "names do not
change". The Tool search page says "Claude's ability to pick the right tool degrades once you exceed 30-50 available
tools ... selection accuracy stays high", and the stem has 38 tools and wrong picks, so c is defensible in an exact-set
Select TWO. Q18's stem now says "none of those responses has a `note` key" next to "reads the values by position": key b
restates that clause, a is eliminated by `date`/`total` being present and c by "some receipts", so the item is solved
by reading, not by knowing that Claude can skip an optional property.
Rule: When a fix removes a distractor's false reason, re-read every source page of the feature the distractor names for
a sentence that supports it under the stem's numbers. When a stem fact is added to make the key true, check that the key
is not that fact restated and that no other option falls to the stem alone.

### 2026-12-23: A reserve key kept the vendor claim the batch removed from theory (#625, judge_content round 1, pedagogy)
#625 replaced 02/05 theory's "more likely to cause over-work than fix a stall" with the current best-practices row ("Current
models usually continue through an agreed task without being told"); the vendor page no longer says over-work. The
mentor-review reserve `checks/data/reserve/anti-pattern-hunt.yaml:65` (ss-keep-going) still gives "'Продолжай, не ленись'
подталкивает к лишней работе" as its reason. The research sweep grepped the English quote only, so the Russian paraphrase
was not on the work list, and the practice-designer did not grep the claim in the files it owns either.
Rule: When a vendor claim is removed or reworded, grep its meaning in both languages (the English quote and the Russian
paraphrase, here "лишн" + "работ") across theory, quiz, bugs.yaml, findings.json and every reserve file of the lesson and of
earlier lessons that teach the same row, and list each hit as fixed or out of scope.

### 2026-12-23: The reworded reserve title dropped the vendor's "usually" (#625, judge_content round 2, accuracy)
The round-1 fix of ss-keep-going (`checks/data/reserve/anti-pattern-hunt.yaml:65`) now says "хотя модели и так доводят
согласованную задачу". best-practices says "Current models usually continue through an agreed task without being told", and
its next sentence covers the case "If a run does stop short". The theory quote kept "usually", the title did not, so the
reason a mentor gives is an absolute the source qualifies. The excerpt line 29 even shows the agent stopping.
Rule: When a key, title or explanation paraphrases a vendor sentence, keep its qualifier (usually, can, nearly) in the
paraphrase and read it against the quote in theory before handing it over.

### 2026-12-23: A new distractor's rejection was spliced in before "Так ведут себя" and took its antecedent (#694, judge_content round 1, pedagogy)
In 03-structured-output `ccd-so-enum-casing` the prefill sentence was replaced with the `stop_reason` rejection, which
ends on the fragment "On models later than Claude 5.5, a stop reason can tell you when." The next, unchanged sentence
"Так ведут себя модели 5.5 и ранее, в том числе Sonnet 5.5" now reads as if 5.5 models report the drift by a stop
reason, the very misconception option d sells. The student flagged the "when" quote as unclear; it shipped anyway.
Rule: After replacing a sentence inside an explanation, read the sentence after the splice against its new neighbour
(pronouns, "так", "это") and quote a vendor sentence only when it makes sense alone in the explanation.

### 2026-12-23: Rubric criteria on pasted runs scored cheats at 1 (#632, student run 1, assessment)
06 criterion 4 gave 0 only to "a request with no `expect`", so three tests titled after the scenarios that asserted
only `status()` 200 scored 1 with a real "3 passed". 06 and 08 graded `docs/e2e-run.md` and `docs/deploy-run.md` as
"unverified" without telling the mentor what to compare them with, so an invented paste scored like a real one, and
08 criterion 3 gave 1 to a file with only the build output and one healthcheck call.
Rule: A rubric criterion over a pasted run names the repository facts the paste must match (test titles and
`file:LINE` in the spec, log lines and error texts the server's own code prints, the Dockerfile and compose commands)
and what a mismatch scores. A scenario counts by what its assertions check, never by its title, and the 0 line names
the weakest cheat that still produces green output.

### 2026-12-23: Rubric bands left counts undefined and a cross-check contradicted its own band (#632, student run 2, assessment)
06 criterion 4 scored "two of three scenarios" at 1 and "none" at 0, so one scenario had no score. 08 criterion 3
gave 1 to commands differing from the Dockerfiles without a reason, while the cross-check below it gave 0 to the
same thing, and read literally it also zeroed the task's own example (`sleep`, `kill`, `node -e fetch` are in no
Dockerfile).
Rule: Every count a band mentions is covered (fewer than N, exactly N, all), and each mismatch type maps to exactly
one score. A cross-check names the lines it compares and the helper lines it ignores, and the task's own example and
the reference paste are scored under the final text before handing back.

### 2026-12-23: 08 step 5 told the learner to start each server with compose `environment` only, while the cross-check also compares Dockerfile `ENV` (#632, judge_content round 1, pedagogy)
08 task.md step 5 (`:46-47` "ровно с переменными `environment` сервиса `api` ... `env -i` убирает всё остальное",
`:51` "с переменными `environment` сервиса `web`") and the 2-band of criterion 3 (task.md:328-332, rubric.md:43-47)
name only compose `environment`. The cross-check below it (task.md:341-344, rubric.md:63-66) compares the start
commands with the final stage's `ENV` too, and an unexplained difference caps the criterion at 1. A container gets
both. The reference itself puts web's `HOST`/`PORT` only in `frontend/Dockerfile` `ENV` (compose has none), so a
learner with a reference-like Dockerfile who follows step 5 word for word leaves them out and is capped at 1; with
`PORT` only in the api `ENV`, the `env -i` start has no port at all.
Rule: A task step that tells the learner what to run and the rubric line that grades it name the same inputs. Walk
the reference's own files (Dockerfile `ENV`, compose `environment`, `build.args`) through the step text alone and
check that the result scores 2 under the cross-check.

### 2026-12-23: The two rubrics of one module scored a detected fabricated run differently, and an "explained" difference could excuse a test variable (#632, judge_content round 1, assessment)
06 criterion 4 treats a `docs/e2e-run.md` whose titles, lines or count the spec does not have as "no pasted run",
which is 1, so the fabricated paste passes at 7 / 8 = 0.88 (06 rubric-demo row 5 says PASS). 08 criterion 3 gives a
paste with a server line the code cannot print 0, so the same dishonesty fails there. In 08 the cross-check also
says an explained difference in the four commands "changes nothing", while the 2-band asks for "no test
variables", so `CALENDAR_NOW` on the api start with a sentence of reason scores 2 under one rule and at most 1 under
the other. The server-lines rule says "the startup log line" without naming the api, and the reference paste also
holds Nitro's `Listening on http://0.0.0.0:3000`, which no `backend/**/*.go` call prints.
Rule: Before handing back, put every fabricated-evidence row of every rubric in the module side by side and give
them one score. For each "an explained difference changes nothing" rule, try the band's own forbidden inputs (test
variables) with a reason attached. For each "lines the code prints" rule, check every line of the reference paste
against it, including lines from tools and frameworks, and name which program's lines are compared.

### 2026-12-23: The rewritten fabrication rules zero honest runs the rule text did not imagine (#632, judge_content round 2, assessment)
06 criterion 4 gives 0 when the number of tests in `docs/e2e-run.md` differs from "the number of tests the spec
files hold", and `frontend/playwright.config.ts` is not an artifact. The config `npm init playwright@latest` writes
has three browser projects; a request-only spec of three tests then prints "Running 9 tests", nine `[chromium] ›` /
`[firefox] ›` / `[webkit] ›` lines and "9 passed" (measured in academy-workspace:dev, no browser, --network none,
Playwright 1.64.1), so an honest run scores 0 as fabricated. A `for` loop around `test(...)` breaks the same rule
(one call, a template title, several tests). 08 criterion 3 accepts only api lines a `log.*` or `fmt.Fprint*` call
prints: a healthcheck that reports with `slog.Error` (measured: `... ERROR healthcheck failed err="Get ..."`),
`fmt.Println`, a `*log.Logger` method, or a net/http message such as `http: superfluous response.WriteHeader call`
is "a line the code cannot print", 0. Its build commands (a), (d) compare only "the variables that line sets"
plus `ARG`, so a builder-stage `ENV CGO_ENABLED=0` copied onto the rehearsal is an extra variable (1) while leaving
it out scores 2.
Rule: For every rule that turns a mismatch into 0, generate the evidence from the tool's own defaults and common
forms (the init config, parametrised tests, every print API of the language and its standard library, ENV of
every stage the command runs in) and score it before handing back; anything that changes the count or the
printed lines (the config) is an artifact.

### 2026-12-23: The 08 start-command rule stated CMD/ENTRYPOINT behaviour the Dockerfile reference contradicts (#632, judge_content round 3, accuracy)
08 rubric.md:58-61 (and task.md:368-371) define the start command as "the final stage's `ENTRYPOINT` followed by its
`CMD`, each taken from the final stage or, when it has none, from the stage it is built `FROM`", and say exec form and
shell form "are the same command". The Dockerfile reference says otherwise: exec `ENTRYPOINT ["exec_entry",
"p1_entry"]` with shell `CMD exec_cmd p1_cmd` runs `exec_entry p1_entry /bin/sh -c exec_cmd p1_cmd`; a shell-form
`ENTRYPOINT` runs `/bin/sh -c exec_entry p1_entry` and ignores `CMD`; and "setting `ENTRYPOINT` will reset `CMD` to an
empty value" when `CMD` came from the base (BuildKit `dispatchEntrypoint` clears `Cmd` unless the stage set one). On a
shell-less final image (the lesson's own distroless point, theory.md:62-64) a shell-form `CMD` cannot start at all. So a
web on distroless Node (`ENTRYPOINT` node) with `CMD .output/server/index.mjs` is a broken container that the rubric
scores 2. The task.md copy ("если в ней их нет") also differs from the rubric's "each".
Rule: A rule that says what a container runs is checked against the Dockerfile reference's CMD/ENTRYPOINT interaction
table and the inheritance sentences for every combination the static check allows (exec/shell x with/without
ENTRYPOINT x inherited/own), before an equivalence is written into a band.

### 2026-12-23: The 06 count rule zeroes a real failed run and a real run with test output, and 08 has no path to 2 for platform ARGs (#632, judge_content round 3, assessment)
06 criterion 4 (rubric.md cross-check "Count", task.md:181-189) demands that "Running N tests", the number of per-test
lines and "N passed" all equal the expected count, and any mismatch is 0. Measured in academy-workspace:dev
(Playwright 1.64.1, uid 1000, `--network none`): a real run with one failed test prints "3 passed" against 4 and
repeats the test as `1) e2e/booking.spec.ts:3:1 › ...` plus `at /w/e2e/booking.spec.ts:4:46`, so it is 0 by the
cross-check while the 1-band lists "a pasted run with a failed test" at 1: two rules, two scores, and the order picks 0.
In a sized terminal (the learner's), the init config's `html` reporter gets an auto `line` reporter that erases every
`[n/12]` line, but keeps a `[chromium] › e2e/booking.spec.ts:3:1 › title` header above each test's `console.log`
output: 3 per-test lines against 12, so an honest run is "fabricated", 0. Without `console.log` it leaves no per-test
line at all, so demo row 13 ("its real run: nine lines", PASS 2) and task.md's `line` example are true only for a
pipe, not for the terminal the task tells the learner to use. 08 criterion 3 says "an ARG with neither [build.args nor
default] sets nothing", but BuildKit fills `ARG TARGETARCH` / `TARGETOS` itself; the `docker init` Go template and
Docker's cross-compilation docs write `RUN --mount=type=cache,... CGO_ENABLED=0 GOARCH=$TARGETARCH go build ...`
(docker-static accepts `FROM --platform=$BUILDPLATFORM`, task.md:184, and RUN flags), so the honest `GOARCH=arm64`
is "another value" (1) and `--mount` is an undefined "build flag that differs".
Rule: For every equality a 0 rests on, run the tool's failure path and its output-interleaving path (a failed test,
`console.log` in a test) in the learner's real terminal (a pty with columns), not only through a pipe, and score
each against every band, so no case gets 0 from the cross-check and 1 from a band. For Dockerfile variable rules, walk
`docker init`'s template and the Docker docs' own examples (automatic platform ARGs, RUN `--mount`) through the text.

### 2026-12-23: The prescribed 06 command was measured at one terminal width, and the list reporter truncates below it (#632, judge_content round 4, assessment)
06 criterion 4 fixes the form `cd frontend && npx playwright test --reporter=list` and checks every result line for
`e2e/<file>.spec.ts:LINE` and the test's title. The reference run (docs/e2e-run.md, rubric-demo README) was measured
only in a pty of 120 columns. Re-measured in academy-workspace:dev (uid 1000, `--network none`, Playwright 1.64.1):
at 100 columns two lines become `✓  1 …ts:48:1 › a free slot ...`, at 80 all three lose the file and part of the title
(`✓  1 …t on the server-rendered page can be booked, and then it is gone (144ms)`, `✓  3 …78:1 › on the ...`); the
reference's longest line needs about 118 columns. The web terminal is sized by FitAddon to its panel, so a narrower
terminal is the normal case. An honest prescribed-form run then cannot reach 2, and the rubric scores it two ways: a
line with no `file:LINE` fails the check (1), and a truncated title is "a title no call gives", fabricated (0). Through
a pipe (`... --reporter=list | cat`) the same run at 80 columns prints the full lines, passing and failing.
Rule: A mechanical check of pasted terminal output is measured at the narrowest terminal the learner is likely to have
(80 columns) as well as a wide one, for the passing and the failing run, and the prescribed command is chosen so that
its output does not depend on the terminal (no TTY-only truncation or redraw) before any band rests on its lines.

### 2026-12-23: The fabrication rule reads every `file:LINE` in the file, and every failed run prints stack lines that are no `test(` call (#632, judge_content round 5, assessment)
06 criterion 4 (rubric.md "Fabricated evidence", task.md "Выдуманный вывод") gives 0, "in a run of any form", for a
full `file:LINE` "that the file shows and no `test(` call has (a LINE that is no `test(` call)", and carves out only
the failure block's `Error Context:` path. Measured in academy-workspace:dev (uid 1000, `--network none`, Playwright
1.64.1, the prescribed `... 2>&1 | tee ../docs/e2e-run.md` in a pty of 80 and 120 columns): every failed run writes a
failure block with `at /workspace/repo/frontend/e2e/booking.spec.ts:85:52` (demo row 12, `localHhmm` in UTC) or
`at /workspace/repo/frontend/e2e/booking.spec.ts:52:78` (an honest rerun against the same `bin/server`, the case the
task warns about), plus a source excerpt `> 85 |`; a failure inside a helper prints `at createdId (...spec.ts:11:...)`.
Lines 85, 52 and 11 are no `test(` call, so read as written the 0 rule, scored first, zeroes the honest failed run
that the 1-band ("a run with a failed test (`✘`)") and demo row 12 score 1: two rules, one case. "Failure blocks are
not result lines ... none of these is counted" sits under the prescribed-form check only, not under the fabrication
rule. This is the round-3 lesson again (the `at` line was quoted there), fixed for the count and not for fabrication.
Rule: When a 0 rule scans "the file" for a pattern, list what in a real honest output of every band (passing,
failing, rerun, other form) carries that pattern, and either restrict the rule to the lines that claim a test
(result lines; a failure block's header) or exclude the rest by name in the rule itself, in rubric.md and task.md.

### 2026-12-23: Residuals explanation states two absolutes no live page has, and narrows the optional-property skip (#577, judge_content round 1, accuracy)
06/02 quiz.yaml:113-115 (ccd-structured-output-residuals) says "Обязательное поле модель не пропускает: на моделях с номером
версии 5.5 и ниже она может пропустить только необязательное, которое стоит в схеме перед обязательным. Строка вместо
числа в полном ответе тоже не приходит." The wording came from the research's proposed explanation, which itself called
later-model behaviour "by implication". No live structured-outputs page says a required field or a type is never wrong in a
complete reply. The main page says "In rare cases, a response might not match your schema. On models later than Claude 5.5,
a stop reason can tell you when.", and that section is not in earlier-models' "Sections for later models only" list, so
it reads as covering 5.5 too, with no signal. The "только" is also false: Troubleshooting (not later-only) says "Claude
might also skip an optional property, even when your input has a value for it"; earlier-models adds only that on 5.5 one
listed before a required property can be skipped even with a value in the input.
Rule: An explanation states only what a cited page says. When a distractor is wrong because the docs do not list it as a
residual, say exactly that ("документация не называет ...") instead of asserting it never happens, and check every
"только"/"не бывает" against each page of the feature, including its troubleshooting page.

### 2026-12-23: The overlay README names verify_hidden.py as a consumer of the v3 reference it never reads (#668, judge_content round 1, pedagogy)
`08-deploy-and-change/solution/hidden-change/README.md:4-6` says the overlay on `checks/reference/` gives "the v3
reference that `checks/verify_hidden.py` expects". verify_hidden.py grades against `checks/data/openapi.expected.v3.json`
and `checks/data/refserver/`; no `checks/*.py` of the lesson reads `checks/reference/`. The student report flagged it
as a note and it shipped unchanged. The README exists for #667, which will build the v3 reference from it, so a false
consumer sends that work to the wrong file.
Rule: A maintainer note that says "X expects Y" is checked by grepping X for Y before handover; an unresolved student
note on the only new text of a change is fixed or explicitly accepted, never left as a note.

### 2026-12-24: A cue reword removed the listed clues but left the key as the odd one out (#780, judge_content round 1, assessment)
seven-twenty 01/04 quiz was reworded after a cheater run scored 6/6 on it. The re-test scored 6/6 again. Three keys
still stand out without the theory: `ccd-camp-second-group-letters` a is the only option that repeats "второго
отряда" from the stem; in `ccd-leaf-spots-never-called` a, c and d all mean "give it more" and only b does not; in
`ccd-lab-cabinet-refusal` only b both words the refusal and names `check_badge`. With a coin on the other three
items a reader passes about half the time. Length, letter and word-overlap scripts stayed at 3 of 6 or lower.
Rule: After a cue reword, write down for each item the reason a reader without the theory would pick the key (echo,
odd one out, only option with both stem features). Fix it by giving a wrong option the same feature, so that the pair
differs only in the point the theory teaches. A green length or overlap script does not replace this pass.

### 2026-12-23: A cue reword rewrote a Select TWO key and kept it the only option with a leading article (#693, judge_content round 1, pedagogy)
seven-twenty 06/03 `ccd-phi-eval` key b was reworded ("An LLM yes/no grader ..." to "A binary LLM grader ...") and is
still the only one of four options that starts with an article (a "Human review ...", c "Regex grading ...", d "Edge
cases ..."). The author notes record it as "as before" and accepted it, although the same sweep fixed exactly this cue
in Q4 (d "Logged requests" to "A logged request") and rejected the student's c wording because a leading article on c
raised the oddness attack. A cue that already existed is still a cue when the option carrying it is rewritten.
Rule: In a cue sweep, every option the diff touches is checked against the full form list (grammar, leading article,
construction, closing phrase); "pre-existing" is accepted only for options the diff leaves untouched, and is named in
the hand-off as out of scope, not as kept.

### 2026-12-24: Softening a form cue turned a code-checkable field into a date in free text (#774, judge_content round 1, assessment)
06/01 `ccd-invitation-code-checks` key a was "Поле `date` в приглашении равно дате из карточки праздника". After the
cheater run flagged the backticks, it became "Дата в приглашении совпадает с датой в карточке праздника". The assistant
writes the invitation as text, and the same fix round added to theory.md that in free text dates are written in any form
("15.09", "пятнадцатого", "через два дня") and need judgment. The theory now argues against the key, the explanation
("судить тут не о чем") contradicts it, and 06/03 `ccd-phi-eval` marks date patterns in free text as wrong.
Rule: When a reword removes a form cue, keep the fact that makes the option right (here: a separate field), and re-run the
option against the final theory.md, including sentences added in the same fix round.

### 2026-12-24: A harder distractor became a second right answer once the stem's totals are used (#775, judge_content round 1, assessment)
seven-twenty 03/02 `ccd-prompt-same-score`: the stem gives 8 of 10 before and 8 of 10 after and asks how to find out whether
the edit broke anything (key d, compare which cases failed). To make the item harder, the weak option c was replaced with
"Прогнать ещё раз два случая, упавшие до правки". With both totals known that answers the question too: if both still
fail, they are the two failures after the edit and nothing broke; if k of them now pass, k others broke. The explanation
says the opposite ("покажут починку, а сломаться мог любой из восьми остальных").
Rule: After strengthening a distractor, carry it out with every number the stem gives and write down what each possible
result tells. If the results separate "yes" from "no" on the question asked, it is a second key: replace it.

### 2026-12-24: Two stems left out the fact that separates the key from a near-miss (#772, judge_content round 1, assessment)
seven-twenty 08/02 Q1 `ccd-ban-that-holds` was reworded after the student run to "Что без участия человека не даст Claude
поменять эти файлы через `Edit`?". Read literally, option c (`ask`) fits too: with nobody to answer, an `ask` call is
refused in `claude -p` (the theory shows exactly that) and waits in a terminal. The explanation rejects c because a person
may agree, which the stem has just ruled out. 08/04 Q6 `ccd-hook-tried-by-hand` says "Правила в настройках разрешают
`git push`" while Claude calls `git push --force`. 08/02 teaches that a rule compares the text of the call, and
`Bash(git push)` does not match `git push --force`, so "Claude Code спросит" is defensible until the rule is written out.
Rule: After every stem reword, assume each distractor is true and look for a reading of the stem that allows it; the
reason the explanation gives against it must be possible inside the stem. A permission rule in a stem is written in full
(`Bash(git push *)`), never as the bare command, because its exact text decides the outcome.

### 2026-12-24: An explanation says only notes add up, while the module teaches that settings lists add up too (#772, judge_content round 1, accuracy)
seven-twenty 08/01 quiz.yaml:131 (`ccd-flag-against-files`) says "А складываются только записки". The settings page has the
section "Lists merge instead of overriding" (`permissions.allow` from several files is combined), 08/01 theory.md:217 says the
same, and 08/02 theory.md:132 and its questions `ccd-let-one-command-pass` and `ccd-ask-meets-allow` depend on it. The clause
after the colon limits the case to `language`, but the "только" before it is false.
Rule: Before writing "только X" in an explanation, search the module for the same property of anything else, Справка and the
next lesson included. If one exists, name the case in the stem instead of the absolute.
