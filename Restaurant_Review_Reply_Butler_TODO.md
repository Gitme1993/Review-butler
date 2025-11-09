# Restaurant Review Reply Butler — Lightweight TODO
_Generated on November 06, 2025_

Use this single checklist if you're solo and don't want individual GitHub issues. Work top-to-bottom.

## Phase 0 — Setup
- [ ] Supabase project created; URL & anon key stored; DB connectivity verified
- [ ] Next.js app on Vercel; env vars set; `/health` returns OK

## Phase 1 — MVP (Days 1–4)
- [ ] DB schema: `locations`, `reviews`, `drafts` (+ indexes)
- [ ] `/api/ingest` webhook: validate + insert review rows
- [ ] `/api/draft`: classify (sentiment/topics/risk) + generate reply + persist
- [ ] Inbox UI: list reviews, show drafts, actions (Generate, Edit, Copy), filters/search
- [ ] Settings UI: save `brand_json`, `rules_json`
- [ ] Cron: hourly auto-drafts; weekly email digest configured
- [ ] Guardrails: comp/refund policy, max length, profanity filter, tests

## Phase 2 — Pilotization (Days 5–7)
- [ ] Owner trial flow: email template + onboarding script; connect 2 pilots
- [ ] Prompt tuning: collect 5–10 example replies; iterate for tone; target ≥80% approvals

## Phase 3 — API Upgrade (Weeks 2–3)
- [ ] GBP OAuth + fetch last 50 reviews; store `source_review_id`
- [ ] GBP post replies; stamp `posted_at`; audit log
- [ ] Yelp ingest; assisted posting (copy + link)
- [ ] Auth + RLS; audit logging; per-location isolation

## SOP — Owner Onboarding
- [ ] Send intro + 14-day trial; request forwarding + examples + signature/policies
- [ ] Configure rules: auto-post 4–5★ ON; 1–3★ approval

## Sales Playbook
- [ ] Prospecting: target 4.0–4.5★, 300+ reviews, low response density
- [ ] Offer free “last month’s replies”; demo 3 drafts incl. a tough one
- [ ] Document objection handling (no passwords, guardrails, approvals)

## Risk Register
- [ ] Maintain no-API fallback path
- [ ] Tone mismatch loop with examples
- [ ] Defamation/sensitivity guardrails; move specifics offline
- [ ] Volume spikes: queue, rate-limit, email-only fallback; chaos test

## 90-Day Roadmap
- [ ] Snippets library (parking, gluten-free, patio, happy hour)
- [ ] Weekly topic insights
- [ ] Fix Play follow-ups and nudges
- [ ] Multi-location rollups & benchmarking
