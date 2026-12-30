# AI Chat History & Session Handoff · WarmPass

> **AI chat history and session handoff for coding agents: resume session context in your next agent without pasting transcripts — a local capsule under `1,500 tokens`.**

[![gifts1912/ai-chat-history-resume-session-handoff-claude-code-codex-cursor-warmpass MCP server](https://glama.ai/mcp/servers/gifts1912/WarmPass/badges/score.svg)](https://glama.ai/mcp/servers/gifts1912/WarmPass)

![AI Chat History & Session Handoff · WarmPass — Switch from Antigravity to Claude Code in 2 Steps](https://www.zhiyuanv.com/gifs/demo-warmpass-en.gif)

## The problem it solves

You are in the middle of a task and have to change agents: a `429` rate limit, a used-up quota, or a model that is simply better at the next step. The new agent knows nothing about the last hour of work. From there it goes one of two ways:

- **It starts cold.** It reads the repository again, asks what you already answered, and tries the things the previous agent already found do not work.
- **You paste the old conversation.** A session log is often hundreds of thousands of tokens' worth of text. It fills the context window, costs a first turn's worth of quota, and most of it is tool output the new agent does not need.

WarmPass reads the previous agent's session log on your computer (read-only) and hands the new agent a capsule of what matters: the current goal, the decisions already made, the approaches that failed and why, the uncommitted files, and the next step.

## What you save

- **Tokens.** The capsule is capped at 1,500 tokens whatever the size of the session; on our own sessions it came to 475–619. The review page shows the estimate for each handoff, next to the size of the log it replaces.
- **Repeated dead ends.** Failed commands and ruled-out approaches travel with the capsule, so the new agent does not spend turns rediscovering them.
- **Your first ten minutes.** No re-explaining the task, no re-reading the repository.
- **Nothing leaves your computer.** Logs are parsed and distilled locally; secrets are redacted before the capsule is formed. There is no server-side model call to pay for.

Works across **Cursor**, **Claude Code**, **Codex**, **DeepSeek Harness (`dsh`)**, **VS Code**, and **Google Antigravity**, in any direction.

## Install

### DeepSeek Harness (`dsh`)

```bash
dsh plugin --profile web add dsh-warmpass
```

Or add the Zhiyuan Vision official plugin index (`https://zhiyuanv.com/dsh-index.json`) in DeepSeek Harness settings.

### Claude Code / Codex / Cursor / Antigravity (CLI + MCP)

```bash
npx -y warmpass-mcp@latest install --hosts claude-code
npx -y warmpass-mcp@latest install --hosts codex
npx -y warmpass-mcp@latest install --hosts cursor
npx -y warmpass-mcp@latest install --hosts antigravity
```

Or run the MCP server directly:

```json
{
  "mcpServers": {
    "warmpass": {
      "command": "npx",
      "args": ["-y", "warmpass-mcp@latest", "mcp"]
    }
  }
}
```

### VS Code / Cursor / Windsurf / TRAE

Install **AI Chat History & Session Handoff · WarmPass** (`inkmap.warmpass-vscode`) from the [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=inkmap.warmpass-vscode) or [Open VSX](https://open-vsx.org/extension/inkmap/warmpass-vscode) (in **TRAE**, you can also install `warmpass-<version>.vsix` from [GitHub Releases](https://github.com/gifts1912/ai-chat-history-resume-session-handoff-claude-code-codex-cursor-warmpass/releases/latest) via **Extensions → Install from VSIX** or add the MCP config above in TRAE MCP Settings).

### ChatGPT & OpenAI Codex (Universal Agent Plugin & GitHub Marketplace)

- **ChatGPT Web & Desktop (`chatgpt.com/plugins`)**: Download [`warmpass-chatgpt-plugin.zip`](https://github.com/gifts1912/ai-chat-history-resume-session-handoff-claude-code-codex-cursor-warmpass/releases/latest/download/warmpass-chatgpt-plugin.zip), open `https://chatgpt.com/plugins`, and click **Add → Upload plugin archive**.
- **Codex CLI & Enterprise GitHub Marketplace**:

```bash
codex plugin marketplace add gifts1912/ai-chat-history-resume-session-handoff-claude-code-codex-cursor-warmpass
```

## Example: Pick & Resume Across Parallel Chats in 2 Steps

Running multiple AI conversations in the same repository (e.g., building Feature A in one window while debugging Module B in another)? Use the **2-step Pick-and-Resume** flow in your new agent chat so sessions never mix up:

**Step 1 — Ask to list parallel sessions:**

```text
Use WarmPass to list recent parallel sessions in this repository
```

Your agent replies with scannable numbered cards (no 36-char UUIDs needed):

> **1. [antigravity]** (`2m ago` · `#899cb2c9`) — Implement WarmPass 6-host handoff & gates · _`products/warmpass/src/engine.ts`_  
> **2. [cursor]** (`1m ago` · `#9827e4d4`) — Check BothPage release parity scripts · _`products/bothpage/scripts/parity-checks.mjs`_  
> _Reply `"Continue session #1: <your next goal>"` to pull that exact session's capsule._

**Step 2 — Pick by number or `#shortId` and continue:**

```text
Continue session #1 (#899cb2c9): audit edge-case bugs and make it release-ready
```

WarmPass pulls that exact `sessionId` with your new `focus`, distilling locked decisions, dead ends, and scoped dirty files into a capsule under 1,500 tokens, locally. (You can also switch parallel sessions visually from the **Session source** dropdown in the 3-second review panel.)

## Features

- **Pull-Based 6-Host Rescue**: Reads local session logs read-only across Cursor, Claude Code, Codex, `dsh`, VS Code, and Antigravity — even after a `429` rate limit or freeze.
- **Anchored Multi-Hop Compaction**: Preserves locked architectural constraints, prior dead ends, and ML baselines across consecutive agent switches (`Claude Code → Cursor → dsh`).
- **Goal-Directed Focus & Editable Drafts**: Pass an optional `--focus` objective and fine-tune `<next_action>` in the 3-second review panel with live token-savings telemetry.
- **ML Negative-Metric Guard**: Automatically flags metric regressions and `NaN`/`Inf` divergence alongside failed commands so the next agent never repeats dead ends.
- **100% Local & Private**: Code, diffs, and transcripts never leave your machine. Secret values are scrubbed automatically before forming the capsule.
- **Free previews and a free first handoff, then one-time lifetime Pro**: listing and previewing sessions is always free. Pulling a session in one repository is one handoff (again within two hours is the same one); the first needs no payment and no sign-in. From the second on, Pro is ¥19.9 lifetime in mainland China (WeChat Pay) or $5 lifetime elsewhere (card), with no recurring subscription.

## Links

- Homepage: https://zhiyuanv.com/warmpass.html
- Pricing & All Products: https://zhiyuanv.com/software.html#warmpass
- Issues & Support: https://github.com/gifts1912/ai-chat-history-resume-session-handoff-claude-code-codex-cursor-warmpass/issues
- Privacy Policy: https://zhiyuanv.com/software.html#warmpass-privacy

## Companion Local-First Tools

- [**NoteHandoff**](https://zhiyuanv.com/notehandoff.html?from=warmpass_readme) — Local AI notes, memo & second brain: save session conclusions from Cursor, Claude Code & Codex into one SQLite/Markdown vault and ask with verbatim date-verified citations.
- [**ClaimDiff**](https://zhiyuanv.com/claimdiff.html?from=warmpass_readme) — Verify AI coding claims against real `git diff` hunks before merging.
- [**Inkmap**](https://zhiyuanv.com/inkmap.html?from=warmpass_readme) — Interactive two-way Markdown mind map (`Markmap`) & Mermaid flowchart editor.

<!-- related-plugins:start (generated by scripts/sync-related-plugins.mjs; edit scripts/related-plugins.json instead) -->
## More plugins from Zhiyuan Vision · 同作者的其他插件

Free and paid DeepSeek Harness / VS Code / Cursor / Claude Code plugins from the same team. If this one helps, a ⭐ on its repository helps others find it. 同一团队的其他插件，觉得有用欢迎到仓库点个 ⭐。

- **[AI Notes & To-Do for Focus · NoteHandoff](https://github.com/gifts1912/ai-notes-memo-todo-agent-task-manager-notehandoff)** — AI笔记·待办·任务交接 · NoteHandoff
- **[Markdown Mindmap · Inkmap](https://github.com/gifts1912/markdown-mindmap-inkmap)** — Markdown 思维导图 · Inkmap
- **[AI Humanizer & Chinese Rewrite · PlainTone](https://github.com/gifts1912/ai-humanizer-chinese-rewrite-plaintone)** — 去AI味改写与文章润色 · PlainTone
- **[AI Slop UI Linter & WCAG Contrast · DomCraft](https://github.com/gifts1912/frontend-ui-design-linter-domcraft)** — 前端去AI味与UI规范检查 · DomCraft
- **[Git Diff Review & Split Commit · ClaimDiff](https://github.com/gifts1912/ClaimDiff)** — AI代码审查与Git拆分提交 · ClaimDiff
- **[i18n Missing Keys & Locale Sync · GlotGrid](https://github.com/gifts1912/GlotGrid)** — 国际化漏翻检查与硬编码扫描 · GlotGrid

<details>
<summary>All 64 plugins · 全部 64 个插件</summary>

- **[Visual Regression & E2E Testing · ProofStage](https://github.com/gifts1912/ProofStage)** — 视觉回归测试与截图对比 · ProofStage
- **[Visual Data Pipeline & DAG Workflow · WireDag](https://github.com/gifts1912/WireDag)** — 可视化工作流与数据管道增量重跑 · WireDag
- **[Token Cost Estimate & Budget Limit · TokenLid](https://github.com/gifts1912/token-cost-budget-limit-tokenlid)** — Token费用预估与预算止损 · TokenLid
- **[Undo Delete & File Snapshot · UndoVault](https://github.com/gifts1912/undo-delete-file-snapshot-undovault)** — AI误删恢复与文件快照回滚 · UndoVault
- **[Secret Scan & SBOM License Check · ShipShield](https://github.com/gifts1912/ShipShield)** — 密钥泄露检查与代码安全扫描 · ShipShield
- **[Codebase Graph & Blast Radius · ArchLens](https://github.com/gifts1912/codebase-architecture-code-graph-dependency-impact-analysis-archlens)** — 代码依赖图与改动影响分析 · ArchLens
- **[ER Diagram & SQL Migration Risk · SchemaDock](https://github.com/gifts1912/SchemaDock)** — 数据库ER图与SQL迁移风险检查 · SchemaDock
- **[Citation & Reference Checker · CiteProof](https://github.com/gifts1912/citation-reference-checker-citeproof)** — 参考文献核查与虚假引用检查 · CiteProof
- **[Duplicate Invoice & Expense Report · InvoSift](https://github.com/gifts1912/invoice-duplicate-expense-report-invosift)** — 电子发票查重与报销表 · InvoSift
- **[Thesis Defense PPT & Slides · DefenseDeck](https://github.com/gifts1912/thesis-defense-ppt-defensedeck)** — 论文答辩PPT与开题报告PPT · DefenseDeck
- **[Research Paper & PDF Translator · PaperLucid](https://github.com/gifts1912/pdf-translator-research-paper-translation-bilingual-paperlucid)** — 英文论文翻译与PDF文献翻译 · PaperLucid
- **[Journal Figure & Three-Line Table · PaperPlot](https://github.com/gifts1912/scientific-figure-three-line-table-paperplot)** — 论文作图与三线表 · PaperPlot
- **[Thesis Format & Word Template · ThesisFit](https://github.com/gifts1912/thesis-format-word-template-thesisfit)** — 毕业论文排版与论文格式调整 · ThesisFit
- **[Resume Optimizer & JD Match · CVTailor](https://github.com/gifts1912/resume-optimizer-jd-match-cvtailor)** — 简历优化与JD岗位匹配 · CVTailor
- **[Payslip Generator & Payroll Split · PaySlice](https://github.com/gifts1912/payslip-payroll-split-payslice)** — 工资条拆分与工资表加密 · PaySlice
- **[Exam Paper Maker & Quiz Builder · ExamPress](https://github.com/gifts1912/exam-paper-quiz-builder-exampress)** — 试卷排版与题库组卷 · ExamPress
- **[Official Document Format & Gongwen · RedMast](https://github.com/gifts1912/gongwen-official-document-format-redmast)** — 公文排版与公文格式检查 · RedMast
- **[Tender Compliance & Bid Checker · BidMatch](https://github.com/gifts1912/tender-bid-checker-bidmatch)** — 标书检查与投标文件响应核对 · BidMatch
- **[Grade Analysis & Student Comments · GradeNote](https://github.com/gifts1912/grade-analysis-student-comments-gradenote)** — 成绩分析与学生评语生成 · GradeNote
- **[Shenlun Essay Grading & Feedback · ScoreLens](https://github.com/gifts1912/shenlun-essay-grading-scorelens)** — 申论批改与采分点分析 · ScoreLens
- **[WeChat Markdown & Article Format · WeLayout](https://github.com/gifts1912/wechat-markdown-article-format-welayout)** — 公众号排版与Markdown转公众号 · WeLayout
- **[Content Repurpose & Cross-Post · CrossPost](https://github.com/gifts1912/multi-platform-content-repurpose-crosspost)** — 一稿多发与公众号转小红书 · CrossPost
- **[Banned Words & Ad Compliance · PostGuard](https://github.com/gifts1912/banned-words-ad-compliance-postguard)** — 违禁词检测与广告法极限词 · PostGuard
- **[Writing Style & Content Analytics · PenPrint](https://github.com/gifts1912/writing-style-content-analytics-penprint)** — 写作风格学习与账号复盘 · PenPrint
- **[Sponsored Script & Brief Checker · BriefCheck](https://github.com/gifts1912/sponsored-script-brief-checker-briefcheck)** — 商单脚本检查与Brief核对 · BriefCheck
- **[Video to Notes & Lecture Notes · LectureTrace](https://github.com/gifts1912/video-to-notes-lecture-notes-course-summary-lecturetrace)** — 网课笔记与视频转讲义 · LectureTrace
- **[PDF, Word, Excel & PPT Viewer · DocPeek](https://github.com/gifts1912/pdf-word-excel-ppt-docx-wps-office-document-viewer-preview-docpeek)** — Office文档预览与PDF预览 · DocPeek
- **[Image Viewer & GIF Player · PixPeek](https://github.com/gifts1912/image-photo-viewer-gif-player-psd-raw-pixpeek)** — 图片查看器与动图播放 · PixPeek
- **[Video Player & Audio Player · PlayPeek](https://github.com/gifts1912/video-audio-music-media-player-preview-playpeek)** — 视频播放器与音乐播放器 · PlayPeek
- **[Excel Data Cleaning & Pivot · SheetForge](https://github.com/gifts1912/SheetForge)** — Excel表格数据清洗与数据透视表 · SheetForge
- **[API Contract Drift & OpenAPI Mock · PactPulse](https://github.com/gifts1912/PactPulse)** — 接口调试与前后端联调 · PactPulse
- **[AI Refactor & Regression Guard · KeepFix](https://github.com/gifts1912/code-refactoring-regression-guardrail-git-bug-fix-keepfix)** — AI代码重构防回归与Bug修复保护 · KeepFix
- **[Software Copyright & Source Code · CopyReg](https://github.com/gifts1912/software-copyright-ruanzhu-copyreg)** — 软著申请材料与软著源代码整理 · CopyReg
- **[Figma to Code & Design QA · MockMend](https://github.com/gifts1912/figma-to-code-design-qa-mockmend)** — 设计稿还原度检查与Figma转代码 · MockMend
- **[PDF Binder & Bookmarks · DossierKit](https://github.com/gifts1912/pdf-binder-bookmarks-dossierkit)** — 职称评审材料组卷与PDF合并 · DossierKit
- **[Grant Proposal & Checklist · GrantProof](https://github.com/gifts1912/grant-proposal-review-grantproof)** — 基金申请书检查与形式审查 · GrantProof
- **[Research Flowchart & PPTX · ResearchMap](https://github.com/gifts1912/research-flowchart-pptx-researchmap)** — 科研技术路线图与可编辑PPT · ResearchMap
- **[Manuscript Data & Excel Check · DataProof](https://github.com/gifts1912/manuscript-data-check-dataproof)** — 论文数据核对与表文一致性检查 · DataProof
- **[Grant Budget & Justification · GrantBudget](https://github.com/gifts1912/grant-budget-calculator-grantbudget)** — 科研经费预算与预算说明 · GrantBudget
- **[Grant Number & Funding Check · GrantTrack](https://github.com/gifts1912/grant-number-funding-check-granttrack)** — 基金号核对与科研成果核验 · GrantTrack
- **[Statistics Check & P-value Review · StatProof](https://github.com/gifts1912/p-value-statistics-check-statproof)** — 论文统计复核与p值复算 · StatProof
- **[Scheduled Task Monitor · RunWatch](https://github.com/gifts1912/runwatch)** — 定时任务巡检 · RunWatch
- **[Word Mail Merge · BatchDoc](https://github.com/gifts1912/batchdoc)** — Word 批量套打 · BatchDoc
- **[Disk Space Monitor · DiskRadar](https://github.com/gifts1912/diskradar)** — 磁盘空间监控 · DiskRadar
- **[Assignment Submission Tracker · CollectCheck](https://github.com/gifts1912/collectcheck)** — 作业收交统计 · CollectCheck
- **[Manuscript Revision Review · RevisionCheck](https://github.com/gifts1912/revisioncheck)** — 论文返修核查 · RevisionCheck
- **[MCP Configuration Audit · ToolScope](https://github.com/gifts1912/toolscope)** — MCP 工具配置诊断 · ToolScope
- **[Agent Approval Inbox · ActionInbox](https://github.com/gifts1912/actioninbox)** — 智能体审批收件箱 · ActionInbox
- **[Demo Video Maker & Screen Recorder · DemoRedo](https://github.com/gifts1912/product-demo-video-maker-screen-recorder-demoredo)** — 产品演示视频制作与自动录屏 · DemoRedo
- **[Citation Impact Report · CiteFolio](https://github.com/gifts1912/citation-impact-report-citefolio)** — 论文查引与引用报告 · 引证簿 CiteFolio
- **[Next Prompt & Tab Completion · PromptWake](https://github.com/gifts1912/next-prompt-prediction-tab-completion-promptwake)** — 提示词预测与Tab补全 · PromptWake
- **[Lab Reports & Word Templates · LabReport](https://github.com/gifts1912/labreport)** — 实验报告整理与Word模板回填 · LabReport
- **[Equation Numbers & References · FormulaCheck](https://github.com/gifts1912/formulacheck)** — 公式编号与交叉引用检查 · FormulaCheck
- **[Thesis Consistency & Abstracts · ThesisSync](https://github.com/gifts1912/thesissync)** — 论文一致性检查与中英文摘要核对 · ThesisSync
- **[Mermaid to PPT & SVG · FigureBridge](https://github.com/gifts1912/figurebridge)** — Mermaid转PPT与流程图 · FigureBridge
- **[Project Defense & Code Map · ProjectDefense](https://github.com/gifts1912/projectdefense)** — 毕业设计答辩与源码核对 · ProjectDefense
- **[Reviewer Replies & Revisions · TutorReply](https://github.com/gifts1912/tutorreply)** — 盲审意见回复与论文修改说明 · TutorReply
- **[Research Code Packaging · ReproPack](https://github.com/gifts1912/repropack)** — 数学建模提交与科研代码打包 · ReproPack

</details>
<!-- related-plugins:end -->
