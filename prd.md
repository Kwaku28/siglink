# Project Requirements Document: Campus Connectivity Mobile Application

**Version:** 1.1 — MVP draft with provisional numeric defaults  
**Status:** Implementation baseline; commercial terms subject to field validation  
**Platform:** Android and iOS  
**Initial market:** Students in private hostels around KNUST, Kumasi, Ghana  
**Product name:** To be confirmed; use a configurable placeholder in the application.  
**Reference format:** TheUrlist PRD by Burke Holland (four-column functional requirements table): https://gist.github.com/burkeholland/24802296b5bfaaf7fb775c81cd626512#file-prd-md

## 1. Project overview

Build a student-facing mobile application for a software-managed connectivity service. Students use one account to access participating Wi-Fi locations, purchase monthly subscriptions and top-ups with Mobile Money (MoMo), monitor usage, manage trusted devices, and request support. The initial service is limited to authorised pilot locations; nationwide coverage, direct cellular switching and eSIM integration are future capabilities, not MVP features.

The mobile application is the customer experience layer, not the network operator or billing authority. A separate backend and managed hotspot/gateway infrastructure will enforce access, measure traffic and manage network links. The app must never imply it can independently grant internet access, convert cellular signals, measure system-wide data use or switch carriers.

### Objectives

- Make registration and first connection straightforward for a student with limited mobile data.
- Make price, entitlement, expiry and usage easy to understand.
- Provide transparent, trustworthy payment and connection states.
- Support the initial controlled beta (20–50 users) and subsequent 3–5-hostel pilot (200–500 users).
- Establish a maintainable application foundation for future multi-location connectivity.

## 2. Scope and delivery boundaries

**In scope:** welcome/onboarding, Ghana phone OTP, account/profile, home, hotspot discovery and QR-assisted access, plans, MoMo checkout, subscriptions and renewals, top-ups/boosts, usage and history, device management, connection diagnostics, rewards/referrals, support, notifications, settings, and account deletion/request flow.

**Out of scope:** admin and hostel dashboards, actual gateway firmware/control plane, RADIUS/captive-portal infrastructure implementation, routing/failover algorithms, billing backend implementation, carrier/eSIM integration, universal roaming, AI predictions, custom hardware, and final branding. These may be separate projects. The app integrates with these systems through defined interfaces only.

**MVP launch policy:** The standard plan supports two trusted devices. Monthly subscriptions plus optional top-ups are the commercial model. The launch trial is three days where the backend marks a user eligible. A separate controlled free beta may have its own configured duration and eligibility. No public hotspot, institutional partnership, price or plan allowance is considered confirmed by this document.

**Working assumptions to validate:** Section 2.1 defines concrete, provisional values to implement now. They are product-design defaults, not verified market prices, confirmed wholesale economics, or guaranteed network speeds. Implement these in demo/test using the companion `pilot-config.json` (or an equivalent typed fixture). In live mode obtain the versioned catalogue and policies from the backend; never treat client defaults as production entitlements. Prices, caps, durations and rules must be changeable without editing screen components or publishing a new app.

### 2.1 Provisional numeric product configuration (implement now)

Use the following values throughout the screens, service mocks and acceptance tests. The companion `pilot-config.json` is the machine-readable representation of the numeric defaults in this section; keep the two in sync. All monetary amounts are GHS, shown as GH¢, stored as integer pesewas (GH¢1 = 100 pesewas). All data quantities use decimal GB (1 GB = 1,000,000,000 bytes; 1 MB = 1,000,000 bytes). Display usage rounded to one decimal GB, but enforce limits against unrounded server byte counts. Prices shown here are illustrative customer totals including any applicable charges in the demo (zero added fee); live quotes must disclose the actual total and any applicable fees/taxes.

#### 2.1.1 Monthly plan catalogue (FR008, FR010, FR021, FR027, FR031, FR035)

| Plan ID | Plan | Price / 30 days | Included data | Download cap | Upload cap | Registered / simultaneous devices |
|---|---|---:|---:|---:|---:|---:|
| lite | Lite | GH¢39.00 | 20 GB | 5 Mbps | 2 Mbps | 2 / 2 |
| everyday | Everyday | GH¢69.00 | 50 GB | 10 Mbps | 5 Mbps | 2 / 2 |
| plus | Plus | GH¢99.00 | 100 GB | 20 Mbps | 10 Mbps | 3 / 3 |

- Default highlighted plan: Everyday (label `Recommended`, not `Most popular` until supported by actual sales). Show plan caps as **up to**, not minimum or guaranteed throughput. Caps are aggregate per subscriber across active devices in the model; the gateway/backend enforces them. Use the same entitlement at participating sites only.
- A cycle is 30 × 24 hours from activation (not a calendar month). Server timestamps determine expiry; at the exact end timestamp access expires unless renewed. Display the actual expiry date/time in Africa/Accra. No automatic MoMo debit. Only one base entitlement may be active at a time.
- Data consumption counts managed-network upload + download bytes across all authorised devices. On exhaustion, ordinary internet access is blocked until eligible top-up or next cycle; the approved bootstrap/help/payment path remains available where supported. No automatic overage billing or guaranteed throttled access.
- Early renewals and plan changes are paid now and scheduled for the end of the current cycle; allow only one scheduled cycle. If already expired, a confirmed purchase activates a new cycle. No mid-cycle prorating in this baseline. The backend must return effective dates and explain any lost balance before payment. Existing active plans retain their purchased terms until renewal; price changes affect new quotes, not already-confirmed orders.

#### 2.1.2 Top-ups, speed boosts and rollover (FR028–FR029)

| Add-on ID | Offer | Price | Validity | Eligibility |
|---|---|---:|---|---|
| data_2 | 2 GB data | GH¢5.00 | Current paid cycle, eligible rollover below | All active paid plans |
| data_5 | 5 GB data | GH¢10.00 | Current paid cycle, eligible rollover below | All active paid plans |
| data_10 | 10 GB data | GH¢20.00 | Current paid cycle, eligible rollover below | All active paid plans |
| speed_2h | 2-hour speed boost | GH¢5.00 | 2 hours or paid cycle end, whichever comes first | Lite / Everyday only, remaining data required |

- Data top-ups may be purchased when the base allowance is exhausted, while the paid cycle remains active. No add-on purchases on a trial, free beta or expired plan. Speed boost sets the aggregate cap to up to 20 Mbps down / 10 Mbps up; adds 0 GB; starts at confirmed activation; one active boost maximum, no stacking or rollover. If data runs out, the boost timer continues. Show time remaining and return to plan cap at expiry.
- Consume eligible unexpired data by earliest expiry first, then in this tie-break order: rollover, reward, base, purchased top-up; use oldest grant first within a type. Never let a balance become negative. Server accounting remains authoritative.
- Only unused **purchased data top-ups** roll over, once, into the immediately following paid cycle if the customer has a confirmed renewal or plan change scheduled by the prior cycle's end. Carry up to 10 GB total (earliest purchased grants first); excess expires. Rollover expires at the end of that following 30-day cycle, cannot roll again, and is forfeited if there is a gap in paid service. Base, trial, beta, speed boost and reward balances do not roll over. Display upcoming expiry and any forfeiture explicitly.

#### 2.1.3 Trial and founding beta (FR022, FR027)

| Offer | Price | Duration | Data | Down/up cap | Devices | Eligibility |
|---|---:|---:|---:|---:|---:|---|
| Launch trial | GH¢0 | 72 hours | 3 GB | 5/2 Mbps | 2 | One per eligible verified account and backend-recognised device |
| Controlled beta | GH¢0 | 7 days | 10 GB | 10/5 Mbps | 2 | Allowlisted cohort of 20–50 users |
| Founding Everyday | GH¢59 / 30 days | First 2 paid cycles | 50 GB / cycle | 10/5 Mbps | 2 | Eligible beta users; normal Everyday price at third cycle |

- Trial/beta ends at the earlier of quota exhaustion or duration expiry; no auto-charge. Show trial eligibility and limits before claiming. Beta and public trial cannot stack; beta participants cannot also claim the launch trial. Backend owns enforcement; app reinstall does not reset eligibility. Founding discount is an illustrative offer, not a lifetime promise; display future standard price before checkout. Keep founding offer behind an eligibility flag.

#### 2.1.4 Referrals, loyalty and device rules (FR035–FR040)

| Rule | Default |
|---|---|
| Referral reward | 2 GB for referrer and 2 GB for new customer after first non-refunded paid cycle purchase has been confirmed for 7 days |
| Referral limit | 5 qualified referred customers per referrer per rolling 30 days; one referral attribution per new account, no self-referrals |
| Referral attribution | Code applied before first paid purchase, expires 30 days after attribution if not purchased |
| Loyalty reward | 3 GB after every 3 consecutive paid cycles without a lapse, granted after the third cycle starts |
| Reward redemption | Earned reward claimable for 30 days; active paid plan required; after redemption data expires at earlier of current cycle end or 30 days; no rollover or cash-out |
| Device replacement | Up to 2 replacement/removal events per rolling 30 days per account; support-assisted exception for lost/stolen devices |
| Device pairing | One-time 6-digit code, expires after 5 minutes, maximum 5 failed attempts per challenge |

Rewards are backend-confirmed; cancelled/refunded or fraudulent purchases do not qualify. Pending grants can be reversed before redemption. Device revocation is always available through support for security, even at replacement limit. Use opaque backend device credentials, not hardware identifiers or phone contacts. Both registered device slots may be used simultaneously on standard plans.

#### 2.1.5 Authentication, checkout and operational defaults

| Area | Numeric baseline | Notes |
|---|---|---|
| OTP | 6 digits, 5-minute expiry, 60-second resend cooldown, 5 verification attempts per challenge, max 5 OTP sends / rolling hour | FR002–FR004; demo OTP `123456` only in demo/test. Live auth provider/backend policy overrides; never hard-code live verification. |
| Quote / payment | Quote valid 10 minutes; initial payment approval window 5 minutes; poll pending status every 5 seconds for up to 60 seconds while foregrounded | FR023–FR026; then show pending with manual refresh and resume reconciliation. A local timeout is not definitive failure; never initiate duplicate charge. |
| Connection / QR | 30-second connection attempt UI timeout; 10-minute short-lived authorisation token when supported; status check every 15 seconds while connecting or foregrounded on Home/Connect | FR015–FR019; fixed printed site QR resolves to a short-lived token, not an expiring poster. After 60 seconds without fresh verification mark connection unknown/stale. |
| Usage | Refresh on app foreground and pull-to-refresh; at most every 60 seconds while usage visible; mark snapshot stale after 5 minutes | FR011, FR031–FR033; show last sync and distinguish missing from zero. History: current + up to 3 previous cycles; session list 20 per page, previous 90 days. |
| Warnings | 50%, 80%, 100% of current included base allowance consumed; total available data exhausted; renewal reminders 7, 3 and 1 days before expiry (paid), 24 hours before expiry (trial/beta) | FR034, FR044; once per threshold per cycle, no duplicate alerts; check eligibility and current status before delivery. |
| Speed test | User initiated only; max 10 MB total traffic and 15-second test window | FR020; disclose cap, cancel option; if unavailable show unknown. Demo quality labels based on measured latency: Good ≤ 80 ms, Fair > 80–150 ms, Poor > 150 ms; no label without a fresh measurement. Latency alone is not a throughput guarantee. |
| Support | Proposed staffed hours 08:00–20:00 Africa/Accra, daily; target initial response within 4 staffed hours | FR041–FR043; illustrative demo schedule, not an SLA. No invented live phone or WhatsApp number. Ticket descriptions 10–1,000 characters; up to 3 optional attachments, 5 MB each, only if approved backend supports them. |
| Client transport | 15-second default read timeout; maximum 2 safe-read retries with 1s then 2s backoff; history/payment/notification page size 20 | NFR006; no blind mutation retries; no background polling of checkout or connection status. |

#### 2.1.6 Demo data and implementation contract

- Provide clearly labelled synthetic fixtures for 3 participating demo sites (`Demo Hostel A`, `Demo Hostel B`, `Demo Hostel C`); do not use real campus locations as active partners. Include available, offline and maintenance states. Distances/signal measurements remain absent unless explicitly simulated and labelled.
- Example active account: Everyday, 50 GB base, 25.5 GB used, 24.5 GB remaining, 12 days left (18 days elapsed), 1 of 2 devices registered. Example extra balances: 2 GB purchased and 1 GB rollover in a separate fixture; never add them to the basic 24.5 GB example silently. Support no-plan, trial, expired, quota-exhausted, device-limit and offline examples.
- Use a single typed catalogue/policy source in `src/mocks` or the existing repo convention. Import `pilot-config.json` or generate an equivalent typed fixture from it; validate inputs at the adapter boundary. Do not repeat numbers in UI components. Render labels, summaries, progress and test expectations from configuration/authoritative responses. Use versioned stable IDs; an entitlement retains purchased terms independently of a later catalogue edit. Use a controllable clock in tests to validate expiry and transitions.
- If any numeric value changes in research, update catalogue/policy data and tests, not screen code. Live mode requires backend-provided terms and capabilities; missing values show unavailable, never default to demo entitlements. The numbers here make the app implementable, but do not establish commercial viability or live service readiness.

## 3. Users and navigation

**Primary actor:** Student/customer. Includes new, trial, active, expired, suspended and returning customers. Other actors (payment provider, backend, gateway, support team) are external systems or operational dependencies, not additional app roles.

**Unauthenticated routes:** Welcome → Phone login → OTP verification → optional profile completion.

**Authenticated tabs:** Home | Connect | Usage | Account. Plans, checkout, top-ups, devices, rewards, payments, support, notifications and settings are accessible as secondary routes. Preserve tab state where appropriate. The user should always be able to reach support and account settings without an active plan.

**First-use flow:** Welcome → verify number → Home (no plan) → choose eligible trial or paid plan → complete verified payment if needed → register/authorise device → Connect → Home. Users may also discover participating locations before buying to avoid purchasing unusable access.

**Returning flow:** Restore valid session → Home → retrieve current entitlement and network status → connect/reconnect where supported, otherwise show actionable connection instructions.

## 4. Functional requirements

Each row specifies an independently testable requirement in the reference PRD format. IDs are stable; do not renumber when adding features. P0/P1 delivery priorities are defined in section 5. The agent must implement behaviour, including negative states, rather than only render screens.

### 4.1 Onboarding and authentication

| Requirement ID | Description | User Story | Expected Behavior/Outcome |
|---|---|---|---|
| FR001 | Welcome and onboarding | As a new student, I want to understand the service so I can decide whether to use it. | Show a concise welcome, benefits and Get Started action. Explain that access is available only at participating locations. Save completion locally; returning authenticated users bypass onboarding. |
| FR002 | Phone-number entry | As a student, I want to sign in using my Ghanaian phone number so I do not need a password. | Provide +233 as the default country code; accept valid local or international Ghanaian input, normalise to E.164 and reject invalid input before requesting an OTP. Show a loading state and prevent duplicate submissions. |
| FR003 | OTP verification | As a student, I want to verify my number so I can securely access my account. | Accept the configured OTP length (six digits in the mock); verify via the auth service. Support paste/autofill where available. Wrong, expired or rate-limited codes produce distinct, actionable errors. Never log OTPs. Implement the provisional defaults in §2.1.5. |
| FR004 | Resend and change number | As a student, I want to recover from an undelivered code or mistyped number. | Display resend cooldown from auth response/config; disable resend until eligible. Permit returning to edit the number; invalidate the old challenge where supported. Preserve no stale code when a new challenge starts. Implement the provisional defaults in §2.1.5. |
| FR005 | Account creation and sign-in | As a new or returning student, I want the same login flow to identify my account. | A verified number maps to one account. Restore the existing profile or initialise a new profile without duplicate accounts; ask for optional first name/email and let the user skip optional data. |
| FR006 | Consent and session persistence | As a customer, I want to remain signed in securely and understand applicable terms. | Present current terms/privacy links and record required acceptance version via backend. Persist sessions using secure platform storage through auth adapter; refresh sessions as supported. Expired/revoked sessions route to login without exposing another user's cached information. |
| FR007 | Logout | As a customer, I want to sign out on a shared device. | Revoke/clear the local app session as supported, clear customer-specific cache, cancel private background work and return to login. Explain that signing out of the app is not necessarily the same as terminating Wi-Fi access; offer the supported network action separately. |

### 4.2 Home and account status

| Requirement ID | Description | User Story | Expected Behavior/Outcome |
|---|---|---|---|
| FR008 | Home dashboard | As a student, I want an at-a-glance view of my service. | Show greeting, connection status, current site if known, plan/trial state, allowance, expiry and quick actions (Connect, Plans, Top Up, Speed Test, Support). Cards use backend-derived or explicitly mocked values; handle loading, no-plan, expired and unavailable states. Implement the provisional defaults in §2.1.6. |
| FR009 | Connection status | As a customer, I want to know whether I am using the managed network. | Distinguish offline, other internet connection, hotspot detected/not authorised, connecting, authorised/verified and unknown states. Show Connected only when there is reliable current evidence for the managed session; otherwise show unknown or last verified with timestamp. Implement the provisional defaults in §2.1.5. |
| FR010 | Subscription status and renewal | As a customer, I want to see when my plan expires and what to do next. | Display plan name, authoritative start/end dates, remaining allowance where applicable, and active/trial/pending/expired/suspended state. Offer a relevant action (activate, renew, resolve payment, or contact support). Do not silently renew. Implement the provisional defaults in §2.1.1. |
| FR011 | Refresh and offline snapshot | As a student on an intermittent connection, I want the last known details without misleading information. | Load an account-scoped cached snapshot if available, label it stale/offline with last sync time, and retry on refresh/reconnect. Never present cached entitlement as current authorisation. Disable transactions that require a live backend. Implement the provisional defaults in §2.1.5. |

### 4.3 Hotspots and connection

| Requirement ID | Description | User Story | Expected Behavior/Outcome |
|---|---|---|---|
| FR012 | Discover participating hotspots | As a student, I want to find a location where my plan works. | Retrieve the authorised hotspot catalogue; list name, area, coverage/access information and service availability if reported. Exclude non-partner networks. Provide useful empty, loading and error states. |
| FR013 | Search and nearby ordering | As a student, I want to find my hostel without sharing my precise location. | Support search by name/area. Offer optional foreground location to sort by distance; handle denied permission and missing coordinates with manual search. Never invent distance or signal strength. |
| FR014 | Hotspot details | As a student, I want to know whether a hotspot is usable before connecting. | Show site/SSID, availability, known location information and connection instructions. Distinguish service status from device-measured signal; show unavailable where no measurement exists. Do not promise coverage inside a building without evidence. |
| FR015 | Scan hotspot QR code | As a student, I want to scan an on-site code to start connection. | Ask for camera permission only when needed. Parse only the approved QR format, validate site/token through backend, reject malformed, expired or untrusted codes, and offer manual site selection/entry if scanning fails. Never execute arbitrary QR payloads. Implement the provisional defaults in §2.1.5. |
| FR016 | Check access eligibility | As a customer, I want to know why access is blocked. | Request an authoritative access decision for account, site and device; return allowed, no plan, expired, quota reached, device limit, site unavailable or unknown/error. Route to the appropriate recovery action. Client checks alone must not grant access. |
| FR017 | Join and authorise managed Wi-Fi | As a customer, I want a straightforward way to connect. | Initiate a supported captive-portal/native or OS-guided flow via connection adapter. Where direct joining is not supported, show the SSID and guide to system Wi-Fi settings; resume verification when the app returns. Show connected only after verification, not after a button press. Implement the provisional defaults in §2.1.5. |
| FR018 | Captive portal and first-connect recovery | As a student with no mobile data, I want to reach sign-in or get help connecting. | Provide an approved bootstrap path/instructions (e.g. on-site portal) when available; handle portal timeout, rejected token, no internet and cancelled OS prompt. If the external infrastructure is not configured to allow bootstrap, explain the limitation instead of faking a connection. |
| FR019 | Reconnect and disconnect | As a returning customer, I want to resume or end a connection. | Reuse valid credentials/session only where backend and OS support it; otherwise guide manual reconnection. Provide supported session termination or OS disconnect guidance; confirm results with authoritative status. Never claim seamless roaming or guarantee OS-level disconnect. |
| FR020 | Connection diagnostics | As a customer, I want to check why internet feels slow. | Display available measurements (e.g. latency, download/upload, last check) with units and timestamp; run speed test only after explicit user action, disclose possible allowance impact, support cancellation/timeouts. Explain that test results represent the current connection and may vary. Implement the provisional defaults in §2.1.5. |

### 4.4 Plans, trials, payments and renewals

| Requirement ID | Description | User Story | Expected Behavior/Outcome |
|---|---|---|---|
| FR021 | View and compare plans | As a student, I want to choose a plan I can afford. | Load active plans from catalogue, display GH¢ price, duration, data/fair-use rules, speed limits if applicable, device allowance and expiry/renewal terms. Show unavailable plans as such; mock fixtures are explicitly demo-only. Implement the provisional defaults in §2.1.1. |
| FR022 | Activate eligible trial | As a new student, I want to test the service before paying. | Show three-day launch trial only when backend confirms eligibility; display start/end, limits and no automatic charge. Prevent multiple claims through server policy; distinguish beta entitlement from launch trial. Handle ineligible/expired status and offer paid plans. Implement the provisional defaults in §2.1.3. |
| FR023 | Review plan order | As a customer, I want to understand what I will pay before authorising payment. | Show selected plan/top-up, server-quoted total, currency, validity, any fees and masked payer number. Require explicit confirmation; stale or changed quotes require review again. Implement the provisional defaults in §2.1.5. |
| FR024 | Mobile Money checkout | As a student, I want to pay with MoMo. | Collect/confirm payer number (may differ from login number), invoke payment adapter via backend, and show provider-approved approval instructions. Never ask for a MoMo PIN or provider OTP in the app. Do not store payment secrets. |
| FR025 | Payment state and reconciliation | As a payer, I want to know whether my payment succeeded without being charged twice. | Represent initiated, pending, successful, failed, cancelled and expired states. Use a stable order/reference and backend idempotency; disable duplicate attempts for unresolved orders. Reopen pending orders and query status on return/refresh. A client callback or local success screen alone must not activate access. Implement the provisional defaults in §2.1.5. |
| FR026 | Confirmed purchase and entitlement | As a customer, I want the plan to become available after payment is confirmed. | After server-confirmed payment, refresh subscription/entitlement; show receipt/reference and Connect action if active. If payment is confirmed but entitlement is pending, explain the delay and offer status refresh/support; do not ask the user to pay again. |
| FR027 | Renew or change plan | As a customer, I want to continue or change my subscription. | Show renewal options and effective dates from backend quote; display whether change takes effect now or next cycle and how balances are affected. Request payment via the same checkout. No automatic recurring MoMo debit unless separately supported and explicitly opted in (not MVP). Implement the provisional defaults in §2.1.1. |
| FR028 | Purchase top-ups or boosts | As a heavy user, I want extra allowance or speed without buying another subscription. | Show eligible add-ons, amount/unit, price, expiry, compatibility and effect on existing plan. Require backend quote and confirmed payment; refresh entitlement and display updated balances. Reject incompatible/expired offers. Implement the provisional defaults in §2.1.2. |
| FR029 | Rollover balance | As a customer, I want to see unused top-up benefits carried forward under my plan rules. | Display base, purchased and rollover balances separately when available; show applicable expiry and consumption rules. Use backend rules only; do not compute eligibility or silently promise indefinite rollover. Implement the provisional defaults in §2.1.2. |
| FR030 | Payment history and receipts | As a customer, I want a record of purchases. | List account-owned transactions with date, amount, state, product and reference; show receipt details for confirmed payments and optional share/copy reference. Provide retry and pagination as needed; never show another account's transactions. |

### 4.5 Usage and devices

| Requirement ID | Description | User Story | Expected Behavior/Outcome |
|---|---|---|---|
| FR031 | Current usage | As a student, I want to know how much allowance remains. | Show authoritative used/remaining allowance, unit, period and last sync time. Display unlimited/fair-use plans accurately; no artificial remaining GB. Clearly label delayed or missing measurements. Implement the provisional defaults in §2.1.1. |
| FR032 | Usage charts and history | As a customer, I want to understand when I use the most internet. | Display daily usage for current cycle and available prior periods with labelled axes, totals and accessible text equivalents. Empty or missing periods remain distinct from actual zero usage. Do not fabricate per-app traffic or count unrelated mobile usage. Implement the provisional defaults in §2.1.5. |
| FR033 | Session history | As a customer, I want to review my managed-network sessions. | List available sessions with site, start/end, duration, usage and status; paginate if needed. Ongoing or delayed records are labelled. Only show user-owned data; never display browsing history or packet content. Implement the provisional defaults in §2.1.5. |
| FR034 | Allowance warnings | As a customer, I want timely notice before running out. | Display backend-provided usage thresholds/expiry alerts in app, with appropriate plan or top-up action. When push is unavailable, retain in-app warning. Avoid duplicate alerts; do not forecast future usage as a certainty. Implement the provisional defaults in §2.1.5. |
| FR035 | View registered devices | As a student, I want to manage my phone and laptop. | Show device labels, status, last activity and registered/allowed count. Mark current device only when known. The Lite and Everyday entitlements allow two devices; Plus allows three; limits are read from backend. Implement the provisional defaults in §2.1.1. |
| FR036 | Register or authorise a device | As a customer, I want to add a phone or laptop to my plan. | Use a backend-issued device identifier/credential or secure short-lived pairing/portal flow, not MAC address or IMEI as a stable identity. Enforce server limits and guide laptop pairing through supported method. If no real mechanism is integrated, show unavailable or simulated mode. Implement the provisional defaults in §2.1.4. |
| FR037 | Remove or replace device | As a customer, I want to recover a slot when I change devices. | Confirm removal, display impact and applicable cooldown/reset policy, submit to backend and refresh count. Explain loss of access for removed device; handle pending revocation and rate limits without claiming instant termination. Implement the provisional defaults in §2.1.4. |

### 4.6 Rewards, support and account settings

| Requirement ID | Description | User Story | Expected Behavior/Outcome |
|---|---|---|---|
| FR038 | Referral invitation | As a satisfied student, I want to invite friends. | Display eligible referral code/link from backend and current terms; copy or open native share sheet only on user action. Apply referral attribution through approved flow; no contact-list access required. Implement the provisional defaults in §2.1.4. |
| FR039 | Rewards and loyalty | As a customer, I want to see earned benefits and why rewards are pending. | Display pending, earned, redeemed and expired rewards with value, expiry and conditions. Show referral qualification and loyalty rules from backend; do not locally grant credits or promise unconfirmed reward amounts. Implement the provisional defaults in §2.1.4. |
| FR040 | Redeem a reward | As a customer, I want to apply eligible credit or a boost. | Show redemption confirmation and eligibility, submit once via backend, then refresh reward and entitlement state. Display failure or pending state without double redemption. Implement the provisional defaults in §2.1.4. |
| FR041 | Help and FAQs | As a student, I want to solve common connection or payment issues myself. | Show searchable or categorised help for login, hotspots, payments, devices and usage. Provide cached essential troubleshooting where feasible and support contact path even without active subscription. |
| FR042 | Create support request | As a customer, I want to report an issue with useful context. | Let user select category, describe issue, optionally attach permitted diagnostic context with consent, and submit via backend. Return ticket reference; handle offline draft/retry without duplicates. Do not send secrets, full tokens or unrelated device data. Implement the provisional defaults in §2.1.5. |
| FR043 | Contact support and track tickets | As a customer, I want to know whether my issue is being handled. | List user-owned tickets and status where available, provide configured support contact (e.g. WhatsApp) and published hours. Never imply 24/7 staffing unless confirmed; offline contact instructions remain accessible. Implement the provisional defaults in §2.1.5. |
| FR044 | Notifications | As a customer, I want to receive relevant service, payment and expiry updates. | Provide in-app notification list with read/unread states; request push permission in context and register/unregister tokens via backend. Route authorised deep links to the right screen; denied push permission does not block core service. Implement the provisional defaults in §2.1.5. |
| FR045 | Profile and preferences | As a customer, I want to update my details and control notifications. | View/edit allowed fields (name, optional email); phone-number change requires re-verification and backend account recovery policy. Persist notification preferences and accessibility/theme preferences if provided. Do not expose admin controls. |
| FR046 | Privacy and account deletion | As a customer, I want to understand and manage my personal data. | Show terms/privacy information and provide an authenticated account deletion/request flow with clear confirmation, subscription implications and retention caveats. Backend handles deletion/retention; do not claim data erased before confirmation. Clear local customer data on completed deletion/logout. |
| FR047 | App-level errors and recovery | As a student, I want to recover when something goes wrong. | Every network-driven screen supports loading, empty, offline, error and retry states where meaningful. User-facing errors are actionable, not raw stack traces. Prevent accidental loss of payment/order context when navigating or restarting. |
| FR048 | Support safe deep links | As a customer, I want to open trusted referral, hotspot and payment-result links. | Validate allowed schemes/hosts and route parameters; require authentication and server authorisation for protected targets. A payment result link triggers status retrieval only. Invalid or expired links show safe recovery. |

## 5. Implementation priorities and milestones

| Phase | Requirements | Definition of done |
|---|---|---|
| P0-A — Foundation | FR001–FR011, FR047–FR048 | Navigation, auth adapter, home states and secure session handling; runnable in demo mode. |
| P0-B — Commercial | FR021–FR028, FR030 | Catalogue, eligible trial, checkout, pending recovery and entitlement refresh work end-to-end with mock adapter; live payments require a backend. |
| P0-C — Connectivity | FR012–FR020, FR031, FR035–FR037 | Discover, select, scan, check eligibility, connect/recover, usage snapshot and two-device policy; real connection acceptance requires authorised infrastructure. |
| P0-D — Support and account | FR041–FR046 | Help, tickets, notifications, profile, privacy and account lifecycle; integration-dependent actions clearly identified. |
| P1 — Extended MVP | FR029, FR032–FR034, FR038–FR040 | Rollover, detailed usage/session reporting, alerts, referrals and rewards; build after core paid access and telemetry are stable. |

P0 is required for the first pilot release unless explicitly waived. P1 is planned for the MVP rollout but must not block a controlled beta. Notifications and diagnostics may start with in-app or backend-independent UI where live integrations are not ready; do not mark live acceptance complete without testing.

## 6. Non-functional requirements

Targets below are proposed engineering acceptance goals, not verified network or commercial service guarantees.

| Requirement ID | Description | User Story | Expected Behavior/Outcome |
|---|---|---|---|
| NFR001 | Platform compatibility | As a student, I want the app to work on common Android and iOS devices. | Use a shared TypeScript codebase with Expo/React Native. Verify supported OS versions against chosen SDK and native dependencies; document tested OS/device matrix. Test actual devices for permissions, portals and reconnection. |
| NFR002 | Performance and data efficiency | As a student with limited bandwidth, I want the app to feel responsive. | Aim for a usable cached/home shell within 2 seconds on a representative mid-range Android test device, excluding remote fetch time; show loading for slow requests. Optimise assets, paginate history and avoid unnecessary polling or background traffic. Record test conditions. |
| NFR003 | Accessibility | As a customer with different accessibility needs, I want usable screens. | Provide screen-reader labels, scalable text, logical focus, adequate contrast (target WCAG AA where applicable), and touch targets around 44 pt iOS/48 dp Android. Status is not conveyed by colour alone; charts have text equivalents. |
| NFR004 | Secure transport and storage | As a customer, I want my account data protected. | Use HTTPS in production and secure OS storage for session credentials. No secrets, service-role keys, payment credentials or OTPs in client code/logs. Account-scoped caches and protected navigation; backend enforces authorisation. |
| NFR005 | Privacy minimisation | As a customer, I want the app to request only necessary data. | No mandatory location, contacts, background tracking, IMEI or unnecessary permissions. Request camera/location/push in context; redact sensitive telemetry and document collection, retention and deletion dependencies. |
| NFR006 | Reliability and transaction safety | As a customer, I want interruptions not to duplicate charges or lose order status. | Use bounded retries for safe reads, explicit timeouts and stable mutation references. Persist unresolved order IDs securely and reconcile with backend on resume. Never blindly retry a payment or redemption. |
| NFR007 | Offline behaviour | As a customer with unstable connectivity, I want clear recovery options. | Detect connectivity changes, label stale snapshots, prevent unauthorised offline transactions, and support safe refresh. A local cached profile is not proof of entitlement. Network operation during cloud outages is the gateway/backend responsibility. |
| NFR008 | Maintainability | As a developer, I want features to be independently testable. | Separate routes/screens, reusable UI, domain models, validation, service interfaces and mock/live adapters. Use strict TypeScript, documented environment setup, linting and automated tests. Avoid duplicate business rules inside UI components. |
| NFR009 | Observability | As a developer, I want to diagnose failures without exposing customer data. | Record sanitised events and correlation IDs for auth, checkout, entitlement, connection and errors. Never log OTPs, tokens, full phone numbers or raw QR payloads. Disable/limit debug logs in production. |
| NFR010 | Localisation and formatting | As a Ghanaian student, I want familiar amounts and dates. | Default to English (Ghana), GH¢/GHS, Ghana number formatting and Africa/Accra display time; store server times as UTC and monetary amounts as integer minor units. Keep user-facing strings centralised for future languages. |
| NFR011 | Environment separation | As a developer, I want safe demo and production builds. | Explicit demo/test/live environments, separate credentials and visible demo label. Fail closed if live integrations are missing; never silently fall back to mock success in production. No real MoMo requests or network configuration changes from demo mode. |
| NFR012 | Release quality | As a customer, I want a stable application. | Build and test both platforms, pass lint/type checks and critical unit/integration tests; document known limitations and verify app-store privacy/permission declarations before release. |

## 7. Technical implementation guidance for the coding agent

**Preferred stack (based on the project direction):** React Native with Expo, TypeScript, Expo Router, and Supabase Auth/PostgreSQL as the planned backend foundation. Use Supabase only through appropriate public client credentials and authorised interfaces. Privileged network, payment and entitlement operations belong to trusted backend endpoints; no privileged credentials in the app. Use a maintained query/cache library or an existing equivalent and a lightweight state approach; avoid introducing multiple competing state libraries. Choose compatible package versions for the installed Expo SDK; do not assume a native feature works in Expo Go. Use development builds if native integrations require them.

**Design direction:** Navy, teal/green, white; clean cards; prominent connection/usage state; four tabs; clear contrast. Use neutral placeholder branding. Suggested initial tokens (not final branding): navy #09283D, teal #087F78, light surface #F4F7FA, ink #10263A, error #B42318. Validate accessible contrast for actual pairings. Do not copy the visual mockup's unverified hotspot names, user details, coverage, data allowances or support claims into live fixtures; use §2.1 for demo values. Use fictional demo sites and profiles.

Suggested structure (adapt to the existing repository; do not duplicate its conventions):

```text
app/                  # Expo Router routes/layouts
  (auth)/             # welcome, login, verification
  (tabs)/             # home, connect, usage, account
  plans/              # catalogue, checkout, result
  devices/            # list, pairing
  rewards/            # referrals, loyalty
  support/            # help and tickets
  settings/           # profile, privacy, notifications
src/
  components/         # shared UI primitives
  features/           # auth, connectivity, billing, usage, devices, etc.
  domain/             # shared types and state machines
  services/           # ports/interfaces and mock/live adapters
  hooks/              # shared hooks
  config/             # env validation, design tokens, feature flags
  lib/                # formatting, storage and helpers
  mocks/              # deterministic non-production fixtures
  tests/              # unit and integration tests (or repo convention)
```

### External dependencies and proposed app-side contracts

These are logical service methods, **not confirmed REST URLs, database schemas, gateway protocols or vendor APIs**. Implement typed interfaces and mock adapters first; map live adapters to approved backend contracts later. Server responses are authoritative, mutations require authorisation, and timestamps should include timezone information. Use an explicit error model such as `code`, `message`, `retryable`, `correlationId`; avoid leaking internal errors.

| Service | App-side operations | Essential response fields / rules |
|---|---|---|
| Auth / Account | requestOtp, verifyOtp, restoreSession, signOut, getProfile, updateProfile, requestAccountDeletion | Stable user ID, masked/normalised phone as needed, session expiry, profile and consent version; sensitive tokens managed by auth adapter. |
| Catalogue / Entitlement | listPlans, listAddOns, getEntitlement, getTrialEligibility, claimTrial | Plan ID, display name, price in minor units, GHS, duration, allowances, fair-use/speed rules, device limit; entitlement state, start/end, balances, last updated. |
| Orders / Payments | createQuote, createOrder, initiatePayment, getOrderStatus, listPayments | Quote ID/expiry, order ID, idempotency reference, server total, provider state, entitlement activation state, receipt/reference. Backend verifies provider webhooks. |
| Hotspots / Access | listHotspots, resolveQr, checkAccess, beginAccess, getAccessSession, endAccess | Site ID, area, SSID, coordinates if provided, availability, access decision/reason, approved connection instructions, session ID/state and verification time. |
| Device pairing | listDevices, beginPairing, completePairing where supported, revokeDevice | Opaque device ID, friendly label, status, last activity, current-device indicator, policy/limits, short-lived pairing instructions. |
| Usage / Diagnostics | getUsageSummary, listUsagePeriods, listSessions, runDiagnostic via approved adapter | Allowance/usage in defined units, time window, last sync, session entries, diagnostic result/units and timestamps. No device-wide usage claims. |
| Rewards | getRewards, getReferral, redeemReward | Reward IDs, state, value, validity, qualification terms, server-confirmed redemption outcome. |
| Support / Notifications | listHelp, createTicket, listTickets, listNotifications, markRead, setPreferences, registerPushToken | Ticket reference/state, approved contact, notification ID/type/target, preference state; user-authorised access only. |

### Domain states

- **Auth:** signed_out, requesting_code, awaiting_code, verifying, signed_in, expired, error.
- **Entitlement:** none, trial, active, expired, suspended, unknown. Billing/order status is separate; do not conflate a pending payment with an active plan.
- **Order:** quoted, initiated, pending, succeeded, failed, cancelled, expired. Entitlement activation: pending, active, failed/needs_support. Use adapter mapping if backend uses other names.
- **Access:** offline, other_network, detected, ineligible, joining, authorising, verified_connected, unknown, error. Show the strongest currently supported evidence, not a guessed state.
- **Device:** pending, authorised, revoked, unknown. A device ID is not by itself proof of authority.

## 8. Acceptance scenarios and test coverage

| Test ID | Scenario | Expected outcome |
|---|---|---|
| AC001 | First open, invalid phone, wrong/expired OTP, resend, valid OTP | Correct errors/cooldown, no duplicate account, authenticated home reached only after verification. |
| AC002 | App restarts with valid session, then session revoked | Restore only valid session; protected data disappears after logout/revocation; other accounts cannot see cached private state. |
| AC003 | New user with no plan; eligible vs ineligible trial | Correct call to action; trial duration from service; duplicate/ineligible claim rejected by adapter/backend. |
| AC004 | Compare plans, price changes before purchase | Server quote governs total; require new confirmation on changed/expired quote. |
| AC005 | MoMo pending, app closed, then success confirmed | Resume existing order; no second charge; activate display only after authoritative entitlement refresh. |
| AC006 | Payment declined, or payment confirmed but entitlement delayed | Show separate recovery states and support reference; do not request new payment for an already confirmed order. |
| AC007 | Location denied, no nearby sites, valid/invalid QR | Manual search works; invalid QR never opens arbitrary links; no false signal strength or coverage. |
| AC008 | Eligible plan and supported hotspot; OS prompt cancelled; unauthorised portal | Show joining then verified connected only after confirmation; cancellation/denial provides recovery; no fake success. |
| AC009 | Device cap reached; pair laptop; remove device | Server decision respected, clear confirmation and refreshed count, no assumed network revocation before confirmation. |
| AC010 | Usage data delayed, unavailable or unlimited plan | Correct labels and timestamps; no invented zero/remaining data; offline snapshot clearly marked. |
| AC011 | Top-up purchase and rollover expiry | Valid quote, confirmed payment, correct server balance; no duplicate add-on or locally invented rollover. |
| AC012 | Referral pending, qualified, redemption retry | Authoritative status shown; no duplicate credit or local reward grant. |
| AC013 | Push denied; support request interrupted; invalid deep link | Core app usable; support retry safe; untrusted route rejected; no token/OTP leakage. |
| AC014 | Screen reader, larger text, small Android screen and slow network | Primary actions accessible; no clipped essential text; loading and retry remain usable. |
| AC015 | Demo vs live missing configuration | Demo clearly identified, no real payment or network changes; live mode fails closed. |
| AC016 | Real beta site with two devices, payment and reconnect | End-to-end test on physical Android/iOS devices and authorised infrastructure; record actual network/OS limits before declaring production readiness. |

### 8.1 Numeric acceptance cases (provisional baseline)

| Test ID | Scenario | Expected outcome |
|---|---|---|
| AC017 | Plan catalogue and quote values | Lite 3900, Everyday 6900, Plus 9900 pesewas; exact 20/50/100 GB; correct speed and device limits. A changed quote requires review. |
| AC018 | Quota and expiry boundaries | 50 GB Everyday becomes exhausted at 50,000,000,000 accounted bytes; ordinary access denied with recovery path; renewal at exactly 30 days follows server effective dates. |
| AC019 | Top-up and rollover | Buy 10 GB for 2000 pesewas, use 3 GB, renew on time: 7 GB eligible rollover; next cycle expiry removes unused rollover. Without renewal none carries; carry max 10 GB. |
| AC020 | Speed boost | Lite cap becomes 20/10 Mbps for at most 2 hours after confirmed activation; no data added; cannot stack; reverts at expiry or cycle end. |
| AC021 | Trial and founding offer | Trial 72 hours / 3 GB and beta 7 days / 10 GB; no overlapping or repeat trial; founding Everyday GH¢59 for two eligible paid cycles then GH¢69 under baseline catalogue. |
| AC022 | Referral, loyalty and device limits | Qualified referral grants 2 GB each after 7 days, capped at five qualified referrals/30 days; 3 consecutive paid cycles grant 3 GB; third registered device rejected for Everyday, permitted for Plus; third replacement within 30 days requires support. |
| AC023 | Timeout, stale status and reminders | Quote expires after 10 minutes, pending payment remains reconcilable after local timeout; no duplicate charge; connection unknown after 60s without fresh verification; usage snapshot marked stale after 5 minutes; alerts once per threshold. |
| AC024 | Change configuration without UI edits | Change Everyday to 7500 pesewas and 60 GB in demo config; catalogue, checkout and new entitlements reflect values without screen changes; existing purchased entitlement unchanged; live mode cannot load demo defaults. |

## 9. Agent working instructions and definition of done

1. Inspect the repository first (if present). Preserve existing stack/conventions unless incompatible; document material deviations. Do not overwrite unrelated work.
2. Create a requirement-to-task map and implement in the P0/P1 order above. Keep stable IDs in task notes and tests; do not silently change requirements.
3. Build shared types, navigation and visual primitives before feature screens. Implement deterministic mock service adapters with configurable success, pending, failure, offline and device-limit scenarios. Use §2.1 and the companion `pilot-config.json` as the numeric baseline; never place commercial constants in components. Use synthetic data only.
4. Implement core app flows end-to-end, then add live adapters only when approved contracts, credentials and test environments are available. Do not invent a backend, create unauthorised third-party resources, or bypass OS/network restrictions. If an integration is blocked, leave a typed interface, explicit unavailable state and integration TODO.
5. Keep `.env.example` with placeholder public variables, never real secrets; document setup, run/test commands, environment selection, demo credentials or synthetic OTP flow, and integration prerequisites. A synthetic OTP must be accepted only in demo/test, never in live builds.
6. Add automated tests for domain rules, state transitions and adapters, plus critical UI flow tests. Run typecheck, lint and tests after each milestone. Test on both platforms where available; record what was not tested.
7. A feature is complete only when its requirement behaviour, relevant error/empty/loading states, accessibility and tests are implemented. Distinguish demo acceptance from live acceptance. Provide a final traceability checklist with implemented/blocked/deferred status for every ID and evidence of commands actually run.

## 10. Open decisions and live integration blockers

| Item | Required decision or evidence |
|---|---|
| Branding | Final company name, logo, typography and design assets. |
| Commercial terms | Section 2.1 is implementable now in demo/test. Validate student research, commercial bandwidth quotes, actual plan limits, trial and rollover terms, reward policy, tax/fees and support hours before real sales. |
| Auth | Approved OTP/SMS provider and production session/recovery configuration. |
| Payments | Approved Ghana MoMo provider, backend checkout/webhook/reconciliation contract and sandbox credentials. |
| Network access | Hotspot catalogue, captive portal/authorisation contract, platform-specific joining capability, gateway accounting and real device pairing method. |
| Regulatory and privacy | Appropriate authorisation and provider agreements before commercial service; customer terms, retention/deletion policy, privacy notices and release review. |
| Validation | Beta site and test devices; real acceptance of coverage, payment, usage accuracy, latency and reconnection. |

Do not block UI prototyping on these open decisions. Do block real billing, real network authorisation and production launch where the corresponding prerequisites have not been met.
