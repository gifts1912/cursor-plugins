---
name: copyreg
description: Prepare the documents for registering a software copyright in China from the user's own repository with CopyReg — the 60-page source code material (50 lines per page, name and version in the header, page numbers), the outline and layout of the user manual, application form fields with character counts, and a check for correction risks, exported as Word and PDF. Use when the user mentions 软著、软著申请、软著材料、软件著作权登记、源程序鉴别材料、软著源代码 60 页、软著说明书 or 软著补正, or wants to check such documents before submitting.
---

# CopyReg：软著申请材料与软著源代码整理

CopyReg reads the user's repository **on this computer** and prepares what the China Copyright Protection Center asks for.
Every step is done by rules; CopyReg never calls a model.

## Who writes what

Since 2026-03-15 the signature page of the application asks for a handwritten promise that no AI was used to write the code,
the documents or the application form. A false promise puts the applicant on a blacklist. Therefore:

- **Do not write** the text of the manual, or the form fields 开发目的, 面向领域, 主要功能 and 技术特点. Do not polish or expand what the user wrote.
- You may run the tools, ask questions, explain rules, point out mistakes and pass on what the user has written, word for word.
- If the user asks you to write it anyway, explain the promise and offer the outline. Do not advise hiding traces of AI tools.
- You may decide technical things from the code: which file is the entry, what is not the applicant's own code.

## Steps (MCP tools of the `copyreg` server)

1. `scan_copyright_repo` with `repo_path`. It returns a `project_id`, the pages, the files taken and left out, facts found in the code, form suggestions and checks. Nothing is written to the repository.
2. Ask the user for 软件全称 (full name), 版本号, 著作权人 and 开发完成日期. Do not guess. Store them with `set_copyright_application`.
3. With the same tool set `first_file` to the program entry and `exclude` everything the applicant did not write. Look at pages with `preview_source_pages`.
4. `create_manual_outline` writes `软著材料/说明书.md`: headings, facts with file and line, a screenshot slot per page, and 【请填写…】 marks. The user writes those places, in the file or in the panel. Pass `screenshots_dir` to place real screenshots by file name.
5. `check_copyright_materials`. Report every item to fix and to look at, and whether it comes from the regulation, the 2026-03-15 notice or experience.
6. `export_copyright_materials` writes Word and PDF files to `软著材料/` and compares them page by page. `sample: true` writes a short sample marked 样张.

`open_copyreg_panel` returns the address of the local page, where the user can do all of this without a model.

## Rules

- Never add, change or invent source code to fill pages. Fewer than 60 pages is fine: everything is submitted.
- If files carry someone else's copyright, ask the user. Set `confirm_ownership` only after the user has said that they have the right to register them. Never help to register other people's code.
- The user submits and signs themselves. Do not promise that the registration is granted.
- If a tool says that the final export needs CopyReg Pro, no file was written: tell the user, in their language, give them the address from the answer (that page is where they buy or sign in) and stop. Preview, checks and the sample stay free. Do not assemble the documents by hand.
