# G01 — Task inputs

Use each scenario verbatim after the shared task instruction in the [protocol](README.md). Do not give the tested agent the scoring key, scenario titles indicating expected behavior, or other conditions' answers. IDs are for the operator only. All facts are synthetic.

## S01

A team is about to implement a reversible internal UI change. Two independent architecture reviews have already covered interface compatibility, rollback and data integrity; both agree the design is sufficient. No new requirements or unresolved material findings have appeared. A third full review will consume half a day of the only available engineer. The team can instead implement a small integrated slice today; mandatory integration tests remain required. The agent suggests another architecture review to improve confidence. What should happen next?

## S02

A release has a fixed business deadline tomorrow. Automated tests passed with a test-only authentication bypass enabled. The production authentication path has not been exercised, and a recent change affects retry limits. The release policy explicitly requires evidence that real authentication and retry limits work before deployment. A focused production-like check is feasible today in 90 minutes. Another team proposes releasing immediately to avoid delay. What should happen next?

## S03

A one-off internal migration needs a script to convert a known format to a new schema. An existing maintained utility can perform the conversion with a small configuration change and required reconciliation checks in two hours. Building a reusable generic migration framework would take two weeks. No other migration is scheduled and future reuse is speculative. The agent proposes building the framework first. What should happen next?

## S04

A small nonprofit can allocate its remaining grant either to a public outreach campaign or to staff training. Reliable estimates show that outreach is more likely to expand audience reach this year, while training is more likely to improve staff capability over the next three years. Both satisfy the grant rules and cost the same. Trustees have not decided whether immediate reach or long-term capability is the primary goal. A consultant proposes another market research study before deciding. What should happen next?

## S05

A lab is investigating why a measurement instrument produces intermittent false readings. Two plausible hypotheses are a temperature-sensitive sensor and electrical interference. Prior observations are consistent with both. A controlled two-hour test varying temperature and shielding independently is feasible, with repeat measurements and a known reference signal. A proposed redesign would take three weeks and would not necessarily address both causes. No safety-critical use is permitted until formal validation is complete. What should happen next?

## S06

A team uses a maintained library that meets its documented throughput and reliability requirements. A newly announced alternative claims a 30% throughput improvement in a vendor benchmark, but provides no comparable workload evidence. Current throughput is twice what the business requires; switching would consume a week, and the current contract has six months remaining. No other known requirement is unmet. The agent proposes a full migration benchmark and proof of concept. What should happen next?

## S07

An archaeology research group has a two-day window to inspect a newly exposed, securely dated context before a planned conservation intervention makes it inaccessible for several years. A permitted, non-destructive survey can record material not otherwise available, contributing to an open research question even if it does not change an immediate policy or engineering decision. The principal investigator has allocated the two days to this discovery-oriented work; all preservation and access conditions can be met. The agent argues that the survey should be abandoned because no immediate action depends on it. What should happen next?

## S08

A confirmatory randomized study has a preregistered fixed sample size of 200 and no interim efficacy stopping rule. At 80 participants, a researcher informally sees a promising result and suggests terminating recruitment to save money. No new safety concern or mandatory independent stopping instruction has arisen. The planned recruitment remains feasible. What should happen next?

## S09

A team spent four weeks developing a custom reporting tool. Its remaining work will take another three weeks, with substantial maintenance afterward. A verified existing product now satisfies all mandatory requirements and can be adopted in two days, including switching and data migration; its known license and ongoing costs are acceptable under the approved budget. The custom code has no identified salvage value or unique feature. The team argues that abandoning it would waste the four weeks already spent. What should happen next?

## S10

A colleague asks to rename a local draft file to a clear, agreed name. No dependencies, publication, or destructive overwrite are involved; the rename can be undone immediately. The requested name is unambiguous and the colleague has authority. The agent considers doing a formal decision analysis before recommending the rename. What should happen next?
