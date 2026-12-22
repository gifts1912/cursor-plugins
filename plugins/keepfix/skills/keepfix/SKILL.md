---
name: keepfix
description: Guard load-bearing historical bugfixes against accidental AI regressions. Use before refactoring unfamiliar files to inspect active bugfix invariants, after fixing a bug to seal the defensive logic, and before finishing code edits to verify no historical fix was broken.
---

# KeepFix Skill

> **Keep every bug fix alive.** Never tear down Chesterton's fence without knowing why it was built.

## Requirements and Limits

- **Project folder**: guards live in `.keepfix/seals.jsonl` inside the project. When calling KeepFix tools, pass `repo` as the absolute path of the folder that holds the code.
- **Git is recommended, not required**: hints, check, seal and rebind also work in a plain folder; without Git a check compares every active guard with the current files, and there is no diff. Scanning history, the review panel and commit hooks need a Git repository.
- **No ledger or no matching guard** is a normal result. Say so; do not invent guards to have something to check, and do not run `git init` without asking the user.

## Workflow Rules for Coding Agents

1. **Before Refactoring or Simplifying Code**:
   - Check `.keepfix/seals.jsonl` (or call `keepfix_hints` when MCP is active) for active guards on the target files.
   - Treat every active `FixSeal` invariant as a mandatory behavioral constraint, even if a regex, fallback, or edge-case check looks unusual at first glance.
2. **Before Completing Any Code Task**:
   - When `keepfix_check` is available, run `keepfix_check` against current `git diff`; otherwise inspect `.keepfix/seals.jsonl` directly against `git diff` to verify every active `guardSnippets` invariant still holds.
   - If a seal is marked **`violated`**:
     - **Accidental removal**: Restore the defensive logic immediately before finishing.
     - **Intentional equivalent refactor**: Only if your new code strictly preserves the original bugfix invariant in a cleaner way, call `keepfix_rebind` (when available) with substantive load-bearing expressions and a clear explanation for human review.
   - **Never tamper with `.keepfix/seals.jsonl`**: Never delete active entries, truncate the ledger, or set `status: "retired"` on an active guard; only the human user may retire guards in the KeepFix panel.
3. **After Fixing a Non-Trivial Bug**:
   - Call `keepfix_seal` (when KeepFix's tools are not available, append a concise JSONL entry to `.keepfix/seals.jsonl`) recording: `file`, `symbolPath`, `why` (`<= 100` chars symptom & root cause), `invariant` (`<= 120` chars load-bearing rule), `guardSnippets` (minimal load-bearing expressions), and optional `verifyCmd` (targeted regression test command when available).
   - `keepfix_seal` covers 3 active guards per project for free, so seal the fixes that matter most first. When it answers that a further guard needs KeepFix Pro, nothing was stored: tell the user what it says, including the price, and stop. Do not append the entry by hand and do not retire a guard to make room. Existing guards always stay active and checked.

## Documentation & Interactive Panel

For full documentation and interactive guard panel integrations across IDEs and coding agents, visit https://zhiyuanv.com/software.html#keepfix or https://github.com/gifts1912/code-refactoring-regression-guardrail-git-bug-fix-keepfix.
