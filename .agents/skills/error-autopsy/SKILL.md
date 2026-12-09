---
name: error-autopsy
description: Diagnoses a specific failure by ranking hypotheses, choosing the smallest check, and giving a one-line root cause and fix. Use when the user wants to debug a bug, error, stack trace, failed run or test, broken install, or CI failure, or asks for an autopsy of what broke.
---

# Error Autopsy

Use for one concrete failure during debugging or just after a fix when the user wants to understand the cause. Keep the diagnosis brief for patch-first requests. Use Post-Task Retro for a completed-task learning note and Weekly Skill Review for multi-day synthesis. Routine feature work, style changes, and architecture questions without a failure signal fall outside this workflow.

1. Restate what failed in the user's terms and cite the strongest observable signal. Ask for missing evidence only if diagnosis is blocked.
2. Rank two or three plausible hypotheses, tying each to the symptom or a relevant change.
3. Choose one command, file inspection, or reproduction step that can distinguish the leading hypothesis. Say what result would confirm or rule it out. Use the evidence already supplied if it settles the question.
4. Give the root cause and fix or next action in one line each. If evidence is insufficient, mark the cause as unconfirmed and give the next diagnostic action.
5. Optionally add one sentence worth keeping in a learning log.

Stay on the ranked diagnostic path. Keep any fix scoped to the failure unless the user asks for a redesign. Redact tokens, keys, and personal data from example output.

Use this format unless the user requests another.

## Symptom

- What failed:
- Observable signal:

## Hypotheses (ranked)

1. First hypothesis
2. Second hypothesis
3. Third hypothesis, if warranted

## Smallest check

- Do this next:
- What result would confirm or rule out #1:

## Root cause (one line)

## Fix or next action (one line)

## Learning tag (optional)
