---
description: Resume work interrupted in another AI tool with WarmPass · 用 WarmPass 接力其他 AI 工具里中断的工作
---

Resume the work the user was doing in another coding agent on this project, following the `warmpass` skill:

1. Call `warmpass_peek` with `repoPath` set to the absolute path of the current workspace and `excludeHost` set to `"cursor"`, so your own session is not picked.
2. If it lists two or more recent sessions on different topics and the user gave no hint which one, show them as a short numbered list (host, time ago, `#<8-char-id>`, title) and ask which one to continue. Otherwise go on with the most relevant one.
3. Call `warmpass_pull` with the same `repoPath` and `excludeHost`, plus the chosen `sessionId` (or `preferredHost` if the user named the agent to continue from, and `focus` if they stated a new goal).
4. Continue from the returned `<warmpass_handoff>`: keep `<decisions_locked>`, never repeat `<dead_ends_do_not_repeat>`, look only at the files in `<workspace>`, and start at `<next_action>`. If the user's request conflicts with the capsule, follow the user.

Tell the user in one sentence which session you picked up and what you will do first. Do not paste the capsule into the chat. `warmpass_peek` and the first `warmpass_pull` handoff are free. If `warmpass_pull` says WarmPass needs Pro, tell the user that, with the price it states (a one-time purchase), and stop.
