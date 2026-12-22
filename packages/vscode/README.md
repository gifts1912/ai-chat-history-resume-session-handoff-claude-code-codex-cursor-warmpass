# AI Chat History & Session Handoff · WarmPass

**AI chat history and session handoff for coding agents: resume session context from Claude Code, Codex, Cursor, VS Code or Antigravity, switch agent without pasting transcripts, and keep session memory in a local capsule under 1,500 tokens.**

![AI Chat History & Session Handoff · WarmPass — Antigravity to Claude Code 2-Step Pick & Resume](https://www.zhiyuanv.com/gifs/demo-warmpass-en.gif)

When a rate limit, a used-up quota or a better model for the next step makes you change agents mid-task, the new agent either starts cold (re-reads the repository, repeats what already failed) or gets a pasted transcript that is often hundreds of thousands of tokens' worth of text.

WarmPass reads the previous agent's session log on your computer, read-only, and hands the new agent a capsule under 1,500 tokens: the current goal, decisions already made, approaches that failed and why, uncommitted files, and the next step. On our own sessions the capsule came to 475–619 tokens; the review panel shows the estimate for each handoff next to the size of the log it replaces.

Works across **Cursor**, **Claude Code**, **Codex**, **DeepSeek Harness (`dsh`)**, **VS Code**, and **Google Antigravity**. Everything is parsed and distilled locally.

## Quick Tutorial: 2-Step Pick & Resume Across Parallel Chats

Working with multiple parallel AI conversations in the same repository? Pick the exact session you want in two natural-language steps:

1. **List parallel chats**: Ask `"Use WarmPass to list recent parallel sessions in this repository"` (`用 WarmPass 列出当前仓库最近的并行会话`). The agent shows numbered cards with host, active time, summary title, touched directories, and `#shortId`.
2. **Pick one & continue**: Reply `"Continue session #1 (#shortId): <your next goal>"` (`接第 1 条继续做：<下一步任务>`). WarmPass pulls that exact `sessionId` without mixing up parallel threads.

You can also switch parallel sessions visually from the **Session source** dropdown inside the 3-second review panel, where copyable 2-step prompts are live-filled with your real `#shortId`.

## Commands

- **WarmPass: Open the Handoff Review** (`warmpass.openReview`) — Open the local 3-second review console to switch parallel sessions, untick dead ends, edit `<next_action>`, and copy handoff capsules.
- **WarmPass: Pull Another Agent's Session into This Chat** (`warmpass.pullAndInject`) — Pull the best-matching handoff capsule from another agent on the same repository.
- **WarmPass: Rate 5 Stars ⭐** (`warmpass.rateExtension`) — Rate WarmPass on the Marketplace if it saved you cold-start time and tokens.

## Privacy & Pricing

- 100% local log parsing and distillation; source code and transcripts never leave your machine.
- Previewing sessions is always free and the first handoff is free without sign-in; after that a one-time lifetime Pro purchase: ¥19.9 in mainland China or $5 elsewhere, with a 7-day full refund and no subscription.
- Documentation: https://zhiyuanv.com/warmpass.html · Privacy Policy: https://zhiyuanv.com/software.html#warmpass-privacy
- **Companion Tool — [NoteHandoff](https://zhiyuanv.com/notehandoff.html?from=warmpass_vscode)**: Persist durable architecture decisions & debugging conclusions from your coding sessions into a local SQLite/Markdown second brain with cited Q&A (`inkmap.noterecall-vscode`).
