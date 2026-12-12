# APEP QA and production anonymous-role ACL review

**Prepared:** 12 December 2026  
**Method:** read-only PostgreSQL privilege checks, RLS flags and pg_policies metadata.  
**Projects:** QA `bivuicydbggfpsdtcziy`; production `ccxxokxkxhakwwzqwqgn`.  
**Status:** security finding and remediation planning only. No grant, policy or table was changed. No HTTP/PostgREST exploitability test was performed.

## 1. Summary

| Measure | QA | Production |
|---|---:|---:|
| Public/private tables with effective anon privileges | 10 | 22 |
| Tables with effective anon TRUNCATE | 6 | 18 |
| Tables with effective anon INSERT/UPDATE/DELETE | 5 | 18 |
| RLS enabled on all listed tables | Yes | Yes |
| Tables with anon/public row policy | 5 | 10 |

The listed tables have RLS enabled. Where no anon/public policy exists, ordinary row-level access is denied by RLS. Where a public/anon policy exists, the inspected policies are SELECT policies. RLS does not govern TRUNCATE. Effective TRUNCATE privileges are therefore an important least-privilege concern even though no exploitability test was performed.

## 2. QA effective anon privileges

| Table | SELECT | INSERT | UPDATE | DELETE | TRUNCATE | Anon/public policy |
|---|---:|---:|---:|---:|---:|---|
| `apep_business_staff_permissions` | Yes | No | No | No | Yes | None |
| `courses` | Yes | Yes | Yes | Yes | Yes | None |
| `digital_products` | Yes | No | No | No | No | Public SELECT where published |
| `enrollments` | Yes | Yes | Yes | Yes | Yes | None |
| `forum_categories` | Yes | No | No | No | No | Anon/authenticated SELECT of active categories |
| `forum_posts` | Yes | No | No | No | No | Anon/authenticated SELECT of visible posts |
| `forum_topics` | Yes | No | No | No | No | Anon/authenticated SELECT of open/locked topics |
| `lesson_progress` | Yes | Yes | Yes | Yes | Yes | None |
| `lessons` | Yes | Yes | Yes | Yes | Yes | None |
| `student_profiles` | Yes | Yes | Yes | Yes | Yes | Anon/authenticated SELECT policy for public forum profiles |

High-priority QA concern: `public.apep_business_staff_permissions` has effective anon SELECT and TRUNCATE privileges, plus REFERENCES and TRIGGER, despite having no anon row policy. RLS blocks ordinary row access, but does not protect TRUNCATE. The course, enrolment, lesson and student-profile tables also have broad effective anon DML/TRUNCATE grants without anon row policies. The public student-profile policy is SELECT-only; it does not authorize writes.

## 3. Production effective anon privileges

All 22 listed production tables have RLS enabled.

| Table | Effective anon privilege pattern | Anon/public row policy |
|---|---|---|
| `apep_ai_preferences` | SELECT, INSERT, UPDATE, DELETE, TRUNCATE | None |
| `apep_customer_followup_preferences` | SELECT, INSERT, UPDATE, DELETE, TRUNCATE | None |
| `apep_customer_followups` | SELECT, INSERT, UPDATE, DELETE, TRUNCATE | None |
| `apep_customer_lifecycle_events` | SELECT, INSERT, UPDATE, DELETE, TRUNCATE | None |
| `apep_customer_recommendations` | SELECT, INSERT, UPDATE, DELETE, TRUNCATE | None |
| `apep_customer_referrals` | SELECT, INSERT, UPDATE, DELETE, TRUNCATE | None |
| `apep_customer_signal_scores` | SELECT, INSERT, UPDATE, DELETE, TRUNCATE | None |
| `apep_customer_signals` | SELECT, INSERT, UPDATE, DELETE, TRUNCATE | None |
| `apep_lifecycle_experiments` | SELECT, INSERT, UPDATE, DELETE, TRUNCATE | None |
| `apep_referral_attributions` | SELECT, INSERT, UPDATE, DELETE, TRUNCATE | None |
| `apep_referral_commissions` | SELECT, INSERT, UPDATE, DELETE, TRUNCATE | None |
| `apep_referral_eligible_offers` | SELECT, INSERT, UPDATE, DELETE, TRUNCATE | Public SELECT for eligible/current offers |
| `apep_referral_opportunities` | SELECT, INSERT, UPDATE, DELETE, TRUNCATE | None |
| `digital_products` | SELECT, INSERT, UPDATE, DELETE, TRUNCATE | Public SELECT for published products |
| `forum_poll_option_counts` | SELECT, INSERT, UPDATE, DELETE, TRUNCATE | Anon/authenticated SELECT |
| `forum_poll_options` | SELECT, INSERT, UPDATE, DELETE, TRUNCATE | Anon/authenticated SELECT |
| `forum_polls` | SELECT, INSERT, UPDATE, DELETE, TRUNCATE | Anon/authenticated SELECT |
| `forum_topic_vote_counts` | SELECT, INSERT, UPDATE, DELETE, TRUNCATE | Anon/authenticated SELECT |
| `forum_categories` | SELECT only | Anon/authenticated SELECT of active categories |
| `forum_post_reaction_counts` | SELECT only | Anon/authenticated SELECT |
| `forum_posts` | SELECT only | Anon/authenticated SELECT of visible posts |
| `forum_topics` | SELECT only | Anon/authenticated SELECT of open/locked topics |

The most sensitive concern is the effective TRUNCATE privilege on existing production customer lifecycle, AI preference, referral/commission and digital-product tables. The inspected policies for the 12 customer lifecycle/AI/referral tables do not include anon/public row access. The public/anon policies found on digital products, referral offers and forum tables are SELECT policies; they do not grant row-level writes. However, RLS does not block TRUNCATE.

## 4. Interpretation and limitations

- These are effective PostgreSQL role privileges, not proof that a public HTTP request can execute every listed operation.
- Supabase PostgREST does not expose arbitrary SQL or a direct TRUNCATE endpoint through ordinary table REST operations. This review did not probe endpoints, attempt SQL injection, invoke functions or test exploitability.
- A security-definer function, exposed SQL execution path, compromised credential or other privileged route can change the risk. Review every exposed RPC/Edge Function that executes with elevated privileges.
- The presence of an anon/public SELECT policy does not imply permission to INSERT, UPDATE, DELETE or TRUNCATE.
- RLS is still valuable for row access, but it is not a replacement for least-privilege table grants, especially for TRUNCATE and other table-level privileges.
- No secrets, customer row contents, business row contents or payment records were retrieved.

## 5. Required remediation approach

1. Inventory the exact intended public read/write use for each table. Preserve required public product, forum and referral-offer reads.
2. Identify the migration/default-privilege source that granted broad anon privileges. Do not apply blanket revokes without confirming which public routes rely on them.
3. Prepare least-privilege grants by table and operation: only the minimum required SELECT/INSERT/UPDATE/DELETE for the intended public contract; no anon TRUNCATE, TRIGGER or REFERENCES unless a documented technical requirement exists.
4. Preserve authenticated-user and service-role access paths. Review function owners, SECURITY DEFINER search paths, role membership and exposed RPCs.
5. Apply any production correction only after explicit owner approval, with a tested rollback and before/after privilege snapshots.
6. Verify with SQL catalog checks and permitted HTTP/PostgREST negative tests that anonymous callers cannot read or mutate private customer, AI, referral, business or financial records, and that legitimate public product/forum reads continue to work.
7. Keep the QA staff-permissions grant as a separate QA correction. Do not assume a QA fix automatically corrects production.

**Release disposition:** high-priority least-privilege review is required before production release. No production grants, RLS policies, functions, secrets, payments or deployments were changed.
