---
name: exampress
description: Compose an exam paper, quiz or test from the teacher's own question bank with ExamPress (试卷排版、题库组卷、出试卷、双向细目表): read a Word .docx or Excel .xlsx/.csv bank, pick questions by type, count, points, topic and difficulty, and write an A3 two-column Word paper with binding line (密封线) and page X of Y, an answer file aligned by question number, and the paper's two-way specification table (.xlsx). Use when a teacher wants a paper made or laid out from their own questions, or wants untagged questions tagged with topic and difficulty.
---

# ExamPress：试卷排版与组卷

ExamPress turns a teacher's own question bank into a printable paper. Selection and layout are deterministic and
run on the user's computer: **no model is needed and the question text is not sent to one.** Tool answers contain
counts, question ids and checks, not question text. Never write or invent questions, and never fetch questions from
websites or paid question banks: use only the user's files.

## When to use

- "用我的题库出一份期中卷", "按双向细目表组卷", "排成 A3 两栏、带密封线和页码", "给这套卷子配答案页", "出一份细目表".
- The user has a Word (`.docx`) or Excel (`.xlsx` / `.csv`) question bank.
- The bank lacks 知识点 / 难度 and the user wants them filled in (tagging round trip below).

## Bank formats ExamPress reads

- Word: questions start with `1．`, `1.` or `1、` under section headings like `一、选择题（每小题 3 分）`. After a question,
  optional tags: `【答案】`, `【解析】`, `【知识点】`, `【难度】` (0.65, 65%, 容易/较易/适中/较难/困难), `【分值】`, `【题型】`, `【认知层级】`.
  A `参考答案` section with `1．B` lines or a 题号/答案 table also works. Formulas (Word equations, MathType) and images move with the question.
- Excel/CSV: one question per row, header row with `题干` and optionally `题型`, `选项A`–`选项D`, `答案`, `解析`, `知识点`, `难度`, `分值`, `认知层级`.
  Only one worksheet is read: the one named `题库`, else the first; the read step says which sheets were skipped. Repeated header rows and
  note rows (`备注：…`, `—— … ——`) are skipped. When the blueprint sets `topics`, questions without a topic are not picked.

## Steps

1. `exampress_read_bank` with `files` (absolute paths). Report the counts by type and points, topics, difficulty bands
   (易 P≥0.7 / 中 / 难 P<0.4) and the problems it lists (untagged questions, questions without points).
2. Turn the user's request into a `blueprint`: `sections` in paper order (`type` as in the bank, `count`, `score` per question
   or `scores` per position), and only what the user asked for of `totalScore`, `difficulty.target` (+ `tolerance`),
   `difficulty.mix` (e.g. `{"易":7,"中":2,"难":1}`), `topics` / `levels` point ranges, `include` / `exclude` ids. Ask only when counts
   or points are unclear.
3. `exampress_build_paper` with `files`, `blueprint`, `title` (and `subtitle`, `subject`, `minutes` if known). It writes
   `<title>-试卷.docx`, `<title>-答案.docx`, `<title>-双向细目表.xlsx` next to the bank and reads them back.
   - If it says the bank cannot meet the blueprint, nothing was written: tell the user each gap exactly as given (how many
     questions or points are missing) and suggest a change. Use `force: true` only after the user agrees to the closest selection.
   - Optional: `seal` (`every` default / `first` / `none`), `pageNumbers` (`column` default: page X of Y per column; `sheet`), `sealFields`, `notes`.
   - The tool already reads the three files back and checks them; its checks are the verification. Don't unzip or re-parse the files,
     render previews, or open Word, WPS or any other app yourself (that pops windows on the user's computer).
4. Report the three paths, the checks (count, total, estimated difficulty, topic points) and any notes (for example questions with
   no answer in the bank). Say the difficulty is an estimate from the bank's tags and the teacher should open the paper in Word or
   WPS and look it over before printing.

## Tagging untagged questions (model round trip)

1. `exampress_prepare_tags` with `file` → up to 20 questions with text, `knownTopics`, the answer format, and `next` for the next batch.
   This is the only step that sends question text to the model; tell the user that if they did not ask for tagging.
2. For each question, decide topic(s) (prefer `knownTopics`), difficulty (0–1 share answering correctly, or 容易/较易/适中/较难/困难)
   and optionally level, and copy a short phrase **verbatim** from that question as `quote`. Skip a question rather than guess.
3. `exampress_apply_tags` with `file`, `tags` and `batchIds` (the ids you were given). Rejected tags come back with the reason
   (quote not found, unknown id, bad difficulty): fix and resend once, or skip. Accepted tags are saved in
   `<bank>.exampress-tags.json`; the bank file itself is not changed. Tell the user these are suggestions to review — the blueprint
   table marks them “模型补标，需复核”.

## Don'ts

- Don't paste the bank or the paper into the chat; don't ask for `includeQuestions` (or run the CLI's `read --questions`) and don't open
  the bank file yourself unless the user wants to see the questions. Never repeat phone numbers, ID numbers or e-mail addresses from the bank.
- Don't promise the paper's real difficulty or that it matches any exam standard.
- Without Pro, reading and tagging banks, selection, the blueprint preview and the checks are free for any size, and papers with up to 10 questions are written in full. `exampress_read_bank` says so when it applies: if the user wants more than 10 questions, tell them before composing.
- Writing the files of a larger paper needs Pro (¥19.9 lifetime (7-day full refund) in mainland China or $5 lifetime (7-day full refund) elsewhere). `exampress_build_paper` then answers `proRequired` with the complete selection and checks but no files: report those, tell the user no files were written, the price and the address from its answer (that page is where they buy or sign in), and stop. Do not split the paper into smaller ones or lay it out another way.
- `exampress_open_page` opens the local page where the user can do the same by hand and download the files.
