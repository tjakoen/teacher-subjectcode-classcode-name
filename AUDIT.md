# AUDIT.md: the alignment runbook

Checks that this template still obeys its own rules in [CLAUDE.md](CLAUDE.md). Run from the repo
root.

| Check | Command | Pass bar |
| --- | --- | --- |
| Engine tests | `node --test tools/tests/*.test.mjs` | 0 fail |
| Every tool parses | `for f in tools/*.mjs tools/lib/*.mjs; do node --check "$f" \|\| echo "$f"; done` | no output |
| Placeholders, not a real school | `grep -rn "instructure.com" . \| grep -v your-school` | no output |
| Roster holds sample rows only | read `roster/*.csv` | invented rows only |
| No live identifiers | the hygiene script in the parent course platform repo | clean |

Report findings as `file:line`, what, and fixed or flagged. Shared tools must stay identical
across live teacher repos, so a change here is not finished until they have it.
