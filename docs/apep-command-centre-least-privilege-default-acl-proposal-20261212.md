# APEP least-privilege default ACL proposal (source only)

**Prepared:** 12 December 2026  
**Status:** Proposal for isolated validation only. Not an approved migration and not executable authorization.  
**Scope:** PostgreSQL default privileges for public-schema tables, sequences and functions.  
**Environments inspected:** QA `bivuicydbggfpsdtcziy`; production `ccxxokxkxhakwwzqwqgn`.  
**Production changes:** None. No SQL in this document has been applied.

## 1. Evidence confirmed

A fresh read-only inspection of the QA database's `pg_default_acl` confirmed two object-creating roles with public-schema defaults:

| QA object creator | Object type | Default grantees | Recorded default privileges |
|---|---|---|---|
| `postgres` | Tables | `anon`, `authenticated`, `service_role` | SELECT, INSERT, UPDATE, DELETE, TRUNCATE, REFERENCES, TRIGGER, MAINTAIN |
| `supabase_admin` | Tables | `anon`, `authenticated`, `service_role` | SELECT, INSERT, UPDATE, DELETE, TRUNCATE, REFERENCES, TRIGGER, MAINTAIN |
| `postgres` | Sequences | `anon`, `authenticated`, `service_role` | USAGE, SELECT, UPDATE |
| `supabase_admin` | Sequences | `anon`, `authenticated`, `service_role` | USAGE, SELECT, UPDATE |
| `postgres` | Functions | `anon`, `authenticated`, `service_role` | EXECUTE |
| `supabase_admin` | Functions | `anon`, `authenticated`, `service_role` | EXECUTE |

The previous read-only production review identified `supabase_admin` as the public-schema default-ACL owner there, with broad table, sequence and function defaults for `anon` and `authenticated`. The production catalog was not modified or re-queried in this QA-only checkpoint.

A separate QA schema-privilege check found:
- `anon`: no USAGE on schema `private`.
- `authenticated`: USAGE on schema `private`.
- `service_role`: USAGE on schema `private`.

The SQL session cannot read the effective PostgREST exposed-schema configuration: `current_setting('pgrst.db_schemas', true)` returned NULL. Therefore, this does **not** establish whether `private` is exposed through the Data API. The project API settings must be checked directly. Do not expose `private`.

## 2. Proposed security outcome

For future objects created in the public schema:

1. Do not automatically grant table DML, TRUNCATE, REFERENCES, TRIGGER or MAINTAIN to `anon` or `authenticated`.
2. Do not automatically grant sequence USAGE, SELECT or UPDATE to `anon` or `authenticated`.
3. Do not automatically grant function EXECUTE to `anon` or `authenticated`; review and explicitly grant only each required RPC.
4. Preserve owner/administrator and `service_role` capabilities required for managed migrations and trusted server-side operations. Do not change their defaults without a separate role/ownership review.
5. Keep RLS enabled on every exposed table. ACL hardening and RLS are separate controls; both are required.
6. Preserve deliberate public read routes only through reviewed, narrowly scoped grants and policies. A default-deny change must not silently break the published digital-product catalogue, public forum content, referral offer reads, certificate verification, verified-provider listing or other approved public routes.
7. Keep SECURITY DEFINER functions out of exposed schemas unless there is a documented need, a fixed search_path, strict input validation, explicit authorization, minimal owner privileges and explicit EXECUTE grants.

## 3. Source-only SQL shape for isolated validation

The following is a **review template**, not an approved migration. It must not be pasted into QA or production. Confirm the exact role ownership, default ACLs, Supabase-managed object creation paths and required application contracts first.

```sql
-- TEMPLATE ONLY. DO NOT APPLY.
-- Run only in a disposable database after role/ownership review.

-- For each verified object-creating role, remove automatic public-schema
-- table privileges from untrusted application roles:
ALTER DEFAULT PRIVILEGES FOR ROLE <verified_creator>
IN SCHEMA public
REVOKE ALL ON TABLES FROM anon, authenticated;

-- Remove automatic public-schema sequence privileges:
ALTER DEFAULT PRIVILEGES FOR ROLE <verified_creator>
IN SCHEMA public
REVOKE ALL ON SEQUENCES FROM anon, authenticated;

-- Remove automatic public-schema function execution privileges:
ALTER DEFAULT PRIVILEGES FOR ROLE <verified_creator>
IN SCHEMA public
REVOKE EXECUTE ON FUNCTIONS FROM anon, authenticated;

-- Then grant only reviewed per-object access in separate, explicit statements.
-- Do not add blanket grants to public, anon or authenticated.
```

Before any executable migration is produced, inspect whether function EXECUTE is also inherited through PUBLIC and determine the intended handling of PUBLIC separately. Do not blindly revoke PUBLIC function execution across the project: that could break required RPCs or platform-managed functions. The template above intentionally does not alter PUBLIC.

## 4. Required disposable-database test plan

The proposal is not ready to apply to the shared QA project. Validate it first in a disposable PostgreSQL instance with equivalent roles and Supabase-relevant extensions.

### Before/after evidence
- Capture `pg_default_acl` for every actual object creator, by schema and object type.
- Capture effective table, sequence and function privileges for `anon`, `authenticated`, `service_role` and the object owner.
- Record RLS status and policies for every exposed table.
- Record the exact Data API exposed-schema list from project configuration, not from a SQL guess.
- Inventory every public RPC and SECURITY DEFINER function with its intended caller.

### Positive tests
- Approved public catalogue and forum reads continue to work.
- Required public certificate/provider lookups continue to work.
- Approved referral-offer reads continue to work.
- Authenticated owner and staff workflows retain only their approved per-object access.
- Trusted Edge Functions using service-role access continue to work.
- New test tables, sequences and functions receive no unintended anon/authenticated defaults.

### Negative tests
- Anonymous users cannot write, truncate, alter, trigger or reference protected business tables.
- Authenticated users cannot write or truncate tables without an explicit object-level grant and matching RLS policy.
- Users cannot call internal or privileged RPCs without explicit EXECUTE permission and server-side authorization.
- One tenant cannot access another tenant's rows, storage objects, exports or RPC results.
- Private schemas are not exposed through the Data API.
- No test relies on UI hiding as an authorization control.

### Rollback and change control
- Preserve before-state catalog snapshots.
- Prepare a reversible migration and exact rollback SQL only after the disposable tests pass.
- List each public route and authenticated workflow affected by the proposed changes.
- Obtain separate owner approval before applying anything to the shared QA database.
- Obtain separate explicit owner approval before any production change.
- After any approved application, rerun catalog checks, Supabase security advisors and positive/negative workflow tests.

## 5. Open blockers

1. Confirm the actual PostgREST exposed-schema list in QA project API settings; specifically confirm `private` is absent.
2. Re-query production default ACLs at the next authorized read-only checkpoint and compare every creator/object type.
3. Identify every role that creates public objects through migrations, dashboard tooling, extensions or managed Supabase services.
4. Map public SELECT/RPC contracts before narrowing any existing grants.
5. Determine whether PUBLIC function EXECUTE is present on any affected defaults or existing functions.
6. Complete disposable replay and negative/positive tests.
7. Keep the shared QA and production ACLs unchanged until explicit approval.

## 6. Current disposition

**Finding confirmed; remediation not applied.** The QA defaults remain broad. The private-schema API exposure question remains unresolved because the exposed-schema setting is not readable through the available SQL session. Production remains on HOLD.

No grants, default ACLs, RLS policies, functions, API settings, secrets, payment settings, customer data or deployments were changed.
