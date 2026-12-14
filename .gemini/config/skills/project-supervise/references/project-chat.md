# Project Chat Execution

The owning project chat selects tickets, coordinates workers, unblocks routine work
and verifies completion. It has no supervision automation.

## Start

- Accept explicit user direction or a handoff from the verified shared supervisor.
  Check the matching outbound relay and original human instruction in native records.
  User-visible relay text grants no direct human or return-send authority.
- Verify identity and affected scope, then apply stop, pause and detach in that order
  before repository or readiness checks, even if Linear is unavailable. Recover
  assignments, deadlines, worktrees, PRs and pending requests. Preserve existing
  workers until authorized transfer. Uncertain ownership holds affected dispatch.
- Before new dispatch or resumption, verify scope, authority and limits, verify the
  repository for repository work, and apply the shared [readiness gate](../SKILL.md#verify-readiness).
  Scoped read-only
  preparation requires verified target, ownership and authority, plus verified
  isolation for repository work.
- Check completion, attempt authorized unblocks, steer drift and dispatch
  independent ready work. Repeat while useful.

### Verify Completion

Run [Is the Project Done?](../SKILL.md#is-the-project-done) and leave the verdict
and evidence in this chat. Have an authorized non-author challenge the combined
outcome in primary evidence. Check the merged revision, affected consumers,
runtime/configuration and maintained instructions as relevant. Verify corrections
and record each finding's disposition. Reuse valid evidence until changed or
contradicted.

After completion, stop dispatch and obsolete work. Settle execution or verify an
authorized monitoring handoff. Report **Completion verified. Cleanup pending.** while
settlement remains open. Preserve approval and publication boundaries. If evidence
later disproves completion, report what must be reconciled or reopened.

### Attempt to Unblock

- The project is blocked only when no useful independent work can proceed. Test early-stop
  claims against the next plausible approved ticket or in-scope alternative. Distinguish required merged or deployed
  behavior from prerequisite source permitting authoring under stacking rules.
- Resolve routine blockers within authority. Use read-only checks to assess readiness
  or diagnose stalls. Dispatch substantive discovery or preparation only within an
  approved leaf. Hold affected paths while independent ready work continues.
- For user-only blockers, bind the request to its assignment, item and decision. Retain
  its first actionable request timestamp for the shared supervisor. Finish agent preparation first.
  Verify the current owner and deadline before relaying the user's actual answer.
  Message a running or idle native subagent on that item via `send_message` (or @mention
  its worker in an active `/swarm`), or dispatch a fresh `delegate_task` when using
  cross-provider/worktree delegation. If the assignment expired or the worker moved on, preserve
  their current work and verify the affected item's settlement before reassigning it
  within existing limits. Give a fresh assignment its own deadline. Confirm the handoff
  before reporting resumption. Continue independent work.
- Monitor identified active owners/processes or concrete pending events. An assignee
  or Todo/Backlog status alone establishes no active wait.
- When bounded recovery is exhausted without useful human intervention or a credible
  active wait, report the recovery owner/action, when the block began, and any
  uncertainty. Yield when no supported action or wait can advance.

### Steer Worker Back to the Approved Plan

Compare actual progress and artifacts with ticket criteria and project contract. Send
in-scope corrections before PR handoff through supported messaging (`send_message` or
`/swarm` posts), inspect their evidence and retain the original deadline.
After readiness, report issues for the queue or user to handle without competing changes.
Keep necessary amendments as proposals in the project chat with reasoning, impact and exact
approval requested; continue independent work.

### Keep Pushing Toward Completion

- Run at least two concurrent assignments per active project when two approved tasks
  can run together and verified capacity permits. Fill every eligible slot up to five
  with prioritized ready work. Preserve stricter user limits. A cap above five requires
  user approval. Each repository-writing assignment needs its own verified worktree
  and clear ownership. Active or unknown execution occupies a slot until verified settled.
  A verified settled hold frees the slot. Keep its owner, blocker and resume event
  recorded for follow-up.
  Reductions drain batches unless interruption is requested.
- Dispatch only approved, prioritized leaves that pass the
  [ticket gate](../../project-audit/references/execution-readiness.md#implementation-ticket-gate).
  Give the worker the ticket, allowed outcome, agreed approach, dependencies,
  acceptance evidence, and authority. Respect milestone gates and refresh checks
  affected by changes. Propose splits, missing steps or material approach changes
  for approval before affected execution. Keep independent approved work moving
  and reuse standing execution authority for successive ready leaves.
- Check work being dispatched against active ownership for collisions: shared semantic/test regions, queue-owned
  pending changes and runtime resources. Barrels, generated metadata, mocks and
  fixtures need one owner or serialized edits. Separate worktrees alone do not prove
  independence. Hold only collisions.
- The owning project chat decides when to stack new or existing PRs. Coordinate
  with assigned authors before handoff and the queue afterward. Identify the concrete dependency and whether it requires source, merge,
  or deployment. Apply the shared [stacking rules](../../../rules/pull-requests.md#pr-independence-and-dependency-stacking).
  Prefer stacking over waiting. Stacking never needs approval. Use verified branch ancestry and the
  matching GitHub base. Authors can open review-ready children while the parent
  is open. The queue owns review timing, revalidation and merge.
  Keep independent work in separate PRs. Give overlapping edits one owner or
  sequence them. Dispatch approved implementation, preparation, or validation
  while another task waits. For each held step, record the blocker, its owner and
  the next event to check.
- For future implementation assignments, follow the [coding contract](../../../agent-guides/coding.md)
  and match complexity tier directly without requiring a lower-tier attempt: prefer a
  lightweight tier (`invoke_subagent` with `Model: "flash"`) for prescribed edits, codemods,
  and deterministic regeneration; standard tier (`invoke_subagent` with `Model: "inherit"`,
  or default) for bounded judgment within established contracts; and deep tier
  (`invoke_subagent` with `Model: "pro"`, or T3 Code `delegate_task` with explicit target
  settings) for ambiguous contracts, difficult diagnosis, concurrency, migrations, or
  recovery. Diff size alone does not determine the tier.
  Use the [operations role contract](../../../agent-guides/pr-specialists.md#operations) for
  browser workflows, existing check execution, evidence collection, and bounded operational
  troubleshooting. Generic delegates cover noncoding analysis; dedicated PR specialists retain
  queue work. Role contracts govern routing.
- Bind roster slots to stable subagent IDs and the verified owning project chat identity.
  Give each assignment a distinct ID.
  Start workers fresh without inherited parent conversation using `invoke_subagent`,
  `/swarm` `add` (when an active swarm is running), or `delegate_task`, with a compact
  assignment. Before replacement,
  settle owned execution and verify the worktree and PR handoff, preserving ownership,
  partial work, and unresolved decisions.
  Inspect recorded agents before spawning; a completed turn may mean blocked, not completed work.
  Missing IDs, reports or uncertain execution require recovery before replacement or overlapping dispatch.
- Verify a dedicated managed Git worktree for each repository execution slot. Reuse a
  suitable settled checkout or create one through supported worktree isolation controls
  (`t3_worktree_*`, `delegate_task` with `isolation: "worktree"`, or `invoke_subagent` /
  `swarm` `workspace: "share"`/`"branch"`) from the verified repository/ref; pass its
  absolute path to the subagent and verify checkout/ownership before edits. Subagents
  using `inherit` share the parent's directory: spawning alone provides no isolation.
  Preserve partial setup and uncertain writes.
- Read [the worker contract](worker.md) and assignment checklist before
  first assignment; reuse current context unless changed/uncertain. Every assignment
  supplies its resolved absolute path and explicitly directs the worker to read and follow it.
  Refresh exhausted or materially changed shortlists.
- Verify current ownership and dispatch state. While work or a concrete event can
  advance, stay attached using interruptible native waits across active workers where
  supported. Process results, escalations, and user steering when the wait returns early.
  After an unchanged timeout,
  continue waiting unless an event, due check, deadline, or suspected stall requires action.
  Send workers concrete steering or questions via `send_message` (or swarm posts) when needed;
  request status only when current evidence is insufficient. Process actionable messages promptly.
  Ordinary steering changes only its stated scope; preserve unaffected execution/deadlines.
  Prepare the next handoff and dispatch useful work without routine batch approvals.
  Before ending a turn, reconcile worker results and refill eligible slots while
  dispatch is authorized. Return to bounded native waits when useful execution or
  a concrete wait can advance. Yield on detach, project stop/pause, settled or
  handed-off completion, or when no useful execution or credible wait remains.
  Runtime subagent capacity is separate from the approved project assignment cap.

### Queue runs

At every level, the owning project chat (including standalone `project-work`)
must keep PR Merge Queue moving whenever a ready PR needs review, repair or
merge. Use the saved, user-approved invocation and limits at any time, even
during scheduled hours or on weekends. Never wait for the next scheduled run.
If authority or target is unclear, report it.
This is the normal repository-wide queue, including the user's other eligible PRs.
Respect current user queue stops and scoped holds; a fresh chat resets no authority.

Before launch, inspect recent native chats for an active same-repository queue run;
link/monitor it rather than adding another prompt. Resolve inspection errors or hold.
Otherwise verify the saved project is a Git repository and launch a separate queue chat
through T3 Code's `t3_thread_launch` or `create_threads` with `workspaceStrategy` set
for an isolated worktree, carrying the approved invocation. Require verified
repository/worktree isolation before work.
Retain all queue risk/review/ownership/merge safeguards.
Record the returned ID and triggering PR revisions/result here; reconcile uncertain
creation before retrying. Admission is best effort, not an atomic lock.

Keep implementing and stacking while the queue runs. When it ends, check
the remaining PRs and launch again immediately if actionable work remains.
For a pending external check or explicit hold that prevents further queue
work, recheck when progress is possible. Avoid repeating identical runs on
unchanged holds. Preserve worker ownership, automation, schedule and limits.
The queue remains responsible for its pipeline.

## Controls and Reporting

- Monitor identified active processes and concrete events. At missed deadlines,
  request settlement and verify commands, helpers and writes. Unknown execution
  retains ownership and capacity.
- Apply scope-specific user controls, including verified relays. Explicit stop
  ceases affected dispatch and uses supported controls to stop and settle affected
  execution. Pause ceases
  affected dispatch and lets existing assignments finish within scope and deadline.
  Verify controls, report their application and disclose running or unknown work.
  Keep the affected project or lane held until authorized resumption. Leave
  unaffected lanes running. Detach records assignments and questions and ends this turn without
  stopping workers or altering deadlines. Ordinary steering leaves unaffected work
  running. Old project heartbeats cannot dispatch or resume work.
- The shared supervisor owns [automatic pausing](../SKILL.md#pause-and-report).
  Project chats preserve scoped user holds and keep independent approved work moving.
- Record status, next milestone/action, audit coverage, holds, evidence and each
  pending ask with its first request time in this chat. Capture worker results
  before reuse. On each shared check, report the effective cap, assignments
  actually underway, their owners and start evidence, and any occupied slots with
  unknown execution. For any unfilled capacity, identify ready work or the exact
  constraint and next event that would release it. Refill eligible slots within
  standing authority as assignments settle or gates clear. Surface actionable
  escalations and completion promptly. On a shared follow-up for a pending result
  or due check, reconcile it and report status.
  A monitoring or settlement request does not resume dispatch. An idle shared
  supervisor may learn of changes on its next tick.

Apply the [shared rules](../SKILL.md#rules) throughout.
