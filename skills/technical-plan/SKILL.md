---
name: technical-plan
description: "Produce a buildable technical contract for mostly settled cross-boundary work—ownership, durable state, interfaces, discovery-vs-commitment isolation, migration, module seams, and verification—or user-story playback of a design. Skip simple single-file edits."
---

# Technical Plan

## Goal And Boundary

Design the smallest buildable system satisfying the accepted outcome, grounded in current repository evidence, read-only runtime/production data where available, and explicit user constraints so a fresh implementer needs no prior dialogue.

Convergent technical design pass: do not mix open-ended cross-disciplinary brainstorming or code edits into this pass. Skip entirely for localized edits with no cross-boundary state, schema, or external-effect risk. Planning-only stops at the plan; end-to-end delivery requests continue to implementation once decision-complete.

## Modes, Commitment Class, And Depth

- **Modes**: `Inline`, `Artifact-backed` (read `docs/plans/<slug>/{requirements,research}.md` or project planning dir first; never reopen `[user]` decisions), `Intent playback` (restate an existing design in plain user stories without redesigning), `Architecture correction` (keep outcome invariants while challenging legacy structure).
- **Commitment Class**:
  - `Discovery / Experiment`: unvalidated product or vertical bet. Isolate strictly outside the horizontal core (flag, cohort, or extension); prohibit editing shared core schemas or public contracts; declare upfront pass metric and default **Kill Date / removal trigger**.
  - `Platform Commitment`: validated long-term capability—apply full horizontal-core discipline, single ownership, and durable migration.
- **Depth**: `Light` (local, no durable state/external effects), `Standard` (shared APIs, stored data, cross-entry flows), `Full` (auth/isolation, secrets, irreversible external effects, queues, migrations, reconciliation).

## Two-Stage Grounding

1. **Domain-first decoupling** (major redesigns / cross-domain features): define clean horizontal boundaries, single owners, and multi-role human workflows (100% preserving explicit user-visible interactions) *before* anchoring to legacy tables or old enum names. Isolate vertical/tenant logic in adapters. Treat existing sibling code as a hypothesis under test, not automatic best practice.
2. **Reality projection**: trace real owners, callers, schemas, utilities, and runtime boundaries. For external APIs/connectors, verify capability limits, auth/approval gates, rate/webhook limits, and sandbox-vs-production parity from primary docs or live probes. When read-only production/staging data or telemetry is accessible, inspect **actual legacy data scale and live bottlenecks** to choose cleanly between one-shot cutover and phased migration—never build shims for negligible legacy state.

## Buildable Contract (Minimum Safety And Maximum Simplicity)

- **Required floor**: single owner per fact, policy, side effect, and visible state; public interfaces, schemas, and errors; durable truth vs. cache/transport; failure classes, idempotency, retry, and recovery; authorization and irreversible-action boundaries (production data writes, real customer outbound actions, external auth/billing stay Fail-Closed pending explicit approval); observability and read-back; schema evolution (`CREATE TABLE IF NOT EXISTS` will not alter existing tables); fail-closed boundary parsing on malformed/missing/null/blank inputs.
- **Simplicity ceiling**: **prohibit** new ports, adapters, or indirection for a single caller with no real variation or external protocol boundary; prefer dependency inversion or deletion over wrappers; default to one coherent coding-agent delivery slice (**prohibit** human-calendar sprint phasing or defensive local archive copies). Never simplify by silently dropping an accepted user requirement.

**Conditional references (MUST read when triggered)**:
- Designing or refactoring a module's interface, seam, or adapter boundary → read [references/module-design.md](references/module-design.md).
- Real external approvals, multi-step durable migrations, or irreversible cutovers prevent shipping in one slice → read [references/wave-sequencing.md](references/wave-sequencing.md).

## Changes Users Will Feel

List every planned change that users will feel—something they could do stops working, or the result differs (limits, default values, timeouts, refusals, permissions, removed behavior). For each: what they will notice, and its source, either the user's own words quoted or `[inferred]`. Restoring behavior the product already promises is a fix and needs no quote.

Every `[inferred]` row is an open decision: put it to the user in the message that presents the plan, not only inside the document. A single incident supports fixing that incident; a rule for everyone needs the user's decision.

## Verification Contract

Match evidence to each claim: deterministic rules → focused tests with realistic inputs; stored facts → durable read-back; dependencies/side effects → real integration, local-real smoke, or staging; live/deployed claims → live observation of intended version and user outcome. Fakes prove protocol mapping only, never orchestration or live behavior.

## Artifact, State Header, And Completion

Keep small plans inline. Persist multi-turn or handoff plans to the project's planning dir or `docs/plans/<slug>/technical-plan.md`, opening with a compact **State Header**:

```markdown
<!-- state-header: base=<git-short-sha> | updated=YYYY-MM-DD -->
- Locked Decisions (`[user]`): ...
- Verified Facts (`[evidence@sha/date]`): ...
- Open Assumptions (`[assumption]`) / Overturned (`[killed]`): ...
```

**Stale-premise refresh**: whenever a premise changes or `HEAD` advances past `base`, keep `[user]` decisions, re-verify affected `[evidence]` entries, and recompute every downstream choice depending on the changed premise.

Use only relevant sections: `Outcome, Done When, And Invariants`, `Evidence And Assumptions`, `Structural Hypotheses And Dispositions`, `Architecture, Ownership, And Interfaces`, `Data, Failure, Security, And Recovery`, `Migration, Cutover, Rollback, And Deletion`, `Observability And Verification`, `Alternatives And Open Decisions`. Carry outcome, done criteria, non-goals, and open decisions into the plan, and report the path and next step (adversarial draft review or implementation).
