---
name: interview-scorecard
description: Generate or revise an evidence-based hiring scorecard from a candidate interview using the rubric for the role.
---

# Interview Scorecard

## Select the role rubric

Use the role specified by the interviewer or clearly established in the interview context. Use an explicitly supplied rubric first. Otherwise resolve the Codex home from a nonempty `CODEX_HOME`, falling back to the current user's home plus `.codex`, and look in `<codex-home>/interview-scorecards/roles/` for a Markdown file named after the role in lowercase with spaces replaced by hyphens. These rubrics are shared with Codex; do not copy or relocate them to `~/.claude`. Verify the role title and read only the matching rubric. Use its dimension names and order. If the role or rubric is unclear, ask for the missing input. Each new rubric needs a role title and one section per dimension.

## Assess the evidence

Use the supplied interview transcript or notes about that interview. Use other sources, such as a connected meeting-notes or document connector, only when explicitly included in scope, and use the account that matches the interview's work context. Carry forward the interviewer's corrections and assessments. Distinguish their judgment, what the candidate reported, and behavior demonstrated in the interview.

Score job-relevant behaviors against the rubric. Use N/A for a dimension without usable signal or a highlight or lowlight without supporting evidence. Leave untested criteria under Unknown signal. Do not invent examples, treat a coverage gap as a lowlight, or infer character from a general impression.

Use 1 for strong no hire, 2 for lean no hire, 3 for mixed signal, 4 for hire, and 5 for strong hire. Use the same scale overall and for assessed dimensions. Base the overall recommendation on the role's important requirements and the strength of the evidence. Do not average the dimensions or count N/A as a low score. Identify any open requirement that affects the recommendation without implying the candidate failed it.

## Write the scorecard

- Use `<Candidate Name> - <Role>` as the title.
- Lead with the overall rating and a concise line giving the recommendation and what drove it.
- Add a short interview summary.
- Give each dimension an unnumbered heading in the format `<Dimension>: <Rating>/5`. Use `<Dimension>: N/A` when unassessed.
- Use **Highlights**, **Lowlights**, and **Unknown signal** for assessed dimensions. Put evidence directly in those fields. For a wholly unassessed dimension, one sentence explaining the gap is enough.
- Keep the scorecard free of a rating-scale legend, transcript links, em dashes, and middots. Draft it for the interviewer to share.

When the `writer` agent is available, you may delegate final prose drafting to it through the Agent tool with a compact brief: the completed ratings and evidence, the required structure and exclusions above, the audience, and the interviewer's corrections. Keep the ratings and evidence decisions yourself, and check the returned draft against this structure before presenting it. Do not send or post the scorecard; the interviewer shares it.
