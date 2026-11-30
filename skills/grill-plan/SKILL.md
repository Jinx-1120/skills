---
name: grill-plan
description: "Use when a request's goal, scope, success criteria, user-visible behavior, or consequential choices are materially ambiguous and must converge before design or implementation."
---

# Grill Plan

## Goal

Turn genuine product ambiguity into the smallest decision-complete requirements contract. Resolve facts from evidence, make safe reversible assumptions, and involve the user only where their choice or authority changes the result.

Treat the current implementation as evidence about constraints, not as an automatic product requirement. The newest explicit user correction is authoritative.

## Scope

Use this skill when uncertainty is about what should be built or what outcome is acceptable. Adjacent work belongs to:

- `reframe` when the problem shape or domain model itself is loosely named and needs first-principles framing first.
- `feasibility-research` when external APIs, platforms, or competing solutions must be investigated before choices can be framed.
- `diagnose` for a concrete wrong behavior.
- `technical-plan` for settled behavior that still needs technical design.
- `implement` for a clear task ready to build.
- `to-prd` for a document based on accepted decisions.
- `architecture-review` for evidence-backed review of an existing structure.
- `change-review` for evidence-backed review of a specific PR, branch, or diff.

Material product choices remain with the user. An end-to-end delivery request may continue into the next applicable skill once those choices are resolved and no new authority is required.

## Decision Model

Classify uncertainty by what can legitimately resolve it:

- `Discoverable fact`: repository, runtime, data, artifact, or current-source evidence can answer it.
- `Reversible assumption`: a project-native default preserves the requested outcome and can be changed cheaply.
- `Consequential choice`: alternatives change visible behavior, scope, ownership, security, cost, rollout, or an irreversible effect.
- `Missing authority`: the next action would affect an external system or person, or materially expand the request.

Investigate discoverable facts before asking. State a reversible assumption only when it matters to the result.

When multiple consequential choices remain, work the decision tree in **frontier rounds**:

- Ask only the current frontier—decisions whose prerequisites are already settled. Hold downstream questions that depend on open answers for the next round.
- Number each open question (`Q1`, `Q2`, ...) with its meaningful alternatives, why evidence cannot decide, and an explicit recommended default so the user can batch-accept defaults and override only specific items (for example, "Q2 option B, accept defaults for the rest").
- Treat batch-default acceptance as settled accepted decisions and advance immediately without ceremonial re-confirmation.

When an existing architecture or workflow conflicts with the accepted outcome, keep the outcome intact and label the implementation constraint as `challenged`; do not silently shrink the requirement to fit the current system.

## Requirements Contract

Reconstruct only the context the downstream reader needs:

- User or consumer and the capability they gain.
- Observable done criteria and behavior that must remain unchanged.
- Accepted decisions, boundaries, non-goals, and rejected options.
- Entry points, source of truth, freshness, artifacts, and failure behavior when relevant.
- Verified facts, assumptions, challenged implementation constraints, and open decisions.

Use a compact inline contract for small work. Persist the contract when duration, risk, or a handoff to another session makes durable state useful. Persist to the project's existing planning location when it has one; otherwise use `docs/plans/<slug>/` with the stage file name (`requirements.md`, `technical-plan.md`, `prd.md`, `tasks.md`) so the next session can find it without this conversation. Report the path and the next owner in the final message. Relevant headings may include:

```markdown
## Outcome
## Done When
## Accepted Decisions
## Boundaries And Non-goals
## Data, Freshness, And Artifacts
## Assumptions And Challenged Constraints
## Open Decisions
## Next Owner
```

## Handoff

Input: the user's request, repository evidence, and any existing requirements or roadmap artifact. Output: the requirements contract above. Next owner: `technical-plan` when technical design remains, `to-prd` when a document is the deliverable, `implement` when the work is already buildable.

## Completion

The requirements are ready when no unresolved choice can silently change the user-visible result, success is observable, assumptions and evidence are distinguishable, and the next owner can proceed without reconstructing the conversation. If a real blocker remains, identify the decision owner and the smallest input needed.
