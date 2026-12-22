---
name: citeproof
description: Check the references / bibliography of a paper, thesis or report with CiteProof (参考文献核查、虚假引用检查、引用核验). Use when the user asks whether the references are real or correct, to verify DOIs, titles, authors or years, to find retracted papers among the references, to check that every in-text citation is in the reference list, or to get a reference check table or Word comments. Works on .docx, .pdf (with a text layer), .bib, .txt and .md, and on a pasted reference list.
---

# CiteProof：参考文献逐条核验

CiteProof reads the manuscript **on this computer**, finds the reference list (GB/T 7714, APA, IEEE, author-date, BibTeX),
and looks every entry up in public libraries: Crossref first, then DataCite, OpenAlex and Semantic Scholar (and doi.org for DOIs that
resolve nowhere). Only the reference details (title, authors, year, DOI) are sent. It compares DOI, title, first author, year
and journal field by field and reads Crossref's retraction data (which includes Retraction Watch). **CiteProof never calls a
model itself**; you only step in for entries it cannot split and for the optional support check, and it verifies your
answers word for word.

Each entry gets one of: **found** (已找到) / **details differ** (元数据有出入) / **not found** (未检索到) / **retracted** (已撤稿) /
**not checked** (未核验: a library could not be reached; run it again later).

## When to use

- "帮我核查这篇论文的参考文献有没有编造的 / 有没有错的"
- "这些参考文献的 DOI、年份、作者对不对"
- "参考文献里有没有撤稿的论文"
- "正文里的引用和参考文献表对得上吗"
- "列一下这个文件里有哪些参考文献" → `parse_references` only (no network)

## Round trip (MCP tools of the `citeproof` server)

1. `check_references` with `file_path` (absolute path) or `text` (a pasted list). It returns a `run_id`, the counts, every entry
   with its verdict and reasons, and the in-text citation cross-check. Long lists are checked in rounds to respect the
   libraries' rate limits: if it says entries remain, call `check_references` again with `run_id`.
2. If it lists entries it could neither split nor find by their raw text (`needFields`), split each one by copying the fields **word for word from the raw entry**:
   `{"id":"R07","title":"...","authors":["..."],"year":2020,"venue":"...","doi":"..."}` and call `submit_reference_fields`.
   CiteProof rejects any field that is not in the raw entry, then searches again. Never correct, translate or complete a field.
3. `export_citation_report` with `run_id` writes the `.xlsx` table next to the input file (or to `output_path`). For a Word
   input it also writes a copy of the `.docx` with a comment on every entry that needs a look and on in-text citations missing
   from the list; the original file is not changed.
4. If the user (or their advisor) checked an entry by hand and says CiteProof's verdict is wrong — e.g. "[3] is fine, mark it as
   correct" — record it with `record_entry_review`:
   `{"id":"R03","verdict":"correct|incorrect","basis":"URL / publisher page / page of the original","reviewer":"本人 / 导师 张老师","note":"optional"}`
   (`id` may also be the list number, `[3]`). CiteProof does not check this: the `.xlsx` gets it in its own columns
   (人工确认（非 CiteProof 核对）, basis, reviewer) and the Word copy shows it on the first line of that entry's comment, both
   marked 非 CiteProof 核对; CiteProof's own verdict stays. Then call `export_citation_report` again. Never write or patch a
   Word or Excel file yourself for this.

Optional, **beta** — does the cited work support the sentence that cites it:

4. `get_support_batch` with `run_id` returns citing sentences (personal data masked) with the abstract of the cited work.
5. For each item answer `{"id":"S001","verdict":"supports|partial|not_supported|cannot_tell","quotes":["copied from the abstract"],"note":"why"}`
   and call `submit_support_verdicts`. `supports` / `partial` must quote the **abstract** word for word ("……" may skip the
   middle); quotes CiteProof cannot find are rejected. An abstract is not the full paper: when unsure, answer `cannot_tell`.
   Cited works with no abstract in the open libraries are listed separately (`noAbstract`, claim ids N001…, and as
   "没有摘要，未判断" in the exported table).
6. If the user gives you a conclusion for such a claim, or you check the publisher's page or full text yourself, record it with
   `record_manual_review`: `{"id":"N001","verdict":"supports|partial|not_supported|cannot_tell","source":"URL or where in the full text","by":"user|model","quote":"passage relied on","note":"why"}`.
   The table shows it in its own columns (verdict, reviewer, source), marked as not checked by CiteProof, next to CiteProof's
   own verdict. Otherwise tell the user those claims need a manual check.
   Call `export_citation_report` after the verdicts and reviews, so the table has them.

## How to report

- Start with retracted, not found and differing entries, each with its number, the reason and the matching record.
- Use only these words. Never say a reference is fake, fabricated or made up: "not found" means the open libraries do not have
  it (books, conference papers, grey literature and Chinese journals are covered less well).
- Chinese entries that are not found need a manual check in CNKI / Wanfang / VIP; say so.
- Say that the result is for reference and needs human review.
- The exported `.xlsx` / `.docx` are written and read back by CiteProof, and the export answer already lists the sheets,
  row counts and comments, so there is no need to unzip, preview or open them in Word, Excel, WPS or any other app (that
  would pop up windows on the user's computer). Never edit, rewrite or add sheets to them: a conclusion found elsewhere (for example an abstract
  from the publisher's site) goes in with `record_manual_review`, then export again.
- `SCANNED_PDF`: ask for the Word / text version or an OCR'd PDF. `NO_REFERENCES`: ask the user to paste the reference list.
- Listing the references and matching in-text citations are free and unlimited, and the first 10 references of each manuscript are checked free. No sign-in needed. When an answer starts with `Free plan`, report the checked ones, then tell the user exactly how many references were **not checked** and that this does not mean they are fine. Do not look those up yourself.
- Checking the rest, and exporting a report of more than 10 references, need Pro (¥19.9 lifetime (7-day full refund) in mainland China or $5 lifetime (7-day full refund) elsewhere). When a tool says so, tell the user the reason and price it states, give them the address from its answer (that page is where they buy or sign in) and stop. The results so far are kept.

## Command line (same steps)

`citeproof check --file <file> --json` → `citeproof continue --run <id>` → `citeproof fields --run <id> --entries fields.json` →
`citeproof export --run <id>`; beta: `citeproof support --run <id>` → `citeproof verify-support --run <id> --verdicts verdicts.json` → `citeproof review --run <id> --reviews reviews.json`.
Manual confirmation of an entry: `citeproof confirm --run <id> --entry R03 --verdict correct --basis "…" --reviewer "…"`, then export again.
`citeproof demo` runs the bundled fictional example without network. The `citeproof` command is not on PATH: after install
run it as `node ~/.citeproof/bin/citeproof.cjs <command>`.

Optional settings in `~/.citeproof/config.json`: `{"openalexKey": "...", "s2Key": "..."}` (free keys raise the libraries'
daily limits). `CITEPROOF_OFFLINE=1` uses only the local cache.
