# Priority Drift: Source of Truth

Last updated: 2026-05-31
Status: MVP1 spec locked. Use this as the canonical reference during build.

Working name: **Priority Drift**
Alt names if needed later: True North, Compass, Off-Ramp

---

## 0. The One-Line Pitch

> Close the day. See your week.
>
> A 30-second evening ritual that helps ambitious people disconnect from work, notice where their attention actually went, and protect what matters most next week.

Not a planner. Not a tracker. An off-ramp.

---

## 1. The Problem

Ambitious students and early-career professionals can't stop working. AI has raised the perceived bar for output, the workday has no natural end, and the apps meant to help (Motion, Reclaim, Sunsama, Todoist) optimize for *more done*, not *less missed*.

The result: weeks silently drift away from health, relationships, rest, and the things people say matter, and they only notice when they're already burned out.

The user reaction we want:

> "I don't need another task app. I need something that tells me when to stop, and what I'm missing while I keep going."

---

## 2. The MVP1 Mechanic: "Close the Day"

The product is one ritual moment per day plus one ritual moment per week. That is the entire surface area of MVP1.

### Daily ritual (30 seconds, evening)

One push notification at user-set time (default 6pm): "Time to close the day."

One screen. Three taps:

1. **Where did today go?** Tap 1-3 life domains, in order of where attention went.
2. **One thing you're glad you did.** Optional, one line.
3. **One thing for tomorrow.** Optional, one line. Not a task. More like "remember to call mom" or "leave by 5."

App responds: "Closed. See you tomorrow." Notifications silenced until tomorrow evening.

That is the entire daily interaction. No mood sliders, no energy sliders, no scoring, no dashboard.

### Weekly ritual (Sunday morning, 90 seconds)

One push notification on Sunday morning at user-set time. Opens to a single scrollable screen, told as a short story, not a dashboard:

1. **"Last week your attention went here."** Small visual of domain distribution. Five seconds to read.
2. **"You said you wanted to protect [X]. Did it happen?"** One yes/no. Pulled from last week's intention.
3. **"Three things you were glad you did:"** Pulled automatically from the week's daily entries.
4. **AI summary, 2-3 sentences.** Plain language reflection. One Claude Haiku call per user per week. Tone is warm and observational, never prescriptive.
5. **"What's one thing to protect next week?"** Single text input. Becomes next Sunday's check question.

No drift score number visible to the user. The insight is the story, not the metric.

---

## 3. Why This Mechanic

### Why evening, not morning

Morning rituals compete with hundreds of other "morning routine" things and require willpower. Evening rituals solve the actual pain point: people can't disconnect. The ritual gives them permission to stop. That is the emotional payoff and the reason it can become a daily staple.

### Why three taps, not a survey

Setup burden and daily friction are the two biggest killers in this category. Every tap above three is a tap that loses users by week two. The ritual must be cheaper than not doing it.

### Why no score

Scores create guilt. Stories create reflection. Competitors (LifeWheel, TimeAlign, TANK) all show numbers; the doc's original "alignment %" idea collapses into the same trap. The drift insight is encoded in the visualization and the AI summary, never as a percentage the user can fail at.

### Why AI only on Sunday

AI as constant infrastructure is expensive, slow, and erodes trust. AI as a thoughtful weekly reflection is cheap (about $0.002 per user per week), respectful of privacy, and the moment where it actually adds value. Daily entries stay local and unmodeled.

---

## 4. Differentiation: What's Actually Unique

The "values alignment / life balance" lane is more crowded than it looked. Direct competitors found in research:

| Competitor | What they do | Where Priority Drift wins |
|---|---|---|
| TimeAlign | "Align your time with what matters most," manual time blocking, AI insights | They are a tracker; we are a ritual. Their loop requires time blocking, ours requires three taps. |
| TANK | Energy balance, values alignment, burnout risk, $49/yr | Heavy setup, broad scope. We are one moment, one job. |
| Life Compass (Week Matter) | 4000-weeks framing, weekly reflection, AI coach | Existential framing is heavy. Ours is operational and daily. |
| LifeWheel | Wheel-of-life habit tracker, Apple Watch, mood | They are a habit tracker; we are not tracking habits. |
| Sunsama | Anti-burnout daily planning ritual | They are work-tasks centric and require Asana/Jira upstream; we are life-domain centric and require nothing. |
| Motion / Reclaim | AI auto-scheduling | We are anti-automation. We help people see, not optimize. |

**Real differentiators (in order of importance):**

1. **The off-ramp framing.** No competitor positions itself as "the app that ends your workday." This is a wedge nobody has claimed.
2. **Radical brevity.** 30 seconds daily, 90 seconds weekly. Nothing else in the category is this small.
3. **Story-style weekly review, not a dashboard.** Numbers create guilt; narrative creates reflection.
4. **Local-first.** Life data stays on device. Cloud sync is opt-in, later.
5. **AI as a weekly reflective summarizer**, not constant infrastructure.
6. **Anti-streak threads.** Missing a day is repairable, never visible as failure.

What is *not* a real differentiator (and should not be claimed as one):
- "Drift score" — every wheel-of-life app shows planned vs actual.
- "Life domains as first-class objects" — every competitor has this.
- "Anti-guilt language" — necessary, not sufficient.

---

## 5. Target User

Narrow ICP for MVP1:

> Ambitious students or early-career professionals, ages 18-32, who feel behind no matter how much they do, work past dinner regularly, and are neglecting health, relationships, or rest.

Best first test users:

- Your brother (primary).
- 4-9 others: students in demanding programs, early-career consultants, analysts, devs, PMs, startup operators.
- Bonus signal: people who already journal occasionally or use Apple Health/Screen Time and feel overwhelmed by it.

Skip for now: parents, retirees, neurodivergent-specific markets (Tiimo owns that), couples (Cupla owns that).

---

## 6. MVP1 Feature Set

### In scope

1. Onboarding (under 3 minutes)
   - Pick 4-6 life domains from defaults; rename freely.
   - Set one intention: "What do you want to protect this week?"
   - Set evening notification time.
   - Set Sunday notification time.
2. Daily ritual (the three-tap loop above).
3. Weekly ritual (the Sunday story above).
4. Local-first persistence (IndexedDB via Dexie).
5. AI weekly summary (Claude Haiku via API route).
6. Export/import JSON.
7. Delete-all-data button.
8. Two notifications total: evening close + Sunday review.

### Default life domains

Work/study, Health, Relationships, Family, Friends, Rest, Growth, Creativity, Money/admin, Home, Meaning, Fun.

User picks 4-6, can rename, can add custom.

### Tone of voice (one tone, no picker)

Warm, observational, never prescriptive. Examples:

- "Closed. See you tomorrow."
- "Last week, work took most of the room. Friends got Wednesday."
- "You wanted to protect rest. Tuesday and Saturday were yours."
- "Three things you were glad you did."
- "Welcome back. The thread is still here."

Never:
- "You failed at..."
- "You're behind on..."
- Streak counts, fire emojis, red states.
- Anything that sounds like a coach or a therapist.

### Out of scope for MVP1

- Mood and energy sliders
- Tiny-win field as a separate thing (folded into "glad you did")
- Badges, gamification, threads as a visible feature
- Motivational message library / tone picker
- Weekly planning flow with top 3 priorities + touchpoints + anchors
- Drift score visible to user
- Calendar sync, Google Calendar import
- AI categorization of calendar events
- Native mobile app
- Wearables
- Auth and accounts
- Cloud sync
- Social features

These get re-evaluated only after 4 weeks of real retention data.

---

## 7. Success Metrics

### Leading indicators (track from day one)

- Onboarding completion rate (target: >70%)
- First evening check-in completed (target: >80% of onboarded)
- **Day 3 return rate** (target: >50%). This is the real retention cliff.
- Day 7 weekly review completed (target: >40%)
- Week 2 evening check-in (target: >30%)

### Lagging indicator (the kill/continue test)

- Week 2 weekly review completed by 3 of 10 test users.
- Qualitative: at least 2 users say it changed a real decision (left work earlier, called family, took a rest day).

### Kill criteria

- Day 3 return below 30%
- Users describe it as "another task app"
- Notifications feel annoying within first week
- Brother stops using it by week 2

---

## 8. Tech Stack

| Layer | Choice | Reason |
|---|---|---|
| Framework | Next.js 15 (App Router) | Portfolio relevance, easy Vercel deploy |
| Language | TypeScript | Quality, Codex/Claude both work well with it |
| Styling | Tailwind + shadcn/ui | Fast, consistent, mobile-friendly |
| Charts | Recharts | One small chart only |
| Forms | React Hook Form + Zod | Minimal forms but worth doing right |
| Persistence | Dexie (IndexedDB) | Local-first, no backend in MVP1 |
| Notifications | Web Push API + service worker | Free, works on mobile web |
| AI | Claude Haiku via Next.js API route | One call per user per week |
| Hosting | Vercel free tier | $0 to start |
| Domain | Optional, ~$12/year | Skip until launch |

### Cost ceiling for MVP1

- Infra: $0
- AI: under $5/month total for 10 test users (Haiku is cheap, one call/user/week)
- Domain: optional
- Total monthly: under $10

### Cloud sync (post-MVP1 only)

Supabase Auth + Postgres + Row Level Security. Not built until MVP1 retention is proven.

---

## 9. Data Model

Local-first, single user, no auth.

```text
settings
  evening_notification_time
  sunday_notification_time
  onboarded_at

life_areas
  id
  name
  color
  display_order
  active

weekly_intentions
  id
  week_start         // ISO Sunday date
  protect_text       // "What's one thing to protect this week?"
  reviewed_at        // null until Sunday review completed
  protected_yes_no   // null, true, or false
  next_week_protect  // text input from Sunday → becomes next week's protect_text

daily_entries
  id
  date               // YYYY-MM-DD, one per day
  life_area_ids      // ordered array, 1-3
  glad_about         // optional string
  for_tomorrow       // optional string
  closed_at          // timestamp

weekly_summaries
  id
  week_start
  ai_summary_text    // generated Sunday, cached
  ai_summary_generated_at
```

That's the whole schema. No badges, no scores, no streak counts, no mood, no energy.

---

## 10. Privacy

- Local-first. All data in IndexedDB.
- AI summary call sends only the week's entries (domain IDs + short text fields) to the Claude API. No name, no email, no PII.
- Clear copy on the Sunday screen: "Your week's notes are sent to Claude once, only to write this summary. Nothing is stored on our side."
- Export to JSON. Delete all data. Both visible in settings.
- No analytics in MVP1. Not even Plausible. Add later only if retention warrants it.

---

## 11. Build Plan (6-week target)

| Week | Focus | Claude (Code + chat) | Codex |
|---|---|---|---|
| 0 | Manual validation | Helps craft daily question + Sunday summary prompt | — |
| 1 | Scaffold + data model | Component architecture, domain picker UX, design tokens | Next.js + TS + Tailwind + shadcn + Dexie scaffold, schema |
| 2 | Daily ritual | The three-tap component, animations, tone, copy | Persistence layer, IndexedDB tests, notification scheduling |
| 3 | Sunday ritual | Story-style weekly view, layout, copy | Recharts integration, weekly data aggregation, summary cache |
| 4 | AI + polish | API route for Haiku summary, prompt engineering, all UX copy | Mobile sweep, Lighthouse, accessibility, Vercel deploy |
| 5-6 | Real users (5-10) | Iterate copy and timing based on feedback | Bug fixes only, no new features |

### Week 0 manual validation (do this first, before scaffolding)

- Google Form: the three-tap daily question, sent at 6pm.
- Google Sheet: aggregates entries.
- You manually send each tester a Sunday summary (you write it; this rehearses the AI prompt).
- Run for 7 days with your brother + 3 others.
- Gate: if 3 of 4 want a week 2, build. If not, rethink the pitch before coding.

---

## 12. Claude vs Codex: Tighter Split

| Task type | Tool | Why |
|---|---|---|
| Architecture, ambiguous decisions, "should I do X or Y" | Claude Code | Better at pushing back, asking clarifying questions |
| Multi-file refactors, frontend components, anything where code quality matters | Claude Code | Stronger on coherent multi-file changes |
| Well-scoped repetitive tasks (CRUD, tests, boilerplate) | Codex | Cheaper, faster, async-friendly |
| Parallel tickets while doing something else | Codex | Better async/background model |
| UX copy, onboarding, tone, README | Claude (chat) | Voice and framing |
| AI summary prompt engineering | Claude (chat) | Better at nuanced instruction-following |
| CI, Vercel config, lint setup | Codex | Well-scoped infra |

Daily workflow: Claude Code as the driver, Codex CLI as the background worker. Don't burn Claude context on boilerplate.

---

## 13. AI Weekly Summary

One call per user per Sunday. Claude Haiku via API.

### What gets sent

```json
{
  "domains": ["work", "health", "friends", "rest"],
  "protected_intention": "rest",
  "domain_counts": {"work": 5, "health": 2, "friends": 1, "rest": 1, "family": 0},
  "glad_entries": ["finished the deck", "ran on Tuesday", "called mom"],
  "for_tomorrow_entries": [...]
}
```

No names, no dates, no PII.

### What comes back

2-3 sentences. Warm, observational. Mentions one thing that went well, one thing that slipped, one optional gentle observation. Never prescriptive.

### Sample target output

> "Work took most of the room this week, especially Wednesday and Thursday. Rest got two evenings, which matched what you wanted to protect. Calling your mom showed up in your glad list — worth noticing."

### Guardrails in the prompt

- Never tell the user what to do.
- Never use the word "should."
- Never reference numbers or percentages.
- Never compare to past weeks unless explicitly asked.
- Max 60 words.

The prompt itself is drafted separately; iterate on it during Week 4.

---

## 14. Positioning

### Short

> Close the day. See your week.

### Longer

> For ambitious people who can't stop working, Priority Drift is a 30-second evening ritual that helps you disconnect, notice where your attention went, and protect what matters most next week. Not a planner. An off-ramp.

### Anti-positioning (what we do not say)

- "Get more done."
- "Maximize productivity."
- "AI plans your week."
- "Never miss a habit."
- "Track everything."
- "Optimize your life."

### What we do say

- "Close the day."
- "An off-ramp, not a planner."
- "You've done enough for today."
- "Notice drift before it becomes regret."
- "Three taps. That's the whole thing."

---

## 15. Distribution

Priority order based on solo-founder ROI:

1. **Indie Hackers and Hacker News.** Best ROI. Write journey posts, not launch posts. Sustained presence beats one-time launches. Target: one post every 2 weeks during build, telling the story honestly.
2. **LinkedIn.** Build-in-public, one post a week. The "AI made the workday infinite" angle plays well with early-career professionals.
3. **Reddit.** r/productivity, r/getdisciplined, r/cscareerquestions. Only after you've been a contributor; never cold self-promo.
4. **Product Hunt.** Worth doing once as a vanity moment. Do not treat it as a growth channel.
5. **TikTok / Reels.** Skip unless you genuinely enjoy making video. The "Sunday reset" trend is owned by lifestyle creators, not software founders.
6. **Direct outreach.** Email 20 people in your network, one by one. The first 10 users come from your contacts list, not the algorithm.

### Channels to ignore

- Paid ads
- App Store SEO (you're a web app)
- "AI planner" SEO (saturated, wrong positioning anyway)
- Generic productivity newsletters

---

## 16. Business Model (Eventually)

Do not optimize for monetization in MVP1. Build usefulness, then ask.

Possible later pricing once retention is proven:

- Free forever: local-first version, no cloud, no AI summary (or 1 free AI summary/month).
- $29/year personal cloud sync + unlimited AI summaries.
- $49 lifetime early supporter.
- $19/year student plan.

Do not start at $20/month. The category has pricing fatigue. Sunsama at $20/month is the wrong reference point — closer to Bear or Things ($15-$30 one-time, or under $30/year) is the right reference.

---

## 17. Kill / Continue Criteria

### Continue if (after MVP1 + 2 weeks of real users)

- Brother uses it for 2+ weeks
- Day 3 return rate above 30%
- 3 of 10 users complete a second Sunday review
- At least 2 users report a real decision change
- Users describe the tone as "kind" or "honest," not "preachy"

### Pause and rethink if

- Day 3 return below 30%
- Users skip the evening ritual within first week
- Sunday AI summary feels generic or wrong
- Users compare it unfavorably to journaling
- Brother quietly stops using it

### Kill if

- After 4 weeks, week 2 review rate is below 10% across all test users
- Users say it created guilt instead of relief
- You stop using it yourself

---

## 18. What Comes After MVP1 (Iteration Roadmap)

Only build if MVP1 retention is real. In order:

1. **Iteration 1 — Retention polish.** Better Sunday AI summary, missed-day recovery copy, "season of life" presets (student crunch, new job, new parent).
2. **Iteration 2 — Cloud sync.** Supabase Auth + Postgres + RLS. Opt-in only. Enables cross-device.
3. **Iteration 3 — Reality check (optional Calendar read).** Optional Google Calendar read-only, AI labels events into domains, user confirms. Only added if users explicitly ask. Privacy-heavy; gate carefully.
4. **Iteration 4 — Relationship layer.** Inner circle, gentle relationship cadence reminders. No surveillance.
5. **Iteration 5 — Tiny social.** Small circles, private encouragement, shared weekly intentions. No leaderboards, no streaks.

What we will *never* build:
- Public leaderboards
- Streak shame
- Auto-scheduling
- Therapy-style claims
- Productivity competition
- Partner surveillance

---

## 19. Open Questions to Resolve During Build

- What does the "thread" look like visually if we keep it? (Probably a soft dotted line on the home screen showing consecutive days, with no count.)
- Should the Sunday summary be opt-in (require a tap) or auto-generated when the user opens the app on Sunday?
- Web push notifications on iOS Safari are unreliable. Acceptable for MVP1, but flag as a real limitation when sharing.
- What happens if a user misses Sunday? Show the summary on Monday with a soft "Your week is still here."
- Default evening notification time: 6pm assumes a standard workday. Make it adjustable in onboarding.

---

## 20. Decision Log

| Date | Decision | Reason |
|---|---|---|
| 2026-05-31 | Cut: mood/energy sliders, badges, tone picker, weekly planning flow with priorities/touchpoints/anchors | Reduce daily friction; differentiate on brevity |
| 2026-05-31 | Cut: drift score visible to user | Numbers create guilt; story-style weekly view replaces it |
| 2026-05-31 | Cut: AI calendar labeling from MVP1 | Privacy + complexity overhead too high for first version |
| 2026-05-31 | Add: AI weekly summary (one Haiku call/user/week) | Cheap, high-leverage, only AI where it belongs |
| 2026-05-31 | Lock: evening ritual as the daily moment | Solves the actual pain (can't disconnect); no competitor owns this |
| 2026-05-31 | Lock: 6-week build target, 5-10 test users, Day 3 return as the leading metric | Lagging weekly-plan metric was too slow to learn from |

Add new entries here as decisions are made or reversed during the build. This is how we keep the doc honest over time.
