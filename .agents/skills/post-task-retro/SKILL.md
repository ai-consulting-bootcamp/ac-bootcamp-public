---
name: post-task-retro
description: Writes a short learning retro (outcome, how it was verified, what worked, one risk, one reusable rule) right after a task is finished, submitted, merged or stopped. Use when the user wraps up work and wants to capture what they learned, even if they never say "retro". Not for work still in progress, open bugs, or multi-day reviews.
---

# Post-Task Retro

## When to use   
- “Write a quick retro on what we just finished.”
- “Before I move on, capture what I learned from this lab.”
- “Debrief this debug session in four lines.”
## when not to use
- work still in progress
- an active error or bug (use Error Autopsy instead)
- a review of the whole week or multi-day work (use Weekly Skill Review instead)

## Steps
1. Check the task is actually finished. If not, ask before writing anything.
2. Say what happened. Explain what was completed and mention any important file, system, or decision.
3. Say how you checked it. Include the test, command, screenshot, or requirement that confirmed it worked.
4. Capture the lesson. Note what worked and what could have gone wrong, then turn that into one rule to reuse next time.
5. Keep it brief. For simple tasks, use one short bullet per section. Focus on facts, not filler.

## Output format
Unless the user requests another shape, use:

```markdown
## Outcome
- What I finished:
- How I verified it:

## What I Learned
- Worked:
- Risk or mistake:
- Reusable rule:
```

## Boundaries

- Keep it brief and based only on what actually happened; don’t create extra files or turn it into a stakeholder status report unless asked.
