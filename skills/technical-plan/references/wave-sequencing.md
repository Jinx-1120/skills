# Wave Sequencing And Constraint Triage

Load this reference **only** when real external gates, multi-step durable migrations, or irreversible cutover risk prevent shipping in one coherent implementation slice. When a coding agent can deliver the full change safely in one cohesive slice, do not sequence artificial phases.

## Three-Pile Constraint Triage

Before splitting work into waves, sort every blocker and prerequisite into three explicit piles:

1. **Real external or physical constraints**: third-party scope/permission approvals, physical backfill/migration runtime, customer notice windows, irreversible schema cutovers. Start these in parallel immediately (Day 0); decouple buildable code behind flags or narrow adapters so pending external approvals do not block local implementation and verification.
2. **Inherited human-speed constraints**: calendar sprint phasing, ceremonial multi-round doc sign-offs, defensive local archive copies of superseded code, or estimates anchored to human typing speed. **Delete by default.**
3. **Verification constraints**: missing contract tests, sandbox probes, shadow runs, or rollback checks needed to prove a large slice is safe. Build the missing automated verification gate *before* scaling implementation or rollout scope.

## Multi-Wave Slicing Rules

- **Prefer vertical risk-reducing waves**: never slice by file, layer, or engineering discipline unless that is a real dependency boundary.
- **Test the riskiest structural hypothesis first**: early waves must make it cheap to stop or redirect if evidence contradicts the design.
- **Schema and contract ordering**: additive/expand steps precede dependent consumers; destructive/contract steps wait until consumers cut over and read-back or runtime evidence confirms the old path is unused.
- **Make cutover and deletion explicit waves**: retiring temporary compatibility paths or old owners is explicit work, never implied cleanup.
- **Keep evidence with the wave**: separate local code completion, data backfill/migration, deployment, and live verification when they carry different owners or reversibility tiers.

## Wave Contract And Coverage Gate

Each wave must state:
- `Outcome`: independently useful capability or risk reduction.
- `Scope`: included modules and explicit exclusions.
- `Dependencies & Reversibility`: prior contracts, external gates, and rollback/removal plan if durable state changes.
- `Acceptance & Verification`: observable behavior plus required evidence level (`Static / Code / Artifact-read-back / Runtime / Live`).
- `Stop / Redirect Gate`: what evidence must hold before the next wave starts, or what signal aborts it.

Coverage checks before finalizing:
- Every user-locked invariant (`[user]`) maps to a wave (none silently dropped); every non-goal stays excluded.
- The first wave is safe and useful on its own.
- Each wave is self-contained for a fresh implementation session (names outcome, accepted decisions, and closing evidence).
- The final wave proves the end-to-end user-visible outcome, not merely unit-test completion.
