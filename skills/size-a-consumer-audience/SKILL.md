---
name: size-a-consumer-audience
description: Sizes a UK consumer audience and shows how it splits by age and region. Use when the user asks how many UK consumers match a description, wants to compare areas or age groups, or is deciding where to run a consumer campaign first.
---

# Size a consumer audience

Uses the DataMembership tools: `count_audience`, `audience_breakdown`, `get_quote`.

## Steps

1. Agree the audience in one line: who they are, and which part of the UK.
2. Call `audience_breakdown` to see how it splits by age and region. To compare named places, call `count_audience` once for each, with the same filters.
3. Show a short table, largest first. Say which area or age group looks the best place to start, and why, using only the figures returned.
4. If the user wants to go further, price a volume with `get_quote`.

## Accuracy

- Counts come from the DataMembership database, not the whole UK population. Say so if the user is using them as a market size.
- Counts are rounded down. Do not add them up into a more exact figure than they are.
