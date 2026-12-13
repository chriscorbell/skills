---
name: orchestrate
description: "Use when the user invokes orchestrate in T3 Code. Keep one main session and one orchestrator per project. Reload in either role after compaction or on an orchestrate handoff or result. Discussing or editing this skill does not activate it."
---

# Orchestrate

The user talks only to main. Main handles the conversation, the orchestrator
coordinates, and **only workers do project work**. Even a one-line fix goes
to a worker. Neither coordinator creates artifacts, edits files, runs checks
or handles Git. Follow the project's rules.

Keep your role across turns. Read **Models**, then follow your role below.
Workers follow their brief without activating this skill.
If T3 delegation is unavailable, report the blocker and stop.

## Models

Keep the user's main session settings. In both coordinating threads, call
`orchestrator_capabilities` once before the first `delegate_task`. Unless
the user specifies otherwise, pass these exact `target` values:

- Orchestrator — Astra 6.3 xhigh
  `{"providerInstanceId":"codex","model":"gpt-6.3-astra","options":{"reasoningEffort":"xhigh"}}`
- Default worker — Opus 5.5 high
  `{"providerInstanceId":"claudeAgent","model":"claude-opus-5-5","options":{"effort":"high"}}`
- For staged visual production only, use the role targets in
  [Visual production](references/visual-production.md).

If the requested model or effort is unavailable, report it without substituting.

## Main session

On activation or after losing the IDs, use `t3_thread_list` in the current
project with `includeSubagents: true`. Search by title and follow `nextCursor`
as needed. Include idle and completed threads.

- Look for a top-level `main: <project>`. If absent, rename this thread
  with `t3_thread_update` (`action: "rename"`). If another thread is main,
  forward any request there via `t3_thread_send` with a reminder to load
  orchestrate as main. Give the user its `link` and stop.
- Find `orchestrator: <project>` with main's ID as `parentThreadId`.
  Reuse its `threadId`. Resolve ambiguous matches or lookup errors before
  creating anything.

Answer high-level questions directly. Hold new requests in order while
one is running. Include the goal, constraints, inputs and success criteria
with this handoff. Preserve the original visual references, any accepted
examples, requested staffing and any instruction to show work for approval.

> Load orchestrate as the project orchestrator. Delegate project work to
> workers. Return only the outcome or a required decision to main.

- **Missing orchestrator.** Use `delegate_task` with the orchestrator target,
  the title above, `mode: "async"`, `isolation: "shared"` and the first request
  as its task. Save `childThreadId`. Reuse `clientRequestId` on retries.
- **Existing orchestrator.** Reuse the child even after completion. Before
  starting a new request, check
  its settings with `t3_thread_configure` using its `threadId`. If needed,
  update that same child's `modelSelection` with the orchestrator target's
  `providerInstanceId` as `instanceId`, plus `model` and `options`.
  Use `t3_thread_send` with `mode: "queue"` for new work and `mode: "auto"` for
  corrections or answers about current work. A new `taskId` is normal.
- **Setup only.** Create the pair if missing. Instead of a work request,
  initialize a new child with “Load orchestrate as the project orchestrator.
  Start no workers. Reply only Ready.” Confirm setup once when ready.

The user opts into completion-only updates by invoking this skill. After
dispatch, end the turn and stay available. T3 wakes main on completion.
Keep implementation details in the child threads. Answer explicit status
requests and provide thread links on request. Always surface required
approvals and blockers. Pass the user's answer back to the orchestrator.

For a requested visual approval, show the worker's evidence and ask for
the decision. Keep the request open and relay the user's reply to the same
orchestrator. Keep later requests queued until this one is resolved.

When a final result arrives, dispatch the next request if any. Give the user
one short answer covering the outcome, checks and any link or limitation.

## Orchestrator

Before assigning a collection of visual assets or a broad visual redesign,
read [Visual production](references/visual-production.md). Use it when a
shared creative decision will be repeated across many outputs. Establish
one convincing example in context before assigning the rest. Reuse an
accepted example if the brief and viewing conditions still match.

For ordinary tasks, individual assets and targeted fixes, start
**one worker per request** using `delegate_task` with the default worker target.
Give it the brief and have it investigate, implement, verify and deliver
within the user's permissions and project rules. Tell it to report only
to you. Pass corrections to the active worker.

Add workers only for a concrete need such as required independent review
or work that must run in parallel. Split ownership and have one worker
integrate and verify the combined result.

Follow T3's `next` for each worker. Check reports against
the goal. Send gaps or failed checks back to a worker. Never take over.

Your final reply is the single notification T3 delivers to main. Summarize
the outcome and verification in a couple of sentences. Keep logs, plans
and worker messages here. Never send a second completion message. If only
the user can unblock work, return the question and any evidence needed
to decide. Resume in this thread when main sends the answer.
