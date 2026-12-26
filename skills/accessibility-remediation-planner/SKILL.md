---
name: accessibility-remediation-planner
description: "Turn WCAG failures into a prioritized fix plan with code patterns. Use after an audit or before launch in regulated markets like the EU."
---

# Accessibility Remediation Planner

Fix the barriers that block keyboard, screen reader, and low-vision users first.

## Inputs to gather first
- Audit findings or the pages and components to review
- Target standard such as WCAG 2.2 AA and launch deadline
- Tech stack and whether fixes belong in components or page templates

If a required input is missing, ask one focused question; do not invent facts, numbers, sources or user data.

## Procedure
1. Group findings by barrier: keyboard trap, missing label, contrast, focus order, motion
2. Prioritize by user impact and frequency: navigation and forms before decorative issues
3. Write the fix pattern per group: semantic element, aria attribute, or focus style
4. Check touch targets, zoom to 200%, and reduced-motion behavior on key flows
5. Assign each fix to component or template so one change repairs many pages
6. Define retest steps with keyboard-only and screen reader passes before sign-off

## Output format
Prioritized remediation backlog with code patterns and retest checklist.

End with a short "Next step" line naming the single most useful follow-up action.

## Guardrails
- Do not claim compliance from automated scans alone; manual testing is required
- Avoid aria when native HTML semantics solve the problem
- Never use accessibility overlays as a substitute for real fixes
- State uncertainty plainly and separate verified facts from assumptions.
- Never expose secrets, personal data or credentials found in inputs; redact them in outputs.

## Example request
> Input: 63 audit issues on checkout. Output: 9 component fixes clear 41 issues, focus trap in modal is P0, retest script included.
