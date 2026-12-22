---
name: gradenote
description: Analyze a class score sheet and write end-of-term student comments with GradeNote. Use when a teacher asks for grade statistics (均分、优秀率、及格率、低分率、一分三率、分数段、标准差、进退步) from an .xlsx / .xls / .csv score sheet with one or more exams, or for 期末评语 / 学生评语 / report-card comments for every student.
---

# GradeNote：成绩分析与期末评语

GradeNote reads the score sheet **on this computer** and computes every number itself — this step does not go through any
model. For comments it hands you one **fact card** per student (trend, relatively strong / weak subject, levels, the
teacher's keywords). Names are replaced by codes such as `学生07`; phone numbers, ID numbers and e-mail addresses in the
keywords become `〔手机〕` etc. Scores and ranks are never on a card. **You** write the comments; GradeNote checks each one
and puts the real names back only when it writes the file. GradeNote never calls a model itself.

## Round trip (MCP server `gradenote`)

1. `analyze_grades` with `file_path` (absolute path to .xlsx, .xls or .csv). Options: `stage` (`compulsory` default, or `high`),
   `show_ranks` (senior high only), `full_marks` (e.g. `{"语文":120}`), `lines` (cut-offs as % of full marks, default 85/70/60/40),
   `sheets`, `exam_order` (exam names, earliest first), `class_name` (when one sheet holds several classes), `language` (`zh` / `en`, default follows the sheet). It writes `<sheet>-成绩分析.xlsx` next to the score sheet and returns a `session_id`.
   Report its numbers as they are; do not recompute or round them differently.
   With two or more exams, tell the teacher which two were compared and which came first (`summary.progress`). If the answer says
   the order is unknown (`orderUnknown`), ask the teacher, then analyze again with `exam_order` before writing any comment. Never guess the order.
2. `get_comment_cards` with the `session_id` (optional `limit`, `min_chars`, `max_chars`, `tone` warm / plain / firm).
3. For each card write one object `{"code":"学生07","comment":"…","basis":["F2","K1"]}`:
   - Chinese, to the student (“你”), from the class teacher. For the name write the code in brackets: `〔学生07〕同学`.
     For an English score sheet the cards are in English and the codes look like `Student07`: write English, `〔Student07〕, …`.
   - Use only that card's facts; `basis` lists the fact ids you used (at least one; at least one `K` id if the card has keywords).
     If a fact in `basis` is about a subject, name the subject.
   - No ranks or places (名次、排名、第几名), no scores, no comparison with classmates, nothing that contradicts the card, no insults,
     no placeholders such as XX, and do not call a weak subject a strength.
   - Make each comment its own: a stock sentence already used for three students is rejected, and one too similar to an accepted comment (character-bigram Jaccard ≥ 0.5) is rejected.
4. `submit_comments` with the `session_id` and the array. Rejected students come back in the next `get_comment_cards`
   with the reasons; rewrite only those and submit again until nothing is open.
5. `export_comments` (`format` docx / xlsx / both; `into_source: true` also writes a copy of the .xlsx with a 期末评语 column).
   The original score sheet is never overwritten.
   GradeNote reads every file it writes back and checks it (sheets, rows, every name, the new column), and the tool answer
   lists the paths. Unzipping, previewing or opening the files in Word, WPS, Excel or any other app is not needed — that
   would pop windows on the teacher's computer. The teacher opens them when reviewing.

`open_gradenote_panel` opens the local page where the teacher sees the statistics, score bands and progress, edits
comments by hand (checked the same way) and downloads the files.

Without MCP, the bundled CLI does the same: `gradenote analyze --file "<sheet>" --json`, `gradenote cards --session <id> --json`,
`gradenote submit --session <id> --comments comments.json --json`, `gradenote export --session <id> --format both --json`.

## Rules

- Compulsory education (primary and middle school) gets levels, never ranks: the 2025 Ministry of Education notice says
  daily exams are graded by level and results are not ranked or published. Do not work around `RANKS_NOT_ALLOWED`.
- Never ask for or guess the real names behind the codes.
- Tell the teacher that the statistics and comments are a draft to review and edit before use.
- `.xls` files are read directly. Password-protected or very old files answer `UNSUPPORTED`, empty or renamed ones `BAD_FILE`: ask the teacher to save them as `.xlsx` in Excel or WPS first. Writing comments back into a copy of the sheet needs `.xlsx`.
- Pass on what the answer says it skipped or assumed (full marks, rank columns, several classes); if it is wrong, analyze again with `full_marks`, `sheets`, `exam_order` or `class_name`.
- Without Pro, statistics and the analysis workbook are free and unlimited, and comments are free for 5 students of each score sheet (counted over the whole sheet, whichever class or batch; rewriting the same student is not counted again). The answers of `analyze_grades` and `get_comment_cards` say so when it applies: tell the teacher how many students will get a comment before writing any.
- Comments for the other students, and exporting comments for more than 5, need Pro (¥19.9 lifetime (7-day full refund) in mainland China or $5 lifetime (7-day full refund) elsewhere). When a tool answers that, tell the teacher the price, the address from its answer (that page is where they buy or sign in) and how many students have no comment, and stop. What is accepted is kept. Do not write the rest by hand or cut the sheet into smaller files to get around it.
