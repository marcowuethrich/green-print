---
name: kotlin-data-kmp-data-layer
description: "Design or review KMP repositories, storage, network, caching and offline sync."
license: Apache-2.0
metadata:
  author: Mariano Miani
  version: "1.1.0"
---

# GreenPrint data layer

Read docs/architecture/overview.md and ADR-002/003. Trace reads, writes and conflict resolution for each owned entity.

- Repositories are the sole data entry point. Return immutable application models, never DTOs or storage schemas. Use pure mappers. Name repositories by owned data and sources by data plus transport.
- Keep each source narrow (network, database, file or memory). Only repositories coordinate sources. Keep migrations inside data.
- Offline-first reads observe one canonical local store. Reconcile remote responses into it. Define write-through, refresh, invalidation, optimistic rollback, retry and conflict behaviour explicitly. Avoid competing caches or remote responses overwriting newer local edits.
- Use suspend for individual operations and Flow for continuous observation. Make calls safe from main by dispatching blocking work internally. Honor platform SDK thread affinity at the edge.
- Preserve cancellation and the project's error contract across repositories. Avoid swallowed failures, stringly typed errors and unnecessary wrappers.

Use fakes to test coordination, offline transitions, failed updates, conflicts, mapping and recovery. In reviews identify the authoritative source, rank concrete issues by severity and give targeted fixes with migration and compatibility risks.
