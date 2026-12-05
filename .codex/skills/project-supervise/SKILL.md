---
name: project-supervise
description: Supervise approved Linear projects from one shared chat or advance approved work in its owning project chat. Run only when explicitly invoked; configuration work does not start supervision.
disable-model-invocation: true
---

# Project Supervision

One shared supervisor keeps multiple projects moving. Each existing project chat
owns its context, worker coordination and execution.

## Parameters

For shared supervision, omitted options reuse saved values or the defaults on
first setup. Validate overrides before changing the schedule.

- `interval=15`: Positive whole minutes between check-ins.
- `projects=auto`: Discover eligible projects. Supply an ordered list of Linear
  project or Codex chat links to supervise only those projects. Set `projects=auto`
  explicitly to clear a saved list.

## Flow

1. **Resolve Scope.** Immediately hold affected shared dispatch on stop or pause.
   Use the verified native owner binding to relay the exact user control when
   authorized, even during a Linear outage. Verify application and settlement for
   stops, and report failed delivery or unknown work. Keep the stated scope held
   until authorized resumption. Do this before routine discovery or audits.
   In the designated shared supervisor chat, resolve effective parameters through
   [Shared Heartbeat](#shared-heartbeat) and check the active window before selecting
   projects. Use the ordered
   list or, in discovery mode, find active Linear projects with verified contract
   audit evidence and match them to existing chats by Linear links and recorded
   ownership. Keep known projects in scope until completion and settlement are
   verified or the user removes them. If one drops out of discovery, look it up by
   its verified identity and check any completion claim. Project chats have no heartbeat.
   For explicit execution in an owning project chat or a verified handoff to it,
   follow [Project Chat Execution](references/project-chat.md).
2. **Verify Readiness.** Apply stops and pauses first. Verify contract, readiness,
   ownership and standing execution authority before starting or resuming work.
3. **Keep Pushing Toward Completion.** Inspect compact native status and targeted
   evidence. Apply [Is the Project Done?](#is-the-project-done) to apparent
   completion. Otherwise verify and advance the next meaningful approved step,
   or establish why no work can proceed.
4. **Pause and Report.** Check whether to pause the shared heartbeat, then report.

### Shared Heartbeat

Resolve each setting from current overrides, then the verified saved heartbeat,
then defaults on first setup. A direct user invocation in the verified shared
supervisor chat creates its single heartbeat or reuses it by ID through the
supported automation control. Hold setup and affected shared dispatch if ownership
is ambiguous or a competing schedule can still dispatch. Report the competing
schedule and reconcile existing work without interruption.
Preserve explicit pauses unless the user directs resumption. Save only the current
skill invocation and effective parameters in the prompt. Verify binding, cadence,
settings and state. A tick verifies its active binding and settings before
dispatch. Only the [pause rules](#pause-and-report) can change it on a tick.

Run scheduled supervision Monday through Friday, from 6 a.m. inclusive to
10 p.m. exclusive in `America/Chicago`. When setting up or updating a heartbeat,
use a recurrence that respects this window when supported. On every tick, check
local time before discovery and again before dispatch or notification. Outside
the window, skip routine supervision and use the quiet heartbeat outcome. Leave
the heartbeat enabled so the next in-window tick can resume. Preserve existing
work, explicit pauses and stops. Direct user instructions still apply.

Reuse direct human authorization for scoped coordination and decision relays to
verified owning chats. If cross-chat authority cannot be verified for a target,
report it and continue independent authorized work.

### Verify Readiness

Use [project-audit](../project-audit/SKILL.md) in read-only scope for separate contract
sufficiency and execution readiness verdicts. Reuse verified evidence and refresh
affected coverage on material changes or uncertainty. Verify the
[implementation ticket gate](../project-audit/references/execution-readiness.md#implementation-ticket-gate)
before dispatch: tickets are M or smaller with verified estimates, clear scope,
prerequisites and validation. Hold affected work and continue independent approved
work. Scoped preparation grants no implementation or plan change. Discovery or a
ready verdict alone grants no execution authority.

### Is the Project Done?

Run this check before declaring completion, recommending or applying closure,
or requesting final acceptance. The owning project chat assembles evidence. The
shared supervisor checks primary sources before endorsing the result.

1. Read the current approved Linear contract, including goals, exit criteria,
   decisions, all milestones, and the complete paginated ticket inventory.
   For an explicitly supervised workstream without a Linear project, use its
   approved scope and tracked work. Missing coverage leaves completion unverified.
2. Map each criterion and milestone to evidence. Reconcile every ticket's
   disposition. Verify required acceptance criteria, including for tickets marked
   Done, canceled or duplicate. Unfinished required work blocks completion.
   Nonblocking deferrals or exclusions need evidence and authority. Verify
   required deployment, operational proof, and non-author challenge of the
   combined result. An unresolved material finding blocks completion. A finished
   batch, passed review, or closed milestone alone is insufficient.
3. Report the verdict and evidence. If a required criterion or disposition is
   missing, keep the project open and advance the next approved step. Request
   final acceptance only when the other requirements are satisfied. If required,
   verify and cite the designated human’s acceptance in the owning chat before
   declaring Done. Closure and other Linear writes require separate authority.

### Keep Pushing Toward Completion

- Before reporting an unfinished project, verify the next useful step. If it is
  ready, authorized and idle, have the owning chat start it and confirm pickup.
  If the critical path is blocked, test a plausible in-scope alternative or find
  independent approved work. Mark the project Blocked only after bounded recovery
  leaves no useful path. Name the evidence, attempts, owner and resume condition.
  An expected wait needs a verified event and next check. Ask the user only
  for a specific action or decision that changes what can proceed.
- At a milestone boundary, verify its exit criteria and identify the next
  milestone, if any, in the same turn. Continue ready work already authorized. If entry
  needs approval, hold that milestone, report the approval needed, and keep
  independent approved work moving.
- Leave useful execution and expected waits alone. When an idle or stalled project
  can advance, send its verified owning chat one scoped nudge to select and start
  eligible work. Ask it to check independent work during a critical-path wait.
  Verify pickup or queuing before retrying and follow the next milestone. Silence
  proves neither a stall nor completion. Wake a yielded owner when a verified event,
  pending result, due check, deadline or cleanup can advance. When paused, limit
  the handoff to authorized monitoring or settlement. Deduplicate by event and
  owner state. The project chat owns workers and the
  [off-hours queue handoff](references/project-chat.md#keep-pushing-toward-completion).
- Verify direct human authorization and destination before cross-chat sends. Hold
  affected dispatch if ownership or scope is uncertain. Preserve active assignments
  and open decisions during transitions. Identify the originating shared chat and
  retrievable human authorization in every relay. Detach ends only this turn and
  preserves execution. Stale ticks cannot resume paused or stopped work.
- Bind each request to its project, evidence and report. For a numbered reply, use
  the report being answered and verify the request still applies. Accept a plain
  “approved” only when it clearly identifies one current approval. Reconcile answers
  from either chat. Relay the exact decision, source and limits to the verified owner
  and confirm delivery. Ambiguous or superseded approvals hold affected action.

### Pause and Report

Pause the single shared heartbeat through the supported automation control when:

- **Done.** Completion is verified across the supervised set, and remaining
  execution or monitoring is settled or has a verified handoff. Empty discovery
  alone does not establish completion.
- **Blocked.** No supervised work can advance after bounded recovery for more than
  one continuous hour. Start the clock at the first report establishing that
  condition across the set. Keep each actionable human request's own one-hour
  window. Repeated reports do not reset these clocks. Useful work, credible
  pending events, running or unknown execution, and incomplete scope verification
  prevent a blocked pause. Reset the shared clock when useful work can advance.

Verify the heartbeat is paused. In the final report, state why, what remains,
and how to resume. If the control fails, report that state. A human answer that
unblocks ready work can resume a blocker-paused heartbeat. Otherwise, require
direct human resumption. The weekday window and stale ticks cannot lift a pause.


Send a concise, self-contained shared report every in-window scheduled tick, even unchanged.
Use the supported heartbeat **NOTIFY** outcome for this reporting preference.
Use exactly two unnumbered Markdown headings:

- **Status.** One numbered entry per project in priority order. Link the verified
  project chat or Linear project. Explain the rating with a concrete outcome, wait
  or impediment and name the next meaningful step. Use the agreed timeline when
  one exists. Otherwise judge how effectively the project chat and supervision are
  turning approved work into progress. Activity alone does not establish progress.
  Report verified completion and any pending cleanup directly. Rate unfinished work:
  - **On track.** Meaningful work is moving or a verified process or pending
    event has a concrete next check, with no material threat.
  - **At risk.** A material threat to the timeline or continued progress exists
    while useful work can still advance. Name the threat and its effect. Routine
    review, deployment or verification alone is insufficient.
  - **Blocked.** An impediment or deliberate hold prevents any meaningful
    authorized work from advancing beyond an expected wait. Name the cause and
    what would restart progress. Identify deliberate holds as such.
  For a negative rating, name the owner's recovery step. When user intervention
  could materially improve the outcome, recommend the smallest useful change,
  such as clarifying the plan, making a decision, or pausing to regroup. Put any
  exact request in Blockers. Explain uncertainty and what would resolve it. Keep
  pending asks and unfinished cleanup visible across discovery gaps. Distinguish
  merged, deployed and verified work. Add **Milestone completed** to the Status
  entry alongside the rating for unfinished projects. Name the verified milestone,
  link the exit evidence, and say what remains. State the next milestone's status
  if one exists. Verify project completion separately.
- **Blockers.** Continue numbering. Give each outstanding human action its own
  item labeled **Decision**, **Approval**, **Approval to continue**, or
  **Other blocker**. Name who can
  resolve it, the smallest action the user can take now, what that action
  unblocks, and the evidence. Say when the user has no action. Include a useful
  optional nudge or introduction only when it could materially help. Keep
  expected waits and future approval gates in Status.
  Use **Approval to continue** when the user can approve entry to the next
  milestone now. Name the milestone, what it delivers, and the exact start
  approval needed. Reuse existing
  authorization. Include unchanged pending items and omit resolved items. Label
  an amendment **PLAN CHANGE PROPOSAL** and state the change, reasoning, material
  impact and exact approval. If none needs human action, write plain “No blockers.”

Prepare blocker requests before reporting them in either supervision mode. Do
the authorized work that can reduce the user's burden. Provide the most direct
way to act: a ready-to-copy draft with the verified recipient and destination,
short steps with direct links for a manual action, or a direct approval request
with the exact action, scope and material consequences. For a genuine decision,
recommend an option and explain the tradeoff. Omit suggested reply text for
approvals and decisions. State what
still needs checking if preparation is incomplete. Follow existing authorization
and outbound confirmation requirements when acting on the request.

## Rules

- The user owns the plan. Follow [plan and state permissions](../project-audit/references/project-contract.md#plan-and-state-permissions),
  the [supervised Linear write gate](../../AGENTS.md#linear-writes-during-supervised-implementation)
  and [project status policy](../../AGENTS.md#project-status-updates). Verify authorized
  writes and reconcile uncertain outcomes before retrying.
- Follow [PR ownership](../../AGENTS.md#pr-delivery-ownership-in-project-workflows).
  Authors validate and ready PRs. The queue owns eligible PRs. Supervision grants
  no deployment, production mutation, operational acceptance or extra write authority.
- Use supported controls. On authorization denial, address the stated concern
  through supported review with retrievable human authority before retrying.
  Never bypass denial. Continue independent authorized work. Keep bindings,
  decisions and control state in native records and durable work evidence in Linear.
