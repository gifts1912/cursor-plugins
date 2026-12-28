---
name: postguard
description: Check Xiaohongshu (小红书/RedNote), Douyin (抖音), WeChat Channels (视频号), WeChat Official Accounts (公众号), Zhihu and Bilibili posts before publishing for banned words (违禁词), advertising superlatives (广告法极限词), prohibited medical/efficacy claims, and off-platform diversion (站外导流). Use whenever the user asks to check, audit, polish, or fix compliance/banned-words issues in a social media post, article, video script, or Word/Markdown/text draft.
---

# PostGuard — Pre-Publish Banned Words & Ad Compliance Checker

Use the `postguard` MCP tools to run deterministic local compliance checks and fact-locked sentence rewrites:

1. **Scan first (`scan_post`)**:
   - Pass `path` (for `.docx`, `.md`, `.txt`) or `text` / `title` / `tags` / `cover` / `comment` / `bio`.
   - Set `platform` (`xhs`, `douyin`, `channels`, `mp`, `zhihu`, `bilibili`, or `general`), applicable `industries` (`beauty`, `food`, `health_food`, `mother_baby`, `education`, `finance`, `medical`, `real_estate`), `commercial` (true for paid sponsorships/affiliates), `ai_assisted` (true when AI-generated/assisted), and `keep_terms` (brand/product names).
   - Report the verdict, counts (`error` blocking, `warning` recommended, `info` notice), matched snippets, and cited legal or platform rule basis. If the user asked to **check only** without modifying the draft, stop after reporting the findings and pre-publish checklist.

2. **Rewrite only flagged sentences (`submit_fixes` / `get_fix_batch`)**:
   - Preserve every number, price, percentage, quote, masked personal-data token (`〔姓名1〕`, `〔手机1〕`), `keep_terms`, and explicit AI disclosure label (such as `本文由AI辅助生成`).
   - Do not replace superlatives with synonymous superlatives (`NO.1`, `TOP1`, `天花板`, `唯一`), do not fabricate test report numbers or clinical statistics, and never suggest homophones or symbol-splitting tricks to evade platform moderation.
   - Sentences with `aiRewriteAllowed: false` (such as `politics` or `violence` red-line matches, or offline filing steps) cannot be paraphrased by AI: either delete the sentence (`rewrite: ""`) or leave it for the author (`skip: true, note: "需作者本人处理"`).
   - Re-fetch open/rejected sentences via `get_fix_batch` until `remainingOpen` is `0`.

3. **Optional advisory review (`semantic_review`)**:
   - When the user wants an extra check for implicit risks not caught by literal rules, call `semantic_review` with `action: "prepare"` and then `action: "apply"`. Present these strictly as advisory notes (`AI 参考意见，仅供参考`).

4. **Checklist & export (`publish_checklist` / `export_post`)**:
   - Review the pre-publish checklist (`publish_checklist`) and call `export_post` to write a non-destructive copy (for `.docx`, native Word Track Changes under author `PostGuard` + clean `.docx` + Markdown report; for `.md`/`.txt`, revised copy + Markdown report).

5. **Boundaries**:
   - Never promise guaranteed approval (`保证过审`) or zero traffic throttling (`100% 安全`). Always note that results are based on public laws and platform rules for pre-publish reference and require human review.
   - If a tool reports that free uses are exhausted and Pro is required, relay the returned link/message to the user and stop.
