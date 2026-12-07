# Claude porting decisions

Record approved, public-safe Claude-specific decisions here so repeated
[porter reviews](agents/port-to-claude.md) preserve their intent. This file holds
scoped exceptions to the Codex configuration, not a second copy of that configuration.

Only add or change a decision with explicit user approval. The porter reads this
file but does not edit it. New explicit user instructions supersede older entries;
other conflicts require a human decision. Private context belongs outside this
public repository. Use a short approval reference rather than copying chat content.

## Active decisions

### Claude wrappers for coding roles
- Rule: Provide Claude orchestration wrappers for `coding-low`, `coding-medium`, and `coding-high` that forward assignments unchanged to the canonical Codex roles through the shared launcher, using `--sandbox workspace-write` with owned paths for assigned source edits.
- Scope: `.claude/agents/coding-{low,medium,high}.md`; Claude wrapper notes in `scripts/agent-launch.md`.
- Rationale: Claude generic delegates now forward to noncoding Codex roles, so Claude coordinators need a coding route; the launcher already supports these roles.
- Approved: 2026-12-07, User approval in Claude porting session, 2026-12-07
- Revisit: Until superseded

### Supervisor heartbeat as a Claude cloud scheduled task
- Rule: Claude project-supervise runs the shared supervisor heartbeat as a Claude cloud scheduled task (`/schedule`) instead of Codex automations.
- Scope: `.claude/skills/project-supervise`
- Rationale: Codex automations are unavailable in Claude; cloud scheduled tasks are the closest native recurring mechanism. Cloud tasks lack local filesystem access, so the heartbeat must rely on remotely reachable records and services.
- Approved: 2026-12-07, User approval in Claude porting session, 2026-12-07
- Revisit: Until superseded

### Worktree cleanup adapted to Claude worktrees
- Rule: Port `worktree-cleanup` adapted to Claude-managed worktrees, invocable only explicitly by the user.
- Scope: `.claude/skills/worktree-cleanup`
- Rationale: Claude creates and tracks worktrees differently from Codex, and cleanup is destructive enough to require explicit invocation.
- Approved: 2026-12-07, User approval in Claude porting session, 2026-12-07
- Revisit: Until superseded

## Entry template

Copy this template into Active decisions when a rule is approved. Replace the
placeholders and remove “None recorded yet.” Keep expired or superseded rules
clearly marked as inactive so they are not applied on later runs.

```markdown
### <Decision name>
- Rule: <Claude-specific behavior to preserve>
- Scope: <Affected paths, roles, or workflows>
- Rationale: <Why this differs from Codex>
- Approved: <Date and retrievable approval reference>
- Revisit: <Optional expiry or condition; otherwise until superseded>
```
