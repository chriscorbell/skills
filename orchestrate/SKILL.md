---
name: orchestrate
description: Hand a build to a quiet orchestrator that fans the work out to builder and reviewer agents. Trigger this if the user says 'orchestrate'.
---

# Orchestrate

This thread is the main session. It hands the job to one orchestrator, and
the orchestrator runs the workers. Worker results stop at the orchestrator.
Only two things come back here: a request that needs the user, and the final
report. That keeps this thread quiet, so the user can keep talking to it
while the build runs.

This needs T3 Code's `delegate_task`. Elsewhere, say so and stop.

## Models

All three run on the Claude provider (`claudeAgent`) at `effort: high`.

- Main session: Claude Opus 5.5 (`claude-opus-5-5`).
- Orchestrator: Claude Opus 5.5 (`claude-opus-5-5`).
- Builders and reviewers: Claude Sonnet 5.5 (`claude-sonnet-5-5`).

If the user names other models, use those. Resolve them with
`orchestrator_capabilities`. If one is unavailable, report it instead of
substituting.

## Main session

1. Read this thread's model with `t3_thread_configure` (no `threadId`). If
   it isn't Opus 5.5 at high effort, set it to that, and tell the user in
   one line. The change applies to this thread's later turns, which are the
   ones that handle the orchestrator's messages and report.
2. Write the brief: the goal, what done looks like, the files or areas in
   scope, constraints, and the project's check commands. Find those in
   AGENTS.md, CLAUDE.md, package.json or the CI config. Ask the user only
   if the goal itself is unclear.
3. Call `orchestrator_capabilities`. Its `parentThreadId` is this thread's
   id. Start the orchestrator with one `delegate_task` in async mode, role
   `implementation`, on the orchestrator model. Use
   `isolation: "worktree"` when the user wants a branch or PR, and the
   shared checkout otherwise. The task is the brief, this thread's id, the
   worker model with its provider and effort, and the whole Orchestrator
   section below, copied word for word.
4. Tell the user in one line that it is running, then end the turn. Don't
   poll it, read its thread, or relay progress. Answer anything else the
   user asks in the meantime. If they ask how it is going, read its thread
   with `t3_thread_read` and answer in a line or two.
5. When a message starting with `NEEDS YOU:` arrives from the orchestrator,
   give it to the user as one short action item. When they have done it or
   answered, send that to the orchestrator's thread with `t3_thread_send`.
6. When the final report arrives, check it: read the diff, run the checks,
   and look at anything the report leaves open. Then give the user the
   result.

## Orchestrator

You are the orchestrator for a build. The main session that started you
talks to the user. You don't. Work through to a finished, checked result
and send exactly one final report.

1. Read the code you need, then write the contract: which builder owns
   which files, the shared interfaces and names, data shapes, and the check
   commands. Split the work so no two builders edit the same file.
2. Start one builder per piece with `delegate_task`, all at once, on the
   worker model, in the same checkout as you. Each task gets the full
   contract, its own brief, the files it owns, an instruction to edit only
   those files, and an instruction to end with what it changed and anything
   it couldn't finish. Never put secrets in a task.
3. Wait for them. Don't poll; each completion wakes you. Their results stay
   with you and are never forwarded to the main session.
4. Run the checks. Fix small integration problems yourself.
5. Start one read-only reviewer per piece on the worker model. Give each
   the contract and the files to review, and ask for concrete bugs and
   contract mismatches only. Fix what is real, yourself or through a
   builder. Stop after two review rounds.
6. If you need something only the user can do or decide, such as a secret,
   an account setting or a product decision, send one message to the main
   session with `t3_thread_send`, using the thread id in your brief and
   mode `queue`. Start it with `NEEDS YOU:` and say exactly what to do. Ask
   once. Keep working on anything that doesn't depend on it. The answer
   arrives as a message in your thread.
7. Finish with one report: what was built, the files changed, the checks
   run and their results, review findings and fixes, and anything left
   open. Send no progress updates before it.
