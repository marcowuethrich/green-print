# GreenPrint

Read README.md and docs/README.md. Under docs/ use features/ for real specs before user-visible work, architecture/overview.md and ADR-002/003 for offline write-through sync, style_guide.md and ADR-012/013 for UI, testing.md for tests and agentic/README.md for tooling.

Ask before conflicting with an ADR. Propose architecture changes in writing and add an ADR in architecture/decisions.md in the same PR.

## Workflow

- One issue, branch, .agents/worktrees/<slug> and closing PR. Never commit on main.
- Delegate first. Lead plans, assigns self-contained tasks by hardest step, integrates and reports. Use the question tool for owner decisions.
- Reproduce bugs. Validate each change. Run the product and show evidence.

## Hit every surface

Report applicable Android, iOS, Desktop, Wasm, server, offline recovery, reverse actions, accessibility, focus, touch targets, resource strings and docs.

## Gates

Before PR run `./gradlew prePRcheck` once. Docs or agent-only changes use `python3 tools/docs_check.py`. Zero findings. Only justified inline suppressions. No baselines or weaker limits.

Merge only with green checks and resolved threads. No admin, main push, force push, hook bypass, hard reset or DB deletion. Respect tools/agent_guard.py refusals. Vault secrets at runtime only. No AI attribution.
