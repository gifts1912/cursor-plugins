---
name: archlens
description: Map codebase dependency graphs, compute N-hop refactor blast radius (affected callers, HTTP routes, DB tables, covering tests), audit Tarjan SCC circular dependencies and layer violations, and generate 5-step centrality onboarding tours. Use before refactoring shared modules or exploring unfamiliar repositories.
---

# Codebase Graph & Blast Radius · ArchLens

Use the `archlens` MCP server tools (`archlens_index`, `archlens_blast_radius`, `archlens_audit_architecture`, `archlens_onboarding_tour`, `archlens_open`) before refactoring shared modules or answering architectural questions:

1. **Index the codebase (`archlens_index`)**: Build the polyglot dependency graph (TypeScript/JavaScript, Python, Go, Rust) with exported symbols, `tsconfig.json` `paths` resolution, HTTP routes, SQL/ORM tables, and test links.
2. **Analyze refactor blast radius (`archlens_blast_radius`)**: Pass `targetFiles` (and optional `targetSymbol` or `useGitDiff: true`) to trace N-hop reverse dependents, impacted HTTP routes and DB tables, covering tests to run, untested hotspots, and the `0..100` Blast Risk Score.
3. **Audit architecture health (`archlens_audit_architecture`)**: Run Tarjan's strongly connected components (SCC) algorithm for circular dependency cycles, check layer boundary violations (`ui -> db`, `core -> cli`), detect God modules, and find dead exports.
4. **Onboarding tour (`archlens_onboarding_tour`)**: Generate a 5-step PageRank centrality walkthrough across entrypoints, routes, core engines, persistence, and tests.
5. **Open Studio (`archlens_open`)**: Start or reuse the local `127.0.0.1` ArchLens Studio so the user can visually inspect the dependency graph and blast cone.

The dependency graph, architecture audit and onboarding tour are free and unlimited, without sign-in. `archlens_blast_radius` is free for 3 different targets: each named file is one, a git change set (`useGitDiff` or `baseRef`) is one, and repeating a target costs nothing. Each result says how many are left, so analyse the files that matter most and tell the user what is left. If it is refused, nothing was analysed and the impact of that target is unknown: say so, tell the user the reason and the price it states (¥19.9 lifetime (7-day full refund) in mainland China or $5 lifetime (7-day full refund) elsewhere) and the Studio URL if provided (that page is where they buy or sign in), and stop. Do not derive the impact by hand.
