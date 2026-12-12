---
title: "Handoff template (agent to main session)"
author: ""
model: ""
status: draft
---

Copy to `HANDOFF-<topic>.md` in your lane, one file per task. Never overwrite or edit an earlier handoff. The first line of the body is the status line.

STATUS: DONE | NEEDS-DECISION | BLOCKED

## Done
What ran or was written, with file paths, hashes recomputed (not retyped) and counts as the tool printed them.

## Coverage
One row per input in the brief, in its order. Status is exactly one of READ IN FULL, PARTIAL, SKIPPED, NOT OPENED. Evidence for READ IN FULL and PARTIAL is a tool name plus pages, lines, seconds or a count ("yes" is not evidence). PARTIAL, SKIPPED and NOT OPENED also give a reason.

| Input | Status | Evidence |
|---|---|---|
| `path/to/file` | READ IN FULL | read_file, pages 1-15 |
| `path/to/other` | PARTIAL | read_file, lines 1-120 of 340; limit hit |

## Not done
What was left, and why.

## Unverified
What you did not check, everything you assumed, and anything that came from a user or teammate statement. Write "none" only if true; "none" on a handoff with PARTIAL rows fails review.

## Needs a decision (only for NEEDS-DECISION or BLOCKED)
The question, the options, and your recommendation in one line.

## What to log
One line per action, for the main session. Do not write to `log.md`.

## Candidates (models with report rights only)
Decision or gotcha candidates with the source line. The main session registers them only after the user's verdict.
