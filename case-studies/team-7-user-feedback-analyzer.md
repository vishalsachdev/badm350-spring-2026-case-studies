# Team 7 — User Feedback Analyzer

**Project:** [Campus Closet](https://campuscloset.illinihunt.org/) — a marketplace where college girls can buy, sell, rent, and trade dresses for campus events.
**Built by:** Meghan and Anthony
**Automation type:** Operations

---

## Product

Campus Closet is a campus-focused marketplace for college girls who need dresses for formals, themed parties, date functions, and other events. The app lets users buy, sell, rent, and trade dresses within a student community so event dressing feels more affordable, social, and convenient.

## Automation

This automation turned raw user-testing feedback into a structured product-ops deliverable. Instead of relying on scattered comments or memory, it classified feedback, identified recurring patterns, rated severity, and produced a prioritized action plan so the team could decide what to fix first before launch.

## Prompt used

Use the user feedback in `my-project-context/user-feedback.md` to build a structured feedback analysis for Campus Closet. Classify each item as bug, feature request, praise, or confusion. Then rate each item by severity (critical, important, nice-to-have), identify the top 3 patterns across the feedback, and create a prioritized action plan with specific fixes, effort estimates, and evidence quotes. Save the outputs as `my-project-context/feedback-analysis.md` and `my-project-context/action-plan.md`.

## Inner / outer loop

- **Inner loop (AI execution):** Codex organized the raw notes, grouped feedback into categories, identified the strongest patterns, wrote the analysis, and drafted a ranked action plan with evidence and effort estimates.
- **Outer loop (human judgment):** We checked whether the patterns actually matched what happened in user testing, decided which issue was the true launch blocker, and judged whether the recommended fixes were realistic for our stage of product development.

## Anthropic agent pattern

- [ ] Prompt chaining
- [ ] Routing
- [ ] Parallelization
- [ ] Orchestrator-worker
- [x] Evaluator-optimizer

**Why this one:** This fit evaluator-optimizer because the first pass was not enough on its own. Codex generated a structured interpretation of the feedback, and then we evaluated whether it was accurate, useful, and prioritized correctly before accepting it as the final output.

## What required human judgment

Human judgment was necessary when deciding what mattered most right now for Campus Closet. Codex could detect that the email verification flow was a problem, but we had to decide that it was more urgent than photo-order polish because it blocks new users before they even get into the app. Without review, the automation could have made the output sound more complete than the raw feedback really justified.

## What didn't work

Our initial feedback source was pretty messy and informal, so the automation only had a small amount of raw material to work with. Some early interpretations also came out a little too polished and made the testing sound more comprehensive than it really was. Another limitation was that Codex could only analyze what we had written down, so if we forgot a user comment or did not document it clearly, the automation could not recover it.

---

*Submitted for BADM 350, Spring 2026.*
