---
name: kotlin-testing-kmp
description: "Write or review KMP tests, including coroutine, fake, Compose UI and screenshot coverage."
license: Apache-2.0
metadata:
  author: Mariano Miani
  version: "1.2.0"
---

# GreenPrint KMP tests

Follow docs/testing.md and testing-strategy. Extend existing coverage at the cheapest layer that observes the behaviour.

- commonTest uses kotlin.test across JVM, Native and Wasm. Cover shared rules, mappings, repository reconciliation, offline recovery, state transitions and one-shot effects here. Keep JUnit and Android setup out.
- Shared Compose tests use runComposeUiTest with any opt-in required by the pinned version. Assert semantics and interaction outcomes. Reserve screenshots for visual risks with stable fonts, dimensions, theme and fixtures.
- Use Android JVM tests for Android logic. Robolectric only where framework behaviour matters. Require instrumentation for actual runtime behaviour and centralize AndroidX setup. Limit Native tests to native differences.
- Use runTest with controlled dispatchers and time. Isolate state, storage, network and files. Prefer contract-faithful fakes and fixed stubs. Verify interactions only when they are the observable contract.
- Exercise loading, empty, partial, failure, retry, duplicate actions, cancellation and stale results as applicable. Prove fixes fail on parent. Avoid sleeps, duplicate platform tests and passing through repeated retries.

In review prioritize missing shared coverage, rules tested only through UI and nondeterminism. Identify tests to move, merge or replace. Report severity, proposed layer, verification and remaining device risks.
