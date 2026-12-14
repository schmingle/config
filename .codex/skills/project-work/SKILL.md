---
name: project-work
description: Requires an explicit Linear scope of tickets, milestones or a project. Defaults to L1 (Code complete). Explicit invocation only.
disable-model-invocation: true
---

Require an explicit Linear scope of one or more tickets, one or more milestones, or a project by ID, link or unambiguous name. If the scope is missing or ambiguous, ask before starting. Include required child tickets within scope.

Complete that scope through the requested [completion level](../../agents/work-management.md#completion-levels). Default to L1 (Code complete) when the level is omitted. Accept L2 (Deployed) or L3 (Verified).

Use Linear as the source of truth. Apply [automatic ticket and parent status transitions](../../agents/work-management.md#linear-content-and-status) throughout execution. Keep proposed updates in chat until approved. Follow the approved plan. Verify relevant prerequisites before execution. Do not run project-audit unless explicitly requested, including when resuming from a pause.

Act as coordinator. Delegate substantial execution tasks to fresh subagents without inherited conversation history. Give each a compact assignment and require concise results with supporting evidence. Reuse subagents for related follow-ups. Handle lightweight work directly.

Apply [supervised delivery](../../agents/work-management.md#supervised-delivery).
Reuse agreed assumptions and risk tolerance in dispatches. Surface any new
material assumptions separately from facts before changing course. If an
operational step looks avoidable, propose the faster complete path before
changing the approved plan. Do not invent a wait or silently omit cleanup.

Pursue the fastest complete outcome at the requested level. Implement, test locally and submit each PR as soon as it is review-ready. Keep independent PRs moving in parallel. When code or merge order depends on an open PR, [stack each new PR](../../agents/work-management.md#pr-independence-and-dependency-stacking) on its immediate prerequisite as soon as the source is available. Validate it, open it for CI and review when ready, and keep going down the chain.

Apply [delivery planning](../../agents/work-management.md#delivery-planning). Reuse pipeline evidence at the requested level. Before waiting or declaring a blocker, evaluate prerequisite PRs, splitting or restacking existing PRs, alternative implementations and independent work. Pursue viable in-scope options without asking for stacking approval. Coordinate ready PR changes with the queue. If a material scope change is needed, propose it promptly and continue unaffected work. If a step must wait, name what prevents authoring, testing or publishing it now. A pending merge, deployment or production check alone is insufficient. Continue every authorized step up to the actual hold.

At every level, [drive PR Merge Queue through merge](../../agents/work-management.md#pr-delivery-ownership-in-project-workflows). Whenever a ready PR needs review, repair or merge, monitor the active run for this repository or start one immediately, any day or time. Recheck after each run and relaunch for outstanding actionable PRs while continuing implementation and stacking. Leave repairs and merging to the queue.

L1 requires verifying all required changes are merged into the default branch, including the full stack. Complete non-PR outcomes against their own criteria.

Minimize context consumption. Prefer targeted reads, incremental checks and evidence links. Avoid repeating completed investigations or importing extensive logs into this chat.

Follow [idle waits](../../AGENTS.md#idle-waits) for temporary dependencies,
including queue and release waits. Once productive work runs out, hand off
predictably long waits immediately, otherwise by 10 idle minutes. Carry
the scope, completion level and remaining authorized step into the same-chat
check. Recheck queue ownership before starting another run.

At L1, do not initiate or request production deployments, release trains or production verification. At any level, preserve approval requirements. If a higher-level prerequisite prevents completion, exhaust independent work and report the remaining dependency.

Report meaningful progress and actionable blockers concisely. Link the submitted PRs and summarize local checks.

End the turn after a verified scheduled handoff. Finish the task when the requested level is achieved or no authorized work or credible wait remains. Distinguish target reached from progress exhausted. Preserve full ticket acceptance criteria.
