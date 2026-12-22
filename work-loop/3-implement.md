# Stage 3: Implement

**Goal:** working code that does what the plan says, and nothing else.
**AI help:** high in a production step. In a learning step, the participant writes or explains the key part.

| | |
|---|---|
| **Inputs** | The approved `plan.md` and the files it names |
| **Output** | Code in `project/src/`, tests in `project/tests/` |
| **Don't** | Change the plan's expected value, its tolerance, or the scope |

## Before you start

If `plan.md` has no approval from the participant, stop and go back to `2-plan.md`.

In a learning step, first ask the participant which part they will write or explain.

## Steps

1. Build in small pieces, and run the code as you go.
2. Write the planned tests along with the code, and run all the tests at the end.
3. Keep parameters in one place, with units. Don't bury numbers in the code.
4. Save the exact commands you used, so that the result can be reproduced.
5. Go to `4-validate.md` without waiting.

## Work alone, but stop and ask if

- the plan is wrong, or you would have to deviate from it
- you need a permission that the plan doesn't list
- the same problem survives three attempts
- the data aren't what the plan describes
- a run will take much longer than 10 minutes

When you stop, say what happened, what you tried, and one option you recommend. If the participant agrees to a deviation, add it to the plan under a `## Deviations` heading.

Never make a test pass by weakening it, skipping it, or hard-coding the answer.

## Done when

- [ ] The code runs from a clean start with the saved commands
- [ ] All the tests were run, and you have their real output
- [ ] Every deviation is written in the plan
