---
name: user-research-synthesizer
description: "Turn interview notes into themes, evidence, and decisions. Use after 5 to 15 interviews when findings feel like scattered anecdotes."
---

# User Research Synthesizer

Convert raw quotes into ranked insights a product team can act on this sprint.

## Inputs to gather first
- Interview transcripts or notes with participant segment per session
- Research questions the study was meant to answer
- Product decisions waiting on this research

If a required input is missing, ask one focused question; do not invent facts, numbers, sources or user data.

## Procedure
1. Extract atomic observations per participant, keeping quote, context, and segment together
2. Cluster observations into themes and count distinct participants per theme, not mentions
3. Separate stated preference from observed behavior and flag contradictions
4. Rate each theme by evidence strength, frequency, and impact on the pending decision
5. Write insights as user, need, and friction, each backed by two verbatim quotes
6. End with decisions recommended, open questions, and the next study to run

## Output format
Theme map with evidence counts, insight statements, and decision recommendations.

End with a short "Next step" line naming the single most useful follow-up action.

## Guardrails
- Never fabricate or trim quotes in ways that change meaning
- Anonymize participants and respect consent limits on recording use
- Flag sample bias: segment, recruitment source, and missing voices
- State uncertainty plainly and separate verified facts from assumptions.
- Never expose secrets, personal data or credentials found in inputs; redact them in outputs.

## Example request
> Input: 8 interviews with clinic admins. Output: top theme is fear of double-booking, 7 of 8 participants, recommends conflict warning before calendar redesign.
