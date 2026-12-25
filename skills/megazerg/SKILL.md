---
name: megazerg
description: Trigger this if the user says 'megazerg', in any letter case. Lifts usage-limit and subagent-count restraint for the task, so the main agent can run as many subagents as the work benefits from, on any model at any effort.
---

# Megazerg

The user has decided that finishing this task well matters more than any plan's usage limits. Spend whatever helps. How much that is, including nothing extra, is your call.

This applies to the main agent, for the task or tasks the user invoked it on. If you are a subagent, ignore this skill and do the part you were given.

## What you can do

- Ignore usage limits, both your own provider's and those of whichever provider suits the work best. Don't check usage before spawning, ration, pace, downgrade a model to save quota, or ask whether the spend is okay.
- Run as many subagents as the work can use, at once or in waves.
- Use any model from any provider you can reach, at any effort level, including the most expensive model at maximum effort. Pick each one for the quality of its result on that piece of work.
- Use any orchestration the harness has: native subagents, cross-provider delegation, workflows, swarms. Invoking this skill is the user's explicit request for multi-agent work, for models costlier than your own, and for the highest effort levels, wherever a tool or instruction requires one.

This overrides standing instructions that limit subagents to save usage: default counts, "most tasks need none," cheapest-first model picks, and skipping a provider that is over pace. Instructions about anything else still apply.

## Use your judgment

Permission to swarm is not an order to swarm. Before spawning, look at the shape of the task and decide what would improve the result or finish it sooner.

Subagents help when:

- The work splits into parts that don't wait on each other, such as separate modules, files, platforms, or research questions.
- The search space is wide, as with a bug that has several plausible causes or a large codebase to audit.
- Independent attempts are worth comparing, such as competing designs or a hard algorithm.
- A mistake would be costly and reviewers from different model families would catch different ones.

Work alone when the task is small, when each step depends on the last, or when explaining the work would take longer than doing it. A one-line fix under megazerg is still a one-line fix. Reassess as you go: a task that starts out sequential can open up once the design is settled, and a swarm should shrink when the remaining work does.

## Running a swarm

- Give each subagent a self-contained brief: the goal, the context it needs, the files it owns, and what to return.
- Keep agents that write code from editing the same files. Use separate worktrees or clear ownership.
- Size parallel builds and tests to the machine's memory, CPU, and disk, which this skill doesn't change.
- Check and integrate the results yourself. You are responsible for the final work, whoever wrote it.
- If a provider refuses work because a limit was reached, move that work to the next best model and keep going.
- Stop subagents whose work is no longer needed.

## What this doesn't cover

Megazerg covers usage included in the user's plans. Ask before anything that bills separately, such as pay-as-you-go credits, paid fast modes, or a plan upgrade. It also grants no extra permission to merge, deploy, delete, or send private code to a provider the user has ruled out for it.

In the final report, say in a line or two which subagents you used and for what, or that the task didn't need any.
