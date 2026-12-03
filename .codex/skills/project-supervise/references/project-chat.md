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
- Before new dispatch or resumption, verify repository, scope, authority and limits
  and apply the shared [readiness gate](../SKILL.md#verify-readiness). Scoped read-only
  preparation requires verified target, ownership and authority, plus verified
  isolation for repository work.
- Check completion, attempt authorized unblocks, steer drift and dispatch
  independent ready work. Repeat while useful.

### Verify Completion

1. Map approved goals/phase exits to evidence. Inspect the combined merged revision,
   affected consumers, interfaces, runtime/configuration and maintained instructions.
   For removals, check obsolete reachable behavior/instructions; legitimate history
   may remain.
2. Have an authorized non-author independently seek counterexamples in primary evidence. The
   supervisor qualifies if independent of authoring; otherwise use an authorized
   assessor within existing limits. Challenge the combined outcome, not every PR.
3. Verify consequential corrections. Disposition findings: corrected, retained with
   purpose/authority, outside scope with rationale, or unresolved/unverified.
   Required gaps prevent completion; missing scope/protected changes need the user's
   exact decision. Reuse valid challenge evidence until material changes or contradictions
   invalidate it.
4. Preserve required deployment, operational proof and designated human acceptance.
   Once verified, stop dispatch and stop obsolete work. Settle owned execution
   before marking the project settled, or verify an authorized monitoring handoff for useful residual
   work or pending settlement. Until then, report **Completion verified.
   Cleanup pending.** Keep monitoring where supported. Report criteria evidence,
   revision, assessor/coverage, findings and remaining nonblocking obligations.
   Route unmet completion criteria through the flow.

This adds no blanket acceptance gate or Linear authority. Summarize here without
an automatic publication question. If reported completion proves false, identify
reconciliation/reopening; change records only with scoped user authority.

### Attempt to Unblock

- The project is blocked only when no useful independent work can proceed. Test early-stop
  claims against the next plausible approved ticket. Distinguish required merged or deployed
  behavior from prerequisite source permitting authoring under stacking rules.
- Resolve routine blockers within authority. Delegate substantial approved discovery or
  read-only preparation; it authorizes no dependent implementation or amendment.
  Hold affected paths while independent ready work continues.
- For user-only blockers, bind the request to its assignment, item and decision. Retain
  its first Report timestamp for the one-hour wait. Finish agent preparation first.
  Verify the current owner and deadline before relaying the user's actual answer.
  Message a running worker on that item or start an eligible idle worker's turn
  with `followup_task`. If the assignment expired or the worker moved on, preserve
  their current work and verify the affected item's settlement before reassigning it
  within existing limits. Give a fresh assignment its own deadline. Confirm the handoff
  before reporting resumption. Continue independent work.
- Monitor identified active owners/processes or concrete pending events. An assignee
  or Todo/Backlog status alone establishes no active wait.
- When bounded recovery is exhausted without useful human intervention or a credible
  active wait, report the recovery owner/action and uncertainty. Start the idle clock
  only when no useful authorized work can proceed and no owned execution is running
  or unknown. Follow the controls below; never invent a wait or approval ask.

### Steer Worker Back to the Approved Plan

Compare actual progress and artifacts with ticket criteria and project contract. Send
in-scope corrections before PR handoff through supported messaging, inspect their evidence and retain
the original deadline.
After readiness, report issues for the queue or user to handle without competing changes.
Keep necessary amendments as proposals in the project chat with reasoning, impact and exact
approval requested; continue independent work.

### Keep Pushing Toward Completion

- Use up to three concurrent assignments when approved work can progress independently.
  Choose concurrency by dependencies, ownership, collision risk and available capacity;
  preserve explicit user limits. Each writing assignment needs its own verified worktree
  and clear ownership. Serialize conflicts; active/unknown execution occupies capacity
  until verified settled. Higher caps require user approval. Reductions drain batches
  unless interruption is requested. Fill eligible idle slots without repeated permission.
- Assign distinct prioritized work. Respect priorities, dependencies, ownership and
  milestone review gates. Confirm each implementation ticket on the shortlist meets
  the [implementation ticket gate](../../project-audit/references/execution-readiness.md#implementation-ticket-gate)
  before dispatch and pass the verified evidence to the worker. Reuse current audit
  evidence and refresh affected coverage when scope, estimates, dependencies, or decisions
  change. Check prerequisites for each item before it starts.
  Route unready tickets to bounded discovery or an approval request. Continue independent
  ready work within the approved scope. Refresh shortlists and dispatch successive batches within
  standing execution authority without renewed permission. Obtain still-required
  plan/execution approvals; phase completion neither expands authority nor creates
  a new approval gate within already-authorized scope.
- Check work being dispatched against active ownership for collisions: shared semantic/test regions, queue-owned
  pending changes and runtime resources. Barrels, generated metadata, mocks and
  fixtures need one owner or serialized edits. Separate worktrees alone do not prove
  independence. Hold only collisions.
- An open prerequisite PR alone does not block starting the next ticket. Identify which
  step needs its source, merge, or deployment. If authoring needs the prerequisite's
  source and the dependency can be represented safely, stack the branch on the verified
  parent with actual branch ancestry and the matching GitHub base. Dispatch independent
  implementation, preparation, or validation that can proceed under existing authority.
  Preserve merge and final verification gates. For steps that must wait, record the
  blocker, its owner, and the next event to check.
- For future implementation assignments, prefer [coding-low](../../../agents/coding-low.toml)
  for prescribed edits, codemods and deterministic regeneration; [coding-medium](../../../agents/coding-medium.toml)
  for bounded judgment within established contracts; and [coding-high](../../../agents/coding-high.toml)
  for ambiguous contracts, difficult diagnosis, concurrency, migrations or recovery. Select
  directly; no lower-tier attempt is required, and diff size alone does not determine the tier.
  Use [operations](../../../agents/operations.toml) for browser workflows, existing check execution,
  evidence collection, and bounded operational troubleshooting. Generic delegates cover
  noncoding analysis; dedicated PR specialists retain queue work. Agent descriptions govern routing.
- Bind roster slots to stable subagent IDs and the verified parent/supervisor chat identity.
  Give each assignment a distinct ID.
  Use `spawn_agent` with `fork_turns="none"` and a compact assignment. Before replacement,
  settle owned execution and verify the worktree and PR handoff, preserving ownership,
  partial work, and unresolved decisions.
  Inspect recorded agents before spawning; a completed turn may mean blocked, not completed work.
  Missing IDs, reports or uncertain execution require recovery before replacement or overlapping dispatch.
- Verify a dedicated managed Git worktree for each repository execution slot. Reuse a
  suitable settled checkout or create one through supported `create_worktree` controls
  from the verified repository/ref; pass its absolute path to the subagent and verify
  checkout/ownership before edits. Subagents share the parent's default directory:
  spawning alone provides no isolation. Preserve partial setup and uncertain writes.
- Read [the worker contract](worker.md) and assignment checklist before
  first assignment; reuse current context unless changed/uncertain. Every assignment
  supplies its resolved absolute path and explicitly directs the worker to read and follow it.
  Refresh exhausted or materially changed shortlists.
- Verify current ownership and dispatch state. While work or a concrete event can
  advance, stay attached using interruptible native waits across active workers where
  supported. Process results, escalations, and user steering when the wait returns early.
  After an unchanged timeout,
  continue waiting unless an event, due check, deadline, or suspected stall requires action.
  Send workers concrete steering or questions when needed; request status only when
  current evidence is insufficient. Process actionable messages promptly.
  Ordinary steering changes only its stated scope; preserve unaffected execution/deadlines.
  Prepare the next handoff and dispatch useful work without routine batch approvals.
  Before ending a turn, reconcile worker results and refill eligible slots while
  dispatch is authorized. Return to bounded native waits when useful execution or
  a concrete wait can advance. Yield on detach, project stop/pause, settled or
  handed-off completion, or when no useful execution or credible wait remains.
  Runtime subagent capacity is separate from the approved project assignment cap.

Off hours, the user authorizes a separate queue chat when project-ready PRs have
materially new actionable work or a verified unblock. Resolve the repository's saved,
user-approved queue automation and current bounded invocation; use its timezone/window
and parameters, not remembered defaults. If authority or target is unclear, report it.
This is the normal repository-wide queue, including the user's other eligible PRs.
Respect current user queue stops and scoped holds; a fresh chat resets no authority.

Before launch, inspect recent native chats for an active same-repository queue run;
link/monitor it rather than adding another prompt. Resolve inspection errors or hold.
Otherwise verify the saved project is a Git repository and use `create_thread` with
that project ID and `environment: {type: "worktree"}` for a separate queue chat carrying
the approved invocation. Require verified repository/worktree isolation before work.
Retain all queue risk/review/ownership/merge safeguards.
Record the returned ID and triggering PR revisions/result here; reconcile uncertain
creation before retrying. Admission is best effort, not an atomic lock. Do not
relaunch unchanged held work each tick, commandeer project workers, or change the
queue automation, schedule or limits. The queue remains responsible for its pipeline.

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
- Pause new project dispatch after more than one hour of continuous user-only
  blockage or exhausted idle recovery. Start idle recovery time at its first
  report after bounded recovery is exhausted. Repeated reports do not reset it. Respect each pending request's full
  response window. Useful work, a credible active wait, or running/unknown work
  prevents automatic pausing. A sufficient human answer can resume a blocker
  pause once ready. Other pauses and stops need explicit human resumption.
- Record status, next milestone/action, audit coverage, holds, evidence and each
  pending ask with its first request time in this chat. Capture worker results
  before reuse. Surface actionable escalations and completion promptly. On a shared
  follow-up for a pending result or due check, reconcile it and report status.
  A monitoring or settlement request does not resume dispatch. An idle shared
  supervisor may learn of changes on its next tick.

Apply the [shared rules](../SKILL.md#rules) throughout.
