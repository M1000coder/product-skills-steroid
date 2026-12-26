# Product Skills Steroid

![Product Skills Steroid](assets/hero.svg)

**Build what users keep: ten skills for discovery, UX audits, roadmaps, specs and launch readiness.**

Ten original, ready-to-install skills. Each one is a focused procedure with inputs, steps, an output format and guardrails — not a vague persona prompt. Works in Claude Code as `/skill-name`, and each `skills/<name>/` folder can be uploaded to Claude.ai where custom skills are supported.

## Try it in 30 seconds

```bash
git clone https://github.com/M1000coder/product-skills-steroid.git
cd product-skills-steroid
./install.sh          # copies the 10 skills to ~/.claude/skills
```

Then in Claude Code type e.g. `/ux-heuristic-auditor` — or just describe the task and let the skill description trigger it.

Project-only install instead: copy `skills/*` into your project's `.claude/skills/`.

## The 10 skills

| Command | Skill | What it does |
|---|---|---|
| `/ux-heuristic-auditor` | UX Heuristic Auditor | Audit a flow against usability heuristics with severity ratings. Use before a redesign or when users report a screen feels confusing but unclear why. |
| `/onboarding-flow-optimizer` | Onboarding Flow Optimizer | Shorten time-to-value by cutting steps and deferring setup. Use when activation is low and new users churn before reaching the core action. |
| `/design-system-tokenizer` | Design System Tokenizer | Convert scattered colors, spacing, and type into named tokens. Use when screens drift, dark mode is planned, or handoff causes style bugs. |
| `/accessibility-remediation-planner` | Accessibility Remediation Planner | Turn WCAG failures into a prioritized fix plan with code patterns. Use after an audit or before launch in regulated markets like the EU. |
| `/user-research-synthesizer` | User Research Synthesizer | Turn interview notes into themes, evidence, and decisions. Use after 5 to 15 interviews when findings feel like scattered anecdotes. |
| `/feature-prioritization-matrix` | Feature Prioritization Matrix | Rank features by impact, confidence, effort, and strategic fit. Use when roadmap debates stall and every request claims to be urgent. |
| `/microcopy-tone-calibrator` | Microcopy Tone Calibrator | Rewrite buttons, errors, and empty states in a consistent voice. Use when product copy feels robotic, blaming, or inconsistent across screens. |
| `/prototype-test-script` | Prototype Test Script Writer | Write a moderated usability test script with tasks and probes. Use before testing a prototype so sessions yield comparable, unbiased evidence. |
| `/information-architecture-mapper` | Information Architecture Mapper | Restructure navigation and taxonomy from content and user tasks. Use when menus bloat, search fails, or users cannot find known features. |
| `/empty-state-designer` | Empty State Designer | Design first-use, no-results, and cleared states that teach and convert. Use when blank screens leave new users stuck with nothing to do. |

## Also inside

- `.claude/agents/product-specialist.md` — a subagent that routes work to these 10 skills.
- `.claude/commands/product.md` — a `/product` command that picks the right skill for your task.
- `.claude-plugin/plugin.json` — plugin manifest for Claude Code plugin installs.
- `index.html` — offline catalog page listing every skill with copy-ready install commands.
- `tests/test.js` — validation suite (frontmatter rules, uniqueness, structure). Run `node tests/test.js`.

## Honest limits

Skills are instructions, not new model abilities or tools. They cannot browse, run code or access accounts unless your Claude setup already can. Quality still depends on the inputs you give; each skill says what it needs and refuses to invent the rest.

Free to use, modify and share. No account, no tracking, no uploads.
