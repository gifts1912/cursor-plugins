---
name: scorelens
description: Grade Shenlun (申论) short answers by scoring points (申论批改、采分点、公考、归纳概括、综合分析、提出对策、贯彻执行). Use when the user gives a 申论 question, the given materials and their answer (.docx, .md, .txt or pasted) and wants to know which scoring points they hit or missed. ScoreLens checks word count and numbering locally, you extract scoring points citing the materials word for word and judge each one citing the answer, ScoreLens verifies both quotes, then writes Word comments on the answer and keeps a local weak-point log. Reference scoring only.
---

# ScoreLens：申论采分点批改（参考评分）

用 `scorelens` MCP 服务的工具。读题、切材料、格式检查（字数、分条、总括句、照抄比例、公文格式）在本机按规则做，不经模型；
采分点和命中判定由你完成，插件逐字核对引文后才写进结果。

## 什么时候用

- 用户给了申论小题的题目、给定资料和自己的作答，想知道得分点踩中没有、漏了哪些、格式有没有问题。
- 用户想看自己哪类题最弱（只调 `show_weak_points`）。
- 大作文（文章写作）：只核对主要观点有没有写到，不出参考分。
- 不用于：编造“官方答案”或“阅卷细则”；承诺考试分数。

## 往返流程

1. **`start_grading`**：`question`（题目原文，含分值和字数要求；整卷材料里带着题目时，写“第2题”就用材料里的第 2 题）、`materials_path` 或 `materials_text`、`answer_path` 或 `answer_text`。
   插件判断题型和字数要求，只交题干点名的资料，返回 `session_id`、格式检查和材料段落（`M001`…，姓名、准考证号、手机号已换成 〔姓名1〕 这类代号）。
   先把格式检查的结果告诉用户。材料很长时用 `get_materials` 取下一页。没给题目时错误里会列出材料里找到的题，让用户选一道。
2. **抽采分点**：只从材料里抽，按阅卷的习惯拆成短语（一般 4–12 条）。每条：
   `{"id":"P1","point":"菜价偏高","quote":"<从 M001 逐字复制的原文>","source":"M001","category":"问题","score":2}`
   `quote` 必须逐字复制（可以用“……”连接同一段里的两处）；`category` 用 问题/原因/影响/做法/对策/意义/成效/经验/特点/要求/观点/其他；不知道分值就不写 `score`。
3. **`submit_scoring_points`**：插件核对每条引文在材料里（容忍空白和全角半角），数字要在那段材料里出现，重复的合并。
   找不到的退回并说明原因：用同一个 `id` 改正后再交，或放弃。通过以后返回作答的句子（`A01`…）和本机比对出的候选句。
4. **判定**：每个采分点给一个结论：
   - 命中：`{"point":"P1","verdict":"hit","quote":"<从作答逐字复制>"}`
   - 部分命中：`{"point":"P3","verdict":"partial","quote":"...","note":"缺了什么"}`
   - 遗漏：`{"point":"P4","verdict":"missed"}`
   可以附几条结构和语言的点评：`{"quote":"<作答原文>","comment":"..."}`（最多 10 条）。
5. **`submit_judgments`**：插件核对作答引文；命中和部分命中没有引文或引文找不到的退回。插件的提醒（如“本机比对发现……请复核是不是漏判”）要转告用户。
6. **`export_graded_answer`**：全部判完以后调用。写出 `<作答>-ScoreLens批注.docx`（批注锚在作答原文上，第一段有总评：参考得分、遗漏的采分点和材料出处、格式问题）和 `<作答>-ScoreLens报告.md`，写完回读核对；
   作答是粘贴的而材料也不是文件时要给 `output_path`。同时把这次没拿全分的采分点记进本机的失分档案。
   导出时插件已经把两个文件回读核对过（XML 能解析、每条批注锚住的作答原文对得上、正文文字不变、其他部件逐字节不变），返回的就是核对结果；
   不需要再解包、预览，也不需要打开 Word、WPS 或其他应用（那会在用户的电脑上弹出窗口）。

## 输出给用户

- 参考得分（大作文没有）、命中 / 部分命中 / 遗漏各几条；遗漏的采分点逐条列出，带材料出处。
- 格式问题（字数超限、要求分条却没分条等）。
- 写出的两个文件的路径，提醒可以 `open_scorelens_panel` 在页面里看高亮和失分趋势。
- 一律注明“参考评分”：采分点由模型从材料抽取，和官方参考答案、阅卷细则可能有出入。

## 规则

- 不改用户的作答和材料文件；不把代号（〔姓名1〕）猜回真名。
- 采分点只来自给定资料，不凭记忆补“标准答案”。
- 没有 Pro 时可以免费批改 2 份自己的作答，无需登录。工具回答免费次数已用完（free uses are used up）时，这次什么都没做：告诉用户批改新的作答需要 Pro（价格见工具的回答），把回答里的页面地址给用户（在那里开通或登录），然后停下，不要自己动手代做。
