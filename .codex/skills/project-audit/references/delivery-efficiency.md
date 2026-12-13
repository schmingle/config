# Delivery efficiency

Starting from the required outcome, actual usage and constraints, sketch the
path with the fewest reasonable steps independently of the proposed sequence.
Recommend combining or removing steps that do not advance the outcome or
address a concrete requirement. Keep the comparison internal unless it changes
a recommendation.

1. **Code completeness.** Can each implementation PR reach the queue as soon
   as it is locally validated and review-ready? Challenge any plan that waits
   for CI, review, merge or production before submitting independent or stacked PRs.
2. **Rollout simplicity.** Assume normal delivery with functionality enabled.
   Flag agent-imposed holds, activation switches and extra rollout stages.
   Respect user-requested controls and apply real technical requirements only
   where needed under the [planning rules](../../../agents/work-management.md#delivery-planning).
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
directly. If the release pipeline verifies retirement of the only consumers
before applying SQL, stack a dedicated table drop after removing all access,
including implicit reads. Check whether other consumers deploy separately.
Require a specific gap in automated evidence to justify extra verification.

Mark **Gaps found** when a simpler safe alternative materially reduces delay,
complexity or maintenance. For each finding, state the current constraint,
smallest simplification, benefit and residual risk. Obtain approval before
amending an approved plan. Mark **Unverified** if missing evidence could
change the verdict and no material gap is established. Otherwise mark **Ready**.
Justified staging can pass. Keep minor improvements advisory. Report unsafe
omissions under contract or readiness.
