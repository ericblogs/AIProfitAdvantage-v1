# APEP production function authorization matrix — QA source findings

**Prepared:** 12 December 2026  
**Scope:** selected production/QA Edge Functions and the QA staff-workspace action router.  
**Status:** source review only. This is not an approved production implementation or permission grant.  
**QA function:** `apep-staff-workspace` v10, source SHA `b38b6b08ead22f5991d56161d160cf5a3993f18bec2ca4ddb0befaf970923ed3`.

## 1. QA staff-workspace request path

The deployed QA function:
1. Requires a bearer token and calls Supabase Auth `getUser`.
2. Uses a service-role client for controlled reads/writes.
3. Checks active owner-approved business subscription for owner-side actions.
4. For staff actions, requires an AAL2 authenticator session.
5. Resolves active staff membership(s), active business, business subscription status and selected business.
6. Loads business/branch permissions and checks the requested action against the corresponding permission flag.
7. Filters business records by the staff member's business and assigned branches for branch-scoped actions.

This is a useful QA pattern, but it is not a production authorization certification. The function has wildcard CORS (`Access-Control-Allow-Origin: *`) despite using bearer authentication and service-role access. Production should use a reviewed origin allowlist and retain strict token, tenant, branch and permission checks.

## 2. Owner-side actions in QA

These actions execute before the general staff AAL2 gate and use the authenticated owner identity plus an active business/subscription check.

| Action | Current QA checks | Release review |
|---|---|---|
| `owner_set_permissions` | Confirms business owner ID, active business, active staff membership and active administrator-approved subscription; writes the permission booleans with `granted_by`. | **Block direct production port.** It accepts all 17 permission flags without checking package role/seat/module entitlement. It does not call the AAL2 helper before changing staff permissions. D-19 requires MFA for business owners and sensitive permissions; D-08/1 December decisions require package entitlement and owner assignment to be separate checks. Add step-up AAL2 and package/seat/role validation. Confirm permission-change audit coverage. |
| `owner_assign_task` | Confirms owner, active business/subscription, active staff membership, assigned active branch and staff task-view permission. | Verify package/seat scope and audit. Do not treat task assignment as permission to grant new staff access. |
| `owner_orders_list` | Confirms owner and active business; lists open orders for that business. | Retain owner/tenant filtering and verify customer-field minimisation. |
| `owner_assign_order` | Confirms owner, active business/subscription, active staff membership, order-view/process grants and branch access; also calls the AAL2 helper. | This is a stronger step-up pattern. Retain and test owner, staff, order and branch isolation. |

The active-subscription helper is `apep_business_subscription_access_status`. Its exact production equivalent and renewal-state integration must be designed from the latest owner instruction; the QA helper cannot simply be copied.

## 3. Staff action and permission map in QA

| Action | Required QA permission | Data/function touched | Notes |
|---|---|---|---|
| `bootstrap` | Active membership + AAL2 + active subscription | Staff, business, branch access, permissions | Lists only the caller's active memberships; supports selecting among multiple businesses. |
| `store_read` | `store_view` | Storefronts, storefront items | Business-scoped. |
| `marketing_drafts_list` | `marketing_view` | Marketing drafts | Business-scoped. |
| `marketing_draft_save` | `marketing_create_drafts` | Marketing workspaces/drafts | Draft creation only; no publishing authority. |
| `tasks_list` | `tasks_view` | Tasks | Filters to assigned branches. |
| `task_update` | `tasks_update` | Tasks, business audit, products | Must preserve assigned-staff and business/branch scope. |
| `products_read` | `products_view` | Business products | Business-scoped. |
| `pos_products_list`, `pos_locations` | `pos_view` | Business products, stock locations | Branch/location scoped. |
| `stock_locations_list`, `stock_read` | `stock_view` | Stock locations/movements/products | Branch/location scoped. |
| `stock_products_list` | `stock_manage` | Business products | Write-capable workflow context; keep separate from stock visibility. |
| `stock_adjustment_create` | `stock_manage` | Create and post stock adjustment RPCs | **Block direct production port.** The QA action creates and immediately posts the adjustment. It has no independent approval or approved D-47 quantity/value threshold check. D-47 says unset limits do not grant authority; affected adjustments must be held for owner/independent approval until thresholds are approved. |
| `activity_list` | `activity_view` | Business audit log | Read-only audit view within business. |
| `reports_list` | `reports_view` | No data read | Deliberately returns HTTP 409 because the current AI reports are owner-scoped and lack `business_id`. This is a safe fail-closed control; keep reports unavailable until business scoping is correct. |
| `orders_list` | `orders_view` | Storefront order requests | Filters by business, assigned staff and assigned branches. Contains customer details; verify field minimisation and owner consent/role boundaries. |
| `order_assign_to_self`, `order_mark_completed` | `orders_process` | Storefront order requests and business audit | Requires the order to be assigned to the staff member and an assigned branch. |
| `customers_list` | `customers_view` | Storefront requests/customer details | Branch-scoped; customer access must be explicitly granted and audited. |
| `profile_update` | Self-profile only | Staff profile and business audit | Updates permitted display-name data; must not change global username or authentication identity. |
| `pos_sales_list` | `pos_view` | POS sales, lines, payment records | Business/branch scoped. |
| `pos_sale_create` | `pos_process_sales` | Creates a POS sale draft via `apep_create_pos_sale_draft` | Draft creation; validate product/location/branch. |
| `pos_sale_complete` | `pos_process_sales` | Completes a sale via `apep_complete_pos_sale` | Completion posts the sale through the QA workflow; test stock, accounting and idempotency. |
| `pos_record_payment` | `pos_record_payments` | Records manual POS payment via `apep_record_pos_payment` | This is an internal cash/bank/manual payment record, not a Paystack/PayPal provider transaction. It requires a client idempotency key. Keep provider checkout/payment functions separate. |

The QA permission keys are: `store_view`, `store_manage_drafts`, `marketing_view`, `marketing_create_drafts`, `tasks_view`, `tasks_update`, `products_view`, `stock_view`, `stock_manage`, `pos_view`, `pos_process_sales`, `pos_record_payments`, `orders_view`, `orders_process`, `customers_view`, `reports_view`, and `activity_view`.

These flags are QA implementation evidence, not a fully approved role/action schedule. The role matrix v0.3 remains unapproved.

## 4. Additional QA implementation findings

1. **CORS:** staff workspace currently permits any origin. Use an explicit, environment-specific allowlist in production.
2. **Owner permission changes:** `owner_set_permissions` lacks the AAL2 step-up used by `owner_assign_order`, and does not check package-included role/module/seat entitlements. High-priority correction before production.
3. **Stock adjustments:** QA immediately posts a stock adjustment after creation. D-47 has no approved numerical thresholds; production must hold these for independent approval until an approved schedule exists.
4. **Reports:** QA correctly blocks staff reports with HTTP 409 until AI reports are business-scoped. Do not remove this guard just to make the dashboard look complete.
5. **Customer details:** order/customer actions return names and contact fields. Ensure the role, branch, purpose and minimum-field policy is explicit before production.
6. **Service-role access:** the function uses a service-role client. Every action must independently prove caller identity, business ownership/membership, branch scope, permission and subscription state. Do not replace these checks with a generic admin client or UI-only gate.
7. **Permission grants:** QA `anon` has excessive effective privileges on `apep_business_staff_permissions`, including TRUNCATE. RLS does not protect TRUNCATE. See the production object manifest. No grant was changed.

## 5. Related production function constraints

- Production `apep-ai-generate` v17 has a provider-call path and user/conversation ownership check but no Command Centre business membership, branch or staff-permission check. Add tenant authorization before shared workspace use; provider configuration presence was not checked.
- Production Growth Control Centre APIs are admin-only and bound to the existing `growth` schema/business; they are not the new owner workspace API.
- Production referral visit and acquisition collectors are public/single-site customer attribution routes; they are not qualified-agent identity or multi-tenant business endpoints.
- Production customer follow-up dispatcher uses a private dispatch token and Brevo for existing customer lifecycle messages; it is not the owner subscription reminder workflow.
- QA `apep-business-staff-auth` v4 deliberately returns HTTP 409 for login and account creation. Keep it fail-closed.
- QA `apep-owner-subscription-checkout` v4 requires a Paystack `sk_test_` key and Turnstile; it is not a production checkout.
- QA `apep-ai-business-command-centre` v6 reports `mock_only_no_paid_api_calls`, has a hardcoded private QA user and makes no model calls.

## 6. Required production test cases before any deployment

- Cross-business and cross-branch ID substitution returns 403/404 without disclosing whether another tenant's record exists.
- A staff member without AAL2 cannot enter any protected staff workspace action.
- Owner permission changes require step-up MFA, verify the owner owns the selected business, and cannot grant roles/modules/seats outside the active package.
- Owner/manager cannot self-approve access elevation or financial actions.
- Staff cannot change their global identity, username, password, role, branch assignment or another employee's permissions.
- Staff loses access to one expired business without disabling the global identity or a separate active business membership.
- Staff reports remain blocked until report data has explicit business ownership and tenant-aware retrieval.
- Stock adjustments cannot post automatically when the required approved threshold/independent approval is missing.
- POS sale draft, completion and manual payment record are idempotent and reconcile correctly; manual payment recording is not confused with provider settlement.
- Customer/order details are available only to a role with explicit owner grant and assigned business/branch scope.
- Revoked membership and session termination take effect immediately across APIs, exports, reports and AI.

## 7. Disposition

The QA staff workspace is useful evidence of business/branch scoping and granular action gates, but it is not production-ready. The owner permission-grant action, package entitlement checks, CORS allowlist, anonymous table grants, stock-adjustment approval and business-scoped reporting must be resolved in reviewed source before a production function package is drafted.

No QA or production function, database, permission, grant, secret, payment setting, authentication provider, domain, DNS, website route or deployment was changed during this review.
