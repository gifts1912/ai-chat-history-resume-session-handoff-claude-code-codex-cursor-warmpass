# Changelog

## 0.1.33 — 2026-12-30

改进推荐反馈统计，区分卡片展示位置与实际可见时长，并遵循推荐偏好设置。

Improve recommendation feedback measurement, including which suggestions were visible and for how long. Respect the selected recommendation preference.

## 0.1.32 — 2026-12-30

按当前工作场景推荐相关工具，支持服务端更新推荐内容。菜单卡片实际可见后才记录曝光，独立于任务提示的展示频率。

Improve related tool suggestions with workflow context and remotely managed recommendations. Keep menu impressions separate from task prompts.

## 0.1.30 - 2026-12-30

- Distinguish empty session searches from successful transfers and explain how to preview a session.

## 0.1.28 (2026-12-29)

- Retry a temporarily occupied tool name once during a DeepSeek Harness reload and cancel pending registration when the workspace closes.

## 0.1.27 (2026-12-28)

- Fixed WeChat Pay QR codes getting cut off in short sidebars. A checkout view is counted only after the code loads and is visible.

## 0.1.26 (2026-12-28)

- Keep chat handoff tools available after a partial registration failure and release them on workspace close.

## 0.1.25 (2026-12-26)

- Billing & Account UI: Remove legacy 7-day refund copy and in-plugin refund button across web panels, paywall banners, and skill guides.

## 0.1.24 (2026-12-25)

- DeepSeek Harness: the sign-in and sync page is now opened by the plugin's own local program. No visible change.

## 0.1.23 (2026-12-25)

- DeepSeek Harness: the "+" page in the right sidebar now has a card for this plugin that says what it does; a click opens the plugin.
- DeepSeek Harness: when a session moves into a Git worktree, the plugin follows it there.
- Pro purchases made on the website can be synced into the plugin with one click, and members are counted correctly.

## 0.1.22 (2026-12-23)

- In DeepSeek Harness the AI can now use WarmPass by itself: its tools are available in the conversation, with a skill that tells the AI when to call them. Before, WarmPass was only a panel there.

## 0.1.21 (2026-12-23)

- Recommendations of our other tools look the same everywhere: one card with an icon, a title and a line of text. A click anywhere on the card opens the product's page.
- If signing in cannot be finished after the code was accepted, the message now says to ask for a new code instead of blaming the mail service.
- NoteHandoff is described as a notes app for everyone, not only developers.

## 0.1.20 (2026-12-22)

- The Pro window is shorter: it no longer links to the page of the plugin you already have.
- New users see one recommendation of NoteHandoff, our free AI notes app, the first time they open the panel. It appears once per computer, and "don't recommend this" turns it off.
- Recommendations of NoteHandoff share one card design.

## 0.1.19 (2026-12-22)

- Signing in to Pro now works where the home folder cannot be written, such as inside a sandboxed agent. The sign-in is kept in a temporary folder or in memory instead, and the panel says that you may need to sign in again later.

## 0.1.18 (2026-12-22)

- Fixed: the link that switches the payment window between WeChat Pay and a bank card did nothing.
- Easier to read: stronger contrast for the example strip and the payment status, and the price note always matches the amount charged.

## 0.1.17 (2026-12-22)

- Previews are always free, and so is the first handoff. Further handoffs need Pro.
- The upgrade window says what is free and what the step needs.
- The payment window can switch between WeChat Pay and a bank card.

## 0.1.16 (2026-12-21)

- VS Code: the card payment page opens beside the panel instead of over it, so paying no longer hides the panel (with two or more editor groups open it takes a tab as before).
- Narrow panels: the refund confirmation and error messages are no longer cut off.


## 0.1.15 (2026-12-20)

- Buying by card (outside mainland China): the card form starts loading as soon as the Pro window or the account panel appears, comes back into the panel by itself when it was slow to load, and is drawn dark in a dark panel.
- VS Code: the card payment page opens in the editor's own browser tab (VS Code 1.109 or later) instead of sending you to the system browser.
- An account that already has Pro is no longer handed an unpaid order.


## 0.1.14 (2026-12-18)

- The review page follows the host's light or dark colours (it used to be dark everywhere).
- People still on their free uses now see suggestions too, not only Pro members.
- Suggestions of other Yunfan tools now come from the server and only appear at a pause: right after you finish something, or once a result has been on screen for a while. Never while you are typing or a dialog is open. The card is smaller, uses the host's light or dark colours, and its menu has "Don't recommend this product".
- The account panel lists "More tools", and stays inside the window in narrow panels.
- DeepSeek Harness: the plugin now updates itself when a new version is out; elsewhere a small note says a newer version is available.
- Paying by card: the card form opens inside the panel, and the buy button is always in view.

## 0.1.13 (2026-12-18)

- Links in VS Code, Cursor, Open VSX and the MCP server now point at the renamed public repository (0.1.12 was published for DeepSeek Harness only).

## 0.1.12 (2026-12-18)

- DeepSeek Harness: after you copy a handoff, WarmPass may ask once whether you want to star it on GitHub, and once more later if you chose "Later". Nothing is asked again after that.
- The public repository is now `gifts1912/ai-chat-history-resume-session-handoff-claude-code-codex-cursor-warmpass`; old links redirect.

## 0.1.11 (2026-12-17)

- Fixed: in VS Code, links in the panel (the website, buying, other tools) did nothing. They now open in your browser after VS Code asks once.

## 0.1.10 (2026-12-17)

- Fixed: the WarmPass panel did not open in newer DeepSeek Harness versions (0.3.0 and its previews).
- Inside Claude, WarmPass no longer sends any usage counts.

## 0.1.9 (2026-12-17)

- Update public repository and issue tracker links to `https://github.com/gifts1912`.

- Free for your first 5 handoffs, without sign-in. Pulling again in the same repository within two hours is one use; previews never count.
- Buying shows the WeChat Pay code at once, also inside Claude and Antigravity. Pro unlocks on payment; linking an email comes afterwards.

## 0.1.8 (2026-12-15)

- Domestic edition detection now selects Domestic (¥3.9 / month, WeChat Pay) whenever Chinese appears anywhere in the OS preferred language list (macOS `AppleLanguages`, Windows `User Profile\Languages` / `LocaleName`, Linux `LANGUAGE`), even when not the primary language, with `navigator.languages` fallback in client scripts.
- Replaced the paywall and account panel bundle link with NoteRecall cross-promotion (`https://www.zhiyuanv.com/noterecall.html`).

## 0.1.7 (2026-12-14)

- Migrate Official MCP Registry namespace to `com.zhiyuanv/warmpass` and mirror public repo on GitLab.

## 0.1.6 (2026-12-14)
- **New pricing**: WarmPass Pro is now a subscription, ¥3.9 / month in mainland China (WeChat Pay) or $19.9 / year elsewhere (card), renewing automatically until you cancel. New subscribers get a 7-day free trial: nothing is charged when you sign up, the first charge comes 7 days later, and cancelling during the trial costs nothing. The one-time purchase is no longer sold; earlier one-time purchases remain valid forever.
- **No local trial**: the 7-day trial that needed no account is gone. Without Pro, WarmPass answers that the feature needs Pro instead of saying a trial has ended (`proRequired` on the command line and the local page).

## 0.1.5 (2026-12-10)

- **New name**: the listing is now "AI Chat History & Session Handoff · WarmPass". The description and keywords use the words people search for (chat history, session handoff, resume session) on every store and directory. Package names, commands and your licence are unchanged.

## 0.1.4 (2026-12-09)

- Antigravity sessions show their host titles, with an Antigravity sidecar and a `/warmpass-resume` command.
- Store listings now share one source (`listing.json`): the title "AI Context & Session Memory · WarmPass", core capabilities, and the same search keywords on every host.
- Entry points are easier to find in DeepSeek Harness, Antigravity and Cursor.

## 0.1.3 (2026-12-08)

- **Easier to find**: The listing is now titled "AI Context & Session Memory · WarmPass", and the description and keywords use the words people search for (context, memory, chat history) on every store and directory. Package names and install commands are unchanged.
- **New icon and demos**: A new two-agent relay icon, and re-recorded English and Chinese demo GIFs that show one handoff step at a time.
- **Listed on DeepSeek Harness Market**: The README puts the `dsh plugin add` command first, with Features and Example sections.

## 0.1.2 (2026-12-07)

- **New price**: WarmPass Pro is now ¥59.9 / $29.9, still a one-time purchase with no subscription. The 7-day full trial is unchanged, and a Pro licence bought earlier stays valid.
- **Says what it is for**: The listing and README now start with the problem WarmPass solves (changing coding agents mid-task means a cold start or a pasted transcript) and what it saves (a capsule capped at 1,500 tokens instead of a session log worth hundreds of thousands).
- **Omni-channel & localized store listings**: Adds localized English/Chinese VS Code Marketplace titles and descriptions, a `WarmPass: Rate 5 Stars ⭐` command, Cline `llms-install.md`, and official directory archives for ChatGPT & Codex, WorkBuddy, and Qoder.

## 0.1.1 (2026-12-07)

- **Reads what each host actually writes today**: Cursor agent transcripts, long Claude Code sessions with large tool output, compressed Codex sessions (`rollout-*.jsonl.zst`), DeepSeek Harness v4 sessions and Antigravity command results are now parsed instead of falling back to a Git-only capsule. Adds a reader for the newer VS Code `.jsonl` chat sessions.
- **Fewer false dead ends**: Headings, table rows, "no errors" statements, a `grep` that found nothing, an `ls` of a missing path, and commands that later succeeded are no longer listed as failed attempts. An error is attached to the command that produced it.
- **A more useful capsule**: Uncommitted files are listed by relevance (files the session touched first, then most recently modified) with the total count; the goal keeps the whole first sentences of the last request; constraints come from what the user asked for.
- **Stays under 1,500 tokens**: The handoff block is capped even with very long decisions or error output, and the MCP tool returns the block plus one line of numbers instead of the capsule twice.
- **Multi-hop handoffs keep their constraints**: Decisions and dead ends inherited from an earlier agent survive a second pull of the same session, for 24 hours. A parallel session working on something else does not inherit them.
- **Safer**: Secrets are redacted before text is shortened, text from logs cannot break the structure of the handoff block, and a missing repository path no longer makes WarmPass look at sessions from other projects.
- **Your own session is not handed back to you**: `warmpass_pull` leaves out the host that called it when `excludeHost` is omitted; `warmpass pull --from <host>` picks a source host.
- **Lighter in the editor**: The status bar check no longer runs Git or re-reads unchanged session files, and only points at sessions from the last 7 days.
- **Parallel session picker & 2-step conversational handoff**: Lists recent parallel sessions across all 6 hosts with `#shortId`, summary title, and touched directories (`warmpass_peek` / `warmpass peek`), pulls a specific thread via `sessionId` or `query` with monorepo scope prioritization, and adds a live parallel-session dropdown plus 3-step Getting Started walkthrough in VS Code / Cursor. A session named by id is found even when it is not among the most recent ones, and an unknown id is reported with the sessions that can be picked.
- **DeepSeek Harness right-sidebar review panel (`dsh-warmpass`)**: Adds a `WarmPass` toolbar action on DeepSeek Harness document previews that opens the embedded 3-second handoff review console right in `sidebarRight`, sharing a leased local review server per repository.
- **English interface**: The review page, command titles, walkthroughs, and editor messages follow the interface language.

## 0.1.0 (2026-12-04)

- Initial release of WarmPass across VS Code / Open VSX, Cursor, Claude Code, DeepSeek Harness (`dsh-warmpass`), Antigravity, and npm (`warmpass-mcp`).
- Read-only local session rescue across Cursor, DeepSeek Harness, VS Code, and Antigravity.
- Dual-mode local distillation (Software Engineering + ML Research) with `< 1,500 Tokens` budget, secret scrubbing, and dead-end protection.
- 3-second review web UI and 7-day free trial / Pro licensing.
