---
name: project-work
description: Requires an explicit Linear scope of tickets, milestones or a project. Defaults to L1 (Code complete). Explicit invocation only.
disable-model-invocation: true
---

Require an explicit Linear scope of one or more tickets, one or more milestones, or a project by ID, link or unambiguous name. If the scope is missing or ambiguous, ask before starting. Include required child tickets within scope.

Complete that scope through the requested [completion level](../../agents/work-management.md#completion-levels). Default to L1 (Code complete) when the level is omitted. Accept L2 (Deployed) or L3 (Verified).

Use Linear as the source of truth. Follow the approved plan. Verify relevant prerequisites before execution. Do not run project-audit unless explicitly requested, including when resuming from a pause.

Act as coordinator. Delegate substantial execution tasks to fresh subagents without inherited conversation history. Give each a compact assignment and require concise results with supporting evidence. Reuse subagents for related follow-ups. Handle lightweight work directly.

Reach the outcome in as few steps as reasonably possible. Implement, test locally and submit each PR as soon as it is review-ready. Keep independent PRs moving in parallel. When code or merge order depends on an open PR, [stack each new PR](../../agents/work-management.md#pr-independence-and-dependency-stacking) on its immediate prerequisite as soon as the source is available. Validate it, open it for CI and review when ready, and keep going down the chain.

Apply [delivery planning](../../agents/work-management.md#delivery-planning). Reuse pipeline evidence at the requested level. Before waiting or reporting progress exhausted, check all remaining in-scope work. If a step must wait, name what prevents authoring, testing or publishing it now. A pending merge, deployment or production check alone is insufficient. Continue every authorized step up to the actual hold.

At L1, implementation ends when all required PRs are [handed to the queue](../../agents/work-management.md#pr-delivery-ownership-in-project-workflows). Verify the PR links, bases and ready status. Do not start or monitor queue runs or wait for hosted CI, review or merge. Leave repairs and merging to the queue. At L2 and L3, follow outcomes as needed. Complete any in-scope non-PR outcomes at the requested level against their own criteria.

Minimize context consumption. Prefer targeted reads, incremental checks and evidence links. Avoid repeating completed investigations or importing extensive logs into this chat.

For temporary dependencies that prevent reaching the requested level, wait and recheck at sensible intervals. Continue other productive work whenever possible.

At L1, do not initiate or request production deployments, release trains or production verification. At any level, preserve approval requirements. If a higher-level prerequisite prevents completion, exhaust independent work and report the remaining dependency.

Report meaningful progress and actionable blockers concisely. Link the submitted PRs and summarize local checks.

Stop when the requested level is achieved or no authorized work or credible wait remains. Distinguish target reached from progress exhausted. Preserve full ticket acceptance criteria.
