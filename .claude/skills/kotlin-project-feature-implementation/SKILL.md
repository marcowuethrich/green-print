---
name: kotlin-project-feature-implementation
description: "Implement new KMP features, screens and flow extensions. Excludes pure refactors and reviews."
license: Apache-2.0
metadata:
  author: Mariano Miani
  version: "3.0.0"
---

# GreenPrint KMP features

Start with the feature spec, relevant ADRs and nearest working feature. Trace one user action through navigation, state, repository and storage. Identify affected source sets, ownership, offline behaviour, reverse actions and tests before editing. Propose an ADR for architectural changes.

- Keep shared logic in commonMain, family-specific code in intermediate sets and OS, permission, SDK or lifecycle details at platform edges. Prefer narrow injected interfaces. Reserve expect/actual for real platform differences.
- Deliver a working vertical slice. Keep feature APIs narrow. Reuse DI scopes and routes, including back navigation and deep-link history. Add domain logic only where it isolates rules or removes real complexity.
- Repositories own local/remote reconciliation, write-through caching and the source of truth. Map DTOs and persisted records inside data. Follow kotlin-data-kmp-data-layer.
- Expose immutable UiState and accept explicit actions. Model empty, loading, partial, success, failure and retry states without contradictory flags. Separate transient navigation and messages. Extract complex reducers and validators.
- Tie structured concurrency to the feature lifetime. Dispatch expensive work internally, preserve cancellation and choose latest-wins or first-wins explicitly. Guard repeat submits and stale responses.
- Use kotlin-ui-compose-multiplatform for shared rendering, accessibility and localized resources. Keep domain logic, repositories, raw errors and expensive mapping out of composition.
- Validate external inputs and authorization below UI. Protect sensitive data in logs and analytics. Check logout, expiry, migrations and compatibility with deployed servers.

Use kotlin-testing-kmp and the project gate. Demonstrate affected platforms, offline recovery and reverse states. Report ownership decisions, changes, tests, evidence, assumptions and residual risks.
