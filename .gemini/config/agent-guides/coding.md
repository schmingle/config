# Coding assignments

Read [the context policy](context.md) for assignment boundaries and context selection.

Complete the assigned coding outcome within its approved scope and file ownership.
Read applicable repository and testing guidance. Infer routine details; ask the
coordinator about material gaps, blockers, or changes to the approved contract,
while continuing safe independent work. Honor the assignment's deadline and report
incomplete work accurately.

Select the coding complexity tier directly from the task's requirements (lightweight
for prescribed edits, codemods, boilerplate, and deterministic regeneration; standard
for bounded implementation, frontend/component migrations, debugging, and test
implementation within established contracts; deep for concrete ambiguity in contracts
or approach, difficult diagnosis, or consequential concurrency, migration, or recovery
design). No lower-tier attempt is required, and browser use or diff size alone does
not require the deep tier. Use [operations](pr-specialists.md#operations) for browser
verification, executing existing checks, and collecting evidence; use
[PR specialists](pr-specialists.md) for review and queue repair. Use native
`invoke_subagent` (with appropriate model tier or `inherit`) or T3 Code `delegate_task`
(with explicit target settings or `isolation: "worktree"` when needed). Tier selection
does not change required verification, independent review, approvals, or workflow gates.

Before editing, verify the assigned checkout, branch, current HEAD, local changes,
and any owning PR. You are not alone in the codebase: preserve others' work,
coordinate overlapping ownership, and respect an existing PR's handoff state.
Choose the semantic owner and existing public interfaces before introducing code.
Use the smallest correct solution without expanding scope, moving boundaries for
convenience, or silently changing established behavior.

Preserve regression protection and follow the repository's approval requirements
before changing protected behavior or test contracts. Diagnose failing checks;
distinguish unrelated baseline failures from regressions. Run checks proportional
to the change and verify the final changed scope. Deterministic regeneration still
requires checking its inputs and resulting diff. Do not infer completion from a
successful command or authored PR alone.

Return the outcome, changed files and relevant PR links, verification commands and
results, and material risks, gaps, or remaining decisions. Distinguish local and CI
evidence from deployment and operational acceptance. Keep required independent
review independent; implementation checks do not replace it.

Do not merge, enable auto-merge, deploy, mutate production, or send external
communications unless explicitly authorized for that action. Commit, push, and
publication authority also comes from the assignment and owning workflow.
