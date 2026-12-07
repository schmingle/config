---
name: project-supervise
description: Supervise approved Linear projects from one shared chat and its cloud heartbeat, or advance approved work in its owning project chat. Run only when explicitly invoked; configuration work does not start supervision.
disable-model-invocation: true
---

# Project Supervision

One shared supervisor keeps multiple projects moving. Each existing project chat
owns its context, worker coordination and execution.

Read [Claude mechanics](references/capabilities.md) before setup, control or
cross-chat action. The shared supervisor has two parts: the designated
interactive **shared supervisor chat**, and its **heartbeat**, a cloud scheduled
task whose every run is a fresh cloud session. Project chats are local Claude
chats. A heartbeat run has no local filesystem, worktree or local-chat access;
it works through connectors and repository clones. Use only controls the
current chat actually exposes; report each missing one instead of substituting.

## Parameters

For shared supervision, omitted options reuse saved values or the defaults on
first setup. Validate overrides before changing the schedule.

- `interval=60`: Positive whole minutes between check-ins, a multiple of 60.
  Cloud scheduled tasks reject cadences more frequent than hourly, so the
  15-minute Codex cadence is unavailable.
- `projects=auto`: Discover eligible projects. Supply an ordered list of Linear
  project or Claude chat links to supervise only those projects. Set `projects=auto`
  explicitly to clear a saved list.

## Flow

1. **Resolve Scope.** Immediately hold affected shared dispatch on stop or pause.
   Use the verified native owner binding to relay the exact user control when
   authorized, even during a Linear outage. Verify application and settlement for
   stops, and report failed delivery or unknown work. Keep the stated scope held
   until authorized resumption. Do this before routine discovery or audits.
   In the shared supervisor chat or a heartbeat run, resolve effective parameters through
   [Shared Heartbeat](#shared-heartbeat) and check the active window before selecting
   projects. Use the ordered
   list or, in discovery mode, find active Linear projects with verified contract
   audit evidence and match them to existing chats by Linear links and recorded
   ownership. A heartbeat run that cannot read chat records reports ownership as
   unverified. Keep known projects in scope until completion and settlement are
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
`schedule` skill's supported controls. Hold setup and affected shared dispatch if
ownership is ambiguous or a competing schedule can still dispatch. Report the
competing schedule and reconcile existing work without interruption.
Preserve explicit pauses unless the user directs resumption. Save only the current
skill invocation and effective parameters in the prompt. Attach only the
connectors and repositories the runs need, including this configuration
repository so the skill loads. Verify the returned task, cron, connectors,
repositories and on/off state. A run treats its own prompt as the saved settings and
verifies them before dispatch. Only the [pause rules](#pause-and-report) can change it on a run.

Run scheduled supervision Monday through Friday, from 6 a.m. inclusive to
10 p.m. exclusive in `America/Chicago`. Encode this window in the cron with a
`CRON_TZ=America/Chicago` prefix and an off-hour minute, such as
`CRON_TZ=America/Chicago 7 6-21 * * 1-5` for the hourly default, because
exact-hour runs can start late. On every run, check local time before discovery
and again before dispatch or notification. Outside the window, skip routine
supervision and end with a one-line quiet outcome. Leave the heartbeat enabled so
the next in-window run can resume. Preserve existing work, explicit pauses and
stops. Direct user instructions still apply.

Reuse direct human authorization for scoped coordination and decision relays to
verified owning chats. If cross-chat authority or reachability cannot be
verified for a target, report the exact relay or nudge for the user or the shared
supervisor chat to deliver, and continue independent authorized work.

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
  independent approved work. Say that work cannot advance only after bounded
  recovery leaves no useful path. Name the evidence, attempts, owner and resume condition.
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
  owner state. A heartbeat run that cannot reach the owner reports the nudge as
  the owner's next action instead. The project chat owns workers and the
  [off-hours queue handoff](references/project-chat.md#keep-pushing-toward-completion).
- Verify direct human authorization and destination before cross-chat sends. Hold
  affected dispatch if ownership or scope is uncertain. Preserve active assignments
  and open decisions during transitions. Identify the originating shared chat and
  retrievable human authorization in every relay. Detach ends only this turn and
  preserves execution. Stale runs cannot resume paused or stopped work.
- Bind each request to its project, evidence and report. For a numbered reply, use
  the report being answered and verify the request still applies. Accept a plain
  “approved” only when it clearly identifies one current approval. Reconcile answers
  from the shared supervisor chat, a continued heartbeat run, or a project chat.
  Relay the exact decision, source and limits to the verified owner and confirm
  delivery. Ambiguous or superseded approvals hold affected action.

### Pause and Report

Pause the single shared heartbeat by turning its scheduled task off through the
`schedule` skill's supported controls when:

- **Done.** Completion is verified across the supervised set, and remaining
  execution or monitoring is settled or has a verified handoff. Empty discovery
  alone does not establish completion.
- **Blocked.** No supervised work can advance after bounded recovery for more than
  one continuous hour. Start the clock at the first report establishing that
  condition across the set. Keep each actionable human request's own one-hour
  window. Repeated reports do not reset these clocks. Useful work, credible
  pending events, running or unknown execution, and incomplete scope verification
  prevent a blocked pause. Reset the shared clock when useful work can advance.
  Each run is a fresh session: recover the clock from readable prior-run records or
  timestamped evidence. If it cannot be verified, do not pause for Blocked.

Verify the heartbeat is off. In the final report, state why, what remains,
and how to resume. If the run cannot reach the schedule controls, or the control
fails, report **Pause due** with the reason and the exact action for the user or
the shared supervisor chat. A human answer that unblocks ready work can resume a
blocker-paused heartbeat. Otherwise, require direct human resumption. The weekday
window and stale runs cannot lift a pause.

End every in-window heartbeat run with a concise, self-contained shared report,
even unchanged. The run's chat and the task's run history are the delivery; no
push notification is available. Use exactly two unnumbered Markdown headings:

- **Status.** One numbered entry per project in priority order. Start each entry
  with `<project name> · <progress>: ` and link the project name to the verified
  project chat or Linear project. Use the live Linear progress percentage when
  available. Otherwise calculate the percentage from verified completed milestones
  or outcomes divided by their approved total and show the counts after the prefix.
  If the total or completed count cannot be verified, use `Progress unknown` for
  `<progress>`.
  A percentage alone does not establish completion. State what advanced, the
  next meaningful step, and any material impediment or expected wait. Name the
  owner's recovery step when progress stalls. Keep pending asks and cleanup
  visible across discovery gaps. Distinguish merged, deployed and verified work.
  Add **Milestone completed** when verified, link the exit evidence, and say what
  remains or what comes next. Verify project completion separately.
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
  the [supervised Linear write gate](../../CLAUDE.md#linear-writes-during-supervised-implementation)
  and [project status policy](../../CLAUDE.md#project-status-updates). Verify authorized
  writes and reconcile uncertain outcomes before retrying.
- Follow [PR ownership](../../CLAUDE.md#pr-delivery-ownership-in-project-workflows).
  Authors validate and ready PRs. The queue owns eligible PRs. Supervision grants
  no deployment, production mutation, operational acceptance or extra write authority.
- Use supported controls. On authorization denial, address the stated concern
  through supported review with retrievable human authority before retrying.
  Never bypass denial. Continue independent authorized work. Keep bindings,
  decisions and control state in native records and durable work evidence in Linear.
