---
name: diagnose
description: "Investigate any failure, bug, error, data anomaly, or CI/runtime breakdown with an unknown or cross-hop root cause—whether diagnosis-only or diagnose-and-fix—completing hop-by-hop causal proof before any edit. Skip stack-trace-obvious typos."
---

# Diagnose

## Goal And Edit Authority

Prove the true root cause of an unexplained failure before anyone guesses a fix. Separate **causal investigation** from **edit authority**:

- **Diagnosis-only request**: investigate read-only and stop at a concrete repair proposal. Do not edit code or mutate systems.
- **Diagnose-and-fix request**: complete causal proof first, then proceed to implementation (the user's fix authorization supersedes this skill's read-only boundary) to apply the fix and durable regression tests.
- **Skip boundary**: when a compiler message or stack trace already pinpoints an obvious single-line typo or missing import, skip this skill and fix directly.

## Causal Forensics

Trace available trajectory data—logs, traces, requests and responses, state transitions, config, deployment facts, and the exact code path they exercise. When read-only access to live runtime telemetry, deployment state, observability tools, CI runs, or stored records is available, correlate the source path against real runtime observations instead of stopping at local code reading; separate code defects from corrupted live data, configuration drift, or external behavior.

Reconstruct what happened hop by hop, citing the exact observed value at each hop. Keep verified observations distinct from inferences; never treat a mock, a nearby passing test, or a green status as evidence about the failing path.

Before naming the root cause, pass three checks:
- **Counterfactual**: if this condition were corrected, would the observed deviation disappear?
- **Alternatives**: name the other plausible explanations the trajectory suggests and state what concrete evidence rules each one out.
- **Owner**: the root cause is the violated rule, fact, state, or side effect—not the final error message or the easiest symptom site to patch.

## Repair Proposal (New Jersey Style)

Propose a repair that fixes the proven cause rather than masking symptoms. Follow the New Jersey ("Worse Is Better") style: keep the mechanism and interface simple, prefer a limited but basically correct fix over unnecessary generality, and reuse an existing owner or helper before adding anything new.

Simplicity applies to the **mechanism**, never to **coverage**: cover every call site sharing the proven cause, and state how the fix will be verified against the original failing trajectory. When the proven cause has already corrupted persisted or live state (bad records, stuck jobs, drifted external syncs), separate the **code fix** from the required **data/state remediation or backfill**, and require explicit single-action authorization before mutating production or external live state.

## Output

Lead with the conclusion, then report: hop-by-hop trajectory and causal chain, root cause with owner and confidence, rejected alternatives, remaining proof gaps, and the repair proposal (or proceed directly to fixing and regression testing when fixing was requested).
