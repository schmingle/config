# Contract quality rubric

Apply the four checks below to the selected scope. Judge substance over headings.
Use the approved project contract for project intent. A backlog alone cannot
establish it. For a milestone, use its intended result and exit criteria with
the relevant project decisions. For a ticket or set, use each approved outcome,
exclusions, acceptance criteria and linked constraints. Check shared behavior
across the set without inventing a combined requirement. Apply project-specific
structure only where applicable.

Check technical design at the level needed to proceed. Could two reasonable
implementations disagree about a consequential interface, compatibility promise,
data transition or failure outcome? If so, identify the missing decision and
who can settle it. Leave reversible implementation details to the executor.

1. **Intention.** Does the selected scope establish the problem, purpose, beneficiaries, and desired change within its boundary? Question whether the goals address that problem, the reason for pursuing them, and the assumptions that matter to success. Recommend a correction when the intention itself is unsupported or incoherent; do not merely improve its wording.
2. **Consequential decisions.** Are the choices needed to establish the outcome and approach settled, and are assumptions and open questions distinguished from them? A choice is consequential when it changes the outcome, scope, important behavior, a constraint, or a costly commitment. Accept explicit decisions and clear implications of the established plan; plausible guesses are not settled decisions. Leave routine implementation choices to the executor. Missing consequential decisions mean **Gaps found**: name the question and affected work, hold that work, and identify independent ready work. A bounded discovery or decision task may be ready itself; it does not establish that the whole contract is sufficient.
3. **Results and completion proof.** Do the success criteria describe observable outcomes that actually fulfill the intention, with concrete before/after scenarios and checks that can demonstrate success? Use numbers only when useful, and do not invent targets. Is there a finite end, with clear boundaries for implementation, deployment, and acceptance as applicable to the chosen scope? Activity, deliverable counts, or merged PRs alone do not prove the intended result.
4. **Plan.** Are the planned steps a credible route to all required results, consistent with the consequential decisions? Each phase needs a meaningful result and exit condition. Check dependency order, independent work, and how the main uncertainties will be resolved. A phase must not hide a consequential choice behind implementation detail or require executors to redefine the contract.

Across all four checks, ask whether the contract can be meaningfully shortened without losing essential intent, decisions, outcomes, proof, or approach. Recommend the smallest useful correction. Concision and organization become readiness defects only when their absence obscures intent or creates ambiguity that materially threatens successful execution.
