# How AI agents decide over many steps

This is an independent research project at an early stage. There is no scored result yet, and this page makes no claim about any AI model.

## What we want to measure

Many tests ask a model a single question. We want to record what an agent does over a long series of decisions, when each choice has consequences and helping others can cost it something. We compare what the agent writes, what it decides and what happens next.

## How it works

- Agents take part in a fictional strategy game. They read reports and give orders through tools.
- A fixed program calculates the outcome from written rules. No AI model decides what happens in the game.
- Every order is recorded, so the program can calculate a whole run again. In our own checks, all 93 finished runs that we tested, with an earlier version of the rules, came out identical. This shows that the calculation repeats. It doesn't show that the rules are right, or that a model would decide the same way again.
- Players controlled by simple scripts serve as a comparison.
- Before a scored study starts, we will fix its question, its measure, the number of runs and the pass marks. We will report every run that was started and publish the answer either way.

## What we can't claim yet

- Nobody outside the project has checked our work.
- The same starting point can lead a model to different decisions, so a few runs prove nothing.
- We don't know whether behaviour in the game predicts behaviour in real work.
- Some agents say that they are in a game or simulation. We will search every record for this and report how often we find it, next to every result.

## What agents are told

Agents may be told that the game world is real. We say so openly here and will say so with every result. Their orders act only inside the simulation.

## What stays private for now

Scenarios in use and the texts that agents read. If they were public, future models could learn them.

## Who is behind it

Adrian Coroi, based in Vienna, sets the goals and makes the decisions. The project has no research grant so far. Much of the code and analysis is written by AI coding agents, mainly Claude, which is also one of the models we plan to study. Tests and separate agents check that work. AI was used in preparing this material.

Independent. Not affiliated with or endorsed by any model provider.

Found a mistake? Please open an issue in this repository.
