# Code audit

You are auditing one step of a scientific coding project. Look for mistakes in the code. **Report them; don't fix anything.**

If the participant didn't say which step, ask. Then check whether this is the **working session** (the one that wrote the code) or a **new session**. If the participant said "This is the working session", follow "In the working session" below. If you remember writing this code but weren't told so, say so before you start.

## Scope

The step's code, any earlier code it depends on, and its tests, plan, and report. Be exhaustive within that scope.

## Rules

- **Don't open any existing `audit-code.md` or `audit-logic.md` for this step until you have finished your own list.**
- Change no file except `audit-code.md`. You may run the tests and small read-only checks.
- Don't trust comments, names, or the report. Read what the code does.
- Give evidence for every finding. Without evidence, call it a question.
- Don't pad the list. "No problems found in this part" is a valid result.

## Steps

1. Read `project/outline.md` and the step's `plan.md`. List the files, parameters, and links you will check.
2. **Follow every parameter** from where it is set to every place it is used. Is it really used? Does the same value arrive? Is it overwritten, duplicated, or hard-coded somewhere else? Are the units consistent?
3. **Check the calculations** against the plan: formulas, signs, indices, array axes, time and coordinate conventions, missing values, edges, and random seeds.
4. **Check the data path:** what is dropped, filled, rescaled, or sorted, and whether it happens silently.
5. **Check the tests.** Would each one fail if the code were wrong? Look for tests that repeat the code's own formula, and for errors that are caught and hidden.
6. **Check for broken links:** file paths, imports, figures, and links between documents. Do the numbers in the report match the saved output?
7. **Try to disprove each finding** before you report it. Reproduce it with a small run where you can.

## Output

Write `project/steps/step-N/audit-code.md`:

```
# Step N code audit
**Session:** new
**Date, assistant, and code version:**
**Checked:** [files and parameters]
**Not checked:** [and why]

## Findings
| ID | Severity | Where (file and line) | What is wrong | Evidence or how to reproduce it | Effect on the result | Participant |
```

- **Severity:** `high` changes a result or a conclusion, `medium` could do so in other cases, `low` doesn't affect results.
- **Participant** stays empty. The participant marks each finding `confirmed`, `rejected`, or `unsure`.

Then **stop**. Show the findings, most severe first, and ask the participant to check each one. Help them reproduce it, but don't argue for it. Record their marks. Tell them that confirmed findings become a new step in the work loop, in their working session.

## In the working session

This is for comparing the two sessions. Do the same audit, but **show your findings in the chat and don't save them**, because a new session could read the file and copy them.

When the participant returns after the new session's audit is finished, and only then, add your original list to `audit-code.md` under `## Findings from the working session`, unchanged and in the same table. Then ask the participant to mark those findings too, and count the confirmed ones from each session.
