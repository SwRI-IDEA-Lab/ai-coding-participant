# Sizing rules

Use these rules to fit a project to about 6 hours of work. The workshop day covers only part of that time, so some work will be left for afterward.

The numbers are starting estimates. Treat them as guidance, and tell the participant when a project is close to a limit.

## Time

| Part | Time |
|---|---|
| Outline and planning | 1 hour |
| Work loops: plan a step, implement it, check the report | 2 to 4 loops of about 1 hour |
| Audit and fixes | 1 hour |

The first visible result must come from the first loop and be reachable in the first 90 minutes of loop time.

## The machine that runs the code: how big can each run be?

Apply these limits to the machine that runs the code, not to the one the participant types on.

- One full run finishes in 10 minutes or less.
- The working data fit in half of the memory the participant can use.
- All data and software are on that machine before the workshop. Don't plan on large downloads during the day.
- If that machine is remote, the connection is tested beforehand, and a small case can run on the computer in front of the participant if the connection fails. If either is missing, list it under "Unknowns and risks".
- Count a GPU only if the participant has already run code on it.
- Count a cluster only if jobs start without a long wait.

If the participant doesn't know the run time, ask for the size of one small case and how the work grows with more data. Record the estimate as an estimate. Don't invent a run time.

## AI plan: how many loops fit?

| Usage capacity | Typical case | Loops |
|---|---|---|
| High | Top-tier plan or API budget, or usage limits rarely reached | 4 |
| Standard | Entry-level paid plan | 3 |
| Low | Free plan, or limits reached within an hour or two | 2 |
| Unknown | Never used for an hour of coding | 2 |

- The participant's experience with limits counts more than the plan's name.
- If they offer to run the proposal synergy session for their team, plan one loop fewer, to leave usage for the end of the day.
- If their capacity is low, they shouldn't run the proposal synergy session for their team. If it is unknown, suggest an hour of real use before the workshop.

## If the project is too big

Cut in this order, and let the participant choose the specifics:

1. Extra features
2. Data range: a shorter interval, lower cadence, fewer events, or a coarser grid
3. Polish, such as interfaces and publication-quality figures

Never cut the check against a known answer.

## Tell the participant the result

Say whether the project fits, fits after their cuts, or still doesn't fit, and why. It doesn't fit if it is over a limit, the data aren't available, no known answer was found, or an AI assistant isn't allowed on the machine that runs the code.

The sizing itself stays in the conversation. The brief records only the outcome: the work loops, what was cut, and any open problem under "Unknowns and risks", in plain words and without hardware or plan details.
