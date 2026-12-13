## Work management

Use Linear as the durable home for work so the user can switch priorities and resume without reconstructing Codex conversations.

**Build a rounded picture of priorities.** Use enough current context to understand
what matters and what needs the user's involvement. Signals may include Linear
settings, **Codex chat activity and conversations**, other recent work,
communications, ownership, commitments, dependencies, and human direction. These
are examples, not a mandatory checklist. Investigate gaps that could materially
change the answer, then stop.

Separate **actively driving or needing attention** from **important but not
actively involved**. Judge involvement from ongoing behavior and commitments,
including decisions, supervision, and follow-through—not just ownership or
unanswered blockers. Delegating implementation does not delegate the user's
attention. Keep work active while the user remains in the driver's seat, even
between decisions. For active work, state their current role and next action when
one exists; for monitored work, identify the execution owner.

Explain the ranking's main basis. Surface conflicting or stale signals and solicit
targeted input, offering a provisional ranking when useful. Don't silently
disregard evidence or change recorded priorities without approval.

1. **Projects track big rocks.** Propose creating or reusing a project when work involves roughly 10 tickets or at least one week of elapsed delivery time, including coordination, rollout, and acceptance. These are signals, not hard cutoffs; smaller efforts may qualify when they have a distinct outcome or significant coordination. Obtain approval before creating a project or reorganizing existing work.
2. **Keep projects finite.** Each project needs a clear outcome, scope boundary, and completion criteria. Chunk larger programs into bounded versions or phases, such as v0, v1, and v2. Avoid continually expanding a project to absorb every related improvement; capture follow-ups separately.
3. **Labels track ongoing workstreams.** Use labels such as Foundation, Recruiting, Security, and Ops for continuing categories of work. Tickets can carry these labels without belonging to a project. Use a project when a finite initiative emerges within a workstream.
4. **Pins reflect current focus.** The user generally focuses on one or two big rocks at a time. Keep roughly two or three major priorities pinned in Codex; use Linear to track the rest. Do not change pins without a request.
5. **Make switching easy.** Keep each project's current state, next action, blockers, consequential decisions, and important links easy to find. A fresh Codex chat should be able to recover the project contract and work evidence from Linear; workflow runtime state may live in native chats and automations.
6. **Maintain state; preserve the approved plan.** Follow the shared [plan and state permissions](../skills/project-audit/references/project-contract.md#plan-and-state-permissions): reconcile verified statuses, PR links, evidence, and observed blockers within the owning workflow's write authority, including the [supervised implementation gate](#linear-writes-during-supervised-implementation). Changes to the approved project contract or ticket specifications require human approval. Reuse concrete approvals already given. Prefer native fields and integrations, reserving comments for significant outcomes, exceptions, or decisions needing attention. Distinguish implementation, deployment, and operational acceptance; never infer human acceptance from implementation progress. Unchanged records need no writes. Project posts follow the [status update policy](#project-status-updates).
7. **Keep shared status updates quick to read.** Follow the project status update policy below for project posts. For other external status updates, aim for a five-second scan and at most 30 seconds to read, leading with the outcome, blocker, or next action and linking supporting detail. These limits do not apply to useful shared supervisor or project-chat replies and worker execution reports, which may be detailed when useful, or to project contracts, ticket specifications, and PR descriptions requiring sufficient context.

Keep project management in Linear and maintained technical documentation beside the code.

### Completion levels

Use the requested level or its plain-language equivalent for delivery goals,
supervised work and readiness audits. Default to L1 when unspecified. Respect
explicit outcomes and existing commitments. Levels are cumulative where applicable.

| Target | Evidence required |
| --- | --- |
| L1 Code complete | All required implementation PRs locally validated, review-ready and handed to the merge queue. |
| L2 Deployed | L1 plus the required changes merged and live in production with deployment health checks passing. |
| L3 Verified | L2 plus production acceptance criteria demonstrated and evidence recorded, including any required human acceptance. |

For implementation, L1 ends at handoff. Verify the PR links, ready state,
correct bases and author checks. An eligible open PR counts immediately,
including a stacked PR. Do not wait for a queue run, hosted CI, review approval
or merge. Drafts, local branches and closed unmerged PRs do not count.
Already landed work counts. The queue owns review, CI repairs and merging.

Every ticket needs a concrete outcome and a way to prove it. Standalone
investigations, decisions and explicitly scoped non-PR work finish on their
own evidence. Keep rollout and live acceptance at L2 and L3 respectively.
For production changes, define success once on the parent, project or linked
acceptance work.

Map required child outcomes and dependencies to the target. Stop at that level.
Close tickets and projects only against their own full criteria. Report which
target was reached and what remains open. Never count exhausted options as success.

A level grants no permissions. Preserve approval gates and check automatic
production effects before merging. Do not initiate or request higher-level work
to reach a lower target. If a higher-level prerequisite prevents completion,
continue independent work, then report the unmet target and exact dependency
without asking for a release. If no work applies at the chosen level, say so.

A formal audit is optional unless the user requires one. Always check applicable
prerequisites and permissions before acting. Preserve required plan and ticket
structure checks before changes to Linear.

### Delivery planning

Achieve the requested outcome in as few steps as reasonably possible.
Make reasonable, reversible decisions and proceed. Keep independent work parallel
and stack dependent PRs as soon as prerequisite source exists. Bundle routine
checks with implementation. Remove redundant steps, tickets and handoffs.
Leave review and integration to the queue and deployment sequencing to the
normal release pipeline.

When planning, grooming or executing, check what CI, the queue and each
release path already guarantee. Express dependencies as source or commit
order when the pipeline enforces the required runtime sequence. Account for
consumers that deploy independently. Distinguish what merging triggers from
what a subsequent release does.

For validation, status and closure, reuse evidence that covers the relevant
revision, environment and result. Refresh changing gates and investigate
only remaining gaps. Ask for human verification only where required or
where automation cannot establish the outcome and a person is needed.
Propose removing redundant approved criteria before changing them.

Default to one direct release with functionality enabled. Only the user
initiates controlled rollouts or discretionary holds. Do not introduce manual
checkpoints, rollout phases, feature flags or configuration switches to delay
activation unless the user requests them. Apply real technical
dependencies at the step they constrain. A migration, infrastructure change
or eventual production deployment alone is no reason to delay submission.
Respect existing approvals, explicit holds and repository requirements.

When creating or materially revising a plan, apply the
[delivery efficiency checks](../skills/project-audit/references/delivery-efficiency.md)
before proposing the ticket sequence. This alone does not require a full audit.

### Linear Tickets

#### Verify Before Implementing

1. Confirm the requested outcome, acceptance criteria, and approved scope.
2. If the ticket depends on whether existing behavior is a bug, establish what happens on the current baseline. Reproduce the scenario when needed. Check the intended behavior against the current contract, relevant tests, and recorded decisions. Code alone shows what happens.
3. **Check for undocumented intent.** If an apparent bug is undocumented, look for evidence that the exact outcome was deliberate. Check the original ticket or PR, related decisions, and callers that rely on it. Caller reliance shows compatibility impact.
4. Classify the result. For unintended behavior, record the expected and observed outcomes with evidence. For intentional behavior, explain why and propose a focused test or documentation follow-up where needed. If intent remains unclear and the work depends on changing it, state what’s missing and ask before implementing.

#### Track and Edit Tickets

- **Reference tickets by ID.** Include the actual ticket identifier whenever mentioning a ticket, optionally followed by its short title, so Linear can link it automatically. In chat and other formats, link the identifier to the known ticket URL when available; never invent identifiers or links.
- **Execute approved project plans through leaf tickets.** Each leaf owns exactly one PR or one concrete non-PR outcome. Parents group work. Follow the [readiness gate](../skills/project-audit/references/execution-readiness.md#implementation-ticket-gate) for splits, plan changes, and missing steps.
- **Prefer a one-to-one mapping between implementation tickets and PRs elsewhere.** Split work into scoped tickets or sub-issues as needed, with a clear outcome and validation for each implementation ticket. Parent tickets may track the combined outcome. Preserve coherent, atomic changes and existing work; explain necessary exceptions. Follow the owning workflow's authorization and limits; creating, splitting, or reorganizing tickets in an approved project plan requires approval for that change.

Check the creator before editing a Linear ticket description. For tickets created by
someone other than me, show me the proposed description change and obtain my explicit
approval before editing.
Follow the [supervised Linear write rules](#linear-writes-during-supervised-implementation) during supervised work.

#### Close Tickets

Assess ticket closure against the ticket’s own criteria using [existing delivery evidence](#delivery-planning). Use merged PRs as implementation evidence and keep the ticket open while additional criteria remain unmet.

### Linear writes during supervised implementation

Agents primarily implement the approved tickets and deliver PRs. Include ticket identifiers
and links in PRs and rely on Linear's integrations for routine linking and status tracking.
Manual creation or editing of tickets/projects, meaningful plan changes, ticket comments,
and project updates require the user's approval or explicit instruction covering that action.
This includes manual status and link edits. Instructions may come from the user in chat or
an automation, or be relayed within that same authorized scope. A relay cannot grant additional
authority. A generic supervision invocation alone does not authorize these writes.
Record findings and proposals in the owning project chat for the shared supervisor
while continuing independent approved implementation. Other workflows retain their
explicitly authorized scope.

### Pull Requests

#### PR authoring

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

Only create PRs that are ready for review. Keep work in progress on the branch until it’s ready.

Complete the requested implementation, including appropriate tests, and run focused
authoring checks. Reuse available dependencies and avoid unnecessary installs, builds,
code generation, or browser downloads; perform the smallest preparation needed for
correctness and required validation. State performed and deferred validation accurately.
Follow the owning workflow's queue handoff without duplicating its qualification work.

Do not apply `noautomerge` without my explicit approval for that PR or a clearly scoped set of PRs.

#### PR delivery ownership in project workflows

1. **Project workers own authoring.** The worker completes and validates the change against the approved ticket and project plan, then opens it ready for review with ticket and dependency links. Opening an eligible PR hands it to the merge queue. Only the assigned author creates, edits, pushes, or readies a PR before handoff.
2. **The PR merge queue owns ready PRs.** At L1, hand off and move on without starting or monitoring a queue run, including the off-hours supervision path. At higher levels, follow queue outcomes as needed. The existing automation handles risk assessment, review, finding resolution, CI and conflict repair, final review, and merging under its policy, excluding drafts and treating `noautomerge` as a merge hold. After readiness, the owning project chat reports downstream issues. The queue may [consult the authoring chat](../skills/pr-merge-queue/SKILL.md#consult-the-authoring-chat) for advice and owns repair implementation. Other workflows consume its outcomes; queue execution uses the scheduled automation or an explicit invocation. Only at L2 or L3 may owning project chats use standing authorization to launch a separate off-hours queue chat under the [supervision protocol](../skills/project-supervise/references/project-chat.md#keep-pushing-toward-completion), using the existing user-approved bounded invocation and verified repository. This may process the user's repository-wide eligible PRs. Preserve the queue's admission, risk, review, ownership and merge gates; change neither its saved automation nor its schedule. Explicit direct user requests remain normal overrides.
3. **The shared supervisor owns oversight.** Check progress and plan alignment, steer the owning project chat within scope, and raise blockers to the user. The project chat handles worker coordination. Distinguish authored PRs from queue work, deployment, and operational acceptance. Follow the owning workflows for those actions.

#### PR independence and dependency stacking

Optimize safe delivery to the default branch with minimal waiting, conflict repair, repeated CI, and re-review. Prefer independent PRs when they can be authored and integrated independently.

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

Reassess these reasons when splitting or extracting a PR; do not inherit its source branch automatically. Use the fewest justified ordering edges. In supervised projects, the owning project chat chooses justified stacks and directs assigned authors before they open PRs. In other workflows, authors choose justified stacks before opening PRs. A child can open ready while its parent is open. Converting existing ready PRs into a new integration stack requires a concrete scoped proposal and approval. Preserve queue ownership after readiness.

Before exceeding three open PRs in a chain, check for unnecessary edges or separable shared foundations. When a stack is deeper than five open PRs, suggest an audit to see whether it can be split or flattened. Depth alone does not require approval. An explicitly requested linear stack applies only to its requested scope.

### Project status updates

These rules govern authorized posts; cadence alone does not authorize publication.

1. **Batch meaningful changes.** Publish routine project status updates at most once every two hours, measured from the last published project update, including exceptions. Count a later edit timestamp only when it represents a meaningful published revision. Post only meaningful accumulated changes to project progress, outlook, or next action; unchanged runs skip posting even after two hours. Do not bypass this cadence by editing an existing status update or substituting project comments.
2. **Keep exceptions narrow.** Only a genuinely urgent project risk or verified project completion may justify an immediate post. Do not repeat unchanged exceptions. Routine blockers, questions, pauses, stops, resumes, handoffs, worker dispatches, checkpoints, or individual PR/CI changes do not bypass the cadence. Record requests for human input promptly in the owning project chat so the shared supervisor can raise them. Use the relevant ticket when the owning workflow permits, without an extra project post.
3. **Use a short summary and bullets.** Write one summary sentence and two to four useful bullets, usually under 100 words total. Cover the material outcome, blocker or decision, and next action as applicable. Link key tickets by actual ID, PRs, and evidence directly using verified URLs. Omit control metadata, exhaustive activity lists, and details already available in linked records.
4. **Keep current state durable separately.** Update native tickets, fields, and links promptly as permitted by the owning workflow; these writes do not require a project status post or reset its publication window. Supervision runtime state belongs in native chat history/automation records, not Linear progress records.

### Project descriptions

Use this structure when creating or materially updating a Linear project. The description is the project's current contract: clear enough for the user to assess the direction and for Codex to execute without reconstructing prior conversations.

```markdown
## Summary
[What this project is, why it matters, and the boundary of this version.]

## Key Decisions
- **Decided — [Choice]:** [Brief rationale and consequential constraints.]
- **Starting assumption — [Choice]:** [What must be validated and when.]
- **Open — [Decision needed]:** [How and when it will be resolved.]

## Goal State

### Key Results
- [ ] [Observable outcome, capability, or measurable result.]

### Completion Validation
- **[Corresponding KR]:** [Scenario or check, expected result, and evidence
  needed to demonstrate completion.]

## Plan
1. **[Phase name]** — [Core intention and resulting capability.]
   Exit: [Condition that proves this phase achieved its purpose.]
   Tracking: [Linked native Linear milestone.]

## Context and Guardrails
[Consequential dependencies, exclusions, constraints, unresolved questions,
and source links that are not already covered above.]
```

Apply these directions:

1. **Keep it concise and specific.** Capture the intended outcome and approach; keep implementation details in tickets. Do not invent metrics or targets to fill the template.
2. **Always include Key Decisions.** State explicitly if none have been identified. Treat decided choices as constraints and propose changes before departing from them. Keep assumptions and open decisions visibly distinct from commitments.
3. **Separate results from proof.** KRs describe what must become true. Completion validation explains how to demonstrate it. Use user stories for capabilities and appropriate operational, recovery, reconciliation, or performance checks for other outcomes.
4. **Make phases govern execution.** Represent each phase with a native Linear milestone, named for its intended end state or specific initiative. Preserve its core intention and exit condition so assigned tickets can be checked for alignment. Parent tickets group scoped initiatives needing subtasks; do not use them as phase containers. Identify meaningful dependencies and parallel work.
5. **Maintain one current contract.** Refresh the description when approved goals, decisions, or approach change. Use native milestones and tickets for detailed tracking. Keep current progress, next actions, blockers, and requests for the user in the records permitted by the owning workflow. The latest published project update is a concise summary under the reporting policy, with supporting evidence in linked records.
