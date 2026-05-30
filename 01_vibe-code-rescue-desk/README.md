# Vibe Code Rescue Desk

## Status

`Planning`

## Summary

A launch-readiness review system for apps built with AI tools like Lovable, Bolt, Replit, Cursor, Claude Code, and v0.

The project helps non-technical founders answer one question:

> Is this AI-built app actually safe to launch?

## Problem

AI-built apps can look finished while hiding production blockers: weak auth, missing database rules, exposed API keys, broken Stripe webhooks, mock data, bad deployment config, no logging, and no rollback plan.

## MVP1

MVP1 is a manual productized service supported by lightweight tooling:

- Landing page.
- Intake form.
- Paid launch-review offer.
- Manual review checklist.
- Plain-English report template.
- Public launch-readiness checklist repo.

## Planned Tools

- `ai-app-launch-checklist`: repo scanner and checklist CLI.
- `supabase-rls-auditor`: checks for risky RLS/policy gaps.
- `stripe-webhook-safety-checker`: checks common Stripe launch issues.
- `launch-readiness-report-generator`: turns findings into a polished report.

## MVP1 Success Criteria

- 5 paid launch reviews in 30 days.
- 2 customers ask for a paid rescue/fix package.
- Review time under 3 hours by the fifth review.
- At least 2 testimonials or anonymized case studies.

## Roadmap

- [ ] Landing page.
- [ ] Intake form.
- [ ] Report template.
- [ ] Public checklist.
- [ ] First manual review.
- [ ] CLI scanner prototype.
- [ ] Sample anonymized report.

## LinkedIn Story

This project documents the process of turning a common AI-era problem into a productized technical service: helping founders move from working demo to safer launch.

