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
material assumptions separately from facts before changing course. If a
simpler approach emerges, raise it before investing in avoidable work.
Propose material plan changes for approval and continue independent work.
Verify cleanup against what was introduced, including temporary resources.
Do not invent a wait or silently omit cleanup.

Pursue the fastest complete outcome at the requested level. Implement, test locally and submit each PR as soon as it is review-ready. Keep independent PRs moving in parallel. When code or merge order depends on an open PR, [stack each new PR](../../agents/work-management.md#pr-independence-and-dependency-stacking) on its immediate prerequisite as soon as the source is available. Validate it, open it for CI and review when ready, and keep going down the chain.

Pass the [PR authoring rules](../../agents/work-management.md#pr-authoring) to workers before branch creation. Link every implementation ticket and use `Related to` for parent context.
Apply [review readiness and merge holds](../../agents/work-management.md#review-readiness-and-merge-holds)
to each PR independently, including on resumption. Have the author ready
completed drafts promptly. Use `noautomerge` for established merge-only
holds so the queue can review and repair the stack in parallel.

Apply [delivery planning](../../agents/work-management.md#delivery-planning). Reuse pipeline evidence at the requested level. Before waiting or declaring a blocker, evaluate prerequisite PRs, splitting or restacking existing PRs, alternative implementations and independent work. Pursue viable in-scope options without asking for stacking approval. Coordinate ready PR changes with the queue. If a material scope change is needed, propose it promptly and continue unaffected work. If a step must wait, name what prevents authoring, testing or publishing it now. A pending merge, deployment or production check alone is insufficient. Continue every authorized step up to the actual hold.

At every level, [drive PR Merge Queue through merge](../../agents/work-management.md#pr-delivery-ownership-in-project-workflows). Whenever a ready PR needs review, repair or merge, monitor the active run for this repository or start one immediately, any day or time. Recheck after each run and relaunch for outstanding actionable PRs while continuing implementation and stacking. Leave repairs and merging to the queue.

L1 requires verifying all required changes are merged into the default branch, including the full stack. Complete non-PR outcomes against their own criteria.

Minimize context consumption. Prefer targeted reads, incremental checks and evidence links. Avoid repeating completed investigations or importing extensive logs into this chat.

Follow [idle waits](../../AGENTS.md#idle-waits) for temporary dependencies,
including queue and release waits. Once productive work runs out, hand off
predictably long waits immediately, otherwise by 10 idle minutes. Carry
the scope, completion level and remaining authorized step into the same-chat
check. Recheck queue ownership before starting another run.

At L2 and L3, minimize elapsed time to deployment and verification. Before
waiting for a scheduled release, check whether a live or newly started rollout
already includes the required changes. Follow it through verification if so.
Otherwise compare the next scheduled release with faster supported options,
including manual dispatch. Pursue the fastest authorized path. If it needs
approval, recommend it promptly with the scope, tradeoffs and time saved.
Recheck when circumstances change and replace obsolete scheduled checks.
Keep independent work moving. Avoid duplicate or competing deployments.

At L1, do not initiate or request production deployments, release trains or production verification. At any level, preserve approval requirements. If a higher-level prerequisite prevents completion, exhaust independent work and report the remaining dependency.

## Progress reports

In this chat, give a short, self-contained report every 10 minutes during
active work, immediately when a new blocker arises, and at handoff or
completion. Batch routine worker updates. Skip unchanged reports during
passive waits. Keep the idle check schedule and Linear posting rules separate.

**Status**

1. Lead with the target and percentage achieved. Show the fraction of agreed
   deliverables that meet the requested level, counting each once even if
   split across PRs. For L1, count required code only once merged into the
   default branch. Explain scope changes. If the total is unknown, report
   verified counts until a percentage is defensible.
2. Summarize work in progress separately, including what passed locally,
   submitted PR links, what happens next and any waits such as CI or the
   merge queue. Say whether independent work can continue.

**Blockers**

3. List every outstanding action only the user can take, what it holds up
   and the exact decision needed. Link or include the full approval details.
   Write “None” when no user action is needed.

Number all list items in one sequence across both sections. Continue from
the last Status number, with no letter prefixes. Keep open blocker numbers
stable across reports so the user can reply by number alone. Leave gaps
when items close and never reuse a blocker number for a different decision.
A reference by number does not waive any required explicit confirmation.

End the turn after a verified scheduled handoff. Finish the task when the requested level is achieved or no authorized work or credible wait remains. Distinguish target reached from progress exhausted. Preserve full ticket acceptance criteria.
