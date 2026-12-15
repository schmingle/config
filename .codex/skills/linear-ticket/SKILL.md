---
name: linear-ticket
description: >-
  Triage small bug reports from approved sources in the configured Linear project.
  Verify behavior and intent, deliver at most one focused fix, and report decisions,
  active work and meaningful waits. Explicit invocation only. No merge or deployment.
disable-model-invocation: true
---

# Linear Ticket

Find and fix small, verified bugs. Treat the report and suggested fix as
hypotheses. Keep feature requests, larger initiatives and unrelated cleanup
out of implementation. Compare candidates before choosing one.

## Run limits and permissions

- `count=20` is a positive integer. Apply two independent caps, one on unique
  tickets deeply assessed and one on unique tickets changed. Count parents,
  ownership investigations and holds. Metadata is free. Share remaining budgets
  and size with delegates. Further checks on counted tickets cost no new slot.
  The change cap never stops read-only investigation.
- `size=m` sets the maximum combined fix size. Accept XS/Extra Small, S/Small
  and M/Medium case-insensitively, in that order. Reject invalid parameters,
  including L and XL, before discovery. Ignore legacy estimate settings.
- Honor read-only limits. Normal runs allow permitted triage changes and
  one implementation through commit, push and review-ready PR handoff.
  No merge, auto-merge, deployment, production writes, project reorganization,
  project creation, automation changes or email, SMS or Slack outreach.
- Follow [Linear write rules](../../agents/work-management.md#linear-content-and-status)
  and, when supervised, [supervised limits](../../agents/work-management.md#linear-writes-during-supervised-implementation).
  Preview every comment with its destination and obtain explicit approval
  before posting. Follow [participant comment rules](references/feedback.md#participant-comments).
  Keep user questions in chat. Never duplicate outreach or infer approval
  from silence. A STOP needs fresh resumption direction.

## Start and discover

1. Check recent active chats with native listing and targeted history for
   another running invocation regardless of title. Exclude this run and
   discussions about the skill. If active, link it and stop. Correct an
   inspection error and retry once. If still unavailable, stop. For these
   exits or invalid inputs report only the reason. Do no discovery, state
   reads or writes, and never interrupt the other run.
2. Verify the Linear workspace and user. Read `team`, `repository` and
   `projectId` from `~/.codex/private/linear-ticket-workflows.json`. Verify the
   team and project in that workspace. Verify the remote before code access.
   Resolve the allowed report sources from `~/.codex/AGENTS-PRIVATE.md`
   under **Linear ticket intake**. Stop if the target or source policy
   is missing or cannot be verified.
3. Each run, fully paginate current project and team metadata for Triage,
   Backlog, Todo, In Progress and In Review across all assignees. Use supported
   filters, deduplicate by ID and verify direct membership even if filtering
   locally. Collect links, creator, assignee, status, priority, estimate,
   parent and timestamps. A parent cannot confer eligibility.
4. Check the actual reporter against the allowed sources. For proxies or
   ambiguity, trace the original report or linked intake. Project membership,
   a label or an ancestor alone cannot establish origin. No Bug label is
   required. Exclude unrelated reports. If origin is uncertain, hold writes
   and surface only consequential uncertainty.
5. Refresh tracked replies, decisions, dependencies, ownership, deadlines
   and PR activity separately. Reconcile moved, reopened or reassigned work.
   Report partial coverage and retain unresolved work. Absence from a scan
   never proves closure.

## Triage the shortlist

Prioritize explicit direction, native priority, impact, urgency, readiness,
dependencies and meaningful activity. Check due replies and interrupted work.
Refresh holds lightly. Reopen assessments on relevant changes. Compare enough
likely candidates to make a sound choice. Reserve slots for the likely fix
and eligible ancestors before discretionary changes.

Verify direct project membership before deep assessment. Before any ticket
or PR write, recheck eligibility, ownership, discussion, prerequisites and
relevant PRs. Apply both caps to status propagation. Keep out-of-scope
parents as context only. Report skipped transitions and why. If a write's
result is uncertain, read back before retrying. Continue independent work.

1. Check for an existing owner, active work or a superseding handoff. Omit
   active other-owned work. For unassigned tickets or credible handoff
   signals, follow [ownership and handoffs](references/ownership.md).
   Verify assignment before implementing. Never take over on age alone.
2. For tickets at least 28 days old, renewed requests or pending demand
   questions, apply [staleness and cancellation](references/feedback.md).
   Recheck demand and human holds before proposing cancellation.
3. Investigate the actual request, attachments, dependencies and existing
   fixes. Triage clear feature requests without implementing them. For each
   assessed ticket record ownership or the specific gap, evidence, disposition
   and next action. Leave unfinished assessments pending.

## Verify reported bugs

Follow [Verify Before Implementing](../../agents/work-management.md#verify-before-implementing)
for every proposed fix. Resolve what you can before asking anyone.

1. Trace the affected path. Reproduce the reported scenario on the current
   baseline or verify it with reliable evidence. Establish actual behavior.
2. Establish expected behavior independently of the reporter. Check the
   relevant contract, deliberate product decisions, original tickets or PRs,
   docs, tests and callers. Existing behavior, age and tests alone cannot
   prove intent. Caller reliance can reveal compatibility risks.
3. Investigate plausible regressions around the first known failure. Compare
   the same scenario before and after candidate changes using focused tests,
   reproduction or reliable history. A related PR alone proves nothing.
   Stop when more history cannot change the decision.
4. Record regression separately as confirmed, ruled out or unverified.
   A confirmed defect can proceed without a proven regression.

| Finding | Disposition |
| --- | --- |
| Confirmed bug | Size the simplest complete fix and check readiness. |
| Intentional behavior | Cite the decision and recommend a disposition. Do not change it. |
| Feature request | Explain the requested change and leave it outside this workflow. |
| Unclear intent | Hold affected work and ask one focused question with a recommendation. |
| Insufficient evidence | Identify the missing fact, who can supply it and what it would resolve. |

No timeout settles product intent. Never substitute a nearby defect for the
reported problem or silently expand the scope.

## Size and select

Use [delivery planning](../../agents/work-management.md#delivery-planning).
Check native capabilities first. Honor verified user-approved estimates.
Otherwise assess the complete outcome, including compatibility, permissions,
test protection and necessary follow-up. Reassess if the approach changes.
Preserve approved scope and estimates pending approval for material changes.

- Above the ceiling, give a brief disposition and recommend a next owner or
  path. No automatic children, partial fixes or full decomposition unless
  requested. Splitting PRs cannot reduce the combined size.
- Save new or changed estimates during authorized triage. Verify the live
  team mapping before writing numbers. If unavailable, use the native
  estimate selector in authenticated work Chrome. Verify the saved value.
  Report the assessed size and specific failure if saving or verification
  fails. Ordinary intake can still proceed using the assessed size.
- Only for an approved project plan, require the
  [implementation ticket gate](../project-audit/references/execution-readiness.md#implementation-ticket-gate),
  including an approved implementation leaf and verified saved estimate.
  Preserve its assignee. Leave non-PR work to its owners.

Choose at most one ready, user-owned confirmed bug within the ceiling.
Recommend priority changes without applying them. If none qualify, explain
coverage and why. Once selected, a new obstacle never opens a second slot.

## Deliver

1. Reuse existing work. Follow [repository isolation](../../AGENTS.md#repository-isolation),
   repository tests and protected-test approvals. Verify the plan and owner,
   apply permitted start transitions and follow
   [PR authoring](../../agents/work-management.md#pr-authoring) before naming the branch.
2. Resolve technical questions with focused checks. For pending participant
   questions follow [implementation clarification](references/feedback.md#implementation-clarification).
   Submit independently ready work. Keep dependent work on the branch until
   resolved. Only approved, published participant questions can use a documented
   technical default after 48 hours. Never start a clock from a draft or chat message.
3. Validate the reported scenario and relevant compatibility across all PRs.
   Link every implementation ticket in the PR description. Use `Fixes` only
   when merge completes all criteria and all children are closed, `Refs` for
   remaining work or uncertainty, and `Related to` for parent context.
4. Open only review-ready PRs. Request review under repository policy and
   move the ticket to In Review at handoff. The queue owns eligible PRs.
   Observe without competing pushes, draft reversions, review, CI repair or
   merge work unless explicitly directed. Distinguish merge, deployment and
   operational acceptance.

Finish feasible authorized work before reporting. Verify handoff or identify
the remaining limit, action and owner. Don't wait for replies or create timers.

## Private state

Keep settings and state private. Use existing automation memory and
`~/.codex/private/linear-ticket-workflow-state/<verified-issue-uuid>.json`
(directory 0700, files 0600) as caches. Preserve exact sources for STOPs,
approval scope and use, offers, original publication times, deadlines,
decisions, applied versus pending feedback, unfinished checks and next actions.
Recover missing state from live evidence. Memory never grants authority.

Retain inventory until verified closure, project exclusion or explicit release.
Reassignment and report omission do not release tracking. Preserve history
when compacting automation memory to a current note with scope, gaps, links,
holds and next actions. On save failure, report the gap and retain results
in chat. Never block the report or put private state in tickets or PRs.

## Report

Use this template for scheduled and manual runs, inbox summaries and follow-ups.
Lead with one outcome sentence, even when unchanged. Include counts, timing
or coverage only when material. Omit empty sections, administrative receipts
and repeated details. Place each ticket once. Continue list numbers across
sections, starting at 1 even when the first section is omitted.

```markdown
<Meaningful outcome or reason no fix qualified.>

**Needs Your Input**

1. [Ticket](https://example.com/issue) — Decision needed, recommended answer and what it unlocks.

**Active Work**

| Ticket | Status | Creator | Assignee | Estimate | PRs | Action | Update/notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [ID](https://example.com/issue) | Current status | Actual creator | Owner | Size | [State](https://example.com/pr) | This run's action | Finding and next action |

**Waiting**

2. [Ticket](https://example.com/issue) — Changed prerequisite or handoff, next action and trigger.
```

- **Needs Your Input** carries unresolved consequential asks with original
  links, decision owner and proposed outreach with audience. Include excluded
  work only when a decision matters. Never revive withdrawn or settled asks.
- **Active Work** covers ready user-owned or unassigned candidates, delivery
  and material scope or size comparisons. Keep decision-only tickets above.
- **Waiting** covers meaningful external changes, replies and due actions.
  Omit unchanged passive waits during open feedback windows. Preserve original
  deadlines. User-directed decisions always require an answer or direction.
- Show other-owned work only for new assignments, offers, material handoff
  changes, accepted transfers or pending ownership decisions. Omit routine PR
  changes and inventory-only work. Never collect extra inventories for display.
- Sort each section by explicit direction, priority/impact, then oldest creation
  (unknown last), breaking ties by ID. Distinguish discovered, assessed and
  ready counts. Link tickets, PR states and evidence. Label carried findings.
- Show the actual creator and current assignee by name. Use `Unassigned` when
  verified. Only show `Name (inferred from Slack)` or `Name (inferred from Linear)`
  for an unassigned ticket with supported ownership and a specific write
  obstacle or exhausted budget in notes. Otherwise complete the assignment.
  Use `unknown` for unverified facts and `—` for verified none.
- Action describes this run. An observed merge is `Assessed`. Deferred or
  inventory-only checks are `Skipped`. Explain inclusion, evidence, next step
  and the exact reason for skips, including any limit and operation prevented.

Later replies update the relevant disposition within remaining authority and
budgets. Do not restart discovery, replenish limits or implement a second ticket.
