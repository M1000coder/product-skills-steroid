---
name: ux-heuristic-auditor
description: "Audit a flow against usability heuristics with severity ratings. Use before a redesign or when users report a screen feels confusing but unclear why."
---

# UX Heuristic Auditor

Find the friction that blocks task completion and rank fixes by impact over effort.

## Inputs to gather first
- Screenshots or a walkthrough of the flow with the primary task stated
- Target user, device, and context of use such as one-handed or low light
- Known complaints, drop-off step, and analytics for the flow

If a required input is missing, ask one focused question; do not invent facts, numbers, sources or user data.

## Procedure
1. Walk the primary task step by step, noting every hesitation, dead end, and unclear label
2. Score each issue against visibility, match to real world, control, consistency, and error prevention
3. Rate severity 1 to 4 by frequency, impact, and whether users recover on their own
4. Attach a concrete fix per issue: exact label, layout change, or removed step
5. Separate quick wins under one day from structural changes needing research
6. Re-walk the fixed flow mentally to check no new inconsistency was introduced

## Output format
Issue table with heuristic, severity, evidence, fix, and effort estimate.

End with a short "Next step" line naming the single most useful follow-up action.

## Guardrails
- Base findings on observed screens, not assumptions about hidden states
- Do not recommend dark patterns to lift conversion at user expense
- Flag accessibility issues separately; heuristics do not replace WCAG checks
- State uncertainty plainly and separate verified facts from assumptions.
- Never expose secrets, personal data or credentials found in inputs; redact them in outputs.

## Example request
> Input: checkout screenshots, 38% drop at payment. Output: 11 issues, top fix is showing total with fees before card entry, severity 4.
