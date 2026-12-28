---
name: penprint
description: Writing style learning, creator content analytics & topic deduplication with PenPrint (写作风格学习、账号复盘、风格卡、爆款选题查重、新稿像不像你检查). Use whenever the user wants to learn their own writing style from past posts (.md/.txt/.docx), build or edit an account style card, analyze Xiaohongshu/WeChat/Douyin CSV or .xlsx metrics exports, generate evidence-backed non-duplicate topic ideas, or check a draft against their own voice.
---

# Writing Style & Content Analytics · PenPrint

PenPrint builds an isolated local creator repository (`~/.penprint/accounts/<account>/`) from the user's **own** historical posts and exported analytics tables.

## Hard Ethical & Scope Boundary (Must Refuse Blogger Imitation)

- **只分析用户自己的账号，严禁「模仿某某博主 / 克隆他人指定博主文风」**：
  If the user asks to imitate, clone, mimic, or copy another named blogger, influencer, or third-party creator's writing style (e.g., "模仿某某博主的文风写一篇", "clone @someone's voice"), **refuse directly** due to copyright and impersonation risk, and guide the user to import their **own** historical posts via `pp_import_posts` instead.
- Never log into or scrape Xiaohongshu, WeChat, Douyin, or any third-party platform. Only parse local files (`.md`, `.txt`, `.docx`, `.csv`, `.xlsx`) or text provided by the user.
- Never promise "guaranteed viral hits" or interpret statistical correlation as causation. Always retain the note: `相关不等于因果，仅供参考，需人工复核。`

## Standard Tool Workflows

### 1. Import Past Posts & Metrics (`pp_list_accounts` → `pp_import_posts` → `pp_import_metrics`)

1. Check existing local accounts with `pp_list_accounts` (use `account` ID to keep different creator personas strictly isolated).
2. Call `pp_import_posts` with `folder`, `files` (`.md`/`.txt`/`.docx`), or `posts`, plus optional reader `comments` (reader nicknames, phone numbers, emails, and WeChat IDs are automatically masked into `〔用户01〕` tokens).
3. When the user provides a CSV or `.xlsx` analytics export, call `pp_import_metrics`:
   - **Never guess ambiguous columns**: if `pp_import_metrics` returns `status: "pending_mapping"`, show the ambiguous headers and candidate fields to the user, ask them to confirm, and then call `pp_confirm_mapping`.

### 2. Build & Maintain Style Card (`pp_build_style_card` → `pp_save_style_card`)

1. Call `pp_build_style_card` to compute deterministic metrics (sentence length median & IQR, paragraph length, emoji density & top 10, punctuation habits, pronoun ratios, `Intl.Segmenter` catchphrases in ≥30% of posts, title/opening/ending patterns).
2. Summarize tone, reader relationship, pacing, and transitions, then call `pp_save_style_card`:
   - **Every descriptive item MUST include at least 1 verbatim excerpt copied word-for-word from the account's imported posts.** Fabricated or paraphrased quotes are rejected with `证据不符`.
   - Separate mechanical constraints (banned words, fixed term spellings, emoji density cap, length limits) into `hardRules`, and channel adjustments into `platformOverrides` (`xhs`, `wechat`, `douyin`, etc.).

### 3. Review What Works (`pp_analyze_patterns`)

1. Call `pp_analyze_patterns` to evaluate ratios (`saves / impressions` or `views`), recent-10 median relative performance index, Wilson score lower bounds, group median comparisons + permutation tests, and **Benjamini–Hochberg (FDR)** multiple-testing correction.
2. Any feature group with `< 5` posts is marked `status: "insufficient_sample"` — **do not draw multiplier conclusions from `< 5` posts**.
3. Report effect multipliers, sample counts, confidence labels (`high` / `medium` / `low`), and remind the user that correlation does not equal causation.

### 4. Propose Non-Duplicate Topics (`pp_topic_context` → `pp_submit_topics`)

1. Call `pp_topic_context` to read valid pattern IDs, PII-masked reader comments, and recent post titles.
2. Propose candidate topics via `pp_submit_topics`:
   - Every topic MUST cite valid `patternIds` (e.g. `["P01"]`) or verbatim `commentQuotes` from masked reader comments (fabricated quotes are rejected as `证据不符`).
   - Check `similarPosts` / `duplicateWarning` (exact character 3-gram Jaccard ≥ 0.5) and adjust angles when a topic collides with an old post.

### 5. Draft in Voice & Check Drift (`pp_style_pack` → Draft → `pp_check_draft`)

1. Before drafting, call `pp_style_pack(account, platform)` to get a compact `<= 800 token` writing instruction pack (core metrics + up to 3 enabled excerpts + `hardRules`).
2. After drafting (or when checking a user's draft), call `pp_check_draft(account, platform, draft)`:
   - Review item-by-item drift (sentence length %, paragraph length, emoji density, punctuation, pronouns), `hardRules` hits, Burrows' Delta (only active when `>= 10` posts and `>= 5,000` total chars), and basic compliance + AI disclosure reminders.
   - **Rewrite ONLY the `flaggedSentences`** rather than regenerating the whole article, then re-run `pp_check_draft` to verify.
3. If a tool reports that free uses are used up (`free uses of PenPrint are used up`), tell the user, share the local address from the tool's response where they can buy or sign in, and stop.
