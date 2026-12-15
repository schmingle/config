# Staleness and feedback

## Cancellation

For stale work, propose cancellation and a first-person comment explaining
why the request appears stale and inviting reopening. Distinguish staleness
from a fix. Obtain approval for both actions before posting and setting
Canceled. Verify each write and reconcile partial failures before retrying.
Never cancel another owner's ticket.

## Staleness

Investigate discussion/Slack, related fixes/tickets/PRs, and code/reproduction where practical.
Consider impact, meaningful activity, commitments, and dependencies; bot/workflow updates
don't renew demand. Agent-authored plans, questions, and keep-open statements aren't human
direction, even when posted under the user's account. Trace consequential holds to their original
human instruction; preserve genuine STOP/keep-open directions. Creation age sets disposition,
not proof of a fix:

- **Under 4 weeks (28 days):** Normal triage.
- **4 to under 12 weeks:** Lean toward proposing cancellation for resolved, superseded, abandoned,
  or unprioritized need. Ask the user once in this chat if uncertainty could change the result.
- **12 weeks (84 days) or older:** Default to proposing cancellation unless the bounded check finds
  meaningful persisting impact, renewed demand, active commitment, or a live dependency.
  Cite ticket-specific retention evidence and continue triage. An active project, related product
  interest, or an unanswered agent question alone is insufficient; apply the stale default once
  required ownership/relevance checks pass rather than inventing an indefinite hold.

For a participant demand-confirmation question published with user approval
on an old request, allow **five calendar days from its original ticket server publication**.
User-directed demand decisions stay in chat and require an answer or explicit direction. Edits and reruns preserve the deadline;
an open window takes precedence over age-based cancellation. At expiry, recheck replies
and relevance. If demand remains unconfirmed and there is no persisting impact, active
commitment, live dependency, or explicit keep-open direction, follow the cancellation process above.
Missing access or an unverifiable deadline requires investigation, not cancellation.

Unknown creation time blocks age-based cancellation; missing access/ownership isn't
cancellation evidence. Reopens/substantive replies renew assessment, not implementation
permission. Recheck eligibility/readiness; silence isn't resolution. Renewed demand or
explicit human keep-open direction prevents repeat cancellation without new evidence.

## Implementation clarification

Obtain approval and post required questions before dependent implementation.
Submit independently ready work immediately. Keep changes that depend on an
answer on the branch until validated against feedback or a permitted safe
default. Do not automatically apply or remove `noautomerge` for clarification.
A documented safe default for participant questions is allowed
after **48 hours from the questions' original ticket server publication**. Edits, reruns,
and other PRs don't reset the window. User-directed questions go in this chat and require
an answer or explicit direction before releasing affected work to the queue. Chat silence
doesn't start or satisfy that window. Preserve separate holds, ownership, relevance,
prerequisites, permissions, and test requirements. Changed intended behavior, essential
scope, or unsafe unknowns still require approval before affected work.
The default covers only a previously documented, safe technical choice.
Never infer product intent, approval, or a decision reserved for the user.

## Participant comments

Preview the exact text and destination in chat before every post. Wait for
explicit approval. Never append progress by editing earlier comments.
Limit outreach to assignment and takeover, demand confirmation, cancellation,
necessary clarification, and meaningful start or delivery updates for the creator.
Routine status, CI and review handoff need no comment. Combine related questions.
Use the [writing guide](../../../agents/writer.md#guide-location) and the user's
voice. Keep it under 100 words, lead with important requests in bold, and use
verified native mentions. Explain the finding or uncertainty with the strongest
accessible evidence. State decisions directly. Keep internal dialogue, approvals,
chat links and bookkeeping private. Put implementation and validation in the PR.
