# Visionary AI Assistant — Initial Production Readiness Audit

**Audit date:** 2026-12-13  
**Audited ref:** `main` at `8405cf4f70311113e371907f5148a7aacd8fd1c4`  
**Audit branch:** `audit/production-readiness-2026-12`  
**Scope:** Static source review through the connected GitHub repository. No production data, secrets, or deployment settings were changed.

## Executive summary

The repository contains a substantial React 18 + TypeScript + Vite application with Supabase Edge Functions, Supabase Auth integration, Clerk integration, an OIDC fallback layer, Stripe checkout/webhook functions, image-processing tools, and a separately mounted V2 feature area.

The highest-priority risks are payment endpoint trust boundaries and permissive database policies. The repository also contains an environment file tracked in Git, although the visible entries inspected are Vite client configuration/public Supabase values rather than confirmed service-role credentials. Treat all tracked environment files as a release hygiene issue and verify historical commits for any previously committed secrets.

**Important limitation:** the configured Supabase ref in `supabase/config.toml` is `easpmdyocsqvpkcrjuoo`. That ref was not present in the connected Supabase account's project list. No database inspection, live RLS verification, or migration was performed. The production URL was not accessible through the inspection browser, so deployment parity remains unverified.

## Confirmed findings

### CRITICAL — Stripe webhook can accept unsigned payloads

**File:** `supabase/functions/stripe-webhook/index.ts`

The webhook verifies the Stripe signature only when both `stripe-signature` and `STRIPE_WEBHOOK_SECRET` are present. Otherwise it parses the request body as JSON and proceeds.

**Impact:** if the function is reachable with missing signature configuration, a caller may be able to submit forged event payloads that reach subscription/plan update logic.

**Required remediation:**
- Fail closed when the signature header or webhook secret is missing.
- Always verify the raw request body using Stripe's signature verification.
- Return a generic 400 for invalid signatures.
- Add event-id idempotency using a durable event ledger with a unique constraint.
- Test checkout completion, subscription update, deletion, retries, and duplicate delivery.
- Confirm the webhook endpoint's Stripe configuration before production rollout.

### CRITICAL — Checkout endpoint trusts client-provided identity and payment inputs

**File:** `supabase/functions/create-checkout/index.ts`  
**Config:** `supabase/config.toml` sets `verify_jwt = false` for `create-checkout`.

The handler accepts `userId`, `email`, `priceId`, `amount`, `currency`, `productName`, metadata, success URL, and cancel URL from the request. It checks that a user ID and either a price or amount exist, but the inspected code does not authenticate the caller or verify that the supplied user ID belongs to the caller.

**Impact:** clients may be able to create checkout sessions associated with another user's identifier, choose unintended Stripe price IDs, or influence custom payment details and redirect URLs.

**Required remediation:**
- Authenticate the request server-side using a verified Supabase JWT or the established identity provider's verified token flow.
- Derive the user identity and email from the verified identity, never from request JSON.
- Use a server-side allowlist mapping public plan identifiers to configured Stripe Price IDs.
- Allowlist currencies, product types, and permitted one-off amounts.
- Construct success/cancel URLs from trusted application configuration.
- Validate metadata keys and values; do not allow client metadata to overwrite trusted identity fields.
- Keep Stripe secret keys server-side.
- Add authorization and negative tests for unauthenticated, cross-user, altered-price, and altered-amount requests.

### CRITICAL — permissive RLS policies on billing and usage tables

**File:** `supabase/migrations/20260604010957_dfd9451e-b716-4c8d-8ad3-6b664fba0f51.sql`

The migration grants `SELECT, INSERT, UPDATE, DELETE` on `public.user_plans` to `anon` and `authenticated`, and creates an `open_user_plans` policy with `USING (true)` and `WITH CHECK (true)`. It also grants anonymous/authenticated read and insert access to `usage_tracking` and defines permissive policies with unconditional predicates.

**Impact:** depending on the live grants, schema exposure, and deployed migration state, unauthenticated or arbitrary authenticated callers may read or alter subscription-plan rows and read/insert usage records. This can undermine billing entitlements and usage accounting.

**Required remediation:**
- Inspect the actual deployed schema, grants, RLS policies, and API exposure before remediation.
- Restrict user-facing reads to rows owned by the authenticated user.
- Remove anonymous write/read access to billing and usage data unless a documented use case requires it.
- Restrict plan writes to trusted server-side service operations.
- Use `TO authenticated` plus ownership predicates; do not rely on role checks alone.
- For UPDATE policies, include both `USING` and `WITH CHECK`.
- Verify every policy with cross-user and anonymous access tests.
- Apply a reviewed additive migration only after the correct Supabase project is confirmed.

### HIGH — hardcoded Clerk test publishable-key fallback

**File:** `src/config/clerk.ts`

When `VITE_CLERK_PUBLISHABLE_KEY` is missing, the application falls back to a hardcoded test publishable key. This makes the provider appear configured even when the deployment has no explicit Clerk configuration.

**Impact:** production may initialize against a test Clerk instance or enter a confusing authentication state.

**Required remediation:**
- Remove the implicit test-key fallback.
- Validate required public configuration at startup.
- Make provider selection explicit and environment-specific.
- Test configured and unconfigured Clerk, Supabase Auth, and OIDC paths.
- Do not migrate or merge user identities until a mapping and rollback plan is reviewed.

### HIGH — environment file tracked in repository

**File:** `.env`

The file is tracked in the repository even though `.gitignore` includes `.env` and `.env.*`. The inspected entries were Vite-prefixed Supabase URL/project/public key values; no service-role or Stripe secret was confirmed in the inspected content.

**Impact:** environment files are easy to expand with private values accidentally. Public client keys are not equivalent to server secrets, but tracked environment files increase secret exposure risk.

**Required remediation:**
- Keep only a sanitized `.env.example` in Git.
- Stop tracking real environment files in a reviewed change.
- Scan the full Git history and repository artifacts for secrets.
- Rotate any actual private credential found in history.
- Configure secrets in Vercel/Supabase secret stores, not frontend variables.

### MEDIUM — identity model spans multiple providers

**Files:** `src/providers/AuthProvider.tsx`, `src/main.tsx`, `src/config/clerk.ts`, `docs/auth-v2.md`

The frontend can select Clerk, OIDC, or Supabase Auth identities. The context exposes a unified user shape, but the inspected code does not demonstrate a complete canonical identity-linking strategy across providers.

**Impact:** provider-specific IDs may not correspond to the same database user, potentially causing authorization, ownership, and billing inconsistencies.

**Required remediation:**
- Define one canonical internal user identifier.
- Verify external identity tokens server-side.
- Link identities only through an explicit authenticated account-linking flow.
- Ensure every protected API maps the provider identity to the canonical user.
- Test switching providers, linking, unlinking, and duplicate email cases.

### MEDIUM — subscription plan fallback may grant an unintended tier

**File:** `supabase/functions/stripe-webhook/index.ts`

The inspected subscription handler maps an unrecognized Stripe Price ID to `pro`.

**Impact:** an unknown or misconfigured Price ID could be treated as a Pro subscription.

**Required remediation:**
- Fail closed for unknown Price IDs.
- Record the event for operator review without granting an entitlement.
- Verify product/price mappings against Stripe configuration.
- Add tests for unknown, inactive, and missing Price IDs.

## Architecture inventory (observed)

- Frontend: React 18, TypeScript, Vite 5, React Router 6.
- UI: Radix-based components, Tailwind CSS, MUI theme integration, Lucide icons, Sonner.
- Data fetching: TanStack React Query.
- Backend: Supabase JS client and Supabase Edge Functions.
- Authentication: Clerk, Supabase Auth, and optional OIDC adapters.
- Payments: Stripe Edge Functions for checkout and webhook handling.
- AI/image capabilities: large image workspace with local ONNX/WASM tooling and remote AI function integrations.
- V2: separately mounted at `/v2/*`; `tsconfig.app.json` excludes `src/features/v2`, so that area needs its own explicit typecheck/test validation.
- Tests: Vitest + jsdom configured in `vitest.config.ts`.
- Package manager evidence: `bun.lock` is present; package scripts include build, lint, and test.

## Verification status

| Check | Status | Notes |
|---|---|---|
| Repository source inspection | Completed, partial breadth | Key entrypoints, auth, billing, config, migration, and dependency files inspected |
| Production website smoke test | Not verified | URL was not accessible to the inspection browser |
| Supabase live schema/RLS | Blocked | Configured project ref not found in connected Supabase account |
| Stripe dashboard/configuration | Not available | No Stripe account connector/configuration inspected |
| Install/build/lint/test | Not run | GitHub source connector does not execute the project |
| Vercel deployment settings/logs | Not available | No Vercel project connection was available |
| Code changes | None | Audit-only branch; no application files changed |

## Prioritized remediation plan

1. **P0 — Payment integrity:** fail-closed Stripe webhook verification, authenticated checkout, server-side price allowlist, event idempotency.
2. **P0 — Billing data isolation:** inspect live RLS and grants; prepare additive ownership policies and server-only billing writes.
3. **P1 — Auth integrity:** remove implicit test-key fallback and define canonical user identity mapping.
4. **P1 — Secret hygiene:** scan Git history; keep sanitized environment examples only; rotate confirmed leaked private credentials.
5. **P1 — Build/test baseline:** run install, typecheck, lint, Vitest, production build, and edge-function tests in a trusted local/CI environment.
6. **P2 — AI provider reliability:** audit provider adapters, server-side key storage, capability checks, streaming, retries, and usage accounting.
7. **P2 — Product quality:** route-by-route UX/accessibility review, mobile tests, Lighthouse, and Core Web Vitals.
8. **P2 — Operations:** structured logs, alerting, dependency automation, CI security scanning, and rollback documentation.

## Required access to continue safely

The connected Supabase account currently lists no project matching the repository's configured ref `easpmdyocsqvpkcrjuoo`. Before any database inspection or migration, connect the correct Supabase organization/project or update the repository's project reference after verifying which project backs production.

No production deployment, database migration, billing change, or destructive repository operation was performed during this audit.
