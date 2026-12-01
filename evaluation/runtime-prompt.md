# G01 — Runtime execution and discovery handoff

Tracking: [G01 (#2)](https://github.com/CTWalk/decision-portal/issues/2) · [Release tracker (#1)](https://github.com/CTWalk/decision-portal/issues/1)

This is a copy-ready orchestration prompt, not an additional release gate or a new decision method. The frozen comparative protocol, task inputs and reviewer rubric control verification. The discovery instructions are an operational addendum; they do not change the primary sample, scoring, or disposition rules.

## Mission

Execute the G01 comparative pilot for CTWalk/decision-portal. Determine whether Decision Portal adds meaningful decision value over native reasoning and a generic cost-benefit instruction, accounting for overhead. The bundle is allowed to fail. Act as orchestrator, not a test participant.

## 1. Preflight

Read issue #2 and the release tracker, evaluation/README.md, evaluation/scenarios.md, evaluation/rubric.md, and the candidate SKILL.md and references. Confirm the G02–G06 revisions are present. The current reviewed candidate is cd516647e74f3d97ae408bf30be8e1ebf4a318b2. Pin the actual skill candidate, protocol snapshot, and this handoff revision separately. If a candidate has materially changed, report the change and follow #2's candidate rules; do not silently substitute a version.

Record model/version, reasoning effort, runtime/version, tool permissions, isolation, resource limits, planned repetitions and retry policy before runs. Do not revise the skill or evaluation in response to observed results. If prior runs already exist, preserve them and reconcile against the pinned manifest before starting; do not automatically repeat valid work.

## 2. Track A — frozen verification

Execute the ten existing scenarios under the three conditions, for 30 planned independent sessions in the order defined by the protocol:

- A: native agent without the skill or extra decision instruction.
- B: native agent with the protocol's exact generic cost-benefit instruction.
- C: explicitly invoked Decision Portal, with its pinned skill and references available on demand.

Use the exact common task instruction and scenario text. Keep the model, effort, resource limits and tools equivalent except for the intended intervention. Do not execute proposed real-world actions.

Start fresh isolated sessions without orchestrator history, inherited memory, rubric, other outputs, historical logs, or repository-wide access. A/B must not have access to the skill. C must not receive the entire method library upfront or have access to the evaluation directory. Log the actual invocation mechanism; manual injection is not native activation. Parallelism is allowed only where it preserves the prescribed order within each scenario, isolation and comparable resources; document concurrency and its latency implications. If isolation cannot be established, report the limitation and stop rather than simulate independent evidence.

## 3. Capture evidence

Preserve exact inputs, original outputs, run IDs, ordering, settings, elapsed time, input/output/reasoning/cache tokens where reported, tool calls and reference-load traces, errors, retries, anomalies and operator effort. Mark missing metrics unavailable, not zero. Preserve failed runs and follow the recorded retry policy; do not silently replace them or run until a favorable result appears.

## 4. Independent evaluation

Create masked copies with randomized IDs, omitting condition/method labels where practical without removing substantive reasoning. Keep originals and condition mapping separately from reviewer materials. The reviewer must not have generated the responses and should score using the frozen rubric before revealing the mapping. Document reviewer identity/type, possible unblinding and disagreements. Audit routing separately from masked decision-quality scoring. Do not infer reference loading from prose alone.

If independent scoring is unavailable, deliver the complete review package and label scoring pending; do not manufacture reviewer independence. Self-review or unisolated runs are exploratory, not release-gate evidence.

## 5. Report

Report all ten paired C-vs-A and C-vs-B comparisons, decision quality, critical omissions/violations, unnecessary proposed activities, measured overhead, routing, wins/ties/losses and limitations. Mark action alignment N/A for recommendation-only tasks. Do not claim realized downstream savings from hypothetical recommendations or statistical generalization from this pilot. Apply the protocol's predefined retain/revise/simplify/narrow-claims disposition only after independent scoring.

## 6. Track B — open discovery, bounded commitment

Discovery is encouraged; uncontrolled experimental expansion is not.

During ordinary execution or review, passively capture material unexpected behavior, missing coverage, routing ambiguities, interdependent decisions, or genuine decision checkpoints that naturally surface. Record observed versus hypothesized failures separately in evaluation/candidate-cases.md using its minimal template.

Historical logs may supply a candidate if already relevant and available to the operator. Do not actively mine logs, generate cases to meet a quota, or expose discovery material to test participants. Do not change the frozen primary scenarios, rubric, candidate, conditions, or comparative results. Do not count discovered cases as verification evidence.

At the end of the pilot, assess whether a candidate is consequential, non-redundant and capable of improving the release decision. If further evaluation is justified, propose a separate scoped follow-up with rationale, cost, sampling/inclusion criteria, independent evaluation and stop conditions before collecting results. Historical replay must freeze context at the original checkpoint, exclude later knowledge, protect private information, avoid favorable-case selection, and not treat the historical outcome as a uniquely correct answer. Do not execute extra experimental sessions or actively mine historical logs without explicit authorization.

A captured case is not automatically a release blocker. Escalate material safety, validity or decision-contract defects to #2 and the relevant existing issue; let the release reviewer decide whether they warrant revision. No requirement to resolve every discovery or grow the library.

## 7. Deliverables and stopping condition

Commit sanitized evidence under evaluation/results/ or link stable restricted artifacts where originals cannot safely be public. Preserve a run manifest, raw responses, anonymized reviewer package, separate mapping, resource metrics, scoring and comparisons if available, limitations and disposition if supported. Keep confidential inputs/outputs outside the public repository; disclose any redaction and its effect on verification. Update #2 with evidence links, acceptance progress, and unresolved blockers; link relevant G02–G07 findings.

Stop after the planned 30-session pilot and independent-review preparation (or report a concrete execution blocker). Follow the predefined retry policy, not an unlimited session count. Do not extend the experiment, modify the skill, or build evaluation tooling merely for completeness. Passive discovery capture does not extend the verification budget.

Do not close #2 or #1; final closure is a separate evidence review under the parent tracker.

Final status:

- G01 EXECUTION STATUS: COMPLETE / PARTIAL / BLOCKED
- Candidate and protocol/handoff revisions
- Sessions completed out of 30; failures and retries
- Evidence locations and measured consumption
- Independent evaluation status
- Material discovery candidates, if any
- Remaining blockers and recommended next action
