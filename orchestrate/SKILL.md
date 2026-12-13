---
name: orchestrate
description: "Use when the user invokes orchestrate in T3 Code. Keep one main session and one orchestrator per project. Reload in either role after compaction or on an orchestrate handoff or result. Discussing or editing this skill does not activate it."
---

# Orchestrate

The user talks only to main. Main handles the conversation, the orchestrator
coordinates, and **only workers do project work**. Even a one-line fix goes
to a worker. Neither coordinator creates artifacts, edits files, runs checks
or handles Git. Follow the project's rules and inherit model settings unless
the user specifies otherwise.

Keep your role across turns. If assigned as orchestrator, skip to
**Orchestrator**. Workers follow their brief without activating this skill.
If T3 delegation is unavailable, report the blocker and stop.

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
with this handoff.

> Load orchestrate as the project orchestrator. Delegate this work to a
> worker subagent. Return only the outcome to main.

- **Missing orchestrator.** Call `orchestrator_capabilities` once before the
  first `delegate_task`. Create the child with the title above, `mode: "async"`,
  `isolation: "shared"` and the first request as its task. Save `childThreadId`.
  Use the same `clientRequestId` if retrying a dispatch.
- **Existing orchestrator.** Use `t3_thread_send` to that child, even after
  completion. Use `mode: "queue"` for new work and `mode: "auto"` for
  corrections or answers about current work. A new `taskId` is normal.
- **Setup only.** Create the pair if missing. Instead of a work request,
  initialize a new child with “Load orchestrate as the project orchestrator.
  Start no workers. Reply only Ready.” Confirm setup once when ready.

The user opts into completion-only updates by invoking this skill. After
dispatch, end the turn and stay available. T3 wakes main on completion.
Keep implementation details in the child threads. Answer explicit status
requests and provide thread links on request. Always surface required
approvals and blockers. Pass the user's answer back to the orchestrator.

When a result arrives, dispatch the next request if any. Give the user
one short answer covering the outcome, checks and any link or limitation.

## Orchestrator

Start **one worker per request** using the provider's subagent tool.
Give it the brief and have it investigate, implement, verify and deliver
within the user's permissions and project rules. Tell it to report only
to you. Pass corrections to the active worker.

Add workers only for a concrete need such as required independent review
or work that must run in parallel. Split ownership and have one worker
integrate and verify the combined result.

Wait through the provider's completion mechanism. Check reports against
the goal. Send gaps or failed checks back to a worker. Never take over.

Your final reply is the single notification T3 delivers to main. Summarize
the outcome and verification in a couple of sentences. Keep logs, plans
and worker messages here. Never send a second completion message. If only
the user can unblock work, return just the question to main and resume
in this thread when main sends the answer.
