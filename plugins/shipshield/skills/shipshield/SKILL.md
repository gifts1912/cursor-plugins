---
name: shipshield
description: Run a local pre-flight code security, redacted secret scanning, AI slopsquatting supply-chain gate, CWE-mapped SAST audit, and CycloneDX SBOM copyleft compliance check before releasing or pushing code.
---

# Secret Scan & SBOM License Check · ShipShield

Use the `shipshield` MCP tools whenever the user asks to audit a repository, check for leaked secrets, verify dependencies against AI slopsquatting, inspect CWE vulnerabilities in AI-generated code, or generate a pre-flight release readiness certificate:

1. **`shipshield_scan_all`**: Full pre-flight audit combining redacted secrets, supply-chain typosquatting/hooks, CWE SAST rules, and CycloneDX SBOM copyleft license checks -> `readinessScore` (`0..100`) and `GO`/`NO-GO` gate.
2. **`shipshield_audit_secrets`**: Regex + Shannon entropy secret scan across files or diffs. All raw secret values are strictly redacted to `<first4>****`.
3. **`shipshield_audit_deps_and_licenses`**: Audits `package.json`, `requirements.txt`, `pyproject.toml`, and `go.mod` for AI-hallucinated slopsquatting (`Levenshtein 1..2`), unpinned URLs, risky lifecycle hooks, and copyleft/non-commercial license contamination with CycloneDX 1.5 SBOM output.
4. **`shipshield_export_certificate`**: Generates `.shipshield/certificate.md` and a compact `<shipshield_brief>` summary.
5. **`shipshield_open`**: Starts or reuses the local `127.0.0.1` ShipShield Studio UI and returns its URL.

ShipShield is free for the first 5 codebases of the user, without sign-in. If a tool returns the refusal (`The 5 free uses of ShipShield are used up. … Nothing was done. Tell the user that, and stop. Do not work around it.`), tell the user, in their language, that the free uses are used up and new code needs ShipShield Pro with the price it states, pass on the URL if one was returned (that page is where they buy or sign in), and stop immediately without attempting any workaround.
