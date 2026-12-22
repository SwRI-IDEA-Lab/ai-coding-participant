# Stage 2: Plan

**Goal:** agree on one step in enough detail that the assistant can build it alone.
**AI help:** moderate. The participant chooses the check; the assistant plans the code.

| | |
|---|---|
| **Inputs** | `project/outline.md`, `state/HANDOFF.md`, the previous step's `report.md` and audits, the code this step touches |
| **Output** | `project/steps/step-N/plan.md`, one page |
| **Don't** | Write or change code |

## Steps

1. **Say what the step is** in one sentence, taken from the outline.
2. **Ask for the check before suggesting any:**
   - How will we know this step worked?
   - What value or behavior do you expect, and how far off would worry you?

   If the participant is stuck, offer kinds of checks: a published value, a limiting case, a conservation law, units and orders of magnitude, or synthetic data. They choose one and supply the expected value.
3. **Ask about real choices only**, at most three, one at a time. Decide small things yourself and list them in the plan.
4. **Write the plan** with the headings below. Include one test that should fail if the code is wrong in the most likely way.
5. **List everything you will need permission for:** commands, packages, downloads. The participant can then allow them now, and you won't have to interrupt later.
6. **Stop.** Show the plan. Ask the participant what they would change, and wait for explicit approval. Record it, and go to `3-implement.md`.

If the step needs more than one loop, propose a split before you write the plan.

## Headings of `plan.md`

```
# Step N plan: [title]
**Approved:** [no, or the date the participant approved it]
**Type:** [learning or production]

## What this step does
## Check, chosen by the participant
| Check | Expected value | Tolerance | Why this value |
## How it will work
[Method, inputs, outputs, and parameters with units]
## Files to add or change
## Tests
## Commands and permissions needed
## Assumptions and small decisions
## Not in this step
```

## Done when

- [ ] The expected value was written down before any code ran
- [ ] Every parameter has a value, a unit, and a source or a reason
- [ ] The participant approved the plan
