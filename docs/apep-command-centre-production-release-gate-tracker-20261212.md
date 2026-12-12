# APEP Business Command Centre production release gate tracker

**Checkpoint:** 12 December 2026  
**Status:** PRODUCTION RELEASE HOLD  
**Prepared from:** live read-only Supabase catalog/ledger checks, GitHub source review, owner approval register and Agent Operating Guide.  
**No production changes were made.**

## 1. Gate summary

| Gate | Status | Evidence / reason |
|---|---|---|
| Environment isolation | PASS | QA `bivuicydbggfpsdtcziy` and production `ccxxokxkxhakwwzqwqgn` remain separate. No production DDL, function, Auth, secret, payment, DNS, website or customer-data change was made. |
| QA migration source history | BLOCKED | 124 applied QA ledger entries vs 104 numbered SQL files on the best candidate branch. Only 28 exact version+name filename matches; 67 same-name/different-version, 1 same-version/different-name, 5 near-name candidates, 1 task proposal only, 22 no matching source. Candidate branch is draft PR #21, not merged. |
| Production schema baseline | BLOCKED | QA has 79 tables; production 55; 12 shared, 67 QA-only and 43 production-only. No same-named production Command Centre business/branch/stock/POS/staff/subscription/support/task object families. Existing AI, referral, lifecycle, digital-product, forum and marketplace objects require object-level reuse review. |
| Database default table ACL | BLOCKED | Public-schema default table ACLs grant broad privileges to anon and authenticated for future tables in both projects. RLS does not govern TRUNCATE. |
| Database default function ACL | BLOCKED | Public-schema default function ACLs grant EXECUTE to anon and authenticated. Function-level grants and SECURITY DEFINER authorization require review. |
| Data API private schema exposure | OPEN | QA anon has no USAGE on `private`, but authenticated does. The SQL session returned NULL for PostgREST `pgrst.db_schemas`; the effective exposed-schema list remains unverified. Confirm `private` is absent in Supabase API settings. |
| Staff username/password identity | BLOCKED | QA staff broker deliberately returns HTTP 409 for login/create. Approved username-only design has no personal email requirement; QA identity table has nullable phone fields that must not become required. Keycloak/Supabase OIDC PoC is design-only. |
| Staff workspace authorization | BLOCKED | `owner_set_permissions` lacks package/seat/module entitlement checks and AAL2 step-up; CORS is wildcard; stock adjustment auto-posts without D-47 approved threshold/independent approval; reports intentionally return 409 pending business scoping. |
| Business subscription and renewal | BLOCKED | QA checkout requires Paystack test key and Turnstile. Latest owner direction is 7-day warning, 1-day grace, then normal workspace lock/renewal redirect until APEP admin verifies and restores. Earlier 3-day grace entry is historical; view/export after expiry remains unresolved. |
| Agent/Affiliate | BLOCKED | Qualified Agent/Affiliate should share the same qualified dashboard and not pay business-owner annual subscription. Exact resource/action/territory permission schedule remains open. Applicants remain self-only. |
| AI Team | BLOCKED | Production AI function has a real provider-call path but is user/conversation-scoped, not business/branch/staff-scoped; provider configuration presence was not checked. QA AI Command Centre is mock-only. |
| Public storefront/order RPC | BLOCKED | QA public order function validates storefront/product/price/stock but has no explicit CAPTCHA/rate-limit/idempotency control in its definition. Add anti-abuse before production. |
| CI and replay validation | BLOCKED | Draft PR #21 reports GitHub Actions jobs failing before any job step starts (`runner_id: 0`). SQL replay and Cloudflare QA deployment were not verified. No complete clean replay is certified. |
| Existing production payments | PROTECTED | Production Paystack/PayPal product-payment functions remain unchanged. QA versions are different and must not replace them. |
| Data retention/export | OPEN | D-18 framework is approved, but category-specific retention, export and post-expiry view/export details remain incomplete. |

## 2. Required decisions and controls

### Owner confirmation required
1. Resolve the conflict between the later one-day workspace lock/renewal redirect and the earlier approved Business Owner view/export entitlement after expiry.
2. Confirm the final package commercial amounts, included seats and feature allowances against the owner-approved package/entitlement matrix. QA hard-coded package amounts/seats are not assumed to be final.
3. Approve the exact qualified Agent/Affiliate action and territory scope, while retaining the self-only Agent Applicant boundary.
4. Approve any numeric sensitive-action thresholds. D-47 approves measurement principles only; unset limits mean hold/escalate.

### Technical/security gates
1. Review/correct database default table and function ACLs in an isolated environment; preserve legitimate public SELECT routes and explicitly grant only required operations.
2. Verify QA private-schema non-exposure in Supabase Data API settings.
3. Reconcile all 124 QA migration sources and test a new production-specific baseline on a disposable database. Do not replay QA history into production.
4. Add package entitlement and AAL2 to owner permission grants; use an origin allowlist; hold stock adjustments for independent approval until thresholds are approved.
5. Design username/password staff identity with no required personal email/phone, global employee identity, temporary-password expiry/first-login change, recovery, session revocation and TOTP AAL2. Do not enable the fail-closed staff broker until complete.
6. Add tenant/business/branch/staff permission checks to AI execution and audit.
7. Add anti-abuse controls to public storefront order submission.
8. Complete negative tenant tests, function authorization tests, clean replay, rollback and CI evidence.

## 3. Ordered next work

1. Complete the database ACL and function-exposure review, including exact object-creating roles and PostgREST exposed schemas. Prepare a source-only least-privilege proposal.
2. Recover and reconcile missing QA migration source evidence. Validate only on a disposable PostgreSQL database.
3. Correct and test the QA staff authorization issues without enabling staff login.
4. Build the minimal production-specific owner/business/branch/subscription baseline and function package.
5. Integrate existing production AI/referral/digital-product/forum systems only after tenant-scope and event-contract review.
6. Complete production security, business, accounting/tax and privacy reviews.
7. Obtain explicit owner approval for the production migration, secrets, function deployment, payment/renewal configuration, DNS and customer-facing release.

## 4. Release rule

Production remains on HOLD until all critical gates are evidenced as passed and the owner separately approves the specific production actions. A successful QA browser session or a deployed QA Pages site is not a production release certificate.

No production migration, Edge Function deployment, Auth setting, secret, payment setting, DNS record, website route, publication, customer communication or customer-data operation was performed in this checkpoint.

## 5. ACL follow-up checkpoint (12 December 2026)

A fresh read-only QA catalog query confirmed the exact public-schema default ACL rows for both object creators, `postgres` and `supabase_admin`:

- Tables: anon and authenticated inherit SELECT, INSERT, UPDATE, DELETE, TRUNCATE, REFERENCES, TRIGGER and MAINTAIN.
- Sequences: anon and authenticated inherit USAGE, SELECT and UPDATE.
- Functions: anon and authenticated inherit EXECUTE.

The QA schema privilege check found anon has no USAGE on `private`, while authenticated does. The SQL session returned NULL for `current_setting('pgrst.db_schemas', true)`; this does not disclose the effective PostgREST exposed-schema list. The API settings still need direct verification, and `private` must remain unexposed.

A source-only proposal was added to the existing release-preparation branch: [APEP least-privilege default ACL proposal](apep-command-centre-least-privilege-default-acl-proposal-20261212.md). It documents the target default-deny posture, a non-executable SQL template, positive/negative disposable-database tests, and change-control gates. It intentionally does not change PUBLIC function defaults or existing object grants before their contracts are mapped.

No QA or production ACL, grant, policy, function, API setting, secret, payment setting, customer record or deployment was changed. Production remains on HOLD.
