# APEP database default-privilege root-cause review

**Prepared:** 12 December 2026  
**Method:** read-only inspection of PostgreSQL `pg_default_acl`, effective role privileges and RLS flags.  
**Projects:** QA `bivuicydbggfpsdtcziy`; production `ccxxokxkxhakwwzqwqgn`.  
**Status:** security finding only. No default ACL, table ACL, RLS policy or database object was changed.

## 1. Finding: broad defaults apply to newly created public tables

The PostgreSQL catalog shows a public-schema default ACL for table objects (`defaclobjtype = 'r'`) in both environments.

| Environment | Default-ACL grantor | Default grantees | Default table privileges |
|---|---|---|---|
| QA | `postgres` | `anon`, `authenticated` | DELETE, INSERT, MAINTAIN, REFERENCES, SELECT, TRIGGER, TRUNCATE, UPDATE |
| Production | `supabase_admin` | `anon`, `authenticated` | DELETE, INSERT, MAINTAIN, REFERENCES, SELECT, TRIGGER, TRUNCATE, UPDATE |

This is the likely source of the broad effective table grants found on newly created public tables. The grants are stored as database default privileges, not necessarily as individual GRANT statements in each migration. A table-by-table correction alone will not prevent the same grants from being inherited by future tables.

The two accessible production migration source files were inspected. The AI OS core migration creates user-scoped tables and RLS policies but contains no broad anon table GRANT. A source search did not locate the default ACL configuration in the accessible repository migration files. The authoritative current default is visible in the database catalog.

## 2. Effective TRUNCATE privilege scope

| Environment | Public tables with effective authenticated TRUNCATE | Public tables with effective anon TRUNCATE |
|---|---:|---:|
| QA | 6 | 6 |
| Production | 31 | 18 |

In QA, the six tables include `apep_business_staff_permissions`, `courses`, `enrollments`, `lesson_progress`, `lessons` and `student_profiles`.

In production, authenticated has effective TRUNCATE on 31 public tables, including the existing AI conversations/messages/preferences/context/usage/audit tables, customer lifecycle and follow-up tables, referral/commission tables, course/entitlement-related tables, digital products and forum poll objects. Anon has effective TRUNCATE on 18 of those tables, including AI preferences, customer lifecycle/follow-up, referral/commission, digital products and forum poll objects.

All 37 tables in the combined QA/production TRUNCATE result have RLS enabled. RLS does not govern TRUNCATE. Ordinary PostgREST table requests are not an arbitrary SQL execution endpoint; this catalog result alone does not prove that a remote caller can execute TRUNCATE. No HTTP, SQL-injection, arbitrary SQL or exposed-RPC exploitability test was performed. The effective database grants are nevertheless broader than the intended application role boundaries and must be addressed.

## 3. Why this is a release blocker

- RLS row policies are not a substitute for least-privilege table ACLs.
- Table-level TRUNCATE, REFERENCES, TRIGGER and MAINTAIN privileges are not constrained by ordinary row-level policies.
- Future public tables inherit the broad defaults unless the default ACL is corrected or each new table is explicitly hardened after creation.
- The default affects both anon and authenticated roles, not just anonymous access.
- The current production AI, referral, customer and digital-product tables are sensitive and should not rely on a default grant-all posture.
- The current QA staff permission table is itself affected.

## 4. Safe remediation design (not executed)

The recommended remediation has two coordinated parts:

1. **Correct future defaults:** review and amend the public-schema default privileges for the actual object-creating role(s) in each project so new public tables do not automatically receive broad anon/authenticated table-level privileges. Do not apply a blind blanket change; confirm the object creator, default ACL scope and required application contracts first.
2. **Correct existing tables:** prepare table-specific grants. Revoke unnecessary TRUNCATE, TRIGGER, REFERENCES, MAINTAIN and other DML privileges from anon/authenticated. Explicitly grant only the required operations to authenticated/service roles and retain the minimum public SELECT access needed for published digital products, forum content and active referral offers.
3. **Review functions:** inspect exposed RPCs, SECURITY DEFINER functions, service-role Edge Functions, ownership, search paths, role membership and any dynamic SQL that could exercise elevated privileges.
4. **Test in isolation:** verify existing public product/forum reads, authenticated owner workflows, staff functions, AI, referral and customer lifecycle operations, plus negative access tests. Use a disposable database or a dedicated isolated QA branch.
5. **Plan rollback:** capture before/after default ACL and table ACL snapshots, document the exact migration, confirm all required grants and define rollback.
6. **Separate approval:** production default ACL and table ACL changes require explicit owner approval. No production changes are authorized by this review.

## 5. Release status

This is a high-priority security gate. It must be resolved before the Command Centre production release and should also be reviewed as a platform-wide hardening item for existing production services.

No SQL was executed to change ACLs. No RLS policy, function, secret, payment, website, DNS or deployment was changed.


## 6. Function EXECUTE defaults and SECURITY DEFINER review

The same default-privilege inspection found public-schema function defaults granting EXECUTE to both anon and authenticated roles in QA and production.

Current function catalog counts:
- QA: 107 functions with anon/authenticated EXECUTE; 6 anon-executable; 107 authenticated-executable; 98 SECURITY DEFINER functions, of which 66 are authenticated-executable and 2 anon-executable.
- Production: 35 functions with anon/authenticated EXECUTE; 7 anon-executable; 33 authenticated-executable; 41 SECURITY DEFINER functions, of which 25 are authenticated-executable and 2 anon-executable.

The two anonymous SECURITY DEFINER routes in QA are the public storefront reader and public order submission. The order submission validates store, product, price, stock and customer fields but has no explicit CAPTCHA/rate-limit/idempotency control in its definition. Production's two anonymous SECURITY DEFINER routes are public certificate verification (certificate number + verification code) and verified/active public provider listing.

The full function ACL and definition review is documented in [APEP QA and production function-ACL review](apep-command-centre-function-acl-review-20261212.md). The QA authenticated role has USAGE on the private schema, while production authenticated/anon roles do not. The database session did not expose a readable PostgREST schema list, so QA private-schema non-exposure must be verified in the project API settings before release.

Default function EXECUTE grants must be reviewed and narrowed alongside table defaults. No function was invoked for this review; no function grant or definition was changed.
