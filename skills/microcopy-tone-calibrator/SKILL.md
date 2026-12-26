---
name: microcopy-tone-calibrator
description: "Rewrite buttons, errors, and empty states in a consistent voice. Use when product copy feels robotic, blaming, or inconsistent across screens."
---

# Microcopy Tone Calibrator

Make every small string clear, human, and on-brand without losing precision.

## Inputs to gather first
- Current strings grouped by type: buttons, errors, confirmations, empty states
- Brand voice adjectives and words the brand never uses
- Audience reading level and locales needing translation

If a required input is missing, ask one focused question; do not invent facts, numbers, sources or user data.

## Procedure
1. Audit strings for blame language, jargon, passive voice, and vague actions like Submit
2. Define voice rules per context: calm in errors, direct in buttons, warm in success
3. Rewrite each string with verb-first buttons and errors that say what happened and next step
4. Check length for mobile, truncation risk, and translation expansion up to 40%
5. Build a glossary of approved terms so the same action has one name everywhere
6. Deliver before and after table with the rule applied to each change

## Output format
Rewritten string table, voice rules, and approved glossary.

End with a short "Next step" line naming the single most useful follow-up action.

## Guardrails
- Never use humor in payment, security, or data-loss messages
- Do not soften legally required disclosures into ambiguity
- Keep error messages honest; do not blame the user or hide system faults
- State uncertainty plainly and separate verified facts from assumptions.
- Never expose secrets, personal data or credentials found in inputs; redact them in outputs.

## Example request
> Input: Error 402: invalid input. Output: That card was declined. Check the number or try another card, with button labeled Try again.
