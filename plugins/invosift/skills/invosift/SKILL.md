---
name: invosift
description: Check Chinese e-invoices (数电票 XML, OFD, PDF, QR photos) for duplicate claims and fill the company's expense Excel template with InvoSift. Use when the user mentions 发票、报销、重复报销、发票汇总、报销单 or asks to list invoice numbers, dates and amounts from a folder.
---

# InvoSift — 发票查重与报销表

Use the tools of the `invosift` MCP server. Everything is read on this computer; duplicate checks and template filling
do not go through you. InvoSift does **not** verify whether an invoice is genuine (不做真伪查验) — never say it does.

## When to use

- "这些发票有没有重复报销" / "帮我把这个文件夹的发票汇总一下" / "填进公司的报销表"
- A folder or files of invoices: `.xml` (数电票), `.ofd`, `.pdf`, `.png` / `.jpg` (photo or screenshot of the QR code)
- An expense template `.xlsx` the company gave the user

## Steps

1. `scan_invoices` with the folder or files. It returns a `scanId`, every invoice (number, date, amount, tax, total, seller),
   and duplicate groups:
   - `same-invoice` — the same invoice number appears twice (重复报销); one copy is kept (the original file name, not the “(1)” or “副本” copy)
   - `same-file` — the same file was added twice
   - `other-format` — one invoice as XML + PDF + OFD; counted once (XML preferred)
   - `claimed-before` — recorded in the local ledger by an earlier fill (以前报销过)
   - `suspected` — same total, date and seller but different numbers; kept, tell the user to check
2. Only if some invoice lists missing fields or QR conflicts, run the round trip:
   - `get_invoice_text` → numbered lines of the printed invoice, personal data already masked ([姓名1], [手机1]…).
   - Read the lines and answer with `submit_invoice_fields` in exactly this format:
     `[{"id":"F03","field":"total","value":"106.00","quote":"（小写）¥106.00"}]`
     The `quote` must be copied verbatim from one line and must contain the `value`. Skip any field you cannot find —
     never guess or compute a value that is not printed.
   - The plugin checks every quote against the invoice text and the QR code; read the `rejected` reasons and fix or drop
     those answers. Accepted values are marked for human review.
3. With a template: `read_expense_template`, show the user the column mapping if any header is unmapped or ambiguous,
   then `fill_expense_template` (optionally `mapping`, `record: true` and a `batch` name so later scans catch re-claims).
   The output is a new file; the template is never overwritten. Styles, formulas and data validations are kept and the
   result is read back and checked.
4. Without a template: `export_invoice_summary` writes an invoice list plus a "重复与异常" sheet.

## How to report

- Use the numbers and messages the tools return: unique count, total (价税合计) after removing duplicates, each duplicate
  group, invoices that need review, and files that could not be read (scanned images without a QR code, encrypted PDFs).
- Say that InvoSift checked duplicates and amounts, not authenticity; for authenticity the user checks the official
  national VAT invoice verification platform themselves.
- Do not edit, rename or delete the user's invoice files.

Without Pro, reading and the duplicate check are free for any number of invoices, and filling a template or exporting the summary is free
for batches of up to 5 invoices after removing duplicates. `scan_invoices` says how many this batch has: if it is over 5, tell the user before
working on a template. Then `fill_expense_template` and `export_invoice_summary` need Pro (¥19.9 lifetime in mainland China, $5 lifetime
elsewhere, 7-day full refund): nothing is written, and the scan and the column mapping are kept. Give the user the duplicate results, the price
and the address from the answer (that page is where they buy or sign in), and stop. Do not fill it in parts or build the file another way.

The tool already reads its output back and checks it; that check is the verification. Unzipping or re-parsing the output, rendering previews, or opening Word, WPS, Excel, a browser or any other app yourself is not needed, and it pops windows on the user's computer.
