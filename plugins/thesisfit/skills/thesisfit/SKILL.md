---
name: thesisfit
description: Lay out a thesis / dissertation draft (.docx) with the school's Word thesis template (.docx) using ThesisFit — heading and body styles, chapter sections, odd/even headers with the chapter title, table of contents, figure/table caption numbers, page numbers, and references in GB/T 7714—2015 or 2025. Use when the user asks for 毕业论文排版、论文格式调整、套学校模板、生成目录、分章页眉、题注编号 or 参考文献格式 (GB/T 7714), or to format a reference list only.
---

# ThesisFit：毕业论文按学校模板排版

ThesisFit reads the school template and the thesis draft **on this computer** and does the layout itself. It finds the cover,
abstract, old table of contents, chapter/section headings (heading styles, outline levels, numbers such as 第1章 / 1.1 / 1.1.1),
captions and the reference list by rule. **You** only decide what it cannot: short title-like paragraphs without a number,
and references it cannot split. Those paragraphs reach you with phone numbers, student IDs, ID-card numbers and e-mail addresses
replaced by tokens such as `〔学号1〕`. ThesisFit never calls a model itself, and it checks every answer you give against the draft.

## When to use

- "把我的论文套进学校的模板 / 按学校格式排版"
- "帮我生成目录、页眉放章标题、图表题注按章编号"
- "参考文献改成 GB/T 7714—2015 / 2025 格式" → `format_references` only (no files needed)
- "看看这个学校模板里各级标题用的什么样式" → `inspect_thesis_template` only

## Round trip (MCP tools of the `thesisfit` server)

1. `prepare_thesis_format` with `template_path` and `draft_path` (absolute .docx paths; or pass `builtin:undergrad` / `builtin:grad` for `template_path` when the user has not downloaded their school template yet and wants a Chinese GB/T 7713.1 standard university template). Ask the user which GB/T 7714 edition
   the school requires if they have not said (`edition`: `2025` default, many schools still use `2015`). It returns a `job_id`,
   the template style for each level, the detected outline, and the items to decide.
2. Answer every item using only the packet text:
   - Paragraph items `P…`: `{"id":"P024","role":"h1|h2|h3|h4|body|caption","quote":"first words of that paragraph, copied exactly"}`.
     Use the neighbours: a short title-like line between body paragraphs is usually one level below the previous heading.
   - Reference items `R…`: `{"id":"R005","fields":{"type":"J","authors":[…],"title":"…","container":"…","year":"…",…}}` —
     every value copied from that reference; never add a year, page, publisher or URL that is not there.
     A missing bracketed type code alone is not grounds to skip. For example, when the title explicitly identifies a report (报告), followed by its issuing organization and a year, use type R. Keep the full title including 报告 and copy the organization as publisher. Never supply a missing place or assume a journal. If it cannot be split, `{"id":"R005","skip":true}` keeps the original text.
3. `submit_format_answers` with the `job_id` and the answers. ThesisFit looks up every quote in the paragraph and every field in the
   reference. Anything it cannot find is **rejected as evidence mismatch** and the item stays open; `get_format_batch` returns the
   open ones. Repeat 2–3 until nothing is open.
   To format only some parts, pass `modules` to `prepare_thesis_format` (`headings`, `body`, `captions`, `references`); the other parts
   keep the look they have in the draft. Page setup, headers, page numbers and the table of contents always follow the template.
4. `build_formatted_thesis` writes `<draft>-排版.docx` next to the draft (or to `output_path`) and reads it back to check it.
   When it answers that no file was written (`preview: true`), it lists the problems it found: give the user that list.
   Items still open are treated as body text / original reference text and listed under "仍需人工确认".
   That read-back (parts, relationships, styles, numbering, sections, fields) is the verification: the result needs no unzipping,
   re-parsing or preview, and no Word, WPS or other app has to be opened (opening one pops windows on the user's computer).

`open_thesisfit_panel` returns the local page (127.0.0.1), where the user can pick the files, confirm items by hand and download the .docx.

## Command line (same steps; DeepSeek Harness uses this)

```sh
thesisfit prepare --template "<学校模板.docx>" --draft "<论文稿.docx>" --edition 2015 --json
thesisfit answer --job <id> --answers answers.json --json
thesisfit batch --job <id> --json
thesisfit build --job <id> --json
thesisfit refs --file refs.txt --edition 2025 --json
```

## What to tell the user

- The output path, the style mapping, and the "仍需人工确认" list (paragraphs kept as body text, references kept as they were,
  citation order, "图1.1" mentions in the text whose caption got a new number, landscape pages, text boxes, tracked changes).
  Comments in the draft are not carried into the output (the draft itself is unchanged).
- When Word opens the file and asks whether to update fields, answer **Yes**: that fills the table of contents page numbers and
  the chapter headers. WPS may not ask: right-click the table of contents → 更新域, or select all (Ctrl+A) and press F9.
- The result is a reference; check it against the school's rules before submitting.

## Do not

- Do not write a quote or a reference field you did not copy from the packet. Do not reword a rejected answer to get it through.
- Do not modify the template or the draft (ThesisFit never does).
- `.doc` / `.wps` files are refused: ask the user to save them as .docx in Word or WPS first.
- Checking the thesis against the template is free, without sign-in: the problems found, with the first three in detail. The complete result and the formatted .docx file are paid per thesis; one payment covers every re-format of the same thesis for a year, also after edits. `format_references` on its own works once any thesis is paid for. When `build_formatted_thesis` answers that no file was written, or a tool refuses with `proRequired`: give the user the problems it listed, if any, tell them, in their language, that the file (or the reference list) needs a payment for this thesis (the answer has the price), give them the address from the answer (that page is where they buy or sign in) and stop. Do not do the work by hand instead.
