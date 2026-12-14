---
name: feature-workflow
description: "Deliver a GreenPrint issue through merge and cleanup."
---

1. Read issue and relevant docs per AGENTS.md. Ask about unclear scope. Work on feat/<n>-<slug> from origin/main in .agents/worktrees/<n>-<slug>.
2. Specify user-visible flows, edge cases, reversals and exclusions in docs/features/. Add ADR for architecture changes.
3. Lead assigns independent briefs with issue, scope, files, rules and proof. Keep integration, questions and PR with lead.
4. Test first. Use the project's KMP implementation, data, Compose UI and testing skills. Check shared, composeApp/src/commonTest and server as applicable.
5. Report impacted surfaces. Exercise the app on affected targets, capture screenshots and run the project gate.
6. Get blind kotlin-kmp-code-review on the diff. Fix valid findings. Use PR template with Closes, evidence and gate. Watch checks and fix on branch. Merge only when green and resolved.
7. Fast-forward main. Remove merged task worktree and branches. File remaining work.
