---
name: bidmatch
description: Check a bid / proposal (投标文件) against its tender / RFP (招标文件) before submission with BidMatch. Use when the user asks to check a bid for missed ★ mandatory clauses, qualification items, negative deviations or invalid-bid (废标) risks, to build a clause-by-clause response or deviation table (响应对照表、偏离表), or to list the requirements of a tender. Works on .pdf (with a text layer), .docx, .doc, .txt and .md.
---

# BidMatch：标书逐条响应核对

BidMatch parses the tender and the bid **on this computer**, extracts the requirements by rule, finds candidate passages in the bid,
and checks every quote you give against the bid word for word. **You** judge whether each requirement is answered; BidMatch never
calls a model itself. Only the requirements and the candidate passages reach you, with phone numbers, ID numbers, e-mail
addresses, account numbers and labelled personal names replaced by tokens such as `〔姓名1〕`.

## When to use

- "帮我检查这份投标文件有没有漏掉★号条款 / 资格项 / 有没有废标风险"
- "按招标文件逐条核对投标文件，出一份响应对照表"
- "这份招标文件有哪些实质性要求、评分项" → `extract_tender_requirements` only
- "报价有没有超最高限价、有效期够不够、签字盖章页齐不齐" → `check_bid_basics` only

## Round trip (MCP tools of the `bidmatch` server)

1. `prepare_bid_review` with `tender_path` and `bid_path` (absolute paths). It returns a `review_id`, the deterministic checks
   (no model: price vs budget/ceiling, upper-case vs figure amount, bid bond, signature/authorization pages, validity days,
   extra-condition wording) and the first batch of requirements, each with up to 3 candidate passages and their location
   (PDF: page number; Word: section + paragraph, or table + row).
2. For every item, answer from its candidates only:
   `{"id":"R001","verdict":"responded|positive_deviation|negative_deviation|missing|unclear","quotes":["copied from the bid"],"note":"why"}`
   - `responded`, `positive_deviation`, `negative_deviation` **must** quote the bid word for word (copy from a candidate; "……" may skip the middle).
     Never quote the tender, never paraphrase, never invent. Copy masked tokens like `〔手机1〕` as they are.
   - No candidate answers it → `missing`; cannot tell → `unclear`.
3. `submit_bid_verdicts` with the `review_id` and the answers. BidMatch looks up every quote in the bid. A quote it cannot find
   (or one taken from the tender) is **rejected as evidence mismatch** and the item stays open. When a responded item's quote lacks a
   number from the requirement, it adds a reminder.
4. `get_review_batch` gives the next items and the rejected ones, mandatory (★) and qualification items first; repeat 2–3 until nothing is open.
5. `export_response_table` writes one .xlsx (response table, high-risk list, deterministic checks, notes) next to the bid, or to
   `output_path`, and reads it back to verify it.

`open_bidmatch_panel` returns the local page (127.0.0.1), where the user can see the review, confirm items by hand and download the xlsx.

## Command line (same steps; DeepSeek Harness uses this)

```sh
bidmatch prepare --tender "<招标文件>" --bid "<投标文件>" --json
bidmatch verify --review <id> --verdicts verdicts.json --json
bidmatch batch --review <id> --json
bidmatch export --review <id> --out "<响应对照表.xlsx>" --json
```

## What to tell the user

- Lead with failed deterministic checks, ★ items and qualification items that are missing, negatively deviated or rejected,
  each with its location. Then the rest of the high-risk list, then the file path of the xlsx.
- Say plainly: the result is a reference and must be reviewed by a person. Never promise that the bid will not be rejected.
- Word files have no page numbers (Word lays out pages only when it renders), so locations there are section + paragraph.

## Do not

- Do not answer without quotes, and do not "fix" a rejected item by rewording the quote: copy the bid text exactly or mark it missing/unclear.
- Do not modify the tender or bid files.
- Scanned and image pages are recognised on this computer automatically (the first time downloads about 36 MB of recognition parts; a long scanned bid can take a few minutes — wait for it). Text from those pages may contain wrong characters, so say so when a conclusion rests on them. If the CLI still says `SCANNED_PDF`, pass on its message (network problem, or photos / handwriting it could not read); do not read the file another way.
- Listing the requirements and the deterministic checks are free and unlimited, and 3 requirements of each tender are checked free, the most important first (mandatory ★ clauses, then qualification items). No sign-in needed. When an answer starts with `Free plan`, judge only that many, then tell the user how many requirements were **not checked** and that this does not mean they are fine.
- `export_response_table` always works. When it says PARTIAL CHECK, the file name ends in `-部分核对` and unchecked rows say “未核对（不代表没问题）”: tell the user how many requirements were checked, how many were not, and how many of those are ★.
- Checking the other requirements needs Pro (¥39.9 for one year (no automatic renewal, 7-day full refund) in mainland China or $9.9 for one year elsewhere). When a tool says so, tell the user the reason and price it states, give them the address from its answer (that page is where they buy or sign in) and stop judging. Do not judge the rest by hand. What is done is kept.

The tool already reads its output back and checks it; that check is the verification. Unzipping or re-parsing the output, rendering previews, or opening Word, WPS, Excel, a browser or any other app yourself is not needed, and it pops windows on the user's computer.
