# Priority Drift Product Decisions

Purpose: Running record of how the product understanding is evolving. Use this alongside `source-of-truth.md` and `mvp1-requirements-discovery.md`.

## Current Product Thesis

Priority Drift is for ambitious people who care about too many meaningful priorities and feel overwhelmed when they cannot give each one enough attention.

The app should not make users more productive at all costs. It should help them close the day, notice where attention went, and choose what to protect next.

## Decision Log

| Date | Area | Decision | Why It Matters |
|---|---|---|---|
| 2026-05-31 | Positioning | Product is an off-ramp, not a planner or tracker. | Avoids competing directly with productivity tools that optimize for doing more. |
| 2026-05-31 | Core ritual | Daily close is the main interaction. | The emotional pain is inability to disconnect. |
| 2026-05-31 | Weekly ritual | Weekly review is story-style, not dashboard-first. | Insight should feel reflective, not like a performance score. |
| 2026-05-31 | Metrics | No visible drift score in MVP1. | Scores can create guilt and make the app feel judgmental. |
| 2026-05-31 | First user | First tester is the founder's brother. | Gives the product a concrete human use case. |
| 2026-05-31 | Core emotion | Primary emotion is overwhelm. | User cares about too many things and feels pressure when they cannot do all of them justice. |
| 2026-05-31 | Product feel | Tiny daily journal with gentle guidance. | Keeps friction low while allowing reflective value. |
| 2026-05-31 | Domains | Family and Friends are separate. | They represent different types of attention, pressure, and regret. |
| 2026-05-31 | Copy | Permission-to-stop copy is allowed. | Example direction: "You've done a lot today. Maybe this is a good place to stop." |
| 2026-05-31 | Continuity | Yesterday's "one thing for tomorrow" appears the next day. | Creates continuity without becoming a task manager. |
| 2026-05-31 | Weekly visual | Weekly review includes a pie/donut chart plus insights. | Chart gives quick pattern recognition; insight copy carries the emotional meaning. |
| 2026-06-01 | Domains | Users choose relevant domains during onboarding. | Enough structure to be meaningful, but still personalized. |
| 2026-06-01 | Domains | Users rank selected domains by current importance. | Helps the app understand what matters most without asking for a complex values survey. |
| 2026-06-01 | Domains | Users can change domains and rankings later. | Priorities shift, and the product should support real life changes. |
| 2026-06-01 | Domains | Add an "Other" custom-domain option. | Users need space for personal priorities that defaults do not cover. |
| 2026-06-01 | Domains | Work/Study is a default domain. | It is the likely dominant pressure for the target user. |
| 2026-06-01 | Domains | Relationship is not a default domain. | Users can add it manually if relevant; avoids making assumptions. |
| 2026-06-01 | Carryforward | Tomorrow note stays on home until next entry, dismissal, or expiry. | Keeps it visible without becoming a task list. |
| 2026-06-01 | Carryforward | Recommended expiry is 3 days. | Research direction favors low pressure; stale reminders can become guilt. |
| 2026-06-01 | Weekly chart | Show both percentages and counts. | Percentages show proportion; counts make the week feel concrete. |
| 2026-06-01 | Daily close | Only allow closing the current day. | Keeps MVP1 simple and prevents backfilling from turning into another chore. |

## Open Decisions

1. Should "Exercise" be its own default domain or live under "Health"?
2. How many domains should users select during onboarding?
3. Should daily domain selection be ranked or unordered?
4. Should the weekly chart show labels directly or use a legend/insight cards?
5. What exact copy should appear for carryforward notes?
6. Should dismissed carryforward notes be stored or simply hidden?
7. Should MVP1 include template reflection only, or AI summary from day one?
8. Should notifications be built immediately or after the core local app works?

## Current Recommended Defaults

Suggested default domain list for MVP1:

- Work/Study
- Health
- Exercise
- Family
- Friends
- Rest
- Growth
- Home/Admin
- Meaning
- Fun
- Other

Notes:

- Relationship is not default, but can be created through Other.
- Exercise is currently an open decision. It may deserve its own default because it is concrete and common enough that "Health" may feel too broad.
- Users should not need all defaults daily. Defaults exist for onboarding personalization; the daily close should only ask them to pick 1-3 domains.

## Current Build Bias

Start with a local-first public web app:

- Host on Vercel free tier.
- Store user data in browser via IndexedDB.
- No login for MVP1.
- No cloud sync for MVP1.
- Add cloud later only if real users want cross-device sync.

This is the easiest and cheapest path, and it keeps migration possible later.

