# Lab Proof

## First Post-Task Retro Skill Run

**Result — Passed.** I invoked `$post-task-retro` on my first lab notebook, `homeguard_system_v2.ipynb`. The skill returned a usable four-line retro grounded in the notebook’s saved output and captured a rule I can apply in future labs.

> - **Outcome** — I built a HomeGuard simulator that generates readings from four sensors and applies alert rules.
> - **Verification** — The notebook’s saved output shows a three-iteration run in `HOME` mode that reached “Simulation complete!”
> - **Win and mistake** — Testing motion in `AWAY` and `HOME` exposed a bug: both returned `True`, although `HOME` should suppress the alert.
> - **Reusable rule** — Use fixed inputs and assert the expected result in each mode before relying on a randomized simulation.

## First Error Autopsy Skill Run

**Result — Passed.** I tested `$error-autopsy` on the HomeGuard motion alert bug in `homeguard_system_v2.ipynb`. The skill ranked two hypotheses and used a focused code trace to identify the cause and propose a fix.

> - **Symptom** — Motion returned `True` in both `AWAY` and `HOME`. The notebook expected `False` in `HOME`.
> - **Ranked hypotheses** — First, the compound `elif` lets the motion condition bypass the mode check. Second, comparing `system_mode` with the global `current_mode` could make the result depend on global state.
> - **Smallest check** — Trace a motion reading of `True` in `HOME` with `current_mode` set to `AWAY`. The first two branches are skipped, but the standalone motion clause still returns `True`, matching the saved notebook output.
> - **Root cause** — Python evaluates `and` before `or`, so the mode check in the compound `elif` applies only to the door clause.
> - **Proposed fix** — Give motion its own rule that checks `system_mode == "AWAY"` and remove the standalone motion clause from the compound condition.

## First Weekly Skill Review Run

**Result — Passed.** The review used both HomeGuard notes, identified two themes from the same lab, and turned them into one measurable practice focus.

### Inputs used

- First Post-Task Retro Skill Run and First Error Autopsy Skill Run, both based on `homeguard_system_v2.ipynb`.

### Themes

1. **Verifying mode-specific behavior.** The retro records a simulation that completed and a motion check that exposed the wrong result in `HOME`.
2. **Tracing compound conditions.** The autopsy isolated the motion clause that bypassed the mode guard and explained it using Python’s operator precedence.

### Next week’s practice focus (one)

- **Focus** — Before running the next randomized simulation, write two fixed-input assertions for a detected motion reading, one for `HOME` and one for `AWAY`.
- **Why this one** — Both notes point to the same missed behavior. The two assertions make the intended difference observable and repeatable.

### How I’ll practice

1. Run the assertions against the current rule. Expect `HOME` to fail because it returns `True`, and `AWAY` to pass because it returns `True`.
2. After changing the motion rule, rerun both assertions. Count the drill as complete when `HOME` returns `False` and `AWAY` returns `True`.

### Parked for later

- Make tracing compound conditions a separate practice drill after the mode assertions are in place.

## Weekly Skill Review Test Run — Week 1 Bootcamp Notes

**Result — Passed.** The review used the attached module notes to identify three recurring themes and define one measurable practice focus.

## Weekly Skill Review — Python Low-Code Lab

### Inputs used

- [Run & Query Details](../../../Week2_day2_lab_python_low_code/lab-python-low-code/lab_proof.md#run--query-details), including the successful batch and four error tests.
- [Failures and Limitations Hit](../../../Week2_day2_lab_python_low_code/lab-python-low-code/lab_proof.md#failures-and-limitations-hit), covering the working directory, exception import, API arguments, and partial batches.

### Themes

1. **Find failures where they start.** A missing input stopped the first run, and a missing exception import caused all three products to fail. The focused file and validation tests show how a path, line number, product ID, or field name points to the next check. [Failures and Limitations Hit](../../../Week2_day2_lab_python_low_code/lab-python-low-code/lab_proof.md#failures-and-limitations-hit), [Evidence Produced](../../../Week2_day2_lab_python_low_code/lab-python-low-code/lab_proof.md#evidence-produced)
2. **Check the whole batch before calling a run successful.** Missing API arguments yielded zero descriptions, and the assertion caught it. Because processing can skip failed products, the successful run checked output count, nonempty descriptions, and whether the saved JSON matched the generated results. [Failures and Limitations Hit](../../../Week2_day2_lab_python_low_code/lab-python-low-code/lab_proof.md#failures-and-limitations-hit), [Evidence Produced](../../../Week2_day2_lab_python_low_code/lab-python-low-code/lab_proof.md#evidence-produced)

### Next week's practice focus (one)

- **Focus** — Before the next two batch runs, test the helper that reads a file or calls an API with one valid case and one deliberate failure.
- **Why this one** — The file path, exception import, and API argument problems all surfaced when running the pipeline. A focused check makes it easier to tell which helper needs attention.

### How I'll practice

1. Before each batch run, choose one helper and record two expectations. For the JSON loader, a valid file should load and a missing file should raise FileNotFoundError with the requested path.
2. Count the habit as practiced when both checks match their expected outcomes before each full run.

### Parked for later

- Decide how to report partial batches and when retries are appropriate.
