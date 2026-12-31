---
name: architecture-review
description: "Audit existing code or a proposed architecture draft for structural soundness: mutable premises ('because A cannot B'), template inertia, horizontal-core leaks, duplicated rules, pass-through layers, design-flaw vs implementation-drift, and safe deletions."
---

# Architecture Review

## Goal And Boundary

Determine whether an existing codebase or a proposed architecture/plan draft fits real user, operator, and maintenance stories. Treat every structural choice—existing or proposed—as a falsifiable hypothesis, not as a law merely because it exists or matches market templates. Prefer evidence-backed subtraction and dependency inversion over additive layers.

Read-only structural audit: do not write detailed target schemas, implement refactors, or run PR behavioral bug reproduction. Stop at the evidence-backed verdict and recommend the narrowest next phase.

## Scope And Evidence

Choose the smallest scope supporting the claim: a local call chain, cross-boundary path, proposed plan draft, or whole project. Read nearest repository instructions, domain docs, ADRs, and relevant source or plan artifacts before judging; these establish intentional tradeoffs code shape alone cannot reveal. When read-only production/runtime data or deployment facts are available and material, check them instead of guessing scale or bottlenecks.

Build reproducible context:
- **Intent map**: users and human roles, core stories, entry points, non-goals, and accepted tradeoffs.
- **Coverage map**: modules, callers, data/control flow, tests, docs, and what was read, sampled, inferred, or uninspected.
- **Evidence labels**: keep verified facts, inferences, assumptions, and proof gaps distinct.

## Structural Hypotheses

Treat owner placement, dependency direction, interface shape, adapter location, synchronization model, and compatibility paths as hypotheses. For each material hypothesis, state: expected benefit, supporting evidence, counterevidence (recent churn, incidents, duplicated rules, boundary workarounds, test friction, operational blind spots), and disposition (`not-material`, `retained`, `challenged`, `replace`, or `superseded`).

Existing sibling code in the repository is a **candidate under test**, never an automatic best practice.

## Review Lenses

Apply only lenses that affect the current stories:

- **Mutable premises & template inertia**: audit every "cannot B because A" claim and two-system bridge. Separate hard physical/business invariants from mutable legacy schemas, overloaded identifier names, or inherited market templates where changing `A -> X` yields a cleaner global shape.
- **Horizontal core vs. vertical case**: verify that domain-specific or single-tenant requirements live in adapters or extension layers instead of leaking into shared core models or spawning duplicate parallel connectors.
- **Design flaw vs. implementation drift**: determine whether observed friction comes from an unsound underlying model, boundary, or token/contract definition versus callers drifting away from a sound one.
- **Ownership, depth, and deletion**: one owner per fact, policy, and side effect; interfaces hide meaningful complexity; humans and coding agents can trace the main flow without pass-through wrappers or implicit cross-file conventions.
- **Reality of seams**: production variation, a real protocol/ownership boundary, or an independently useful deterministic responsibility justifies a seam—never a single-caller hypothetical or test-only consumer.
- **Equivalence-preserving reduction**: identify layers, tables, flags, or indirections removable via deletion or dependency inversion **without weakening any accepted user-visible invariant or human-role workflow**. Never recommend dropping a user requirement merely to simplify code.
- **Proportionality & durable boundaries**: state, branching, and coordination match actual complexity; durable/external effects preserve cache-vs-truth, ack-vs-commit-vs-visible-result, idempotency, and recovery boundaries.

## Finding Contract

A finding needs a suffering story (current pain or recurring maintenance cost every future change pays), concrete evidence, a named structural mechanism, and a simpler direction. A one-to-one pass-through layer, single-adapter seam with no real variation, or unreachable flag path is a valid `Speculative` or `Worth exploring` deletion candidate—report it at that strength rather than silently omitting it. Approved tradeoffs recorded in ADRs or repository instructions, active migrations, or mere style preference are not findings; list them as `retained` with their source.

Rate each finding as `Strong`, `Worth exploring`, or `Speculative`; `no findings` is valid. Give affected story/modules, evidence, mechanism, disposition, simpler direction, tradeoff, and proof limit. Lead with the conclusion, then coverage, intent map, findings in impact order, and narrowest next step (deletion, technical design, root-cause investigation, or implementation).
