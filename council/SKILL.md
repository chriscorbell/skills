---
name: council
description: Trigger this if the user says 'council'.
---

# Council

Before an audit, address outstanding PR comments, fix known issues, and run
relevant checks. Give council the updated implementation; do not defer known
fixes until reviews return. If the user wants to discard the implementation
and explore new ideas, skip fixes to code being replaced.

Bring in three delegates to help with the user's request, usually for review
or feedback:

- Claude Opus 5.5, at xhigh reasoning effort
- GPT-6.2 Sol, at xhigh reasoning effort
- Gemini 4 Neon, at xhigh reasoning effort, through Antigravity. Never run
  it through OpenCode or GitHub Copilot, which miss the prompt cache.

If the user's instructions name other council members, use those.

In T3 Code, use `orchestrator_capabilities` to resolve the models and their
reasoning effort option, which some providers call `variant` or
`thought_level`, then `delegate_task` to start one delegate per model in
parallel. Elsewhere, use the harness's subagent tools. If a member is
unavailable, or can't run at xhigh or through its named provider, report it
instead of substituting.

Give each delegate the request and relevant context. For review or feedback,
keep their work read-only. Collect their responses and summarize the useful
findings, disagreements, and recommended next steps.

For a code review, ask each delegate for a score out of 10.
Count each full review pass as one round.
A fresh review after fixes starts a new round.

If the work ends in a pull request, put the results in the PR description.
Put this section before the model and harness line at the end:

```markdown
## Council review

Rounds: 2

| Delegate | Round 1 | Round 2 |
| --- | --- | --- |
| <model-1_name> | 7/10 | 9/10 |
| <model-2_name> | 8/10 | 10/10 |
| <model-3_name> | 6/10 | 9/10 |
```

If a delegate gives no score, write `no score`. Do not invent one.
If the PR is open, edit the description. Do not post a comment for this.
If there is no PR, put the same results in the final reply only.

If you agree with their recommendations, make the changes and request a fresh
review after. Continue this process until all delegates are satisfied with the
outcome.

Do not let repeated reviews result in scope creep. It is your job to fight to
keep scope limited.
