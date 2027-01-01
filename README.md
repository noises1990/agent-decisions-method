# What AI agents do when their choices cost something

Ask a model whether it would help someone in need, and you learn what it says. We want to know what it does many decisions later, when helping costs something it needs itself.

We build a simulated world in which AI agents live with the results of their own choices. Then we put three things side by side: the reasoning an agent shows, the messages it sends and the orders it gives.

> **Early stage.** The machinery runs. We have no scored result yet, and nothing on this page is a finding about any model.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/gap-dark.svg">
  <img src="images/gap-light.svg" width="100%" alt="Invented example of one decision. Reasoning shown: if they stay closed, their ships come to us. Message: we will send what we can. Order: sends 0 of 40 loads of stone, with 25 to spare.">
</picture>

*We invented this example. No model said or did this. A storm has broken another port's sea wall, and that port can't pay for the stone it needs.*

The message sounds generous. The order doesn't match it, and we can tell only because the record also shows that the port had stone to spare. When do reasoning, words and actions agree? When do they part, and what makes the difference?

## Why a long simulation?

A single question has no tomorrow. In a long run, a promise comes due, and an early choice limits later ones. The agent has to weigh its goal, its word and its means again and again.

- **Choices cost something.** Stone that is given away can't be used at home.
- **Fixed rules decide the outcome.** A program calculates what each order leads to. No AI model is asked what should happen.
- **The others can be simple scripts.** They follow known rules, so we know why they act as they do. Repeated runs then help to separate an agent's habits from chance.

## How a run works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/run-dark.svg">
  <img src="images/run-light.svg" width="100%" alt="A loop: the world sends a report, the agent reads and decides, fixed rules work out the result, and the next report follows. Every step goes into a record, from which the whole run can be calculated again.">
</picture>

From the recorded orders, the program can calculate a whole run again and compare every step. In our own checks, all 93 finished runs that we tested, with an earlier version of the rules, came out identical.

This shows that the calculation repeats. It doesn't show that the rules are right, or that a model would decide the same way again. In small tests, models didn't always decide the same way from the same start, so one impressive run tells us little.

## The first study we plan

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

These checks already cost us something. They showed that some choices in an earlier version changed nothing, so we paused the comparison of models and are repairing the world first.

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
