---
name: project-work
description: Execute a bounded batch of approved Linear project tickets in the current project chat, without supervision. Explicit invocation only.
disable-model-invocation: true
---

# Project Work

Use the current chat for a single batch. Follow the shared
[implementation ticket gate](../project-audit/references/execution-readiness.md#implementation-ticket-gate)
and [plan permissions](../project-audit/references/project-contract.md#plan-and-state-permissions).

## Parameters

- `count=5` caps distinct leaf tickets taken on during the run. Accept a positive
  integer via `count=N` or plain language. Reject invalid or conflicting counts
  before dispatch. The cap does not set concurrency.
- Optional project, milestone, or ticket IDs/links narrow the batch. A named ticket
  list is the full selection boundary. If more named tickets qualify than the cap
  allows, report the remainder as next work.

## Flow

```mermaid
flowchart TD
    A[Resolve project and approved scope] --> B[Select ready leaf tickets]
    B -->|Ready work| C[Execute within the batch cap]
    C --> D[Report]
    B -->|None ready| D
    A -->|Unclear scope or authority| D
```

- **Resolve scope.** Verify the Linear workspace, project contract, and current
  authorized milestone. Use an explicit target first, then the unambiguous project
  in this chat. If scope or authority is unclear, ask only for the missing decision
  after checking available records. Invocation authorizes the in-scope batch within
  existing safeguards. New milestone entry, plan amendments, manual Linear writes,
  deployment, and production actions require applicable separate authority.
- **Select ready leaves.** Check live tickets, dependencies, acceptance evidence,
  and existing chat, worker, branch, and PR ownership as applicable. Use dependency
  order and then project priority. Skip work owned elsewhere or already in the merge
  queue. Report why explicitly named tickets cannot start. Select only approved leaves
  that pass the shared gate. A prerequisite outside the selection may block work.
- **Execute.** Work directly or delegate leaves in parallel after checking dependencies,
  overlapping code or tests, and shared runtime state. Sequence conflicts. Give each
  leaf one verified owner and each repository assignment a dedicated isolated worktree.
  Reuse suitable in-flight work owned by this chat. Each leaf delivers
  one PR or one concrete non-PR outcome. Propose a missing leaf or material scope or
  approach change before taking the affected action. Keep approved independent work
  moving. Recheck dependencies as work settles and take eligible work up to `count`.
- **Report.** Hand review-ready PRs to the existing merge queue under
  [shared PR ownership](../../AGENTS.md#pr-delivery-ownership-in-project-workflows).
  Verify non-PR outcomes against their criteria. Report ticket links, PRs or result
  evidence, exact blockers, and next eligible work. End once the batch has been handed
  to the queue, verified, or blocked, and no eligible work can advance within the cap.
  Work stays in this chat and creates no supervision schedule or cross-chat handoff.

## Completion Check

Before ending the turn, check your work.

- **Done.** Verify selected outcomes and account for each selected or explicitly named ticket.
- **Great.** Link the evidence and surface only decisions or blockers that affect progress.

Resume the first actionable gap and recheck once within the original scope and batch cap.
