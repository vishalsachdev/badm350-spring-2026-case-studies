# MedInsight AI — Competitor Analysis Dashboard 

**Project:** https://mjdiaz3.github.io/medinsight-strategic-audit/ 
**Built by:** Marilyn, Ella, and Baruni
**Automation type:** Operations (Will tie it into marketing later on)

---

## Product

MedInsight AI is an AI-powered health education assistant designed to help users understand their symptoms and explore various health topics. It provides non-diagnostic insights, suggests most probable causes based on a user's health profile, and helps users navigate their health journey safely and with more confidence.

## Automation

We built the Strategic Command Center, an automated competitor intelligence dashboard. Instead of manually researching competitors, this automation uses parallel agents to scan the web (Reddit, Trustpilot, and health technology hazard reports from the ECRI Institute) for real-time user feedback on our main rivals (Ada, K Health, WebMD, Wysa, and Buoy). It synthesizes this raw sentiment into a live Strategic Command Center dashboard, highlighting emerging market gaps and providing a self-updating, honest ranking of our own product's strengths and weaknesses against the market. Finally, it generates strategic memos that recommend our immediate next steps based directly on the latest shifts in user sentiment.

## Prompt used

Our Prompt:
"I want it to regularly scan the internet for user comments/feedback on competitor sites and our site and then update a dashboard with that information. I should be able to check the dashboard for competitor strengths/weaknesses, out strengths/weaknesses, and the recieve advice on what to change or add." "Build the loop."
We did not need multiple prompt iterations to get an initial output, but we kept revising and adding more features (news ticker, leaderboard, more competitors, luntil the dashboard was truly something that added value to our operations. 

System Skill Definition Generated:
# Skill: Market Pulse Engine
## Overview
This skill automates the monitoring of market sentiment for MedInsight AI and its primary competitors (Ada, K Health, WebMD, Wysa, Buoy). It transforms raw web data into actionable strategic advice.
## The Loop Workflow
1. **SCAN:** Launch parallel agents to search the web for the latest user reviews, forum comments (Reddit/HealthBoards), and social mentions of competitors.
2. **SYNTHESIZE:** Distill raw noise into "New Strengths" and "Emerging Weaknesses."
3. **VERIFY:** Automatically check all source URLs in the dashboard. If a 404 is detected, launch an agent to find a working alternative from a trusted domain.
4. **UPDATE:** Automatically update the `competitive-audit/index.html` dashboard with a "Real-Time Pulse" section.
5. **ADVISE:** Generate a `strategic-pivot.md` memo with high-impact recommendations based on what users are complaining about today.

## Inner / outer loop
- **Inner loop (AI execution):** The AI launches parallel agents to scour the web for sentiment data on all five competitors, synthesizes the findings into a SWOT format, verifies that all source links are live (fixing 404s autonomously), and updates the HTML dashboard code.
- **Outer loop (human judgment):** We had to dictate the strategic direction by rejecting the AI's initial, weaker competitor list in favor of aggressive Silicon Valley benchmarks (like K Health and Buoy). We also had to instruct the AI to pivot the dashboard design into a scannable "SaaS Dashboard" format and demand a honest "Self-Audit" tab.
## Anthropic agent pattern

Which of these fits best? Pick one and defend in 1–2 sentences.

- [ ] Prompt chaining
- [ ] Routing
- [x] Parallelization
- [ ] Orchestrator-worker
- [ ] Evaluator-optimizer

**Why this one:** We used parallelization to have multiple agents work at the same time (one agent just for Ada, another just for Buoy, and so on). In addition to saving time, it makes each agent an expert on one specific company. Because they aren't multitasking, they don't get confused and mix up Ada's features with K Health's complaints. This gives us much better, more accurate insights when everything is finally combined.

## What required human judgment

The AI was great at compiling data but lacked strategic taste and efficient design on its own. Initially, its competitor benchmarks were a bit outdated, so human judgment was needed to pivot the analysis toward more relevant rivals. We also had to work closely together to expand the dashboard and make it more scannable. I would facilitate the conversation by throwing out some vague ideas or directions (like asking for a "brutally honest" self-assessment of our vulnerabilities), and then the AI would provide the specific implementations and justify why they were useful for a board or investor audience. The AI did the heavy lifting, but I had to steer the ship.

## What didn't work

Initially, the AI confidently hallucinated specific citation URLs or linked to pages that returned 404 errors. We had to instruct the AI bot to include a strict "VERIFY" step, forcing the agent to test its own links before updating the dashboard. The new updates notification (intended to mimic unread text messages) initially reappeared with every refresh, so we had to work with the AI bot to better remember our last actions. Additionally, the initial deployment of the dashboard to GitHub Pages failed entirely because the AI generated a malformed payload (missing the nested source object), which required debugging the "gh api" deployment command.

---

*Submitted for BADM 350, Spring 2026.*
