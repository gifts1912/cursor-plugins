---
name: briefcheck
description: Turn a brand brief (.docx, .pdf, .xlsx, .txt, chat messages) into a quote-anchored requirement checklist, check sponsored posts, video scripts and storyboards for missed selling points and advertising-law conflicts (with polite client messages), parse Word comments.xml revision rounds, catch regressions, and export a traceability matrix (.xlsx). Use whenever a creator, blogger, or MCN agency wants to review a brand brief, sponsored script,種草文案, or revision feedback.
---

# Sponsored Script & Brief Checker · BriefCheck

Use the `briefcheck` MCP server tools to verify sponsored scripts, posts, and storyboards against brand briefs without leaking full files externally:

1. **`bc_extract_requirements`** — Parse a brand brief (`briefPath` or `briefText`) locally with PII masking and deterministic extraction across 8 categories (`must_mention`, `forbidden`, `format`, `spec`, `visual`, `schedule`, `disclosure`, `tone`).
2. **`bc_save_requirements`** — Refine into `R1..Rn` items with word-for-word `briefQuote` anchors (fabricated quotes are rejected). Pass `lockBaseline: true` once confirmed to lock baseline `v1` (any later edit bumps to `v1.1` with a diff record).
3. **`bc_check_draft`** — Run deterministic checks on the script/storyboard (`forbidden` words + traditional/fullwidth/homophone variants, `#话题`, `@账号`, links, promo codes, char count, spoken duration estimate labeled `估算值，仅供参考`, brand/model edit-distance `<= 2` typo check, `visual` -> `manual_confirm`), scan brief demands for advertising-law/platform conflicts (attaching legal basis, compliant rewrite, and ready-to-copy `clientMessage`), and retrieve top-5 PII-masked BM25 candidate blocks for semantic items.
4. **`bc_submit_verdicts`** — Submit semantic judgments (`covered`, `partial`, `missing`, `manual_confirm`). Every `covered` or `partial` verdict MUST copy a verbatim `quote` from the **script draft**; quotes missing from the draft or copied from the brief are rejected as `evidence_mismatch`.
5. **`bc_add_feedback_round` & `bc_check_round`** — Parse client revision notes (pasted text or `.docx` `word/comments.xml` with exact anchor text) into `F1..Fn`, compute sentence-level diff (`v1 -> v2`), flag `out_of_scope` requests absent from baseline `v1`, warn when contracted free rounds are exceeded, and trigger regression alerts if a previously `covered` requirement becomes `missing` or `conflict`.
6. **`bc_export_report`** — Export the 3-sheet `.xlsx` traceability matrix, `.md` revision comparison summary, or `.zip` project transfer bundle.
7. **`bc_list_projects`** — List saved brand-deal projects and round status.

## Rules

- Always state that results are for reference and require human review before publishing; never promise guaranteed platform approval.
- Never claim to inspect video footage: visual/camera items stay `manual_confirm`.
- When free uses are used up and a tool asks for Pro, inform the user, share the local address from the tool's reply where they can subscribe or sign in, and stop.
