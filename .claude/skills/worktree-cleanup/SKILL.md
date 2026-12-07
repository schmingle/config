---
name: worktree-cleanup
description: Review stale local Git worktrees and Claude sessions, then perform only a user-confirmed cleanup. Use only when explicitly invoked.
disable-model-invocation: true
---

# Worktree cleanup

Inventory and propose a bounded worktree cleanup on the current host. Never remove a worktree
without showing the exact action and target and receiving confirmation for that batch.
Read-only invocations stay read-only. The user's explicit scope or thresholds override defaults.

## Available mechanisms and gaps

- **Git:** `git worktree list --porcelain`, `git status`, `git log`, `git branch --contains`,
  `git worktree remove`, and `git worktree prune --dry-run` are the inspection and removal tools.
- **Claude Code worktrees:** worktrees created by Claude Code (`EnterWorktree`, or agents with
  worktree isolation) are ordinary Git worktrees, typically under `<repo>/.claude/worktrees/`.
  `ExitWorktree` can keep or remove only the worktree the current session entered; it is not a
  general cleanup tool. Treat other Claude-created worktrees like any other registered worktree.
- **Claude sessions:** Claude Code keeps local session transcripts under
  `~/.claude/projects/<encoded-cwd>/`, whose recorded working directory and latest message
  timestamps can show which checkout a session used and when. Claude Code has no native control
  to archive or pin a local session, so this skill does not archive sessions or delete
  transcripts. If the host application exposes its own thread or worktree controls, use them
  read-only for association evidence unless the user explicitly scopes them in.
- Report any association you cannot establish (for example, sessions in another client, cloud
  sessions, or other machines) as a coverage gap rather than evidence of disuse.

## Discover and classify

Default to the current project and its local repository; honor a broader or narrower scope
explicitly requested by the user. State which repositories and session sources were actually
inspected, including access gaps. Do not assume one repository's Git worktree list contains all
repositories, or that a missing transcript means no session uses a checkout.

Use the current time and the user's timezone for cutoffs. The defaults are:

- **Worktrees:** consider checkouts over 14 days old for cleanup only when no running process or
  recently active session uses them and available evidence indicates no activity in the last 14
  days. Inspect session and checkout activity; a directory, index, or HEAD timestamp alone is not
  proof of last use. If age, use, ownership, or session-association coverage cannot be
  established, report the checkout as uncertain rather than selecting it for removal.
- **Large-worktree review:** separately list checkouts over 14 days old and larger than 500 MB
  that have a session with activity in the last 28 days, regardless of checkout age. Show the
  session, its latest message time when available, and useful size and activity evidence. These
  are review items, not removal candidates unless the user explicitly selects them and their use
  is resolved.

For each proposed worktree, inspect the registered path, lock state, tracked and untracked changes,
ignored files, commit/branch reachability, session associations, and current process use (for
example, `lsof +D` on the path where practical). Preserve branches and commits, including
otherwise-unreferenced detached commits; do not infer that a commit is safely preserved merely
because the checkout is clean. A commit reachable only from the worktree's detached HEAD or a
branch not merged elsewhere is unmerged work. Respect Git lock reasons and any tool-managed
ownership. Never remove the primary checkout, the current session's checkout, a locked worktree,
a worktree with uncommitted or unmerged work, an actively used worktree, or another checkout whose
safety is unclear, unless the preview named that exact condition and the user explicitly
confirmed removal. Existing explicit user decisions about disposable local files apply within
their stated scope, but still disclose the contents and exact removal in the preview.

Rank cleanup and review candidates largest first. Report apparent or allocated size accurately;
shared files and snapshots can make actual recoverable space differ. Do not count unrelated
`/tmp` files, caches, or test evidence as worktrees or delete them under this skill.

## Preview and confirm

Present separate lists for (1) exact worktree paths to remove, (2) large worktrees with recent
sessions for review, and (3) skipped or uncertain items and why. Include associated sessions and
latest activity, worktree age evidence, size, changes and ignored files to be discarded, branch
and commit preservation, and the impact on resuming any associated session in that directory. Do
not expose secrets.

Do not expand an approved batch after confirmation. Obtain explicit confirmation of the exact
actions and targets before mutation; a skill invocation or an automatic tool approval alone is
not that confirmation. If the user changes the selection or the state materially changes, show
the revised batch and confirm again.

## Execute and verify

Recheck each approved target's session activity, process use, lock state, Git state, commit
preservation, and ownership immediately before acting. Skip changed or uncertain targets and
report why; do not use force to discard newly discovered work without a revised preview and
confirmation.

Run `git worktree remove` on the exact path from the owning repository. Only use `--force` when
the preview explicitly identified the changes to be discarded and the user confirmed that exact
removal; never unlock or double-force a locked worktree without that explicit confirmation. Do
not delete branches as part of removal. Never delete a worktree with a blanket `rm -rf`. Only run
`git worktree prune` for stale registrations shown in the preview.

Verify each outcome, remaining Git registrations, and preserved branches and commits. Measure free
space before and after and report the observed change, noting concurrent disk activity when
applicable. List completed, skipped, and failed actions once each; do not retry an uncertain
mutation blindly.
