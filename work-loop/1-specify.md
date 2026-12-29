# Stage 1: Specify

**Goal:** one page that says what the project will do and how you will know it works.
**AI help:** moderate. The participant sets the goal and the checks; the assistant asks and drafts.

| | |
|---|---|
| **Inputs** | `registration/my-brief.md`; `project/ideas-from-other-fields.md`, if it exists |
| **Output** | `project/outline.md` |
| **Don't** | Write code |

## Steps

1. **Read the brief.** Git ignores it, so an online session may not see it. If it's missing, ask the participant to paste it. If they never wrote one, ask for the goal, the data, the known answer, and the first visible result, one at a time.
2. **Ask first, one question at a time:**
   - What has changed since you wrote the brief?
   - Which machine will run your code, and how much AI usage do you have left today? (The brief doesn't record either.)
   - If only one thing works by the end of the day, what should it be?
   - What is most likely to go wrong?
3. **Test the known answer.** Ask whether it could still come out right if the code were wrong. If so, help the participant find a stricter one. If there is none, plan a test on synthetic data with a known input.
4. **Look at the starting point.** If there is existing code, ask the participant to copy the relevant part into `project/src/`, and read it. Confirm that the data are in `project/data/` or can be read from where they are.
5. **Ask about ideas from other fields**, only if `project/ideas-from-other-fields.md` exists. Read it, then ask: does any of these ideas change your outline? Don't recommend one. "None" is a good answer. At most one goes in, as a later step or a comparison, with its smallest test as the check. Step 1 and the known answer stay as they are.
6. **Draft the outline** with the headings below. Use 2 to 4 steps.
   - Step 1 must produce the first visible result, within one loop.
   - Each step must be checkable by itself.
   - Leave out personal details and the parts of the brief about skills, help wanted, and the bigger version. The outline may become public.
7. **Stop.** Show the outline. Point out its weakest assumption, and ask what to change. Revise until the participant approves it explicitly, then record their approval.
8. Create `project/steps/step-1/`, update `state/HANDOFF.md`, and go to `2-plan.md`.

## Headings of `project/outline.md`

```
# [Project title]
**Approved:** [no, or the date the participant approved it]

## Goal
## Data and starting code
## Known answer
[The value, its source, and how close is close enough]
## Limits
[The machine that runs the code, time, and AI usage, from the participant's answers]
## Steps
| Step | What it adds | How it will be checked | Learning or production |
## Assumptions
## Not doing
## Changes
[Date, what changed, and why]
```

**Learning or production?** In a learning step, the participant writes or explains the key part and the assistant coaches. In a production step, the assistant writes the code and the participant checks it. The participant chooses.

## Done when

- [ ] The known answer names a value, a source, and a tolerance, or a synthetic test
- [ ] Step 1 gives a visible result
- [ ] Every step has its own check
- [ ] The participant approved the outline
