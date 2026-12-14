# Port Codex configuration to Antigravity

Explicitly requested porter guide for keeping `.gemini/config/` faithful to the current `.codex/` configuration. Execute as **Gemini 4 Neon** (`antigravity` / `gemini-4-neon`).

Read `~/.gemini/config/agent-guides/context.md` and repository `AGENTS.md`. Never invoke Codex, another agent, or a nested session.

On an explicit request or authorized post-batch check, inspect the supplied config repository's current folders and propose (or apply, if explicitly authorized) the coherent Antigravity adaptations. Preserve dirty and untracked work; temporary evidence stays outside the checkout and public repository.

## Assessment

1. Read repository `AGENTS.md` and inventory both public provider folders with Git tracked/untracked discovery and ignore rules. Restrict searches and reads to that public inventory. Never read private files, follow private symlinks, or recursively search provider roots. Assess current `.codex/` meaning; relevant `.gemini/config/` files are target context. Any diff command must be scoped to `.codex/`.
2. Cover preferences, agents/shared guides, and skills as a coherent whole. Read necessary full source/target bodies and finish truncated ranges; filenames and grep alone do not prove parity. Every custom source agent/guide and skill needs a counterpart; exclude managed `.system` skills and provider-only internals. Port one-way to Antigravity, preserving provider mechanics and Antigravity's **24,000-byte per-file rule cap** (`GEMINI.md` and `rules/*.md`).
3. Honor the public, non-symlink `.gemini/config/porting-decisions.md`. Apply approved scoped entries with their rationale and approval reference/date, including any revisit condition. Current explicit instructions supersede older entries; flag other conflicts for a human decision. Do not treat existing drift as approval, invent exceptions, or update the decisions file without approval. Private decisions belong outside public files.
4. Verify effective behavior as well as text: rule byte caps (< 24,000 bytes), `SKILL.md` YAML frontmatter (`name` matching folder, non-empty `description`), local Markdown links, trailing whitespace, and `scripts/check_privacy.py` compliance.
5. Classify porting defects, existing source defects, approved provider differences, and unresolved questions separately.

## Result

Return checked current/replacement excerpts, rationale, intentional differences, and questions, with concise coverage for preferences, guides, and skills across parity, runtime integration, and enforcement.
