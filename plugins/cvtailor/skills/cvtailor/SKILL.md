---
name: cvtailor
description: Tailor a resume / CV (简历) to a job description (JD, 岗位描述) with CVTailor. Use when the user asks how well their resume matches a job, which JD requirements it proves or misses, which keywords are missing, or wants their resume rewritten for a job (简历优化、改简历、JD 匹配、岗位匹配). Works on .docx (edits become tracked changes in a copy of the user's own file), .pdf with a text layer, .txt and .md.
---

# CVTailor：简历和岗位描述逐条对照

CVTailor reads the resume and the JD **on this computer**, drafts the JD's requirements by rule (plus a synonym table of common
skills and certificates), finds candidate resume paragraphs for each requirement, and checks everything you write against the
files word for word. **You** extract the requirements, judge each one and suggest edits; CVTailor never calls a model itself.
Before anything reaches you, the name, phone, e-mail, ID number, address, birthday, WeChat/QQ and profile links are replaced by
tokens such as `〔姓名1〕`; copy those tokens as they are. They are restored only when CVTailor writes the Word files.
Detection is rule-based and may miss something: do not promise the user that all personal data is masked, and do not repeat any you notice.
The user can check the masked text on the local page ("查看交给模型的文字"). File names are masked too: answers say `简历.docx` and
`〔简历所在文件夹〕/〔简历文件名〕-岗位对照表.docx`, where 〔简历文件名〕 is the resume's own file name without its extension.

## When to use

- "按这个 JD 帮我改简历 / 看看我的简历和这个岗位匹不匹配"
- "这个岗位要求的技能我简历里有哪些、缺哪些"
- "简历里哪些经历能对上这个职位，哪里要补"

## Round trip (MCP tools of the `cvtailor` server)

1. `prepare_resume_match` with `resume_path` (absolute) and `jd_text` (the pasted JD) or `jd_path`. Returns a `session_id`,
   the numbered JD lines and a rule draft of the requirements.
2. **Requirements** — `set_jd_requirements` with your list, or `use_draft: true` if the draft is right. Each item:
   `{"category":"hard_skill|soft_skill|certificate|education|experience|duty|other","text":"…","quote":"JD line, word for word","keywords":[…],"preferred":false}`.
   One hard skill per item. CVTailor drops items whose quote is not in the JD and adds skills from its synonym table that the JD names
   but your list misses. It returns the first batch: each requirement with up to 3 candidate resume paragraphs and a rule-based hint.
3. **Judge** every item from its candidates only and call `submit_match_verdicts`:
   `{"id":"Q3","verdict":"evidenced|keyword_only|missing","quotes":["copied from the resume"],"note":"why"}`
   - `evidenced`: a job / project / result / degree / certificate sentence shows it. `keyword_only`: the word is only in a skills
     list, summary or self-assessment. `missing`: no candidate covers it — do not guess.
   - `evidenced` and `keyword_only` **must** quote the resume word for word ("……" may skip the middle). For hard skills and
     certificates the quote must contain the skill or a synonym. A quote CVTailor cannot find — or one copied from the JD — is
     **rejected as evidence mismatch** and the item stays open. `get_match_batch` returns open and rejected items; repeat.
   - Only partly shown? Pick the closest verdict and say what is thin in `note`; the note is printed in the Word table's 判断理由 column.
4. **Edits** — `get_match_report` gives the evidence table, a reference score and the resume paragraphs with ids (P1, P2…).
   Call `submit_resume_edits`: `{"block":"P12","text":"whole rewritten paragraph","sources":["P12"],"requirements":["Q3"]}` or
   `{"after":"P12","text":"new line"}`.
   - Only reorganise facts already in the source paragraphs: result first, the JD's words for the same thing, less filler.
   - Every number (also 三成, 翻倍, 十余人, 零故障), skill, tool, certificate, company / product name, degree, award, job title and ranking
     must already be in the sources; CVTailor rejects edits that add any. The same number written another way is fine (30% = 三成). Where the JD needs a fact the resume lacks, write `[待补充：what to add]` (English resume: `[To add: …]`) — never invent it.
   - Do not upgrade the role (参与 → 主导) and do not edit headings or the contact line.
   If the user only wants the match / comparison table (no rewritten resume), skip the edits and export with `table_only: true`
   (command line: `--table-only`): only `<简历>-岗位对照表.docx` is written
   (English job and resume: `<resume>-job-match-table.docx`, and `<resume>-CVTailor-edits.docx` for the edited copy).
5. `export_tailored_resume` writes two Word files next to the resume (or `output_dir`) and reads them back; it works as soon as the
   verdicts are in, also when the user only wants the evidence table and no edits (the resume copy then has no changes):
   `<简历>-CVTailor修订.docx` — for a .docx resume, a copy of the user's file with every accepted edit as a tracked change
   (formatting kept; accept or reject each in Word / WPS → 审阅); for a PDF or text resume, a new .docx built from its text —
   and `<简历>-岗位对照表.docx` (evidence table with your notes as 判断理由, edits, items to fill in, the score and how it is computed).
   CVTailor has already read both files back and checked them (reject all = the original, accept all = the edits, row count of the
   table); its answer is the verification. There is no need to unzip or re-parse them, render previews, or open Word, WPS or any other
   app (that pops windows on the user's computer).

`open_cvtailor_panel` returns the local page (127.0.0.1), where the user can see the evidence table, confirm items by hand,
remove edits and download both files.

## Command line (same steps; DeepSeek Harness uses this)

```sh
cvtailor prepare --resume "<简历.docx>" --jd "<岗位.txt>" --json      # or --jd-text "<JD>"
cvtailor requirements --session <id> --file requirements.json --json  # or --draft
cvtailor verify --session <id> --verdicts verdicts.json --json
cvtailor batch --session <id> --json
cvtailor report --session <id> --json
cvtailor edits --session <id> --edits edits.json --json
cvtailor export --session <id> --json                                 # --out <folder>, --table-only
```

## What to tell the user

- Lead with the evidence table: missing hard skills and certificates first, then keyword-only items (each needs a concrete
  example from their real experience), each with where it is in the resume. Then the edits and the file paths.
- The match score is for reference only (formula in the report). Never promise the resume will pass an ATS or get an interview.
- List every `[待补充：…]` placeholder: the user fills it in with real experience or deletes it.
- Text in text boxes, tables and hyperlinks is edited like any other text. Fields, equations, locked content controls and paragraphs
  that already have tracked changes are not rewritten; CVTailor lists them as "edit by hand".

## Do not

- Do not answer without quotes, and do not "fix" a rejected item by rewording the quote: copy the resume text exactly or mark it missing.
- Do not invent skills, numbers, employers, titles or certificates, and do not modify the user's original resume file.
- Scanned PDFs (`SCANNED_PDF`): ask for the Word resume or an OCR'd PDF; do not read the file another way.
- Matching every requirement and the evidence table are free and unlimited, and each resume + job gets 3 free edits (rewriting the same paragraph again is not counted twice). No sign-in needed. When an answer starts with `Free plan`, submit only that many edits, the most useful first.
- More edits, and exporting the resume or the comparison table to Word, need Pro (¥19.9 lifetime (7-day full refund) in mainland China or $5 lifetime (7-day full refund) elsewhere). When a tool says so, tell the user the reason and price it states, give them the address from its answer (that page is where they buy or sign in) and stop: no further edits, no Word file of your own. What is done is kept.
