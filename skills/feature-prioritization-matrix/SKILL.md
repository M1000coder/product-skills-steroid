---
name: feature-prioritization-matrix
description: "Rank features by impact, confidence, effort, and strategic fit. Use when roadmap debates stall and every request claims to be urgent."
---

# Feature Prioritization Matrix

Produce a defensible order for the next quarter with trade-offs made explicit.

## Inputs to gather first
- Candidate features with requester, target segment, and problem statement
- Current north-star metric and quarterly goal
- Engineering effort estimates and dependencies per feature

If a required input is missing, ask one focused question; do not invent facts, numbers, sources or user data.

## Procedure
1. Rewrite each request as a problem and outcome, dropping solution-first wording
2. Score reach, impact, and confidence with evidence links, then divide by effort
3. Apply strategic fit and risk multipliers: retention, revenue, compliance, platform debt
4. Plot quick wins, big bets, fill-ins, and time sinks on a two-by-two matrix
5. Force a cut line at team capacity and name what is explicitly not being built
6. Write the one-paragraph rationale for the top three and the top rejected item

## Output format
Ranked roadmap table, matrix, cut line, and rationale for inclusions and rejections.

End with a short "Next step" line naming the single most useful follow-up action.

## Guardrails
- Do not let loudest customer or executive override evidence without noting it
- Show confidence honestly; guesses get low scores, not false precision
- Revisit scores when effort estimates change materially
- State uncertainty plainly and separate verified facts from assumptions.
- Never expose secrets, personal data or credentials found in inputs; redact them in outputs.

## Example request
> Input: 14 requests, 2 engineers. Output: bulk export and SSO top the list, AI summary cut despite hype due to low confidence and high effort.
