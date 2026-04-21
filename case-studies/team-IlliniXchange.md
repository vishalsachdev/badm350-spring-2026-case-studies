# Team IlliniXchange - GitHub Case Study Submission

**Project:** IlliniXchange is a trading and selling app for UIUC students.
**Built by:** Jocelyn & Mia
**Automation type:** Operations

---

## Product

IlliniXchange is an online platform run by students at the University of Illinois where people can buy, sell, or trade items within the campus community. It is commonly used for things like furniture, textbooks, and event tickets, helping students save money and connect locally.

## Automation

This automation handled the GitHub submission workflow for our case study. It solved the operational problem of making sure the repo was forked correctly, the right branch was created, the file was added in the correct location, and the final submission could be pushed and opened as a pull request against the original class repository.

## Prompt used

```text
https://github.com/Jocy1142/badm350-spring-2026-case-studies.git (Fork the repo at github.com/vishalsachdev/badm350-spring-2026-case-studies under my GitHub account, clone it into this workspace, create a new branch called team-<ourname>-case-study, add a new file at case-studies/team-<ourname>.md with the content I'm about to paste, commit it, push it, and open a pull request against the original repo's main branch. Show me the PR URL when you're done. This is where it should go: https://github.com/vishalsachdev/badm350-spring-2026-case-studies.git. My team name is IlliniXchange)
```

## Inner / outer loop

- **Inner loop (AI execution):** Codex handled the repository workflow, including cloning, branching, creating the file, and preparing the submission steps automatically based on the prompt.
- **Outer loop (human judgment):** We decided what content belonged in the case study, how the write-up should be framed, and what final wording best represented our project and team.

## Anthropic agent pattern

Which of these fits best? Pick one and defend in 1-2 sentences.

- [x] Prompt chaining
- [ ] Routing
- [ ] Parallelization
- [ ] Orchestrator-worker
- [ ] Evaluator-optimizer

**Why this one:** Prompt chaining fits best because this workflow followed a clear sequence of dependent steps: fork, clone, create a branch, add the file, commit, push, and then open a pull request. Each step depended on the one before it being completed correctly.

## What required human judgment

Human judgment was still required for the parts that involved framing and quality. We had to decide how to describe the product, what counted as the real value of the automation, and whether the final submission accurately reflected our team’s work before letting it be submitted.

## What didn't work

One limitation is that AI tools can run into usage limits, so access may eventually require ChatGPT Plus or waiting for limits to reset. We also found that Codex still needed human direction for tone, wording, and making sure the final submission matched what we actually wanted to say.

---

*Submitted for BADM 350, Spring 2026.*
