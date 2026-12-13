# Visual production

Use this when one visual direction will shape a collection, such as a game
world, character roster, or illustrated set. A large mechanical conversion,
bug fix, or content update that preserves an approved look can use the
ordinary workflow. Keep one main session and the same project orchestrator.

## Assign the work

Unless the user specifies otherwise, use these `delegate_task` targets.

- Art direction, showcase creation and independent visual review — Astra 6.3 xhigh
  `{"providerInstanceId":"codex","model":"gpt-6.3-astra","options":{"reasoningEffort":"xhigh"}}`
- Batch production and integration — Astra 6.3 high
  `{"providerInstanceId":"codex","model":"gpt-6.3-astra","options":{"reasoningEffort":"high"}}`

Honor user limits on models, effort, delegation, concurrency and approvals.
Name one worker as art director with responsibility for the whole scene
and authority to reject work that misses the look. They can also build the
showcase. Use specialists for narrowly defined pieces as needed. Only the
orchestrator dispatches workers. All workers report to the orchestrator.

Give each worker the original references or accessible paths, allowed
sources, viewing conditions, owned files, performance constraints and the
current phase's stopping point. Tell them to load relevant skills, including
`game3d` for 3D game art when available. If an approved example already
matches the brief and viewing conditions, use it as the benchmark and
proceed to small batches. Respect any pending user decision.

## Establish the look before scaling

1. **Art direction.** Have the art director open the references and current
   output and choose a small sample that exposes the hard decisions. For a
   driving game, that might be one driver, one vehicle, a roadside stop and a
   held prop together. Ask for distinct silhouettes or finishes if the look is
   uncertain. The director chooses one and records the visual decisions,
   shared materials, deliberate variations and repeatable camera or action.
2. **Showcase.** Have the art director or an integration worker put that
   slice in the real product early. Require matched captures at normal
   viewing size, plus motion when relevant. Review the composition as a
   whole. Inventory, compatibility work and independent technical prep may
   proceed alongside it. Hold production that would multiply an unproven choice.
   Have the art director judge the integrated result against the references.
3. **Independent critique.** Start a fresh read-only review with
   `delegate_task`, `role: "review"`. Give the original brief, references
   and actual outputs. Have the reviewer inspect the visuals before reading
   the builders' conclusions. Request a verdict on whether the look is
   ready to repeat, the most important visible gaps, the evidence for
   each and what a successful revision should show. Compare character,
   materials, lighting, composition, motion and readability where relevant.
   Passing tests establish technical readiness only. If the user permits
   only one worker for the entire job, use a separate critique pass for
   each review and label it self-review.
4. **Revise.** Route concrete findings to the responsible workers. Have
   them reproduce the same views after changes. Use a new review task for
   each independent recheck. Keep the accepted images, motion, settings
   and remaining tradeoffs together so later workers can reproduce the
   result. Missing views or unresolved visual errors hold up expansion.
   If a constraint prevents a fix, explain the tradeoff to main.

## Decide and expand

When the art director and review agree the look is ready, continue autonomously
unless the user or project requires approval. For requested sign-off, send
main the representative views, tradeoffs and one decision question. Wait
for explicit approval before expanding. A revision request goes back to
the showcase phase. Resume from the last accepted checkpoint after a handoff.

Then assign small batches in parallel where ownership is clear. Pass every
artist the same accepted evidence and shared art decisions. Have one worker own the combined
result, including lighting, camera and staging. Compare the first integrated
example from each new family with the benchmark before multiplying it.
Return drift to the artist while the work is still editable.

Before final packaging or handoff, repeat the independent critique and
revision process on the combined result. Check representative variants,
interactions and transitions. Have the integration worker run checks and verify
the delivered build retains the intended look. Report any missing evidence
or unresolved differences to main. Keep routine milestones internal.
