# APEP QA migration source archaeology follow-up

**Prepared:** 12 December 2026  
**Scope:** read-only Git branch/tree and file-content review.  
**QA project:** `bivuicydbggfpsdtcziy`  
**Production project:** `ccxxokxkxhakwwzqwqgn`  
**Status:** provenance investigation only. No migration replay or database change.

## 1. Why this follow-up was needed

The 124-entry crosswalk identified 22 applied ledger entries without a matching source filename in the best candidate branch. A filename absence in one branch does not establish that no source exists anywhere in repository history. A read-only search was therefore made across additional branches and their Git trees.

## 2. Additional source locations inspected

The following QA repository branches were inspected by commit tree:
- `qa/migration-static-audit-20261209`
- `recovery/inventory-cost-migrations-20261209`
- `qa/nearby-leads-isolated-20261212`
- `qa/business-audit-trail-20261202`
- `qa/finance-journal-line-integrity-20261209`
- `qa/pos-accounting-posting-20261205`
- `qa/nearby-lead-contact-details-20261211`
- `qa/phase1-business-owner-foundation`
- `qa/pos-sale-completion-20261203`
- `qa/manual-pos-payments-20261203`
- `qa/subscription-admin-guard-fix-20261210`
- `qa/staff-account-foundation-20261205`
- `qa/transaction-audit-trail-20261205-rebased`

The branches share substantial migration history. The additional trees exposed useful adjacent source material, but they did not establish the original SQL payload for the still-unmatched applied ledger entries.

## 3. Adjacent material found, and how it must be treated

| Material found | What it establishes | What it does not establish |
|---|---|---|
| `proposals/phase1-business-owner-foundation.sql` | A QA-only owner/business/branch proposal exists. It is explicitly marked NOT APPLIED. | It is not the original applied SQL for `apep_phase1_business_owner_foundation` or `apep_command_center_foundation_v1`. |
| `proposals/phase1-business-owner-permission-correction.sql` | A separate permission-correction proposal exists. | It is not an applied migration source or proof of database state at application time. |
| `supabase/qa-patches/20261202_apep_business_audit_actor_index.sql` | A QA-only actor-index patch exists. | It is not proof of the complete original `business_change_audit_trail` migration payload. |
| `supabase/reconstructed-baseline/*_RECONSTRUCTED_NOT_FOR_REPLAY.sql` | Later reconstructed baseline definitions exist for selected business, staff, audit and inventory objects. | They are expressly reconstructed, not historical originals, and must not be replayed as applied migrations. |
| `supabase/recovered-applied-sql/20261209/*.recovered.sql` | Recovered SQL copies exist for a number of 9 December migrations. | The `.recovered.sql` suffix and repository location alone do not prove byte-for-byte identity with the SQL originally applied to QA. Content provenance and hash evidence are still required. |
| Later branch migration files | Additional candidate SQL exists for stock, POS, subscription, staff and support workflows. | A later migration with a related name cannot be mapped to a different applied version without version-specific evidence. |

The two phase-one proposal files and reconstructed baseline files must remain proposal/reconstruction material. Do not rename them to appear as original migration files.

## 4. What remains unresolved

The original applied SQL for the 22 entries classified as “no matching source file found” in the 124-entry crosswalk remains unverified. The adjacent material above may help reconstruct intent or explain object history, but it cannot close historical provenance by itself.

The repeated migration names in the QA ledger also remain a separate issue. In particular, multiple applied versions named `apep_business_subscription_rpc_enforcement_qa`, `apep_subscription_guard_helper_privileges_qa` and `apep_subscription_guard_rls_execute_qa` require version-specific ordering and payload evidence. A single same-name source file must not be reused as if it proves multiple applied payloads.

## 5. Safe next recovery path

1. Search the complete Git history and relevant PR/commit attachments for original SQL payloads, including any files or patches not present in current branch trees.
2. For each candidate, preserve its repository, branch, commit SHA, path, blob SHA, authoring context and whether it is labelled proposal, recovered, reconstructed or applied.
3. Where a recovered copy exists, compare its content against any preserved deployment artifact, migration execution log or CI artifact that can establish the applied payload. A matching filename is not enough.
4. If the original payload cannot be established, mark it “historical source unavailable”. Use current database definitions only to prepare a new, explicitly reconstructed production baseline after object-by-object review.
5. Never change the QA or production migration ledger to force a match. Never replay reconstructed SQL as if it were an original applied migration.

## 6. Safety record

This investigation used repository branch/tree and source-file reads only. No SQL was executed against either Supabase project. No migration was applied, renamed, deleted or rewritten. No database, RLS policy, grant, function, Auth setting, secret, payment service, website, DNS, customer record or deployment was changed.

**Release implication:** the historical migration source gate remains BLOCKED. The correct route is a new production-specific baseline, validated on a disposable database, not a blind QA migration replay.
