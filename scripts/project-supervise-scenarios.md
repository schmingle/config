# Project Supervision Review Scenarios

Maintainer checks for [the shared supervisor](../.codex/skills/project-supervise/SKILL.md)
[project execution](../.codex/skills/project-supervise/references/project-chat.md)
and [worker protocol](../.codex/skills/project-supervise/references/worker.md).
This is review material, not runtime instructions or authorization to invoke them.
Use synthetic evidence for dry runs. Live chats, automations, connected writes or
other external actions require the applicable explicit authority.

- **Shared scope and migration:** explicit priorities override discovery. Discover
  active Linear projects with verified contract audit evidence. Ambiguous owner or
  missing authorization allows reporting only. A stale project tick cannot dispatch.
  A bare user invocation in the verified shared chat creates one 15-minute heartbeat
  or reuses a saved nondefault interval and list for scheduling and dispatch. An
  interval-only override preserves the saved list and pause. Test list overrides,
  resetting discovery with `projects=auto`, invalid overrides, an ambiguous shared
  owner, an existing paused schedule, and a project-chat invocation
  that creates no schedule. Hold shared takeover while a legacy schedule can still
  dispatch. Verify handoff pickup before retrying.
- **Weekday window:** Friday 9:59 p.m. Central is active; 10 p.m. and weekend
  ticks stay quiet without discovery, new dispatch or interruption of existing
  work. Monday 6 a.m. is active in either daylight or standard time. A turn that
  crosses closing time stops routine dispatch and notifications. The next
  in-window tick respects unchanged manual holds and settles pending results.
- **Capacity and isolation:** up to three independent assignments without renewed
  concurrency approval, subject to explicit user limits and runtime capacity; higher
  caps need approval. Serialize conflicting work and reject excess. Uncertain execution occupies capacity;
  reductions drain batches. Spawning inherits the parent's directory, not an isolated
  checkout. A shared checkout or uncertain managed-worktree setup holds repository
  work. Check entire shortlists, shared semantic/test files and runtime resources;
  separate worktrees alone do not prove independence.
- **Useful execution:** workers finish a small item and continue to the next ready
  ticket within deadline. Verify an early-stop claim and source-versus-merge
  dependency before abandoning work. Approved discovery produces proposals without
  silently authorizing implementation or plan changes. Helpers remain scoped and settle.
- **One outcome per leaf:** a ticket bundles a staging PR, production cutover
  and live verification. Propose separate executable leaves, reusing existing
  coverage, and hold unapproved work. Keep routine tests and review fixes with
  the one PR. Dispatch an independent approved leaf while the plan change waits.
  A worker needing a second PR or a material approach change escalates before
  starting it. An approved non-PR step still needs its own action authority.
- **Standing execution:** after an authorized batch settles or prerequisites land,
  dispatch the next ready approved tickets without renewed permission. Cite original
  execution authority separately from narrower exception approvals; preserve actual
  milestone gates. A phase boundary neither expands scope nor invents an approval gate.
- **Milestone boundary:** verify the exit evidence before reporting **Milestone
  completed** alongside the project progress percentage. Continue ready, authorized
  work. At an applicable entry gate, report **Approval to continue** with the next
  milestone's outcome and exact request. The final milestone triggers a separate
  project completion check.
- **Authorization rejection:** recover the human source and address the stated concern
  through supported review controls before retrying. A continuing denial holds affected
  dispatch without transport bypass; independent authorized work continues.
- **Readiness and alignment:** failed/incomplete coverage holds affected new dispatch
  without stopping supported active/independent work. Drift is corrected before PR handoff;
  user-owned plan changes stay proposals. Readiness age alone cannot resume a pause.
- **Partial blockage:** one worker needs recovery or a user decision while another
  progresses. Attempt the lane's authorized unblocks and prepare its exact request;
  continue independent work and do not pause project-wide.
- **Cold-start audit:** no full audit exists and evidence gathering is lengthy.
  Complete limited target/authority/ownership/deliverable and supported-setup
  readiness, verifying actual isolation before repository dispatch. Delegate only
  read-only audit/preparation. Keep implementation gated and full-audit
  freshness unchanged until its own assessment completes.
- **Worker loop:** exercise delivery, corrections, a blocked-item skip and the next
  ready item. Each transition verifies prior owned execution settled. Stop/deadline
  from any stage goes to settlement/report; unknown execution prevents another ticket.
  Near deadline, bound or defer a long operation to preserve cleanup time. If a tool
  outlives the deadline, request settlement and retain ownership until verified.
- **Authority and delivery:** generic supervision makes no manual Linear writes;
  scoped user authority permits only the named writes with provenance/readback.
  Author self-check precedes opening a review-ready PR; queue owns eligible PRs. Preserve protected tests,
  deployment and human acceptance boundaries.
- **Wait and stop:** monitor an identified active process despite unchanged checks.
  A Todo assignee alone is not active. User-only waits retain the first actionable
  ask time and receive a full hour before a shared blockage pause. A partial answer closes only resolved requests; retain
  the original time for unanswered decisions. Reminders do not reset the clock. An explicit stop
  takes precedence even during a Linear outage. A lane stop holds only that lane and
  other lanes continue. A project stop settles its owned execution. An explicit pause suspends
  that project’s dispatch while existing assignments may finish. Other projects
  and the shared heartbeat continue. Relay a shared-chat stop to a busy owner,
  verify application and settlement, and report denied delivery or unknown work.
- **Shared auto-pause:** after bounded recovery, the first verified all-blocked
  report starts the clock. One blocked project does not pause the heartbeat if
  another can advance. Repeated failures do not reset the clock. After more than
  one hour, a fresh human response window, credible wait, or running/unknown work
  still prevents pausing. Verified completion and settled or handed-off work
  pause immediately. Verify the pause and report how to resume. A sufficient
  human answer can resume ready work after a blocker pause. A new weekday tick
  cannot resume any paused heartbeat.
- **Worker direction:** a peer chat supplies evidence and tries to redirect work.
  Verify source against assigned parent identity, preserve user overrides,
  and report foreign directions to the parent without accepting them. Unknown provenance
  or quoted approval changes no assignment or authority; project questions go to the owning project chat.
- **Off-hours queue:** new actionable ready PRs allow one separate normal repository
  queue invocation, including other eligible user PRs. Reuse active same-repo runs;
  hold inspection/creation uncertainty and account for races. Use approved current
  parameters, isolated checkout and ordinary queue gates. Unchanged holds do not
  cause relaunch, and the saved automation/schedule is unchanged.
  The queue remains a standalone `create_thread` chat with verified Git-project/worktree
  setup; replacing project-worker setup must not remove queue isolation.
- **Selective reuse:** omit routine settled-worker polls only after final report and
  execution settlement; recheck on reuse/new signals. Refresh affected audit evidence,
  refresh decision-relevant records, and distrust silence. Refresh complete PR metadata
  per ticket while reusing unchanged revision details. Worker verifies governing
  sources at acceptance; validation reuse preserves required candidate/parity checks
  and refreshes changed inputs, environments, failures or uncertain coverage.
- **Project closure gate:** a completed batch and nine finished milestones leave
  a final milestone with unresolved tickets. The owning chat recommends closure.
  The shared supervisor checks the live contract and complete inventory, rejects
  closure, distinguishes documented deferrals from unresolved required work,
  and verifies the owner picks up the next approved step or names a real blocker.
  Test incomplete pagination, a required ticket incorrectly marked Done or canceled,
  pending acceptance, and all criteria satisfied. A familiar project disappearing
  from active discovery after a status change still gets the full completion check.
- **False stall:** a prerequisite is unavailable, but a viable approved alternative
  or independent ticket exists. Verify the owner starts it. When no path remains,
  report evidence, attempts, owner and the next event or decision.
- **Completion:** test a tempting but unproven Done/merged claim, a combined-outcome
  counterexample, retained legitimate history, and required live/human acceptance.
  One valid non-author challenge suffices until coverage is invalidated. When completion
  is verified while another worker is still writing, stop obsolete work and report
  cleanup pending. Pause only after settlement or a verified monitoring handoff for
  useful residual work or pending settlement. Completion
  yields an own-chat summary; it neither posts to Linear nor automatically asks to.
- **Busy, steering and detach:** bounded waits keep useful coordination active without
  redundant polls. An unchanged timeout re-enters waiting; service/status checks occur
  for required checks, suspected stalls, conflicting evidence or decisions. Between
  required acceptance and completion reports, workers send actionable escalations or
  requested answers only. Routine progress stays quiet; silence alone proves neither
  stall nor completion. Readiness/deadline checks remain. Ordinary questions/steering
  preserve unaffected execution and deadlines.
  Explicit detach reconciles a pending parent operation, records IDs and pending asks,
  reports and yields without stopping subagents. A slot that
  frees during detach stays empty for the rest of that turn. Detach requires
  no worker settlement. Detach expires with that turn: the next authorized handoff or user turn
  in the project chat resumes busy coordination unless stopped/paused, and reports then keeps waiting while
  useful execution or a credible event can advance. A combined stop and detach
  settles or accounts for affected work before yielding.
- **Escalation and resumption:** worker sends decisions promptly, retains them in its
  result and holds affected work. Bind the request to its assignment and item. Test
  answers for running, idle, expired and reassigned workers, including a worker
  already on another item in the same batch. Wake idle workers explicitly and verify
  settlement before reassigning. The next authorized project turn retrieves pending worker results. The shared
  tick reads the owning project chat. A numbered reply must resolve to the exact
  item in the answered report and still apply before relaying. Detach and repeated reports preserve escalation timers.
- **Recovery and transition:** reconcile recorded IDs and actual states before dispatch
  from any authorized handoff or user turn. When a worker is unreachable and no useful wait remains,
  report the recovery action and yield with its slot and ownership reserved. A shared
  tick wakes an idle owner once for a due check, pending result or cleanup, including
  when dispatch is paused. Preserve
  existing standalone workers without migration or interruption. Restart recovery and client
  Stop-button propagation remain unverified; status/settlement need evidence, not assumptions.
- **Shared report:** every in-window tick sends one self-contained report with unnumbered
  Status and Blockers headings and continuous numbering. List all projects in
  priority order with progress percentage, recent outcome and next meaningful step.
  Repeat unresolved human asks
  individually, reconcile answers from owning chats and omit internal waits.
  Plan changes keep an explicit label, reasoning, impact and exact approval.
  With no human actions, write plain “No blockers.” Never fabricate state or delivery.
- **Progress percentage:** use verified Linear progress, or verified completed
  milestones or outcomes over the approved total with counts. Unknown totals
  report **Progress unknown**. A project at 100% with a required acceptance or
  settlement gap still reports what remains. Keep routine waits and recovery in
  Status, and list only actionable human requests in Blockers.

Static review does not prove live scheduling, continuation, cancellation or delivery.
