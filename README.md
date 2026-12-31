# Agent Skills

Portable, link-closed, evidence-first Coding Agent skills. Each skill follows the open [Agent Skills specification](https://agentskills.io/specification) as a self-contained `SKILL.md` workflow consumable independently or as a suite by Antigravity, Codex, Claude Code, OpenClaw, Hermes, and other compatible clients.

## Design Philosophy

1. **Orthogonal 9 + `∅` taxonomy**. Nine non-overlapping coding-agent skills with concise, purely positive `description` triggers (no `"Not for <sibling>"` keyword leakage), plus an explicit Null Class (`∅`) floor so trivial single-file edits, stack-trace-obvious typos, and git chores skip skills entirely.
2. **Dynamic link-closure**. Every `skills/<name>/SKILL.md` is standalone at runtime—no hidden dependency on `llm.txt`, no dangling tag definitions, and no $K_9$ hardcoded sibling-skill web, so installing a single skill works cleanly.
3. **Minimum safety floor + simplicity ceiling**. One portable body stabilizes opposite model tendencies: required real-boundary checks prevent optimistic shortcuts, while explicit ceilings prevent single-caller ports, unrun paranoia, and human-calendar sprint phasing.
4. **Plain engineering instructions (no theory jargon)**. High-level design principles are compiled down into direct, unambiguous operational rules inside each skill so models follow them reliably without leaking framework buzzwords into PRs or specs.
5. **Dated state headers for long sessions**. Persisted research and planning artifacts (`docs/plans/<slug>/{research,requirements,technical-plan}.md`) open with `<!-- state-header: base=<git-short-sha> | updated=YYYY-MM-DD -->` tagging `[user]`, `[evidence@sha/date]`, `[assumption]`, and `[killed]`, protecting multi-turn work from context compaction and stale upstream drift.
6. **Three reversibility tiers**. Locally reversible edits run autonomously; externally visible soft-reversible delivery requires matching local proof and delivery intent; externally irreversible actions (production data mutations, real customer outbound effects, external auth/billing) stay **Fail-Closed** pending explicit authorization.
7. **Zero-hop inline critical protocols + truthful completion**. Short (<120-word) high-risk protocols (like the delegated review contract) live inline in `SKILL.md`; only heavy conditional procedures live in `references/`. Keep `Static`, `Code`, `Artifact/read-back`, `Runtime`, and `Live` evidence strictly distinct.

## Skills (9 Orthogonal Skills + `∅`)

| Role | Skill | Use it when |
| --- | --- | --- |
| **Null (`∅`)** | *(no skill)* | Single-file mechanical edits (typos, copy tweaks, renames, constants), stack-trace-obvious syntax bugs, routine git chores, quick factual Q&A. |
| **Framing** | `reframe` | Loosely named capability or existing direction needing first-principles reframing, 4–6 verified primitives, and zero-sycophancy cross-disciplinary blind-spot analysis. |
| **Audit** | `architecture-review` | Existing code or proposed architecture draft needing inward structural audit for mutable premises (`A -> X`), template inertia, horizontal-core leaks, pass-through layers, design-flaw vs. implementation-drift, and safe deletions. |
| **Research** | `feasibility-research` | Primary-source external API, platform, permission, sandbox-vs-production, pricing, or competitor research mapped to the codebase without feature collages. |
| **Intent** | `grill-plan` | Materially ambiguous product goals or user-visible behavior needing evidence-first frontier rounds with recommended defaults and cheap-prototype exits. |
| **Contract** | `technical-plan` | Mostly settled cross-boundary work needing a buildable technical contract (ownership, durable state, `Discovery` vs. `Platform Commitment`, production-grounded migration, verification, plus conditional `module-design` and `wave-sequencing` references). |
| **Forensics** | `diagnose` | Failure, bug, error, data anomaly, or CI/runtime breakdown with an **unknown or cross-hop root cause**—whether diagnosis-only or diagnose-and-fix (prove cause first, then edit if requested). |
| **Build** | `implement` | Clear feature, refactor, or **known-cause** fix needing coherent multi-point edits, durable focused tests, and verified evidence by level. |
| **UI Craft** | `visual-design-craft` | Web, mobile, or desktop UI needing a platform-aware visual/interaction spec, build, polish, or review with computed token parity and honest rendered evidence. |
| **Review** | `change-review` | Independent or delegated PR, diff, branch, or handoff review requiring reachable execution proof, anti-paranoia suppression, capped cited drift, and 2-round post-fix damping. |

## Routing, Not Ceremony

```text
trivial edit / obvious typo     -> ∅ (skip all skills)
outward blind-spot / naming     -> reframe
inward code or plan critique    -> architecture-review
external API / platform / rival -> feasibility-research
material product ambiguity      -> grill-plan
settled cross-boundary design   -> technical-plan (+ module-design / wave-sequencing refs when triggered)
unknown root cause              -> diagnose (-> implement if fix requested)
known-cause / clear build       -> implement
visible interface craft         -> visual-design-craft
PR / diff / delegated review    -> change-review
```

### Persisted Artifacts & State Header

When research or planning persists across sessions, it writes to the project's planning directory or `docs/plans/<slug>/` (`research.md`, `requirements.md`, `technical-plan.md`) with a compact state header:

```markdown
<!-- state-header: base=<git-short-sha> | updated=YYYY-MM-DD -->
- Locked Decisions (`[user]`): ...
- Verified Facts (`[evidence@sha/date]`): ...
- Open Assumptions (`[assumption]`) / Overturned (`[killed]`): ...
```

## Evidence Levels

- `Static`: source, diff, types, schema, links, or generated structure inspected.
- `Code`: durable focused tests, typecheck, lint, build, or deterministic scripts passed.
- `Artifact/read-back`: saved row, file, report body, or external object reopened and checked.
- `Runtime`: real local or staging UI, CLI, API, worker, database, or provider path behaved correctly.
- `Live`: intended deployed version and original production-visible result confirmed.

## Repository Layout

Each independently installable skill lives under `skills/<name>/`:

- `SKILL.md`: portable, self-contained discovery metadata and canonical workflow.
- Optional `references/`: heavy conditional resources (`technical-plan/references/module-design.md`, `technical-plan/references/wave-sequencing.md`, `visual-design-craft/references/*`).
- Optional `agents/openai.yaml`: Codex presentation adapter (ignored by other clients).

Local evaluation and telemetry harnesses (gitignored, not published in the npm snapshot) live under `evals/trigger/` (low-clue trigger confusion-matrix cases with co-installed distractor pool), `evals/telemetry/` (read-only local activation & correction audit), and `evals/ablation/`.

## Client Compatibility

| Client | Common discovery locations | Invocation |
| --- | --- | --- |
| Antigravity | `.agents/skills/<name>`, `~/.gemini/config/skills/<name>`, or `~/.agents/skills/<name>` | Automatic matching or `/name` |
| Codex | `.agents/skills/<name>`, `$CODEX_HOME/skills/<name>`, or `~/.codex/skills/<name>` | Automatic matching or `$name` |
| Claude Code | `~/.claude/skills/<name>` or `.claude/skills/<name>` | Automatic matching or `/name` |
| OpenClaw | `<workspace>/skills/<name>`, `.agents/skills/<name>`, `~/.agents/skills/<name>`, or `~/.openclaw/skills/<name>` | Automatic matching |
| Hermes | `.hermes/skills/<name>`, `~/.hermes/skills/<category>/<name>`, or configured external directory | Natural matching or `/name` |

## Validate

```sh
for skill in skills/*; do
  [ -f "$skill/SKILL.md" ] && skills-ref validate "$skill"
done
git diff --check
```

## Install

Install via the [`skills`](https://skills.sh) CLI from [Jinx-1120/skills](https://github.com/Jinx-1120/skills):

```sh
npx skills@latest add Jinx-1120/skills
```

Or link individual `skills/<name>` directories into any client discovery root above. Versioned snapshots are published as `@jinx-1120/skills` on npmjs and GitHub Packages.

## Credits

- The deep-module and design-it-twice framework in `technical-plan/references/module-design.md` is adapted from Matt Pocock's [`codebase-design`](https://github.com/mattpocock/skills/tree/e9fcdf95b402d360f90f1db8d776d5dd450f9234/skills/engineering/codebase-design) skill under the MIT License.
- The execution-proven review gate in `change-review` and conceptual framing structure in `reframe` take inspiration from Cursor's [`pstack`](https://github.com/cursor/plugins/tree/main/pstack) skills (`interrogate` and `reframe`) under the MIT License, independently redesigned here as standalone, client-agnostic skills.

## License

MIT
