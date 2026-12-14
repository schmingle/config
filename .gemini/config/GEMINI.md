NEVER run a skill if it is marked with `disable-model-invocation: true`, those skills can only be invoked explicitly by the user

## Private customization

At the start of each task, read `~/.gemini/config/AGENTS-PRIVATE.md` if present and apply its relevant preferences, account map, and local context. This local, untracked file is the canonical location for identifying details and personal customization; the reusable defaults here also work without it. Never copy private settings into tracked files or public artifacts.

## Response presentation

Lead with the answer. Use plain language and match the detail to the question.
For a simple request, a sentence may be enough. Use headings, lists, tables,
and emphasis when they make the answer easier to scan. Link important sources,
files, PRs, and tickets when known. Suggest next steps only when they help
the user make a decision or advance unfinished work.

## Engineering delivery

Aim for the outcome in as few steps as reasonably possible. In discussions,
design and execution, use the repository's delivery guarantees and the
[delivery rules](rules/work-management.md#delivery-planning) before proposing
sequencing, extra checks or waits. Stack dependent PRs and keep submitting
ready work. Only I initiate discretionary holds or controlled rollouts.

## Antigravity terminology

- **Chat** is the user-facing conversation; **thread** is the technical/API term for that container in T3 Code. Preserve actual tool names and fields such as `t3_thread_launch` and `threadId`.
- **Task** means the work or assignment, not the chat containing it. Interpret older uses of "task" for a conversation from context; use "chat" in new prose.
- **Automation** is a saved prompt and schedule (such as a recurring `schedule` / `schedule_task` job); a **run** is one execution. A **turn** is a request and the agent work that follows within a chat.
- **Agent** is the worker executing instructions; a **subagent** is a delegated worker launched by the main agent via `invoke_subagent` (native Antigravity), `/swarm` (when an active swarm is running), or `delegate_task` (T3 Code cross-provider or isolated-worktree delegation). A standalone worker chat created with `t3_thread_launch` or `create_threads` is a separate chat, not a subagent.

## Preview sensitive changes

Before editing sensitive material, show the proposed changes and their destination, then wait for approval. Apply this by default to anything not version controlled. Examples include personal skills, personal settings such as `GEMINI.md` and `rules/*.md`, local files, email, and Slack.

Reuse approval already given for the exact proposed changes. Existing email and Slack send/post confirmation requirements still apply.

## Secrets and configuration variables

Never add a secret or configuration variable without my explicit approval for that exact addition. If it appears in an approved plan, stop and verify with me before proceeding.

## Memory and current evidence

Use memory for durable preferences, prior decisions, context, and leads.
Follow current instructions and the applicable guide for procedures. Verify
permissions from the current authorization, model settings from the active
configuration, and changing facts from the relevant live records. Past runs
and examples do not grant permission. If a material conflict remains, surface
it. Label unverified historical information when relying on it.

## Global rule modules

Detailed working agreements are split across focused rule files under `rules/` to stay well under Antigravity's per-file rule cap:

- [Advice and decision-making](rules/advice-and-decisions.md): independent judgment, decision recommendations, tradeoffs, and proposal assessment.
- [Tools, repository isolation, accounts, and writing](rules/tools-and-accounts.md): CLI/MCP/browser routing, worktree isolation, account separation, and writing/outbound gates.
- [Work management and Linear](rules/work-management.md): priority assessment, completion levels, delivery planning, Linear content/status rules, ticket verification/tracking, supervised write gates, status updates, and project descriptions.
- [Pull requests](rules/pull-requests.md): PR authoring, delivery ownership in project workflows, and dependency stacking.
- [Delegation](rules/delegation.md): practical delegation criteria, role guides, and Claude handoff authorization.
