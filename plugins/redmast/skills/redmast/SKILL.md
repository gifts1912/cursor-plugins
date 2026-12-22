---
name: redmast
description: 公文排版与公文格式检查（GB/T 9704-2012 党政机关公文格式）。Use when the user wants to turn a draft (.md, .txt or Word .docx) into a red-header official document (红头文件、通知、请示、报告、函) with masthead, document number (发文字号), imprint (版记) and 「— 1 —」 page numbers, or wants an existing .docx checked against GB/T 9704 and a list of what does not comply. Also for saving an organization's red-header template and checking whether 仿宋_GB2312 / 方正小标宋 fonts are installed.
---

# RedMast：公文排版与公文格式检查

RedMast 的 MCP 服务名是 `redmast`。它在本机解析草稿、生成 docx、回读校验；排版和检查这两步不经过模型。
你（模型）只负责两件事：确认规则拿不准的段落是什么角色，以及把用户给的发文要素原样传进去。

## 什么时候用

- “把这份通知排成红头文件 / 国标公文格式”“帮我套公文格式”“生成发文字号、版记、页码” → 排版流程。
- “检查这个 Word 公文格式对不对”“哪些地方不符合 GB/T 9704” → `check_gongwen`。
- “以后都用我们单位的版头” → `save_unit_template`。
- “为什么字体不对 / 没有仿宋_GB2312” → `check_gongwen_fonts`。

## 排版流程（往返）

1. 调 `analyze_gongwen_draft`，传 `draftPath`（.md/.txt/.docx）或 `draftText`。它返回每段的序号、角色和**打码后的开头片段**（手机号、身份证号、邮箱已替换），不返回全文。
2. 看标了“需确认”（`needsReview`）的段落，按片段判断角色。可用的角色：`title` 标题、`recipient` 主送机关、`body` 正文、`h1` “一、”、`h2` “（一）”、`h3` “1.”、`h4` “（1）”、`attachmentNote` 附件说明、`signature` 发文机关署名、`date` 成文日期、`note` 附注、`attachmentLabel` 附件标记（“附件1”）、`attachmentTitle` 附件标题（或随文印发的文件标题）、`cc` 抄送、`printLine` 印发机关和日期、`issuerMark`、`docNumber`、`ignore`（不排入）。
3. 调 `format_gongwen`：
   - `elements`：用户告诉你的发文机关标志、发文字号、签发人、主送机关、署名、成文日期、抄送、印发机关等。**只填用户给的或草稿里有的，不要编造。** 是否盖章用 `sealed`。
     联合行文：`issuerMark` 和 `signature` 一行一个机关（主办机关在前），`signer` 里几个姓名用顿号隔开。长标题会自动按词意回行，用户要自己定时在 `title` 里换行。
   - `roles`：你的判断，格式 `[{ "index": 3, "role": "title", "quote": "关于开展…的通知" }]`。`quote` 必须是那一段片段里**逐字照抄**的至少 4 个字。
   - 有单位模板时传 `template`，发文序号传 `docSeq: { seq: 7 }`。
4. 插件逐字核对 `quote`，对不上的判断不采用，在回复的“未采用的角色判断”里列出。被退回时：重新看片段，抄准原文再调一次；仍拿不准就问用户，不要猜。
5. 把回复里的结果告诉用户：生成的文件路径、自动规范化了什么（如“[2026]第07号 → 〔2026〕7号”）、仍不符合的项目、需要在 Word / WPS 里人工核对的项目。

## 检查已有文件

调 `check_gongwen`，传 `path`。清单按条款号列出“符合 / 不符合 / 提醒 / 需人工核对”。如果清单里认错了段落（例如把标题当成正文），用结果里的段落序号和原文引用传 `roles` 再查一次。
要修：用这个文件作为 `draftPath` 调 `format_gongwen`，会生成一份新文件并给出“修复前后对照”；原文件不会被改。

## 输出给用户时

- 结论写成“参考结果，需人工复核”，不要说“保证合规”“一定不会被退稿”。
- 标“需人工核对”的项目（发文机关标志 35mm 位置、版记是否落在偶数页等）提醒用户在 Word / WPS 里打开看。
- 字体只写名字不附带：用户电脑没装方正小标宋、仿宋_GB2312 时，建议跑 `check_gongwen_fonts`，或用 `fontPreset: "windows"`。

## 不要做

- 不要自己改写、润色、扩写公文内容；RedMast 只排版，不代写。
- 不要生成或描述印章图片；盖章的公文只留位置。
- 不要把整份草稿贴进回复。
- 认要素、检查和排版报告免费、不限次，无需登录；写出排好的 .docx 要 Pro（¥19.9 终身买断，海外 $5，7 天无理由退款）。没有 Pro 时 `format_gongwen` 照样排完并给出完整报告，但没有文件：把排版结果、没有生成文件、价格和地址告诉用户（在那个页面扫码开通，已开通的登录即可），然后停下，不要绕过，也不要自己动手生成 docx。开通后用同样的参数再调一次就会写出文件。

工具写出文件后已经回读核对过，核对结果就是验证。不需要自己解包、重新解析、渲染预览，也不需要打开 Word、WPS 或其他应用：那会在用户电脑上弹出窗口。
