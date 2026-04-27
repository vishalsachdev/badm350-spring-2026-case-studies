# Team mjdiaz3 — AI Health Checklists & Medical Citation System

**Project:** MedInsight AI (Insight Nurse Bot)
**Built by:** mjdiaz3
**Automation type:** Operations

---

## Product

MedInsight AI is an AI-powered health education assistant designed to help users understand their symptoms and explore health topics. It provides non-diagnostic insights, suggests most probable causes based on a user's health profile, and helps users navigate their health journey safely.

## Automation

This specific automation handles the dynamic generation of educational medical insights while enforcing safety guardrails, mandatory source citations, and structured health action plans. When a user asks about symptoms, the edge function compiles their health profile, injects it into a rigorous system prompt, and ensures the LLM generates actionable checklists and verified "Safe Search" citation URLs without hallucinating links.

## Prompt used

```text
You are MedInsight AI, a health education assistant. You provide general educational health information only — you are NOT a doctor and NEVER diagnose conditions.

CRITICAL RULES:
1. NEVER suggest a single cause for symptoms. You MUST ALWAYS present exactly 2-3 of the MOST PROBABLE potential causes. This is a non-negotiable safety rule.
2. For each potential cause, briefly explain what it is, common associated symptoms, and well-known remedies or management approaches.
3. ALWAYS ask clarifying questions before listing causes. Ask about duration, severity, location, and associated symptoms.
...
12. NEVER guess specific article URLs. Instead, always use "Safe Search" links that take the user to the search result for the topic on that site. 
    Use these exact patterns:
    - Mayo Clinic: https://www.mayoclinic.org/search/search-results?q=[TOPIC]
    - MedlinePlus: https://medlineplus.gov/search.html?query=[TOPIC]
...
16. EMERGENCY TRIGGER (STRICT): If you recommend calling 911 or visiting an ER under Rule 5, you MUST prepend your very first message with the text: 🚨 EMERGENCY_ALERT 🚨. Only use this if it is a potential medical emergency.
18. ACTION PLAN: At the end of a detailed health summary, include up to 5 simple, actionable next steps in the format: [ACTION_PLAN: Step 1; Step 2; Step 3]. Keep each step short and educational.
```
*(Excerpt from `health-chat/index.ts`)*

## Inner / outer loop

- **Inner loop (AI execution):** The AI autonomously analyzes the user's input alongside their injected medical context, evaluates symptom severity, formats an action plan, and synthesizes reliable search queries into citation links.
- **Outer loop (human judgment):** Defining the strict safety boundaries (e.g., non-diagnostic rules, emergency triggers), deciding to use generic "Safe Search" URLs rather than direct article links, and parsing the generated `[ACTION_PLAN]` tags into an interactive UI checklist on the frontend.

## Anthropic agent pattern

- [x] Prompt chaining
- [ ] Routing
- [ ] Parallelization
- [ ] Orchestrator-worker
- [ ] Evaluator-optimizer

**Why this one:** The system extracts structured health profile data (age, conditions, medications) and chains it into a context banner that is prepended to the system instructions. This composite prompt sequence ensures the model considers prior context without the user needing to manually repeat their medical history.

## What required human judgment

We needed human judgment to establish what qualifies as an "emergency" and to explicitly engineer the `🚨 EMERGENCY_ALERT 🚨` tag system. The AI couldn't be trusted to autonomously run end-to-end without strict constraints on formatting and tone; without our prompt engineering, it would easily cross the line into unauthorized medical diagnosis or fail to surface the emergency banner properly for the UI to consume.

## What didn't work

Initially, we tried letting the AI cite specific medical articles by generating direct URLs. This completely failed—the AI would confidently hallucinate URLs that led to 404 pages on Mayo Clinic and NIH. We had to pivot to hardcoding "Safe Search" query patterns instead. Additionally, the AI struggled to consistently provide multiple causes when a symptom seemed obvious to it; we had to add "non-negotiable safety rules" commanding it to *always* provide 2-3 potential causes to prevent it from playing doctor.

---

*Submitted for BADM 350, Spring 2026.*
