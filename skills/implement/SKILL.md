---
name: implement
description: "Build a clear feature, refactor, known-cause bug fix, test, API, schema, workflow, or doc update through coherent multi-point edits and durable verification. Skip trivial single-file mechanical edits (typos, copy tweaks, renames, git chores)."
---

# Implement

## Goal And Authority

Carry a clear, known-cause task from current-system evidence through a coherent edit and proportionate verification. Optimize for the smallest globally coherent change that owns the behavior across every in-scope entry point—not a local patch leaving duplicated rules or missed callers.

**Phase authority**: when the user explicitly authorizes edits after an earlier read-only review, diagnosis, or planning phase in the same session, this skill's local edit authority and completion format supersede those earlier read-only constraints while preserving verified facts and user-locked decisions.

Skip this skill for trivial single-file mechanical edits (copy tweaks, obvious typos, single-line renames, routine git chores). If the root cause of a failure is unknown, complete causal proof before editing; if product intent or cross-boundary migrations are unsettled, converge them first.

Honor three reversibility tiers:
- **Locally reversible** (worktree edits, focused tests, isolated probes): execute autonomously.
- **Externally visible, soft-reversible** (git push, PR, staging, feature-flagged experiments): require matching local proof and user delivery intent.
- **Externally irreversible** (production data writes/backfills, real customer outbound actions, third-party auth/billing/permission mutations, unbacked deletion): **Fail-Closed** until explicit single-action authorization.

## Context And State Re-Anchor

Establish only the context required to build safely:
- User-visible outcome, consumers, observable done criteria, unchanged behavior, entry points, and compatibility or non-goal constraints.
- Upstream artifact when one exists (`docs/plans/<slug>/{requirements,technical-plan,research}.md` or a supplied review handoff). Read it before exploring; never reopen decisions locked by the user (`[user]`). Approving a plan locks only what the user said or was explicitly asked to decide, not inferences the plan's author wrote into it.
- **Long-session state re-anchor**: before editing after long dialogue or context compaction, re-read any plan's `state-header` (`base=<sha> | updated=<date>`) and check branch freshness against upstream. If `HEAD` has moved past `base`, keep user-locked decisions (`[user]`) and incrementally re-verify affected code/data facts (`[evidence]`) instead of trusting stale assumptions.

Resolve discoverable facts with tools. Preserve unrelated user changes.

**Source check, before the first edit**: list every change in this task that its users will feel—something they could do stops working, or the result differs (limits, default values, timeouts, refusals, permissions, removed behavior). Next to each, quote the user's own words that ask for it. A plan line, an unused field, a metric, or a reviewer's comment is not the user's words, and neither is the user's go-ahead for a plan as a whole ("按方案做", "go ahead", "implement it"): it approves the goal, not a limit, default value, or refusal written inside the plan, even with its number spelled out, unless the user was asked about that one change by itself; restoring behavior the product already promises counts as a fix and needs no quote.
- Has a quote, or is a fix: build it.
- Has no quote: do not build it. Finish everything that does not depend on it, then ask in the final message—what users would notice, and your recommendation.

Details users cannot feel are yours: decide them and report them afterwards.

## Coherent Edit (Minimum Safety And Maximum Simplicity)

- **Required floor**: place the change at the true owner of the rule, fact, state, or side effect and cover every entry point sharing that contract; check from first principles that a local patch does not paper over a flawed upstream owner, schema, design token, or adapter; reuse existing project/platform utilities; keep boundary parsing fail-closed on malformed, missing, null, or blank inputs (never invent valid defaults like zero unless contracted).
- **Simplicity ceiling**: follow a New Jersey simplicity bias—**prohibit** introducing new ports, adapters, or indirection for a single caller with no real variation or external protocol boundary; **prohibit** defensive local archive copies of superseded code, speculative future features, or unrelated cleanup. When implementing an unvalidated experimental/discovery slice (flagged, cohort-scoped, or marked with a kill date), keep it strictly isolated outside shared core schemas and public contracts.

When comments or docstrings are requested, explain purpose, ownership, invariants, and non-obvious edge cases without narrating syntax, and verify behavior did not change. If evidence invalidates a design locally within scope, resolve cleanly; otherwise surface the contradiction and smallest decision needed.

## Verification Contract

Keep evidence levels distinct (`Static` < `Code` < `Artifact/read-back` < `Runtime` < `Live`) and match the claim at its real boundary:
- Every rule you add or modify gets a **durable focused test** at its owner and at each entry point exposing it, covering accepted and rejected inputs. An ad-hoc session probe (`python -c`, temporary script) does not replace that test.
- Deterministic rules and stable protocol mappings may use focused tests or strict fixtures; fakes never prove orchestration, storage, providers, deployment, or live visibility. Never distort production interfaces for a test double.
- When the real path is unavailable, keep a repeatable check and state the exact proof gap.

## Completion

Finish when behavior holds across all in-scope entry points, verification matches risk, temporary probes are cleaned up, and unrelated changes remain intact. Report outcome, material changes, ownership coherence, exact verification commands and results by evidence level, residual risks (explicitly separating local code completion from unexecuted live data backfills or deployments), and updated plan status when applicable.
