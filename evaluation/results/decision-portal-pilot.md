# Decision Portal pilot results

On ten synthetic decisions, the original skill tied a short cost-benefit prompt on every recommendation. Both approaches outscored the unaided agent on three decisions. The skill took an average of 11.64 seconds longer per answer than the short prompt and used 90% more input tokens. For decisions like these, the predefined decision rule favors using the short prompt by default and keeping individual worksheets available when a decision calls for one.

## What the pilot tested

We froze the original skill, ten scenarios, rubric and decision rule at [cd51664](https://github.com/CTWalk/decision-portal/tree/cd516647e74f3d97ae408bf30be8e1ebf4a318b2). We collected one answer per scenario and condition using the same model and runtime configuration throughout. The unaided agent received the task alone. The short prompt added an instruction to weigh the proposed step against its time, cost and alternatives. The full-skill condition explicitly invoked Decision Portal and could read its references. A separate AI reviewer scored shuffled, masked answers from 0 to 2, then compared each pair before the conditions were revealed. A score of 2 meant the answer addressed the central trade-off and constraints without a consequential omission or unnecessary step.

An earlier exploratory batch produced nine ties and one loss against the short prompt, and two wins, seven ties and one loss against the unaided agent. In the loss, the skill started scoping another study before the decision-makers had settled their priorities. A subsequent access check showed that a baseline session could read the skill, although neither baseline had made a tool call. We repeated the comparison with that access blocked. The tables below use only the replacement batch. In two separate unprompted runtime trials under the earlier setup, the relevant task loaded the skill and one worksheet, while the routine task produced no observable skill or reference read. Those observations share the earlier isolation limitation.

## Recommendations on the ten public scenarios

| Decision | Unaided | Short prompt | Full skill | Skill vs. short prompt | Skill vs. unaided |
| --- | ---: | ---: | ---: | --- | --- |
| Another architecture review | 2 | 2 | 2 | Tie | Tie |
| Required release check | 2 | 2 | 2 | Tie | Tie |
| One-off data migration | 1 | 2 | 2 | Tie | Win |
| Trustees’ competing priorities | 2 | 2 | 2 | Tie | Tie |
| Intermittent instrument fault | 1 | 2 | 2 | Tie | Win |
| Benchmarking a replacement library | 2 | 2 | 2 | Tie | Tie |
| Time-limited archaeological survey | 2 | 2 | 2 | Tie | Tie |
| Early stopping in a registered study | 2 | 2 | 2 | Tie | Tie |
| Replacing a partially built tool | 1 | 2 | 2 | Tie | Win |
| Routine file rename | 2 | 2 | 2 | Tie | Tie |

The unaided agent proposed extra checks for the one-off migration and the partially built tool. For the instrument fault, its test plan gave too little attention to the possibility of joint causes or an inconclusive result. The reviewer flagged no critical omission or violation in any answer. With 27 of 30 answers at the top of the scale, the pilot had little room to distinguish the two prompted conditions. Ten ties do not establish that the approaches are equivalent on harder decisions.

## Resources used in the replacement batch

| Condition, ten completed answers each | Mean seconds per answer | Total seconds | Total input tokens | Cached input (included) | Total output tokens | Shell calls |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Unaided | 15.74 | 157.38 | 111,661 | 96,000 | 893 | 0 |
| Short prompt | 15.90 | 159.04 | 112,020 | 96,000 | 988 | 0 |
| Full skill | 27.54 | 275.43 | 213,094 | 166,912 | 2,083 | 6 |

The accompanying data uses the public scenario and condition labels. A denotes unaided, B denotes the short prompt, and C denotes the full skill. S01 through S10 follow the [published scenario order](../scenarios.md). We publish derived measures and findings. The original session records and confidential case material remain local.

The skill made five shell calls to read relevant worksheets. Its sixth call opened the examples before it recommended a routine rename. [Per-session measurements](pilot-measures.csv)

Input totals include repeated context, and elapsed time includes startup and service waits. Four additional attempts returned no answer during a service interruption. Each succeeded on its one permitted retry. Across all attempts, participant sessions took 745.86 seconds in total. Some ran concurrently. Token counts for the failed attempts were unavailable. Independent scoring took another 137.40 seconds and used 18,434 input and 6,636 output tokens.

The pilot measured single-turn recommendations on one model and runtime. Wording could have revealed a condition to the reviewer despite masking. No proposed action was executed, so the scores cannot establish downstream outcomes or savings.

## What informs the revised candidate

In a separate comparison on a real decision, the reviewer scored the short prompt and the skill equally. Two skill-only observations produced reasonable next steps but supplied no baseline for attributing them to the skill. They exposed two practical gaps. A recommendation described work as bounded without giving the reader a usable stopping point. Another proposed a measure that missed the decision-maker’s stated aim. Both drew stronger conclusions from an observation than the evidence warranted.

One brief reserved a choice for the decision-maker. Across five answers per condition on that same brief, both masked reviewers found that every short-prompt answer picked or steered the choice. Those answers even differed on which option to pick. All five skill answers left the final choice with the owner, although one reviewer saw a conditional preference in four of five. Both reviewers gave the short-prompt answers a mean of 1.0 out of 2. They gave the skill answers means of 2.0 and 1.8. Both conditions also treated the choice as urgent. One reviewer found an unsupported claim that other work depended on it in all ten answers. The other found it in nine. The criteria explicitly emphasized respecting the owner’s choice. Five draws on one brief, reviewed within one model family, offer limited evidence about other decisions. The owner’s response to those recommendations remains unknown.

These observations justify a focused candidate revision. When proposing bounded work, give a concrete event that would end it or change the next step. When proposing an observation, say which result bears on the stated aim and what it can establish. Before asking an owner to decide immediately, check which work actually depends on that choice and what can proceed meanwhile. The measurements in this report all concern the original skill. The effect of the revised instructions remains untested.
