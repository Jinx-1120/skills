---
name: change-review
description: "Use when a PR, branch diff, commit range, working tree change, or review handoff needs independent, adversarial defect and contract review where behavioral findings must be proven by running against real code, defensive speculation is suppressed, and non-runnable spec or structural drift is tightly capped; also use for post-fix re-audits and synthesizing multi-reviewer findings. Do not implement fixes unless explicitly asked."
---

# Change Review

## Goal And Boundary

Independently and adversarially review a concrete change to surface real defects that break the intended contract while eliminating defensive paranoia, speculative risk noise, and style nitpicks.

This is a review-only skill. Report verified findings; do not edit production code or silently apply fixes unless the user explicitly asks to fix them after review. Route whole-project or subsystem structural audits to `architecture-review`, unexplained incident root-cause analysis to `diagnose`, module or seam redesign to `improve-codebase-architecture`, and approved fixes to `implement`.

## Scope And Intent

Establish scope from the user's request, a supplied review handoff brief (for example under `tmp/handoff/` or `docs/plans/<slug>/`), the PR description, or the branch diff from its merge base with the base branch through the working tree.

Before judging code:

- Check branch freshness against the remote base when concurrent upstream commits may overlap or supersede local changes.
- Restate the change's intent, observable contract, and explicit non-goals in a few lines from the user request, commits, PR or handoff artifact, and nearest repository instructions.
- If intent is materially ambiguous and changes whether an observed behavior is a defect, flag the ambiguity explicitly or ask rather than inventing a stricter requirement.

## Two-Track Finding Contract

Keep runnable behavioral defects strictly separate from non-runnable contract drift so high-sensitivity speculation cannot masquerade as a proven bug.

### Track A: Behavioral And Correctness Defects (Execution-Proven Gate)

A behavioral, logic, regression, parsing, state, concurrency, or security-path finding survives **only when proven by running against the real code**: a failing focused test, a minimal reproduction command or script, or real command output showing the wrong behavior alongside what the intent requires.

- Keep temporary reproduction probes clean: run them in an isolated worktree when available or remove throwaway scripts afterward so the reviewed working tree remains unmodified.
- **Suppress speculative noise**: leave out anything you did not run, including hypothetical failures that require an unverified caller, a future code change, an impossible internal state already excluded by the type or boundary owner, or defensive "just in case" checks with no realistic trigger path.
- Do not invent findings to appear thorough. **`No verified findings` is a valid, high-signal result.**
- When an external service, credential, or production-only runtime genuinely blocks local execution, do not promote an unrun guess into Track A. Record it under `Unverified Proof Gaps` with the exact missing environment precondition and the exact command or probe that would prove or disprove it.

### Track B: Contract And Structural Drift (Capped, Citation-Backed)

Report non-runnable issues here only when they violate an explicit, cited contract in scope:

- An accepted requirement, PRD, or design-system/token specification.
- A documented repository invariant or single-owner rule bypassed by duplicated logic.
- A local workaround that visibly masks an upstream owner defect or adds unjustified complexity over a simpler coherent mechanism.

Every Track B item must cite exact `file:line`, the violated contract or owner, and the concrete user or maintenance cost. **Cap Track B at 3 high-leverage items.** Omit pure style, naming preferences, formatting, and speculative abstractions.

## Independent Verification And Re-Audit

Work in the current session by default; delegate to parallel or independent reviewers only when the user or workflow explicitly requests multi-reviewer verification.

When synthesizing findings from delegated reviewers, cross-agent passes, or prior review artifacts:

- Independently re-run every Track A reproduction command against the actual tree before accepting it.
- Keep a finding only when the re-run output demonstrates the failure and that failure breaks the stated intent.
- Merge findings that share a single root cause.
- Report a `Dropped / Filtered` summary listing the count and concrete reason for every rejected item (unverified speculation, could not reproduce, contradicts intent or non-goal, or style-only).

When re-auditing after fixes, confirm that each previously accepted finding is closed by a durable test or re-run verification and that the fix introduced no regressions or local-patch hacks. Do not reopen previously rejected nitpicks.

## Output

Lead with the verdict (`Ready`, `Changes Requested — N verified findings`, or `Blocked on verification`), followed by:

- **Intent And Scope**: concise restatement plus base/head commits, worktree, or handoff artifact inspected.
- **Track A — Verified Findings**: for each finding, title, `file:line`, exact command run, observed output, expected behavior per intent, and root cause (or `No verified findings`).
- **Track B — Contract And Structural Drift**: up to 3 cited items, omitted if none.
- **Unverified Proof Gaps**: only when execution was genuinely blocked by environment or external dependencies, with the exact probe needed to close each gap.
- **Dropped / Filtered**: included when vetting delegated or prior review findings, with counts and reasons.
- **Next Owner**: ready to merge/submit, or route to `implement`, `diagnose`, or `architecture-review`.
