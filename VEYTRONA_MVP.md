# Veytrona AI Academy: implementation brief

Date: 2026-12-02. Status: initial development proposal, not production release.

## Baseline and decisions
The existing static site lives in academy-cloudflare on academy-cloudflare-pages-20261018. Keep that branch and main unchanged until explicit release approval. Veytrona's independent visual concept starts at academy-cloudflare/veytrona/. Reuse the lead-router lesson, synthetic fixtures and case studies. Do not copy real client data into course content. A standalone repository and separate Cloudflare project are preferred for the long-term academy, subject to owner approval.

## Release 1: commercial minimum viable product
Audience: beginner AI users, creators, aspiring automation specialists. Proposed initial workshops: AI video creation, prompt engineering and TikTok/content strategy. Technical n8n pathway follows.
- Publish accurate course outcomes, instructor details, duration, dates, currency, fees and cancellation terms after owner confirms.
- Provide course-specific interest or registration form and enrollment confirmation. Verify existing Jotform forms, purposes, consent and privacy before linking commercial registrations.
- Start with hosted checkout when merchant eligibility, tax treatment, refund rules and supported payment methods are confirmed. Never capture card data on this site.
- Use an independently verified payment webhook and unique event IDs for idempotent fulfillment. Never grant access based on browser redirects.
- Use n8n for confirmation, reminders and manual support with retries, logs and human escalation.
- Publish privacy notice and business contact, with controller identity, processors, legal bases, retention and rights checked before personal data collection.
- Mobile usability, keyboard navigation, contrast, working links, honest availability labels. No unsupported income promises or testimonials.

## Release 2: learning platform
Proposed stack, not yet approved: React/TypeScript if migration is justified; Cloudflare hosting, Supabase Auth/PostgreSQL with RLS, Stripe hosted checkout, n8n. Evaluate Cloudflare-native alternatives before selecting.
Entities: courses, cohorts, lessons, users, enrollments, payment events, progress, consent records. Server-authorized entitlements, least-privilege RLS, verified webhook signatures, durable idempotency, admin role isolation and protected resources. Use sandbox credentials and synthetic test users. Support accessible lesson content and admin publishing. Avoid premature multi-tenant architecture.

## Release 3: AI-assisted learning
Optional course-grounded assistance, with citations, refusal outside published material, rate limits, privacy and spending caps. Do not make platform operations depend on temporary AgentRouter promotional credits.

## Coding agent contract
Use AgentRouter only via an officially supported coding client after checking current terms, model availability, expiry, usage and privacy. No keys, real student data or production credentials in prompts, source, logs or chat. Do not ask the agent to read unrelated files. Work only in a dedicated development checkout/branch, keep human approval for commands and edits, commit small reviewed changes, never deploy/merge automatically. Compare credit balance before and after each bounded task. Stop on errors or unexpectedly high consumption.

First task: review the Veytrona concept, existing source and test suite; implement only verified improvements to mobile UX and navigation, update regression tests, then report changed files, test output and unresolved issues. Do not introduce paid services or auth before scope is approved.

## Acceptance and release gates
1. Local regression suite passes; link checks include Veytrona landing and existing pages.
2. Preview rendered on desktop/mobile and tested manually; existing learning lab remains functional.
3. Form endpoints, privacy disclosures, course prices/dates and business contact confirmed before paid enrollment.
4. For payments/auth: test failure, duplicate webhook, unauthorized access, refunds and fulfillment before release.
5. Owner approves independent branding, repository, preview, scope and production deployment. Document rollback to prior deployment.

## Known gaps
Live Cloudflare production page and external forms not verified in this session. No checkout, auth, database, student portal or AI runtime implemented. Credit balance not independently verified. No paid course dates or prices supplied. Initial page uses a provisional visual system, not an approved logo.
