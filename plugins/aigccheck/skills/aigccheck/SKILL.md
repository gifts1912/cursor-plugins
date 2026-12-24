---
name: aigccheck
description: Self-check a Chinese thesis or paper for AI traces and rework the risky paragraphs (论文AI率自查、AIGC自查、AI率检测、论文改写、论文润色). Use when the user wants to know how AI-written a paper (.docx, .md, .txt or pasted text) looks before submitting it, which paragraphs are risky and why, or wants those paragraphs rewritten without losing citations, data and terms. AigcCheck scores every paragraph locally, you rewrite the risky ones, AigcCheck checks and scores them again, and exports Word with its formatting kept plus a self-check report. It is a local estimate, not the result of CNKI or any detection service.
---

# AigcCheck：论文 AI 痕迹自查与改写

用 `aigccheck` MCP 服务的工具。估算在本机进行，不经模型，论文内容不外传；改写由你完成，插件核对后才写进论文。

## 什么时候用

- 用户说“论文 AI 率高不高”“交稿前自查一下”“哪几段像 AI 写的”“帮我改改论文里 AI 味重的段落”，给了中文论文文件或一段论文文字。
- 用户只想知道结果时，做完第 1 步就停，不要主动改。
- 不用于：公众号、文案一类非学术文字；查重；代写。

## 往返流程

1. **`check_paper`**：`{ "path": "<绝对路径>" }` 或 `{ "text": "..." }`，可加 `keep_terms`（必须原样保留的术语；论文自己的“关键词”会自动加上）。
   返回 `job_id`、高风险段落占正文的比例、要看的段落和原因。先把这些告诉用户，并说明两点：这是本机估算，**不是**知网、维普、格子达等平台的结果；标高可能误标，标低也不等于没问题。
2. **`get_paragraphs`**：`{ "job_id": "..." }` 取高风险段落，每批 4 段。每项有：`id`、`where`、`risk`、`text`（整段）、`reasons`（原因、命中的词、怎么改）、
   `must_keep`（必须原样保留的内容）。`level: "mid"` 连中风险一起取；`ids` 只取指定的段落。
3. **改写**：每段给一个对象 `{"id":"P001","rewrite":"改写后的整段","note":"给作者的一句话"}`；不改就 `{"id":"P001","skip":true,"note":"原因"}`。要求：
   - 针对 `reasons` 改：直接说做了什么、发现了什么、主张什么；去掉“随着……的发展”“本研究旨在”“综上所述”“为……提供参考”这类没有信息的框架。只换同义词没有用，要改句子的组织。
   - 主要的多说，次要的一笔带过；不要用“首先、其次、最后”排成等长的几条。
   - 仍然是论文的语体，平实准确，不口语化、不抒情。
   - **不添原文没有的事实、数据、案例、观点和文献**，结论的强弱和否定的意思不变。原段本来就空，就如实写短，用 `note` 告诉作者该补什么（样本、年份、数据、案例、文献）。
   - `must_keep` 每一项照抄：引用标号 `[1]`、`〔公式1〕`、`〔图1〕`、`〔姓名1〕` 个数和先后都不变；数字、图 2-1 / 表 3-2、引语、外文词不变；术语不换同义词。
   - 一段还是一段：不换行，不加标题、列表、Markdown 和说明。长度是原文的 0.6–1.4 倍。
4. **`submit_rewrites`**：`{ "job_id": "...", "rewrites": [ ... ] }`。插件逐项核对并重新估算；丢了东西，或者风险没有明显下降，就退回并说明原因。
   照原因再改；同一段退回两次就 `skip`，在 `note` 里告诉作者要补什么。
   重复 2–4，直到没有要改的段落，或免费的段数用完。
5. **`export_paper`**：在原文件旁边生成 `<原名>-改后.docx`（格式、公式、引用标号、表格、页眉页脚不动）和 `<原名>-改后(修订).docx`（每处改动是修订，可逐条接受或拒绝）；.md / .txt 生成改后的副本。原文件不会被覆盖。
   写出的文件已经重新读回核对过，不需要再解包、预览，也不要打开 Word、WPS 来看。
6. **`export_report`**：写一份网页版自查报告（浏览器里可打印成 PDF）。

`open_aigccheck_panel` 打开本机页面：用户能看到全文的风险分布和原因，逐段对照改写，采用、自己改或不用，再下载。

## 免费和 Pro

检查、逐段原因和自查报告不限次、免费。没有 Pro 时一共能改 3 段自己的论文（被退回的、保留原文的不算），导出改后的论文要 Pro。
返回里有 `Free plan` 时先看清还能改几段：只交这么多，挑风险最高的，并把额度和价格告诉用户。

## 输出给用户

- 每段给出改前、改后的风险和主要改了什么；把 `warnings` 和 `note` 里要作者核对、补充的内容列出来。
- 最后给出文件路径，提醒用户通读一遍；是否需要声明使用了 AI，按学校规定办。

## 禁止

- 不要说“能过知网”“保证降到多少”，也不要把这里的分数说成任何平台的检测率。
- 不要用错别字、看不见的字符、形近字母、乱换标点这类办法骗分数，插件会退回。
- 不要替作者编数据、编访谈、编文献，也不要加“笔者认为”之类原文没有的判断。
- 不要自己打开、解包或打印原稿：插件给的段落已经够用，里面的姓名、手机号等已换成代号。
- 不要删掉“本文由 AI 辅助生成”这类标识。
- 工具说需要 Pro 时，把回答里的原因、价格和地址告诉用户，然后停下，不要绕过。
