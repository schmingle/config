# Delivery efficiency

Evaluate the solution before its delivery sequence. Derive the simplest path
from the outcome, actual usage and constraints. Check whether native behavior
already meets the need. For custom mechanisms, compatibility and verification
steps, identify what would fail without them and who would be affected.
Challenge inherited requirements as well as new ones.

For retirement, distinguish disposable fixtures from active consumers, shared
state and durable work. If discarding isolated test work has no lasting impact,
challenge drains and compatibility layers. Check that the plan removes what
was introduced and preserves shared resources and required approvals.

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

## Supervised efficiency test

For supervised scopes only, apply [supervised delivery](../../../agents/work-management.md#supervised-delivery).
Compare time to the full outcome against a path with no manual intervention.
Challenge every required extra deployment, pre-merge wait, pause, cutover,
activation, manual verification and temporary compatibility layer.

For each material exception, show what breaks without it, who is exposed,
likelihood, consequence and recovery cost, and why code or existing automation
cannot handle it more cheaply. Charge the plan for coordination, delay and
cleanup. A named operator or documented procedure alone proves no necessity.
Preserve real safety constraints and user decisions. Distinguish a required
sequence from incidental deployments the pipeline handles itself.

Give delivery efficiency **Gaps found** if a materially faster viable path
preserves correctness, acceptance and cleanup, or an avoidable control costs
more than the harm it prevents. Name the alternative. If decisive evidence
is missing, use **Unverified** unless a gap is already established. Never
assume uninterrupted service is required or that irreversible harm is acceptable.

## Verdict for all scopes

Mark **Gaps found** when a simpler safe alternative materially reduces delay,
complexity or maintenance. For each finding, state the current constraint,
smallest simplification, benefit and residual risk. Obtain approval before
amending an approved plan. Mark **Unverified** if missing evidence could
change the verdict and no material gap is established. Otherwise mark **Ready**.
A fully specified, executable plan can still fail on complexity.
Keep minor improvements advisory. Report unsafe omissions under contract
or readiness.
