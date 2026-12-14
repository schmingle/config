---
name: project-audit
description: Assess a Linear project, milestone, ticket, or ticket set for goal-mode execution. Identify what can start, what needs fixing, and how to prove completion. Read-only by default. Propose corrections in chat.
disable-model-invocation: false
---

# Audit readiness for goal mode

Could a fresh agent deliver the selected outcome from Linear and linked evidence
without reconstructing previous chats or asking the user to manage execution?
Identify the smallest changes needed. A readiness verdict grants no authority.

## Resolve scope

Resolve the [completion level](../../agents/work-management.md#completion-levels)
before evaluating readiness. State the target with the verdict. Apply all three
assessments and the completion evidence below to outcomes required through
that level. Report later gaps separately unless they affect the target.
At L1, assess the path through review, CI and merge to the default branch,
including stacks. Routine queue processing needs no manual checkpoint.
Deployment and live acceptance belong to later levels.
If a higher-level prerequisite prevents completion, identify it as a checkpoint
when well defined. Name what would release it without soliciting that action.
If no work applies at this level, verify that conclusion, give all three
verdicts and distinguish any remaining work beyond the target.

Accept links, IDs, or unambiguous names in the verified workspace and account.
Use verified context for omitted details. Ask only when ambiguity changes scope.

| Input | Audit boundary |
| --- | --- |
| Project | Approved outcome, decisions, all milestones and full ticket inventory. |
| Milestone | Verify its project, exit criteria, assigned tickets and coverage of required outcomes. |
| One ticket | Its acceptance criteria and required descendants. A standalone ticket needs no project contract. |
| Multiple tickets | Each selected ticket and required descendants, plus combined sequencing, overlaps and shared prerequisites. Count each outcome once. |

Apply the [scope rules](references/project-contract.md#audit-boundaries).
Return an assessment for each selected target and one overall verdict. Group
identical results. Never let an unrelated project gap hold a narrower scope.

## Inspect and reconcile

Read the [plan and state permissions](references/project-contract.md#plan-and-state-permissions)
and [PR ownership rules](../../AGENTS.md#pr-delivery-ownership-in-project-workflows).
Audits are read-only by default, including under supervision. Report proposed
corrections in chat. Automatic execution status transitions do not apply.
Make only separately approved changes under the [Linear rules](../../agents/work-management.md#linear-content-and-status).

Read applicable decisions, updates, tickets, dependencies, PRs, evidence and
current ownership. Follow pagination. Reuse verified coverage on later checks,
refreshing live state and revisiting affected areas after changes or uncertainty.
A quiet chat does not establish unchanged state.

Reconcile verified facts before assessment. Where authorized, groom only
changed state within scope. Otherwise report corrections. Preserve concurrent
edits and verify writes. Apply only specifically approved plan amendments.
Check the [exact ticket tree](references/project-contract.md#ticket-tree-check)
before creation or restructuring. Verify saved estimates, scope and dependencies
after authorized edits.

## Assess readiness

1. Assess intent, scope, technical design and completion proof using the
   [contract rubric](references/contract-quality.md). Derive required outcomes
   independently of the current ticket inventory.
2. Check decomposition, dependencies and autonomy against the
   [execution standards](references/execution-readiness.md). Reconcile landed
   work. Map remaining outcomes to ordered leaves, intended executors and
   checkpoints. Challenge avoidable waits. Identify safe independent work.
3. Evaluate [delivery efficiency](references/delivery-efficiency.md) against
   the simplest viable solution, then its fastest complete delivery path.
   Apply the supervised efficiency test
   even when every checkpoint has an owner. Challenge checks and waits
   already covered by the delivery pipeline. Require a concrete simplification for each
   material efficiency finding.
4. Give **contract sufficiency**, **execution readiness** and
   **delivery efficiency** separate verdicts
   of **Ready**, **Gaps found**, or **Unverified**. A well-defined human step
   can be ready. A discovery ticket cannot settle an open design decision.
   Only material defects count. Keep optional improvements separate.

## Decide whether to start a goal

Apply these in order across the selected scope. Keep independent ready work
visible even when the overall verdict prevents a full launch.

- **Not ready** if any assessment has a confirmed material gap. Name the
  affected work and smallest correction. Also disclose any missing evidence.
- **Unverified** if essential evidence or coverage is missing and no known gap
  already rules out readiness. Say exactly what to check.
- **Ready with checkpoints** if all three assessments are Ready but completion needs
  a known human action or external dependency outside the agent’s control.
  Name the owner, trigger, evidence of release and work possible meanwhile.
- **Ready** if all three are Ready and the agent can pursue the remaining outcome
  autonomously within existing authority.

Always distinguish readiness from what can start now. If nothing can start,
say why. If all criteria are already proven, report that no goal is needed.
Do not recommend starting the whole scope just because a subset is executable.

## Report

Lead with the linked scope. Before the verdict, briefly separate material
assumptions from verified facts under [supervised delivery](../../agents/work-management.md#supervised-delivery).
Omit this only when no assumptions affect the verdict or recommendation.
Give the overall verdict and decisive reason. Keep all three underlying
verdicts visible in one line. Include only relevant details:

- **Required corrections** with affected IDs, evidence and smallest fixes.
- **Start now** with executor, first actions in dependency order and useful
  parallel or stacked work. Identify ready subsets explicitly.
- **Checkpoints** with exact requests for the user separated from other owners’
  next actions. Keep pending decisions visible. Routine merges and risk ratings
  alone are progress. Surface a manual action when it is actually due.
- **Done when** with observable results and the evidence needed for each.
- **Proposed corrections** with any approved changes made and any remaining uncertainty.

For unchanged follow-ups, give the verdicts, evidence refreshed and outstanding
asks without repeating the audit or sending duplicate notifications. Follow
[project post rules](../../AGENTS.md#project-status-updates) only when authorized.

Separate each proposed amendment from routine corrections and execution asks.
Preserve the current plan pending approval.

```markdown
**PLAN CHANGE PROPOSAL — [Specific change]**
- **Change:** [Current → proposed plan; affected project/ticket links]
- **Reasoning:** [Evidence, why this is better, and material tradeoffs]
- **Impact:** [Effects on scope, acceptance, order/dependencies, ownership, effort, or risk]
- **Approval needed:** [Exact amendment for the user to approve before it is applied]
```

Include only material impacts; preserve the current plan while approval is pending.
Any approval question must also say **PLAN CHANGE** and name the amendment being approved.

Do not execute tickets, change PRs, run acceptance checks, probe sensitive access, deploy, or mutate production. Do not create or resume a goal, start supervision, tasks, or automations, create a readiness certificate or audit ledger, or invoke another explicit-only skill.
