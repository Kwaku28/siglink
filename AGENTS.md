# Agent instructions — Campus Connectivity Mobile App

**Version:** 1.1 · Design-first interactive preview supplement to mobile PRD v1.1  
**Scope:** React Native / Expo customer application for Android and iOS, plus the supporting Supabase integration and approved development migrations.  
**Initial market:** University students in Ghana; pilot around KNUST. Final branding remains undecided.


## 0. Mandatory immediate task — design-first complete interactive application preview

**Latest founder direction:** The app currently has features but the visual experience and pilot configuration are not sufficiently represented. Treat the next milestone as a **complete, visually polished, interactive mobile demo of the intended final MVP**, not another feature-only implementation pass. Improve the existing app in place. Preserve functioning integrations and existing work. Do not wait for live telecom hardware or payment production credentials.

### 0.1 Two independent experiences

- **Demo / product preview:** A deliberate, clearly labelled, isolated mode that is fully functional using `pilot-config.json` and a coherent synthetic data store. It must be runnable without Supabase credentials, SMS delivery, external payment APIs, a physical gateway or a real internet subscription. Use a demo fixture account or demo-only OTP; allow launching into a populated returning-user dashboard as well as starting from onboarding. The founder must be able to explore the whole experience on a phone or simulator. A subtle persistent "Demo" indicator is sufficient; do not clutter every screen with repeated warnings. Explicitly label simulated connection, measurement, payment and partner details at relevant points.
- **Integrated / live:** Preserve the existing real Supabase client, supported authentication and authorised database operations. Live prices, balances, eligibility, gateway status and payment confirmation come from the backend. Never treat demo state as a real entitlement; no automatic fallback from integration errors to mock success. Demo actions must not send real SMS, initiate real MoMo payments, touch real Wi-Fi configuration, alter Supabase records, or contact real support.
- **Shared experience:** Both modes use the SAME screens, routes, design system, domain types and view-model contracts. Swap service adapters at startup/composition boundaries; do not build a second throwaway app or separate static demo screens. State and mutation effects in the demo must mimic backend rules, not just change a button label. Isolate persisted data by mode and account; provide a one-tap reset of synthetic demo state, never reset live data. Do not expose the demo controls in production builds.
- Real Supabase availability is a benefit, not a prerequisite for preview. Keep demo mode explicitly opt-in via a development build setting or documented launch option. Default to demo for a developer preview when deliberately configured; a production build must fail closed. Make this distinction visible in setup instructions.

### 0.2 Audit, use and prove the supplied configuration

**Non-negotiable:** Reading or mentioning `pilot-config.json` is not enough. It must be imported/loaded, validated, mapped into runtime domain models, used by the demo adapters, and reflected in visible UI and behaviour. Inspect the existing repository for the actual file and duplicate values. If absent, tell the founder and use the supplied file rather than inventing a replacement.

- Build typed, runtime-validated configuration from the file. Consume ALL relevant groups: plans, addOns, trial, beta, foundingOffer, rollover, rewards, devices, auth, checkout, connectivity, usage, diagnostics, support, client and demo. Also consume currency, minor-unit and byte conversion factors, cycle length, recommendation ID, scheduled-cycle limit and demo fee settings. Document any key with no corresponding visible UI (e.g. transport timeout) and where it is enforced. Fail loudly in development if schema/configuration is invalid.
- Show prices, data quantities, speeds, device counts, eligibility, validity windows, expiry conditions, fees and relevant reward values using formatters and the runtime config, rather than repeating literals inside React components. Preserve stable IDs, minor units and decimal bytes. Use the configuration to calculate demo quotes, simulated usage and entitlement transitions; honour purchase snapshots when the catalogue changes.
- Build `docs/config-coverage.md` or equivalent mapping JSON key/group → adapter/domain consumer → visible screen or behaviour → test. Include a meaningful test that loads an alternate configuration (Everyday price 7500 pesewas, allowance 60 GB) and verifies the Plans screen, selected checkout total, new entitlement, Home and Usage displays change together; verify the existing purchased plan is unaffected and no UI files need modifications. Use an injected configuration/fixture, not an edit committed to the founder's baseline. Restore default config afterward.
- Baseline visual acceptance for the supplied file: Lite GH¢39 / 20 GB, Everyday GH¢69 / 50 GB, Plus GH¢99 / 100 GB; the recommended Everyday is 10/5 Mbps and two devices; Plus is three devices; 30-day cycle. Top-ups are GH¢5/2 GB, GH¢10/5 GB, GH¢20/10 GB and GH¢5/2-hour eligible speed boost. Trial is 72 hours/3 GB; beta is seven days/10 GB; eligible founding price is GH¢59 for first two cycles. Demonstrate these through real screen rendering and interactions, not a catalogue markdown file. Derive actual values from the file; these numbers are acceptance examples, not UI constants.
- Follow PRD section 2.1 for rules not represented as numeric JSON keys: entitlement boundaries, rollover, consumption order, offline/stale state, early renewals, no auto-charge, referral qualification and privacy. Do not alter the JSON simply to make a broken UI look right.

### 0.3 Visual direction — a distinctive premium campus connectivity app

Create an original product identity, not a generic settings dashboard or a copy of a telecom operator's app. Use the approved navy/teal visual direction and earlier CampusNet concept boards (if the founder has provided them to the agent) only as inspiration. Do not copy unverified coverage, balances or branding from an image. The company name is still configurable.

**Design concept: "Connected life."** Confident, calm, energetic and contemporary; premium network utility for Ghanaian students. The connected state should feel immediate and tangible. Use restrained accent lighting/radial motifs in the signature connectivity hero, purposeful colour, a clear editorial typographic hierarchy and lightweight motion.

- Establish a shared theme: deep ink/navy (starting #09283D), accessible teal (#087F78), bright mint accent (e.g. #42E2BC for dark surfaces), cool off-white surface (#F4F7FA), near-white cards, dark ink (#10263A), distinct amber/error/neutral states. Treat these as a candidate palette: verify contrast and refine. Use solid accessible colours for text and controls; accents are used selectively. A dark signature hero against a clean light content canvas is the recommended initial direction; do not require a second dark theme to finish the preview. Support a proper system theme if the existing application already does so.
- Create a consistent token system (4/8-point spacing rhythm; suggested 20 px screen insets, 16–24 px card radius, 12–16 px inner spacing; responsive native logical units). Use a crisp, well-supported sans-serif typeface, tabular numbers for amounts/data, strong 28–36 pt hero metrics, readable 14–16 pt body text, and labels with sufficient contrast. Choose the font/actual sizes against device tests; avoid tiny text. Use one coherent vector icon family (the existing compatible library) with consistent weight. No emoji as primary iconography.
- Give the app signature elements: a native connection status hero with a clean signal/ripple indicator and state-specific action; a distinctive segmented allowance ring or meter with an accessible numerical equivalent; thoughtful sparklines/usage bars based on actual demo records; a compact native-style tab bar for Home, Connect, Usage and Account. Animate only meaningful state transitions, e.g. connect progress, payment processing, ring updates and success feedback. Respect reduced-motion and avoid fabricated metrics or endlessly animated decoration.
- Avoid a uniform grid of identical bordered cards on every page, excessively rounded containers, dense tables, giant marketing headings, excessive gradients/glass effects and visual filler. Give each screen a distinct primary action and hierarchy while maintaining the same design language. Use whitespace, alignment, dividers, type and subtle elevation instead of decoration. Use real photography/appropriately licensed or original imagery sparingly (e.g. onboarding campus scene); no generic stock imagery everywhere. Avoid loading large images on the connectivity dashboard.
- Create reusable native primitives before redesign: app scaffold, header, connection hero, allowance meter, plan selector, network list row, usage chart, prominent primary CTA, secondary button, form field, segmented control, badge/status, sheet/dialog, toast/banner, skeleton, empty and error state. Design the actual UI, not just adding labels/buttons for requirements. Ensure all styling adapts to safe areas, screens, keyboard, text scaling and accessible touch targets.

### 0.4 Screen-by-screen experience requirements

Every listed screen must be implemented or visually upgraded, linked and usable in demo mode. Preserve the PRD routes and functionality. Use concise user-facing copy, relevant values, and state-specific controls. A screen title alone, disconnected mockup, placeholder button, TODO, blank list, debug view or static image is not a completed screen.

| Screen / flow | Visual and interaction expectation |
|---|---|
| Welcome | A memorable but minimal brand introduction with original connectivity/campus visual, concise value proposition and Get started. No long carousel. Explain participating locations. Offer a clearly dev-only preview entry when enabled. |
| Phone and OTP | Purposeful +233 phone field, focused code entry with paste/autofill where available, visible timer/expiry, resend and edit-number actions; keyboard-aware layout. Demo OTP flow actually validates the demo code and handles incorrect/expired codes. |
| Home | Signature connection hero with simulated connected/disconnected status, site and latency if available; prominent action that changes by state. Plan card shows actual selected entitlement, used/remaining allowance and renewal. Quick actions for Connect, Top up, Speed test and Support. Render useful no-plan/expired/exhausted variants. |
| Connect | Clear hotspot search, optional location, available/offline/maintenance demo sites, detailed site sheet or screen, QR/manual entry, and staged eligible/connect/authorise/success flow. Include a demo QR/manual token scenario for testers without physical signage. Distance/signal only when explicitly simulated. Disconnection updates Home and Usage. |
| Plans and trial | Visually differentiated tiers with clear price/30-day unit, allowance, up-to speeds, devices, recommended selection and material terms. The card selection, trial eligibility, compare/details and continue action must work. Show founding beta pricing only in the eligible scenario. |
| Checkout and MoMo | Clean summary, selected product, masked/editable payer, quote validity, itemised total, explicit confirmation. In demo, simulate approval/pending/confirmed/declined/expired and activation delay in a controlled way; show receipt and return to the correct destination. Never ask for a MoMo PIN. |
| Top-ups and boosts | Compact selectable product cards with price, quantity or duration, eligibility/expiry and clear confirmation. After demo payment, update balances/boost status consistently across Home, Usage, receipt/history; show expiry and disabled options when ineligible. |
| Usage | Large readable remaining balance, used vs allowance, base/top-up/rollover/reward breakdown, daily chart with actual synthetic records, cycle/date selector and session history. Totals and charts agree; selection/filtering updates. Show zero, stale, unavailable and exhausted states without contradictions. |
| Speed test | Interactive diagnostic with progress, cancel, bounded synthetic test then upload/download/latency result, timestamp and clear demo label. Reflect configured time/data limits and show timeout/failed test variant. |
| Devices | Visual phone/laptop/device rows, registered count and limits, current-device badge only when known, add/pair flow and confirmation for removal. Simulate pairing, count changes, limit reached and replacement restrictions; offer support for blocked cases. |
| Rewards | Referral code copy/share, earned/pending progress and reward tiles with eligibility and expiry. Demo claim/redeem genuinely updates reward state and allowance; no duplicated credits. Offer loyalty progress only from the synthetic account history. |
| Account | Clearly grouped profile, current plan, payment history, devices, rewards, help, notifications, settings and sign-out. All rows lead to usable destinations. |
| Payments/history | Search/filter or simple chronological list as appropriate, meaningful status labels and receipt detail. Show associated purchases and pending item recovery. |
| Support and notifications | Help categories, search/FAQ detail, ticket form and submitted ticket/status; notification list with read/unread and deep links. Use synthetic contacts/tickets only; do not open a fabricated real WhatsApp recipient. |
| Settings/privacy | Edit supported profile fields, notification preferences, terms/privacy, logout and account deletion/request confirmation. Demo changes persist only to demo storage; include sensible disabled/error/recovery states. |

### 0.5 Complete stateful product simulation

Provide an unobtrusive **development-only Demo Lab** accessible from Account or a debug route reachable in a dev build, not from production. Include scenario presets, a reset action with confirmation, and simulated time advance via an injected clock. Scenario changes reset/select a coherent account fixture rather than corrupting a live account. Provide a clear normal happy-path demo that requires NO developer controls after entry.

Required presets: new customer without plan; eligible trial; active Everyday (25.5 GB used, 24.5 GB remaining, 12 days remaining, 1/2 registered devices from config); active Plus; quota exhausted; expiring/expired; available/maintenance/offline hotspot; pending/failed/confirmed payment with delayed activation; full device slots; earned/pending/expired reward; offline/stale data; eligible founding beta. Where values are configurable, derive fixture state from config so an alternate smaller/larger allowance cannot yield negative balances. Label test-only scenarios.

Demos must use deterministic state transitions and a shared locally persisted synthetic account store or approved isolated test backend. Use a repository's existing service architecture; mock endpoints may return synthetic records with realistic short delays and handle cancellation/errors. Keep payment simulator outcomes controllable and repeatable, not random. No real network effects. Pay/Connect buttons must call their adapter, enter loading/pending states, resolve to the correct simulated state and update the rest of the app. Never simulate a real success inside production UI.

Verify these full journeys as a person using the app, preferably with a simulator/physical device:

1. Start fresh → demo phone/OTP → claim eligible three-day trial or buy a plan → connect to available demo hostel → see connection, allowance and device on Home.
2. Start as an active Everyday user → buy a 5 GB top-up → simulated confirmation → available data rises by 5 GB (from 24.5 to 29.5 GB if no intervening usage) → receipt appears → usage breakdown reflects correct bucket. Reopening app preserves demo state.
3. Buy an eligible two-hour speed boost → see activation and countdown → advance demo clock → boost expires and cap returns to plan value; ensure no added GB.
4. Simulate consuming data → warning/remaining balance and usage chart update → exhausted state blocks ordinary simulated access → top up restores eligible access.
5. Renew before expiry → show effective date and one scheduled cycle → advance clock into next cycle → eligible purchased unused rollover carries according to PRD; no duplicate entitlement or rollover.
6. Pair a laptop → confirm 2/2 devices → try third and get helpful restriction; remove eligible device and see count update. Plus permits 3 where eligible.
7. Open a referral → show pending/earned scenario → redeem eligible reward → balance and reward history update once; submit support request and see reference/ticket.
8. Deny camera/location or choose an unavailable hotspot; recover through manual discovery or support. Simulate pending payment across restart, expired trial, offline/stale usage and logout. No dead ends.
9. Run the config change regression described above. Verify all four tabs and secondary routes remain coherent.

### 0.6 Visual QA and completion gate

**A feature existing in code is not sufficient.** Review the running app before reporting this milestone complete.

- Audit current screens first: identify missing/placeholder UI, dead interactions, layout inconsistencies, hard-coded business values, missing data bindings and route/adapter gaps. Keep functioning features. Provide a brief UI remediation plan and design token choices, then implement it instead of only describing it.
- Implement in vertical slices: shared design system + demo/runtime config → active Home and navigation → Plans/checkout/top-ups → Connect and Usage → Devices/Rewards/Account/Support → edge states and polish. Ensure the end-to-end preview remains launchable after each slice.
- Capture actual rendered screenshots (not generated design boards) for Welcome, OTP, Home connected/disconnected, Connect, Plans, checkout success/pending, top-ups, Usage, Devices, Rewards and Account/Support. Inspect them at phone size, at least a compact Android viewport and a modern iOS viewport where supported; fix clipping, alignment, contrast, overlapping elements, keyboard and safe-area issues, chart labels and scrolling. Where only one platform is available, explicitly report it and do not claim the other was tested. Test large text and screen readers when tooling allows.
- Run interaction smoke tests for all main flows, including persistence after restart, back navigation, invalid input, disabled/empty/permission-denied/failure states and the config regression. Ensure no menu/CTA dead ends or placeholder content under the normal demo account. Do not substitute test screenshots for actual interaction testing.
- Deliver a working launch command or existing Expo build preview, documented demo launch / reset / test-account steps, screenshot evidence, configuration coverage and a short checklist with implemented/demo-verified/integrated-verified/blocked status. Include limitations for platform, native integrations or untested screens. Update traceability and tests under sections 11–12.
- The milestone cannot be called complete if the JSON isn't the runtime source, the app still looks like a developer scaffold, the core journeys cannot be carried through, or visual QA was skipped. If code/simulator access is unavailable, state precisely which items remain unverified; do not claim a polished build exists.


## 1. Sources of truth and scope

- Read the entire `prd.md` (v1.1; may be named `prd_v1.1.md`) and `pilot-config.json` before implementing a feature. Read applicable nested repository instructions, existing code, package scripts, schemas, migrations and tests.
- The PRD defines product behaviour and acceptance criteria. The JSON defines provisional numeric seed/test values. These instructions define engineering and delivery practices. Explicit founder decisions supersede earlier assumptions; do not silently resolve contradictions or change product policy. Record conflicts and request a decision when necessary.
- The founder has supplied existing `.env` files with real Supabase credentials. Prefer the existing authorised Supabase integration over a fully mocked backend. Use real auth and database-backed features in an approved development environment; retain a separately isolated, complete demo mode as required by section 0. In integrated mode mock only unavailable dependencies or isolated test scenarios. This supersedes the mock-first default in PRD sections 7 and 9 for available, approved Supabase services.
- Do not build admin or hostel portals, gateway firmware, routing/failover algorithms, RADIUS infrastructure, carrier switching, eSIM or predictive AI as part of the mobile MVP. Integrate through typed interfaces. Any supporting server-side function or migration must be narrowly scoped to the mobile app's approved needs.
- Treat all plan values, offers, support targets and site fixtures as pilot assumptions, not verified commercial terms or active partnerships. Keep the name/logo configurable.

## 2. Agent workflow

1. Inspect before editing: repository layout, package manager and lockfile, Expo SDK, existing navigation, dependencies, auth setup, database migrations, environment variable names (not values) and current git changes.
2. Create or maintain `docs/implementation-plan.md` and `docs/requirements-traceability.md` (or existing equivalents). Map tasks to FR001–FR048, NFR001–NFR012 and AC001–AC024. Identify missing contracts, prerequisites and risk before implementation.
3. For the immediate UI remediation milestone, follow section 0's visual-first delivery sequence while maintaining PRD requirement priorities; for further functional development, follow PRD P0-A → P0-B → P0-C → P0-D → P1. Make small coherent changes with a working app at each milestone. Build shared infrastructure before duplicating feature code.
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
- Support explicit demo/test/integrated environments and the mandatory end-to-end demo experience in section 0. Integrated mode can use real Supabase alongside explicitly simulated network or payment-sandbox adapters. Clearly label each simulated capability and exclude synthetic entitlements or rewards from real accounts/data paths. Production/live builds must fail closed when a required integration is absent, never switch to mock success.
- Distinguish local Wi-Fi association, ordinary internet reachability and verified managed-network authorisation. Display Connected only with fresh authoritative evidence; stale status becomes unknown. Never imply the app itself grants internet access, converts mobile signals or switches carriers. Do not claim seamless roaming or gateway failover has been tested without infrastructure.
- Use supported OS join flows or guide users to system Wi-Fi settings. Verify on real Android and iOS devices; document Expo Go/development build and platform limitations. Request camera and foreground location only in context; manual discovery must work without location.
- Validate QR formats, allowed hosts/schemes, tokens and route parameters; do not execute arbitrary payloads or open arbitrary URLs automatically. Protected deep links require authentication and server authorisation; payment-result links only trigger status retrieval.
- Use opaque backend-issued device identifiers and secure pairing credentials. Do not use IMEI, MAC address, contacts or device fingerprinting as identity. Enforce limits at the backend/gateway; distinguish pending revocation from confirmed removal. Do not imply logout necessarily disconnects Wi-Fi.
- Report usage only from approved managed-network accounting. Distinguish zero, missing and stale data. Do not invent signal strength, distances, real partner locations or system-wide traffic. Speed tests must be user-initiated, bounded by configured data/time caps and cancellable.

## 9. UI/UX, accessibility and local conventions

Section 0 is the mandatory visual/interaction specification for this milestone; the following rules apply to all screens.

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

The visual preview milestone also requires section 0.6's actual running-app QA and configuration coverage. A requirement is complete only when its behaviour and relevant edge cases are implemented, tests cover it, security/accessibility are considered, and the traceability register records evidence. Use statuses `not started`, `in progress`, `demo/test verified`, `integrated verified`, `live verified`, `blocked` or `deferred`; record reasons. Keep documentation current: setup, env names, migration/seed instructions, test commands, architecture decisions, integration prerequisites and known limitations.

Do not mark production-ready until real authentication, payment verification, authorised connectivity, accounting, account isolation, privacy and both platform release checks are verified. Customer research, wholesale agreements, regulatory authorisation, final pricing and approved support policies are separate business launch gates. Do not initiate commercial service merely because the mobile UI is complete.

**Guiding principle:** build a maintainable, trustworthy mobile customer experience backed by real authorised data; use explicit simulations only where necessary, and never confuse a prototype with a working telecom service.
