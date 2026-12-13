# Visionary AI — 30-Day Executable MVP Engineering Plan

**Planning window:** 13 December 2026 – 11 January 2027  
**Target public MVP launch:** 12 January 2027  
**Delivery owner:** Solo founder/developer  
**Repository:** `gamingopgamingop/visionary-ai-assistant`  
**Base branch:** `main`  
**Plan status:** Proposed execution baseline; not evidence that tasks are implemented or tested.

## 1. Mission and launch promise

Ship a secure, usable, monetizable first version of Visionary AI as one unified AI workspace. The MVP should prove one reliable user journey:

1. A user signs up and signs in.
2. The user can chat through a server-side model gateway with clear model availability and usage limits.
3. The user can use a small set of safe tools and one basic agent workflow.
4. A developer can create and use a scoped API key.
5. A user can buy a subscription or credit pack and receive the correct entitlement exactly once.
6. Usage, costs, errors and billing state are visible to the user/admin.

**Do not promise** a complete agent marketplace, unrestricted remote MCP execution, full A2A ecosystem, private model hosting, enterprise SSO/SLA, or unlimited usage in the first public release.

## 2. Repository facts observed on 13 December 2026

The following are confirmed from the default branch at the time this plan was prepared:

- Frontend stack: Vite, React 18, TypeScript, Tailwind/shadcn; package scripts include `dev`, `build`, `lint`, and Vitest `test`.
- Supabase JS and Supabase Edge Functions are present.
- Clerk packages are installed; auth/provider consolidation still needs an explicit decision.
- `src/pages/Pricing.tsx` contains Free, Lite, Starter, Plus, Pro, Studio and Enterprise tiers, plus lifetime and team/agency offers.
- `src/pages/Donations.tsx` contains one-off tips and recurring supporter tiers.
- `supabase/functions/create-checkout/index.ts` accepts client-supplied identity, amounts, product labels, metadata and redirect URLs. Treat this as a release blocker until server-side authorization and catalog validation are implemented.
- `supabase/functions/stripe-webhook/index.ts` falls back to parsing unverified JSON if the signature or secret is absent; unknown subscription price IDs currently map to Pro; one-off credit/donation fulfillment is not implemented as a wallet/entitlement transaction. Treat these as release blockers.
- `supabase/config.toml` sets `verify_jwt = false` for checkout and webhook. Webhook signature verification must be mandatory; checkout must authenticate the caller inside the function.
- `docs/NEW_ARCHITECTURE_DEPENDENCIES.md` describes feature-flagged architecture areas including auth, connector engine, API keys, audit, AI gateway, quota, RBAC, observability and jobs. Confirm actual code coverage before relying on this document.
- An existing draft security-audit PR #1 exists on `audit/production-readiness-2026-12`. Review and reconcile it; do not assume it is merged.

These are repository observations, not proof of live exploitability or successful production configuration. No production deployment, database mutation, live payment, or end-to-end test was performed while preparing this plan.

## 3. Release scope

### P0 — required for public launch

- One canonical authentication identity and server-side authorization.
- Server-side model gateway; provider secrets never reach browser bundles.
- Usage ledger, daily quotas, request limits and per-user cost controls.
- Minimal assistant chat with conversation persistence.
- Small, allowlisted tool set; no arbitrary shell/browser/file-system execution.
- API key creation, hashed-at-rest storage, scopes, expiry/revocation and rate limits.
- Server-owned product catalog and entitlement mapping.
- Mandatory Stripe webhook signature verification and idempotent event processing.
- Correct subscription, lifetime and credit fulfillment; explicit refund/cancellation behavior.
- RLS review for every table used by user-facing features.
- Error monitoring, audit events, backup/restore plan and admin support workflow.
- Terms, privacy, acceptable-use, refund/cancellation and support contact pages.

### P1 — limited beta / launch preview if P0 is stable

- One first-party MCP integration, read-only or narrowly scoped.
- One deterministic agent workflow with bounded steps, timeout and approval gates.
- Basic API docs, usage dashboard and API examples.
- Basic store/add-on catalogue with only products whose fulfillment is complete.
- Donations as a separate product type with no accidental plan upgrades.

### P2 — explicitly post-launch

- Remote MCP server marketplace and third-party publishing.
- A2A agent discovery/remote task execution and paid agent marketplace.
- Multi-agent orchestration, arbitrary workflows and background job marketplace.
- Enterprise SSO/SLA, private deployment, custom model hosting.
- Affiliate payouts, complex revenue sharing, public app-store reviews.

**MCP/A2A launch rule:** expose protocol support only after authentication, endpoint allowlisting, capability permissions, execution budgets, timeout/cancellation, audit logs and abuse controls are tested. For the MVP, an internal MCP client and a mocked/local A2A contract test are safer than an open public network.

## 4. Thirty-day work plan

Each task is ordered by dependency. A day is a target, not a promise; do not skip acceptance criteria to preserve the calendar.

| Day | Workstream | Implementation tasks | Acceptance / evidence |
|---|---|---|---|
| 1 | Baseline | Review PR #1; inventory routes, auth providers, Edge Functions, migrations, env names, tests and deployment owners. | Written architecture map; confirmed production project; no secrets copied into docs. |
| 2 | Security baseline | Define canonical auth subject; threat model checkout, webhook, model gateway, API keys, connectors and RLS. | Threat model and trust-boundary diagram reviewed. |
| 3 | Test baseline | Run install, lint, test and production build in trusted local environment; record failures before changes. | Baseline logs and reproducible commands. |
| 4 | Identity | Choose one canonical identity strategy; document migration/linking behavior for existing users. | Sign-in, sign-out, session expiry and cross-provider identity tests pass. |
| 5 | Authorization | Audit RLS policies and Edge Function authorization; add tests for cross-user reads/writes. | User A cannot read/change User B data; service role only server-side. |
| 6 | Checkout hardening | Replace client-trusted amount/product/user/redirect fields with server-owned catalog IDs and authenticated user identity. | Tampered user ID, price, amount, currency and redirect tests are rejected. |
| 7 | Webhook hardening | Require signature and secret; add event-id idempotency; reject unknown prices/types; verify payment status. | Missing/invalid signature rejected; replay does not double-grant. |
| 8 | Entitlements | Define canonical plan/feature/credit entitlement model and server-side resolver. | Table-driven tests cover every catalog product and unknown product. |
| 9 | Fulfillment | Implement subscription lifecycle, lifetime, credit packs, donation and supporter perks as distinct types. | Test checkout completion, renewal, cancellation, refund and duplicate events. |
| 10 | Quotas | Add atomic usage accounting, daily reset semantics, model/task cost ceilings and concurrency controls. | Parallel requests cannot overspend quotas; denied requests do not call provider. |
| 11 | Model gateway | Build server-side provider adapter and allowlisted model registry; keep provider keys in Edge Function secrets. | Provider failure, timeout, retry and invalid model tests pass. |
| 12 | Chat persistence | Connect assistant UI to gateway; persist conversations/messages with ownership checks. | User can create, reload and delete own conversations only. |
| 13 | File workflow | Add safe file validation, size/type limits, private storage and explicit retention rules. | Unauthorized file access denied; oversized/unsupported files rejected. |
| 14 | API keys | Generate high-entropy keys; show once; store only hashes; add scopes, expiry, last-used and revoke. | Revoked/expired/wrong-scope keys fail; raw key is not retrievable. |
| 15 | API metering | Add per-key rate limits, usage ledger, request IDs and API usage display. | Usage reconciles against requests; rate limit returns documented response. |
| 16 | Tool execution | Implement allowlisted internal tools with schemas, permission checks and bounded execution. | No arbitrary command execution; tool calls are audited and time-limited. |
| 17 | Agent MVP | Implement one deterministic single-agent workflow with step cap, timeout, budget and user approval for sensitive actions. | Loop/timeout/budget exhaustion stops safely; steps are inspectable. |
| 18 | MCP foundation | Add internal MCP client/server contract for one safe integration; explicit tool allowlist and per-user authorization. | Unauthorized tool access blocked; inputs/outputs validated and audited. |
| 19 | A2A boundary | Add protocol adapter/interface and local mocked Agent Card/task lifecycle tests only. | Identity, capability, timeout and task-state contract tests pass; no open public federation. |
| 20 | Store foundation | Define product/add-on catalog, owner, price, fulfillment handler, entitlement and refund behavior. | No item can be published without a tested fulfillment handler. |
| 21 | Dashboard | Show plan, quota, credit balance, API keys, usage and recent billing events. | Values come from server state, not optimistic client-only assumptions. |
| 22 | Admin/support | Add minimal role-protected support view and audit lookup; avoid broad user impersonation. | Non-admin cannot access; every admin action is logged. |
| 23 | Observability | Add structured logs, request correlation, error alerts and provider-cost metrics. | A request can be traced across frontend, function and provider without logging secrets. |
| 24 | Security QA | Test auth bypass, IDOR, RLS, webhook replay, checkout tampering, API key abuse, prompt injection and connector SSRF. | No unresolved critical/high release blockers. |
| 25 | Functional QA | Test signup-to-chat, quota exhaustion, upgrade, credit purchase, cancellation and refund in Stripe test mode. | End-to-end test evidence attached to release checklist. |
| 26 | Performance/accessibility | Test mobile layout, slow network, provider timeout, concurrent usage and basic accessibility. | Core flows usable on mobile; latency/error budgets documented. |
| 27 | Docs/legal | Publish onboarding, API quickstart, pricing limits, privacy, terms, refund policy and support channel. | Docs match actual shipped behavior and prices. |
| 28 | Closed beta | Invite 10–20 testers; monitor failures, cost/user, activation and support tickets. | No unresolved P0; top beta issues triaged. |
| 29 | Release candidate | Freeze features; deploy staging; run smoke tests, backup check and rollback rehearsal. | Release candidate signed off; rollback steps verified. |
| 30 | Launch gate | Review go/no-go checklist; publish only if all P0 checks pass. | Tagged release, changelog, status page/incident contact and launch announcement. |

## 5. Suggested ownership by repository area

Use existing modules where they are already sound. These are candidate locations, not instructions to overwrite or move files.

| Area | Existing / candidate location | Work |
|---|---|---|
| Pricing UI | `src/pages/Pricing.tsx` | Keep presentation; send catalog product identifiers only. |
| Donations UI | `src/pages/Donations.tsx` | Keep donation type distinct from plan and credit products. |
| Auth | `src/providers/`, `src/config/clerk.ts` | Consolidate identity and remove unsafe fallback configuration. |
| Supabase client | `src/integrations/supabase/client.ts` | Browser-safe public config only. |
| Checkout | `supabase/functions/create-checkout/index.ts` | Authenticate caller; server-side catalog; trusted URLs. |
| Webhook | `supabase/functions/stripe-webhook/index.ts` | Mandatory signature, idempotency, strict event/product handling. |
| Edge Function config | `supabase/config.toml` | Verify each function's auth model; webhook remains signature-authenticated. |
| Database | `supabase/migrations/` | Additive migrations only; RLS, ledger, idempotency and entitlements. |
| Architecture docs | `docs/` | Add ADRs, API contracts, threat model and runbooks. |

Do not introduce a second entitlement or billing implementation if a reliable existing one is found during inventory. Reconcile the current schema before adding migrations.

## 6. Data model contracts to settle before implementation

Minimum logical entities (reuse existing tables if they already satisfy the contract):

- `products`: immutable product key, type, active status, server-side Stripe price mapping.
- `entitlements`: user, entitlement key, value/limit, source product, effective interval.
- `usage_ledger`: user, key, feature, model, units, estimated cost, request ID, timestamp.
- `credit_wallets` / `credit_ledger`: balance derived from idempotent ledger entries; no direct client balance writes.
- `stripe_events`: unique Stripe event ID, processing status, result/error and timestamps.
- `api_keys`: key hash, prefix, owner, scopes, expiry, revoked timestamp, last-used timestamp.
- `audit_events`: actor, action, resource, outcome, request ID and safe metadata.
- `agent_tasks`: owner, agent, state, budget, deadline, approval state and result reference.

Every user-owned table needs explicit RLS policies and cross-user isolation tests. Financial and usage ledgers should be append-only from application roles wherever practical.

## 7. Non-negotiable release gates

A public paid launch is **NO-GO** if any of these are false:

- [ ] Checkout derives user identity from a verified session, never a client-supplied user ID.
- [ ] Product, currency, amount, billing mode and redirect destinations are server-controlled.
- [ ] Webhook rejects missing/invalid signatures and handles duplicate event delivery idempotently.
- [ ] Unknown Stripe price/product never grants Pro or any other entitlement.
- [ ] Credits and supporter benefits are actually fulfilled, reversible where appropriate and auditable.
- [ ] RLS and authorization tests demonstrate cross-user isolation.
- [ ] Provider credentials and service-role secrets are never exposed to browser code or logs.
- [ ] Free and paid usage have hard limits and cost ceilings.
- [ ] API keys are hashed, scoped, rate-limited and revocable.
- [ ] Critical/high security findings are resolved or explicitly block launch.
- [ ] Backup and rollback procedures are tested.
- [ ] Pricing, terms, privacy and refund language match the actual product.

## 8. Launch metrics and operational guardrails

Track daily:

- Signups, activated users and day-1/day-7 retention.
- First successful AI response and time-to-first-value.
- Free-to-paid conversion and paid plan distribution.
- Revenue by product type; refunds, failed payments and chargebacks.
- Provider spend per user, per model and per feature.
- Gross margin by plan; quota exhaustion and abuse rate.
- API request volume, latency, error rate and rate-limit denials.
- MCP/agent task success, failure, timeout and approval rates.

Initial safety controls:

- Default free plan: retain the currently advertised 10 generations/day only after verifying a generation is a meaningful, cost-bounded unit.
- Apply token/output limits per model and task; a generation count alone is not a cost control.
- Set a global daily provider-spend kill switch and per-user budgets.
- Do not advertise “unlimited” unless the service has enforceable fair-use limits and cost protection.
- Keep expensive image/video/voice tasks outside the free allowance or require explicit credits.
- Alert before provider spend exceeds the founder's approved cash limit.

## 9. Schedule reality and fallback

Thirty calendar days is aggressive for one developer. If capacity is constrained, cut scope in this order:

1. Defer public A2A and third-party MCP marketplace.
2. Defer public store publishing and revenue sharing.
3. Defer advanced agents, voice/video and enterprise features.
4. Keep the reliable assistant, secure billing, quotas, basic API keys and one safe tool integration.

If payment security, identity isolation or cost controls are not complete by Day 25, launch a free/private beta instead of accepting real payments. Do not trade security for the date.

## 10. Working agreement

- Preserve existing behavior unless a documented change is necessary.
- Prefer additive migrations, new modules and feature flags.
- Never delete, rename or move existing files as part of this plan without explicit approval.
- Do not overwrite user data, production configuration or secrets.
- Work on feature branches and use pull requests.
- Run and record lint, tests and production build after each meaningful slice.
- Never claim a feature is complete without implementation evidence and acceptance-test results.
- Do not deploy, migrate production data or enable live billing without explicit release approval.

## 11. First execution session

Start with Day 1–3 only:

1. Review and reconcile draft PR #1.
2. Inventory the actual auth providers, route map, database schema/migrations, all Edge Functions and feature flags.
3. Establish local baseline results for `npm ci`, `npm run lint`, `npm test` and `npm run build`.
4. Produce a short architecture decision record for identity, billing catalog and entitlement source of truth.

**Definition of first-session completion:** a verified system map, baseline test report, prioritized P0 issue list and no production changes.
