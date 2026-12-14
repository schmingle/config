# Execution readiness

Assess execution readiness without writing unless the user explicitly approves a correction. Classification records intended responsibility; it grants no access or authority, changes no native assignee or owner, and authorizes no deployment or production mutation. Preserve all existing approval and workflow boundaries.

## Execution buckets

1. **Worker — autonomous implementation.** A ready implementation ticket has clear requirements and sufficient access and authorization for a worker to implement, run its meaningful local checks, and mark a self-contained PR ready for review. The author owns these implementation checks.
2. **Worker — human-assisted implementation.** Implementation needs a specified human decision, authentication, approval, or guidance. The worker can prepare independently within its existing authority, stops at the exact checkpoint, and resumes dependent work only after a valid unblock.
3. **Supervisor — autonomous evaluation.** A bounded phase or project outcome evaluation specifies prerequisites, concrete checks, expected results, and evidence. It evaluates the agreed outcome without repeating PR review, changing the plan, or performing operational mutations.
4. **Supervisor — human-assisted evaluation.** The supervisor prepares independent evidence within its authority, but a named person participates in or owns acceptance, usability assessment, or business judgment. The agent does not declare that person's acceptance for them.
5. **Human-only.** A designated human must perform an action or judgment that cannot be delegated. Agents may prepare material only within their own allowed work.

Browser use or sensitive access alone does not make a ticket human-assisted; identify the actual human step that is needed. If responsibility is ambiguous or no bucket fits, record the gap and decision needed instead of forcing a category. A scoped initiative's parent ticket can link categorized children without a fabricated executor assignment; phases use native milestones as defined in the [shared contract rules](project-contract.md#contract-and-cohesion).

## Readiness standards

### Implementation ticket gate

For scope entering execution under an approved project plan, map each required
outcome to an approved leaf with an intended executor, bounded scope, dependencies,
agreed approach constraints, and completion evidence. The Linear assignee may stay
blank when the user directs execution. Identify the executor by role and confirm
who owns the work at dispatch. Name a person in advance when their decision,
access, or authority is required. Parent tickets group outcomes and close against
their required children and acceptance criteria. Move executable parent work into
a leaf through an approved plan change.

- **PR leaf.** One coherent outcome across one or more PRs. Verify a combined saved estimate of **M or smaller**
  and the team's mapping when estimates are numeric. Keep routine implementation,
  tests, CI fixes and review feedback with the relevant PRs. The leaf can close
  once all required changes land and its code-level criteria are met.
- **Non-PR leaf.** One concrete action or decision with a verifiable result. Use a
  separate ticket only for a distinct outcome that needs an owner. Keep routine
  validation and evidence from automatic releases in existing acceptance criteria.
  Preserve applicable approvals.

Settle material scope, behavior and approach decisions before affected execution.
Leave routine choices to the executor. Reuse existing tickets that cover the
work. A missing or oversized leaf, unverifiable estimate, or missing approval
holds affected work. Propose the smallest needed plan change, including any new
leaf, before executing it. Continue independent approved work.

### Project and executor checks

1. **Contract and scope.** Trace actionable tickets to the approved outcome and any applicable KRs, phases, and exits; expose uncovered obligations and work without an agreed purpose. Each ticket needs an intended outcome, bounded scope, and meaningful acceptance/validation. Apply the leaf ticket gate above to approved project scope entering execution.
2. **Evaluation proof.** Evaluation tickets define a result to establish and the checks, expected results, evidence, and prerequisites that establish it. Do not create a duplicate checklist of implementation work; implementation checks stay with their implementation ticket. Human acceptance remains with its designated person.
3. **Human checkpoints.** For assisted work, identify the checkpoint, who supplies which decision/input/approval/authentication, when the agent stops and before what action, and what preparation can proceed independently. Human-only work names its owner and concrete action or judgment. Missing owners or unsettled current-phase decisions about intended outcomes, behavior, or scope are gaps, even when listed as human checkpoints; they are not implied agent discretion. A bounded decision task naming the person, question, and required result can itself be ready human work while dependent implementation remains gated.
4. **Dependencies and access.** Check real prerequisite behavior, order, phase exits, needed tools/access, and approval boundaries from available facts, not ticket status alone. Distinguish missing evidence from a verified blocker. Do not test sensitive access or perform acceptance merely to label work ready.
5. **Executor fit.** Assess each ticket against its intended executor's responsibilities, capabilities, access, authority, and human checkpoints. For agent work, use the actual workflow instructions, not the bucket name alone. All five buckets are valid; human execution or the absence of autonomous worker work is not itself a finding. Flag unclear ownership/checkpoints or an actual mismatch between the assigned executor and required work, not merely work outside the project worker's scope.
6. **Readiness and timing.** Keep execution responsibility separate from blockers and dependency state. The intended executor must be able to start current work without redefining goals, changing scope, or recovering missing consequential decisions. Later phases may remain broader when their prerequisites, open decisions, and point of resolution are explicit. Distinguish the plan's structural readiness from work startable now by each intended executor; a Ready project with no eligible implementation does not authorize implementation-only supervision. An inactive prerequisite is a blocker, not evidence that time or an external process will resolve it. Unfinished evaluation with clear checks is remaining work, not a planning defect; dependencies determine what can start now.
7. **Reducing human work.** Look for meaningful ways to reduce human effort within existing permissions: recommend delegating the whole ticket, agent execution with a specific human checkpoint, or a useful agent-owned portion. Apply any resulting plan amendment only under the [plan approval rule](project-contract.md#plan-and-state-permissions). Prefer a worker when the work fits its scope. State what the agent would do and what remains with the human. Report these as optional improvements, not readiness gaps; avoid unnecessary splits or artificial PRs.

When writing tickets, keep concise execution notes with the ticket's outcome and validation when useful: bucket, prerequisites, human checkpoint/preparation, and material access or authority limits. Do not repeat information already clear in the ticket or supported equivalent records. Record facts and unresolved gaps accurately; a bucket is neither reassignment nor permission to reorganize work.

## Avoidable stalls

For each material dependency, identify the first action it prevents and the
minimum prerequisite for that action. Check the actual state and owner.
Distinguish authoring, testing, publication, merge and deployment. Follow each
dependency chain beyond the first open PR. Identify which changes can proceed
independently, which can stack and which can be prepared locally. For a claimed
implementation stop, require a concrete technical or authorization constraint
that prevents further work even against the upstream branch. Verify relevant
CI and release ordering before assuming a separate deployment is required.
If the plan permits progress, name the next action under Start now. An agent
stopping early does not itself fail the plan. If the plan imposes a material
avoidable wait, report a delivery efficiency gap and propose the smallest safe
correction. Preserve existing holds pending any required approval.

- **Source available** — can the next author build on an open PR under the
  [stacking rules](../../../rules/pull-requests.md#pr-independence-and-dependency-stacking)?
  Name the required change, verify ancestry where it exists, and flag overlapping
  edits. A dependency link alone does not justify a stack.
- **Merge required** — explain why the change must land first. Check for active
  review or repair and identify independent work or an authorized recovery path.
- **Deployment or operational proof required** — distinguish needing a running
  revision from needing evidence of its behavior. Identify preparation and
  validation that can proceed before either event.
- **Human action required** — name the decision or approval and when it is due.
  Separate a defined future approval from an unresolved choice about what to build.

Flag cycles, stale edges and unnecessary ordering. A credible wait needs an
active process or an identified next action and owner. Recommend corrections
without changing dependencies, dispatching workers or starting queues.
Routine review and CI within an authorized flow need no special checkpoint
unless an outside action is required.

## Completion evidence

Use the [completion levels](../../../rules/work-management.md#completion-levels)
to select applicable outcomes, including individual checks within a mixed ticket.
For L1 implementation, assess whether all required changes can reach the
default branch through the queue. Identify concrete merge barriers without
requiring completed merges for readiness. For completed work, verify the
entire stack landed. Use the table below for full closure, which can remain
pending after merge.

For each applicable criterion, identify the expected result, how to check it,
what evidence would prove it and who verifies it. Distinguish missing proof
of finished work from a missing verification plan for future work.
Inspect existing evidence only. Do not run acceptance checks during an audit.

| Scope | Evidence needed to finish |
| --- | --- |
| Implementation ticket | Required behavior verified and all required changes landed. Include additional obligations only if agreed. |
| Operational or decision ticket | Recorded action or decision and verification of the specified result. |
| Parent ticket | Required child outcomes verified and the parent's combined criteria met. |
| Ticket set | Each selected outcome and any agreed cross-ticket checks verified. |
| Milestone | Exit criteria independently verified against the combined result. |
| Project | Every required key result, completion check and designated acceptance verified. |

A closed ticket or merged PR alone cannot prove deployment, runtime behavior
or human acceptance. Do not add these obligations to implementation-only work.
