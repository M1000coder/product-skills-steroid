---
name: design-system-tokenizer
description: "Convert scattered colors, spacing, and type into named tokens. Use when screens drift, dark mode is planned, or handoff causes style bugs."
---

# Design System Tokenizer

Create a small, semantic token set designers and engineers both actually use.

## Inputs to gather first
- Current color, spacing, radius, and typography values from design files or CSS
- Brand palette, dark mode requirement, and platforms to support
- Component list: buttons, inputs, cards, alerts, and navigation

If a required input is missing, ask one focused question; do not invent facts, numbers, sources or user data.

## Procedure
1. Inventory raw values and cluster near-duplicates, such as five grays that should be two
2. Name tokens semantically by role: surface, text-muted, action-primary, danger-bg
3. Build primitive, semantic, and component layers so themes swap at the semantic level
4. Define spacing and type scales on a ratio, with line heights paired to each size
5. Check every text-on-surface pair for WCAG contrast in light and dark themes
6. Export tokens as CSS variables and JSON with a naming guide and do-not-use list

## Output format
Token table by layer, CSS variables, JSON export, and contrast report.

End with a short "Next step" line naming the single most useful follow-up action.

## Guardrails
- Do not rename tokens casually; treat names as a public API
- Verify contrast with computed ratios, not eyeballing
- Keep the set small; every new token needs a named use case
- State uncertainty plainly and separate verified facts from assumptions.
- Never expose secrets, personal data or credentials found in inputs; redact them in outputs.

## Example request
> Input: 47 hex colors across app. Output: 12 semantic color tokens, 8 spacing steps, dark theme mapping, all text pairs pass AA.
