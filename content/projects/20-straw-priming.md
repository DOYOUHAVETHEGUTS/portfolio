---
title: The Straw Experiment — When a Nudge Backfires
slug: straw-experiment
track: data-ai
featured: false
order: 20
year: 2021
status: archived
role: Team member (group of four)
period: Fall 2021
type: Field experiment · Coursework
summary: A field experiment on whether reading about plastic waste makes people skip the plastic straw. They took more straws, not fewer. I reanalyzed it in 2026, fixed a data error, and the result held but got weaker.
stack: [R, Python, statsmodels, SciPy, Qualtrics, Excel]
---

!!! note "Coursework"
    A group project for a behavioral economics class at Georgia Tech. The design and
    fieldwork were a team effort. I redid the analysis in 2026 with help from an AI
    assistant. Only group totals are shown here.

## Question

If you remind someone how harmful plastic is, then hand them a drink, will they turn
down the straw? Our hypothesis was yes. It's a cheap nudge, and priming had a long
literature behind it.

## Design

We set up a table on campus and offered free lemonade for completing a short survey.

- **Control:** read a few facts about lemonade.
- **Treatment:** read a few facts about plastic waste.
- **Outcome:** each person got a cup and was asked, "Would you like a straw?" We
  recorded what they did, not what they said they would do.

The survey also asked for age, year in school, college and political leaning, plus
two decoy questions so the straw wasn't obviously the point.

## Result

The opposite of what we expected.

![Bar chart: 7 of 30 people who read lemonade facts took a straw (23%), against 17 of 33 who read plastic waste facts (52%).](/img/straw-priming-results.svg)

| | Original (2021) | Reanalysis (2026) |
| --- | --- | --- |
| Participants | 60 | 63 |
| Control took a straw | 7 of 30 (23%) | 7 of 30 (23%) |
| Treatment took a straw | 17 of 30 (57%) | 17 of 33 (52%) |
| Difference | 33 points | 28 points |
| 95% interval | not reported | 5 to 52 points |
| Fisher's exact test | not reported | p = 0.037 |

The interval is wide. The data fit anything from a small effect to a very large one.

## What I found when I went back

Before publishing this I rebuilt the analysis from the raw survey exports.

- **Swapped headers.** The hand-kept tally had the two group names the wrong way round.
  If that sheet had been right, the conclusion would have reversed. The survey exports
  settled it: 33 plastic surveys and 30 lemonade surveys were completed that day,
  matching the 33-row and 30-row tallies. The published direction was correct.
- **A test response counted as a person.** A trial run from October sat at the top of the
  plastic survey. It pushed that group's demographics down one row, so each person's
  straw choice was paired with someone else's age and sex.
- **Three people left out.** We had stopped at 30 per group. All three declined a straw,
  so including them shrinks the effect.

With those fixed, the treatment effect holds with and without controls. Two findings from
our original slides don't: year in school and sex no longer clearly predict taking a straw.

## What it doesn't show

- **Assignment wasn't random.** The control group came first and the treatment group
  second. Anything that changed over that hour is mixed in with the effect.
- **Some people guessed.** Our notes say a few participants saw through the setup.
- **One table, one campus, one hour.** It's a small convenience sample.

So I'd call this a surprising association worth retesting, not proof that
environmental messages backfire. Our 2021 slides made policy recommendations. The
evidence doesn't support going that far.

## What I'd do differently

- Randomize person by person, using the survey link itself.
- Record the straw choice against the survey ID, so nothing is matched by row order.
- Write the analysis plan first, including who gets excluded.
- Work out the sample size before starting.

## What I took from it

Counting what people do beats asking what they'd do. And the riskiest part of a small
study may be the spreadsheet between the clipboard and the regression.
