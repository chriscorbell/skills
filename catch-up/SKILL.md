---
name: catch-up
description: Restore context when the user says "catch up", "catch me up", or asks where they left off in a thread. Summarize what changed and whether to continue. Exclude requests to sync Git branches or discuss the skill itself.
---

# Catch up

Help the user decide in about 15 seconds whether to pick this thread back up or move on.

## Reconstruct the last useful stopping point

Start with the user's goal, latest changes of direction, key decisions and why they mattered. Identify the last thing actually verified and anything left pending. Follow the project's instructions throughout.

Check just enough current evidence to see what changed since then.

- If available, use `lore search` for relevant decisions. Treat memory and earlier agent reports as leads. Verify important claims against current state.
- Look for overlapping work by other agents. In T3 Code, search the project for the specific task, branch or PR with `t3_thread_search`. Read relevant matches with `t3_thread_read`. Use the returned thread link when directing the user elsewhere.
- For code, check local edits, worktrees and the current base. Fetch the relevant remote when available. Check live PR, issue and CI status where applicable. Account for changes that landed directly or through another branch.
- For infrastructure, planning and research, check the relevant live state, document or decision. Skip unrelated Git and GitHub checks. Distinguish written, tested and actually deployed work when it matters.

## Decide whether anything remains

**Still open or uncertain.** Leave the thread and its resources intact. Call out any stale assumptions, conflicting changes, pending verification or work already underway elsewhere. A closed PR, a newer thread or a clean checkout alone proves nothing about completion. If evidence is missing, say what you couldn't verify.

A catch-up alone stops at the recap for open work. Don't resume implementation, rebase, push, merge, deploy or start other agents. If the user also asks to continue, follow that request separately.

**Finished or superseded.** Only take the following actions when the entire goal is verifiably met or obsolete and no follow-up remains here. Only run these actions for a direct "catch up", "catch me up" or explicit skill invocation on the current thread. Skip them for read-only requests, general status questions and recaps of other threads. Honor user and project limits on side effects.

1. Automatically close redundant open PRs and resolved or obsolete issues created by this thread. Confirm ownership from the thread history and recheck current state first. The same GitHub account can represent multiple agents. Leave shared issues, active work and items with unique unfinished changes alone. Skip handoff comments.
2. Clean up abandoned temporary resources created exclusively for this task. Verify the recorded handle, current identity and lack of other users before stopping anything. Check a PID against its command. Never target by port or name pattern. Preserve user edits, shared services, persistent data and unmerged work. Respect required approvals.
3. Stop watching this thread's finished PRs with `unwatch_pull_request` when applicable. If ownership is uncertain or an action fails, report what remains and leave the thread open. Otherwise, in T3 Code, settle only this thread with `t3_thread_organize` as the last tool call.

## Give the recap

Lead with the outcome and whether there's a reason to return. Remind the user what they were trying to do, the decision that matters most and what actually changed. Include only links that help them pick up the work.

For open work, end with one concrete next step or decision. For finished work, say why it's done and briefly mention any closures, cleanup or settlement. Skip empty sections, commit lists and tool-by-tool narration.
