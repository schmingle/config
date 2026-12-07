# Shared agent launcher

Use [agent-launch](agent-launch) from either Codex or Claude to execute one scoped
role. The caller does not select a direction or replace execution settings. Native
Codex roles read their model, effort, and instructions from the canonical Codex
agent TOML; Claude-backed roles use the shared Claude profile. Wrapper settings are
not executor identity. Configuration adaptation remains one-way Codex to Claude. This document owns
the common assignment, permission, lifecycle, and verification rules. Provider
guides add their actual differences; role guides own task-specific evidence and
acceptance. Specialized workflows retain their own entrypoints and recovery rules.

## Assignment and execution

Save a JSON assignment with restrictive permissions outside the checkout and
configuration repository:

- `objective`, `scope`, and `expected_result`: nonempty strings.
- `owned_paths`: string array of files/modules the task may edit; empty for analysis.
- `constraints`, `approvals`, `sources`, and `verification`: string arrays. Carry
  actual approvals and prohibitions, useful evidence, and the expected checks.
- `finish_by`: optional absolute ISO 8601 deadline with timezone. A CLI deadline may
  shorten it, never extend it. Preserve the original deadline on follow-up work.

Provide a compact factual brief. Let the executor gather authorized relevant
context; do not send credentials or unrelated private material. Include useful prior
findings and remaining questions when available. Pass the assignment unchanged
through wrappers; do not infer approval. Standing role instructions come from the
executor definition, not another copy in the assignment. The same assignment
format works with both providers:

```sh
/absolute/config/scripts/agent-launch --role delegate-low --assignment /private/task.json --checkout /absolute/checkout --output /new/private/bundle --finish-by 2030-01-01T12:00:00Z
```

Replace paths and deadline with the real inputs. Locate this launcher by resolving
the installed provider paths back to the configuration checkout. For copied provider
folders, set `AGENT_LAUNCH_ROOT` to the checkout containing this shared launcher.
Keep the canonical provider definitions and shared helpers available there.

The canonical [role capability table](agent_launcher.py) selects filesystem defaults,
required network reads, and approval settings separately. `requires_network_reads`
describes a role requirement; `false` does not prohibit optional, task-authorized
network research by generic delegates.

- `pr-review`, `pr-review-high`, and `pr-green` default to a `read-only` filesystem. The
  reviewers' external action ceiling is a GitHub COMMENT review; `pr-green` permits a justified CI rerun,
  when the assignment explicitly authorizes that action and the role workflow's
  gates pass.
- `pr-resolve` and `pr-update` default to `workspace-write` and require nonempty
  `owned_paths`. Generic delegates, coding roles, and `writer` default to `read-only`; select
  `--sandbox workspace-write` for explicitly assigned edits with owned paths.
- `review-skill`, `pr-risk`, and `port-to-claude` are analysis
  only. They reject writable filesystem requests and permit no external writes.
  `pr-risk` requires live evidence and can request approval for scoped network
  reads.
- `coding-low`, `coding-medium`, and `coding-high` are Codex-executed implementation
  roles following the [shared coding contract](../.codex/agents/coding.md). They
  support assigned source edits under the same capability ceilings as generic
  delegates. Their Claude wrappers forward to the canonical Codex role and select
  `--sandbox workspace-write` with owned paths for assigned edits.
- `pr-review-approach` and `pr-review-approach-high` are Codex-only, read-only analysis roles with no external
  writes or further delegation. Its normal queue entrypoint is a native child of a
  primary reviewer, not a Claude wrapper.

`operations` is a Codex-only execution role for browser and verification workflows.
Its writable capability supports assigned evidence artifacts; source/test edits route to
coding roles under its instructions. Existing task authorization governs external actions.

Native roles that require network reads, can edit, or can perform a scoped external action use
`approval_policy="on-request"` with `approvals_reviewer="auto_review"`. This allows
normal review of network or external-action escalation requests. An offline native
analysis role with no write capabilities can keep `approval_policy="never"`.
The launcher uses the separate
[documented configuration settings](https://learn.chatgpt.com/docs/config-file/config-reference),
with strict config validation; it does not use `--approve-for-me`, which also
selects a writable sandbox. An unsupported setting, managed restriction, denied
approval, or unavailable reviewer remains a blocker.

Capabilities are ceilings, not authorization. The unchanged assignment approvals
and constraints still decide which actions may be attempted. The default sandbox
applies to ordinary commands. An approved `require_escalated` command runs outside
that sandbox, so a read-only default is not a hard filesystem guarantee for an
escalated command. Source boundaries rely on the default sandbox for ordinary
commands, role instructions, and approval review of each escalation. A scoped
network-read approval grants no authority to edit source or perform external writes.
Escalation does not expand assigned source ownership or the role's action ceiling.
Claude's own permission and tool
mechanics still apply; do not assume a Codex filesystem sandbox applies to Claude.
The launcher never creates worktrees, commits, pushes, or publishes on its own.

Follow applicable global and repository guidance, including protected behavior,
commit attribution, hooks, account selection, and external communication approvals.
Available tools and trusted handoff destinations do not expand task authorization.

Verify the assigned checkout, repository, branch, HEAD, and local changes. Preserve
intentional dirty work and other writers. Prepare a fresh pinned review checkout
when the role requires it. Keep output private and fresh; never reuse a bundle to
hide a previous attempt or blindly retry after partial work. `--dry-run` prepares
settings without invoking a model. `--timeout` and `--max-turns` bound execution
where supported; the absolute deadline remains authoritative. If no deadline is
supplied, use the assigned time budget; ask if both are absent.

## Verification and boundaries

Run in the foreground and wait through bounded tool calls, keeping the coordinator
informed. The launcher checks provider availability/authentication, records actual
execution settings, role capability ceilings, selected sandbox, and launch arguments,
and settles owned processes. Provider
adapters handle their own CLI arguments, authentication, and output formats.
Neither wrappers nor executors spawn further agents. Recursive launcher calls are
rejected; executors perform their assigned work directly. Never substitute a
provider, model, effort, or native replacement for the assigned executor.
The primary review guide's optional Approach delegation applies only when running
through native collaboration tools. This launcher keeps native delegation disabled;
it provides no nested specialist path. A launcher-driven primary retains baseline
Approach responsibility and returns Incomplete for any material unresolved gap.

Use one owned session at a time and reserve cleanup time. Verify its process group
is settled before another session or checkout release. SIGTERM follows the same
cleanup path; after SIGKILL or a crash, reconcile the saved process/session identity
before claiming it stopped. Continuation or replacement must follow the owning
role’s recovery rules, with verified prior evidence, settled processes, and the
original deadline. Never hide a failed attempt by reusing or recreating its bundle.
Read the actual UTC clock before budget claims. Continue required accessible work
while time remains; report a genuine blocker or reached deadline with the exact
missing scope. Any permitted continuation addresses only that missing work, carrying
the prior result; do not restart the whole task or retry without progress.

Read the report, execution record, logs, and final checkout state. Verify material
claims against source, checks, and any published artifacts. Exit success and valid
output are not proof of task completion. For PR reviews, apply the shared
[completion and stopping rule](../.codex/agents/pr-review.md#completion-and-stopping)
before accepting or publishing a result; verify the actual stop reason and
continue premature returns under the original deadline and recovery rules. Preserve partial work and disclose gaps,
denials, unsettled processes, and actual unblock actions. Required connectors must
be verified inside the actual executor; a connection in the caller is insufficient.
Attribute source work to recorded executor settings rather than wrapper frontmatter.
Verify the actual model, requested effort, persistence when required by the provider,
and role-specific completion gates. Distinguish finished assessment from operational
readiness; a valid report or declared capability is not proof of either. Return the
outcome, relevant file/PR links, verification, remaining risks, permission denials,
and concrete unblock actions. Missing access must not become a completion claim.

The existing Codex/Claude handoff commands remain compatibility entry points. Legacy `--brief-file` input is read-only; writable tasks require the structured JSON assignment with explicit owned paths. The
specialized [Claude review trial workflow](../.codex/agents/pr-review-claude.md) retains
its evidence, publication, and recovery contract and shares process-settlement code;
a generic role launch does not replace those checks or grant publication.
