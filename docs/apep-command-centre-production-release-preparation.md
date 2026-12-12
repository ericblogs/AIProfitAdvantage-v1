# APEP Business Command Centre — Production Release Preparation

**Status:** Release preparation branch only. Not deployed.  
**Prepared:** 12 December 2026  
**Source repositories:** `ericblogs/APEP-Command-Centre-QA` (application under development) and `ericblogs/AIProfitAdvantage-v1` (existing public production website).  
**Production Supabase project:** `ccxxokxkxhakwwzqwqgn`  
**QA Supabase project:** `bivuicydbggfpsdtcziy`

## 1. Release objective

Deliver the Business Command Centre as a separate, authenticated APEP application while preserving the existing public APEP education website and its live services. The Command Centre must use the production Supabase project, production-only configuration, reviewed database migrations and production Edge Functions. QA data, identities, credentials, guards and test fixtures must never be carried into production.

## 2. Confirmed source assessment

- The QA repository contains the larger owner workspace: business and branch profiles, catalogue, procurement, stock ledger, POS, manual payment records, journals, transfers, adjustments, tasks, alerts, reports, knowledge and audit history.
- The QA frontend is explicitly pinned to the QA Supabase project. It must not be made production-ready by a search-and-replace of project URL or publishable key.
- The production repository's existing `/command-centre/index.html` is only a small QA-gated analysis placeholder. It is not the full owner workspace and is also pinned to QA.
- The existing public website is a separate static education/marketing site. Its current production files and services must be preserved.
- The QA README explicitly records missing workflows and outstanding acceptance: staff memberships/delegated permissions, customer/CRM workflows, AI provider integration, payment-provider integrations, complete finance/accounting, browser sign-in and tenant-isolation checks, and other stock-path tests.
- QA manual payment entries are records of money already received. They are not Paystack/PayPal checkout, settlement confirmation or automated payment collection.
- The QA source and migration history are project-specific. Do not replay the entire QA migration history in production.

## 3. Verified Supabase service inventory

A fresh read-only inventory was completed for both Supabase projects.

- Production currently has 22 active Edge Functions. These include the existing Academy/Growth, digital-product entitlement, Paystack and PayPal payment services.
- QA currently has 9 active Edge Functions. Seven are Command Centre/QA-specific: `apep-staff-workspace`, `apep-ai-business-command-centre-ui`, `apep-business-staff-auth`, `apep-owner-subscription-checkout`, `apep-u1-identity`, `apep-ai-business-command-centre` and `apep-certificate-verify`.
- QA also has `initialize-paystack-product-payment` and `initialize-paypal-product-payment`, which share names with production functions. Same-name functions in different projects are not proof of identical source, configuration, secrets, or behaviour. Do not overwrite the existing production payment functions as part of this release.
- The Command Centre-specific functions are not present in the production function inventory. They require source review, dependency mapping, secret inventory and production-safe deployment packages before use.
- Production and QA migration histories are separate. QA includes many later operational migrations for stock costing, returns, staff permissions, nearby leads, subscription enforcement and support. They must be reconciled by schema object and dependency, not copied by timestamp or name.

**Function release rule:** deploy only the minimum reviewed Command Centre functions. Preserve the current production payment functions and their secrets. Do not copy QA secrets or publish secret values in source control or this document.

## 4. Hosting and application boundary

**Proposed architecture:** deploy the Command Centre as its own Cloudflare Pages application, separate from the existing public website and separate from the QA Pages project. Keep the current public website deployment and its root routes unchanged. Use a dedicated production application hostname only after the final hostname and DNS change are reviewed and approved.

- Existing public website: `https://www.aiprofitadvantage.online/` — preserve.
- Existing QA app: `https://apep-command-centre-qa.pages.dev` — keep isolated and clearly labelled QA.
- Production app: dedicated Cloudflare Pages project and hostname — not yet created or connected.
- Never point the QA Pages project at production credentials.
- Never place Supabase secret/service-role keys in browser code, static assets, repository files, build output or public environment variables.

## 5. Production identity and access requirements

The production implementation must enforce access in the database and backend, not only in the interface.

- Business owners authenticate and see only businesses they own or are explicitly authorised to manage.
- APEP platform administration is a separate, explicitly granted platform role. Business ownership must not imply platform administration.
- Staff access must use owner-created staff identities/usernames and scoped permissions. Do not require staff to supply personal email addresses or personal phone numbers as a condition of ordinary staff access.
- Agent and affiliate are the same qualified account/dashboard experience, with access determined by the approved qualification and role rules.
- Business-owner subscription expiry must enforce the agreed access policy: reminder warnings one week before expiry, a one-day grace period, then workspace lock and renewal route. Re-entry follows verified payment and APEP admin approval. No unverified client-side payment state may grant access.
- No public self-registration, privilege escalation, cross-business data access or staff permission defaults may be introduced without approved backend controls and acceptance tests.

## 6. Database migration reconciliation

Before any production SQL is applied:

1. Export/read the complete ordered migration lists from both Supabase projects and map each QA migration to its purpose, dependencies and production equivalent.
2. Identify which tables, enums, functions, triggers, RLS policies, grants and private-schema functions already exist in production.
3. Exclude QA-only user IDs, allowlists, synthetic fixtures, test-only guards, QA certificate verification settings, and any migration whose assumptions do not hold in production.
4. Rebuild a minimal, ordered production migration set with idempotency and rollback/recovery notes. Do not blindly copy the QA migration ledger or mark old migrations as applied.
5. Review every security-definer function, search path, owner check, role grant, RLS policy and exposed schema.
6. Verify production backups/recovery options and execute the reviewed migrations only in a controlled maintenance window after explicit approval.
7. Confirm migration history and schema state after execution before deploying the production app.

**Current status:** production migration set has not yet been generated or applied. The complete per-migration dependency mapping is still required.

## 7. Release scope and acceptance gates

### Required for a controlled first production release

- Production authentication, account recovery and platform-owner role protection.
- Business owner isolation and negative cross-tenant access tests.
- Business profile, branches, catalogue and audit history.
- Core procurement, posted stock ledger, POS sale completion and stock movement integrity.
- Manual payment recording clearly labelled as management records, with balanced journals and outstanding balances.
- Transfers, adjustments and reversals with idempotency, stock sufficiency and owner checks.
- Tasks, alerts, reports and approved knowledge records.
- Subscription access enforcement and verified renewal/approval path.
- Mobile-friendly owner and staff workflows, accessible keyboard interaction and usable error handling.
- Production monitoring, backup/recovery and documented rollback procedure.

### Explicitly not represented as complete

- Automated Paystack/PayPal collection, webhooks, settlement confirmation or refunds.
- CRM/customer messaging, campaign publishing, bulk email or social publishing.
- Full statutory accounting, tax compliance or audited financial statements.
- Complete AI provider integration or automated business actions.
- Offline desktop continuity. This remains a separately designed capability; the web app remains online-dependent until an offline-capable desktop/PWA architecture is implemented and tested.
- Any workflow that is not present in the source and verified end-to-end.

## 8. Evidence required before production traffic

- A clean production build from the reviewed release branch with a recorded commit and reproducible build instructions.
- Two or more synthetic production-test identities in a controlled test tenant, with verified tenant-isolation denial cases.
- Authenticated browser acceptance for owner and staff flows on mobile and desktop.
- Verified subscription expiry/renewal gates and role separation.
- Database integrity checks for stock, sales, payment records, journals and reconciliation.
- Edge Function authentication and permission tests.
- No QA project URL, QA user ID, test certificate, QA-only flag or QA credential in production build output.
- Successful Cloudflare preview and production deployment checks, plus smoke tests of the existing public website.
- A rollback plan that restores the prior production route/build without deleting business records.

## 9. Execution order

1. **Source freeze and inventory:** identify the exact QA application commit, full source tree, migration list, Edge Function list and build/deployment commands.
2. **Production architecture package:** finalize hosting boundary, identity model, subscription gate, production environment variables and backend dependency map.
3. **Migration package:** create a clean production-only migration sequence and security review.
4. **Release branch implementation:** adapt the full application for environment-based configuration, remove QA-only assumptions, add missing approved production gates, and create reproducible build output.
5. **Focused release acceptance:** execute only the outstanding high-risk checks listed above. Do not repeat already evidenced transaction tests without a specific reason.
6. **Production deployment:** after explicit go/no-go review, deploy the separate Cloudflare Pages app, configure the approved hostname, apply reviewed migrations and deploy reviewed functions.
7. **Post-release verification:** confirm login, tenant isolation, subscription enforcement, core workflows and existing public website availability.

## 10. Change-control boundary

This branch and document are preparation only. No production database, migration, Edge Function, authentication setting, secret, customer record, public website, DNS record, Cloudflare production project or live payment configuration has been changed. Do not merge this plan into the production default branch or deploy it as application code. Production mutations require a reviewed release package and the owner's explicit approval at the point of execution.


## 11. Source-level review of QA backend functions

A read-only source review was completed for the QA staff workspace, staff authentication, subscription checkout, AI Command Centre and identity functions.

- `apep-business-staff-auth` is deployed as version 4 with platform JWT verification disabled because it implements its own login/create broker. Its current source deliberately returns HTTP 409 for both staff login and staff creation. The older username-to-email bridge below that guard is not the approved staff identity implementation. Production must not enable this function by simply removing the guard.
- `apep-staff-workspace` is version 10 with JWT verification enabled. It creates a service-role client for controlled staff operations and performs owner, subscription, business, staff membership, branch and permission checks in the function. Its complete action surface and every service-role write still require security review before a production port.
- `apep-owner-subscription-checkout` is version 4 and contains QA-specific checkout assumptions, including QA order-reference prefixes, QA payment metadata and test-mode credential checks. It is not production-ready and must not be deployed unchanged. The existing production Paystack/PayPal services must remain untouched.
- `apep-ai-business-command-centre` is version 6 and hardcodes a single QA user ID as its access gate. Its responses are template/mock workflows; the source explicitly states that it makes no external model calls. It is not a production multi-tenant AI service and must not be made public by removing the QA allowlist.
- `apep-u1-identity` verifies a confirmed-email Supabase Auth session and does not itself grant roles or replace RLS. It does not implement the agreed username/password staff login.
- The separate `apep-ai-business-command-centre-ui` function serves a QA-only HTML page and embeds QA project configuration. It is not the production owner workspace.

### Resulting implementation blockers

1. The approved no-personal-email/no-personal-phone staff identity broker needs a production-safe implementation and review. The deployed QA broker is intentionally paused.
2. Subscription checkout needs a production-specific flow aligned to the live Paystack setup, verified webhook/transaction confirmation, and administrator approval before restoring workspace access. QA references and test-mode assumptions must be removed without modifying existing product checkout services.
3. The AI Command Centre needs a proper role/tenant authorization model and real provider integration with secrets held server-side. Current QA mock responses must remain labelled as mock and must not be represented as production AI capability.
4. The service-role staff workspace function requires action-by-action authorization review, explicit CORS origins, audit coverage and tests for every privileged write.

These are source-level findings, not speculative feature requests. They explain why the QA functions cannot safely be copied into production as-is. No function was deployed or modified.
