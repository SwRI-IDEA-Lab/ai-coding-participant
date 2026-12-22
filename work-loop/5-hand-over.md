# Stage 5: Hand over

**Goal:** choose what comes next, and leave the project so that a new session can continue it.
**AI help:** high for the record. The participant chooses the direction.

| | |
|---|---|
| **Inputs** | `report.md`, any audits of this step, `project/outline.md` |
| **Output** | An updated `state/HANDOFF.md`, and an updated outline if it changed |

## Steps

1. **Stop.** Ask the participant what comes next, before you suggest anything:
   - **Next step** in the outline
   - **Fix** a failed check or a confirmed audit finding
   - **Addition:** something new that this result suggests
   - **Audit** this step, in a new session (see `CONTEXT.md`)
   - **Stop** for now
2. **If it is a fix or an addition**, write it as a new step in the outline, with its own check, and note it under "Changes". Say what it displaces. If it changes the goal or the known answer, ask the participant to approve the outline again.
3. **Update `state/HANDOFF.md`:** the status table, how to run the project, decisions, open problems, and the next action. Replace old text instead of adding to it. Keep it under one page.
4. **Create the folder** for the next step, `project/steps/step-N/`.
5. **Offer to commit.** List the files first.
6. **Continue** with `2-plan.md`, or stop. If this session has become long, suggest continuing in a new one.

A failed step still gets handed over. Record what failed and what it taught you.

## Done when

- [ ] A new session could continue from the files alone
- [ ] The handoff shows the participant's verdict and the next action
- [ ] The outline matches what you are really doing
