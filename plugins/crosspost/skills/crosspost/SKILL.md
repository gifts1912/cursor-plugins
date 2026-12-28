---
name: crosspost
description: "Repurpose and cross-post one source draft into Xiaohongshu (RedNote), WeChat Official Account, Zhihu, Toutiao, Douyin spoken scripts (15/30/60s) and WeChat Channels (一稿多发、公众号转小红书、多平台改写、口播稿改编、一鱼多吃): lock numbers, prices, dates, quotes and brand terms before rewriting, hard-check title/body lengths, hashtags and banned words, and export local files without auto-posting."
---

# 一稿多发与公众号转小红书 · CrossPost

Use CrossPost whenever the user wants to turn an article, note, review, or spoken draft into multiple platform-native versions (一稿多发、公众号转小红书、多平台改写、长文拆小红书/口播稿) without losing factual accuracy or hitting platform character/compliance limits.

## Mandatory 3-Step Verification Workflow

1. **Extract Fact Checklist & Specs (`cp_prepare`)**:
   - Call `cp_prepare` with `path` (`.md`, `.txt`, or `.docx`) or `text`, plus target `channels` (`xhs`, `wechat`, `zhihu`, `toutiao`, `douyin_15`, `douyin_30`, `douyin_60`, `channels`) and any explicit `keepTerms` (brand names, product models).
   - Read the returned `jobId`, `facts` (`F1..Fn`), and per-channel `prompts` / `specs`.
2. **Draft & Validate (`cp_submit_versions`)**:
   - Write genuinely platform-native versions (do **not** copy-paste nearly identical paragraphs across platforms; CrossPost checks cross-channel bigram overlap).
   - Preserve every `mustKeep` fact (`numbers`, `prices`, `dates`, `quotes`, `terms`) and **never invent new numbers or prices** absent from the source draft.
   - Respect each platform's hard limits (`titleMax`, `bodyMax`, `hashtagMax`, no external URLs on `xhs`/`douyin_*`/`channels`, end-of-article references on `wechat`, 3-second opening hook on `douyin_*`, core takeaway within the first 55 chars on `channels`).
   - Call `cp_submit_versions` with `jobId` and `versions`.
   - If `allOk` is `false`, fix **only** the flagged sentences/fields and call `cp_submit_versions` again. **Never** use homophones, pinyin, split characters, or symbols to evade banned-word checks—remove or soften the claim honestly.
3. **Export Locally (`cp_export`)**:
   - Once `allOk` is `true` (or the user explicitly asks to export drafts with warnings), call `cp_export` to write one `.md` or `.txt` file per platform plus `crosspost-report.json` to the local output folder.
   - Remind the user of the returned AI-content disclosure (`人工智能生成合成内容标识办法`) and commercial filing hints before manual publishing. CrossPost never logs into social accounts or auto-posts.
