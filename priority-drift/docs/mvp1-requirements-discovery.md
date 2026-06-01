# Priority Drift MVP1 Requirements Discovery

Status: Draft for product decisions
Purpose: Turn the source-of-truth into clear requirements, process flows, and data model decisions.

## Current MVP1 Shape

Priority Drift is a local-first web app for ambitious students and early-career professionals who have trouble disconnecting from work/study and want to notice whether their week protected what mattered.

The first real user problem is overwhelm from caring about too many priorities at once. The user is not lazy and does not need more pressure. They feel upset because school/work, family, friends, relationships, health, rest, and personal goals all matter, but the week does not have room for all of them at full intensity.

The MVP1 loop is intentionally small:

```text
Onboarding -> Daily Close -> Sunday Story -> Next Week Intention
```

MVP1 is not a planner, task manager, habit tracker, dashboard, calendar tool, or AI coach. It is an evening off-ramp plus a weekly reflection.

## What We Have So Far

### Product Positioning

- Working name: Priority Drift.
- One-line pitch: "Close the day. See your week."
- Category stance: not a planner, not a tracker, an off-ramp.
- Emotional promise: help users stop, notice, and protect what matters.
- Core differentiation: 30-second daily ritual, 90-second weekly review, story instead of score, local-first privacy.

### Target User

- Ambitious students or early-career professionals.
- Ages roughly 18-32.
- Feels behind even when working hard.
- Feels overwhelmed by too many meaningful priorities.
- Feels pressure or guilt when they cannot give every priority enough attention.
- Often works/studies past dinner.
- Neglects rest, health, family, friends, relationships, or meaning.
- First tester: the founder's brother.

### MVP1 In Scope

- Onboarding under 3 minutes.
- User chooses relevant life domains during onboarding.
- User can rank selected domains by current importance during onboarding.
- User can change active domains and ranking later.
- Default domains should be broad enough to feel worthwhile without overwhelming daily use.
- Custom "Other" domain is available during onboarding and settings.
- Family and Friends are separate default domains.
- Work/Study is a default domain.
- Relationship is not a default domain; users can add it if relevant.
- User sets one weekly intention: "What do you want to protect this week?"
- User sets evening close reminder time.
- User sets Sunday review reminder time.
- Daily close ritual:
  - Tap 1-3 domains where attention went.
  - Optional "one thing you're glad you did."
  - Optional "one thing for tomorrow."
- Sunday story:
  - Show attention distribution as a simple pie/donut chart.
  - Show both percentages and counts.
  - Ask whether the weekly intention was protected.
  - Pull "glad you did" entries.
  - Show short, clear, warm, slightly interesting reflection under the chart.
  - Ask what to protect next week.
- Next-day carryforward:
  - Yesterday's "one thing for tomorrow" is visible the next day.
  - Carryforward stays visible until the next daily entry is completed, dismissed manually, or reaches the carryforward expiry.
  - Recommended carryforward expiry: 3 days.
- Local-first persistence.
- Export/import JSON.
- Delete all data.

### Product Feel Direction

- Tiny daily journal, not a heavy planner.
- AI can eventually help suggest gentle priorities or reflections, but the core loop must work without AI.
- The app can use direct permission-giving copy such as "You've done a lot today. Maybe this is a good place to stop."
- The tone should be clear, warm, and occasionally fun, but never guilt-heavy.
- The app should help users release pressure, not ask them to do justice to every priority every day.

### MVP1 Out Of Scope

- Calendar sync.
- Full task management.
- Visible drift score.
- Mood/energy sliders.
- Badges and heavy gamification.
- Public leaderboards.
- Social features.
- Native mobile app.
- Accounts/auth.
- Cloud sync.
- Therapy or mental-health claims.

## Decision Questions

These questions should be answered before process flows and data model are finalized.

## 1. User And Use Case

1. Who is the first real user besides your brother?
2. What is the painful sentence the user would say in their own words?
3. What situation triggers them to want this app: burnout, guilt, family pressure, relationship neglect, sleep problems, feeling behind, or something else?
4. Is the app mostly for people who work too much, people who waste time and feel guilty, or both?
5. What would count as a "real decision change" for the first users?
6. What user should we explicitly reject for MVP1?

## 2. Onboarding

1. What should the first screen say?
2. Do we ask the user why they are here, or skip that to reduce friction?
3. Should default domains be shown as suggested chips, with users actively choosing relevant ones?
4. Should Work/Study be preselected by default?
5. What domain ranking language should we use: "most important right now," "what matters most," or "what you want to protect"?
6. How many domains should users be allowed to select during onboarding?
7. What are the minimum required onboarding fields?
8. Should reminder times be required in onboarding, optional, or deferred?
9. Should notification permission be requested during onboarding or only after first successful close?
10. Should the first weekly intention be typed freely, selected from examples, or both?
11. What example intentions should we show?
12. How do we explain local-first privacy in one sentence without sounding scary?

## 3. Life Domains

1. What default domains should ship in MVP1?
2. Should "Exercise" be separate from "Health," or should "Health" cover exercise, food, sleep, and appointments?
3. Should "Rest" mean sleep, leisure, recovery, or all of these?
4. Should domain colors be fixed, randomly assigned, or user-selected?
5. Should users be able to archive domains after onboarding?
6. Should renaming a domain preserve old entries?
7. What is the max number of active domains before the app loses simplicity?
8. How should "Other" custom domains appear in weekly charts?

## 4. Daily Close Ritual

1. What exact reminder copy should appear?
2. What should the daily close screen title be?
3. Should the user tap domains in ranked order or simply select 1-3 unordered domains?
4. If ranked, how do we visually show first/second/third without making it feel analytical?
5. Should users be allowed to select only one domain?
6. Should they be able to skip "glad you did" and "for tomorrow" completely?
7. Should there be examples under each optional field?
8. Should the app allow editing today's entry after closing?
9. Should users be able to close a previous missed day?
10. What happens if the user opens the app before reminder time?
11. What happens if the user closes the day after midnight?
12. Should the app say "Closed. See you tomorrow." every time, or vary the message?
13. What are 10 acceptable variations of "you've done enough" that feel warm but not condescending?
14. Where does motivational copy belong: notification, close confirmation, or weekly review?
15. What should yesterday's "one thing for tomorrow" look like on the next day?
16. Should carryforward notes expire after 3 days by default?
17. Should dismissed carryforward notes be recorded as dismissed or simply hidden?
18. What would make the daily ritual feel too much like journaling?

## 5. Weekly Story Review

1. Should the week run Sunday-Saturday, Monday-Sunday, or user-selected?
2. What should Sunday notification copy say?
3. Should the review be generated only when the user opens it, or precomputed?
4. Should the pie/donut chart show counts and percentages on chart labels, in a legend, or below as insight cards?
5. Should users be able to tap chart segments for detail?
6. Should missed days be visible?
7. Should the weekly intention yes/no be required before seeing the rest of the review?
8. What does the app say if the user says the protected thing did not happen?
9. How many "glad you did" moments should be shown?
10. What if the user has no "glad you did" entries?
11. Should "for tomorrow" entries appear in the weekly review?
12. Should the app identify missing domains explicitly?
13. How direct should the reflection be when one domain dominates the week?
14. Should the weekly review end with next week's intention or a closing message?
15. What happens if the user misses Sunday?

## 6. Reflection Logic And AI

1. Should MVP1 launch with template reflections first, or AI summary from day one?
2. If AI is included, should users opt in before sending data?
3. What exact data is allowed to be sent to the AI endpoint?
4. Should "glad you did" text be sent to AI, or only domain counts?
5. Should "for tomorrow" text be sent to AI?
6. Should AI summaries be cached permanently, or regenerable?
7. What should happen if the AI call fails?
8. What phrases should the AI never use?
9. Should the AI mention the user's weekly intention every time?
10. Should the AI ever suggest action, or only reflect?
11. How do we prevent the AI from sounding like therapy?
12. Should users be able to disable AI entirely?

## 7. Motivation And Gamification

1. Do we want visible gamification in MVP1, or only emotional reinforcement?
2. Should there be a visible "thread" at all?
3. If the user misses a day, should the app say anything?
4. What is the healthiest version of a streak for this product?
5. Should returning after missing days be celebrated?
6. Should the app use random motivational messages?
7. If yes, when: notification, after daily close, or weekly review?
8. What tones are acceptable: calm, funny, direct, poetic, practical?
9. What tone is forbidden?
10. How do we keep motivation from becoming pressure?

## 8. Notifications

1. Should notifications be MVP1 critical or optional?
2. Should the app work fully without notifications?
3. What is the default evening close time?
4. Should users pick weekday/weekend times separately?
5. Should the app remind again if the user ignores the first notification?
6. Should there be a quiet-hours concept?
7. What happens if web push is unavailable?
8. Should email reminders be considered later?
9. Should reminders include motivational copy or stay plain?
10. What notification frequency would feel annoying?

## 8A. Missed Days

1. Should missed days be visible as gaps in the weekly review?
2. Should missed days be framed as "not closed" instead of "missed"?
3. How do we explain that users can only close the current day?
4. Should a week with multiple gaps still produce a Sunday story?
5. What copy makes gaps useful without creating guilt?

## 9. Privacy And Trust

1. What privacy promise should appear in onboarding?
2. Should we explicitly say "no account required"?
3. Should export/delete data be visible from day one?
4. Should users be warned that local data can be lost if browser storage is cleared?
5. Should import/export be required before testing with real users?
6. How should we explain AI data sharing if AI is enabled?
7. Should we avoid collecting analytics entirely for MVP1?
8. If no analytics, how will we measure retention during user tests?
9. What data should never be stored?
10. What data should never leave the device?

## 10. Success Metrics And Validation

1. What is the exact 2-week validation plan?
2. How many testers are enough for MVP1 learning?
3. What questions do we ask after day 3?
4. What questions do we ask after Sunday review?
5. What questions do we ask after week 2?
6. What does "helped me disconnect" mean behaviorally?
7. What does "changed a real decision" mean?
8. What quantitative thresholds are continue/pause/kill?
9. Should we manually track retention in a spreadsheet during MVP1?
10. What would make you personally continue building after two weeks?

## 11. App Structure And Screens

1. What are the minimum routes/screens?
2. Should the home screen show today's close state, next Sunday review, or both?
3. Should users be able to view past days?
4. Should users be able to view past weekly reviews?
5. Should there be a settings screen in MVP1?
6. Should the app have a landing/public explanation page?
7. Should the app have demo mode with fake data for LinkedIn/GitHub?
8. Should the app be mobile-first only, or also polished on desktop?
9. What is the first screen after onboarding?
10. What empty states are needed?

## 12. Data Model Questions

1. What is the canonical definition of a week?
2. Should dates be stored in local timezone only?
3. Can there be more than one daily entry per date? Current decision: no.
4. If a daily entry is edited, do we store edit history?
5. Should life_area_ids preserve ranked order?
6. Should weekly intentions be created at onboarding or dynamically on first Sunday?
7. Should next_week_protect become a new weekly_intention automatically?
8. Should weekly summary text be stored even if generated by AI?
9. Should notification settings live in settings or separate table?
10. Should app version/schema version be stored for migrations?
11. Should carryforward notes have dismissed_at and expires_at fields?

## 13. Edge Cases

1. User skips onboarding halfway.
2. User chooses no notification permission.
3. User closes the day at 1am.
4. User misses three days.
5. User opens Sunday review with only one entry.
6. User has no "glad you did" entries.
7. User deletes a life domain used in past entries.
8. User changes week start.
9. User clears browser storage.
10. AI summary fails.
11. User wants to start over.
12. User uses the app across two devices without sync.

## 14. Portfolio And Public Demo

1. Should the public demo use fake data only?
2. Should we include screenshots in the README?
3. Should the app include a sample persona?
4. Should the README explain privacy/local-first architecture?
5. What LinkedIn story do we want this project to tell?
6. What technical skills should the project showcase?
7. Should the demo include AI disabled by default to avoid API key issues?
8. Should setup instructions include "run without AI" mode?

## 15. Must-Answer Questions Before Build

These are the questions to answer first:

1. What are the final default life domains?
2. Is daily domain selection ranked or unordered?
3. Should weekly review use template reflection first or AI from day one?
4. Are notifications mandatory for MVP1, or can we start with in-app/manual testing?
5. What does the home screen show?
6. Do users need to view/edit past entries in MVP1?
7. Do we include demo mode for portfolio from the beginning?
8. What is the validation plan for your brother and first testers?
9. What would make this app feel genuinely useful after week one?

## Decisions From Founder Conversation

| Date | Decision | Notes |
|---|---|---|
| 2026-05-31 | Primary emotion is overwhelm | First user cares about too many priorities and feels pressure/guilt when they cannot do all of them justice. |
| 2026-05-31 | Product should feel like a tiny daily journal | It can guide priorities and later use AI suggestions, but should avoid feeling like a heavy planner. |
| 2026-05-31 | Family and Friends should be separate domains | They represent different types of attention and pressure. |
| 2026-05-31 | Permission-to-stop copy is acceptable | Example direction: "You've done a lot today. Maybe this is a good place to stop." |
| 2026-05-31 | Yesterday's "one thing for tomorrow" should be visible the next day | This creates continuity without becoming a task manager. |
| 2026-05-31 | Weekly review should include a pie/donut chart plus insights | Messaging should be clear, warm, and interesting. |
| 2026-05-31 | Five testers for two weeks is realistic | Good enough for MVP1 validation. |
| 2026-06-01 | Users choose and rank domains during onboarding | The app needs enough domains to feel meaningful, but daily use should stay simple. |
| 2026-06-01 | Users can change domains later | Priorities shift over time, and the app should support that without requiring a restart. |
| 2026-06-01 | Add custom Other domain | Users need a way to represent personally relevant priorities without bloating defaults. |
| 2026-06-01 | Relationship is not a default domain | Users can add it manually if it matters to them. |
| 2026-06-01 | Work/Study remains a default domain | It is the most common pressure source for the initial target user. |
| 2026-06-01 | Tomorrow note stays on home until next entry, dismissal, or expiry | It creates continuity without becoming a full task manager. |
| 2026-06-01 | Recommended tomorrow-note expiry is 3 days | Long enough to be helpful, short enough to avoid stale pressure. |
| 2026-06-01 | Weekly chart should show both percentages and counts | Percentages show proportion; counts keep it grounded in actual days/entries. |
| 2026-06-01 | Daily close is same-day only | Keeps MVP1 simple and avoids turning the app into a backfilling tracker. |
