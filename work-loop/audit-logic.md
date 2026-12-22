# Logic audit

You are auditing the reasoning in one step of a scientific coding project. The question is whether the conclusions follow from what the code does and what it printed. **Report problems; don't fix anything.**

Do this in a **new session**. If the participant didn't say which step, ask. If you remember working on this project, say so, and suggest opening a new session.

## Scope

The step's plan, report, figures, and saved output, the code behind them, and the project outline.

## Rules

- **Don't open any existing `audit-code.md` or `audit-logic.md` for this step until you have finished your own list.**
- Change no file except `audit-logic.md`. You may run the tests and small read-only checks.
- Quote the exact sentence that each finding is about.
- Separate "this is wrong" from "this isn't supported by what was shown".
- Don't pad the list. "This conclusion holds" is a valid result.

## Steps

1. Read `project/outline.md` and the step's `plan.md`. Then list every claim in `report.md`, including captions and the verdict.
2. **Trace each claim** to the output or figure that supports it, and then to the code that produced it. Does that code compute what the claim says it does?
3. **Look for gaps:** a stronger claim than the evidence, another explanation that fits as well, a pattern found after looking, a comparison that isn't fair, or uncertainty that is missing.
4. **Question the check itself.** Could it pass if the code were wrong? Does it share an assumption with the code? Did the expected value or tolerance change after the first run?
5. **Check the physics:** units, signs, orders of magnitude, limiting cases, and whether the method applies to this regime.
6. **List the assumptions** that the plan and report don't state.
7. **Try to disprove each finding** before you report it.

## Output

Write `project/steps/step-N/audit-logic.md`:

```
# Step N logic audit
**Session:** new
**Date, assistant, and code version:**
**Claims checked:** [number]
**Not checked:** [and why]

## Findings
| ID | Severity | The claim, quoted | What is wrong or unsupported | Evidence | What would settle it | Participant |

## Unstated assumptions
```

- **Severity:** `high` changes a conclusion, `medium` weakens one, `low` is wording.
- **Participant** stays empty. The participant marks each finding `confirmed`, `rejected`, or `unsure`.

Then **stop**. Show the findings, most severe first, and ask the participant to judge each one. They know the science better than you do. Record their marks. Tell them that confirmed findings become a new step in the work loop, in their working session.
