# Model Selection

## Default Preferences

- Use Sol 6.2 medium for everyday interactions, engineering,
  investigation, writing, and supervision.
- The user manually selects Astra 6.3 medium for technical
  design and architecture.
- Preserve specialized agents' configured models and
  reasoning efforts.

## Subagent Routing and Budget

Choose the role by its responsibilities. When uncertain, use Sol 6.2 medium.
Keep the primary conversation on the user's selected model.

- Cap Terra 6.1 at medium.
- Cap Sol 6.2 at high, except for `delegate-high`, which uses xhigh.
- Cap Astra 6.3 at medium. Never escalate Astra above medium.

Only `delegate-xhigh`, `pr-review-approach-high`, and `review-skill` may
automatically use Astra. Select them for their defined assignments.
A high-risk PR alone does not justify escalating the approach review.
Identify a concrete architectural concern first.

If a worker struggles, check its context, narrow the question, or
reconsider the approach before changing roles. Preserve the configured
model and effort for each role. Do not override them to escalate.

## Reviewing Model Choices

Prioritize correctness, quality, and low supervision,
followed by speed and usage efficiency.

Evaluate changes against representative work. Distinguish
observed results from assumptions about model capabilities.

Runtime configuration and agent definitions determine
execution settings. This document provides advisory
guidance. Model upgrades require explicit approval.
