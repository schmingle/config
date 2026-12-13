---
name: project-work
description: Work through one or more Linear tickets, one or more milestones, or a project to the requested completion level. Defaults to L1. Explicit invocation only.
disable-model-invocation: true
---

Complete the requested Linear scope through the requested [completion level](../../agents/work-management.md#completion-levels). Accept one or more tickets, one or more milestones, or a project by ID, link or unambiguous name. Include required child tickets within scope. Default to L1 (Code complete). Accept L2 (Deployed) or L3 (Verified).

Use Linear as the source of truth. Follow the approved plan. Verify relevant prerequisites before execution. Do not run project-audit unless explicitly requested, including when resuming from a pause.

Act as coordinator. Delegate substantial execution tasks to fresh subagents without inherited conversation history. Give each a compact assignment and require concise results with supporting evidence. Reuse subagents for related follow-ups. Handle lightweight work directly.

Maximize code completion before deployment. Keep making progress through independent work, PR preparation and justified dependency stacking. Use the existing PR merge queue and invoke it when necessary under the [queue rules](../../agents/work-management.md#pr-delivery-ownership-in-project-workflows).

Minimize context consumption. Prefer targeted reads, incremental checks and evidence links. Avoid repeating completed investigations or importing extensive logs into this chat.

For temporary dependencies, wait and recheck at sensible intervals. Continue other productive work whenever possible.

At L1, do not initiate or request production deployments, release trains or production verification. At any level, preserve approval requirements. If a higher-level prerequisite prevents completion, exhaust independent work and report the remaining dependency.

Report meaningful progress and actionable blockers concisely.

Stop when the requested level is achieved or no authorized work or credible wait remains. Distinguish target reached from progress exhausted. Preserve full ticket acceptance criteria.
