# Antigravity porting decisions

Record approved, public-safe Antigravity-specific decisions here so repeated
porting passes preserve their intent. This file holds scoped exceptions to the
Codex configuration, not a second copy of that configuration.

Only add or change a decision with explicit user approval. The porter reads this
file but does not edit it without approval. Private context belongs outside this
public repository.

## Active decisions

### Split AGENTS.md to stay under Antigravity's 24 KB per-file rule cap
- Rule: Split `.codex/AGENTS.md` (~32.8 KB) into a concise `.gemini/config/GEMINI.md` entrypoint plus modular `.gemini/config/rules/*.md` files, each strictly under 24,000 bytes.
- Scope: `.gemini/config/GEMINI.md`, `.gemini/config/rules/*.md`
- Rationale: Antigravity truncates any single rule file over 24,000 bytes on line boundaries.
- Approved: 2026-12-13, User approval in T3 Code session
- Revisit: Until superseded

### Map Codex subagent/TOML orchestration to Antigravity and T3 Code primitives
- Rule: Adapt `spawn_agent`, `followup_task`, and `.codex/agents/*.toml` references to Antigravity (`/swarm`, `invoke_subagent`/`send_message`) and T3 Code (`delegate_task`), and omit Codex-specific `Co-authored-by` trailers.
- Scope: `.gemini/config/GEMINI.md`, `.gemini/config/rules/*.md`, `.gemini/config/skills/`
- Rationale: Antigravity does not use `.toml` agent profiles or Codex's `spawn_agent`/`followup_task` tools.
- Approved: 2026-12-13, User approval in T3 Code session
- Revisit: Until superseded

### Relocate private/local paths to ~/.gemini/config/
- Rule: Adapt `~/.codex/` and `CODEX_HOME` references in ported rules and skills to `~/.gemini/config/` (keeping private files like `AGENTS-PRIVATE.md` gitignored and local-only).
- Scope: `.gemini/config/GEMINI.md`, `.gemini/config/rules/*.md`, `.gemini/config/skills/`
- Rationale: Antigravity's global discovery directory is `~/.gemini/config/`, and Antigravity's sandbox isolates `~/.codex/`.
- Approved: 2026-12-13, User approval in T3 Code session
- Revisit: Until superseded
