---
name: change-review
description: "Independently review a PR, branch diff, commit range, working tree change, handoff brief, or delegated cross-model/subagent audit: prove behavioral bugs with reachable runs, suppress speculation, cap contract drift, and damp post-fix re-audits."
---

# Change Review

## Goal And Boundary

Independently and adversarially review a concrete change to expose real defects breaking the intended contract while suppressing speculative paranoia, synthetic-test gaming, and infinite review-fix loops.

Review-only pass: report verified findings without editing production code unless the user asks to fix afterward. Do not expand into a whole-repo structural redesign or guess fixes without proof.

## Scope, Intent, And Priority

Establish scope from the user's request, review handoff (`tmp/handoff/...` or `docs/plans/<slug>/`), PR description, or branch diff from merge base through working tree. Check branch freshness against the remote base when concurrent upstream edits may overlap.

Restate intent, observable contract, and non-goals briefly; flag material ambiguity instead of inventing stricter requirements. Prioritize by impact and ease of automated checking: let deterministic checks (typecheck, lint, unit tests) carry low-risk paths, and concentrate adversarial probing on **high-risk or irreversible boundaries** (multi-tenant auth/isolation, external outbound side effects, durable data corruption, core invariants).

## Three-Track Finding Contract

### Track A: Behavioral Defects (Reachable Run-Proven Gate)

A behavioral, logic, regression, parsing, state, concurrency, or security bug survives **only when proven by running against real code** (failing focused test, minimal repro command, or command output showing wrong behavior vs. intent).

- **Real-entry reachability**: the repro MUST trigger through a **real public entry point, realistic upstream payload, or valid caller chain**. Synthetic tests stuffing impossible `nil` or malformed values directly into private helpers already guarded by type/boundary owners are **invalid**—move them to `Dropped / Filtered`.
- **Suppress speculative noise**: omit anything not run, including hypothetical failures requiring an unverified caller, a future edit, or defensive checks without a realistic trigger. **`No verified findings` is a valid, high-signal result.**
- Keep repro probes isolated (separate worktree or deleted after capture) so the reviewed tree stays clean.
- When external services, credentials, or production runtimes block execution, record under `Unverified Proof Gaps` with the exact missing precondition and probe needed—never promote guesses to Track A.

### Track B: Contract And Structural Drift (Capped, Cited)

Report non-runnable issues only when violating an **explicit, cited contract in scope**: a user-locked requirement or invariant, design-system/token spec, documented single-owner rule bypassed by duplicated logic, or local workaround masking an upstream flaw. Cite exact `file:line`, violated contract, and concrete impact. **Hard cap: at most 3 high-leverage items.** Omit style, naming, formatting, and speculative abstractions.

### Track C: Unrequested Behavior (Traced To The User's Words)

List each change in the diff that users will feel—something they could do stops working, or the result differs (limits, default values, timeouts, refusals, permissions, removed behavior)—that no sentence of the user's own messages asks for. Check against those messages, not the plan or the brief: a plan can carry an inference the user never saw. No failing run is needed, because the code may work exactly as written. Skip fixes that restore promised behavior. Report `file:line`, what users will notice, and that the user has to decide.

## Delegated Review Propagation And 2-Round Damping

Work in the current session by default; delegate to parallel, subagent, or cross-model reviewers only when explicitly requested. When delegating, **copy this exact contract verbatim into every reviewer brief**:

> **Delegated Review Contract (Strict)**:
> 1. Read-only: do not edit repo files; keep temporary repro probes isolated and clean them up.
> 2. Track A requires an exact command and failure output via a **real public entry point or valid caller chain** (never impossible synthetic inputs into private helpers).
> 3. Omit unrun guesses, future-change risks, style nits, and defensive checks. `No verified findings` is valid.
> 4. Track B (cited contract violations only): max 3 items with `file:line`.
> 5. Track C: user-felt changes that no quoted user message asks for. Needs no failing run. The brief must carry the user's messages verbatim.
> 6. Report title, `file:line`, exact command, observed output, and expected behavior per intent.

When synthesizing delegated or prior findings: independently re-run every Track A command against the real tree; keep only reachable, reproducible intent breaks; merge shared root causes; report a `Dropped / Filtered` tally with reasons.

**Post-fix re-audit (max 2 rounds)**:
- Round 2 checks **only** (a) closure of Round 1 accepted items by durable tests/re-runs, and (b) reachable, run-proven Track A regressions introduced by the fix diff itself.
- **Drop new noise silently into `Dropped / Filtered`**: discard newly invented speculative risks, style nits, or Track B anxieties on untouched code.
- **Escalate real regressions instead of looping**: if Round 2 still proves a reachable Track A regression (or Round 1 stays broken), **stop delegating further review rounds** and escalate the failing repro directly to the user. Never spin Round 3+.

## Output

Lead with verdict (`Ready`, `Changes Requested — N verified findings`, or `Escalate / Blocked`), then `Intent And Scope`, `Track A — Verified Findings` (or `No verified findings`), `Track B — Contract Drift` (≤3, omit if none), `Track C — Unrequested Behavior` (omit if none), `Unverified Proof Gaps` (if blocked), `Dropped / Filtered` (when vetting prior/delegated findings), and narrowest next step.
