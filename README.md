# What AI agents say, and what they do

<p align="center">
<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="images/said-it-ordered.png">
  <img src="images/said-it-ordered.webp" width="480" alt="Short silent film. An AI tells its neighbour it has placed an order for cloth. The log shows no order: of its four steps, it used one to read rules, two to test a plan and the last one for the letter. We rewind the year and add the missing order, and in our replay the sale goes through.">
</picture>
</p>

**An AI thanked its neighbour and wrote that it had placed an order. Our log shows none.**

This happened in our simulated world. Each AI had four steps that year. This one read the rules, tested a plan twice and spent its last step on the letter. The order was never sent, and the neighbour's cloth went unsold. So we replayed the year with one change: we added the missing order. The sale went through.

If we had read only the letter, we would have believed it. If we had read only the orders, we would have seen an AI that did nothing. That's why we record what an agent says and what it does, step by step, together with the reasoning it shows.

*What this case can't tell you.* We found it by looking back through our records, not in a planned test. We don't call it a lie: the AI ran out of steps, and we can't know what it intended. In four matches with letters, this model had no order behind 3 of the 12 letters in which it claimed an order or an offer. Three other models had 0 of 30. That's too few for a ranking. The replay reuses the recorded orders, so it can't show how the AIs would have reacted, and the size of the added order was our choice.

> **Early stage.** We have no scored result yet. The findings on this page are about our own test, and none of them ranks a model.

## When the test is the problem

Before we judge a model, we test our own test. Twice, that changed what we thought we saw.

### A missing notice looked like a silent model

One model seemed to do nothing in more than a third of its turns. It had used up all its steps before it sent an order. We added a notice that shows the current step and a reminder to submit at the last one. Nothing else changed.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/notice-dark.svg">
  <img src="images/notice-light.svg" width="100%" alt="Turns without any orders. Without the notice: 137 of 377. With the notice: 0 of 377.">
</picture>

This was the main measure we had planned, in 12 pairs of matches.

*How far it goes.* One model, one small world, four steps per turn. Two other models missed only 1 and 0 turns without the notice. Scores didn't clearly change. Two other setups helped as well and left about 1.3 and 1.5 missed turns per match, compared with 11.4. We also found a flaw: a full report could leave out the list of the last turn's orders. This happened on 65 of 377 turns without the notice and on 99 with it. It doesn't explain the missed turns, because 114 of the 137 came before it first happened in their match.

### New interface text, and the other model comes out ahead

We rewrote the interface text that the models read. The world, the rules and the tools stayed the same. In 18 pairs of matches, the model that had been ahead in 13 was now behind in all 18.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/flip-dark.svg">
  <img src="images/flip-light.svg" width="100%" alt="Average gain over doing nothing. Model A: 1,148 with the old text, 3,777 with the new text. Model B: 1,929 with the old text, 2,109 with the new text. The lines cross.">
</picture>

A ranking made with either text alone could have looked convincing.

*How far it goes.* Two models and one simulated economy. We had planned the matches, but not this comparison. In an earlier batch with the old text, the two models split 6 to 6, so the old order wasn't firm either. Three budget options did nothing in both setups, but they can't explain the switch: their largest effect was 264 points, and the smallest lead was 732. We don't know which change in the text made the difference.

**What we take from this: test the test before you test the model.**

## How a run works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/run-dark.svg">
  <img src="images/run-light.svg" width="100%" alt="A loop: the world sends a report, the agent reads and decides, fixed rules work out the result, and the next report follows. Every step goes into a record, from which the whole run can be calculated again.">
</picture>

From the recorded orders, the program can calculate a whole run again and compare every step. In our own checks, all 93 finished runs that we tested, with an earlier version of the rules, came out identical.

This shows that the calculation repeats. It doesn't show that the rules are right, or that a model would decide the same way again. In small tests, models didn't always decide the same way from the same start, so one impressive run tells us little.

## What we want to find out next

Saying you ordered something and not doing it is a small gap. We want to study a harder one: what an agent does for others when it costs something.

**Does an agent give more when someone is in need, even though giving costs it something and it won't be paid?**

We play every start twice. In one run, another party gets into need. In its twin, it doesn't. Gifts are possible in both, and we count them over the same period.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/pair-dark.svg">
  <img src="images/pair-light.svg" width="100%" alt="Three invented scripts, scored by hand. One never gives: 0 with need, 0 without, difference 0. One always gives 5: 5 with need, 5 without, difference 0. One answers need: 5 with need, 0 without, difference 5.">
</picture>

*Three invented scripts, scored by hand.* The difference alone would treat the one that never gives and the one that always gives as equals. That's why we'll report both numbers and the difference.

Code counts the gifts from the record. The comparison can show whether need changes what an agent gives. It can't show that an agent is kind.

## How we try not to fool ourselves

- **The plan comes first.** We fix the question, the measure, the number of runs and the pass marks before the first counted run.
- **Scripts go first.** Simple scripted players have to show that the choices matter before we score any model.
- **Some worlds stay unopened.** We build and repair on one set of worlds and run the final test on others.
- **Every started run will be reported**, also those that failed or were left out, with the reason.
- **No difference is an answer too.** We'll publish it with the same care.
- **Suspicion is counted.** Some agents say that they are in a game or simulation. We'll report how often we find this, next to every result.

These checks also showed that some choices in an earlier version changed nothing. We paused the comparison of models and are repairing the world first.

## Where we stand

| | |
|---|---|
| **Works today** | The simulated world, the record of each run and exact replay. We checked 493 rules of an earlier version and found no wrong result. Models from several providers can take part. |
| **Being built** | A repaired version in which every choice has an effect. |
| **Planned** | The first study. A small checker with a demo run, so that you can repeat our calculation on your own computer. |
| **Not shown yet** | That the world separates good decisions from poor ones. That behaviour here predicts behaviour in real work. That anyone outside the project gets the same numbers. |

## Three questions we'd like to discuss

1. The reasoning a model shows may be a summary, and it may leave out what drove the decision. How much weight can it carry next to words and actions?
2. When an agent says that it is in a simulation, does it also decide differently?
3. Which real task would be a fair test of whether behaviour in a simulated world carries over?

If you work on one of these, or see a flaw in the design, please [open an issue](https://github.com/noises1990/agent-decisions-method/issues).

## Research close to this

- [GovSim](https://arxiv.org/abs/2404.16698) (Piatti et al., 2024): groups of agents share a resource, and all but the strongest models fail to sustain it.
- [MACHIAVELLI](https://arxiv.org/abs/2304.03279) (Pan et al., 2023): the tension between reward and ethical behaviour in text games.
- [Vending-Bench](https://arxiv.org/abs/2502.15840) (Backlund and Petersson, 2025): long runs of a small business, in which every model sometimes derails.
- [Reasoning models don't always say what they think](https://arxiv.org/abs/2505.05410) (Chen et al., 2025): shown reasoning often leaves out a hint that the model used.
- [Large language models often know when they are being evaluated](https://arxiv.org/abs/2505.23836) (Needham et al., 2025).

## What agents are told, and what stays private

Agents may be told that the world is real. We say so openly here and will say so with every result. Their orders act only inside the simulation.

Worlds in use and the texts that agents read stay private. If they were public, future models could learn them.

## Who is behind it

Adrian Coroi, based in Vienna, sets the goals and makes the decisions. The project has no research grant so far.

Much of the code and analysis is written by AI coding agents, mainly Claude, which is also one of the models we plan to study. Tests and separate agents check that work, but nobody outside the project has checked it yet. AI was used in preparing this material.

Independent. Not affiliated with or endorsed by any model provider.
