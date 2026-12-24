# lesson-author mistakes

Lessons appended by judges when this role caused a FAIL. Load before working. Let it grow.

### 2026-11-17: Reading times re-derived from guessed word counts, printed to the learner as facts (#45)

Round 1 asked to re-time the L3 and L4 reading lines on one basis. The author stated 200 words a minute but took
the inputs from a judge's rough estimate and an older student count: L3 "около 4 300 слов" (actual about 3,370),
L4 "около 6 000, из них около 3 000 блок урока 3" (actual about 6,440 and 2,450). The minutes followed the wrong
inputs (L3 22 instead of 17, L4 15 after L3 instead of 20), so the inversion the fix was meant to remove stayed.
Rule: A word count or minute figure printed in task.md is counted on the file as it now stands (with `wc -w`, or
Grep `\S+` offsets when there is no shell), never copied from a review or an older run; if you cannot count,
say so and do not print the number.

Format:
### YYYY-MM-DD: Short description (#issue)

What happened and why it is wrong.
Rule: One-line rule that prevents this.

### 2026-10-28: Mode summary listed what bypassPermissions still stops and left out deny rules (#15)

L6 theory.md:70 said "`bypassPermissions`: выполняется всё, кроме ask-правил и немногих защищённых
действий". permission-modes says "Deny rules block in every mode, including `bypassPermissions`", and
the module's own reserve quiz says deny works in any mode. "защищённых действий" also clashes with the
docs' "protected paths", which bypassPermissions does allow writes to.
Rule: When a one-line summary says "everything except X", copy the full list of exceptions from the
source (here: deny rules, ask rules, the actions no mode auto-approves) and use the docs' own terms.

### 2026-10-30: Student unclear places left open in theory; a quiz key not taught (#41)

L2 theory.md:102-110 warns that a tests-based `verify` changes the meaning of the bundled `/verify`, and
the task then requires exactly that skill, with no sentence on why. Quiz option "skill hooks register on
invocation" (quiz.yaml:61) is in the correct set, while theory.md:126 says only that skill hooks last
until the session ends. Student B flagged both in round 1; rounds 2-3 fixed other items and left these.
Rule: After each student round, walk every "unclear" item and either change the text or record why it
stays; and read every quiz key option against theory sentence by sentence: each part of a correct option
(here "when") must be on the page.

### 2026-10-30: A summary row widened a source rule; a quote was moved next to the wrong subject (#41)

L1 theory.md:157 (Stop outcomes table) says exit 0 with "объект без `decision`" ends the turn. The hooks
reference says `hookSpecificOutput.additionalContext` on Stop is not a block, yet "The conversation
continues so Claude can act on it"; the research addendum (A2) had that sentence. L4 theory.md:23-25 puts
the Spec Kit README sentence "These are independent entry points, not mandatory phases." right after the
command list, so it reads as a statement about the commands. In the README it follows the table of
processes (Spec-Driven Development, Bug fixing, Idea assessment, your own process); the research said
"its processes". The agentic-sdd reference says the commands "are designed to run in order".
Rule: When a table row or summary uses a broader condition than the source sentence ("object without
X"), list every documented field that changes the outcome under that condition. When you quote a
source, keep the quote attached to the subject the source attaches it to, and re-read the sentence
just before it in the source.

### 2026-10-30: Student ambiguity and time overrun left neither fixed nor recorded (#42, judge_content round 1)

Student A flagged L1 R06 as readable as `code` at step 4 ("remove the misleading thing: delete a dead module"), against
a `check` key with 3 binary submissions; no sentence was added and nothing recorded it as accepted. Student A also
estimated L2 at 85-90 min against 75; the design's named fallback was not applied and the estimate was not changed.
Rule: For every student "ambiguous" item on a capped binary check, add the sentence that decides it or record why it
stays; for every time overrun, apply the design's fallback, change `estimatedMinutes` and the task.md breakdown, or record
why the number stands.

### 2026-10-30: Own examples presented as a cited author's examples (#42, judge_content round 1, accuracy)

L1 theory.md:27-33 says Böckeler's guides are "файл памяти, документация, типы, понятные имена". Her article lists
AGENTS.md, Skills, codemods (OpenRewrite), LSPs, architecture docs and how-tos as guides. She names type checking only
as a computational sensor, and the lesson's own line 37 says so too.
Rule: In a sentence that starts "<Author> делит/называет/пишет", give only examples the source gives. Put your own
examples into a sentence the module owns ("В терминах этого модуля ...").

### 2026-10-30: New round-1 fix text widened facts past the cited page and overstated a rule (#42, judge_content round 2, accuracy)

L4 theory.md:185-187 says the WebFetch preflight runs "куда бы ни шли запросы к модели" and that
`CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` does not stop it. That is true, but only data-usage says so, and data-usage was
not in `sources`. The cited network-config names only Bedrock, Vertex, Foundry and the Claude apps gateway. The quiz key
then depended on the unlisted page. L4 theory.md:110-112 says excluded commands "всегда" run outside the sandbox "даже
при false". The same sandboxing page says a `false` from managed settings or `--settings` makes the sandbox
admin-required and ignores the repository's `excludedCommands`.
Rule: When a fix adds a sentence, find the page that states it, add that page to `sources` if it is missing, and read
the whole section of the cited page for exceptions before you write "всегда", "любой" or "куда бы ни". This matters most
for scopes you named in the sentence before.

## 2026-11-04 #43: a `\uXXXX` example lost its backslash on edit
L3 task.md showed a JSON escape example as a plain `A`: the Edit/Write tools decode a literal backslash-u-hex sequence in
their input into the character. Two passes "restored" it without checking and it stayed wrong.
Rule: after writing any backslash escape into lesson text, confirm the bytes (Grep for the literal, or ask the
orchestrator for `od -c`). Escape the backslash itself in the tool input when the tool decodes it.

### 2026-11-11: A student readability point grew through fix rounds and was never decided (#43, judge_content round 1, pedagogy)
plans/43-student-l4-final.md friction 1 said the L4 task.md "Как проверяется" material bullet was about 30 lines in one
list item and asked for a sub-list. student-l4-final2 reported it "unchanged". Neither the author pass nor "Not
applied" in plans/43-w4-report.md mentions it, and fix rounds kept appending sentences to the same item (task.md:170-193,
now one 24-line bullet). The rule an honest learner most needs there (synthesizer and summarizer: `file`/`line` next to
`id`) sits at its end, after the section-only place rule. This repeats the #42 entry above for a readability item.
Rule: when a fix round adds a sentence to a check-behaviour paragraph, re-read the whole paragraph as the learner sees it
after an F-line, and keep one rule per bullet. Every student readability point is applied or listed under "Not applied"
with a reason in the round's report, even when the student called it non-blocking.

### 2026-11-11: Two verbatim doc quotes no longer exist on the cited pages (#43, judge_content, accuracy)
L2 theory.md:73-74 quotes structured-outputs as "A result can also end with subtype `success` but no `structured_output`
value ... Treat that case as a failure as well." The page now says "A `success` subtype doesn't by itself mean the run
produced an answer. Treat a result as a failure when the result's `is_error` is `true` or `structured_output` is absent".
L4 theory.md:130-132 (and lesson.yaml:20) quotes "Delegation saved money in only two situations, in measurements with
workers on Claude Sonnet 5, an earlier model". The page now says "In Anthropic's measurements, delegation came out ahead
in only two situations", and only the first (routine work with a long cost tail) is "on earlier models"; the second (work
larger than one context window) is measured with Opus 5.5 and Sonnet 5.5 subagents. Both quotes were right at research
time (2026-11-03) and drifted; nobody re-fetched them before the final round.
Rule: before hand-back to judge_content, re-fetch every page the lesson quotes verbatim and diff each English quote
against it. For agent-tooling pages a checkedAt older than 7 days is a re-check trigger. Update the qualifier around a
quote (model names, "earlier models") together with the quote.

### 2026-11-10: Student timings, a reversed course rule and REQ numbering left as they were (#44, judge_content round 1, pedagogy)

The student timed the three parts the design judges had flagged twice: L1 examples 35-45 min against 25, L4 handlers
with validation 60-90 against 35, L3 local time 20-25 against 15. No `estimatedMinutes`, no task.md breakdown and no
load-reducing line changed, and nothing records why the numbers stand. The same entry of #42 above already asked for
this. L5 task.md:54-59 was changed to accept the reserve form (student R2-B1), but theory.md:158-160 still says "курс
её не принимает", and the lesson outcome still says the delay sits "внутри одной атомарной секции". The REQ numbers of
the reference spec in every theory.md (L2-L8) and in L3 task.md:34, and the starter cases' `"req": [..., "REQ-05"]`
under "можно перенести свою работу", were flagged by the student and neither fixed nor accepted.
Rule: Before hand-back, walk the student reports item by item and mark each one fixed (file:line) or accepted (where
recorded). When task.md changes a rule, grep theory.md, lesson.yaml outcomes and module.yaml for the old rule and
change them in the same edit.

### 2026-11-10: L5 theory states a course rule the check no longer enforces (#44, judge_content round 1, accuracy)

05-api-bookings/theory.md:158-160 says the form "reserve under the lock, wait outside it, then write" "курс её не
принимает ... иначе пробы не отличат её от гонки". task.md:54-59 (changed after student R2-B1) says the reserve form
with a waiting conflict is correct, and student report 2 measured it passing booking-integrity 20/20. So the theory
sentence is false about the check, contradicts the task of the same lesson, and its reason ("the probes cannot tell
it from a race") is also false: the probes tell it from a race and accept it. theory.md:27-28 and the lesson.yaml
outcome still define the seam as "внутри той же атомарной секции".
Rule: A sentence about what a check accepts is a factual claim about the check. When a task.md rule changes, grep
theory.md, lesson.yaml outcomes and the quoted check messages for the old rule and fix them in the same edit.

### 2026-11-16: Exit-code summary said "any other end is counted" and dropped the ADR's uncounted platform ends (#146, judge_content round 1, accuracy)

docs/course-reference.md "Command check exit codes" says "Any other end is a counted failure: ... and a grader or
platform fault after the grader has started (ADR-0007 decision D11)". ADR-0007 rule 3 (:307-310, :316-322) keeps two
uncounted `error` ends outside 0 and 3: any failure before the grader started (`pre-start: <stage>`), and a stop the
platform issued and recorded after the start (`platform-stop: service-stop`, `web-restart`); D11 (:323-324) covers
only "a genuine platform fault ... that is not such a recorded stop". `classifyResult` maps `not-started` and
`platform-stop` to `error`. The research's suggested wording (findings section 6) already left the exceptions out.
Rule: When a summary of a rule says "any other" or "every", read the whole rule for its exceptions (here every bullet
of rule 3 and every `case` of `classifyResult`) and either list them or narrow the sentence to the cases it covers.

### 2026-11-17: L4 re-prints L3's rule block silently, reading timed on two bases, one student item dropped (#45, judge_content round 1, pedagogy)

L4 task.md:174-311 repeats L3's T1-T9, T4, course rules and honest forms nearly verbatim (about 3,000 words). Nothing
tells an L3 graduate that the block is unchanged, so the 28-minute reading line (raised by word count at 150-200 words a
minute) is half a re-read. L3, where the same block is met first, keeps 14 minutes from an agent-student estimate. L4
also refers to a stage-0 header ("Под заголовком этапа 0") that only L3 prints. Student-c's unclear items 1 (R2 accepts all
of `shipping/` while K2 limits a stage's scope to proven nets) and 2 (the plan's language) were never fixed or accepted.
L3 step 1 promises that the labels/manifest functions change in later lessons, and no later lesson changes them.
Rule: When a lesson repeats an earlier lesson's rule text, say so where the repeat starts and list the differences. Time
every reading line in a module on one basis. Before hand-back, mark every student unclear item fixed (file:line) or
accepted (where recorded), including items from early reports that later reruns did not repeat.

### 2026-11-17: Book quote backed by a source without it; a scope qualifier dropped from a doc fact (#45, judge_content round 1, accuracy)

L3 theory.md:11 quotes Feathers as "legacy code is simply code without tests", and lesson.yaml:11 names Nicolas Carlo's
page as the source "(legacy code is simply code without tests; ... алгоритм изменения legacy-кода)". That page has
"Legacy Code is code without tests" (no "simply"), and its recipe is "Identify change points (Seams), Break dependencies,
Write the tests, Make your changes, Refactor", without the "find test points" step L3 theory.md:15-19 and L4
theory.md:20-25 list and L3/L4 task.md build steps 1-2 on. The research had said the book was not read. L5 theory.md:36
(and lesson.yaml:26) says the GitHub Action in automation mode has no shell or GitHub API without `--allowedTools` or
`permissions.allow`. The page says that for "a plain-text prompt" only; a skill prompt gets the tools its `allowed-tools`
grants, and the page's own review example, the case the sentence sits in, is a skill. The research note kept "plain
prompt"; the lesson dropped it.
Rule: A direct quote and a source title are claims about the cited page: open the page and find the exact words before
writing either; if the words come from a book nobody read, cite a page that has them or quote the page you cite. When
condensing a doc fact, keep the condition the doc states it under ("for a plain-text prompt") and check it against the
example the lesson places next to it.

### 2026-12-02: Merge rewrite of a grader row shortened the walk's link rule past its code (#276, judge_content, accuracy)

grader-channels.md:74 (L01-1) says "the tree walk skips links outside `.claude/rules` and the memory names". In
`verify_skills.py`, `walk_refuses_link` also refuses a link at `.claude` (design 2.1 lists it separately), and
`scan_directory` skips entries named `.git`, `__pycache__` or `node_modules` before its link test, so such a link even
below `.claude/rules` is skipped. The row was newly written while resolving a merge conflict and was not read against
the function it summarises.
Rule: A table cell that summarises which cases a function refuses and which it skips is written from that function's
code, every branch and every early `continue`, and read against the design's own list of cases, also during a merge.

### 2026-12-17: The "Правила курса" list of 05/L02 task.md left out rules that are stricter than the MCP spec (#217, judge_content round 1, assessment)
The list says it holds the rules of this course that are not MCP spec, but R1's "a server-written request or
notification (any line with `method`) fails" is not in it, while the 2026-07-28 stdio page forbids only requests ("MUST
NOT write JSON-RPC requests to stdout"). The 5 s per response and the 90 s total are course rules too. A learner reads
the notification ban as MCP spec.
Rule: Before publishing a "course rules, not spec" list, walk every failure condition of every requirement and put each
one the cited spec does not say (MUST or SHOULD) into the list.

### 2026-12-17: The "Правила курса" list of 05/L02 task.md calls a whitespace-only stdout line a course rule (#217, judge_content round 2, accuracy)
The list opens with "Это правила этого курса, а не спецификации MCP 2026-07-28" and includes "пустая строка или строка из
одних пробелов в stdout это провал". The 2026-07-28 stdio page already says "The server MUST NOT write anything to its
stdout that is not a valid MCP message", and a line of spaces is such content. Round 1 asked for every rule the spec does
not state; the fix overshot and also listed one the spec does state.
Rule: For each entry of a "course rules, not spec" list, quote the closest MUST/SHOULD of the cited spec page next to it
while drafting; if the spec sentence already covers the case, the entry leaves the list or says which part is the spec's.
### 2026-12-15: L05 said /compact "does not re-read files" without checking what survives compaction (#217, judge_content, accuracy)

seven-twenty L05 theory.md:52-53 says `/compact` summarises the old history "а не перечитывает файлы". The author marked
it unverified and shipped it. Claude Code's "What survives compaction" table (code.claude.com/docs/en/context-window)
says that after compaction Claude gets back up to five of the most recently modified files it read or edited, as text or
as a path to read again, and that project-root CLAUDE.md is reloaded from disk. The lesson's point (compaction does not
fix stale conclusions, it only shortens them) holds; the absolute "no files" clause does not.
Rule: A claim about what a Claude Code mechanism does not do is checked against the page that lists what it does
(for compaction: "What survives compaction") before it is written; a claim the author could not verify is cut or
narrowed to what the cited source states, not shipped with a note.

### 2026-12-15: L01 theory worked the exact numbers of the pace quiz item (#217, judge_content round 2, assessment)

seven-twenty L01 theory.md:115-116 says that at minute 45 on item 16 you are about 6-7 items behind and should be near
item 22. Quiz item `cca-pace-check` asks the same case (45 minutes, item 16), and its key d reads "About 6-7 items
behind: at an even pace you would be near item 22". The learner matches the numbers to the option and never computes
the pace, so the item checks recall of one sentence instead of the outcome "посчитать темп".
Rule: A worked example in theory.md never uses the numbers or the scenario of a quiz item of the same lesson. Before
handing over, grep quiz.yaml for every number and keyword of each new example; if they match, change the example.

### 2026-12-17: Cue sweep renamed a key's "thinking" to "extended thinking", a term the course defines as a 400 mode (#217, judge_content round 7, accuracy)

The round-7 cue sweep changed ccd-mock2-judge-code-and-thinking key d from "Turn on thinking ..." to "Turn on extended
thinking for the judge model that scores the tone" to drop a stem echo. The course uses "extended thinking" only for
the `budget_tokens` mode, which returns 400 on 4.7 and newer (02/01 theory.md:69); 06/01 theory.md:62-66 and the
develop-tests page say "thinking" ("Use a grader model with thinking on"). A learner who applies module 02 reads the key
as a request that fails on current models, so the key's truth value became doubtful.
Rule: A wording sweep never swaps a technical term for a near-synonym. Before replacing a term in an option, grep the
course for the new term and keep it only if every lesson uses it in the same sense as the cited source.
### 2026-12-17: Absolute "no hidden system prompt" in the API; an SDK-specific row taught as universal (#217, judge_content round 1, accuracy)

2.3 theory.md:34 and quiz.yaml:18-19 say the API has no hidden system prompt at all ("есть только ваш"). The cited
release notes say only that claude.ai's prompt updates "do not apply to the Claude API". The Tool use overview says the
API "automatically includes a special system prompt" when `tools` is sent, and Structured outputs says Claude
"automatically receives an additional system prompt" for the output format. The research (M4) had the injected prompt.
2.2 theory.md:18-21 credits "No error event arrives" to Streaming messages (it is on Handle errors). It presents "Check
that a `message_stop` event arrived" and "the iterator just ends" as general, but on the Claude API errors page they
are the PHP SDK row; Python raises `httpx2.TransportError` there. The research said "PHP SDK note". theory.md:93 credits
"The SDK doesn't retry an error in a stream." to Handle errors; it is on Claude API errors, which lesson.yaml does not
list. 3.4 theory.md:39-41 and quiz Q3 present "convert the scan to text first" as the documented fix. Citations gives
only the premise; the fix is the course's own inference.
Rule: Before you widen a source sentence into "no X", "only Y" or "the docs advise", grep the API docs for the
opposite. Keep the SDK or row qualifier that a quote carries, and name the page each quote really comes from. Label
your own inferences as course inferences, not vendor guidance.

### 2026-12-22: Quiz explanation called Snowball "препринт без рецензии" though it is listed as accepted at a workshop (#353, judge_content round 2, accuracy)

03/05 quiz.yaml:76 (what-sources-support) added "Snowball это препринт без рецензии". The arXiv Comments say "accepted
at the FAGEN Workshop (Failure Modes in Agentic AI), ICML 2026", the FAGEN site runs a submission portal with a deadline
and "notifications by May 25", and the ICML 2026 virtual page of the workshop lists the paper with an OpenReview forum.
So it went through the workshop's selection; "non-archival" says only that the venue does not publish proceedings, not
that nothing was reviewed. Whether and how it was refereed is not verifiable, so "без рецензии" asserts what no source
says and is most likely false. The theory's own caveat ("препринт, а не рецензируемая статья", journal-ref absent) is the
true version.
Rule: Do not turn "non-archival" or "no journal-ref" into "not reviewed". State the publication status the sources give
(arXiv preprint; acceptance at a non-archival workshop claimed by the authors) and nothing about review they do not state.

### 2026-12-22: task.md said the docs do not promise that an empty value cancels a shell key, but they say exactly that (#171, judge_content round 1, accuracy)

02/04 task.md:47-48 justified "no ANTHROPIC_API_KEY name even with an empty value" by "документация не обещает, что
`"ANTHROPIC_API_KEY": ""` отменяет ключ из терминала". settings-reference, `env`, "How env values interact with your shell"
says: "To cancel a shell export, set the variable to `""`. Claude Code treats an empty value as unset for provider
selection". The research quoted only the second sentence. The same lesson also teaches the empty value as "unset" for
CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC (theory.md:84, quiz.yaml:17-18). What the docs leave open is only what an
empty `ANTHROPIC_API_KEY` means for authentication precedence. The same paragraph in theory.md also called the
approved key's win "молча", which no source says; the gateway troubleshooting table documents a startup warning when two
credential sources are set.
Rule: Before writing "документация не обещает X", grep the whole page for X's wording (here "cancel", `""`, "empty"), and
quote the sentence that comes closest. Do not add adverbs ("молча", "всегда") that no source states.

### 2026-12-23: A fact refresh grew one alias bullet into a version-history paragraph and added an untaught term (#580, judge_content round 1, pedagogy)

02/03 theory.md:98-110 went from five lines to thirteen: the quote, the ANTHROPIC_DEFAULT_MODEL distinction, a five-provider
list, CLI 2.1.311 vs v2.1.354 history and an EU/APAC caveat whose "там могут остаться Opus 5.5 и Sonnet 4.5" puts an `opus`
fact into a sentence about `sonnet`. The #571 decision allows current behaviour plus one line for an older difference. In
02/02 theory.md:113-115 the new Resumable bullet used "подпись `thinking`", which no lesson introduces, and the field name
`incomplete: true`, next to a practice whose own status is `"incomplete"`, without saying the practice never sends it.
Rule: After a refresh, re-read each touched bullet as the learner: one current fact, at most one line for an old or
edge case, nothing the quiz and practice do not need. Every new term is either defined in place or left out, and a new
field whose name matches a practice value says whether the practice uses it.

### 2026-12-23: Student fix counted the placement rules of a mid-conversation system message as "two" (#581, judge_content round 1, accuracy)

02/01 theory.md:55-57 now says "Условий два": not the first element of `messages`, and right after a `user` turn. The
Limitations section of Mid-conversation system messages and tool changes lists more: the message "precedes an `assistant`
turn or ends the array", "isn't between a `tool_use` block and its `tool_result`", and may also follow "an `assistant`
turn that ends in a server tool result". A learner who puts a `user` message right after the system message meets both
stated conditions and gets a 400. The research sheet did not cover this line; the count was added while applying the
student's "split the two conditions" note without re-reading the page's Limitations list, although the page is in
`sources`.
Rule: A count ("условий два", "три случая") is a closed-list claim. Before writing it, open the section of the source
that lists the conditions, count its bullets, and either list them all or drop the number.

### 2026-12-23: 5.5 vs 5.6 note listed two differences as the whole set and asserted what the exam guide names (#583, judge_content round 1, accuracy)

04/02 theory.md:28-31 says the exam guide "стоят Opus 5.5 и Sonnet 5.5" and that 5.5 and 5.6 "Отличаются effort по
умолчанию ... и калибровка уровней effort". Nobody read the guide PDF (research Open questions; reference.md names no
model versions), so the first part is unverified. The second reads as the complete list, while the release notes of
2026-12-21 say code for Sonnet 5.5 "can break on Claude Sonnet 5.6, for example, if it turns thinking off or edits a
conversation's system prompt, tools, or earlier messages", and lesson 01 of the same module teaches that `between_tools`
works only on Sonnet 5.5. The student flagged the "only difference" reading; the fix added one item instead of opening the
list. Separately, 04/01 quiz.yaml:73 kept "thinking текущего хода входит в этот лимит" on a rewritten line, though the
new context-and-caching table says only "The current request" counts toward `max_tokens` (earlier requests of the turn:
No), and theory.md:96 already says "текущего запроса".
Rule: A "differs in X and Y" sentence between model generations is a closed list: either take it from a source that lists
the differences or write "например" and point to the migration notes. Do not state what an unread source contains. When a
source moves from per-turn to per-request wording, grep the lesson for the old unit ("хода") on every line you touch.

### 2026-12-23: A re-dated source title kept a section name the page no longer has (#626, judge_content, accuracy)

03/01 lesson.yaml:32 (Models overview) was edited to add the 5-6 IDs and re-dated checkedAt 2026-12-23, but it still
says "ссылки Legacy models на страницы прежних моделей". The live overview has no "Legacy models" heading or word: its
sections are "Latest models" and "All models", and Fable 5.1 is a row of "All models". The new fact was added, the old
fact in the same title was not re-read.
Rule: When you bump a source's checkedAt, re-read every fact and every quoted heading in that title against the live
page, not only the one you came to add. A heading name in a title is a quote and must exist on the page.

### 2026-12-23: A student fix stacked two version caveats into a core rule bullet (#619, judge_content round 1, pedagogy)

06 theory.md:44-50, the never-matching rules bullet, holds the rule and its replacements, and then three more clauses:
`Tool(*)` equals the bare name in 2.1.311, a 2.1.317 change to `Edit(*)`/`Write(*)` allow rules ("только в рабочих
папках"), and the date when Grep appeared on the page. The bullet also restates "пишите только его имя" right before the
`Tool(*)` clause. The 2.1.317 parenthesis is about a later CLI than the lesson's 2.1.311, about allow rules the practice's
closed allow set rejects anyway, and it brings in a new idea ("рабочие папки") the lesson never uses. Line 50 also runs
far past the file's wrap width. For a beginner who asked for short text, this is the densest bullet in the lesson, and
the learner needs none of the caveats for the task.
Rule: When a fix adds a dated or versioned fact, ask whether the learner needs it for the practice or the quiz at the
lesson's pinned version. If not, keep it to one short clause or leave it to the sources list. Never add a fact about a
later version inside a rule bullet. Re-wrap every edited line to the file's width.

### 2026-12-23: "и другие `Tool(*)`" widened two source sentences and the grader's list to every tool (#619, judge_content round 1, accuracy)

06 theory.md:47-49 says "в 2.1.311 `Write(*)`, `Grep(*)` и другие `Tool(*)` значят то же, что голое имя", and task.md:113-114
says the check "как и Claude Code 2.1.311" reads `Write(*)`, `Grep(*)` "и другие `Tool(*)`" as the bare tool. The permissions
page has two sentences on this: "`Bash(*)` is equivalent to `Bash`" and, for a file-tool `(*)` allow rule, "Versions before
v2.1.317 treat the rule as the bare name". Neither covers WebFetch or any other tool. The grader (verify_permissions.py:298)
normalises `(*)` only for Bash, Write, MultiEdit, NotebookEdit, Glob and Grep. `WebFetch(*)` raises "unsupported rule form",
and `Read(*)` and `Edit(*)` go through compile_path_rule as a project path pattern. So the task text misdescribes the
check, and the theory states an equivalence for WebFetch that the same lesson calls undocumented (theory.md:51-54).
Rule: When text says what a grader does, list exactly the cases its code handles (read the branch, name the tools). When
text generalises a source to "and others", find the sentence that covers each other member, or drop the "and others".

### 2026-12-23: 08 theory says the rehearsal starts the servers "с переменными из compose.yaml", leaving out Dockerfile ENV (#632, judge_content round 1, pedagogy)
08 theory.md:108-109 describes the rehearsal as building with the Dockerfile commands and starting "с переменными из
`compose.yaml`". A container also gets the final stage's `ENV`, and the rubric cross-check compares it. The reference
web image takes `HOST`/`PORT` from `ENV` alone, so the theory sentence teaches the same omission as task step 5.
Rule: When theory summarises what a practice step runs, read it against the rubric line that grades the step and
against the reference files, and name every input the step needs.

### 2026-12-23: 06 step 6 asks for "сценарии Playwright" without naming the three scenarios the rubric zeroes on (#632, judge_content round 3, pedagogy)
06 task.md:56-60 (step 6) says only "компонентный тест и сценарии Playwright в `frontend/e2e/` только на фикстуре
`request`". Criterion 4 gives 0 for fewer than two of three named scenarios and caps at 1 when a request bypasses
`/api/` or tests share data, but these appear only in the "Готово, когда" block (task.md:156-169). The only spec the
theory shows (theory.md:128-132, `/api/event-types`) is none of the three, so a learner who follows step 6 and the
theory example can score 0. In 08 the same round's fix moved every graded rule of criterion 3 into step 5.
Rule: When a rubric band turns on named content (which scenarios, which route, own data, rerun after edit), the task
step that asks for the artifact names that content too. Check that the theory example is not mistaken for one of them.

### 2026-12-23: Mod caveat added to the hooks bullet, to dontAsk and to two quiz explanations, but not to the SDK bypass line it qualifies (#577, judge_content round 1, pedagogy)

07/02 theory.md:48-55 says an installed mod can approve a call a hook blocked and some calls a deny rule refuses, and
the research says "The SDK side is the same". The caveat went into the hooks bullet, the exit-code table, the dontAsk
bullet (:101) and the quiz explanations of ccd-adversarial-drop-table and ccd-no-shell. The Agent SDK bullet
"Deny-правила и deny от хука действуют и в `bypassPermissions`" (:90), the rule those explanations paraphrase, stayed
absolute. Neither 07/02 nor 07/04 says that the quiz stems load no mod (08/04 theory.md:127-128 does this for plugins),
while 07/04 ccd-bypass-still-denies is an Agent SDK agent in CI, the unmanaged setup where a mod applies.
Rule: When a caveat narrows a rule, grep the lesson and the sibling drill for every restatement of that rule (theory,
explanations, table rows) and qualify each one; if the quiz assumes the caveat away, say so once in "Что в квизе".

### 2026-12-24: "у каждого поставщика за ним стоит своя версия" generalised the `haiku` row to every alias (#770, judge_content round 1, accuracy)

02/03 theory.md:179, in the section about `sonnet`, says an alias has its own version at every provider. The alias table of
Claude Code's Model configuration page gives Opus 5.6 and Sonnet 5.6 on the Anthropic API, Bedrock and the other cloud
providers; only `haiku` differs, and there the clouds share one version (4.5). The design (section 1.3, S4) and the
research (section 7, item 15) both said not to compare `opus` and `sonnet` across providers; the general sentence was
added in front of the correct `haiku` example.
Rule: Do not put a general sentence in front of a single documented example. Check "у каждого" against every row and
column of the source table, or write "может" and let the example stand. Reread the "do NOT write" list after each edit.

### 2026-12-23: Round-2 rewording said an off-schema reply on 5.5 "приходит без stop reason" (#577, judge_content round 2, pedagogy)

06/02 theory.md:103-104 and 06/03 theory.md:27 now say that on models 5.5 and lower a rare off-schema reply "приходит без
stop reason" / "сбой схемы приходит без stop reason". The same lesson teaches (:30-31) that every successful reply carries
a `stop_reason` and that code branches on it, and the source says only that on later models "a stop reason can tell you
when". The learner reads the new sentence as "the field is missing", which contradicts the method the lesson drills.
Rule: When a reworded sentence paraphrases a source about a field or signal, keep the source's verb ("can tell you
when" -> "stop reason о нём не сообщает") and read the sentence against the lesson's own definition of that field.

### 2026-12-23: "приходит без stop reason" implies the end_turn check catches the 5.5 mismatch (#577, judge_content round 2, accuracy)

Same two lines as the pedagogy entry above. On accuracy: structured-outputs says "In rare cases, a response might not
match your schema. On models later than Claude 5.5, a stop reason can tell you when", and earlier-models says of the enum
case "The response completes normally, with no error and no special `stop_reason`". So on 5.5 the off-schema reply does
not lack a stop reason; nothing in it marks the mismatch. Read literally, the new text says the reply would fail the
lesson's own `stop_reason == "end_turn"` filter (06/02 theory.md:75-81), which is the opposite of the practical point:
that filter does not catch it.
Rule: For a model difference about a signal, state what the reply carries ("no special stop reason", "stop reason does
not tell you"), not that the field is absent, and check the sentence against the lesson's own parse code.

### 2026-12-23: "в 2023-06-01 модели 4.7 и новее принимают только значения по умолчанию" summarised a table it contradicts (#577, judge_content round 3, accuracy)

06/02 theory.md:109-110. The cited Thinking configuration "Sampling parameters" table gives, for `2023-06-01` and
"Claude 4.7 and later models, Claude Mythos Preview": `temperature` "Only 1", `top_p` "Only 0.99", `top_k` "None", and
"A request that has both `temperature` and `top_p` returns a 400 error on every model in the table, even at the
defaults". So `top_k` takes no value at all, `top_p` takes 0.99 (the page notes 1 is rejected), and the defaults sent
together are a 400. "Only the defaults" is false for two of the three parameters and for the combination.
Rule: When a sentence summarises a table cell by cell, write each cell's value (or drop the clause); never fold
several cells into one category word ("default", "supported") the source does not use for every cell.

### 2026-12-24: The bridge into the exam item was lost when the question-order part was moved to the section's end (#775, judge_content round 1, pedagogy)

CCDV-F 03/04 theory.md:140-153. The design ended "Вложить всё или найти нужное" with "the same choice as an exam item".
The final text ends that section with the order "документ, документ, вопрос", and the next section opens "То же самое на
экзамене". The nearest "то же самое" is now the order of the request, but the item asks whether to attach the guide or
search it. The other section joins of the module each raise the next question.
Rule: After a paragraph is moved or added at the end of a section, reread the last sentence before every heading
together with the first sentence after it, and check that "то же", "это", "такой" still point at the intended thing.

### 2026-12-24: 08/02 uses `published.log` as evidence for each run but never says it is cleared between runs (#772, judge_content round 1, pedagogy)

02-permissions-modes/theory.md:79 says the allowed run added a line to `published.log`. The next run (:106) is refused and
the text says "журнала нет", and :151 proves the bypass by "в `published.log` есть строка". The script only appends, and no
sentence says the file was removed, so the reader sees a file vanish without a cause, and the line at :151 could be the
old one. A learner who repeats the commands still has the log after the refused run.
Rule: When several runs share a folder and a file is the evidence, say in the text how the folder is reset before the next
run, then walk the runs in order and check that each "file is there" or "file is not there" follows from what was said.

### 2026-12-24: "Хранится только разговор" says less than a resumed session restores (#772, judge_content round 1, accuracy)

03-sessions-headless-ci/theory.md:195 gives "Хранится только разговор" as the reason to pass flags again. The cited sessions
page ("What a resumed session restores") says a resumed session restores "the conversation along with the state saved in it",
and lists the model for `--resume` and `--continue`. The advice is right (the page lists `--tools`, `--allowedTools`,
`--settings` and others under "Flags to pass again when you resume"), the reason given for it is not.
Rule: A "только" added to explain a rule is a claim of its own. Check it against the whole section it comes from, or give the
rule without the reason.
