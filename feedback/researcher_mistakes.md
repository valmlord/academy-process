# Researcher Mistakes

Methodology lessons for investigating. Seeded with research-discipline lessons; append new
project-specific ones as they are found.

### Guessed instead of reading the actual file

Reported how something "probably" works from memory instead of opening the file; the design was
built on a wrong fact.
Rule: Read the actual file. If you cannot verify something, say "could not verify" - never guess.

### Reported code defaults as if they were the live values

Reported the value hardcoded in the source as the effective one, when the runtime config
overrode it.
Rule: Check BOTH the code AND the runtime config (env vars, service definitions, overrides).
A code default is not the live value until you confirm nothing overrides it.

### Incomplete findings - missed one of several inputs

A function took several inputs that each drive its output in different regimes; the research
covered only one, so a fix scoped only that one and left the same problem alive in another branch.
Rule: When something has multiple inputs/branches that each drive the outcome, enumerate ALL of
them and report each - not just the one named in the task.

### 2026-11-10: Named starter.ts:112 as a consumer of a YAML CourseReadError (#117)
Research 4 said a CourseReadError "maps ... to StarterRefusedError in starter.ts:112". That catch wraps only an
lstat of the lesson directory; the YAML loader is never called on that path. The architect copied it into the
operator view. The research also listed only the direct caller of `parseYamlFile`, not the callers of
`readCourse`, so the image-build export (`apps/web/scripts/export-course.ts`) was missed.
Rule: A "maps to" fact names the call path from the throw to the catch, read line by line; a grep hit on the class
name is not a consumer.

### 2026-12-04: "A full settle cannot be faked" stated without the fork attach window (#284, judge_design round 1, security)
Research finding 2a said only a fork allocates a pid, so equal cursor reads cannot be faked except by a wrap. A pid
is allocated in `copy_process` before the child is attached and visible in `/proc`, so a fork in flight at the first
read can yield a child the scan never lists. The architect built Rule D on the claim.
Rule: An "it cannot be faked" claim about a kernel counter names the code path from the counter's update to the
observable state, and says what happens in between.

### 2026-12-07: Free-probe chain let a later check overtake a stop already queued on the same mutex (#377, judge_design round 1, security)
Research 377 section 5 and 6 described a stop "queued on the service's workspace mutex behind an ensure" whose later
check "takes the workspace mutex before the stop does". It did not read `KeyedMutex.run` (`services/workspace/src/
lock.ts`), which chains each task on the key's tail, so a task queued first runs first. The architect carried the
chain into the residuals and the ADR text.
Rule: When a finding says one task gets a lock before another, read the lock's implementation and state its
ordering guarantee with file:line.

### 2026-12-05: Quiz-order inventory covered theory.md only, missed the task.md step lists (#224)
R7 listed seven theory.md lines that put the quiz after the practice, but not the task.md lines that do the same:
"Пройдите квиз" as the last work step (03/04:61, 03/05:44, 05/05:26) and the time budgets that list "квиз: около 10
минут" after the practice items (03/01:11, 03/04:10, 03/05:11, 05/01:10, 05/05:10). Under the gate task.md is shown
only after the quiz is finished, so these lines become wrong, and the design sized the migration from R7.
Rule: When a decision changes the order of lesson parts, grep every learner-facing file (theory.md and task.md) of
every affected lesson for the moved part, not only the file where the order was first noticed.
