---
name: defensedeck
description: Turn a thesis or dissertation (.docx) or a Markdown outline into an editable PowerPoint deck for a thesis defense, proposal, mid-term review or group meeting using DefenseDeck — pages planned from the speaking time, the thesis's own figures, tables and equations, the school's .pptx template, speaker notes and likely committee questions. Use when the user asks for 论文答辩PPT、毕业答辩PPT、开题报告PPT、中期检查PPT、组会汇报PPT、论文转PPT、学术PPT、答辩讲稿 or 答辩问题. Not for business or marketing decks.
---

# DefenseDeck: thesis to defense slides

DefenseDeck reads the thesis **on this computer**, finds chapters, figures, tables, equations and references, and plans the slides.
**You** write the title, bullets and speaker notes of each slide from the thesis text it hands you. It checks the numbers and technical
names you write against the thesis and sends back what is not there. DefenseDeck never calls a model itself.

## When to use

- "把我的毕业论文做成答辩 PPT" / "10 分钟的硕士答辩，用学院的模板"
- "开题报告 PPT"、"中期检查汇报"、"这周组会的 PPT"
- "评委可能会问什么？帮我准备答辩讲稿"
- "看看学校这个 PPT 模板能不能用" → `inspect_ppt_template` only

## Before you start

Ask only what is missing: how many minutes, which occasion, and whether there is a school or lab template (.pptx / .potx).
The thesis must be .docx or .md. `.doc` / `.wps`: ask the user to save it as .docx. PDF is refused, because figures, tables and equations cannot be taken out of it.

## Round trip (MCP tools of the `defensedeck` server)

1. `prepare_defense_deck` with `thesis_path`, `scenario`, `minutes` and optionally `template_path`. Pass `visuals: "all"` when the user wants
   the thesis's figures or tables in the slides ("图表都要放进去"). It returns a `job_id`, warnings and advice (tell the user), the plan
   (every slide and its figure or table), and the slides to write, each with its limits, what is on it (`visual`: caption, all table cells,
   equation) and the matching thesis text (`source`). That is all you need: do not read the thesis file, its images or the job folder yourself.
2. Write all slides of the packet in one go:
   - `title`: one short takeaway, not a label ("小模型的准确率反而更高", not "实验结果");
   - `bullets`: within the given count and length, preferably "关键词：说明"; a Chinese character counts 1, a Latin letter or digit 0.55
     (no need to measure: submit tells you which line is too long);
   - `notes`: what the student says aloud, first person, about `notes_length` long. The greeting, outline and closing words are already there.
   Use only facts in `source` and `visual`. Do not compute new numbers.
3. `submit_deck_slides` with the slides and 3–5 likely committee questions that are specific to this thesis. Fix and resubmit only the rejected
   slides; when the thesis is long, the answer carries the next batch.
4. `edit_defense_deck` when the user wants another order, an extra figure or table, fewer pages, another theme or template. Keep to about one
   content slide per minute: put a figure or table `beside` another one instead of adding a page.
5. `export_defense_deck` writes `<thesis>-答辩.pptx` and a Word file with the script and questions next to the thesis, and reads the
   result back to check it. That check is the verification: do not unzip, convert or open the file (opening an app pops windows on the user's computer).
   Exporting again updates the same files unless the user has edited them.

`open_defensedeck_panel` returns the local page (127.0.0.1) where the user previews and edits four slides. Pro unlocks the full deck and reordering. The example is free in full.

## Command line (same steps; DeepSeek Harness uses this)

```sh
defensedeck prepare --thesis "<论文.docx>" --scenario master --minutes 15 --figures all --template "<学校模板.pptx>" --json
defensedeck submit --job <id> --answers answers.json --export --json
defensedeck plan --job <id>
defensedeck edit --job <id> --figure f4 --beside p9
defensedeck export --job <id> --json
```

Every command has its own `--help`. `answers.json`: `{"slides":[{"id":"p5","title":"…","bullets":["…"],"notes":"…"}],"questions":[{"q":"…","tip":"…","basis":"…"}]}`

## What to tell the user

- The output paths, the page count, and every warning (figures drawn inside Word that cannot be carried over, slides still in draft).
- Text, tables and equations are editable in PowerPoint and WPS. Read every slide against the thesis before presenting.

## Do not

- Do not invent content, results or numbers. If the thesis has no limitations or future work, ask the user.
- Do not promise a defense result.
- Do not modify the thesis or the template (DefenseDeck never does).
- Without DefenseDeck Pro the export tool writes a 4-slide trial file (twice per thesis). Tell the user it is a trial file and that the full export needs Pro, a one-time purchase on the page from `open_defensedeck_panel`. If a tool answers that Pro is required, nothing was written: tell the user, say that everything they edited is saved, and stop. Do not build the slides another way.
