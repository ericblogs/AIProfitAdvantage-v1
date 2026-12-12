# APEP Business Command Centre: production object manifest (first pass)

**Prepared:** 12 December 2026  
**QA project:** `bivuicydbggfpsdtcziy`  
**Production project:** `ccxxokxkxhakwwzqwqgn`  
**Evidence source:** read-only Supabase table, column, constraint, policy and grant metadata.  
**Status:** planning evidence only; not a migration, schema change or deployment approval.

## 1. Live object inventory comparison

| Measure | Certification QA | Existing production |
|---|---:|---:|
| Tables in public/private schemas | 79 | 55 |
| Same-named tables in both | 12 | 12 |
| QA-only tables | 67 | — |
| Production-only tables | — | 43 |

### Shared tables

The 12 same-named tables are:

- `public.student_profiles`
- `public.courses`
- `public.lessons`
- `public.enrollments`
- `public.lesson_progress`
- `public.certificates`
- `private.admin_users`
- `private.certificate_audit`
- `public.forum_categories`
- `public.forum_topics`
- `public.forum_posts`
- `public.digital_products`

The shared name is not by itself proof of identical definitions, policies or grants. Preserve the existing production versions and compare definitions before reuse.

### QA-only tables by business area

**Owner workspace, profile and knowledge**
- `public.apep_profiles`
- `public.apep_products`
- `public.apep_product_platforms`
- `public.apep_businesses`
- `public.apep_business_branches`
- `public.apep_business_audit_log`
- `public.apep_business_alerts`
- `public.apep_knowledge_base`
- `public.apep_ai_reports`

**Business operations, inventory, POS and finance**
- `public.apep_business_products`
- `public.apep_business_suppliers`
- `public.apep_supplier_item_mappings`
- `public.apep_purchase_orders`
- `public.apep_purchase_order_lines`
- `public.apep_goods_receipts`
- `public.apep_goods_receipt_lines`
- `public.apep_stock_locations`
- `public.apep_stock_movements`
- `public.apep_stock_transfers`
- `public.apep_stock_transfer_lines`
- `public.apep_pos_sales`
- `public.apep_pos_sale_lines`
- `public.apep_pos_payments`
- `public.apep_stock_adjustments`
- `public.apep_stock_adjustment_lines`
- `public.apep_financial_accounts`
- `public.apep_financial_journals`
- `public.apep_financial_journal_lines`
- `public.apep_inventory_valuation_state`
- `public.apep_inventory_valuation_events`
- `public.apep_customer_returns`
- `public.apep_customer_return_lines`
- `public.apep_supplier_returns`
- `public.apep_supplier_return_lines`

**Storefront and marketing**
- `public.apep_storefronts`
- `public.apep_storefront_items`
- `public.apep_marketing_workspaces`
- `public.apep_marketing_drafts`
- `public.apep_marketing_usage_ledger`
- `public.apep_storefront_requests`
- `public.apep_storefront_offers`

**Staff identity, membership and permissions**
- `public.apep_business_staff`
- `public.apep_business_staff_branch_access`
- `public.apep_business_staff_permissions`
- `private.apep_employee_identities`
- `private.apep_staff_auth_attempt_limits`

**Agents, referrals and nearby-lead controls**
- `public.apep_agent_accounts`
- `public.apep_agent_account_status_history`
- `public.apep_nearby_lead_locks`
- `public.apep_nearby_lead_export_history`
- `public.apep_agent_review_assignments`
- `public.apep_agent_review_assignment_history`
- `public.apep_agent_referral_attributions`

**Business subscriptions and access**
- `public.apep_owner_account_access`
- `public.apep_owner_subscription_orders`
- `public.apep_owner_subscriptions`
- `public.apep_owner_subscription_audit`

**Support and tasks**
- `public.apep_support_tickets`
- `public.apep_support_ticket_messages`
- `public.apep_support_ticket_events`
- `public.apep_tasks`
- `public.apep_task_events`

**QA forum extensions and QA-only controls**
- `public.forum_reactions`
- `public.forum_reports`
- `public.forum_bookmarks`
- `private.apep_legacy_qa_owner_access`
- `private.certificate_verification_rate_limits`

The two private QA-only controls above have RLS disabled in the current QA inventory. They are not candidates for direct production copy. The legacy QA owner-access object is explicitly QA-only.

## 2. Existing production systems to assess for reuse

Production has 43 tables that are not in the QA table inventory. Relevant existing families include:

| Existing production family | Existing objects | Reuse assessment |
|---|---|---|
| AI conversations and memory | `apep_ai_conversations`, `apep_ai_messages`, `apep_ai_user_context`, `apep_ai_preferences`, `apep_ai_usage_events`, `apep_ai_audit_events` | Reuse is preferable to duplicating AI storage, but current policies and foreign keys are user-scoped. Business/tenant context and staff access must be designed before using these for shared company workspaces. |
| Referral and commission | `apep_customer_referrals`, `apep_referral_attributions`, `apep_referral_commissions`, `apep_referral_eligible_offers`, `apep_referral_opportunities` | Existing digital-product referral/commission logic is not the same as agent qualification, nearby-lead ownership or business-subscription referrals. Reuse selected attribution/commission components only after business rules and event contracts are compared. |
| Customer lifecycle and follow-up | `apep_customer_signals`, `apep_customer_signal_scores`, `apep_customer_followups`, `apep_customer_followup_preferences`, `apep_customer_lifecycle_events`, `apep_customer_recommendations`, `apep_lifecycle_experiments` | Potentially useful for later CRM/customer engagement integration. They are not a substitute for the nearby-lead search and temporary lead-lock workflow. |
| Digital products and entitlements | `digital_products`, `digital_product_purchases`, `digital_product_entitlements`, plus course purchase/entitlement tables | Preserve the existing storefront and entitlement system. Business-owner annual workspace subscriptions are a separate entitlement domain and must not be conflated with digital-product purchases. |
| Forum | `forum_categories`, `forum_topics`, `forum_posts`, plus production reaction, vote and poll tables | Preserve production forum core. Map the QA forum additions to existing production capabilities before creating any new community tables. |
| Service-provider marketplace | service categories, providers, availability, requests, matches, transactions, reviews and disputes | Existing marketplace domain is separate from business-owner workspace inventory and POS. Do not merge the domains merely because both use business/provider language. |

## 3. Key QA object contracts and production requirements

### Business owner and branch foundation

- `apep_businesses` links an owner to a business through `owner_user_id` referencing `auth.users`. Current statuses are `pending_review`, `active` and `suspended`; default is pending review.
- `apep_business_branches` belongs to a business and uses active/inactive status.
- `apep_business_products` is a business-scoped catalogue with purchase cost, selling price, unit and opening quantity.
- Current QA owner policies on businesses, branches and business products use owner identity and subscription helper functions.
- The production baseline must preserve business ownership, branch scoping, pending-review controls, and subscription enforcement on server-side data access, not just on UI routes.

### Subscription and renewal

- QA separates `apep_owner_account_access`, `apep_owner_subscription_orders`, `apep_owner_subscriptions` and `apep_owner_subscription_audit`.
- The order record supports registration/renewal routing, payment review, admin approval/rejection and agent referral attribution. These tables use deny-direct-client-access policies and require carefully reviewed server-side functions.
- QA currently encodes package codes `standard`, `gold`, `premium`, annual NGN amounts 70,000 / 100,000 / 150,000 and seat counts 2 / 3 / 4. These hard-coded values must be reconciled against the current approved commercial plan before a production schema or checkout is drafted.
- The product design rule remains: the packages share the same e-commerce website and AI marketing capability; package differences are roles/access and approved seat limits, not separate feature products.
- Production access rules must preserve the approved owner journey: a one-week renewal warning, one-day grace period, then workspace lock; renewal payment is reviewed and approved by APEP administration before access is restored. A locked owner must retain access to the renewal and support routes.
- Existing Paystack and PayPal production product-payment functions and configuration are protected. Do not replace them with QA checkout functions.

### Agent and affiliate access

- QA has a separate agent account and staged qualification/review records, referral code and attribution, reviewer assignment history, and nearby-lead lock/export history.
- Qualified agents/affiliates use the approved agent/affiliate dashboard without paying the business-owner subscription. Their eligibility, reviewer approval, permissions and commission rules must remain distinct from business-owner entitlements.
- Existing production referral commissions relate to customer/product purchase events. They are not automatically the correct commission engine for agent referrals or annual business subscriptions.
- Nearby-lead discovery should remain a separate search/shortlist workflow. Public listing contact details are not guaranteed and must not be invented or treated as verified CRM records.

### Staff identity and workspace access

- QA staff membership is business- and branch-scoped, with granular permissions and an AAL2/MFA gate on protected staff operations.
- The approved staff sign-in requirement is username/password without requiring personal email or personal phone. The current `private.apep_employee_identities` table includes nullable phone-related columns. They must not become required identity, sign-in or recovery fields. This is a design reconciliation item before production.
- The Keycloak + Supabase Auth Custom OIDC and Supabase TOTP PoC is a design specification only. No realm, client, provider, secret or identity migration has been created. Do not configure it until separately reviewed and approved.
- The staff authentication Edge Function remains fail-closed. Do not remove the guard or enable staff sign-in until the approved identity flow, password rotation, rate limits, global employee identity, membership and AAL2 tests pass.
- Staff permissions must default to deny. Owners control business/branch membership and permissions; platform admin access remains separately controlled.

### Support and task workflows

- Support tickets are business-scoped, with owner submission/read access and admin review. The production support route must remain reachable when an owner workspace is locked for non-payment.
- Tasks support owner creation, branch/staff assignment, permitted status transitions, completion evidence and event history. The QA `apep_tasks` table has older owner policies alongside newer business/staff policies. Because permissive PostgreSQL policies can combine, their effective OR behaviour must be reviewed and simplified in the production design before porting.
- `apep_task_events` records task creation, assignment and status changes. The current applied task-management ledger entry has only a separate proposal file, not verified original SQL.

## 4. Security findings from effective catalog metadata

These are read-only observations. No grant, RLS policy or table was changed.

1. **Excessive anonymous grant on QA staff permissions:** `anon` has effective `SELECT`, `TRUNCATE`, `TRIGGER`, `REFERENCES` and `MAINTAIN` privileges on `public.apep_business_staff_permissions`. RLS is enabled and there is no anon policy, so normal row access is denied by RLS; however, RLS does not govern TRUNCATE. This is a high-priority least-privilege hardening item and must be resolved in a reviewed QA change and a production grant design before release. This is a catalog privilege finding only; no HTTP/PostgREST reachability or exploitability test was performed.
2. **Existing production anon grants:** selected existing production tables, including `apep_ai_preferences`, `apep_customer_followups` and `apep_referral_commissions`, grant anon broad table privileges including TRUNCATE while RLS is enabled and their row policies are authenticated/admin/referrer scoped. Review effective grants, role membership and exposed RPCs; do not assume RLS protects TRUNCATE. Do not change production grants without explicit owner approval.
3. **RLS-disabled private tables:** QA `private.apep_legacy_qa_owner_access` and `private.certificate_verification_rate_limits`, and production `private.provider_governance_audit`, are flagged with RLS disabled. Earlier read-only checks found no anon schema usage/table privileges and no authenticated table privileges on these specific private tables. Keep them in defence-in-depth review; do not blindly enable RLS without reviewing trusted function access.
4. **Admin policy dependency:** QA support/admin policies call `is_current_user_admin()`. Confirm the production admin identity/allowlist model before creating support policies.
5. **Sensitive server-side tables:** owner subscription orders/access, agent account records and nearby-lead locks have deny-direct-client policies. Review every SECURITY DEFINER or service-role function that accesses them for tenant authorization, rate limits, idempotency and audit.
6. **Existing AI/referral policy scope:** production AI tables are user-scoped; referral and commission policies use existing customer/admin/referrer roles. Do not treat them as already business-tenant-scoped.

## 5. Recommended production work packages

| Work package | Scope | Release gate |
|---|---|---|
| A. Owner and business foundation | Owner identity mapping, business/profile, branches, owner review, business audit, access state | Owner-only and cross-tenant negative tests; admin approval path |
| B. Subscription and renewal | Registration vs renewal, payment reference, admin verification, approval/rejection, audit, 7-day warning, 1-day grace, lock and renewal/support routes | Test-mode end-to-end first; preserve existing production product payments |
| C. Agent/affiliate | Qualification stages, reviewer assignment, approval, shared agent/affiliate dashboard, referral attribution, lead locks/export | No owner subscription charge for qualified agents; permissions and commission rules tested |
| D. Staff | Global employee identity, username/password, no required personal email/phone, password rotation, rate limits, TOTP AAL2, business memberships, branch access, default-deny permissions | Auth PoC and security review; no staff login until all checks pass |
| E. Operations and finance | Business catalogue, suppliers, purchasing, receipts, stock ledger, POS, payments, accounting journals, returns and moving-average costing | Full clean install, accounting invariants, stock reconciliation, idempotency and reversal tests |
| F. Storefront and marketing | Business storefront, offers, marketing workspace/drafts, public order routing | Production publication guard and payment/entitlement review |
| G. Support and tasks | Ticket lifecycle, admin inbox, locked-owner support, task assignment/status/evidence/audit | Tenant isolation, staff AAL2 and role/branch negative tests |
| H. AI workspace integration | Reuse existing AI conversation/context/usage/audit storage where safe; add business scope and role checks only through reviewed design | Verify real provider calls, budgets, audit, approval gates and tenant isolation; no mock responses |

## 6. Release disposition and next action

- Do not copy all 67 QA-only tables into production in one migration.
- Do not replay the QA migration ledger or use the QA migration source directory as a production baseline.
- Preserve the 12 shared production tables and compare their exact definitions before reuse.
- Assess the existing production AI, referral, digital-product, customer-lifecycle and forum systems before creating overlapping objects.
- Draft a new production-specific baseline only for the approved work packages and the minimum initial release scope.
- Build the production function/secret dependency inventory and map every privileged function to the new tenant model.
- Validate the proposed baseline on a disposable isolated database, including RLS, grants, constraints, triggers, functions, clean replay, negative tenant tests and rollback evidence.

**No production database, function, Auth setting, secret, payment service, domain, DNS record, website route, customer data or deployment was changed in preparing this manifest.**
