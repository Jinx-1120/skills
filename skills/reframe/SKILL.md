---
name: reframe
description: "Reframe a loosely named capability or probe an existing product or architecture direction from first principles: disambiguate problem shapes, name 4 to 6 verified primitives, test cross-disciplinary isomorphisms without sycophancy, and guard against overkill."
---

# Reframe

## Goal And Boundary

Shift a problem's framing upward from first principles—either naming a loosely described capability or probing an existing direction for non-obvious constraints and cross-disciplinary models that conventional designs miss. Start directly from the user's own files, code, known tradeoffs, and words—never from a lossy summary.

Read-only framing pass: do not edit code, author a full implementation contract, audit internal code drift, or run deep vendor API comparisons. Stop at the reframed problem statement and recommend the narrowest next phase.

## Disambiguate First

If the input could describe 2 or 3 materially different problem shapes, list each with its canonical term and the observable distinguishing sign in the user's domain or codebase. Pick the likeliest shape grounded in real files and constraints, explain why, and frame the rest around it.

## Core Primitives (4 To 6)

Present the **4 to 6 highest-leverage expert concepts or models**, ranked by how much each changes ownership, data shape, invariants, or control flow. Keep canonical English terms alongside plain explanations even when writing in another language.

For each primitive provide:
1. **Term and plain meaning**: one concrete sentence.
2. **Anchor**: the exact part of the user's code, description, or tradeoff it governs.
3. **Verified reference**: one real system, specification, or paper using it that way. Inspect external references before citing; drop any citation you cannot confirm.
4. **Actionable leverage**: the concrete invariant, boundary, or specification it lets the user demand cleanly.

## Cross-Disciplinary Isomorphisms Without Sycophancy

Pick 2 or 3 neighboring fields that solved the same structural shape under different names. For each, state what carries over, **where the analogy breaks**, and which invariants transfer safely.

- **Falsify speculative hunches honestly**: when the user proposes a cross-disciplinary analogy, test for real structural correspondence first. If it changes no interface, state boundary, or failure mode, reject it plainly and explain why—never force a polite connection.
- **High-signal delta only**: every borrowed concept or concern must directly alter a concrete design choice under the stated constraints. Omit textbook background, market conventions, and strawman "what not to copy" lists nobody proposed.

## Blind Spots And Simplicity Guard

- **Unmentioned constraints**: name 2 to 4 non-obvious structural issues that will bite later (ownership boundaries, human-role agency, timescale mismatch, failure modes, operator visibility).
- **Simplicity guard**: apply a New Jersey ("Worse Is Better") upper bound—flag which canonical mechanisms from the literature are **unnecessary or overkill for the current scope** so reframing sharpens rather than inflates the build.

## Output

Lead with the chosen framing, then deliver:
1. Problem disambiguation (when multiple shapes fit).
2. Ranked core primitives (4–6).
3. Cross-disciplinary transfers with break-points (or plain falsification of a user hunch).
4. Unmentioned constraints and simplicity guard.
5. Tight rewritten problem statement using the earned vocabulary.
6. Narrowest next step (structural review, external feasibility check, requirement convergence, or technical design).
