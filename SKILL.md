---
name: decision-portal
description: Select and apply an established decision method when uncertainty, research effort, delay, or opportunity cost materially affects a decision. Use for research prioritization, evidence gathering, alternative selection, experiments, further reasoning, and design convergence; bypass for routine decisions.
---

# Decision Portal

## Objective

Improve decision quality under limited resources without making the decision process itself an unnecessary expense.

Both premature commitment and prolonged analysis can waste time. Information acquisition is an investment; its value depends on what it enables, including better action, credible knowledge, or future options.

## Route by the dominant difficulty

| Decision difficulty | Load |
|---|---|
| Is additional external evidence worth acquiring? | [Value of Information](references/value-of-information.md) |
| Which alternative best meets the objectives and constraints? | [NASA Decision Analysis](references/nasa-decision-analysis.md) |
| Is another reasoning, search, review, or computation step worth its cost? | [Rational Metareasoning](references/rational-metareasoning.md) |
| What uncertainty should be measured, and how? | [Applied Information Economics](references/applied-information-economics.md) |
| What experiment would distinguish competing explanations? | [Strong Inference](references/strong-inference.md) |
| Should a proposed research program receive resources? | [Heilmeier Catechism](references/heilmeier-catechism.md) |
| How should a feasible design space be narrowed before commitment? | [Set-Based Design](references/set-based-design.md) |
| A routine decision with sufficient evidence and no material unresolved risk | No method; proceed directly |
| The objective, scope, or stakeholders' priorities are unresolved | No method yet; frame or clarify first (step 1) |

Route by what is uncertain, not by vocabulary: evidence about the world (VOI), whether to keep thinking, searching or reviewing (metareasoning), or how to observe a vague quantity (AIE). When two rows seem to fit, or bypass seems right, see the contrastive [cases](references/cases.md); either route is acceptable where they genuinely overlap.

## Operating procedure

1. Identify the decision or research objective, the decision-maker, the current best action (if one exists), hard constraints, and material uncertainty. Name the dominant kind of uncertainty:
   - **Factual**: an unknown state of the world. Evidence can reduce it.
   - **Preference or value**: unresolved priorities, trade-offs, risk tolerance, or time value. Only the decision-maker or affected stakeholders can resolve it; more research cannot.
   - **Framing**: the wrong decision, scope, or alternatives may be under consideration. Reframe before analyzing.
   Clarify only when the answer could change the next action and is reasonably obtainable; otherwise give a conditional recommendation. No questionnaire or mandatory framing phase.
2. Bypass formal analysis if its likely contribution is immaterial. Otherwise choose the most relevant method and load only its reference.
3. Apply the selected procedure proportionately. Use existing evidence before requesting more. Compare further research with its feasible alternatives where relevant: acting on existing evidence, reusing an existing solution, bounded or reversible execution, partial commitment, waiting for evidence already expected (with a named trigger), clarifying, stopping, or escalating. Weigh acquisition cost, delay, exposure while waiting, and displaced work. Consider the strongest plausible alternative, including reframing or inaction.
4. Recommend the next action. Load a second method only if a material unresolved question falls outside the first method's scope. Do not cycle through the library.
5. Stop when additional analysis is not justified, or when the resource limit is reached. If the evidence remains insufficient for a consequential decision, recommend a bounded investigation, deferral, or escalation rather than declaring certainty.

## Guardrails

- Include acquisition cost, delay, switching costs, and the value of displaced work without double-counting.
- Compare the costs of false acceptance and false rejection. Do not treat uncertainty or an inability to name a precise decision-flip condition as proof that investigation has no value.
- **Value decisions prospectively.** Past expenditure that cannot be recovered is irrelevant, including your own earlier work or recommendation. Count future costs and benefits only: completion, maintenance, switching, transition, abandonment, and any salvage value. Challenge the current course against its strongest feasible alternative, including stopping. Prior investment is not evidence of merit. Neither is the cost of switching a reason to dismiss it.
- **Keep inputs in their categories.** Separate user-stated constraints, observations, estimates, inferred preferences, and unresolved value judgments. Never invent probabilities, costs, utilities, or supporting sources. Never supply the user's time value, risk tolerance, priorities, or deadline flexibility as if it were stated. If the recommendation holds across plausible values, say so and proceed. If it flips, state the condition ("if X matters more, A; otherwise B") and ask only when the answer is material and obtainable. Use qualitative comparisons or defensible ranges when quantification is not warranted; numeric scoring is never mandatory.
- Preserve mandatory safety, ethical, regulatory, and scientific validation requirements. Do not use this skill to justify optional stopping in a confirmatory study.
- For exploratory research, knowledge, discovery, and future option value may be legitimate objectives even without an immediate action change.
- Keep this assessment cheaper than the decision warrants. Do not recursively invoke the portal on its own routine steps.
- Recommendations do not authorize external actions or resource commitments beyond the user's instructions.

## Output

Use ordinary prose or the selected method's worksheet. For consequential decisions, capture only the material items:

- Decision or research objective
- Selected method and reason (or bypass)
- Evidence, assumptions, and consequential uncertainty (factual, preference, or framing), with any preference-sensitive condition stated
- Recommended next action: EXECUTE, INVESTIGATE, DEFER, DROP, or ESCALATE
- Material rationale, residual risk, and reconsideration condition if relevant

EXECUTE means act on sufficient evidence; INVESTIGATE means obtain targeted evidence or run a bounded experiment; DEFER means wait for an identified condition; DROP means abandon the specified option or inquiry, not necessarily the overall objective; ESCALATE means seek required authority or expertise. These are recommendations, not execution permissions.

## Evolution

When useful, add three lines to an existing decision record: method selected, material contribution, and actual overhead. Do not create mandatory logs or a new evaluation pipeline.

Retain methods with distinct value, including rare high-impact uses. Simplify overlapping or costly adaptations, archive methods with no demonstrated distinct contribution, and add established methods only for recurring uncovered needs. Do not optimize for a target method count.

## Design foundations

This portal is an adaptation of situational method selection and progressive disclosure, not a new decision theory. See the [Agent Skills specification](https://agentskills.io/specification). The method references distinguish source principles from local worksheets.

The framing step and the distinction between values and information borrow from Decision Quality: Spetzler, C., Winter, H., and Meyer, J. (2016), *Decision Quality: Value Creation from Better Business Decisions*, Wiley, ISBN 9781119144670. See also the Society of Decision Professionals' [Decision Quality](https://decprof.connectedcommunity.org/who-we-are/decision-quality) page. Only the frame and the values/trade-offs elements are adapted here; this is not a full DQ process. The prospective valuation rule follows the sunk-cost literature: Arkes, H. R., and Blumer, C. (1985), [The psychology of sunk cost](https://doi.org/10.1016/0749-5978(85)90049-4), *Organizational Behavior and Human Decision Processes*, 35(1), 124–140.
