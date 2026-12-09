# Lab proof: Reflection Skills

## Installed skills
- Client: Codex (VS Code extension), project-level skills
- .agents/skills/post-task-retro/SKILL.md
- .agents/skills/error-autopsy/SKILL.md
- .agents/skills/weekly-skill-review/SKILL.md
- Verified: typing `$` in Codex lists "Post Task Retro" labelled "Project"

## Skill 1: post-task-retro

### Positive test
**Prompt:** I just finished setting up my lab fork: forked the repo, added .env, created the skill folders and wrote my first SKILL.md. What should I remember from this before I move on?

**Output:**
```text
## Outcome
- What I finished: Forked the repo, configured `origin` and `upstream`, added a local `.env`, and created the skill structure with your first `SKILL.md`.
- How I verified it: `git remote -v` shows both remotes, and `.gitignore` confirms `.env` is ignored.

## What I Learned
- Worked: Keep personal configuration in `.env`; keep reusable behavior in `.agents/skills/<name>/SKILL.md`.
- Risk or mistake: Never commit secrets, and don't confuse an empty skill folder with a complete skill—each `SKILL.md` needs clear triggers, instructions, and boundaries.
- Reusable rule: Before moving on, verify remotes, confirm secrets are ignored, and test that the skill activates for its intended prompt.
```

### Negative test
**Prompt:** my notebook fails on cell 3 with a KeyError, why?

**Result:** Did not trigger the retro. Codex answered as a debugging question instead:
```text
I need the notebook path and the exact traceback to identify the cause...
A KeyError means code tried to access a dictionary/DataFrame key that does not exist...
```

### Description change
My first description only listed jargon trigger words (retrospective, debrief, lessons learned). I replaced them with everyday finishing words (finished, submitted, merged, stopped), added "even if they never say 'retro'", and added a "Not for…" clause so it wouldn't fire on open bugs or in-progress work.

### Improvement
The "Risk or mistake" line packed two separate points into one. Next I'd tighten step 4 to ask for exactly one risk.

## Skill 2: error-autopsy

### Positive test
**Prompt:** I got this: `KeyError: 'API_KEY'` in config.py line 12. It worked yesterday. Why?

**Output:**
```text
Symptom
- What failed: config.py looks up API_KEY with strict dictionary access.
- Observable signal: API_KEY is missing from the current environment, and the repository's .env file is empty.

Hypotheses
1. The .env file was cleared, replaced, or is no longer being loaded.
2. The variable name changed: the project commonly uses OPENAI_API_KEY, not API_KEY.
3. Yesterday's terminal/IDE session had an exported variable that is gone today.

Smallest check
Run: printf '%s\n' "${API_KEY:+set}" "${OPENAI_API_KEY:+set}"
Both are currently unset in this workspace.

Root cause: os.environ["API_KEY"] requires API_KEY to exist, but it is not defined; the local .env is 0 bytes.
Fix or next action: Restore the expected variable in .env or your shell. Also verify whether config.py should read API_KEY or OPENAI_API_KEY.
Learning tag: Environment variables are session-dependent; a successful run yesterday does not guarantee they are available today.
```

**What this shows:** The agent followed every step: ranked hypotheses, ran one small check, and only stated the root cause after the check gave evidence.

### Negative test
**Prompt:** I just submitted the lab, what should I remember?

**Result:** Did not trigger the autopsy. Codex used the post-task-retro format instead, which confirms the two skills don't overlap.
```text
Outcome
- What I finished: Submitted the lab after diagnosing the missing API_KEY.
- How I verified it: The lab submission completed successfully.

What I Learned
- Worked: Checking environment-variable names and .env loading quickly exposed the issue.
- Risk or mistake: Assuming a variable from yesterday's shell session would still exist today.
- Reusable rule: Validate required environment variables at startup and keep names consistent.
```

### Description change
My first description didn't mention pasted errors or tracebacks, the most common way people ask for help. It also excluded "fixing things silently", which could have blocked normal "fix this error" requests. I added "pastes an error, stack trace or traceback" and removed that exclusion.

### Improvement
- **Autopsy:** My prompt was hypothetical, but the agent mixed real workspace facts (my empty .env) with the invented config.py. Next I'd add a step to confirm the error comes from a real file before inspecting the workspace.
- **Retro (found during this test):** The retro invented a verification ("submission completed successfully") that I never gave it. Step 1 should be stricter: if the user hasn't said how the work was verified, ask instead of assuming.

## Skill 3: weekly-skill-review

### Positive test
**Prompt:** It's the end of the week. Here are my notes, what should I practise next? (followed by the two retros and the autopsy output from this lab)

**Output:**
```text
Inputs used
- learning_skills/error-autopsy.md
- learning_skills/post-task-retro.md
- learning_skills/weekly-skill-review.md
- lab_proof.md

Themes
1. Evidence before conclusions — you noticed invented verification and unsupported workspace facts. (from: error-autopsy, lab proof)
2. Clear boundaries between workflows — you refined triggers and negative tests so retros, debugging, and weekly reviews stay distinct. (from: all notes)
3. Compact, reusable learning structures — you consistently favour short formats with one actionable rule. (from: all notes)

Next week's one focus
- Focus: Practise evidence-first reasoning.
- Why this one: It appears repeatedly and improves both debugging and reflection: separate what is known from what is assumed, then run the smallest confirming check.

How I'll practise
1. For each error, write the symptom, two hypotheses, and one smallest check before proposing a fix.
2. For each completed task, record the exact verification—or explicitly write "not verified."
3. Add one positive and one negative test whenever you create or revise a skill trigger.

Parked for later
- Further polishing skill descriptions and trigger wording.
- Expanding the skill set or designing new workflows.
- Broader reflection on your learning style.
```

**What this shows:** The output followed the format, picked exactly one focus, and cited a source for each theme.

### Negative test
**Prompt:** Plan tomorrow's steps for the next lab.

**Result:** Did not trigger the weekly review. Codex produced a normal task plan instead (orient, run baseline, implement, test, close with proof):
```text
Tomorrow's plan
1. Orient and define "done" — 20 min
2. Run the baseline — 20 min
3. Implement the smallest CLI slice — 60–90 min
...
```

### Bonus test: no notes provided
**Prompt:** Do my weekly review (no notes pasted)

**Result:** Partly failed. Step 1 says to ask for notes if none are given, but the agent didn't ask. It searched the workspace and used lab_proof.md plus the three lab briefs as inputs. The briefs are design documents, not my learning notes.

### Description change
My first description said "review this week's notes", which could also match meeting notes or emails. I anchored it to learning notes (retros, error autopsies, lab reflections), added the case where the user pastes several notes without saying "week", and moved "not without notes" into the description.

### Improvement
The agent treats anything in the workspace as "provided notes". Next I'd make step 1 stricter: only use notes the user pastes or points to, never design briefs, and ask if nothing is specified.

## Reflection

### Hardest description
The hardest skill to describe was `post-task-retro` because it was my first one. I used complicated words, and the YAML broke because I put the description on a new line after `description:`.

### How I learn
I learned more by seeing the skill run than by just reading the brief. Testing showed problems I had missed, and the task made more sense once I understood what a skill is and where it belongs.

### Open question
The agent treated everything in the workspace as input, including files I never mentioned. I still wonder whether a `SKILL.md` can reliably prevent guessing, or whether instructions alone are not enough.

### Rule for next time
For every skill or prompt, I'll run three tests: one that should trigger it, one that should not, and one with missing information. The missing-information test found the most important problems today.