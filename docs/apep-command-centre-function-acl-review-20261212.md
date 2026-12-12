# APEP QA and production function-ACL review

**Prepared:** 12 December 2026  
**Method:** read-only PostgreSQL default ACL, function privilege and function-definition inspection.  
**Projects:** QA `bivuicydbggfpsdtcziy`; production `ccxxokxkxhakwwzqwqgn`.  
**Status:** security review only. No function grants, definitions, schemas or API settings were changed.

## 1. Default function privileges

The PostgreSQL catalog shows default privileges on public-schema functions (`defaclobjtype = 'f'`) granting EXECUTE to both `anon` and `authenticated` in QA and production. As with table defaults, newly created public functions can inherit broad execute permissions unless the migration explicitly revokes or narrows them.

The current effective inventory is:

| Measure | QA | Production |
|---|---:|---:|
| Functions with anon or authenticated EXECUTE | 107 | 35 |
| Anon-executable functions | 6 | 7 |
| Authenticated-executable functions | 107 | 33 |
| SECURITY DEFINER functions in public/private | 98 | 41 |
| Authenticated-executable SECURITY DEFINER functions | 66 | 25 |
| Anon-executable SECURITY DEFINER functions | 2 | 2 |

The high SECURITY DEFINER counts do not by themselves prove a vulnerability. Many are intended wrapper/implementation functions with explicit identity, owner, admin or business-scope checks. Each exposed function still needs a reviewed authorization contract.

## 2. Current anonymous SECURITY DEFINER functions

### QA

**`public.apep_get_public_storefront(text)`**
- SECURITY DEFINER with `row_security=off`.
- Validates the slug and returns only a storefront where `status='published'` and `public_enabled=true`.
- Returns published store details and visible/available items, including configured public contact details.
- The internal product/orderable/stock checks are business-scoped.
- Release requirement: confirm public fields are intended for publication, preserve the published/public-enabled filter, and apply privacy review to contact/address fields.

**`public.apep_submit_public_store_order(...)`**
- SECURITY DEFINER with `row_security=off`.
- Accepts an unauthenticated public order request for a published/public-enabled storefront.
- Validates customer name, email/phone format, message length, item count, quantity, store-item ownership, product activity, current price, offer validity, currency consistency and recorded stock.
- Inserts a public order request into the business's storefront request table.
- No explicit CAPTCHA/Turnstile, per-IP/per-store rate limit, idempotency token or duplicate-submission guard appears in the function definition.
- Release requirement: add a reviewed anti-abuse/rate-limit and idempotency design before any production public order route is enabled. Preserve server-side price/stock validation.

### Production

**`public.get_public_certificate(text,text)`**
- SECURITY DEFINER with RLS on.
- Returns certificate details only when both the certificate number and verification code match.
- Release requirement: preserve the verification-code check, minimise returned personal information and add appropriate request-rate controls.

**`public.get_public_providers()`**
- SECURITY DEFINER with RLS on.
- Returns only active providers whose general and professional verification statuses are both VERIFIED.
- Returns public profile/service and rating/availability fields.
- Release requirement: keep the verified/active filter and review which provider fields are intended for public display.

The remaining anon-executable functions are primarily timestamp/trigger/count helpers. Trigger functions should not be treated as application RPCs merely because the role has EXECUTE; verify the actual API exposure and calling context.

## 3. Authenticated SECURITY DEFINER functions

QA currently has 66 authenticated-executable SECURITY DEFINER functions, including private admin implementations for agent review, subscription review, support ticket administration, nearby-lead claims/exports, stock/transfer posting, finance journals and task access helpers. Production has 25 authenticated-executable SECURITY DEFINER functions, including administrator operations, certificate administration, provider onboarding/review, service-request creation, forum voting and course eligibility.

The source/catalog review shows several explicit controls:
- Production administrator functions use an admin identity check and have `row_security=on`.
- Public certificate verification requires both certificate number and verification code.
- QA business/stock/finance wrappers use authenticated identity and owner/business checks in their implementation.
- QA admin implementation functions are in the private schema and use restricted search paths in the inspected definitions.

These are source-level observations, not proof that every function is correctly authorized. A complete function-by-function test is still required.

## 4. Private schema exposure check

- QA: `authenticated` has USAGE on schema `private`; `anon` does not.
- Production: neither `anon` nor `authenticated` has USAGE on schema `private`.
- The SQL session did not return a readable PostgREST exposed-schema configuration value. Therefore this review does **not** certify whether QA `private` is included in the Supabase Data API exposed-schema list.
- Before release, explicitly verify that `private` is not exposed through the Data API. Keep sensitive implementation functions in non-exposed schemas and invoke them only through reviewed public wrappers that authenticate, authorize and validate the caller.

## 5. Required function privilege remediation

1. Review and correct default function privileges for the actual object-creating roles so new public functions do not automatically receive EXECUTE for anon/authenticated.
2. Explicitly grant EXECUTE only to the roles required by each public RPC. Keep service-role access separate and avoid broad authenticated grants on private implementation functions unless needed by a safe wrapper architecture.
3. For each SECURITY DEFINER function, verify owner, fixed search_path, row_security setting, auth.uid/admin/owner/tenant checks, input validation, output minimisation, transaction boundaries and audit behaviour.
4. Confirm that private schemas are not exposed through PostgREST; verify API schema configuration in the Supabase project settings.
5. Add anti-abuse controls to the public storefront order submission path before production.
6. Preserve intended public certificate/provider/storefront/product/forum reads with narrow explicit grants and SELECT-only policies.
7. Validate all allowed and denied calls through isolated HTTP/RPC tests. Do not use broad default EXECUTE as a substitute for function-level authorization.

## 6. Safety record

This review read only PostgreSQL catalogs and function definitions. It did not call any public RPC, submit an order, read customer rows, execute a SECURITY DEFINER function, test an exploit, alter API settings or change grants.

No function, schema, secret, payment, website, DNS or production deployment was changed.
