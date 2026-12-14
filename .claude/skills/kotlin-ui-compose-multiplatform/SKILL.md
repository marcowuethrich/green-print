---
name: kotlin-ui-compose-multiplatform
description: "Build or review shared Compose UI, modifiers, state hoisting, effects and previews."
license: Apache-2.0
metadata:
  author: Mariano Miani
  version: "1.2.0"
---

# GreenPrint Compose UI

Follow docs/style_guide.md, ADR-012 for resources and ADR-013 for focus.

- In commonMain render immutable state with event callbacks. Keep business rules, DTOs, repositories and navigation decisions outside reusable composables. Isolate native APIs behind small platform adapters.
- Hoist shared state to its common owner. Keep local widget state local. Verify restoration per target instead of relying on Android Bundle behaviour everywhere.
- Key effects to actual dependencies and dispose subscriptions. Recomposition must never replay navigation, analytics or messages. Keep expensive mapping outside composition. Use stable keys in lazy collections.
- Split by behaviour. Keep the caller's modifier on the root. Check padding, sizing, clipping, hit areas, scrolling and semantics in modifier order.
- Centralize size classes and adapt compact, medium and expanded layouts. Reuse components and tokens. Test long translations, text scaling, keyboard navigation and pointer interaction.
- Label icon controls, merge meaningful groups and check that clearAndSetSemantics leaves needed information available. Verify contrast, touch targets, focus order, TalkBack and VoiceOver.

Preview representative states and widths with shared @Preview tooling. Use semantics tests and run relevant targets. Report severity, visible impact, smallest fix and unverified platform behaviour.
