# content-researcher mistakes

Lessons appended by judges when this role caused a FAIL. Load before working. Let it grow.

Format:
### YYYY-MM-DD: Short description (#issue)

What happened and why it is wrong.
Rule: One-line rule that prevents this.

### 2026-10-27: Permission-rule findings omitted the exceptions that change the lesson (#15)

The #15 research summarised CC permissions as "allow cannot carve exception from deny" without
the documented `!` gitignore negation in deny/ask lists (same settings source only, cannot reopen
a directory blocked as a whole), the allow-vs-deny depth asymmetry of single-segment patterns
(`Edit(src/**)` as deny matches `src` at any depth, as allow only `<cwd>/src`), that a `Read`
deny also blocks Edit/Write on the path, that `Write(path)`/`MultiEdit(path)` rules are accepted
but never match, the built-in read-only Bash set, and hook fail-open on non-2 exits. A check
emulating these semantics cannot be faithful without them.
Rule: When a lesson will emulate a vendor rule engine, extract every exception, asymmetry and
no-op form from the reference page, not only the headline evaluation order.

### 2026-10-28: Research paper findings taken from snippets of a superseded version (#15)

The #15 research recorded Gloaguen et al. (arXiv:2602.11988) as "ICLR 2026: unnecessary
requirements make tasks harder, LLM-generated files reduced success" while noting "from
snippets". Those are v1 (2026-02-12) abstract phrasings. The version live at checkedAt is v3
(2026-09-29): context files "do not generally improve task success rates" (+20% cost);
LLM-generated files drop in 5 of 8 settings without statistical significance; "additional
instructions make the task harder" is stated as a hypothesis. The venue is the MemAgents
workshop at ICLR 2026 (eth-sri.github.io), not ICLR main. The lesson repeated the v1 claims as
findings under "Исследования это подтверждают".
Rule: For a cited paper, read the current arXiv version (note vN and its date) and the
publisher/author page for the venue; never record findings "from snippets" as verified, and mark
a hypothesis as a hypothesis.

### 2026-10-30: Config findings that dropped scope limits, aliases and enumerations (#42, design round 1, accuracy)

The #42 research got four config findings wrong:
- C1 named three provider modes. The env-vars page lists five (also `CLAUDE_CODE_USE_ANTHROPIC_AWS` and
  `_MANTLE`), plus their provider base URLs.
- C1 stated the 2.1.312 shorter-prompt change for unrecognised names as general. The changelog limits it to
  Bedrock, Vertex, Foundry and Mantle.
- C5 said `strictAllowlist` "refuses non-listed hosts in every mode". It omitted that it works only in user,
  managed or `--settings` scope, and that plain `allowedDomains` only pre-allows (other hosts prompt). It
  also missed that `WebFetch(domain:)` allow rules feed the sandbox allowlist.
- C6 omitted `UV_INDEX_URL` (a deprecated equivalent) and `SSL_CERT_FILE` (uv's CA bundle).

The architect built a closed-set check on these summaries.
Rule: For every config key or env var a lesson may grade, record its scope limits, its parsing rule (boolean,
presence-only, exact), every documented alias or deprecated equivalent, and the complete enumeration, with
row counts. A changelog entry is quoted with its stated scope, never generalised.

### 2026-11-03: CLI flag findings without their scope limits; "pending" items the docs already answered (#43, design round 1, accuracy)

The #43 research listed `--tools` among the restriction flags but omitted the CLI-reference sentence "The flag doesn't
affect MCP tools; to deny those too, use `--disallowedTools "mcp__*"`". It recorded `--json-schema` without the
structured-outputs rule that schemas newer than draft-07 are rejected. It left `_FORCE` parsing and the `--tools` value
format as open questions, though the env-vars on/off note and the `--tools` row answer both. The architect built a
"tools enforce read-only" check on `--tools` alone.
Rule: For every flag a check will emulate, copy its whole CLI-reference row, including what it does NOT cover, and
follow its "See ..." link for validation rules. Before marking an item "pending", grep the env-vars and CLI-reference
pages for it.

### 2026-11-03: A "what closes X" list that omitted a flag the same addendum recorded as closing X (#43, design round 2, accuracy)

Addendum 1, section 1c, recorded `--safe-mode` as narrowing with "no MCP, hooks, agents, plugins". The list in 1e, "What
closes MCP", named only `--disallowedTools "mcp__*"`, `--bare` and `--strict-mcp-config`. The architect copied 1e as
the closed set of accepted closures and rejected `--safe-mode`, a documented form with the effect.
Rule: When a finding enumerates the ways to get an effect, grep every CLI row for the effect's noun ("MCP", "hooks",
"permissions") and cross-check it against your own tables in the same file. Say "complete list" only after that grep.

### 2026-12-17: Keyless App Attest recorded from the overview card, without its beta status (#217, design round 1, accuracy)

The #217 research recorded App Attest from the Authentication page only ("call Claude with no key inside the app") and
marked it verified. Its own page (manage-claude/app-attest) says apps use it through the Claude for Foundation Models Swift
package, "which is in beta: it requires the OS 27 betas", and that it needs a physical device. The design then made it the
key of 07 L3 Q8 with no beta label, against its own rule that beta features are called beta in theory.
Rule: For every feature a lesson will key, open the feature's own page (not only the overview or card that links to it)
and record its status, platform and prerequisite limits next to the fact.
### 2026-12-17: Findings quoted the rule sentence and dropped the condition sentence next to it (#217, judge_design round 1, accuracy)
Research 2.4 quoted "A file that only Bash commands changed isn't tracked" without the sentence before it ("Once Claude
has edited a file with its file editing tools ..., `/rewind` undoes changes that Bash commands make to that file
afterward"). Research 1.2 listed what a single-repo cloud session reads without settings.md's first bullet, that cloud
threads in a project apply none of a repository's `.claude/settings.json` permission rules, hooks or `env`. Both keys
the architect built on them (L3-Q3, L1-Q8) are false in the omitted case.
Rule: When quoting a limitation or a "reads X" list, copy the whole paragraph or bullet list it sits in, including the
"once ...", "except ..." and "in a project ..." sentences beside it, and flag each condition as one a quiz stem must state.
### 2026-12-17: Exam code taken from a text extraction that dropped the hyphen (#217, judge_content round 1, accuracy)

Research A1 stated the official code is "CCDVF" as printed in the guide header and table, and "CCDV-F" appears only on
third-party pages. The Dec 7 guide prints "Exam code: CCDV-F" in both the header line and the section 4 table; the
pypdf text the claim rested on lost the hyphen (a non-ASCII hyphen in the PDF). The lesson then taught the inverse:
"CCDVF (often written CCDV-F)", and course.yaml, module.yaml and reference.md use CCDVF.
Rule: A claim about how an official document spells a name, code or symbol is checked against the rendered page, not
against extracted text. When extraction and a rendered view disagree, the rendered page wins; say which one you read.

### 2026-12-17: Streaming usage recorded from one summary sentence, not the example payloads (#217 modules 02-03, judge_design round 1, accuracy)

M5 said cache usage fields "in streaming ... are in `message_start`" and M1 showed only `{"output_tokens": 15}` in
`message_delta`. The streaming page's web-search example has `message_delta` usage with `input_tokens`,
`cache_creation_input_tokens`, `cache_read_input_tokens` and `server_tool_use`, and its `input_tokens` (10682) differs from
`message_start`'s (2679). The architect keyed "input and cache counts arrive in `message_start`" for a cost dashboard.
Rule: For any "field X arrives in event Y" finding, read every example stream on the page and record each event that
carries the field, with any example where the values differ.

### 2026-12-17: A threshold cited to a page that no longer has it, stated as "required" (#217 modules 02-03, judge_design round 2, accuracy)

M3 recorded "SDKs require streaming when `max_tokens` is greater than 21,333 (thinking page)" as verified. The current
Extended thinking and Thinking pages have no 21,333 figure; it survives only in an older docs.anthropic.com copy. The
current Python SDK page says the pre-send `ValueError` fires when a non-streaming request is expected to take longer than
about 10 minutes and that overriding `timeout` disables it, so "required" is false as well. The architect copied the figure
into the 2.4 theory and into the new 2.4 Q4 explanation.
Rule: Every number recorded as verified carries a verbatim quote from the page named in its source line, fetched on the
checkedAt date; a figure found only in search snippets or an old docs host is marked "not on the current page".

### 2026-12-23: Fix spec removed a distractor's only wrong reason and kept the distractor (#575, judge_content round 1, accuracy)

The B Q7 spec rightly dropped the false "all deferred gives 400" reason for option c ("Mark all 38 tools `defer_loading:
true` and add tool search") and kept c as a distractor on "deferring does not change names". The same Tool search page
says "Claude's ability to pick the right tool degrades once you exceed 30-50 available tools. Because tool search loads
only a focused set of relevant tools on demand, selection accuracy stays high", and 05/01 theory tells the learner to
turn tool search on at 10 or more tools. With 38 tools and wrong picks in the stem, c reads as a documented fix. The
same spec's B Q12 wording "start-with-the-strongest advice" misstates the page, which says start with Opus 5.6 while
Fable 5.2 is the more capable model.
Rule: When a fix removes the reason a distractor is wrong, reread the distractor's own feature page and the course
lesson on it for any sentence that makes it a fix for the stem's symptom; if one exists, replace the distractor. A
paraphrase of vendor advice in a fix spec names the model the page names.

### 2026-12-23: Prescribed a checkedAt bump for the hooks source without re-reading the lesson's other hooks quotes (#620, judge_content round 1, accuracy)

Research A1 told the author to bump the 01-verification hooks source to 2026-12-23 after checking only the `continue`
quotes. theory.md:84 still quotes `${CLAUDE_PROJECT_DIR}` as "stays put", and the hooks page (live and the 12-23 copy)
no longer has that phrase: it now reads "**`${CLAUDE_PROJECT_DIR}` remains the same**: it still points at the directory
the session started in". The new date certifies a quote the page does not contain.
Rule: Before prescribing a checkedAt bump, grep the lesson (theory, quiz, task, checks) for every quote attributed to that
source and confirm each one verbatim on the page fetched that day. List any quote that fails as a work item.

### 2026-12-23: Quoted the skill-hooks sentence and cut the "remove one sooner" sentence after it (#621, judge_content round 1, accuracy)

Research A2 gave the hooks.md "**Skill hooks**" quote ending at "`/clear` or `/resume`." The bullet goes on: "To remove
one sooner, see [`once`]", and `once: true` removes a skill hook after its first successful run. The lesson then wrote
the unconditional "после вызова продолжают срабатывать на следующих ходах, пока вы не выйдете", and quiz key c and its
explanation say the same. This is the #217 rule on dropped condition sentences again.
Rule: When a quoted bullet ends with a pointer to an exception ("to X sooner, see Y", "unless", "except"), record the
exception with the quote and mark it as a condition that the theory and quiz text must keep.

### 2026-12-23: Proposed "only" wording dropped one of the three allowed hosts the same finding listed (#632, judge_content round 1, accuracy)

Research E1 recorded the egress allowlist correctly as exactly `api.anthropic.com`, `registry.npmjs.org` and
`platform.claude.com` (`policy.ts:3-9`), yet the proposals for 03, 04 and 05 dictated "сеть открыта только до
registry.npmjs.org (и API модели)". The lesson-author copied it into 03 theory, 04 task, 05 task and 06 theory, and the
round-1 "one wording" cleanup replaced 03's accurate "двух адресов Anthropic" with it. `platform.claude.com` is not the
model API: ADR-0002 says the agent CLI refreshes its OAuth token there. So the "only" list is incomplete in four lessons.
Rule: A proposed sentence that says "only" or "exactly" is checked against the finding's own enumeration before it goes
into the proposal: count the members named in the sentence against the rows of the source list.

### 2026-12-23: "b and c stay wrong" on Opus 5.5 rested on half of a two-sentence paragraph (#577, judge_content round 1, assessment)

For `ccd-structured-output-residuals` the research decided that with "Claude Opus 5.5" in the stem, options b (a complete
`end_turn` reply missing a required property) and c (a string in a number field) stay wrong, citing the main page's
"Claude returns JSON that follows your schema". The next sentence on that page, repeated at troubleshooting#schema-enforcement-failed,
is "In rare cases, a response might not match your schema. On models later than Claude 5.5, a stop reason can tell you
when." Read whole, it says a 5.5 model can still return a rare silent mismatch, so b and c "can still happen" under the
cited sources. The sentences that used to make them wrong ("Type safe: Guaranteed field types and required fields", "5.5
and earlier ... guarantee schema-compliant responses") were gone, as the same research noted. The proposed explanation
("Обязательное поле модель не пропускает", "Строка вместо числа в полном ответе тоже не приходит") had no source, and
the author copied it.
Rule: When a quoted guarantee disappears from the docs, re-justify every distractor that relied on it from a sentence
that is still live. Read the whole paragraph around the quote that replaces it, and write "no live source" when none says it.
