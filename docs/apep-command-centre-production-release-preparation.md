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


## 12. Live QA-versus-production inventory — 12 December 2026, 08:06 WAT

This is a fresh, read-only snapshot from the Supabase project APIs and PostgreSQL catalog metadata. It supersedes older function and migration counts in this document where the values differ. No row contents, credentials, secret values or customer data were retrieved.

### 12.1 Migration history

| Environment | Project reference | Recorded migrations | Latest recorded migration |
| --- | --- | ---: | --- |
| Certification QA | `bivuicydbggfpsdtcziy` | 124 | `20261212010350_apep_qa_staff_task_management` |
| Production | `ccxxokxkxhakwwzqwqgn` | 122 | `20261009150008_revoke_anon_access_from_private_ai_tables` |

The similar totals do not mean the histories are equivalent. QA includes the separate Business Command Centre business foundation, purchasing, stock, POS, financial journals, returns, staff, tasks, subscriptions, support and agent/lead work. Production's recorded history is for the existing Academy, Growth, AI services, provider marketplace, forum and digital-product platform. Do not replay, copy or mark either history as applied in the other project.

### 12.2 Edge Function inventory

| Environment | Active functions |
| --- | ---: |
| Certification QA | 9 |
| Production | 23 |

The seven QA Command Centre-specific functions are:

- `apep-business-staff-auth` — version 4; JWT verification disabled because it is a custom broker. Its deployed source deliberately returns HTTP 409 for both staff login and staff creation until the approved no-personal-email/no-personal-phone identity design is implemented.
- `apep-staff-workspace` — version 10; JWT verification enabled. It uses the service-role client for selected staff operations. Its action-by-action authorization, origin allowlist, audit and least-privilege design require a complete production review.
- `apep-owner-subscription-checkout` — version 4; QA-only Paystack test-key requirement, QA order-reference and metadata assumptions. Not deployable unchanged.
- `apep-ai-business-command-centre` — version 6; hardcoded single QA user gate and mock/template responses. No real AI model calls. Not a production multi-tenant AI service.
- `apep-u1-identity` — version 1; verifies an ordinary confirmed-email Auth session. It does not grant roles or implement the staff username/password flow.
- `apep-ai-business-command-centre-ui` — version 3; serves a QA-only page with QA configuration.
- `apep-certificate-verify` — version 4; QA certificate verification service. It is not a substitute for the separate production certificate-verification route.

The two QA product-payment initializer functions have the same names as production functions, but their versions and source hashes differ. Production currently has `initialize-paystack-product-payment` version 25 and `initialize-paypal-product-payment` version 38; QA has version 4 of each. Preserve all existing production payment functions and their configuration. No function was deployed, replaced or changed.

### 12.3 Database object comparison

The QA catalog contains the Command Centre operational object families, including:

- Businesses, branches, profiles and business audit history.
- Business products, suppliers, purchase orders, goods receipts and stock locations/movements/transfers/adjustments.
- POS sales, sale lines, payment records, inventory valuation and financial journals.
- Storefronts, store items, marketing workspaces, drafts and offers.
- Staff identities, memberships, branch access and permissions.
- Customer/supplier returns, owner subscriptions, subscription orders and audit.
- Agent accounts, lead locks/export history and referral attribution.
- Support tickets, messages and events, plus task events.

The production catalog does not currently show the corresponding Command Centre business-owner, branch, purchasing, stock-ledger, POS, staff-membership, owner-subscription, support-ticket or task-event tables. Production does contain separate Academy/Growth, digital-product, provider-marketplace, customer-follow-up and AI-service objects. Similar business terminology or existing `apep_*` tables must not be treated as schema equivalence.

QA also contains synthetic/test records. They are evidence fixtures only and must not be copied to production.

### 12.4 Security-advisor findings checked against effective grants

The Supabase table inventory flagged RLS-disabled tables:

- QA: `private.apep_legacy_qa_owner_access` and `private.certificate_verification_rate_limits`.
- Production: `private.provider_governance_audit`.

A separate read-only PostgreSQL privilege check found no anon schema usage or table privileges on these objects. Authenticated users have private-schema USAGE in QA but no SELECT/INSERT/UPDATE table privileges on the two flagged QA tables. In production, anon and authenticated users have no private-schema USAGE and no table privileges on the flagged production table.

These findings do not establish public table access. They remain defense-in-depth and security-review items because RLS is disabled. Do not automatically enable RLS or add policies without first reviewing the intended trusted access path and required policy design. No RLS setting or grant was changed.

### 12.5 Release disposition

- The production Supabase project remains the existing Academy/Growth environment; it is not yet provisioned for the Command Centre.
- The current QA schema and function inventory is not a production migration package.
- The staff login broker is deliberately fail-closed; the staff workspace privileged action surface needs review; subscription checkout is test-only; and the AI Command Centre is mock-only.
- The two existing production payment initializers must remain untouched.
- The dedicated production Cloudflare Pages project and hostname remain uncreated/unconnected.
- No production migration, function deployment, Auth setting, secret, payment setting, DNS record, website route or customer data was changed.

### 12.6 Next engineering step

Prepare a migration-by-migration production crosswalk from the exact QA migration sources to the live production catalog. For each migration, record its objects, dependencies, production overlap, QA-only assumptions, security implications and disposition: reuse existing production object, create a new production object, exclude from release, or unresolved pending source recovery. Then build the minimal ordered production migration set from reviewed source, not from the QA migration ledger. Keep it as source only until separately reviewed and approved.



### 12.7 Migration-source provenance limitation

The available QA static-audit report, `MIGRATION-STATIC-AUDIT-RESULTS-20261209.md` (updated 10 December), is a historical reconciliation snapshot. It covers 80 applied QA ledger entries and 62 numbered SQL source files at that time. It reports 21 ledger entries without a matching filename, 39 same-name/different-version entries, one same-version/different-name entry, and 18 recovered SQL archive files. The report explicitly states that clean replay and production readiness were not certified.

The current live QA migration API now returns 124 entries, including later subscription, support, staff identity and task-management migrations. The historical 80-entry crosswalk must not be treated as a complete mapping of the current 124-entry ledger. Its unresolved 21/39 counts are historical findings, not current totals.

Before a production migration set can be drafted, rebuild the source-to-ledger crosswalk against all 124 current entries. Keep separate columns for: exact original applied SQL recovered; exact source file available but not independently proven to match applied SQL; later patch or catalog corroboration only; proposal-only; and source missing. Do not use a later migration, a proposal, or a matching filename as a substitute for missing applied SQL. No reconstructed migration is to be placed in the executable numbered migration directory or applied to either Supabase project.



## 13. Complete 124-entry QA migration source crosswalk — 12 December 2026

A fresh filename-level reconciliation was completed against the live QA migration ledger (124 entries) and the most complete inspected source branch, `qa/nearby-lead-contact-details-20261211` (104 numbered SQL files, branch commit `b057346b02a6805b447f5c826de1bae9ae8708f1`). That branch is associated with draft PR #21 and is not merged. The crosswalk is saved separately:

[APEP Certification QA 124-entry migration source crosswalk](apep-command-centre-qa-124-migration-source-crosswalk-20261212.md)

### 13.1 Current filename-level result

| Classification | Entries |
| --- | ---: |
| Exact version and name filename match | 28 |
| Same name, different version prefix | 67 |
| Same version prefix, different name | 1 |
| Near-name candidate only | 5 |
| Proposal only, not applied source | 1 |
| No matching source file found | 22 |
| **Total** | **124** |

These are candidate filename relationships only. The 28 exact filename matches are not automatically certified as exact original applied SQL. The 67 same-name/different-version candidates are not proof of original migration identity. The repeated ledger migration names need version-specific provenance. The task-management SQL on its separate branch is explicitly proposal-only.

The 5 near-name candidates consist of the customer-return discount/tax guard and four support workflow files whose candidate names omit the QA suffix and whose source timestamps differ. The 22 no-match entries include older certification/forum/product catalogue and Command Centre foundation gaps, two subscription authorization/scope entries, and the latest task-management entry.

### 13.2 Source branch and deployment evidence

The 104-file candidate branch is not merged. Draft PR #21's latest description records GitHub Actions jobs failing before any job step starts (`runner_id: 0`); SQL replay checks and Cloudflare QA deployment were therefore not verified. Do not treat branch presence, a successful Vercel preview, or an unexecuted workflow as evidence that the latest source was tested or deployed.

The separate staff authentication Keycloak + Supabase Auth document is a design specification only. It explicitly prohibits provider configuration, secret creation, staff identity migration and deployment without separate review and approval. No Keycloak realm, client, provider, user, service account, host or secret has been created.

### 13.3 Production overlap

The 122-entry production migration ledger shares only one migration name with the 124-entry QA ledger: `establish_forum_schema_and_rls` (QA version `20260904203014`; production version `20260905045948`). Do not add a duplicate forum migration. No QA Command Centre migration name is already recorded in production history.

The live schema inventory shows 79 QA tables and 55 production tables. The Command Centre-specific business, branch, purchasing, receipt, stock, POS, financial, storefront/marketing, staff, agent, owner-subscription, support and task object families have no same-named production table equivalents in the inspected production inventory. This does not rule out differently named equivalent functionality; compare object definitions and application contracts before proposing a new object.

### 13.4 Release disposition

The source crosswalk is now available, but it is not a production replay package. Do not copy the QA migration directory or alter either migration ledger. The next deliverable is a production-only object manifest for the minimum owner workspace release, with object-level evidence, existing-production equivalence, dependencies, RLS/grants, and tests. Only after that review may a minimal new production baseline be drafted and validated on a disposable isolated database.

No production database, function, Auth setting, secret, payment service, website, DNS, route, customer record or deployment was changed.


## 14. Production object manifest and effective grant review — 12 December 2026

A first object-level manifest is now saved at [APEP Business Command Centre production object manifest](apep-command-centre-production-object-manifest-20261212.md).

The live table comparison is:

| Measure | QA | Production |
| --- | ---: | ---: |
| Tables | 79 | 55 |
| Same-named tables | 12 | 12 |
| QA-only tables | 67 | — |
| Production-only tables | — | 43 |

The 12 shared tables are the Academy/certification, forum-core and digital-products objects. QA-only tables include the business owner/profile/branch foundation, operations and inventory, POS/finance, storefront/marketing, staff, agent/nearby-lead, business subscriptions, support and tasks. Production-only tables include existing AI, customer lifecycle/follow-up, referral/commission, digital-product entitlement, forum extensions and service-provider marketplace families.

The manifest identifies reuse candidates but does not assume that similarly named or related systems are equivalent. In particular, production AI tables are currently user-scoped rather than business-tenant-scoped; existing referral commissions are tied to customer/product purchase events; digital-product entitlements are not annual business workspace subscriptions; and nearby-lead discovery is not the same as customer CRM.

### 14.1 High-priority least-privilege finding

A read-only PostgreSQL ACL check confirmed that the QA `anon` role has effective `SELECT`, `TRUNCATE`, `TRIGGER`, `REFERENCES` and `MAINTAIN` privileges on `public.apep_business_staff_permissions`. RLS is enabled and there is no anon row policy, so ordinary row access is denied by RLS. However, RLS does not govern TRUNCATE. This is an excessive grant that needs a reviewed least-privilege correction before release.

The same catalog review found broad anon table grants, including TRUNCATE, on selected existing production tables such as `public.apep_ai_preferences`, `public.apep_customer_followups` and `public.apep_referral_commissions`, while their RLS policies are scoped to authenticated/admin/referrer roles. This is a production hardening issue. It is a catalog privilege finding only: no HTTP/PostgREST reachability or exploitability test was performed, and no grant was changed. Production grants must not be changed without explicit owner approval.

### 14.2 Additional design reconciliations

- QA `private.apep_employee_identities` contains nullable phone-related columns. The approved staff identity requirement remains username/password without requiring personal email or personal phone. These fields must not become required sign-in or recovery attributes.
- QA subscription tables currently encode package codes, annual amounts and seat counts. Reconcile them with the approved commercial plan before drafting production checkout or entitlements.
- QA `apep_tasks` has legacy owner policies alongside newer business/staff policies. Review the effective permissive-policy OR behaviour before designing production task access.
- QA support/admin policies depend on `is_current_user_admin()`; map this to the production administrator allowlist/identity model before porting.

No production migration, grant, RLS policy, function, Auth setting, secret, payment service, website, DNS record, customer data or deployment was changed.


## 15. Edge Function and secret dependency review — 12 December 2026

A read-only source review of selected production and QA Edge Functions is documented in [APEP Business Command Centre Edge Function dependency inventory](apep-command-centre-production-edge-function-dependency-inventory-20261212.md).

Key decisions:
- Production `apep-ai-generate` v17 has a real provider-call path, verifies the signed-in user and conversation owner, and records messages, usage and audit. It is user/conversation-scoped and does not check Command Centre business membership, branch scope or staff AAL2. Whether provider configuration is populated was not checked; operational readiness is not certified.
- Production Growth Control Centre APIs are admin-only and bound to the existing `growth` schema/business. They are not the owner-facing Command Centre API.
- Production acquisition telemetry and referral visit functions are single-website/customer-referral routes, not multi-tenant business APIs or agent identity services.
- Production customer follow-up dispatch uses a private dispatch token and Brevo configuration for existing customer lifecycle emails. It is not the owner subscription reminder workflow.
- QA staff auth remains fail-closed (HTTP 409); QA staff workspace uses service-role access and AAL2 but needs action-by-action review; QA owner checkout is test-mode-specific; QA AI Command Centre is mock/single-user scoped.
- QA and production product payment initializers differ in versions and source hashes. Existing production payment functions and settings remain protected.

Only secret environment variable names were recorded. No secret values were read, copied, changed or exposed. No function, secret, provider, payment, Auth setting or deployment was modified.

Next deliverable: a function-by-function production authorization matrix for owner, staff, agent/affiliate, admin and public actions, covering endpoint/RPC, role, business/branch scope, subscription gate, AAL2, service-role use, audit event and negative tests. This matrix will drive the minimal production function package; it remains source-only until reviewed and approved.


## 16. Owner-approved authorization policy baseline — 12 December 2026

The policy baseline and role boundaries are documented in [APEP production authorization matrix — owner-approved policy baseline v0.1](apep-command-centre-production-authorization-matrix-policy-baseline-20261212.md).

This matrix was built from the Agent Operating Guide and the Owner Approval Register, not from the unapproved role-matrix draft. It preserves named identities, separate platform/business domains, default deny, package entitlement plus owner permission, scope-aware access, MFA, audit, separation of duties and the rule that unapproved actions remain held.

The matrix incorporates:
- Approved package role allocation: Package 1 (Business Owner + Cashier/POS, 2 seats); Package 2 (Business Owner + Business Administrator/Manager + Cashier/POS, 3 seats); Premium (Business Owner + Business Administrator/Manager + Accountant/Bookkeeper + Cashier/POS, 4 seats).
- Owner-only employee invitation/account creation and permission changes; global username/password identity, no employee email requirement, 24-hour unused temporary-password expiry, forced change at first login and no owner visibility of permanent passwords.
- Agent Applicant self-only boundaries; the owner's later product direction that qualified Agents/Affiliates use the same dashboard without paying the business-owner annual subscription. Exact qualified-agent action/territory schedule remains open.
- The 9 December owner direction of a 7-day renewal warning and 1-day grace, then normal workspace lock and renewal-page redirect until APEP admin verifies payment and restores access.
- The unresolved conflict between the later lock/redirect instruction and the earlier approved Business Owner view/export entitlement after expiry. Do not silently remove or implement the latter; obtain explicit owner resolution before production.
- Finance preparer, independent reviewer, owner-authorised approver and payment executor separation; no self-approval; no unapproved numeric thresholds.
- Temporary support access only by named case, owner consent, minimum scope and expiry; no emergency bypass.
- Existing production AI authorization is user/conversation scoped, not Command Centre business/branch/staff scoped.

The role-by-role draft and permission matrix v0.3 remains unapproved and must not be treated as a grant schedule. This policy baseline does not authorize accounts, role grants, thresholds, authentication configuration, schema/RLS changes, functions, payments or deployment.


## 17. Function-level authorization matrix and QA code findings — 12 December 2026

The action-by-action source review is documented in [APEP production function authorization matrix — QA source findings](apep-command-centre-production-function-authorization-matrix-20261212.md).

The QA `apep-staff-workspace` v10 function verifies the caller, checks active business membership/subscription, requires AAL2 for staff actions, and uses per-action permission flags and branch scope. It remains a QA implementation, not a production authorization certification.

Three release blockers were identified:
1. `owner_set_permissions` checks owner identity, active business/staff membership and subscription, but does not check package role/seat/module entitlement and does not call the AAL2 step-up helper. The production version must enforce both package entitlement and owner-assigned permission, and require step-up MFA for sensitive permission grants.
2. `stock_adjustment_create` creates and immediately posts a stock adjustment. D-47 has no approved numeric thresholds; production must hold affected adjustments for independent approval until thresholds and workflow are approved.
3. The staff function permits wildcard CORS while using service-role access. Production must use an explicit origin allowlist.

The QA function also deliberately returns HTTP 409 for staff reports because current AI reports are owner-scoped and lack `business_id`. Keep this fail-closed behaviour until reports are business-scoped. POS manual payment recording remains a manual internal record with an idempotency key, not a provider payment transaction.

No QA or production function, database, permission, grant, secret, payment setting, authentication provider, website, DNS or deployment was changed.


## 18. Full anonymous-role ACL inventory — 12 December 2026

A complete read-only effective-privilege review is saved in [APEP QA and production anonymous-role ACL review](apep-command-centre-anon-acl-review-20261212.md).

The review found 10 QA tables and 22 production tables with effective privileges for the `anon` role. RLS is enabled on all listed tables, but effective TRUNCATE privileges exist on 6 QA tables and 18 production tables. Several public/anon row policies are SELECT-only; they do not authorize writes. RLS does not govern TRUNCATE.

Production overgrant scope includes AI preferences, customer follow-up preferences/records, customer lifecycle events, recommendations/signals, referrals/attributions/commissions/opportunities, digital products and forum poll objects. Twelve customer lifecycle/AI/referral tables have no anon/public row policy in the inspected catalog; ordinary row access is therefore denied by RLS. Public product/forum/referral-offer policies are SELECT-only.

This is an effective PostgreSQL ACL finding, not proof that ordinary public HTTP requests can invoke every privilege. No arbitrary SQL, SQL injection, PostgREST exploitability or exposed RPC path was tested. Review SECURITY DEFINER functions and other privileged routes before remediation. Prepare table-by-table least-privilege grants, preserve legitimate public reads, and change production only after explicit owner approval and rollback planning. No grants or RLS policies were changed.


## 19. Database default-privilege root cause review — 12 December 2026

A read-only catalog check found broad public-schema default table privileges in both environments. The QA default ACL (grantor `postgres`) and production default ACL (grantor `supabase_admin`) both grant anon and authenticated DELETE, INSERT, MAINTAIN, REFERENCES, SELECT, TRIGGER, TRUNCATE and UPDATE on newly created public tables.

The effective privilege check found authenticated TRUNCATE on 6 QA public tables and 31 production public tables; anon TRUNCATE on 6 QA and 18 production tables. RLS is enabled on the affected tables, but it does not govern TRUNCATE. This is not proof that a remote HTTP caller can execute TRUNCATE; no HTTP, SQL-injection, arbitrary SQL or exposed-RPC exploitability test was performed. It is nevertheless an excessive database privilege posture and a platform-wide release blocker.

This also explains why individual table grants can recur on future tables. The separate [database default-privilege root-cause review](apep-command-centre-default-privilege-root-cause-review-20261212.md) defines the safe remediation approach: review and correct defaults for actual object-creating roles, then apply table-specific least-privilege grants while preserving legitimate public SELECT routes, followed by isolated tests and rollback planning.

No default ACL, table ACL, RLS policy or function was changed. Production remediation requires explicit owner approval.


## 20. Function EXECUTE default privileges and SECURITY DEFINER review — 12 December 2026

The function ACL inventory is documented in [APEP QA and production function-ACL review](apep-command-centre-function-acl-review-20261212.md).

Database default function privileges grant EXECUTE to anon and authenticated. The current catalog contains 98 QA SECURITY DEFINER functions (66 executable by authenticated, 2 by anon) and 41 production SECURITY DEFINER functions (25 executable by authenticated, 2 by anon). These counts do not by themselves prove a vulnerability; the functions require action-by-action review of caller identity, admin/owner/tenant checks, fixed search_path, row_security, input validation and output minimisation.

The two QA anonymous SECURITY DEFINER routes are the published storefront reader and public storefront order submission. The order function validates the storefront, products, prices, stock and customer fields but has no explicit CAPTCHA/rate-limit/idempotency control in its definition. Add anti-abuse controls before production public ordering. Production anonymous SECURITY DEFINER routes are public certificate verification (certificate number + verification code) and verified/active provider listing.

QA authenticated has USAGE on the private schema; production anon/authenticated do not. The SQL session did not provide a readable PostgREST exposed-schema list. Verify explicitly in project API settings that QA `private` is not exposed before release.

The release plan must narrow default function EXECUTE privileges and explicitly grant only the required RPCs. No function was invoked for this review; no grant, function, schema or API setting was changed.


## 21. Consolidated production release gate tracker — 12 December 2026

The current release disposition, evidence and ordered next work are consolidated in [APEP Business Command Centre production release gate tracker](apep-command-centre-production-release-gate-tracker-20261212.md).

**Current decision: PRODUCTION RELEASE HOLD.** Environment isolation and preservation of existing production payment functions are confirmed. Migration-source provenance, production schema baseline, default table/function ACLs, private-schema exposure, staff identity, staff permission enforcement, subscription workflow, agent/affiliate permission scope, tenant-aware AI, public storefront anti-abuse, CI/clean replay and data-retention details remain open or blocked.

The next work is security and source reconciliation in isolated environments, followed by a minimal production-specific baseline and function package. No production change is authorized by the tracker.
