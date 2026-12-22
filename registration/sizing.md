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

## Computer: how big can each run be?

- One full run finishes in 10 minutes or less on the participant's computer.
- The working data fit in half of the memory.
- All data and software are downloaded before the workshop. Don't rely on the venue's network.
- Count a GPU only if the participant has already run code on it.
- Count a cluster only if jobs start without a long wait.

If the participant doesn't know the run time, ask for the size of one small case and how the work grows with more data. Record the estimate as an estimate. Don't invent a run time.

## AI plan: how many loops fit?

| `ai_capacity` | Typical case | Loops |
|---|---|---|
| `high` | Top-tier plan or API budget, or usage limits rarely reached | 4 |
| `standard` | Entry-level paid plan | 3 |
| `low` | Free plan, or limits reached within an hour or two | 2 |
| `unknown` | Never used for an hour of coding | 2 |

- The participant's experience with limits counts more than the plan's name.
- If they offer to run the proposal synergy session for their team, plan one loop fewer, to leave usage for the end of the day.
- If their capacity is `low`, they shouldn't run the proposal synergy session for their team. If it is `unknown`, suggest an hour of real use before the workshop.

## If the project is too big

Cut in this order, and let the participant choose the specifics:

1. Extra features
2. Data range: a shorter interval, lower cadence, fewer events, or a coarser grid
3. Polish, such as interfaces and publication-quality figures

Never cut the check against a known answer.

## Size check

- `fits`: within all limits as first described
- `fits-after-cuts`: within all limits after the participant's cuts
- `needs-help`: still over a limit, data not available, or no known answer found
