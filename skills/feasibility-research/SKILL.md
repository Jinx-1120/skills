---
name: feasibility-research
description: "Investigate third-party APIs, platform capabilities, auth/permission gates, sandbox-vs-production limits, pricing, or competing products from primary sources, and map verified findings to the current codebase to recommend build, integrate, or adapt."
---

# Feasibility Research

## Goal And Boundary

Produce a decision-grade technical and product feasibility brief combining **verified current external evidence** with **the local codebase's actual architecture**, ending in an actionable recommendation (`build`, `integrate`, `adapt`, or `reject`).

Read-only investigation: do not edit runtime code unless explicitly asked. Stop at the grounded recommendation and name the narrowest next phase (requirement convergence, technical design, or implementation).

## Evidence And Freshness Discipline

- Record the exact investigation date plus source version, changelog date, or region/tier scope for every time-sensitive claim (APIs, permissions, quotas, pricing, competitor features).
- Prefer primary sources—official API docs, platform policy pages, open-source SDKs, live probes, or directly inspected product flows—over secondary summaries. Open and verify external references before citing; drop unconfirmed citations.
- Keep **verified facts**, **inferences**, **assumptions**, and **unresolved proof gaps** visibly separate. Never treat marketing copy or sandbox responses as proven production behavior.

## Investigation Dimensions

Apply only dimensions material to the decision:

- **Capability & Constraint Matrix**: classify each required capability plainly as `Supported`, `Partial / workaround`, `Gated (approval, scope, tier, or region)`, `Unsupported`, or `Unverified`. Capture hard limits that decide architecture: auth/app-review hurdles, rate limits, webhook vs. polling guarantees, freshness/pagination lag, data model mismatches, and pricing/unit economics.
- **Sandbox vs. Production Parity**: explicitly flag gaps between documentation, sandbox/dev environments, and live production permissions, review criteria, or data visibility.
- **Extract Invariants, Not Feature Collages**: when comparing multiple external platforms, competitors, or papers, identify the **single underlying rule each one proves** and the **structural ceiling where it breaks**. Derive the local recommendation from those shared constraints—never stitch a "copy X from A, copy Y from B" feature collage.
- **Local Codebase Mapping**: inspect the current repository first (existing adapters, domain boundaries, schemas, in-flight plans/branches) before judging options. Show what already fits, what requires a real adapter boundary, and whether existing sibling implementations are sound or flawed precedents.
- **Build vs. Integrate vs. Adapt**: compare concrete paths with a simplicity bias—minimum mechanism needed, hidden operational/approval burden, lock-in risk, and the single sharpest signal that falsifies the recommendation. When docs cannot settle runtime behavior and a live probe or isolated prototype is cheaper than further speculation, specify that exact probe.

## Output And Persistence

Lead with the **verdict and recommended path**, then provide:
1. Scope, freshness date, environment/region, and verified primary sources.
2. Capability & constraint matrix.
3. Sandbox-vs-production and approval gotchas.
4. Invariant synthesis, local codebase mapping, and tradeoffs.
5. Unresolved proof gaps with the cheapest live probe to close each.
6. Narrowest next step.

Keep small findings inline. Persist durable or cross-session briefs to the project's planning directory or `docs/plans/<slug>/research.md`, opening with a compact state header so later sessions can detect drift:

```markdown
<!-- state-header: base=<git-short-sha> | updated=YYYY-MM-DD -->
- Locked Decisions (`[user]`): ...
- Verified Facts (`[evidence@sha/date]`): ...
- Open Assumptions (`[assumption]`) / Overturned (`[killed]`): ...
```

Report the saved path and next owner in the final message.
