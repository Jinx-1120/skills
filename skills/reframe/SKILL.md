---
name: reframe
description: "Use when a problem, product idea, or cross-domain capability is loosely named and needs first-principles reframing before planning or design: disambiguating competing problem shapes, identifying the 4 to 6 highest-leverage expert primitives with verified references, borrowing models from neighboring fields with explicit analogy break-points, guarding against over-engineering, and rewriting the problem statement."
---

# Reframe

## Goal And Boundary

Reframe an early, cross-domain, or loosely described problem from first principles into canonical domain primitives that sharpen architecture and downstream prompts. Start directly from the user's own files, code, and words—never from a lossy summary.

This is a read-only conceptual framing skill. It does not run requirement interviews (`grill-plan`), research live external API or vendor constraints (`feasibility-research`), design module interfaces (`improve-codebase-architecture`), write an end-to-end technical contract (`technical-plan`), or edit code (`implement`).

## Disambiguate First

If the user's code or description could name more than one structural problem, first list the 2 or 3 problem shapes it could be:

- Give the one canonical term that names each shape.
- State the observable distinguishing sign in the user's domain or codebase that tells them apart.

Pick the likeliest problem shape grounded in the available files and context, explain why, and frame the rest of the response around it.

## Core Primitives

Present the **4 to 6 highest-leverage expert concepts or terms**, ranked by how much each would change what actually gets built. Avoid academic taxonomy bloat; include only primitives that shift ownership, data shape, invariants, or control flow. Keep canonical English terms explicit alongside plain explanations even when writing in another language.

For each primitive, provide:

1. **Term and plain meaning**: one clear sentence with no jargon stacking.
2. **Anchor in the user's input**: the exact part of their code or description it names.
3. **Verified reference**: one real project, system, specification, or paper that uses the concept that way. Inspect or open external references before citing them; drop any citation you cannot confirm rather than guessing.
4. **Actionable leverage**: the concrete capability, invariant, or specification it lets the user ask a builder or agent for cleanly.

## Neighboring Fields And Analogy Limits

Pick 2 or 3 neighboring fields that solved the same structural shape under different names. For each field, state:

- What transfers cleanly to this problem.
- **Where the analogy breaks** (the structural difference that makes blind copying fail).
- Which terms or invariants come back unchanged.

## Blind Spots And Simplicity Guard

- **Unmentioned concerns**: name the 2 to 4 structural issues the user did not mention that will bite later (ownership boundaries, consistency, failure modes, lifecycle, or operator visibility).
- **Simplicity guard**: follow a New Jersey ("Worse Is Better") bias—explicitly identify which canonical mechanisms from the literature are **unnecessary or overkill for the current scope**, so reframing simplifies the build instead of inflating it into over-engineering.

## Output

Lead with the selected problem framing, then deliver:

1. **Problem Disambiguation** (when multiple shapes fit).
2. **Core Primitives (Ranked 4–6)**.
3. **Neighboring Fields & Analogy Break-Points**.
4. **Unmentioned Concerns & Simplicity Guard**.
5. **Rewritten Problem Statement**: rewrite the user's description tightly with the earned terms, zero padding.
6. **Next Owner**: route to `grill-plan` for unresolved product choices, `feasibility-research` for external API/platform checks, `improve-codebase-architecture` for module/seam design, or `technical-plan` when behavior is settled.
