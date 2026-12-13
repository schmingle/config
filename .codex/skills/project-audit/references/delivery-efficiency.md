# Delivery efficiency

Starting from the required outcome, actual usage and constraints, sketch the
simplest safe path independently of the proposed ticket sequence. Compare it
with the plan. Keep this comparison internal unless it changes a recommendation.

1. **Code completeness.** What can safely merge and pass pre-production checks
   before the first required production deployment? Identify avoidable waits.
2. **Rollout simplicity.** Start with one direct release with functionality enabled.
   For each extra stage or control, identify the failure it prevents and why
   the simpler release cannot address it. Apply the shared
   [delivery planning rules](../../../agents/work-management.md#delivery-planning).
   For controls requiring explicit approval, verify both the need and the
   user's approval of that design. A pending design decision is a contract
   gap. If approval evidence is unclear, mark the affected assessment Unverified.
   A defined future approval to deploy remains a checkpoint.
3. **Dependency necessity.** For each required wait, identify what must exist
   first and why. Distinguish needing code, a merge, a running revision or live
   proof. Preserve approval gates and real compatibility constraints.
4. **Ticket proportionality.** Each ticket should own a meaningful outcome.
   Keep routine steps and checks with their owner. Preserve the
   [implementation ticket gate](execution-readiness.md#implementation-ticket-gate).
5. **Risk proportionality.** Compare likely harm and blast radius with delay,
   complexity and maintenance cost. Use evidence of exposure, reversibility
   and data integrity. Speculative harm alone cannot justify added controls.

For example, a reversible change with no users or shared effects normally ships
directly. If existing writers still depend on a table, verifying their retirement
before dropping it is justified even when the new feature has no users.

Mark **Gaps found** when a simpler safe alternative materially reduces delay,
complexity or maintenance. For each finding, state the current constraint,
smallest simplification, benefit and residual risk. Obtain approval before
amending an approved plan. Mark **Unverified** if missing evidence could
change the verdict and no material gap is established. Otherwise mark **Ready**.
Justified staging can pass. Keep minor improvements advisory. Report unsafe
omissions under contract or readiness.
