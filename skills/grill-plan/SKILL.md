---
name: grill-plan
description: "Converge materially ambiguous product goals, scope, success criteria, or user-visible behavior before design or implementation: resolve discoverable facts first, propose cheap prototypes when faster than debate, and ask frontier questions with defaults."
---

# Grill Plan

## Goal And Boundary

Turn genuine product ambiguity into the smallest decision-complete requirements contract. Resolve discoverable facts with tools first, make safe reversible assumptions, and involve the user only where their choice or authority changes the user-visible result.

Treat current code as evidence about constraints, never as an automatic product requirement. The newest explicit user correction is authoritative. Use this skill only when *what* should be built or *what outcome* is acceptable remains materially unsettled; once choices converge on an end-to-end delivery request and no new authority is needed, continue to technical design or implementation.

## Decision Model

Classify every open uncertainty by what legitimately resolves it:

- **`Discoverable fact`**: repository, runtime, data, artifact, or primary-source evidence can answer it—investigate before asking.
- **`Reversible assumption`**: a project-native default preserves the requested outcome and changes cheaply—state only when it matters.
- **`Cheaply testable hypothesis`**: experiential UX, interaction feel, or uncertain product demand cannot be settled from existing facts or prose alone, AND building an isolated prototype or live probe costs less than multi-round debate—propose a bounded throwaway experiment (observable pass threshold + default kill/discard rule) instead of forcing abstract guesses.
- **`Consequential choice`**: alternatives change visible behavior, human-role workflows, scope, ownership, security, cost, rollout, or an irreversible effect.
- **`Missing authority`**: the next action affects an external system/person or materially expands the request.

When multiple consequential choices remain, work the decision tree in **frontier rounds**:
- Ask only the current frontier (decisions whose prerequisites are settled); hold downstream dependent questions for the next round.
- Number each open question (`Q1`, `Q2`, ...) with meaningful alternatives, why evidence cannot decide, and an explicit recommended default so the user can batch-accept defaults and override only exceptions.
- Treat batch-default acceptance as settled accepted decisions and advance without ceremonial re-confirmation.

When existing code or naming conflicts with the accepted outcome, keep the outcome intact, check whether an overloaded identifier or mutable legacy assumption caused the conflict, and label the implementation constraint as `challenged`—never silently shrink the requirement to fit legacy code. When serving non-engineering roles (such as designers or operators), preserve their native workflow and non-delegable human judgment explicitly.

## Requirements Contract And Persistence

Include only what downstream readers need: target users/roles and gained capability; observable done criteria and unchanged behavior; accepted decisions, non-goals, and rejected options; relevant entry points, sources of truth, freshness, and failure rules; verified facts, assumptions, challenged constraints, and open decisions.

Check the project's planning directory or `docs/plans/<slug>/research.md` first when prior research exists. Keep small contracts inline. Persist durable or cross-session contracts to the project's planning directory or `docs/plans/<slug>/requirements.md`, opening with a compact state header:

```markdown
<!-- state-header: base=<git-short-sha> | updated=YYYY-MM-DD -->
- Locked Decisions (`[user]`): ...
- Verified Facts (`[evidence@sha/date]`): ...
- Open Assumptions (`[assumption]`) / Overturned (`[killed]`): ...
```

Relevant headings: `Outcome`, `Done When`, `Accepted Decisions`, `Boundaries And Non-goals`, `Data, Freshness, And Artifacts`, `Assumptions And Challenged Constraints`, `Open Decisions`, `Next Owner`. Report the saved path and narrowest next step (technical design or implementation) in the final message.

## Completion

Ready when no unresolved choice silently changes the user-visible result, success is observable, evidence and assumptions are distinct, and the next session can act without reconstructing this conversation.
