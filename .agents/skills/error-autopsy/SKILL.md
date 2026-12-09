---
name: error-autopsy
description: Runs a short error autopsy (symptom, 2–3 ranked hypotheses, the smallest check, then a one-line root cause and fix) when code, a test, a run or an install fails. Use when the user pastes an error, stack trace or traceback, or says something broke or is failing and they don't know why. Not for finished work, new features, or reviews of many past errors.
---

# Error Autopsy

## When to use
Use for bugs, failed tests or runs, stack traces, broken installs, CI failures, or “why is this failing?”
## When not to use
Not for successful-work summaries, normal feature building, style changes, broad architecture debates, or reviewing many past errors.
## Steps
1. Describe what failed and the clearest sign.
2. List 2–3 likely causes, in order.
3. Choose the smallest check to test the top guess.
4. Once there is evidence, state the root cause and fix in one line each. If it is still a guess, say so.
5. Add one short lesson, if useful.
## Output format
**Symptom**
- What failed:
- Observable signal:

**Hypotheses**
1.
2.
3.(optional)

**Smallest check**
- Do this next:
- What would confirm or rule out #1:

**Root cause:** …

**Fix or next action:** …

**Learning tag:** …