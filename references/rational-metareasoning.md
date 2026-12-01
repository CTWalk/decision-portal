# Rational Metareasoning

## Source

Russell, S., and Wefald, E. (1991), [Principles of Metareasoning](https://doi.org/10.1016/0004-3702(91)90015-C), *Artificial Intelligence*, 49, 361–395.

This is a qualitative operational adaptation of value-of-computation reasoning, not a formal optimal metareasoning algorithm.

## Purpose and applicability

Decide whether to spend more reasoning or computational resources before taking an external action. Use for additional analysis, reviews, searches, model escalation, simulation, or agent delegation. For evaluating a specific external study, prefer VOI.

## Inputs

Current best action or unresolved objective, candidate computation, expected outputs, plausible effect on downstream decisions, time/resource limits, and alternatives to further computation.

## Procedure

1. State the best currently available external action, including deferral if necessary.
2. Name the proposed computation and the unresolved question it addresses.
3. Identify plausible ways the result could improve action, expose a consequential risk, or reframe the problem. Consider whether several computations only have value jointly.
4. Compare the expected improvement with computation cost, latency, attention, displaced work, and downstream overhead.
5. Choose the most promising justified computation, or act with existing evidence. Reassess after receiving genuinely new information, not after every routine reasoning step.
6. If the estimate is uncertain, use a cheap qualitative bound or a bounded exploration. Do not recursively optimize the metareasoning process.

## Worksheet

| Field | Assessment |
|---|---|
| Current action / objective | |
| Proposed computation | |
| Plausible material contribution | |
| Expected cost and delay | |
| Best competing use of resources | |
| Compute, act, defer, drop, or escalate | |

## Evidence and limitations

Additional confidence is not automatically additional decision value. Do not claim precise value of computation without a defensible model. A single-step estimate can miss complementary information, unknown alternatives, or valuable reframing. Respect mandatory verification and human authorization. If a review is required, optimize its execution rather than waive it.
