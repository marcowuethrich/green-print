---
name: kotlin-kmp-code-review
description: "Review implemented KMP or Compose changes for correctness and maintainability. Excludes build and architecture proposals."
license: Apache-2.0
metadata:
  author: Mariano Miani
  version: "4.2.0"
---

# GreenPrint implementation review

Read the diff independently. Trace concrete inputs through changed code and callers. Compare with nearby features, specs and accepted ADRs. Flag decisions changing architecture, source sets, ownership or dependencies for ADR review before proceeding.

## Check the affected boundaries

- **Layers and models.** Shared logic must work on every target. Keep platform APIs at edges, transport and storage types in data, business models independent and mapping explicit. Avoid pass-through layers, oversized state holders and cross-feature internals.
- **State and navigation.** Trace immutable state through loading, empty, partial, failure, retry and recovery. Check one-shot effects, back stack, deep links, lifecycle and restoration. Verify reverse actions.
- **Ownership.** Check DI lifetime, duplicate stores or collectors, leaking scopes and stale state after logout. Repositories own canonical reads, write-through updates and offline reconciliation. Check transactions, migrations, expiry and concurrent edits.
- **Concurrency.** Verify main safety, bounded work, cancellation propagation, Flow sharing and failure handling. Walk overlapping refreshes, late responses and duplicate submissions.
- **Privacy.** Check authorization outside UI, external input handling, sensitive storage, redaction and user-safe errors. Preserve useful diagnostics.
- **Compose.** Check shared components and tokens, localized resources, modifier order, lazy keys, stable inputs and effect keys. Look for repeated work or side effects on recomposition. Exercise keyboard focus, screen-reader labels, contrast, touch targets and window resizing.
- **Compatibility.** Consider Android, iOS, desktop, Wasm, server version skew, stored data and rollout. Distinguish verified behaviour from assumptions.
- **Tests.** Apply kotlin-testing-kmp. Require observable regression evidence, including failure paths. Identify duplicates, brittle assertions and meaningful missing cases.

## Report

Lead with blockers. For each finding give severity, location, triggering state, user impact and a targeted fix or test. Group related causes. State verification gaps and whether an ADR is needed. Separate optional refactors. When asked to fix, keep changes incremental and preserve security, observability and testability.
