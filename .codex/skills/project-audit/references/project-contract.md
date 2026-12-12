# Shared project contract and alignment rules

Read this reference when auditing any supported Linear scope or making explicitly authorized project changes. Project-audit reconciles verified facts before assessing readiness; explicit audit-only requests remain read-only. The maintenance rules govern only authorized writes. It is guidance, not another executable workflow or permission grant. Linear holds durable project intent, decisions, tickets, and work evidence; chat histories and automation records hold supervision runtime state. Keep no local markers, memory, or repository project-management mirrors. Apply these permissions within each workflow's role and scope, including [project-supervise](../../project-supervise/SKILL.md#rules). Follow the [shared PR ownership model](../../../AGENTS.md#pr-delivery-ownership-in-project-workflows).

## Plan and state permissions

During supervised implementation, the [manual Linear write gate](../../../AGENTS.md#linear-writes-during-supervised-implementation)
overrides routine grooming permissions below, including when a supervisor invokes an audit.
Use PR integrations and own-chat reports; apply manual writes only within the user's
approval or explicit instruction, including an authorized supervisor relay.

1. **The user owns plan changes.** The Linear project and tickets present the approved plan: contract, specifications, goals, decisions, scope, criteria, milestones/phases, ownership, priorities, and dependencies. Only the user may approve changes; agents propose amendments and apply only those specifically approved. Creating, splitting, canceling, consolidating, or moving work changes the plan, including closing duplicates. Description normalization also requires approval even when meaning is preserved. Present changes explicitly as **PLAN CHANGE PROPOSAL**, with current versus proposed content, affected records, reasoning, and material impact. Request approval separately from routine grooming or execution; approval of work alone does not approve a plan amendment. An initial approval must cover the concrete new plan and records to create. Reuse exact previously granted approval without repeated confirmations; an agent or other stakeholder's agreement is not the user's approval.
2. **Verified state grooming follows the write permissions above.** Where authorized, update statuses only when justified by existing criteria, attach PR/evidence links, record observed blockers and progress, and add meaningful worker comments. Keep routine updates native-first and comments for consequential information absent natively. These writes must not amend specifications or imply a new plan decision. A merged PR does not prove deployment, operational completion, or a designated human's acceptance; retain the distinct remaining obligations.
3. **Preserve work and boundaries.** Re-read affected records, preserve concurrent edits, relationships, and in-flight ownership, and verify writes. Approval does not establish that active work has settled: resolve effects through an already authorized owner/supervisor channel or hold the affected amendment while safe approved work continues. Audit-only/read-only requests permit no writes. These rules grant no sensitive access probes, implementation, PR pipeline execution, deployment, production mutation, messaging, or lifecycle authority; follow each owning workflow's existing permissions.

## Audit boundaries

Resolve every requested target before claiming full coverage. Verify membership,
parentage and native dependencies, including canceled, duplicate and completed
items where relevant. For a milestone, compare the exit criteria with the actual
ticket set to detect missing or misplaced work. For a parent, traverse required
children recursively. For a set, retain the original selection and distinguish
individual results from dependencies between the selected outcomes.

Read containing plans, sibling work and external prerequisites only as needed
to interpret the target or verify a constraint. A link does not add a deliverable
or extend permission to groom another record. Identify cross-boundary work and
its owner. Flag uncertain inclusion, inaccessible records or incomplete pages
where they affect the verdict. Do not silently omit a requested target.

## Contract and cohesion

1. Use the canonical [project description template and rules](../../../AGENTS.md#project-descriptions) for creation. Propose normalization of noncanonical descriptions under the plan approval rule above; preserve meaning, consequential context, decision/assumption/open categories, and provenance. Missing headings alone do not block execution; do not maintain a second template here.
2. A project has a finite outcome and version boundary. Preserve its motivation, decisions, exclusions, dependencies, and guardrails. Keep decided choices, assumptions to validate, and open decisions distinct; do not silently promote one into another. Capture related follow-ups separately rather than expanding the current project indefinitely.
3. KRs describe observable results; completion validation supplies scenarios, expected results, and evidence. Do not invent numerical targets or requirements. Represent every phase with a native Linear milestone, named for its intended end state or specific initiative, with its intention and exit condition. Assign phase work to that milestone; use parent tickets only for scoped initiatives needing subtasks, not as phase containers or duplicate phase trackers. Identify actual dependencies and independent parallel work; milestone order does not replace ticket dependencies. Hold dependent work when a consequential contract decision is missing; continue safe authorized independent preparation.
4. The approved contract governs intent. Current code, PRs, CI, and operational evidence establish actual state. A worker report, ticket status, or merged PR does not substitute for required acceptance, deployment, or operational proof. Preserve historical decisions as history; never rewrite the goal to fit delivered code. Missing proof for existing deployment/operational acceptance is remaining tracking work, not new scope. Preserve completed implementation when its own criteria are met; record outstanding obligations in existing tracking; propose any needed milestone/ticket creation or specification change for approval. If a Done ticket itself requires unproven acceptance, do not retain Done solely because its PR merged: correct with evidence or propose a documented authorized split. No single ticket layout is required.

## Ticket alignment

1. Each implementation ticket should have a clear outcome, scope, validation, and connection to the project KR and phase it serves; use links and concise context rather than copying the full contract. Find both uncovered KRs/exits and tickets that serve no agreed outcome. Check dependencies against required behavior rather than ordering or similar titles alone.
2. When executing an approved project plan, apply the [leaf ticket rule](execution-readiness.md#implementation-ticket-gate). Elsewhere prefer one implementation ticket per coherent PR; use scoped sub-issues or a parent for a combined outcome, and explain exceptions. Preserve owners, relationships, existing work, and atomic changes. Ticket splitting or consolidation requires specific approval and must preserve in-flight ownership. If an existing project uses parent tickets for phases, propose milestone alignment under the same approval rule; preserve useful scope, evidence, dependencies, and ownership rather than automatically moving or closing records.
3. Reconcile duplicates, stale/canceled records, and Done claims using evidence. Canceled work may leave an unmet requirement; a duplicate may have useful comments or an active owner. Propose duplicate dispositions under the plan approval rule; preserve useful history and links. Status grooming does not authorize cancellation or duplicate closure. Do not delete records or apply blanket closures/reopens/moves.
4. For explicitly requested project creation, create duplicate-checked tickets covered by approval of the concrete plan; do not request separate approval for each already approved record. Missing tickets for existing KRs, phases, or validation still require a proposed amendment and approval when their creation was not covered. Project-audit recommends these fixes instead of silently designing new work.
5. For creation/reuse, reorganization, and grooming, preserve active/paused supervision and in-flight ownership. Approval is not proof of settlement. Do not cancel, move, split, or reassign active work behind its owner's back; resolve effects on the current batch through an already authorized supervisor/owner channel, or hold the affected proposal while safe independent work continues. These maintenance rules grant no new lifecycle or messaging authority.

### Ticket tree check

Before any project ticket creation or restructuring, check the exact proposed tree
for the affected scope:

- Show the resulting ticket hierarchy as a nested list. Link existing IDs and flag
  additions, moves, closures, and milestone or dependency changes. State what
  closes each leaf.
- Check the tree against the approved outcome and the
  [leaf ticket rule](execution-readiness.md#implementation-ticket-gate). Cover each
  required outcome in the execution scope once, reusing existing tickets. Each leaf
  must serve a required outcome. Parents only group work. Keep routine implementation
  and validation with the PR.
- Hold affected writes until gaps are resolved. Present the checked tree in the
  **PLAN CHANGE PROPOSAL** when approval is needed. Reuse approval for the exact
  change and seek approval for material revisions.

## Reliable Linear maintenance

1. Verify the workspace/account and unique target; discover supported native capabilities before use. Read all relevant pages and related records needed for the assessment, and disclose access/coverage gaps. A name match alone is not authority to archive, reopen, move, or rebind a project.
2. Re-read current affected records before consequential writes. Use minimal supported patches and preserve unrelated fields, relationship arrays, owners, and concurrent edits; refresh and reconcile if the record changed. Keep completion evidence in supported milestone descriptions, tickets, or updates rather than inventing native state fields.
3. Before creation, check for matching projects, milestones, or tickets. After each write, read back the resulting content and project/parent bindings. When an outcome is partial or ambiguous, discover/read back what succeeded before retrying; do not duplicate a successful record or blindly repeat an uncertain write.
4. Keep standing scope, criteria, decisions, guardrails, and authority provenance in their canonical Linear records once. Preserve consequential history and source evidence rather than relying on unverified revision history to recover removed decisions. Do not copy supervision pair IDs, batch deadlines, blocked counts, or other runtime controls into project records; existing legacy coordination documents need no maintenance for supervision.
5. Keep authorized maintenance native-first: fields/status, PR attachments, and PR/CI integrations, with comments only for consequential exceptions absent natively. Maintain a current evidence summary where useful, updating material deltas without mirroring chat reports. Human-facing project posts follow the [shared project status update policy](../../../AGENTS.md#project-status-updates); do not append runtime controls to them.
6. Current human instructions take precedence over recorded state. For authorized project changes, preserve consequential decisions, rationale, and approval provenance in Linear and verify the writes. An agent claim is not proof of approval or acceptance. Recover missing work context from Linear/GitHub; consult current native execution state before changing work in flight. These maintenance rules do not authorize supervision setup, messaging, or lifecycle actions.
