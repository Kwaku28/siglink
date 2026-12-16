# Agent instructions — Campus Connectivity Mobile App

**Version:** 1.0 · Companion to mobile PRD v1.1  
**Scope:** React Native / Expo customer application for Android and iOS, plus the supporting Supabase integration and approved development migrations.  
**Initial market:** University students in Ghana; pilot around KNUST. Final branding remains undecided.

## 1. Sources of truth and scope

- Read the entire `prd.md` (v1.1; may be named `prd_v1.1.md`) and `pilot-config.json` before implementing a feature. Read applicable nested repository instructions, existing code, package scripts, schemas, migrations and tests.
- The PRD defines product behaviour and acceptance criteria. The JSON defines provisional numeric seed/test values. These instructions define engineering and delivery practices. Explicit founder decisions supersede earlier assumptions; do not silently resolve contradictions or change product policy. Record conflicts and request a decision when necessary.
- The founder has supplied existing `.env` files with real Supabase credentials. Prefer the existing authorised Supabase integration over a fully mocked backend. Use real auth and database-backed features in an approved development environment; mock only unavailable dependencies or isolated test scenarios. This supersedes the mock-first default in PRD sections 7 and 9 for available, approved Supabase services.
- Do not build admin or hostel portals, gateway firmware, routing/failover algorithms, RADIUS infrastructure, carrier switching, eSIM or predictive AI as part of the mobile MVP. Integrate through typed interfaces. Any supporting server-side function or migration must be narrowly scoped to the mobile app's approved needs.
- Treat all plan values, offers, support targets and site fixtures as pilot assumptions, not verified commercial terms or active partnerships. Keep the name/logo configurable.

## 2. Agent workflow

1. Inspect before editing: repository layout, package manager and lockfile, Expo SDK, existing navigation, dependencies, auth setup, database migrations, environment variable names (not values) and current git changes.
2. Create or maintain `docs/implementation-plan.md` and `docs/requirements-traceability.md` (or existing equivalents). Map tasks to FR001–FR048, NFR001–NFR012 and AC001–AC024. Identify missing contracts, prerequisites and risk before implementation.
3. Follow PRD P0-A → P0-B → P0-C → P0-D → P1. Make small coherent changes with a working app at each milestone. Build shared infrastructure before duplicating feature code.
4. Preserve unrelated changes and established conventions. Do not rewrite the project, replace the package manager, upgrade major dependencies, create external resources or alter production services without approval. Do not commit, push or deploy unless requested.
5. For each task, implement success and relevant failure states, write tests, run the available checks, update traceability and document remaining blockers. Do not claim a check passed unless it ran successfully.
6. Report concise completion notes: requirements addressed, files changed, commands and results, demo versus live behaviour, risks and next task. Continue independently on reversible in-scope work; stop for destructive actions, secrets, production changes or unresolved product/security decisions.

## 3. Stack and dependency discipline

- Use Expo, React Native, Expo Router, strict TypeScript and Supabase Auth/PostgreSQL. Preserve the installed SDK and existing working libraries unless a change is justified. Use one package manager and commit its lockfile when committing is authorised.
- Prefer SDK-compatible Expo modules and existing UI components. Check official documentation for the installed version before adding native dependencies or assuming an API exists. Use the compatible Expo install workflow for Expo/native packages; document required config plugins, permissions and development builds. Do not assume Expo Go supports a native capability.
- Prefer a single server-state/cache solution (existing equivalent or TanStack Query if none exists). Keep local UI state local. Use a lightweight shared store only when necessary; do not duplicate query data in global state. Use the existing validation/form approach (Zod and React Hook Form are reasonable defaults if needed).
- Avoid duplicate dependencies, unnecessary abstractions, deprecated APIs, experimental features without justification and unrelated upgrades. Keep platform-specific differences behind adapters or platform files.

## 4. Architecture and code organisation

Adapt this structure to the existing repository; do not create parallel directory systems.

```text
app/                         # or src/app/ if already configured; Expo Router
  (auth)/                    # welcome, phone, OTP
  (tabs)/                    # home, connect, usage, account
  plans/                     # catalogue, checkout, payment result
  devices/                   # list, pairing, revocation
  rewards/                   # referral and loyalty
  support/                   # FAQ, tickets
  settings/                  # profile, privacy, preferences
src/
  components/                # accessible shared UI primitives
  features/                  # feature screens, hooks, schemas, local components
  domain/                    # shared domain models, policies, state transitions
  services/                  # typed ports and live/mock adapters
  config/                    # env, tokens, feature flags, config validation
  lib/                       # formatting, storage, query/client utilities
  mocks/                     # deterministic test/demo fixtures
supabase/
  migrations/                # reviewed, version-controlled SQL
  functions/                 # approved trusted endpoints, if required
  seed.sql                   # development-only seed, if applicable
docs/                        # setup, traceability, integration contracts
```

- Route files should handle routing, screen composition and parameter validation. Business logic belongs in domain modules or trusted services; UI must not directly perform privileged mutations.
- Keep dependency direction predictable: routes/features → domain and service interfaces → adapters. Domain logic should not depend on React, navigation or Supabase SDK details. Inject dependencies or select adapters at composition boundaries, not throughout screens.
- Prefer feature-local modules until genuinely reusable. Extract components/hooks for clear reuse or complexity, not arbitrary line counts. Avoid circular imports, global singletons with customer-specific state, and barrel files that introduce cycles.
- Name files consistently with existing conventions; use PascalCase components/types, camelCase functions/variables, `use...` hooks, and stable descriptive names. Keep DB snake_case mapping in adapters where needed.

## 5. TypeScript and implementation quality

- Enable strict type checking; do not suppress errors with `any`, blanket `@ts-ignore`, unsafe assertions or disabled lint rules. Use `unknown` at untrusted boundaries, validate and narrow it. Justify exceptional assertions locally.
- Generate or maintain typed Supabase database definitions from the approved schema. Map database rows to domain types. Validate route params, JSON configuration, QR/deep-link payloads and API responses at boundaries.
- Model distinct auth, entitlement, order, activation, access and device states using discriminated unions or equivalent explicit types. Exhaustively handle transitions; do not reduce pending/unknown/failure to a boolean.
- Prefer pure functions for formatting, state transitions and policy calculations; keep side effects in services/hooks. Avoid mutating shared state. Cancel obsolete requests/subscriptions on unmount or account changes and prevent stale results overwriting newer state.
- Use actionable typed errors (`code`, safe message, retryable, optional correlation ID). Never expose raw database/provider errors, stack traces or secrets to users. Comments should explain non-obvious decisions and constraints, not restate code.

## 6. Supabase, authentication and database safety

### Environment and credentials

- Reuse existing `.env` variable names and client setup. Never ask the user to paste credentials into chat, print values, expose them in screenshots/logs or commit them. Keep `.env.example` placeholder-only; ensure real env files and secrets are ignored. If a secret is already tracked, report it without reproducing it and recommend rotation.
- Only the project URL and client publishable/legacy anon key belong in public Expo configuration (e.g. `EXPO_PUBLIC_SUPABASE_URL`, `EXPO_PUBLIC_SUPABASE_PUBLISHABLE_KEY`, or existing anon-key equivalent). Public Expo variables are bundled into the app; never include secret/service-role keys, database passwords, webhook signing secrets or payment-provider secrets.
- A working client key is not database-admin authority. Determine whether the linked project is development/staging/production before writes, seeding, migration application, SMS or live integration tests. If unknown, treat it as production: prepare local code/migrations and request approval for remote changes. Never reset, truncate, drop or overwrite existing remote data. Do not bypass RLS or obtain elevated credentials merely to unblock a UI feature.

### Database and authorisation

- Inspect existing schema and migrations before proposing tables. Reconcile with PRD service contracts rather than creating duplicate entities. Use additive, reviewed migrations, foreign keys, NOT NULL/check constraints, unique keys and indexes appropriate to actual query patterns. Document migration/rollback or forward-fix strategy and data impact.
- Enable RLS on every exposed customer-data table and use explicit operation-specific policies with ownership checks tied to `auth.uid()`. Restrict grants, functions and storage objects as well as rows. Public catalogue reads may be permitted intentionally; sensitive records must be isolated by account. Verify policies with two distinct test users plus unauthenticated access. UI route guards are not security boundaries.
- Keep entitlements, payment verification, trial eligibility, balance grants, device limits, referrals and redemption server-authoritative. Use approved database RPC/Edge Functions or backend endpoints for atomic and idempotent privileged operations; never let customers directly update balances, prices, rewards, verified payment status or ownership. If using security-definer functions, minimise privileges, fix search path and explicitly restrict execution. Verify caller identity and permission on every sensitive operation.
- Use parameterised queries, scoped selects, pagination and bounded reads. Do not fetch entire tables or use unrestricted subscriptions. Store files in private buckets with access policies and validated size/type; issue limited-lifetime access URLs only when needed.
- Seed only an approved development/test environment from `pilot-config.json`, using stable IDs, versioned catalogue records and repeatable seeds. Do not silently overwrite an existing catalogue or purchased terms. Keep synthetic usage and site fixtures separate from live operational data.

### Authentication

- Use real Supabase phone OTP once approved SMS configuration is available. Normalise Ghana numbers to E.164 with +233 default. Real OTP verification, rate limiting and sessions are provider/backend controlled; client cooldown is only a UX aid. Never implement a universal OTP, login bypass or mock success in live mode. `123456` is permitted only in isolated demo/test adapters.
- Use an SDK-compatible secure OS storage approach for session credentials; handle storage limits and token refresh correctly for the installed versions. Keep tokens out of ordinary caches, logs and analytics. Restore the session before rendering protected screens; handle expired/revoked sessions and OTP recovery. Clear private cache, subscriptions, pending in-memory work and session data on logout/account switch. Reconcile unresolved orders securely for the correct user on next sign-in.
- Do not send real SMS as part of automated tests. Use approved test accounts and provider test mechanisms. If SMS is unavailable, report the blocker rather than weakening authentication.

## 7. Configurable business rules and transaction integrity

- Read catalogue and policy from approved Supabase/backend responses in integrated mode. The JSON file is the initial seed/test baseline, not a production fallback. Validate configuration, keep stable product IDs and versioned terms. Store purchased terms/effective dates independently of later catalogue changes.
- Store GHS as integer pesewas; use decimal bytes (1 GB = 1,000,000,000 bytes). Round only for display. Use server timestamps in UTC and render in Africa/Accra; use server effective dates rather than trusting the phone clock for entitlement. Support an injected clock in deterministic tests.
- Implement the PRD's 30-day cycles, plan caps and device limits, single scheduled renewal, quota exhaustion, top-up eligibility, boost expiry, rollover ordering and caps, trial exclusion, referral/loyalty rules and notification thresholds. Do not introduce auto-renewal, proration, overage billing or unlimited access unless the PRD changes. Keep business policy out of components and do not duplicate numeric literals from the JSON.
- Payment workflow: server quote → user confirmation → stable order/idempotency reference → provider initiation → authoritative status verification → entitlement refresh. Display changed/expired quotes for renewed confirmation. Never trust a redirect, client callback, local timer or success animation as evidence of payment.
- Keep payment state separate from entitlement activation. An interrupted or timed-out payment remains unresolved until reconciled. Prevent duplicate submissions; persist minimal account-scoped order references securely and resume status checks on app foreground. Do not blindly retry mutations; use server idempotency and explicit recovery. A confirmed payment with delayed activation must never prompt a second payment.
- Use approved MoMo sandbox/test integration only until production provider and verification contracts are available. Never collect a MoMo PIN/provider OTP. Verify webhook authenticity, order, amount, currency and provider reference in trusted code before granting access; handle replay and duplicate delivery atomically. No real charges without approval.

## 8. Connectivity, device identity and integration boundaries

- Implement separate typed adapters for auth/account, catalogue/entitlements, orders/payments, hotspot access, device pairing, usage/diagnostics, rewards, support/notifications. Follow PRD section 7; the listed methods are logical contracts, not invented live API URLs.
- Support explicit demo/test/integrated environments. Integrated mode can use real Supabase alongside explicitly simulated network or payment-sandbox adapters. Clearly label each simulated capability and exclude synthetic entitlements or rewards from real accounts/data paths. Production/live builds must fail closed when a required integration is absent, never switch to mock success.
- Distinguish local Wi-Fi association, ordinary internet reachability and verified managed-network authorisation. Display Connected only with fresh authoritative evidence; stale status becomes unknown. Never imply the app itself grants internet access, converts mobile signals or switches carriers. Do not claim seamless roaming or gateway failover has been tested without infrastructure.
- Use supported OS join flows or guide users to system Wi-Fi settings. Verify on real Android and iOS devices; document Expo Go/development build and platform limitations. Request camera and foreground location only in context; manual discovery must work without location.
- Validate QR formats, allowed hosts/schemes, tokens and route parameters; do not execute arbitrary payloads or open arbitrary URLs automatically. Protected deep links require authentication and server authorisation; payment-result links only trigger status retrieval.
- Use opaque backend-issued device identifiers and secure pairing credentials. Do not use IMEI, MAC address, contacts or device fingerprinting as identity. Enforce limits at the backend/gateway; distinguish pending revocation from confirmed removal. Do not imply logout necessarily disconnects Wi-Fi.
- Report usage only from approved managed-network accounting. Distinguish zero, missing and stale data. Do not invent signal strength, distances, real partner locations or system-wide traffic. Speed tests must be user-initiated, bounded by configured data/time caps and cancellable.

## 9. UI/UX, accessibility and local conventions

- Preserve four primary tabs: Home, Connect, Usage, Account. Use secondary routes for plans/checkout, top-ups, devices, rewards, support and settings. Keep help and account access available without a paid plan.
- Follow the approved navy/teal/white visual direction and PRD tokens; centralise colour, spacing, typography, radius and semantic status tokens. Build reusable buttons, inputs, cards, banners, progress displays, skeletons and feedback components. Do not treat example branding or mockup claims as final.
- Design mobile-first for small screens and mid-range Android devices as well as iOS. Handle safe areas, keyboard, scrolling, font scaling, touch feedback and platform back gestures. Avoid unnecessary animation and visual complexity; respect reduced-motion preferences.
- Every network-driven screen must handle relevant loading, empty, error, offline, stale and permission-denied states. Preserve useful context when retrying; disable unavailable mutations. Do not show a spinner indefinitely or silently erase pending checkout state. Use explicit confirmation for consequential actions.
- Aim for WCAG AA contrast and meaningful screen-reader labels/roles, logical focus, scalable text, and minimum touch targets around 44 pt on iOS and 48 dp on Android. Never communicate status by colour alone; offer textual summaries for charts.
- Use English (Ghana), GH¢/GHS, +233, Africa/Accra and plain, concise copy. Keep strings localisable. Show speeds as **up to**, not guaranteed. Display transparent total prices, expiry dates and relevant conditions; do not invent support contacts or 24/7 availability.

## 10. Performance, offline recovery and observability

- Use account-scoped query keys, deduplicated requests, pagination and selective cache invalidation. Refresh on relevant foreground/reconnect events. Respect PRD refresh, staleness, polling and timeout values; pause polling when the screen/app is not active. Use bounded retries only for safe reads, with backoff.
- Avoid unnecessary renders, heavy assets and unbounded lists. Use virtualised lists for long histories, optimise images and measure before adding memoisation. Target a usable cached/home shell within two seconds on a representative device, excluding remote fetch time; document conditions rather than claiming unmeasured performance.
- Cache only necessary data; mark offline snapshots with last sync time. Cached entitlements cannot authorise real network access. Keep sensitive offline drafts protected; do not queue payment/redemption blindly. Never treat a cloud outage as proof of local internet service.
- Use structured, sanitised diagnostics with correlation IDs. Never log full phone numbers, OTPs, tokens, raw QR codes, private payment details or unnecessary location data. Minimise analytics and permissions; account deletion/retention must follow approved backend policy. Report errors safely and disable verbose debug output in release builds.

## 11. Testing and quality gates

Use existing test tooling; if absent, select a compatible Expo/React Native unit and component testing setup before adding dependencies. Use deterministic fixtures, fake clocks and isolated test accounts. Do not run destructive tests against a shared remote database.

- **Unit:** phone normalization, money/byte formatting, input validation, domain state transitions, expiry and policy boundaries, QR/deep-link rejection, configuration validation.
- **Integration:** service contracts, real auth/session restoration in approved test environment, RLS/ownership isolation, atomic mutations, idempotency, payment reconciliation, query cache isolation, entitlement refresh and adapter failure states.
- **UI/flow:** onboarding/OTP, no-plan/trial, catalogue and quote changes, pending payment after restart, quota exhaustion/top-up, device limits, permissions denied, stale connection, support, accessibility and logout. Include positive and negative paths.
- **Numeric regression:** cover AC017–AC024, including exact quota/expiry boundaries, rollover 7 GB example, boost timer, referral/device caps and changing the catalogue without screen edits. Keep test inputs derived from config except explicit baseline-contract assertions.
- **Device/release:** test Android and iOS on available simulators/devices; actual hotspot join, reconnect, device pairing, real network accounting and payment-provider integration require approved infrastructure/sandbox and must not be marked live-complete from a mock test.

Before declaring a feature complete, run the repository's actual scripts for formatting (if configured), lint, TypeScript typecheck and tests. If scripts are missing, add or propose appropriate scripts without replacing working tooling. Run relevant Expo dependency/config diagnostics and platform builds when available. Report exact commands, failures, skipped checks and blockers. Never disable a failing test or weaken security to obtain a green result.

## 12. Definition of done and release guardrails

A requirement is complete only when its behaviour and relevant edge cases are implemented, tests cover it, security/accessibility are considered, and the traceability register records evidence. Use statuses `not started`, `in progress`, `demo/test verified`, `integrated verified`, `live verified`, `blocked` or `deferred`; record reasons. Keep documentation current: setup, env names, migration/seed instructions, test commands, architecture decisions, integration prerequisites and known limitations.

Do not mark production-ready until real authentication, payment verification, authorised connectivity, accounting, account isolation, privacy and both platform release checks are verified. Customer research, wholesale agreements, regulatory authorisation, final pricing and approved support policies are separate business launch gates. Do not initiate commercial service merely because the mobile UI is complete.

**Guiding principle:** build a maintainable, trustworthy mobile customer experience backed by real authorised data; use explicit simulations only where necessary, and never confuse a prototype with a working telecom service.
