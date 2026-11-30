---
name: feasibility-research
description: "Use when an engineering or product decision requires deep external feasibility research—investigating third-party APIs, platform capabilities, auth/permission gates, sandbox-versus-production limits, pricing/business models, or competing products—and mapping verified findings directly back to the current codebase to recommend build, integrate, or adapt."
---

# Feasibility Research

## Goal And Boundary

Produce a decision-grade technical and product feasibility brief that combines **verified current external evidence** with **the local codebase's actual architecture and constraints**, ending in a concrete recommendation (`build`, `integrate`, `adapt`, or `reject`).

This is a read-only investigation skill. Do not edit runtime code unless explicitly asked. Route loose conceptual naming to `reframe`, product-scope trade-offs to `grill-plan`, full engineering contracts for a chosen approach to `technical-plan`, listed-company equity valuation to `investment-research`, and approved builds to `implement`.

## Evidence And Freshness Discipline

- Record the exact investigation date and source version, changelog date, or region scope for every time-sensitive claim (APIs, permissions, quotas, pricing, competitor features).
- Prefer primary sources—official API docs, platform policy pages, open-source SDKs, live probes, or directly inspected product flows—over secondary summaries. Open and verify external references before citing; drop unconfirmed citations.
- Keep **verified facts**, **inferences**, **assumptions**, and **unresolved proof gaps** visibly separate. Never treat marketing pages or sandbox responses as proof of production behavior.

## Investigation Dimensions

Apply only the dimensions relevant to the decision:

- **Capability And Constraint Matrix**: classify each required capability plainly as `Supported`, `Partial / workaround`, `Gated (approval, scope, tier, or region)`, `Unsupported`, or `Unverified`. Capture hard limits that decide architecture: auth and app-review hurdles, rate limits, webhook vs. polling guarantees, pagination/freshness lag, data model mismatches, and pricing or unit-economics constraints.
- **Sandbox vs. Production Parity**: explicitly flag differences between documentation, sandbox/test environments, and live production permissions, review criteria, or data visibility.
- **Local System Mapping**: inspect the current repository first (existing adapters, domain boundaries, schemas, utilities, and relevant in-flight plans or branches) before judging options. Show what already fits, what requires a new boundary, and what existing abstractions would break.
- **Option Comparison (Build vs. Integrate vs. Adapt)**: compare concrete paths from first principles with a New Jersey simplicity bias—minimum mechanism needed for the real use case, hidden operational or approval burden, lock-in or fragility, and the single sharpest signal that would falsify the recommended path.

## Output And Handoff

Lead with the **verdict and recommended path**, then provide:

1. **Scope, Freshness, And Sources**: exact date, target region/tier/environment, and verified primary sources.
2. **Capability & Constraint Matrix**: structured comparison grounded in primary evidence.
3. **Sandbox vs. Production & Approval Gotchas**: concrete blockers that do not show up in happy-path docs.
4. **Codebase Mapping & Tradeoffs**: how each viable path lands on the current system and why the recommended option wins globally.
5. **Proof Gaps & Cheapest Live Probe**: anything that cannot be settled from docs alone, with the smallest real test or probe that settles it.
6. **Next Owner**: route to `grill-plan` (product choices remain), `technical-plan` (path is settled and needs a full system contract), or `implement` (small, already-clear integration).

Keep concise findings inline. Persist to the project's planning/research directory or `docs/plans/<slug>/research.md` when durability or cross-session handoff is useful, and report the path in the final message.
