# The work loop

> **Not open yet.** Assistants: follow the "Stop" section of `AGENTS.md` before anything else in this file.

You agree on an outline once. Then you repeat a short loop: plan a step, build it, check it, and decide what comes next.

**To start or continue**, open this repository in your assistant, begin a new session, and paste:

> Read `work-loop/CONTEXT.md` and continue my project.

## The loop

| Stage | File | What you do | Time |
|---|---|---|---|
| 1. Specify | `1-specify.md` | Say what matters most, then approve the outline | 60 min, once |
| 2. Plan | `2-plan.md` | Choose the check and the value you expect, then approve the plan | 10 min |
| 3. Implement | `3-implement.md` | Follow the talk and help if the assistant gets stuck. In a learning step, write or explain the key part | 20 min |
| 4. Validate | `4-validate.md` | Judge the result | 10 min |
| 5. Hand over | `5-hand-over.md` | Choose what comes next, then go back to stage 2 | 5 min |

The times are estimates for a workshop day. Take longer on your own if you need to.

**You are needed twice in each loop:** to approve the plan, and to judge the result and choose what comes next. In between, the assistant works alone.

## Audits

Audit a step before you rely on its result or share it. At the workshop, this happens after lunch. Start with your latest finished step.

1. **Optional comparison:** in the session that wrote the code, paste the first prompt below, and add "This is the working session." Skip this if you are running low on AI usage.
2. **Code audit:** open a **new** session and paste:
   > Read `work-loop/audit-code.md` and audit step N.
3. **Logic audit:** open another **new** session and paste:
   > Read `work-loop/audit-logic.md` and audit step N.
4. **Known answer:** in your working session, ask the assistant to rerun the known-answer check from your outline on the whole project and add the output to the step's report.
5. Mark each finding `confirmed`, `rejected`, or `unsure`. If you did the comparison, return to the working session and ask it to add its own findings to `audit-code.md`.
6. Confirmed findings go back into the loop as a new step: plan the fix, make it, and check it.

A new session hasn't seen the reasoning that produced the code, so it may notice different mistakes. It isn't an independent check, because the same model can make the same mistake twice. Keep the known answer as well. Some assistants also carry memories from one session to the next. If yours does, turn that off for the audit.

## Where things are

```
state/HANDOFF.md     where the project stands; read this first
project/
  outline.md         the approved outline
  steps/step-1/      plan.md, report.md, audit-code.md, audit-logic.md, figures/
  steps/step-2/      the same files, and so on
  src/, tests/       the code
  data/              your data, ignored by git
```

---

## For the assistant: which stage is next?

Read `state/HANDOFF.md`, then use the first row that is true. Tell the participant which stage you chose and why, in one sentence. Read only that stage's file.

| What you find | Go to |
|---|---|
| No `project/outline.md`, or it isn't approved | `1-specify.md` |
| The current step has no `plan.md`, or it isn't approved | `2-plan.md` |
| The plan is approved, but the code isn't finished | `3-implement.md` |
| The code is finished, but `report.md` has no verdict from the participant | `4-validate.md` |
| The report has a verdict, but the handoff doesn't show it | `5-hand-over.md` |
| None of these | Ask the participant which step comes next |

If the files and the handoff disagree, say so and ask. When a stage is done, go to the next one without waiting for a new prompt, but always stop where a stage says "Stop".
