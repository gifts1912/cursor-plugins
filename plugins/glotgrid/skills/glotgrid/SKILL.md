---
name: glotgrid
description: Audit multi-format i18n locale matrices across 6 release gates, scan TSX/JSX/Vue/HTML UI source for hardcoded strings, prepare <1,500-token glossary-locked translation batches, and validate round-trip locale writeback.
---

# i18n Missing Keys & Locale Sync · GlotGrid

GlotGrid audits localization files across **JSON**, **YAML**, **VS Code `package.nls*.json`**, **DeepSeek Harness `locale/*.json`**, **Flutter `.arb`**, **Apple `.xcstrings`**, and **Android `strings.xml`**, scoring every release `0–100` with zero cloud LLM cost.

## Workflow

1. **Audit Release Integrity Gates (`glotgrid_audit`)**:
   - Call `glotgrid_audit` with `{ "workspaceDir": "<absolute path to workspace>", "scanCodeForOrphans": true }`.
   - Inspect the `score` (`0..100`), `coverages[]`, and `findings[]` across all 6 gates: `MISSING_KEY`, `ORPHAN_KEY`, `PLACEHOLDER_MISMATCH`, `LENGTH_BUDGET_OVERFLOW`, `GLOSSARY_VIOLATION`, and `STALE_TRANSLATION`.
   - Plural groups are checked in each language's own CLDR categories: a missing `item_few` in Russian is a real gap (translate it from the `other` form), and Chinese needs only `item_other`. Keys of i18next namespace files read `namespace:key` (`cart:title`); pass them back exactly like that.
   - `MISSING_KEY` warnings whose id starts with `UNDEFINED:` are keys the code uses and no locale file defines (add them to the source file); ids starting with `UNTRANSLATED:` are translations copied from the source.
   - Findings are relative to the base (source) locale: `baseLocale` and `baseLocaleSource` in the report say which one and how it was chosen. If the user
     or the project (README, i18n config) says another language is the source, call again with `"baseLocale": "<locale>"` and pass the same `baseLocale`
     to `glotgrid_prepare_batch` and `glotgrid_apply_translations`. Never change the source text to match a translation (e.g. `{name}` → `{user}` in the source file).

2. **Scan Hardcoded UI Strings (`glotgrid_scan_hardcoded`)**:
   - Call `glotgrid_scan_hardcoded` with `{ "workspaceDir": "<absolute path>" }` to find unlocalized visible JSX/HTML/Vue text, strings inside JSX expressions, UI props (`title`, `placeholder`, `aria-label`, `alt`, `label`), text passed to `toast`/`alert` and CJK string literals, with suggested semantic dot-keys.
   - A finding with `existingKey` already has that text in a language file: reuse that key. For text with no Latin words and no existing key the
     suggestion only names the element (`cart_bar.button_3k9x`): rename it to something meaningful. `warnings` list files that could only partly be read (e.g. an unclosed tag).

3. **Prepare `<1,500`-Token Glossary-Locked Batches (`glotgrid_prepare_batch`)**:
   - Call `glotgrid_prepare_batch` with `{ "workspaceDir": "<absolute path>", "targetLocales": [...] }` to receive compact `<glotgrid_batch>` chunks with required placeholders, char budgets, and glossary locks.
   - If the project has rules, pass them as `"budgets": {"cart.save": 15}` and `"glossary": [{"term": "MapleCart", "forbidden": ["AhornKorb"]}]`. Rules are not stored: pass the same ones to `glotgrid_audit`, `glotgrid_prepare_batch` and `glotgrid_apply_translations`.

4. **Validate & Apply Translations (`glotgrid_apply_translations`)**:
   - Translate each chunk while preserving every placeholder (`{name}`, `{{count}}`, `%s`, `%d`, `$1`, `<0>...</0>`, `%KEY%`) and glossary term verbatim.
   - Call `glotgrid_apply_translations` with `{ "workspaceDir": "<absolute path>", "translations": [...] }` plus the same `budgets` and `glossary`. GlotGrid validates all constraints before writing back to disk and updating `.glotgrid-lock.json`.
   - Auditing, scanning and preparing batches are free and unlimited, without sign-in. Writing back is free for 20 translations per project, counted per key and language; rewriting one is free and refused ones do not count. `glotgrid_prepare_batch` and `glotgrid_apply_translations` say how many are left: translate and submit no more than that, the most important first, and tell the user how many remain. If `glotgrid_apply_translations` is refused, nothing was written: tell the user, in their language, the reason and the price it states (GlotGrid Pro: ¥19.9 lifetime (7-day full refund) in mainland China or $5 lifetime (7-day full refund) elsewhere), pass on the URL if one was returned (that page is where they buy or sign in), and stop. Do not edit the locale files yourself to get around it.

5. **Visual Studio (`glotgrid_open`)**:
   - Call `glotgrid_open` to launch or reuse the local Localization Studio UI (`127.0.0.1`) for interactive heatmap & side-by-side matrix editing.

## Documentation

For full documentation, supported locale formats, and multi-IDE setup guides, visit https://zhiyuanv.com/glotgrid.html or https://github.com/gifts1912/GlotGrid.
