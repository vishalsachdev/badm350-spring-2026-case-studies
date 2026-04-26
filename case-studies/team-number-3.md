# Team Number 3 — Weekly Digest Email Automation

**Project:** [AI Screenshot Organizer](https://github.com/mattialongi-lgtm/AI-screenshot-organizer-350) — live app: [ai-screenshot-organizer-350.vercel.app](https://ai-screenshot-organizer-350.vercel.app)
**Built by:** Mattia, Sripad
**Automation type:** Marketing

---

## Product

AI Screenshot Organizer is a local-first product for students, founders, designers, and knowledge workers who save too many screenshots and cannot find them later. The app uses OCR, tags, and simple AI-driven categorization to turn a messy screenshot folder into a searchable library, so saved images become useful again instead of disappearing into clutter.

## Automation

This automation creates a weekly digest email for users of AI Screenshot Organizer. The goal is to improve retention after the initial indexing experience by showing users what the app organized that week, surfacing categories and tags, and giving them a reason to come back into the product. For our app, this solves a real business problem: users may understand the value during the first demo, but without a follow-up touchpoint they can forget to return, which weakens long-term engagement.

## Prompt used

```text
Using my AI Screenshot Organizer product context, create a weekly lifecycle email that feels useful rather than promotional. The email should summarize what the app indexed that week, highlight top categories or tags, explain why that matters, and include a CTA that brings the user back into the product. Then create a simple HTML preview version I can show in a case study. Keep the tone clean, smart, and practical for students, PMs, founders, and creators.
```

## Inner / outer loop

- **Inner loop (AI execution):** Codex drafted the campaign brief, wrote the weekly digest email copy, structured the digest sections, and generated an HTML preview artifact that we could include in the case study.
- **Outer loop (human judgment):** We decided what user problem the email should address, judged whether the tone fit the product, chose which metrics and examples were believable, and checked that the message reinforced the app's value instead of sounding like generic SaaS marketing.

## Anthropic agent pattern

Which of these fits best? Pick one and defend in 1–2 sentences.

- [x] Prompt chaining
- [ ] Routing
- [ ] Parallelization
- [ ] Orchestrator-worker
- [ ] Evaluator-optimizer

**Why this one:** The workflow happened in a sequence where one output fed the next: first the product context and campaign goal, then the written digest email, then the HTML preview artifact. Each step depended on the previous one being good enough to continue.

## What required human judgment

The automation was not autonomous end-to-end because Codex could generate plausible copy very quickly, but it could not decide by itself what was strategically appropriate for our product. We had to judge whether the digest sounded credible for AI Screenshot Organizer, whether the highlighted stats were believable, and whether the CTA actually matched the user journey. If we had let Codex run without review, the result could have sounded polished but disconnected from the real retention problem we were trying to solve.

## What didn't work

Our first pass risked sounding too generic, like a normal marketing newsletter instead of a product-retention email tied to screenshot organization. We also ran into a realism problem: because this was a capstone prototype, there was no live production dataset feeding real weekly counts, so we had to be careful not to imply fake operational metrics as if they were already running in the app. Finally, Codex was good at generating the structure of the automation, but it still needed human review to make sure the message reflected the actual product experience and did not overclaim what the MVP currently does.

---

*Submitted for BADM 350, Spring 2026.*
