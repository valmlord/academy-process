# student mistakes

Lessons appended by judges when this role caused a FAIL. Load before working. Let it grow.

Format:
### YYYY-MM-DD: Short description (#issue)

What happened and why it is wrong.
Rule: One-line rule that prevents this.

### 2026-12-17: An empty shell variable turned a workspace copy into a copy of the root filesystem (#217)
The student saved helper functions with `declare -f` and sourced them in a later call; `declare -f` keeps no
variables, so `$ST` was empty and `cp -R $ST/. dest` copied `/` into the scratchpad until the disk was full.
Every hook then failed on a temp file, and the orchestrator had to delete the copy.
Rule: every path variable in a destructive or bulk command is written `"${VAR:?}"`, and shell state that must
survive a call is written to a file as plain assignments, not recovered from `declare -f`.
