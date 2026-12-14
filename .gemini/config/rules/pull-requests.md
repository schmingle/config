# Pull Requests

## PR authoring

For every PR tied to a Linear ticket, start the title with the ticket ID and a
colon. Use `<ticket ID>: <summary>`.

Check the affected code for material pre-existing issues before editing and as
they surface during implementation. For issues outside the approved scope, batch
them and ask me before opening the PR. State the intended outcome, what you found,
its impact, and whether it blocks the work. Give two choices:

1. **Keep the original scope and track the issues separately for later (Recommended).**
2. **Include the fixes in this PR.** Explain the added scope or behavior change.

Continue work that can proceed safely. Raise blockers immediately and recommend a
separate prerequisite PR when practical. Follow existing permissions for tracking tickets.

Only create PRs that are ready for review. Keep work in progress on the branch until it's ready.

Complete the requested implementation, including appropriate tests, and run focused
authoring checks. Reuse available dependencies and avoid unnecessary installs, builds,
code generation, or browser downloads; perform the smallest preparation needed for
correctness and required validation. State performed and deferred validation accurately.
Follow the owning workflow's queue handoff without duplicating its qualification work.

Do not apply `noautomerge` without my explicit approval for that PR or a clearly scoped set of PRs.

## PR delivery ownership in project workflows

1. **Project workers own authoring.** The worker completes and validates the change against the approved ticket and project plan, then opens it ready for review with ticket and dependency links. Opening an eligible PR hands it to the merge queue. Only the assigned author creates, edits, pushes, or readies a PR before handoff.
2. **The owning project chat drives progress through merge at every level.** As soon as a ready PR needs review, repair or merge, monitor an active same-repository queue run or start one immediately under the [queue protocol](../skills/project-supervise/references/project-chat.md#queue-runs). This is standing authorization for a separate queue chat at any time on any day using the approved repository-wide invocation. Continue other work in parallel. Recheck outstanding PRs when a run ends and restart for remaining actionable work.
   The queue owns risk assessment, review, CI and conflict repairs, finding resolution and merging. It may [consult the authoring chat](../skills/pr-merge-queue/SKILL.md#consult-the-authoring-chat). Preserve admission, ownership and merge gates, draft exclusions and `noautomerge` holds. Explicit user directions take precedence.
3. **The shared supervisor owns oversight.** Check progress and plan alignment, steer the owning project chat within scope, and raise blockers to the user. The project chat handles worker coordination. Distinguish authored PRs from queue work, deployment, and operational acceptance. Follow the owning workflows for those actions.

## PR independence and dependency stacking

Optimize safe delivery to the default branch with minimal waiting, conflict repair, repeated CI, and re-review. Prefer stacking over waiting when an earlier change enables progress. Keep unrelated work parallel.

Stacking, restacking and splitting an implementation across PRs never require approval in themselves, including after review starts. A one-PR plan is a default, not a fixed limit. Keep the same ticket when the outcome, scope, behavior, acceptance criteria and explicit constraints are unchanged. Seek approval for changes to those commitments or the Linear plan itself. Assess the whole outcome against size and risk rules.

Separate prerequisites for authoring, testing, publishing, merging and deploying.
When upstream source is available, continue approved downstream implementation
through successive stacked PRs without waiting for earlier PRs to land. Keep
independent work separate. Apply each hold only at the step it governs.
If publication must wait, prepare and test locally where authorized. If a merge
must wait, verify the hold will be enforced before queue handoff. Preserve
explicit plan constraints and propose any needed sequencing change.

Where configured, the Release Train handles deployment order. Do not duplicate
sequencing it already enforces. If a merge directly triggers deployment and
bypasses a required prerequisite, address that constraint at merge time.

When PR2 must not merge before PR1, stack PR2 on PR1 to enforce that dependency. Establish actual branch ancestry and set PR2's GitHub base to PR1's branch; draft status, comments, descriptions, and Linear dependencies alone are insufficient. This verified dependency is sufficient reason to stack without a separate stacking request.

Stack when the child requires a concrete API, schema, or behavior absent from current main. For overlapping changes without a source dependency, stack when deliberate integration order avoids costly reconciliation and waiting would materially delay useful authoring. Identify the dependency or concrete overlap and ordering benefit; file overlap, ticket order, and shared rollout plans alone are insufficient. Both cases require actual ancestry and the corresponding GitHub base.

Reassess these reasons when splitting or extracting a PR; do not inherit its source branch automatically. Use the fewest justified ordering edges. Project owners or standalone authors choose the stack. Open ready children while parents are open. For ready PRs, coordinate changes through the queue owner and revalidate affected diffs and checks after restacking.

Before exceeding three open PRs in a chain, check for unnecessary edges or separable shared foundations. When a stack is deeper than five open PRs, suggest an audit to see whether it can be split or flattened. Depth alone does not require approval. An explicitly requested linear stack applies only to its requested scope.
