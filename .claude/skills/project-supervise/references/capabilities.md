# Claude Mechanics

How this protocol maps onto Claude controls. This reference grants no authority
and starts nothing. Confirm each control from the tools and records the current
chat actually exposes; a tool name, installed CLI or another chat's
authentication does not establish it. Report a missing control as a gap rather
than inventing a replacement.

## Mapping

- **Shared supervisor chat.** The interactive Claude chat where the user directly
  invokes `/project-supervise` for shared supervision. It owns heartbeat setup and
  control, receives direct user controls and answers, and can reach local project
  chats only through session messaging tools it exposes, such as `ListAgents` and
  `SendMessage`.
- **Heartbeat.** One cloud scheduled task created or updated through the
  `schedule` skill (`/schedule`; the `RemoteTrigger` tool where exposed). Its prompt
  is the skill invocation with effective parameters. Every run starts a new cloud
  session that clones the attached repositories and uses the attached connectors.
  A run has no local filesystem, worktree or local chat access, cannot dispatch
  local workers, and can read Linear and GitHub only through attached connectors,
  clones or authenticated CLIs. Pause and resume turn the task off and on; verify
  with the task's returned state and next run time.
- **Project chat.** A local interactive Claude chat working in its project's
  verified repository. It has no schedule.
- **Workers.** Subagents launched by the project chat with the `Agent` tool:
  `coding-low`, `coding-medium` or `coding-high` for source and test changes,
  `delegate-*` tiers for noncoding analysis and mechanical work, and PR specialists
  only within queue ownership. Start them fresh, not forked. Follow up with
  `SendMessage` to the returned agent ID; background subagents notify the project
  chat on completion. A subagent is not a separate durable chat: it lives within
  the project chat's session.
- **Worktrees.** Give each writing worker its own checkout with the `Agent` tool's
  `isolation: "worktree"`, or a verified `git worktree add` checkout reported as
  unmanaged. `EnterWorktree` and `ExitWorktree` move the project chat itself and
  change its working directory; do not use them to isolate workers.
- **Off-hours queue.** Run the repository's saved, user-approved queue scheduled
  task now through the `schedule` skill. That starts a separate cloud session
  with its own clone. Check its recent runs for an active one first.

## Gaps

1. **Cadence.** Cloud scheduled tasks reject cron cadences more frequent than
   hourly, so the Codex 15-minute heartbeat becomes hourly at best. A session-bound
   `/loop` stops with its session and does not replace the heartbeat.
2. **Continuity.** Each run is a fresh session with no shared chat history.
   Saved settings come from the prompt; clocks and pending asks come from readable
   prior-run records or timestamped Linear and GitHub evidence, or stay unverified.
3. **Self-control.** A run can pause its task, read prior runs, or check other
   chats only when its session exposes and authorizes those controls. Otherwise it
   reports **Pause due** or the needed action for the user or shared supervisor chat.
4. **Reaching local chats.** A cloud run can't reach local project chats unless a
   verified messaging path exists. Nudges and relays then become reported owner
   actions, delivered by the user or the shared supervisor chat.
5. **Notification.** Reports stay in the run's chat and the task's run history.
   No push notification is documented. Do not substitute Slack, email or Linear
   posts, which keep their own authorization and confirmation gates.
6. **Worker lifetime and messaging.** Subagents end with the project chat's
   session and may be unable to message the project chat before their turn ends.
   A worker escalation may therefore arrive only in its result; the project chat
   answers through `SendMessage` to resume it. Use no roster entry that has no
   Claude wrapper, such as the Codex `operations` role; choose the nearest listed
   agent whose description fits, or report the gap.
7. **Denials and partial setup.** Report a denial separately from a missing
   capability, and never route around it through another transport, shell cron,
   launchd, global permission change or runtime registry. After partial setup,
   keep known task and agent IDs, use the controls that still work, and report what
   is active, off, running or unknown.

Static review of these files does not prove live scheduling, continuation,
cancellation or delivery.
