---
name: information-architecture-mapper
description: "Restructure navigation and taxonomy from content and user tasks. Use when menus bloat, search fails, or users cannot find known features."
---

# Information Architecture Mapper

Design a findable structure where labels match how users think, not org charts.

## Inputs to gather first
- Full content or feature inventory with usage frequency
- Top 10 user tasks ranked by frequency and importance
- Current navigation, search queries, and zero-result searches

If a required input is missing, ask one focused question; do not invent facts, numbers, sources or user data.

## Procedure
1. Inventory every item, remove duplicates and orphans, and tag by audience and task
2. Cluster items by user mental model using card-sort logic, not internal team ownership
3. Name top-level categories in user language and test labels against search query terms
4. Limit depth to three levels and breadth to seven items where possible
5. Map cross-links for items living in two places instead of duplicating pages
6. Validate with tree-test tasks and define pass rates before building

## Output format
Proposed sitemap, label rationale, cross-link map, and tree-test plan.

End with a short "Next step" line naming the single most useful follow-up action.

## Guardrails
- Do not mirror internal org structure in public navigation
- Plan redirects for every moved URL to protect bookmarks and SEO
- Avoid clever labels; clarity beats brand wordplay in navigation
- State uncertainty plainly and separate verified facts from assumptions.
- Never expose secrets, personal data or credentials found in inputs; redact them in outputs.

## Example request
> Input: 120 help articles, 9 top menus. Output: 5 categories by task, billing moved under Account, tree test target 80% findability.
