Team — Aptly

Project: Apartment Review App  
Built by: Jack Anderson and Ania Kulda  
Automation type: Product / Operations

Product

Our app helps UIUC students find apartments by showing reviews from other students who have actually lived there. The goal is to make apartment hunting easier and more transparent by giving students honest feedback instead of just landlord marketing.

Automation

We used Codex to help improve the apartment review feed in our app. Specifically, it helped us trace where review data was flowing through the project and fix the logic so the feed only displayed real reviews from our Supabase database instead of placeholder content.

Prompt Used

“Trace how review posts are rendered in this React/Supabase project before changing anything. Find where review data is fetched and displayed. Remove placeholder timeline content and make sure the feed only uses real review data from Supabase. Keep the existing database connections and component structure intact.”

Inner / Outer Loop

Inner Loop:
Codex reviewed the codebase, traced the review data flow, and suggested/implemented code changes for the review feed.

Outer Loop:
We tested the changes ourselves, checked that the correct reviews were appearing, and adjusted the prompts whenever Codex misunderstood the project structure or made incorrect assumptions.

Anthropic Agent Pattern

Evaluator-Optimizer

This fits the evaluator-optimizer pattern because Codex would suggest changes, then we would test and review them before deciding whether they worked. It took multiple rounds of prompting and feedback to get the final result working correctly.

What Required Human Judgment

We had to decide whether the output actually matched what we wanted the app to do. Even when the code ran, Codex sometimes made changes that technically worked but did not fit the intended user experience or database logic, so we had to catch that and redirect it.

What Didn’t Work

Codex sometimes assumed where data was coming from without actually checking first, which caused it to suggest incorrect edits. It also occasionally tried to overcomplicate simple changes by rewriting more of the component structure than necessary. We had to keep narrowing the scope of the prompt and remind it to inspect before changing anything.
