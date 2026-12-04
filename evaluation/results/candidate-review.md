# Decision Portal candidate review

This review covers the Markdown skill and seven worksheets at [bdcb782](https://github.com/CTWalk/decision-portal/tree/bdcb782b9336f7c7536ad5b99d138a4493923ceb). The earlier [ten-case pilot](decision-portal-pilot.md) evaluated `cd51664`. Its results and examples retain that attribution.

## Recommendation comparison

Six synthetic decisions were each answered twice, once with the short cost-benefit prompt and once with the revised skill explicitly invoked. Both arms used the same model, task facts and single-turn constraints in separate sessions. A separate AI reviewer scored the shuffled pairs before learning which condition produced each answer. Three cases revisited earlier scenarios and three were new.

| Across six decisions | Short prompt | Explicit skill |
|---|---:|---:|
| Answers scoring 2/2 | 6 | 6 |
| Total input tokens, including cached input | 74,047 | 142,293 |
| Mean elapsed seconds per answer | 6.96 | 10.03 |

All six pairs tied. The reviewer flagged no critical omission in either condition. Four skill sessions read the entry file. None of the twelve sessions opened a worksheet. The skill used 92.2% more total input tokens in this comparison. The timing includes service waits, and the token counts include repeated context.

This supports keeping the short comparison as the default for similar decisions and making the worksheets available on request. Every answer reached the top of the rubric. With one answer per condition per case, the comparison leaves open how the approaches perform on harder decisions. The trials measured recommendations. Downstream decisions, time saved by users and the effect of using a worksheet on those outcomes remain open.

## Runtime behavior

The tested configuration was a project installation on macOS with Codex CLI 0.173.0. The entry file and its eight supporting files matched the candidate. The installed skill appeared in the runtime catalog.

| Request | What was observed |
|---|---|
| Explicitly use a named worksheet | The agent retrieved and applied the installed Value of Information worksheet. Its answer connected findings to later actions. The owner still had to formulate a question before committing resources and decide which reply would justify that commitment. |
| Respond to a relevant request without an explicit invocation | The agent answered. The session showed no observable skill or worksheet read. |
| Respond to a routine request | The agent answered directly without an observable skill read. |
| Use a required worksheet deliberately omitted from the installation | The agent reported the missing file and stopped before giving the requested advice. |

These observations support documenting explicit invocation on this configuration. They leave automatic selection frequency, other runtimes and the reliability of a complete decision note unresolved. [Installation and invocation](../../README.md#use)

## Decision guidance and sources

The [public pilot](decision-portal-pilot.md) records a switch away from a partially built tool, a choice to retain an adequate incumbent, and cases where further testing was justified. The follow-up included a direct answer to a routine decision, a targeted question when priorities mattered, and a case where the answer identified a measure closer to the stated objective. No follow-up preference or downstream action was observed. The [authored examples](../../references/cases.md) also illustrate waiting for a specific signal, reconsidering earlier advice and choosing among overlapping methods.

The source review covered all [seven worksheets](../../README.md#method-library) and the [design foundations](../../SKILL.md#design-foundations). The references distinguish the cited methods from worksheet adaptations. For example, the research-investment worksheet credits DARPA's questions and identifies the comparison with alternatives as a local addition. Some publisher pages provide only metadata or abstracts, and some require sign-in. The worksheets link alternatives where available. [Heilmeier worksheet](../../references/heilmeier-catechism.md) · [Value of Information sources](../../references/value-of-information.md#sources)
