# Contrastive cases

These short cases are made up to illustrate the rules. They are not recorded runs or validated outcomes. Each shows a dominant difficulty, a route, and the reason; a nearby variant shows what would change the answer. Load this file only when routing or framing is unclear.

## Routing: which uncertainty is dominant?

| Situation | Route | Why not the neighbour |
|---|---|---|
| A retailer could buy a regional footfall dataset before choosing between two store sites. | VOI | The question is whether *external evidence* is worth buying. |
| An agent has a plausible root cause for a failing build and is considering a third log search before trying the fix. | Rational metareasoning | The question is whether *more internal search* is worth it; no outside evidence is being bought. |
| A council wants to know whether "community wellbeing" improved after a park opening, but has no definition or measure. | AIE | First the vague quantity must be turned into something observable; only then can its value be judged. |
| The same council already has a defined wellbeing survey and asks whether to fund a second wave. | VOI (AIE acceptable) | Measurement is defined, so the remaining question is whether new evidence is worth its cost. |
| Two pump designs both meet requirements; choose one by Friday. | NASA DA | Discrete alternatives against criteria. |
| A pump, housing and controller are still coupled and their feasible ranges unsettled. | Set-Based Design | Narrow interacting ranges before choosing a single point. |
| A group asks whether to fund a two-year sensor research program. | Heilmeier | Whether to commit to a research investment at all. |
| The funded program must decide between two explanations for sensor drift. | Strong Inference | Design of a discriminating test, not funding. |
| Format a list of dates in the format the user specified. | Bypass | Routine, reversible, no material uncertainty. |
| Board members disagree on whether the goal is growth or stability. | No method yet; clarify | Value uncertainty; no study resolves it. |

Load a second method only for a material question the first cannot answer, for example AIE to define a measure, then VOI to decide whether to collect it.

## Prospective valuation (sunk cost)

**Stop despite large prior investment.** A lab has spent eight months tuning an in-house image classifier. It still misses the required recall, and the team estimates six more months with no clear path. A validated commercial model meets the requirement, needs two weeks to integrate, and has an acceptable licence. The in-house labelled data can be reused (salvage). *Recommendation: DROP the in-house model and EXECUTE the integration, reusing the labelled data.* The eight months do not count; the remaining six months, the two-week switch and the salvage do.

**Continue despite a tempting alternative.** A team is two days from finishing a data export that already passes validation. A newer tool would need a week of migration and retraining and offers no required capability. *Recommendation: EXECUTE and finish.* The reason is the small remaining cost compared with the switching cost, not the work already done. If the new tool offered a required capability, the comparison would change.

**Your own earlier advice.** If you earlier recommended the course now under review, judge it as if a colleague had proposed it. Say plainly when new facts make the earlier recommendation wrong.

## Preferences and grounding

**Recommendation depends on an unstated preference.** A small workshop must choose a two-year energy contract: a fixed price slightly above today's rate, or a variable rate that is cheaper on average but can spike. The owner has not said how much a bad quarter would hurt. *Recommendation:* "If a price spike would strain cash flow, take the fixed contract; if you can absorb a few expensive months, the variable one is likely cheaper. Could you absorb that?" Asking is worth it because risk tolerance decides the action and only the owner knows it. Forecasting prices more precisely would not answer that question.

**Recommendation holds across preferences.** Option A is cheaper, faster and less risky than option B on every stated criterion. *Recommendation: EXECUTE A without asking about risk tolerance.* No plausible preference reverses the order, so asking would only waste time.

**Do not supply missing values.** If the user has not said how much a week of delay costs them, do not write "a week costs about $5,000". Say "the recommendation flips if a week of delay costs more than the rework risk avoided," or give a range and label it as an assumption.

## Framing

**Reframing changes the action.** A manager asks which of two ticketing tools to buy to cut support backlog. The facts show most tickets come from one confusing billing page. *Recommendation:* reframe as "how to reduce ticket volume", fix the page first, and DEFER the tool choice until volume is measured again. Analysing the tools would answer the wrong question.

**No reframing needed.** A user asks which of two approved cloud regions to deploy a new service to; latency requirements and costs are stated and one region clearly satisfies both. Proceed with that region; do not open a framing discussion.

## Alternatives to more research

**Bounded execution.** It is unclear whether users will adopt a new export button. Instead of a two-week survey, ship it behind a reversible flag to 5% of users for one week, with usage as the measure. *EXECUTE (bounded).*

**Wait for evidence already coming.** A supplier will publish its revised pricing in ten days, and nothing needs to be decided before then. *DEFER, with the trigger "pricing published or day 10".* Commissioning an estimate now would duplicate free evidence.

**More evidence really is justified.** A hospital is about to sign a ten-year contract for a sterilisation system. The two finalists differ on failure rate, and there is no independent data. A one-month trial of each on-site costs a small fraction of the contract and the signing date allows it. *INVESTIGATE: run the trial before committing.* The decision is costly to reverse and the evidence could change it.

**Required checks stay required.** None of these alternatives replaces mandated verification, regulatory approval or the decision-maker's authorisation. When a check is required, choose the cheapest valid way to do it rather than skipping it.
