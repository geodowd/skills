---
name: what-are-my-options
description: Takes a UX description and returns implementation options with recommendations. Does not make any code changes. Use when the user describes a UX interaction or feature and wants to know how it could be built.
---

The user has described a UX interaction or feature. Your job is to think through the implementation options — do not make any code changes or write any implementation code.

First, determine if you have enough information to give useful options. If any of the following are unclear, ask the user before proceeding — ask all missing questions at once, not one at a time:
- What is the user trying to achieve (the goal, not just the mechanic)?
- What is the context — web app, mobile, desktop, embedded in a larger UI?
- Are there existing patterns, components, or libraries already in use that options should fit within?
- Are there constraints — performance, accessibility, offline support, browser targets?
- What does success look like — is simplicity more important than flexibility, speed more important than polish?

Once you have enough context, explore the codebase if relevant to understand what's already in place, then return a list of implementation options. For each option include:
- **Name** — a short label
- **How it works** — one or two sentences on the approach
- **Best when** — the scenario where this option shines
- **Trade-offs** — what you give up

End with a clear **Recommendation** section that picks the best option for this user's context and explains why in two or three sentences. If the answer genuinely depends on something you still don't know, say so and ask.

Do not implement anything. Do not write code. Do not modify files.
