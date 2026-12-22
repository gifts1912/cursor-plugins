---
name: sheetforge
description: Profile CSV, TSV, JSONL, Markdown tables, and .xlsx workbooks (<800 tokens), run deterministic data-wrangling recipes with Invariant Audit Ledger (catching N:M join fan-out & sum conservation drift), and export .xlsx with live Excel formulas or crisp SVG BI charts.
---

# Excel Data Cleaning & Pivot · SheetForge

Use SheetForge's local MCP tools whenever the user asks to clean, profile, join, pivot, chart, or export spreadsheet/tabular data without leaking raw PII rows or hallucinating statistics.

## Workflow

1. **Profile First (`sheetforge_profile`)**: Inspect schema types, null rates, cardinality, `p25`/`median`/`p75`/IQR outliers, and PII-masked histograms in <800 tokens instead of pasting raw CSV/Excel rows into chat.
2. **Pre-Flight Join Audit (`sheetforge_audit_join`)**: Before joining two tables, check key cardinality (`1:1`, `1:N`, `N:1`, `N:M`), duplicate offender keys, null-key loss, and numeric sum conservation drift.
3. **Run Deterministic Recipe (`sheetforge_run_recipe`)**: Chain the steps below, verifying the Invariant Audit Ledger reports zero critical fan-out or sum drift alerts, and optionally render a `bar`/`line`/`scatter`/`pareto` SVG chart.
   Step fields (`?` = optional):
   - `{"op":"trim","columns"?,"collapseSpaces"?}`
   - `{"op":"castNumber","columns":[…],"stripCurrency"?,"onInvalid"?:"null"|"zero"|"keep"}`
   - `{"op":"castDate","columns":[…],"dayFirst"?,"onInvalid"?:"null"|"keep"}` (writes `YYYY-MM-DD`)
   - `{"op":"fillNull","column","value"}` (a value, or `"mean"`, `"median"`, `"mode"`, `"ffill"` to copy the value above)
   - `{"op":"filter","column","operator":"eq"|"neq"|"gt"|"gte"|"lt"|"lte"|"contains"|"notEmpty"|"isEmpty","value"?}`
   - `{"op":"dedupe","columns"?,"keep"?:"first"|"last"}`
   - `{"op":"derive","targetColumn","expression":"round(qty * price, 2)"}` (`[unit price]` for names with spaces; comparisons, `and`/`or`; functions: `round floor ceil abs min max if coalesce concat upper lower trim left right mid len replace contains date year month day quarter yearmonth datediff number isblank not`)
   - `{"op":"select","columns":[…]}` and `{"op":"rename","columns":{"old":"new"}}`
   - `{"op":"join","rightFilePath"|"rightContent"|"rightBase64","leftKey","rightKey","how"?:"left"|"inner","rightFormat"?,"selectRight"?,"prefix"?}`
   - `{"op":"groupPivot","groupBy":[…],"pivotBy"?,"metrics":[{"column","agg":"sum"|"avg"|"median"|"count"|"countDistinct"|"min"|"max","as"?}]}`
   - `{"op":"sort","by":[{"column","dir"?:"asc"|"desc"}]}`
   Pass `outputPath` to save the whole result; an `.xlsx` carries the audit ledger as a second worksheet.
4. **Export (`sheetforge_export`)**: Write authentic `.xlsx` workbooks (preserving `<f>SUM(B2:B10)</f>` Excel formulas alongside cached values), CSV, TSV, JSONL, Markdown tables, or SVG charts. For formulas pass `"formulas":[{"row":4,"column":"cost","formula":"SUM(B2:B4)"}]`: `row` counts data rows from 1 and must exist, `column` is the header name.
5. **Visual Review (`sheetforge_open`)**: Start the local `127.0.0.1` Studio for interactive data grid, ledger, and chart inspection.

Profiling, join audits and recipes with their ledger are free for tables of any size, without sign-in. Exporting up to 200 rows is free; more needs SheetForge Pro, and slices of one larger table add up. When a result is larger than that, the tools say so: tell the user before preparing the export. If an export is refused or a recipe answers `NOT SAVED`, no file was written, but the ledger is still valid: tell the user, in their language, the reason and the price it states, pass on the URL if one was returned (that page is where they buy or sign in), and stop. Do not split the table or write the file yourself instead.
