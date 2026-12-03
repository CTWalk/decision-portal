# Confidential candidate template

Copy into `evaluation/private/<candidate-id>/` (Git-excluded). Fill only with information that exists; never invent evidence. Nothing in a candidate directory is copied into public files.

```text
<candidate-id>/
├── README.md        # identity and background (section A)
├── decision.md      # current decision checkpoint (section B)
├── context/         # evidence manifest + pinned snapshots (section C)
├── runs/            # actual execution evidence only; empty until a run occurs
└── assessment.md    # section D, filled after a run
```

Prepare each optional run using [Preparing an optional decision checkpoint](../README.md#preparing-an-optional-decision-checkpoint).

Add numbered checkpoint directories (`cp-01/`, `cp-02/` …) only when a second checkpoint actually arises.

## A. README.md

- ID / status (REGISTERED, ACTIVE, EVALUATED, ARCHIVED) / registration date
- Source and pinned revision (private)
- Decision-maker
- Domain and background
- Existing decision-making methodology and safeguards
- Why this candidate is a demanding test (ceiling effects, safeguards, sunk cost, mixed uncertainty)
- Potential evaluation opportunities
- Boundaries: what the evaluation must never do or override

## B. decision.md

- Decision question (verbatim) and checkpoint date
- Objective
- Current alternatives, including waiting, stopping, reframing and operational options
- Known constraints
- Material uncertainty: factual / preference or value / framing
- Existing safeguards the recommendation must preserve
- Information-access boundaries (allowed / forbidden)
- Proposed evaluation mode and justification
- Before the first response, pin the open participant question, the shared facts and existing methods, and the separate reviewer criteria. Keep reviewer material out of participant inputs.

## C. context/manifest.md

- Source revision (immutable pin) and access mode
- Snapshot timestamp(s) of mutable sources (issues, tickets, chats); keep local snapshots
- Relevant documents pinned by revision/hash rather than copied wholesale
- Information available at the checkpoint
- Explicitly excluded information and why (sealed outcomes, later knowledge, personal data)

## D. assessment.md

- Checkpoint, run(s), mode, assessor and independence, date
- Decision quality
- Material contribution of Decision Portal
- Actual overhead (measured; unavailable ≠ zero)
- Missed alternatives
- Critical omissions
- Unnecessary activities
- Observed failure modes
- Potential skill improvements (observed only)
- Owner-reported usefulness or changed action, if observable; otherwise mark unscored
- Evaluation limitations
- Disposition
