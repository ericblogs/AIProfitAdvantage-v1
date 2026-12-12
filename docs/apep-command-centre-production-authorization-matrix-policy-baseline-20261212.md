# APEP production authorization matrix — owner-approved policy baseline v0.1

**Prepared:** 12 December 2026  
**Status:** Policy evidence and implementation planning only. NOT APPROVED as a technical permission schedule.  
**Controlling policy source:** APEP Role Catalogue and Owner Approval Register v0.2, read with later owner decisions recorded 1 December and 9 December 2026.  
**Working guide:** Agent Operating Guide v0.0.6.  
**Related evidence:** Role-by-Role Permission Reconciliation v0.3 is an owner-review draft and explicitly not approved for implementation. Its proposed permission cells must not be treated as grants.

## 1. Purpose and source precedence

This matrix translates the accessible owner-approved policy boundaries into a production authorization design checklist. It does not appoint people, create accounts, grant roles, configure permissions or authorize implementation.

Apply this source order:

1. Exact owner-approved policy decisions in the Owner Approval Register.
2. Later explicit owner directions that update an earlier policy. Preserve the older decision as historical evidence and record the superseding instruction as an addendum.
3. The Agent Operating Guide for working method, data protection and approval boundaries.
4. Role matrices, permission schedules and conflict registers marked draft/proposed only as design input. They do not grant access.

Where a role, action, scope, approval, threshold or conflict rule is not approved, deny or hold the action. Do not infer authority from job title, package, seat, referral, training completion or a selected dashboard.

## 2. Cross-cutting authorization rules

- **Named identity:** every action must be attributable to one person. No shared staff/admin credentials.
- **Separate security domains:** APEP platform/network authority is not business-tenant authority. Agent/affiliate status does not grant access to private business data.
- **Default deny:** access requires an active named role, explicit resource/action, business/branch/territory/case scope, effective period and approval.
- **Least privilege:** a person may hold multiple roles only through separate named grants, explicit scope, recorded reason and conflict checks. No blanket role combinations.
- **Two independent entitlement checks:** the active package must include the seat/role/module and the Business Owner's explicit permission must allow the action. Both must pass. The Business Owner cannot grant extra seats, roles or modules beyond the active package.
- **Server-side enforcement:** authorization applies to database access, RPCs, Edge Functions, exports, reports, AI retrieval, integrations and offline synchronization. Hiding a UI button is insufficient.
- **MFA:** privileged APEP accounts, business owners and users with sensitive business permissions require MFA. Prefer passkeys/authenticator apps; SMS must not be the sole MFA method. A password alone is insufficient for privileged access. Recovery must not grant additional roles.
- **Audit:** record grants, revocations, approval decisions, scope changes, exports, support access, sensitive actions and subscription-state changes. Preserve source records; no silent alteration or deletion.
- **No numerical thresholds by inference:** sensitive-action limits must use action-specific measurements. Until a relevant threshold and approver are separately approved, hold the action for authorised owner/independent review.
- **No self-approval:** the same person must not approve their own payout, claim, transaction, access elevation, qualification, refund or sensitive adjustment where independent approval is required.

## 3. Role-by-role policy boundaries

| Role | Approved access boundary | Explicit restrictions / unresolved items |
|---|---|---|
| **Platform Owner** | APEP governance, policy/security direction, overall oversight, platform-level decisions where designated, named central-role appointments and authorised platform configuration. | No routine unrestricted access to private business ledgers, staff, customers, bank details or detailed transactions. Exceptional business-data access requires separate purpose-bound authorization and audit. No self-approval where independence is required. |
| **Central Administrator** | Named appointment by Platform Owner; only expressly assigned platform modules/functions; may administer other users only within delegated authority and approved procedures. | No self-elevation; no unrestricted business records; no financial payout/refund/payment authority by virtue of role. High-impact security/configuration changes need separate approval where required. |
| **Central Operations Manager** | Assigned onboarding, network and operational workflows; assigned territory and case coordination; minimised operational reports. | No unrestricted business-tenant, customer, staff, ledger or transaction access; no payout/commission approval, payment execution, refunds or financial adjustments; no platform role grants unless separately delegated. |
| **Supervisor Manager / State Manager** | Assigned-network performance, referral/onboarding progress and aggregated or minimised subscription status needed for assigned duties. | No default access to private business ledgers, detailed transactions, customers, staff records or bank details. |
| **Finance and Commission Officer** | Assigned subscription/commission/incentive/stipend records; prepare calculations, reconcile provider and transaction records, prepare payout schedules and reports; access payment details only when formally authorised and necessary. | Cannot approve own payouts or claims. Finance preparer, independent reviewer, owner-authorised approver and payment executor remain separate duties. No rate/eligibility changes without separate approval. |
| **Compliance and Audit Officer** | Read approved records/evidence and audit trails within named review scope; review cases, identify risks and recommend corrective action. | Read-only for source records under review. No silent edits, transaction execution or payout approval. General appointment does not automatically grant KYC review or final qualification authority. |
| **Support Officer** | Create/classify/assign support cases, guide users, perform read-only case investigation and prepare technical work requests. | Temporary access requires named identity, case, reason, explicit Business Owner consent, minimum scope, expiry, logs and review. No unrestricted business/customer/staff/ledger/bank access. No payment execution or production changes. Emergency bypass remains disabled. |
| **Training Administrator** | Manage approved training materials, versioning, enrolments, learner progress and assessment administration within assigned scope. | Cannot alter protected assessment results/rules or make final qualification decisions unless separately appointed. Training completion does not confer agent or business authority. |
| **Platform Read-only Analyst** | Read approved platform-level reports and aggregated/minimised operational metrics within assigned reporting scope. | No creating, editing, submitting, approving, reversing or administering records; no raw private business records or unrestricted customer/staff/financial data. |
| **Customer** | Own customer profile, purchases, entitlements, communication preferences and support records under approved product policies. | No access to another customer's records or business administration, staff, stock, finance or operational data. |
| **Business Learning Participant** | Own learning profile/enrolment, included course materials, progress, permitted assessment responses, results, valid certificates and learning support. | No access to other learners or participating-business records; no course administration, assessment-rule changes, qualification approval or certificate issuance. |
| **Agent Applicant** | Own application, status, permitted corrections, approved introductory training, candidate-facing assessment information, own progress and appeals/support. | Self-only. No Qualified Agent status, agent dashboard, referral authority, business membership, business registration/activation, business administration or commission/incentive entitlement merely from applying/training. No self-review, self-KYC or self-qualification. |
| **Qualified Agent / Affiliate** | Owner's current product direction: once independently qualified and approved, Agent and Affiliate use the same qualified agent/affiliate dashboard and do not pay the Business Owner annual subscription. | Applicant status is not enough. Exact resource/action permissions, territory, data fields, export and referral scope still require an approved schedule. No default access to private business customer, staff, finance, bank, stock or detailed transaction data. Existing digital-product referral commissions are not automatically the business-subscription commission model. |
| **Business Owner** | Owns and administers the business tenant; manages employees, seats and permissions within active package entitlements; controls ordinary business role grants; may invite/create staff identities, set/manage usernames, issue/reset temporary passwords, terminate sessions and revoke employee access. | Cannot grant more seats/roles/modules than package; cannot override APEP policy or sensitive-action controls; no blanket self-approval; no permanent/current employee password visibility; cannot permanently close/delete the business directly. |
| **Business Administrator / Manager** | Assigned day-to-day business operations within approved branches; operational tasks, staff schedules and permitted catalogue information; may submit access requests to the Business Owner. | Later 1 December owner decision reserves staff invitation/account creation and role/permission action to the Business Owner. Managers cannot invite/create staff, self-approve, self-elevate, grant platform roles or change selling prices without defined owner delegation. No unrestricted ledger, bank, payroll or payment execution. |
| **Accountant / Bookkeeper** | Assigned financial records and reconciliations; system-generated operational records are the primary source; prepare/reconcile assigned records and submit correction requests with evidence. | No unrestricted ledger administration, payment authority or duplicate manual entry by default. Exact posting, correction, export and approval rights remain to be approved. |
| **Cashier / POS Operator** | Package-included POS role; record assigned sales/tenders and operational evidence within assigned branch/register. | Refunds, completed-sale voids, discounts, price overrides and other sensitive actions remain blocked/held until action-specific thresholds, limits and independent approval rules are approved. |
| **Other business roles** | Role catalogue includes HR, Finance Officer, Inventory/Store Officer, Purchasing Officer, Customer Service/Ecommerce Staff and other specialist roles where the business needs them. | A catalogue entry is not a package entitlement or permission grant. Package inclusion, named assignment, exact actions, branch scope and conflicts must be approved before activation. |
| **Temporary Support User** | Case-specific minimum access only after named assignment, documented purpose, explicit owner consent and defined expiry. | No standing access; no emergency bypass; no access beyond case scope. |
| **Auditor / External Accountant** | Read-only within approved engagement and scope. | Export is a separate permission. No correction, approval or execution power. |

## 4. Package and staff identity rules

### Approved package role allocation

| Package | Included roles | Seats |
|---|---|---:|
| Package 1 | Business Owner; Cashier / POS Operator | 2 |
| Package 2 | Business Owner; Business Administrator / Manager; Cashier / POS Operator | 3 |
| Premium / Package 3 | Business Owner; Business Administrator / Manager; Accountant / Bookkeeper; Cashier / POS Operator | 4 |

All packages include the standard ecommerce website and AI-powered marketing environment as the subscriber incentive. Upgraded versions are optional separate paid subscriptions. The detailed module/action permission mapping remains unapproved.

### Employee identity

- Employees use one global APEP username and password across separately authorised business memberships.
- Employees do not require individual email addresses. Do not create fabricated employee emails or use an employee email as a sign-in prerequisite.
- The Business Owner creates the staff identity and manages username and temporary password. Temporary password is shown once, expires after 24 hours if unused, and must be changed at first login.
- The owner may initiate a reset but cannot see/retrieve the employee's permanent/current password. Passwords must never be stored in readable form.
- Another business owner may manage that employee's membership, role and scope only within their own business; they cannot reset the global password.
- A trusted successor nominated by the creating owner may assume identity-administration responsibility. If none was nominated, APEP platform administration handles recovery after verifying circumstances and requester authority.
- Employees cannot invite/create other staff accounts or grant access. Only the Business Owner may invite, create and assign/change roles and permissions.
- The owner may terminate active sessions and separately suspend/revoke business access. Audit all actions.
- QA's private identity table has nullable phone-related columns. They must not become required staff sign-in or recovery attributes. The username-only authentication flow remains a technical/security design blocker.

## 5. Subscription-state authorization

### Current owner direction

The later owner instruction recorded 9 December 2026 supersedes the earlier 1 December three-day grace period:

1. Notify the Business Owner seven days before recorded annual expiry.
2. Allow one day of grace after recorded expiry.
3. At the end of that grace, if payment has not been received and verified by APEP administration, block normal workspace entry and redirect to the renewal page.
4. Payment attempt or gateway notification alone is insufficient. APEP administration verifies payment and grants full access.
5. On approval, restore the existing package, seats, roles, permissions and branch scopes immediately. Do not create duplicate identities or memberships.
6. Employees lose access to that business while restricted; their global identity and other active business memberships remain intact.
7. Keep renewal and support routes reachable while the normal workspace is locked.

**Unresolved conflict:** The earlier approved 1 December policy preserves Business Owner view/export access after expiry. The later direction clearly blocks normal workspace entry but does not expressly resolve whether view/export is retained through a separate restricted route. Do not silently remove or implement the earlier entitlement. This requires an explicit owner resolution before production.

## 6. Financial and sensitive-action controls

- Agent commission: preserve the approved 50% rate, nominal six-calendar-day payment timing and 30-calendar-day refund/chargeback hold or longer customer refund period; release only after reconciliation and independent approval.
- New-agent incentive: preserve the one-time ₦10,000 incentive and two-business qualification within the first 14 calendar days after qualification, subject to holds, reconciliation and independent approval.
- Manager stipend: use the approved monthly profit basis and tiers; zero or negative assigned-network operating profit means no stipend; follow the approved close and approval timetable.
- Finance preparer, independent reviewer, owner-authorised approver and payment executor are distinct responsibilities wherever staffing permits. No person approves their own payment.
- D-47 measurement bases: refunds (per transaction and cumulative daily value); completed-sale voids (original transaction and cumulative daily value); discounts/price overrides (percentage and naira value); expense claims (per claim and monthly cumulative); stock adjustments (quantity variance and monetary value); purchase orders (per order and daily cumulative); supplier payments (per payment, independent approval).
- No numerical limits or staff approval bands are approved by D-47. An unset limit means the action is held/escalated; it does not grant authority.
- Bank/payout details are limited to authorised Finance personnel and necessary payment executors. Managers receive approved summaries only.

## 7. Production authorization matrix — implementation status

| Control area | Policy status | Current technical evidence | Production disposition |
|---|---|---|---|
| Owner/business/branch tenant isolation | Owner policy established | QA tables/policies exist; production same-named Command Centre tables absent | Draft new production baseline only after object/function review |
| Package entitlement + owner-assigned permission | Owner policy established | QA package/seat and access tables exist; current hard-coded amounts/seats need reconciliation | No production entitlement activation until commercial mapping is approved |
| Staff username/password | Owner policy established | QA broker returns HTTP 409; identity table exists but phone columns require reconciliation | Keep login fail-closed; no production staff login |
| TOTP/MFA | Owner policy established | QA staff workspace checks AAL2; production integration not certified | Do not relax MFA; complete provider and recovery tests |
| Qualified Agent/Affiliate dashboard | Owner direction established; exact action schedule incomplete | QA agent account/qualification tables exist; production referral system is product-customer scoped | Prepare separate agent permission and territory schedule; no business data access by default |
| Owner renewal and access lock | Later owner direction established; view/export conflict open | QA checkout is test-specific; owner access tables exist | Source-only production design; preserve existing live payments |
| Finance and payouts | Owner controls established; operational appointments/thresholds incomplete | QA journals/commission tables are not a production payment authority | No live payouts or payment authority |
| Support | Owner policy established | QA ticket tables exist; admin policy uses QA `is_current_user_admin()` | Map production admin identity and case-based access before release |
| AI workspace | Permission inheritance required | Production AI function is user/conversation scoped; no business/branch/staff authorization | Add tenant-aware authorization before shared business use |
| Export and retention | Framework approved; detailed schedules open | Existing data map/retention work remains incomplete | Do not enable broad exports or deletion automation |
| Sensitive action thresholds | Measurement framework approved; numeric values not approved | QA policies/functions exist but numeric schedule not approved | Hold affected actions until approved thresholds and tests exist |

## 8. Required negative tests

The production release test suite must demonstrate at minimum:

- A user cannot read or mutate another business's data by changing an ID, URL, request body, branch ID or AI conversation ID.
- A branch-scoped employee cannot access another branch or a separate business.
- A Business Administrator/Manager cannot invite/create employees, grant roles, approve their own access request or elevate privileges.
- A Business Owner cannot exceed package seats, roles or modules.
- An expired subscription blocks normal owner and employee workspace operations at the approved time; renewal/support routes remain available; no data is deleted.
- An unverified payment, duplicate webhook or payment retry cannot activate access; only APEP admin approval restores it.
- Agent Applicants cannot access qualified-agent dashboards, referrals or business data; only approved Qualified Agents receive the shared agent/affiliate dashboard.
- Agents, Supervisor Managers and State Managers cannot access private business ledgers, staff, customer details, bank information or detailed transactions outside an independently approved scope.
- Support access without a named case, explicit owner consent, minimum scope or valid expiry is denied; support cannot bypass MFA.
- AI conversation retrieval, context, reports and actions inherit the caller's exact business/branch/role permissions.
- A person cannot perform both sides of an independently controlled payout, refund, sensitive adjustment, qualification or access elevation.
- An unset sensitive-action threshold causes hold/escalation, not automatic approval.
- Revoking one business membership does not disable the global employee identity or another active business membership.
- Passwords, temporary passwords, provider secrets and recovery codes never appear in logs, browser bundles, audit metadata or support views.

## 9. Approval and implementation boundary

This matrix records policy and technical evidence. It does not approve proposed role-matrix cells, assign people, activate access, configure thresholds, create a new identity provider, change authentication, modify schema/RLS/grants, deploy Edge Functions, alter payment settings or publish the application.

The next implementation prerequisite is a named, action-level permission schedule that reconciles the open scope and conflict items with the owner register, followed by production-specific function authorization design, security review and disposable-database validation. No production changes are authorized by this document.
