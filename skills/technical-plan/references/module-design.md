# Module Interface And Seam Design

Load this reference when designing or refactoring a module's interface, seam, or adapter boundary. Do not introduce a port or adapter for a single caller with no real variation or external protocol boundary.

## Deep-Module Dependency Classification

Classify each dependency before placing a seam:

- **In-process**: Pure computation or in-memory state with no I/O boundary. Merge or reorganize for a deeper caller interface; test behavior directly; keep adapters out.
- **Local-substitutable**: Faithful local implementation exists (embedded DB, local server, temp filesystem). Hide substitution inside the module and exercise the public interface against the local dependency; callers never see the seam.
- **Remote but owned**: Organization controls the service, queue, or API. Add a port only when current production variation, protocol stability, or ownership separation requires an anti-corruption boundary. Keep domain policy inside the deep module and transport normalization in the adapter; verify deterministic rules locally and owned protocols via real integration, staging, or read-back checks.
- **Truly external**: Third party controls the dependency. Hide provider protocol details behind one narrow internal adapter. Add a project-owned port only when real provider variation or an ownership boundary reduces caller knowledge. Use strict fixtures/fakes only for serialization and error mapping; retain sandbox, integration, read-back, or live proof for orchestration and provider behavior.

Seam rules:
- A test double exercises an already justified contract; it never creates production variation or justifies exported dependency plumbing.
- If deleting a layer makes complexity vanish rather than reappear in callers, it is pass-through and should be collapsed.

## Design It Twice (Focused Interface Comparison)

When a module or cluster has more than one plausible interface shape, draft at least two materially different options in the current session before recommending one (delegate parallel drafts only if the user explicitly requested parallel work, and never end a turn waiting on them):

1. **Frame first**: real callers and stories, hard constraints, what callers currently must know, dependency categories, and behavior that should move behind the interface.
2. **Make each option concrete**:
   - Complete caller-facing interface (types, methods, invariants, ordering, errors) and a realistic caller usage sketch.
   - Behavior and knowledge hidden inside the implementation.
   - Dependency and adapter strategy.
   - Deterministic test surface plus remaining runtime/integration proof.
   - Tradeoffs (depth, misuse resistance, change locality, AI-navigability, migration cost).
3. **Compare and pick one**: recommend one shape (or deliberate hybrid), state what old concepts or pass-through layers disappear, and name the future change or failure signal that would falsify the choice.
