# Priority Drift

## Status

`Planning`

## Summary

Priority Drift is a privacy-first life-balance tracker that helps users notice when their actual week drifts away from their stated priorities.

It is designed for ambitious students and young professionals who feel constantly behind and are unintentionally sacrificing health, relationships, rest, and meaning to keep up.

> Close the day. See your week.
>
> Not a planner. Not a tracker. An off-ramp.

## Problem

Most productivity apps help users do more. Priority Drift explores a different question:

> Is your actual week matching the life you say you want?

The app helps users close the workday, capture where their attention actually went, and review the week gently without guilt.

## MVP1 Goal

Prove the core loop:

1. User sets one thing they want to protect this week.
2. User completes a 30-second evening close ritual.
3. App aggregates where attention went during the week.
4. Sunday review tells the week as a short story.
5. User chooses one thing to protect next week.

The most important MVP1 metric is:

> Percentage of users who complete a second Sunday review.

## MVP Scope

- Onboarding under 3 minutes.
- Life domain setup.
- One weekly protection intention.
- Daily close ritual with three prompts.
- Sunday story review.
- Simple weekly attention visual.
- Optional weekly AI reflection.
- Local-first data storage.
- Export/import JSON.
- Delete-all-data control.

## Out Of Scope For MVP

- Full calendar sync.
- AI coach/chatbot.
- Native mobile app.
- Social network.
- Wearable integrations.
- Complex task management.
- Mood or energy tracking.
- Visible drift score.
- Badges, leaderboards, or streak shame.
- Therapy or mental-health claims.

## Tech Stack

Planned MVP:

- Next.js.
- TypeScript.
- Tailwind CSS.
- shadcn/ui.
- Recharts.
- React Hook Form + Zod.
- Dexie / IndexedDB.
- Vercel.

Later:

- Supabase Auth.
- Supabase Postgres.
- Row Level Security.

## Roadmap

- [ ] Product definition.
- [ ] App shell.
- [ ] Local-first data model.
- [ ] Onboarding domain picker.
- [ ] Daily close ritual.
- [ ] Weekly aggregation.
- [ ] Sunday story review.
- [ ] Optional AI weekly summary.
- [ ] Export/import/delete data.
- [ ] User test with 5-10 people.

## Canonical Spec

The locked MVP1 source of truth lives in [docs/source-of-truth.md](./docs/source-of-truth.md).

## LinkedIn Story

This project explores how to build a reflective productivity app without turning self-improvement into guilt.

Core design challenge:

> Make behavioral drift visible without turning self-reflection into surveillance.
