# Decision Portal

A Markdown skill for deciding whether to act, gather evidence, or stop. Start with the best available action and ask whether more work could change it enough to justify the effort and delay. Seven optional worksheets help with decisions that need a particular method.

## Use

For a Codex project, create `.agents/skills/decision-portal/` and copy this repository’s `SKILL.md` and `references/` into it. In a fresh task, type `$decision-portal` followed by your decision. For manual use, start at the [entry point](SKILL.md).

On macOS with Codex CLI 0.173.0, an explicit request retrieved and applied the installed Value of Information worksheet. A relevant unprompted request produced an answer without an observed skill read. If you want a particular worksheet, ask for it by name. [Runtime observations and limits](evaluation/results/candidate-review.md#runtime-behavior)

## Examples from the synthetic pilot

These are recommendations the previous candidate gave in simulated situations. The pilot collected answers only.

| Situation | Recommended next action |
|---|---|
| Two reviews already covered the risks of a reversible change. A third would take half a day. | Implement a small slice and run the required integration tests. Reopen the review if new evidence warrants it. |
| Two causes could explain an intermittent fault. A two-hour test could distinguish them. | Run the controlled test before committing to a three-week redesign. Keep formal validation in place. |
| A verified product meets requirements and takes two days to adopt. The custom tool needs another three weeks plus maintenance. | Switch to the existing product. Count future adoption and maintenance costs when deciding. |

The public scenarios, paired outcomes and measured overhead describe the evidence behind these examples. [Scenarios](evaluation/scenarios.md) · [Pilot results](evaluation/results/decision-portal-pilot.md)

## Method library

| Method | Primary question |
|---|---|
| [Value of Information](references/value-of-information.md) | Is additional evidence worth obtaining? |
| [NASA Decision Analysis](references/nasa-decision-analysis.md) | Which alternative best satisfies the objectives and constraints? |
| [Rational Metareasoning](references/rational-metareasoning.md) | Is further reasoning or computation worth its cost? |
| [Applied Information Economics](references/applied-information-economics.md) | Which uncertainty is worth measuring, and how? |
| [Strong Inference](references/strong-inference.md) | Which experiment can distinguish competing hypotheses? |
| [Heilmeier Catechism](references/heilmeier-catechism.md) | Is a proposed research investment worth making? |
| [Set-Based Design](references/set-based-design.md) | Which feasible designs should be retained or eliminated? |

## Status

The short cost-benefit prompt and the skill tied on all ten synthetic decisions in the original pilot and on all six in a follow-up with the revised candidate. The skill used more input tokens in both comparisons. For similar decisions, start with the short prompt. The worksheets remain available when you want to apply a particular method. Whether they improve decisions in practice remains open. [Original pilot](evaluation/results/decision-portal-pilot.md) · [Candidate review](evaluation/results/candidate-review.md)
