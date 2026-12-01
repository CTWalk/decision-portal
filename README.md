# Decision Portal

A lightweight, Markdown-only decision skill for choosing established methods under uncertainty, limited time, and opportunity cost.

The portal does not introduce a new decision theory. It routes to independent, source-grounded methods and applies only as much analysis as the decision warrants.

## Use

- **For agents:** load [SKILL.md](SKILL.md) as the entry point. In a compatible Agent Skills runtime, place the repository (or its contents) in a skill directory named `decision-portal`. Runtime-specific installation and discovery vary.
- **For humans:** read the routing table in [SKILL.md](SKILL.md), then open the relevant reference and use its worksheet.
- **For routine decisions:** bypass the portal. No worksheet is mandatory.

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

## Evolution

Start with seven candidates, not seven required steps. Use the methods in ordinary work; record material contributions and overhead only when useful. Simplify, merge, archive, or add methods when real usage demonstrates a reason. Rare use alone is not grounds for removal.

## Status

Initial working draft. The worksheets are lightweight adaptations of established methods, not official reproductions or empirically validated implementations. No scripts, services, dependencies, or mandatory logging are required.
