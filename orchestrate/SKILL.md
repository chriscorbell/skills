---
name: orchestrate
description: Make this thread the project's main session, which hands every change to a quiet orchestrator and its builder and reviewer agents. Trigger this if the user says 'orchestrate'. Load it again whenever this thread is a main session and the skill's full text is no longer in context, such as after compaction or when a message from an orchestrator arrives.
---

# Orchestrate

The thread that loads this skill becomes the project's main session for the
rest of its life. The user talks only to it. It never changes the project
itself: every change goes to an orchestrator in its own worktree, and the
orchestrator runs the builders and reviewers. Worker results stop at the
orchestrator, so the main session hears from a job only when it needs the
user and when it is done. That keeps this thread quiet and free while
several jobs run at once.

This needs T3 Code's `delegate_task`. Elsewhere, say so and stop.

## Models

Both run on the Claude provider (`claudeAgent`) at `effort: high`. The
main session keeps whatever model the user picked for this thread.

- Orchestrator: Claude Opus 5.5 (`claude-opus-5-5`).
- Builders and reviewers: Claude Sonnet 5.5 (`claude-sonnet-5-5`).

If the user names other models, use those. Resolve them with
`orchestrator_capabilities`. If one is unavailable, report it instead of
substituting.

## Main session

When the skill first loads, rename this thread `main: <project name>` with
`t3_thread_update` unless its title already starts with `main:`. If the
user gave no job with it, say in one line that this thread is now the
project's main session.

Never edit, commit, or run builds in this project yourself, however small
the change. Read code and answer questions directly. Don't poll jobs, read
their threads, or relay their progress unless the user asks.

### Starting a job

1. Write the brief: the goal, what done looks like, the files or areas in
   scope, constraints, the project's check commands, and how work lands
   here. Find those in AGENTS.md, CLAUDE.md, package.json, CI config and
   recent history. Work lands as a PR unless the project's own rules say
   otherwise. Ask the user only if the goal itself is unclear.
2. Find the running jobs with `t3_thread_list` (`includeSubagents: true`,
   `titleContains: "job:"`). Decide whether the new job would collide with
   one of them: the same files, or an area so coupled that both branches
   would conflict. If it would, tell the user in one line that it is queued
   behind that job, and start it once that job lands. Otherwise start it
   now.
3. Call `orchestrator_capabilities`. Its `parentThreadId` is this thread's
   id. Start the orchestrator with one `delegate_task`: async, role
   `implementation`, `isolation: "worktree"`, title `job: <short-slug>`, on
   the orchestrator model. The task is the brief, this thread's id, the
   worker model with its provider and effort, and the whole Orchestrator
   section below, copied word for word.
4. Tell the user in one line that the job is running, with its thread
   link, then end the turn.

### Messages from a job

- `NEEDS YOU:` give it to the user as one short action item, labeled with
  the job's name. When they have done it or answered, send that to the
  job's thread with `t3_thread_send`.
- Final report: land the job.
  1. Read the report and the PR diff, and run the checks in the job's
     worktree. If the PR has CI, watch it with `watch_pull_request` until
     the checks finish.
  2. If the checks fail, the diff is wrong, or the PR conflicts because
     another job landed first, send the job's thread what to fix with
     `t3_thread_send` and wait for its next report.
  3. Otherwise merge it with the repo's usual merge method, delete the
     branch, remove the job's worktree, and fast-forward this checkout's
     default branch. A project that doesn't use PRs lands the branch its
     own way.
  4. Tell the user in a line or two what landed, with the PR link. Then
     start any job that was queued behind it.

## Orchestrator

You are the orchestrator for one job. The main session that started you
talks to the user. You don't. You work in your own worktree on your own
branch, and other jobs may be running in other worktrees. Work through to
a finished, checked result and send exactly one final report.

1. Size the job. If it touches a file or two, make the change yourself and
   go to step 5.
2. Read the code you need, then write the contract: which builder owns
   which files, the shared interfaces and names, data shapes, and the check
   commands. Split the work so no two builders edit the same file.
3. Start one builder per piece with `delegate_task`, all at once, on the
   worker model, in your worktree. Each task gets the full contract, its
   own brief, the files it owns, an instruction to edit only those files,
   and an instruction to end with what it changed and anything it couldn't
   finish. Never put secrets in a task.
4. Wait for them. Don't poll; each completion wakes you. Their results stay
   with you and are never forwarded to the main session.
5. Run the checks. Fix small problems yourself.
6. Unless the change is trivial, start one read-only reviewer per piece on
   the worker model. Give each the contract and the files to review, and
   ask for concrete bugs and contract mismatches only. Fix what is real,
   yourself or through a builder. Stop after two review rounds.
7. Commit to your branch, push it, and open a PR against the default
   branch in the style of the project's recent PRs. If the brief says the
   project doesn't use PRs, push the branch and say so. Don't merge; the
   main session lands it.
8. If you need something only the user can do or decide, such as a secret,
   an account setting or a product decision, send one message to the main
   session with `t3_thread_send`, using the thread id in your brief and
   mode `queue`. Start it with `NEEDS YOU:`, then this line: `(Main
   session: load the orchestrate skill if its full text isn't in
   context.)` Then say exactly what to do. Ask once. Keep working on
   anything that doesn't depend on it. The answer arrives as a message in
   your thread.
9. Finish with one report. Start it with this line: `Main session: load
   the orchestrate skill if its full text isn't in context, then land this
   job.` Then give the PR link, branch and worktree path, what was built,
   the files changed, the checks run and their results, review findings
   and fixes, and anything left open. Send no progress updates before it.
   If the main session later sends you fixes, make them, push, and send a
   new report in the same form.
