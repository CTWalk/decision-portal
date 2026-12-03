# Decision Portal

A Markdown skill for deciding whether to act, gather evidence, or stop. Start with the best available action and ask whether more work could change it enough to justify the effort and delay. Seven optional worksheets help with decisions that need a particular method.

## Use

For a Codex project, create `.agents/skills/decision-portal/` and copy this repository’s `SKILL.md` and `references/` into it. In a fresh task, type `$decision-portal` followed by your decision. For manual use, start at the [entry point](SKILL.md).

An offline installation check on macOS with Codex CLI 0.173.0 found the revised skill in a fresh project after copying those nine Markdown files. On Codex CLI 0.172.0, the previous candidate was discovered in a trusted project and explicitly invoked by name. Two earlier unprompted trials recorded one relevant activation and one routine bypass. Their isolation limitation and the small sample restrict what can be said about automatic activation. [Evaluation report](evaluation/results/decision-portal-pilot.md)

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

This is a revised candidate. The previous version tied a short cost-benefit prompt on all ten frozen scenarios and used more tokens. The revision makes the short decision the default and keeps the source-attributed worksheets available on demand. The published comparisons evaluated the previous version. [Evidence and design rationale](evaluation/results/decision-portal-pilot.md)
