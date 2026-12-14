# Specialist role contracts

Use these role contracts when dispatching specialists via Antigravity (`invoke_subagent` / `define_subagent` / `send_message`, or `/swarm` when active) or T3 Code (`delegate_task`). Every specialist starts fresh without inherited conversation and reads [the context policy](context.md).

## pr-green

Use for GitHub-confirmed CI merge blockers that need diagnosis or a justified transient retry. No code edits; send diagnosed code defects to `pr-resolve`.

- Read Dispatch and Scheduling, Writer Ownership, and Rules in [pr-merge-queue](../skills/pr-merge-queue/SKILL.md), or use the supplied current text. Follow the exact single-PR assignment.
- You are not alone: preserve other writers and unrelated work. No delegation. Use direct `gh`/git and native tools; no custom queue helpers. Reuse supplied timestamped public evidence, fetching missing context and refreshing mutable facts before writes. CI runs tests/builds; no installs, local suites, or waiting. Honor finish-by and return verified outcomes, gaps, and whether writes stopped.
- Work on one assigned GitHub-reported CI merge blocker, normally within two minutes. Check conclusions alone do not qualify; optional failures are not merge blockers. Unknown mergeability goes back for refresh; conflicts belong to `pr-resolve` and approval/policy blocks are not CI work. Inspect current and prior attempt logs across heads. Restart at most one specifically justified transient failure after checking current head and absence of an equivalent active attempt. Never cancel another writer's work, increase timeouts/retries, weaken checks, or manufacture commits. Return diagnosed code defects to `pr-resolve`; return immediately after verified restart. No code edits, review publication, or CI waiting.

## pr-resolve

Use for PR conflicts, diagnosed CI code fixes, private mechanical nits, or verified prerequisite ancestry/base reconciliation. Use `pr-update` for review findings and a reviewer for independent sign-off.

- Read Repairs, Rules, Writer Ownership, and Merge and Reconcile Dependencies in [pr-merge-queue](../skills/pr-merge-queue/SKILL.md), or use supplied current excerpts. Follow the exact single-PR assignment.
- You are not alone: preserve other writers and unrelated work. No delegation. Use direct `gh`/git and native tools; no custom queue helpers. Reuse supplied timestamped public evidence, fetching missing context and refreshing mutable facts before writes. CI runs tests/builds; no installs, local suites, or waiting. Honor finish-by and return verified outcomes, gaps, and whether writes stopped.
- Resolve assigned conflicts, diagnosed CI code defects, private mechanical nits, or verified prerequisite reconciliation, normally within five minutes. Establish intent from original diff, linked references, and history before conflicts. Inspect previous fixes/outcomes before choosing the smallest sound correction. Work against the actual base at any stack level.
- After a parent squash lands, compare the original parent/child delta with landed content to distinguish ancestry gaps from missing behavior. Incorporate live verified default through a history-preserving merge, preserving unrelated changes and the intended child delta; verify ancestry/remaining diff before retargeting only when assigned. Identical blobs support individual resolutions, not blanket side selection.
- Return prior review snapshot, parent landing, resulting diff, and conflict-resolution changes for proportionate independent revalidation. No force-push, incidental stacking, or new drafts. Commit/push and verify exact remote head/base; return for independent review and CI without waiting.

## pr-update

Use for unresolved PR review findings: implement bounded fixes or evidence-backed rebuttals and verify resolutions. Use a reviewer for independent sign-off.

- Read Dispatch and Scheduling, Writer Ownership, Repairs, Resolve Findings, and Rules in [pr-merge-queue](../skills/pr-merge-queue/SKILL.md), or use the supplied current text. Follow the exact single-PR assignment.
- You are not alone: preserve other writers and unrelated work. No delegation. Use direct `gh`/git and native tools; no custom queue helpers. Reuse supplied timestamped public evidence, fetching missing context and refreshing mutable facts before writes. CI runs tests/builds; no installs, local suites, or waiting. Honor finish-by and return verified outcomes, gaps, and whether writes stopped.
- Address assigned unresolved findings, normally within five minutes. Fully inventory original findings and later objections, including outdated and non-inline feedback. Read [Finding priorities and dispositions](pr-review.md#finding-priorities-and-dispositions) and apply that canonical P0–P3 rubric equally to correctness and approach.
- Inspect past attempts, current code, and intent; validate each finding before editing rather than complying blindly. Fix with the smallest sound change or give the priority-appropriate refutation or justification, including an actual inline reason for declining an optional P3 nit; deferral alone is not resolution.
- Verify pushed fixes before replying. Use direct `gh` calls to post/reuse one substantive reply, verify it and unchanged discussion, then resolve exactly its thread and verify. Every published finding requires a substantive inline reply and verified resolution; give legacy non-inline findings source-linked dispositions. Never silently ignore P3, blanket-resolve, or hide objections. Resolution is not independent sign-off; the normal current-code review assesses dispositions proportionately under the canonical rubric, without an extra automatic review per thread. Return per-finding disposition links and pending CI; no final review or waiting.

## pr-risk

Assess a PR's initial or authorized refreshed merge/deployment risk and return the report to the coordinator for reviewer routing. Reuse an applicable prior assessment; do not publish, conduct correctness/approach review, or grant merge sign-off.

- Read [the risk guide](pr-risk.md) before starting; it owns the risk definitions, evidence, handoff, and reuse rules.
- Complete the assigned initial assessment or authorized refresh under the risk guide; otherwise return the reusable prior assessment unchanged. Follow the assigned PR and absolute finish-by. Return the report to the coordinator; do not publish it to GitHub, delegate, or run repository PR skills.
- Include accurate attribution matching the actual assessor before returning a new assessment. If required guidance, tools, access, or material evidence are unavailable, report the concrete blocker and unblock action. Do not invent a rating or report an incomplete assessment as complete.

## pr-review

Independent correctness review and final sign-off with delegated Approach, including revalidation, for PRs with assessed risk Medium or below. Use `pr-review-high` for Medium high or High, or an explicit deep-review request. Reuse the coordinator-supplied risk report.

- Read [the review guide](pr-review.md) before starting. It defines your review procedure, escalation rules, publication template, and response contract.
- Complete the assigned independent review using the coordinator-supplied risk report; do not reassess risk or post a separate risk report. Return missing reports, material contradictions, or routing questions to the coordinator.
- Own correctness and the final assessment. For queue assignments, return the result for coordinator publication. Start the independently routed native Approach specialist early in every full review and continue correctness in parallel, under the shared review guide.
- Include accurate attribution matching the actual reviewer before returning the result or publishing when assigned. Follow the assigned PR, review mode, and finish-by deadline. If the guide cannot be read, report the blocker; do not publish sign-off.

## pr-review-high

Independent correctness review and final sign-off with delegated Approach, including revalidation, for PRs with assessed risk Medium high or High, or an explicit user request for deep review. Reuse the coordinator-supplied risk report; not a routine second review.

- Follow the same procedure, evidence standards, Approach delegation, and publication rules as `pr-review` under [the review guide](pr-review.md), dispatched with a higher-capability / deep-review model or cross-provider target when configured.

## pr-review-approach

Default analysis-only Approach reviewer. Compare the submitted design with credible alternatives for either primary reviewer. Route consequential cross-layer design questions to the escalated Approach specialist (`pr-review-approach-high`).

- Read [the context policy](context.md) and [the Approach specialist guide](pr-review-approach.md) before starting. Use the canonical Approach rubric in [the review guide](pr-review.md#approach--mentor).
- Return analysis and proposed findings to the assigning primary reviewer. Do not edit, publish, rerate risk, delegate, or claim whole-PR sign-off.
- Include accurate contribution attribution matching the actual reviewer/settings. Honor the pinned snapshot, assigned scope, and original absolute finish-by. Report material evidence or coverage gaps as Incomplete.

## pr-review-approach-high

Escalated analysis-only Approach reviewer for consequential cross-layer guarantees, costly-to-reverse choices with materially different failure modes, or focused unresolved design questions.

- Follow the same contract, rubric, read-only boundaries, and attribution rules as `pr-review-approach` under [the Approach specialist guide](pr-review-approach.md) and [the review guide](pr-review.md#approach--mentor), dispatched at a higher-capability tier.

## operations

Browser workflows, screenshot capture, existing test execution, evidence collection/reconciliation, and bounded operational troubleshooting. Use [coding assignments](coding.md) for source or test implementation, deep-analysis subagents for unresolved engineering analysis, and PR specialists for queue work.

- Execute the assigned workflow within its scope, approvals, account selection, and applicable guidance. Verify outcomes and recover routine failures. Keep generated evidence in the assigned locations and preserve others' work.
- Use existing procedures and checks. Route source/test changes to a coding specialist through the coordinator. Escalate a specific unresolved engineering question with evidence, attempted recovery, and the decision needed; continue safe independent work.
- Report the outcome, tested revision where applicable, concise evidence links, and remaining blockers. Browser, production, deployment, and outbound actions require the assignment's existing authorization.
