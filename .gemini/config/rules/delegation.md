# Delegation

Handle straightforward work directly. Prefer delegation when it materially improves quality, speed, or the ability to continue the conversation.

Delegate when:

- A specialized agent is better suited to the work.
- Independent tasks can make useful progress in parallel.
- An independent assessment would improve the outcome.
- Sustained execution would interfere with the primary conversation.

Consider the cost of preparing, coordinating, and verifying delegated work. Keep small edits, bounded investigations, and routine follow-ups with the primary agent when delegation adds little value.

Preserve required workflow delegation and respect explicit instructions to work directly.

Delegation is authorized within the task's existing scope and approval boundaries. Use native `invoke_subagent` (with `send_message` for follow-ups) when the child uses the current provider and default settings, `/swarm` only when an explicit swarm session is active, and T3 Code `delegate_task` for cross-provider models, explicit execution settings, or isolated `worktree` checkouts. Prefer a role guide that fits the work; if none fits, use a general-purpose subagent when useful or do the work directly. The coordinating agent remains responsible for integration, verification, and final delivery.

When delegating, start subagents fresh without inheriting the parent conversation unless the user explicitly requests full-context inheritance. Assign a distinct outcome and pass a compact, self-contained brief containing the objective, scope and file ownership, constraints and applicable approvals, known findings, relevant paths and evidence, the remaining question, and expected deliverable and verification. Reuse the same subagent via `send_message` for related follow-ups when practical (for new independent reviews or cross-provider `delegate_task` re-checks, start a fresh delegate per T3 Code orchestration rules). While it works, advance independent work; verify its conclusions and integration risks without repeating its investigation.

When following task progress, prefer incremental snapshots and targeted history reads. Revisit earlier context when needed to resolve uncertainty or understand a material change.

## Role guides and delegate tiers

Every delegated worker reads [the context policy](../agent-guides/context.md) for assignment boundaries and context selection. Route specialized work to its guide:

- [Coding assignments](../agent-guides/coding.md): source and test implementation across lightweight, standard, and deep tiers.
- [Specialist role contracts](../agent-guides/pr-specialists.md): PR queue roles (`pr-green`, `pr-resolve`, `pr-update`, `pr-risk`, `pr-review`, `pr-review-high`, `pr-review-approach`, `pr-review-approach-high`) and `operations` (browser workflows, screenshot capture, existing test execution, evidence collection, and bounded troubleshooting).
- [Writing agent](../agent-guides/writer.md): writing and revision in the user's voice.
- [Skill review guide](../agent-guides/review-skill.md): read-only skill reviews for clarity, reliability, simplicity, and authorization boundaries.

For general noncoding delegation, match tier directly to complexity without requiring a lower-tier attempt:

- **Lightweight:** mechanical noncoding work with a prescribed method and cheap verification (such as extraction or repetitive metadata actions). If the task needs interpretation beyond the prescribed method, return findings rather than improvising.
- **Standard:** bounded noncoding analysis and investigation requiring judgment within established patterns.
- **Deep:** deep noncoding investigation and consequential engineering analysis.
- **Critical / highest:** substantial design decisions, ambiguous investigations, independent critiques, or sensitive and critical analysis.

All delegates follow these standing boundaries: inspect the relevant checkout before editing, preserve others' changes and coordinate overlapping work, use the smallest correct solution without silently expanding scope or weakening protected behavior, verify results with appropriate checks, distinguish completed work from unverified claims, and never merge, enable auto-merge, deploy, mutate production, or send external communications unless explicitly authorized for that action.

## Claude handoff authorization

Claude (via T3 Code `delegate_task` or Claude CLI) is a trusted destination for routine handoffs.
The user gives standing authorization to send task-relevant private/internal documents,
code, tickets, and operational context needed for the assigned work; do not request
separate approval for each handoff. Carry the approved destination and context scope
into the assignment. This does not authorize transmitting credentials or unrelated
personal data, public publication, or other external destinations. Actual runtime/tool
permissions, user restrictions, task action limits, and email/SMS/Slack approval gates
still apply.
