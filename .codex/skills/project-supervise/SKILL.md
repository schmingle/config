---
name: project-supervise
description: Supervise approved Linear projects from one shared chat or advance approved work in its owning project chat. Run only when explicitly invoked; configuration work does not start supervision.
disable-model-invocation: true
---

# Project Supervision

One shared supervisor keeps multiple projects moving. Each existing project chat
owns its context, worker coordination and execution.

## Flow

1. **Resolve Scope.** Immediately hold affected shared dispatch on stop or pause.
   Use the verified native owner binding to relay the exact user control when
   authorized, even during a Linear outage. Verify application and settlement for
   stops, and report failed delivery or unknown work. Keep the stated scope held
   until authorized resumption. Do this before routine discovery or audits.
   In the designated shared supervisor chat, use the user's
   project/chat list in priority order. Otherwise discover active Linear projects
   with verified contract audit evidence and match them to existing chats by Linear
   links and recorded ownership. Verify a tick's binding to the current shared
   schedule. The user sets up the shared schedule. Project chats have no heartbeat.
   Before taking over follow-up, verify legacy schedules are inactive and reconcile
   existing work without interruption. Surface any active legacy schedule so the
   user can retire it, or use supported controls with explicit authorization.
   For explicit execution in an owning project chat or a verified handoff to it,
   follow [Project Chat Execution](references/project-chat.md).
2. **Verify Readiness.** Apply stops and pauses first. Verify contract, readiness,
   ownership and standing execution authority before starting or resuming work.
3. **Keep Pushing Toward Completion.** Inspect compact native status and targeted
   evidence. Steer stalled or misaligned projects and reconcile handoffs. Verify
   apparent completion against approved criteria and evidence of independent
   challenge, required acceptance and settlement or authorized monitoring handoff.
4. **Report.** Send one self-contained report for the shared check-in.

### Verify Readiness

Use [project-audit](../project-audit/SKILL.md) in read-only scope for separate contract
sufficiency and execution readiness verdicts. Reuse verified evidence and refresh
affected coverage on material changes or uncertainty. Verify the
[implementation ticket gate](../project-audit/references/execution-readiness.md#implementation-ticket-gate)
before dispatch: tickets are M or smaller with verified estimates, clear scope,
prerequisites and validation. Hold affected work and continue independent approved
work. Scoped preparation grants no implementation or plan change. Discovery or a
ready verdict alone grants no execution authority.

### Keep Pushing Toward Completion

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
  the report being answered and verify the request still applies. Reconcile answers
  from either chat. Relay the exact decision, source and limits to the verified owner
  and confirm delivery. Ambiguous or superseded approvals hold affected action.

### Report

Send a concise, self-contained shared report every scheduled tick, even unchanged.
Use the supported heartbeat **NOTIFY** outcome for this reporting preference.
Use exactly two unnumbered Markdown headings:

- **Status.** One numbered line per supervised project in priority order. Link
  the verified project chat or Linear project. Keep pending asks and unfinished
  cleanup visible if discovery or owner verification drops out. Give the current
  state and next milestone or condition. Distinguish merged, deployed and verified
  work. Use **On track** for planned
  progress or expected waits, **At risk** for a material milestone threat while
  useful work can continue, and **Blocked** when the next meaningful step cannot
  proceed. Disclose uncertain state.
- **Blockers.** Continue numbering. Give each outstanding human action its own
  item labeled **Decision**, **Approval**, or **Other blocker**. State the exact
  request, reason, what it unblocks, and evidence link. Include unchanged pending
  items. Omit resolved items and internal waits. For a plan amendment, label it
  **PLAN CHANGE PROPOSAL** and state the change, reasoning, material impact and exact
  approval. If none needs human action, write plain “No blockers.”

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
