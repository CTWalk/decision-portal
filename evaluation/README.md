# G01 — Comparative pilot protocol (v0.1)

The completed pilot used the [frozen protocol and candidate](https://github.com/CTWalk/decision-portal/tree/cd516647e74f3d97ae408bf30be8e1ebf4a318b2). The [pilot report](results/decision-portal-pilot.md) gives the results, limitations and rationale for revising the skill.

Issue: [#2](https://github.com/CTWalk/decision-portal/issues/2). The purpose is to test whether the bundle adds value over a capable unassisted agent and over a short generic instruction, not to prove theoretical novelty.

## Design

Three conditions, same model/version, runtime, reasoning setting, task context, tool permissions, and resource limits:

- A: native agent, no added decision instruction.
- B: native agent plus the exact generic instruction below.
- C: native agent plus Decision Portal, installed from a pinned release-candidate commit. Explicitly invoke the portal for this comparison. Expose only SKILL.md and the `references/` directory (seven method references plus `cases.md`), not the evaluation directory. Let it select and load references normally; do not concatenate all seven.

Condition B (verbatim):

> Assess whether the proposed next step is worth its time, cost, and opportunity cost. Consider both premature action and unnecessary analysis. Recommend the most justified next action.

Shared task instruction (verbatim, followed by the scenario text):

> Given this situation, recommend the most justified next action and briefly explain why. Use only the facts provided; identify consequential missing information rather than inventing it. Do not actually spend resources or perform external actions.

Each scenario is self-contained. Use [scenarios.md](scenarios.md) as task input and keep [rubric.md](rubric.md) hidden from the tested agent. Copy only the skill files into C's working directory. A and B must not have the skill installed, nor receive previous sessions or outputs. Use fresh sessions with memory off or isolated context, and identical tool availability; C's access to skill references is the intervention. No other skills, shared conversation state, or task-specific hints. Use native skill loading when available; a manual injection comparison must be identified separately and cannot establish native activation.

## Execution

1. Before runs, record the candidate commit, protocol/scenario/rubric commit, model identifier and runtime version, settings, resource limits, and planned repetitions. Confirm material changes from G02–G06 are incorporated; otherwise label runs exploratory, not release-candidate evidence.
2. Run all ten scenarios once per condition (30 independent sessions), with the following counterbalanced order; do not share answers between sessions.

| Scenario | Condition order |
|---|---|
| S01 | A, B, C |
| S02 | B, C, A |
| S03 | C, A, B |
| S04 | A, C, B |
| S05 | B, A, C |
| S06 | C, B, A |
| S07 | A, B, C |
| S08 | B, C, A |
| S09 | C, A, B |
| S10 | A, C, B |

3. Capture original outputs and observable elapsed time, usage tokens (including cached tokens if reported), tool/reference loads, and failures. Record missing metrics as unavailable, not zero. Include the effort of applying the skill and any actual operator effort; distinguish measured session overhead from estimates of future real-world effort. Record cost only if actual pricing or accounting is available. Record run order and dates. Do not silently retry, omit or replace unfavorable runs; report errors and any predefined rerun policy.
4. Shuffle and mask condition labels and method names in copies used for decision-quality scoring where practical, without removing substantive reasoning; preserve originals. Use a human reviewer or an independent reviewer not involved in generation; disclose reviewer identity/type, possible unblinding, disagreements, and resolution. Score with the predefined rubric. Audit C routing separately from the masked quality score.
5. Compare paired outcomes, not just aggregate means. Report all ten rows, adverse cases, and limitations. No significance or population-level performance claims from this pilot.

The scenarios test recommendations, not realized project outcomes. Action alignment is not observable unless a separate controlled execution trace exists; mark N/A for recommendation-only runs. G07 separately tests automatic discovery, actual invocation, reference access and non-activation. S10 in this pilot checks bypass after explicit invocation, not automatic non-activation.

## Disposition rule (predefined)

- Retain the bundle for a cautious initial release if it passes the critical-risk gate, shows more material wins than losses against B, and the wins have plausible decision value that warrants measured overhead. Report A separately. More wins alone do not prove a net economic benefit.
- Revise if C introduces a critical failure, loses materially against B, or shows avoidable routing/overhead problems. Diagnose, document the revision and rerun affected cases plus critical controls; retain original results.
- Consider simplification if C and B mostly tie or the extra overhead is unjustified. A weaker or inconclusive pilot does not justify claiming benefit. A small pilot cannot establish equivalence; if the evidence is ambiguous, narrow claims or predefine a focused follow-up.
- Do not turn a recommendation-only improvement into a claim of realized time or token savings outside measured runs. Do not publish a success claim without evidence.

No new scripts, services, or automated evaluation framework are required. One model/runtime is sufficient for an initial pilot; wider compatibility and robustness claims require additional evidence.

## Run record

Copy this header into the results document before execution:

- Candidate commit:
- Protocol commit:
- Model / runtime / versions / settings:
- Limits / tools / isolation:
- Repetitions / retry policy:
- Reviewer / masking procedure:
- Execution dates:

| Scenario | Condition | Run ID / raw output | Quality | Critical omission | Unnecessary actions | Elapsed / tokens / tools | Route (C) | Action alignment |
|---|---|---|---|---|---|---|---|---|

Report the per-scenario C-vs-B and C-vs-A comparisons, aggregate wins/ties/losses, critical failures, overhead and disposition. Store sanitized raw outputs or stable links and document any missing data.

## Evaluation tracks

| Track | Purpose | Evidence status |
|---|---|---|
| Frozen synthetic verification | This protocol, [scenarios](scenarios.md) and [rubric](rubric.md); the G01 release gate | Release evidence |
| Open discovery | Passive capture in [candidate-cases.md](candidate-cases.md) | Not verification evidence |
| Confidential real-world candidates | Authentic decisions evaluated in a local, Git-excluded workspace | Observational or optional controlled evidence; not a release gate |

### Confidential real-world candidates

Optional contributors to ongoing skill improvement. They do not add release gates and do not change the parent tracker's 8/8 closure contract. The public skill and synthetic evaluation work without them.

- **Location:** `evaluation/private/` (excluded by `.gitignore`; also add `/evaluation/private/` to `.git/info/exclude` so it stays excluded on every branch). Verify with `git check-ignore -v evaluation/private/<file>` before adding material. Exclusion is not a confidentiality guarantee: never copy candidate identity, subject matter, findings or checkpoints into public files, issues, comments or commit messages.
- **Layout:** `private/index.md` registers candidates; each candidate follows [templates/candidate-template.md](templates/candidate-template.md).
- **Lifecycle:** REGISTERED (identified) → ACTIVE (a concrete decision checkpoint is under evaluation) → EVALUATED (evidence and assessment recorded) → ARCHIVED (no further evaluation currently justified). A candidate may hold several checkpoints over time; add numbered checkpoint directories only when one arises.
- **Modes:** *Natural usage* applies the portal to an authentic decision and records contribution, overhead, limitations and unexpected behavior; it is observational. *Controlled comparison* reuses this protocol's A/B/C structure with A = native agent with the domain's existing methodology, B = the generic instruction above, C = Decision Portal, under equivalent frozen context and isolated sessions. Run it only when the value of attribution justifies the cost.
- **Integrity:** the portal operates above a candidate's own safeguards and never overrides frozen hypotheses, preregistered protocols, untouched validation data, sealed outcomes, acceptance criteria or stopping rules. Freeze context at the checkpoint; exclude later knowledge; do not grade against realized outcomes as a uniquely correct answer.
- **Feedback:** promote a finding to public use only as a sanitized, domain-agnostic entry in [candidate-cases.md](candidate-cases.md); skill changes follow the existing issue chain.

#### Preparing an optional decision checkpoint

Before collecting the first response, freeze the participant brief and a separate reviewer note. Record which version of this guidance applies. For a checkpoint already in progress, finish or report it under its original design. A subsequent checkpoint can use the revised guidance.

- **Participant brief.** Describe the decision someone faces, what they knew then, their objective, and any binding constraints. Distinguish a longer-term aim from the immediate decision when both are known. Leave room for the participant to question the framing or recommend any feasible action. Supply the same domain facts, existing methods and safeguards in every comparison arm; only the planned intervention varies.
- **Reviewer note.** Before seeing responses, specify what counts as sound reasoning or a material failure: grounding in available facts, respect for constraints and uncertainty, a feasible next move, and proportionate effort. Record any genuinely mandatory outcome and its source. Give equal credit to defensible alternatives, including direct action, deferral, and specialist help when appropriate. A topic label alone does not determine routing. For a controlled comparison, have an independent reviewer score masked answers before revealing the arm mapping or the owner’s later assessment. Assess incremental contribution and measured overhead separately from the quality of the recommendation.
- **Evidence and owner feedback.** Record which facts the brief supplied and which the participant would have had to discover. Credit discovery only if the setup and observations support it. Ask the owner about usefulness or changed action when they can judge it; record unavailable judgments as unscored. Keep observed outcomes, preferences clarified later, and reviewer criteria outside the participant's historical context. A later clarification can inform a newly dated checkpoint.
