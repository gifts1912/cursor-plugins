---
name: shipshield
description: Check a repository on this computer before release or push. Finds leaked secrets (masked), packages that imitate popular ones or carry names AI is known to invent, code vulnerabilities with CWE ids, and GPL/AGPL license conflicts, and exports a CycloneDX SBOM.
---

# Secret Scan & SBOM License Check · ShipShield

Use the `shipshield` MCP tools when the user asks to check a repository before release, look for leaked secrets, verify dependencies, find vulnerabilities in the code, or check licenses:

1. **`shipshield_scan_all`**: all checks at once. Returns `readinessScore` (0 to 100) and `gateDecision` (`GO` / `NO-GO`).
2. **`shipshield_audit_secrets`**: leaked keys in files, staged changes, diffs and, with `includeHistory: true`, git history. Values are always masked (`ghp_****` for a provider key, `****` for a password); never try to show the full value.
3. **`shipshield_audit_deps_and_licenses`**: look-alike package names, names AI is known to invent, unpinned sources, risky install scripts, license conflicts and the CycloneDX 1.5 SBOM. Reads npm, yarn, pnpm, bun, poetry, uv and pipenv lockfiles.
4. **`shipshield_export_certificate`**: the release certificate and a compact `<shipshield_brief>` fix list. With `writeToRepo: true` it writes `.shipshield/certificate.md` and the full SBOM `.shipshield/sbom.cdx.json`.
5. **`shipshield_open`**: starts or reuses the local ShipShield page and returns its URL.

How to read the result:

- `critical` and `high` block the release. `medium` means the source of the value could not be traced: open the file and check it before calling it a vulnerability. `low` is information.
- Mention `coverage.skipped`, `brokenManifests` and `unknownLicenseCount` when they are not empty: those parts were not checked.
- `UNKNOWN_PACKAGE` means the name is not in the offline list of common packages, not in a lockfile and not installed. ShipShield does not look names up online, so it cannot tell whether the package exists: have the user confirm on the registry page, and do not claim it is fake.
- To silence a confirmed false alarm, add `shipshield:allow` to that line or the path to `.shipshieldignore`, and only when the user agrees.

Every check, all findings and the GO / NO-GO verdict are free and unlimited, without sign-in: always report them in full. Only the release certificate (`shipshield_export_certificate`) and the full SBOM file need ShipShield Pro. If that tool is refused, no file was written: tell the user, in their language, the reason and the price it states, pass on the URL if one was returned (that page is where they buy or sign in), and stop. Do not write a certificate or SBOM yourself instead.
