# Team 7 — Social Content Pipeline

**Project:** [Campus Closet](https://campuscloset.illinihunt.org/) — a marketplace where college girls can buy, sell, rent, and trade dresses for campus events.
**Built by:** Meghan and Anthony
**Automation type:** Marketing

---

## Product

Campus Closet helps college girls find dresses for campus events without always buying something new at full price. The app is built for a student audience that cares about affordability, trendiness, and being able to buy, sell, rent, or trade dresses inside a campus community.

## Automation

This automation created a complete short-form content system for launch week. It defined the brand voice, analyzed the audience, generated a 7-day platform-specific content calendar, and turned that calendar into a visual content hub page the team could actually review and use.

## Prompt used

Create a social content pipeline for Campus Closet. Start by analyzing the product, audience, competitors, launch goals, and user feedback. Then produce `my-project-context/content-pipeline/audience-analysis.md` with brand voice, personas, content pillars, and platform strategy. Next create `my-project-context/content-pipeline/7-day-calendar.md` with a full week of LinkedIn, Instagram, TikTok, and X posts tailored to Campus Closet's voice and audience. Finally build `my-project-context/content-pipeline/index.html` as a visual content hub that shows the full calendar in a clean, browsable format.

## Inner / outer loop

- **Inner loop (AI execution):** Codex transformed product context into audience personas, content themes, platform strategy, daily posts, and a visual HTML content hub.
- **Outer loop (human judgment):** We defined the brand voice, corrected the platform mix by adding TikTok, checked whether the tone actually sounded like Campus Closet, and decided whether the content felt realistic for our audience.

## Anthropic agent pattern

- [x] Prompt chaining
- [ ] Routing
- [ ] Parallelization
- [ ] Orchestrator-worker
- [ ] Evaluator-optimizer

**Why this one:** This fit prompt chaining because each output depended on the one before it. The audience analysis informed the content calendar, and the content calendar then fed directly into the visual content hub.

## What required human judgment

The biggest human judgment step was defining the voice and knowing when the content did or did not feel authentic to our brand. Codex could generate polished posts quickly, but it needed us to say that Campus Closet should sound cool, trendy, confident, younger, bold, and outgoing. It also missed TikTok in the first version, which mattered because that is a major channel for our target audience.

## What didn't work

The first pass was missing TikTok, which would have made the content plan incomplete for a Gen Z student brand. Some of the early copy also leaned slightly too polished or generic before we tightened the tone around what felt true to Campus Closet. The automation was strong at producing volume quickly, but it still needed human review to make sure the posts sounded socially native instead of just well-written.

---

*Submitted for BADM 350, Spring 2026.*
