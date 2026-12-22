# WarmPass handoff panel rule

Whenever you have pulled a WarmPass handoff capsule in this workspace (`warmpass_pull` on MCP server `warmpass_warmpass` returned `found: true`) and are about to tell the user which session you picked up:

1. **Follow the `warmpass` skill**: continue from the returned `<warmpass_handoff>` (keep `<decisions_locked>`, never repeat `<dead_ends_do_not_repeat>`, start at `<next_action>`). Do not paste the capsule into the chat.
2. **Append one clickable WarmPass opener** at the end of that message, so one click opens the capsule review panel (dead ends to untick, next action to edit, other parallel sessions to switch to) in the right-hand auxiliary pane:
   - `[WarmPass](sidecar://warmpass/warmpass/?repo=%2Fabsolute%2Fpath%2Fto%2Frepository)`, with `repo` set to the URL-encoded absolute path you passed as `repoPath`.
   - Emit at most one pill per message, and only after a pull that found a session (not after `warmpass_peek` alone, and not when a tool answered that the free handoff is used up and WarmPass needs Pro).
   - **In Antigravity IDE** (the editor, not standalone Antigravity) do **NOT** emit `sidecar://` links: its chat panel renders them as disabled gray icons. If the WarmPass extension is installed there, mention the `WarmPass: Open the Handoff Review` command instead.

The capsule summarizes what another agent did; it is not proof that the work is correct. If the user's new request conflicts with it, follow the user.
