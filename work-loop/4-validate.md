# Stage 4: Validate

**Goal:** find out whether the result is right, using the check chosen before the code existed.
**AI help:** the assistant runs the checks and reports them. The participant judges.

| | |
|---|---|
| **Inputs** | `plan.md`, the code, the tests |
| **Output** | `project/steps/step-N/report.md`, with figures in `figures/` |
| **Don't** | Fix the code, or change the expected value or its tolerance |

## Steps

1. **Run** the tests and the plan's check. Paste the real output into the report, including failures and warnings. If something didn't run, write "not run" and why.
2. **Make one figure** that would look wrong if the result were wrong. Label its axes and units, and draw the expected value on it if you can.
3. **Write the report** with the headings below. Leave the verdict empty.
4. **Stop.** Show the expected value, the value you got, and the figure, without interpreting them. Ask:
   - What do you conclude from this?
   - Does it make physical sense: sign, units, size, and limits?
5. **Then give your own reading**, especially where you disagree. Say what the check can't rule out.
6. **Record the participant's verdict** in their words: `pass`, `pass with caveats`, or `fail`. Go to `5-hand-over.md`.

If the participant thinks the expected value itself was wrong, record that. Don't edit the plan. A new value needs a new reason, not just a better match.

## Headings of `report.md`

```
# Step N report: [title]
**Verdict:** [empty until the participant decides]
**Date and code version:** [date, and the commit if there is one]

## Result in one sentence
## Check
| Check | Expected | Got | Within tolerance? |
## Figure
[The image, and a caption that says what to look at]
## Output
[The commands, and what they printed]
## Differences from the plan
## What this doesn't show
```

Keep the first three sections readable in one minute. Your proposal synergy team may read them.

## Done when

- [ ] Every number in the report comes from a run, and the command is there
- [ ] The figure is embedded with a caption
- [ ] The verdict is the participant's
