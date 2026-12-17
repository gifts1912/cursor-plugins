---
name: domcraft
description: "Use when the user asks to check, review, polish or fix how a web page or component looks or reads: AI-generated look (去 AI 味), text contrast (对比度), design consistency (设计规范), readability. Audit frontend HTML/JSX/Vue/CSS with 72 anti-AI-slop & WCAG contrast rules, locate DOM nodes to exact file:line:col, generate DESIGN.md from 10 commercial presets, and compile <domcraft_patch> diffs locally."
---

# AI Slop UI Linter & WCAG Contrast · DomCraft

Use DomCraft whenever the user wants to polish AI-generated UI, eliminate AI slop, verify WCAG AA contrast, enforce a commercial design system (`DESIGN.md`), or locate/edit exact DOM elements in source files.

## Available MCP Tools (`domcraft`)

1. **`domcraft_audit`**: Check UI source and get a 0–100 UI Craft Score with `file:line:col` findings. 72 rules: 57 read the source (AI-slop looks and copy, WCAG contrast, typography, accessibility, broken images and layout), 4 compare the code with `DESIGN.md` when the project has one, and 11 check the rendered page. When a dev server is running, pass its address as `url` (for example `http://localhost:3000`) so the page rules run too; they use the Chrome or Edge already on the machine, headless. Rules that did not run are listed in `notChecked`; do not report them as passed. `info` findings are prompts to look, not errors: leave them when the design intends them, and add a `domcraft-ignore RULE_ID` comment if the user agrees.
2. **`domcraft_locate_element`**: Map a CSS selector (`.hero-cta`, `#submit`, `[role=button]`) or visible text query to exact `file:line:col` coordinates and matched CSS rules.
3. **`domcraft_generate_design_md`**: Extract repository CSS/Tailwind tokens and apply one of 10 commercial design systems (`linear-dark`, `stripe-clean`, `vercel-geist`, `apple-hig`, `notion-warm`, `github-primer`, `supabase-emerald`, `raycast-obsidian`, `figma-canvas`, `editorial-serif`) to emit `DESIGN.md` and `:root` variables.
4. **`domcraft_compile_patch`**: Compile visual style, contrast, or design-token adjustments into an exact `<domcraft_patch>` diff mapped to `file:line`.
5. **`domcraft_open`**: Launch or reuse the local DomCraft Visual Studio UI on `127.0.0.1` and return its URL.

## Pro Gate Rule

`domcraft_audit` and `domcraft_open` work without an account. If any gated DomCraft tool answers that it needs Pro or that the current account does not include it, stop, relay that message verbatim, and do not bypass it with manual scripts.
