---
name: payslice
description: Split a payroll workbook (.xlsx, 工资表/工资总表) into one password-protected payslip per employee (工资条拆分、一人一表、工资表加密), keeping the header formatting and merged cells, with one email draft (.eml) per person and a headcount and totals check. Use when the user wants to make, split, encrypt or email payslips. Salary data stays on the computer and is never shown to the model.
---

# PaySlice — payroll sheet → per-employee encrypted payslips

Use the tools of the `payslice` MCP server. Everything runs on the user's computer. The tools never return names,
ID numbers or amounts — keep it that way: do not open, print or summarize the payroll file or the payslips yourself.

## Round trip (always in this order)

1. **`preview_payroll`** with the path of the workbook (and `sheet` if it has several).
   It returns only the structure: suggested `headerRowsText` (for example `1-3` = title row + two-level header),
   column labels with roles (`name`, `email`, `id`, `employeeNo`, `[amount]`), employee count, total row, skipped rows,
   warnings (formulas without saved values, hidden rows, ID numbers stored as numbers…).
   Columns marked `[not in payslips]` are hidden in the sheet or sit beside the table: they are left out of every payslip. Tell the user.
   No real file yet? `create_sample_payroll` writes a fictional one.
2. **Ask the user to confirm**, in one short message: the header rows, the employee count, the name and email columns,
   and which password rule to use (recommend `random`; use `id-last6` when they asked for 身份证号后六位).
   If the user already said to go ahead without asking (e.g. “表头你自己认，人数对得上就直接做”), skip this and use the
   suggested header rows. Offer `open_payslice` (with `path`) if they want to see the real
   values in the local page. If they correct something, call `preview_payroll` again with `headerRows` / `nameColumn`.
   Column names you pass must be **copied exactly** from the preview's column list — PaySlice rejects any label that is not
   literally in the header and lists the real ones.
3. **`split_payroll`** with `headerRows` = the confirmed range, `password`, and a new `outDir`.
   Password rules: `random` (one random password per person, written to a separate list outside `outDir`),
   `id-last6`, `last:<column label>:<n>`, `column:<column label>`, `none`. Optional: `period` (e.g. `2026年11月`),
   `subject` / `body` templates with `{姓名}` `{月份}` `{密码提示}`, `from`,
   `language: "en"` for English file names and email text.
4. **Report** what came back: number of payslips and drafts, whether all checks passed, where the folder and the
   password list are. The per-column totals are in `核对结果.txt` in the output folder; point the user to it.
   Before answering, `split_payroll` has already decrypted and re-opened every payslip and compared it cell by cell
   with the sheet, so the result needs no unzipping, previewing or opening in Excel, WPS, Quick Look or any other app
   (that would also pop windows on the user's computer and put salary data in the chat).

## Output format

```
已拆分：<n> 份工资条，<m> 封邮件草稿（未发送） → <outDir>
核对：人数 <n> = <n>，<k> 个金额列合计一致（明细见 核对结果.txt）
密码：<rule>；随机密码清单在 <passwordFile>，请通过其他渠道单独发送
请先抽查几份再发出（结果供参考，需人工复核）。
```

## When a tool refuses

- Unknown column label → use one exactly as listed by `preview_payroll`.
- “核对没通过，没有输出任何文件” → nothing was written. Relay the reasons (headcount, totals, a formula without a saved
  value — the user must open and save the sheet in Excel/WPS once). Use `ignoreTotalRow` only if the user says the total
  row is not a plain sum.
- The sheet itself has an open password → never ask for it in the chat: the user opens the PaySlice page (`open_payslice`),
  chooses the sheet and types the password there.
- Output folder not empty → ask for a new folder.
- Without Pro, reading and checking a whole sheet is free and unlimited, and payslips are free for the first 3 employees of a sheet
  (all of them when the sheet has 3 or fewer). `preview_payroll` says so when it applies: tell the user in step 2, before splitting.
  Making payslips for more than 3 employees needs Pro (¥19.9 lifetime (7-day full refund) in mainland China or $5 lifetime (7-day full refund) elsewhere).
  When `split_payroll` answers that, nothing was written: give the user the price and the address in the answer and stop until they choose.
  Call it again with `firstThreeOnly: true` only if they choose the free first 3, and then say how many employees have no payslip.
  Never cut the sheet into smaller files to get around it.

## Never

- Never send email or claim the payslips were sent: PaySlice only writes `.eml` drafts.
- Never print or repeat passwords, and never suggest sending the password list together with the payslips.
- Never state the password rule inside the email body.
- Never guess header rows without the user's confirmation (or their explicit go-ahead to use the suggested ones).
- Never build payslips, encryption or `.eml` drafts yourself: `split_payroll` does all of it in one call.
