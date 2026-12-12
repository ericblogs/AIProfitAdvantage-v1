# APEP Certification QA: 124-entry migration source crosswalk

**Prepared:** 12 December 2026  
**QA project:** `bivuicydbggfpsdtcziy`  
**Production project:** `ccxxokxkxhakwwzqwqgn`  
**QA applied migration ledger:** 124 entries  
**Source candidate branch:** `qa/nearby-lead-contact-details-20261211`  
**Source branch commit:** `b057346b02a6805b447f5c826de1bae9ae8708f1`  
**Source branch status:** draft PR #21, not merged.  
**Purpose:** evidence and release planning only. This is not a replay manifest and does not authorize production deployment.

## 1. Results

The live QA ledger contains 124 applied entries. The inspected candidate branch contains 104 numbered SQL files. A filename-based crosswalk produces:

| Classification | Entries |
|---|---:|
| Exact version and name in candidate filename | 28 |
| Same name, different version prefix | 67 |
| Same version prefix, different name | 1 |
| Near-name candidate only | 5 |
| Proposal only, not applied source | 1 |
| No matching source file found | 22 |
| **Total ledger entries** | **124** |

These are filename classifications only. Even an exact version-and-name filename does not prove that the file contents equal the original SQL payload applied to QA. A name-only match, a nearby filename, a reconstructed file or a proposal must not be represented as recovered original SQL.

## 2. Production ledger comparison

The production migration ledger contains 122 entries. Only one migration name is shared with the QA ledger:

| Migration name | QA version | Production version | Disposition |
|---|---|---|---|
| `establish_forum_schema_and_rls` | `20260904203014` | `20260905045948` | Already represented in production migration history; do not replay as a new migration. |

No QA Command Centre migration name in this crosswalk is already recorded in the production migration ledger. This does not prove that every underlying object is absent: production may contain existing objects with different names or equivalent responsibilities. Compare object definitions and application contracts before proposing new production objects.

The live schema inventory reports 79 QA tables and 55 production tables. The QA inventory contains the Command Centre-specific business, branch, purchasing, goods receipt, stock, POS, financial journal, storefront/marketing, staff, agent, owner subscription, support and task object families. No same-named production equivalents for those Command Centre table families were found in the production table inventory. The production project remains the existing Academy/Growth and digital-product environment.

## 3. Complete QA ledger-to-source crosswalk

| Applied version | Applied migration name | Candidate source file | Candidate Git blob SHA | Classification |
|---|---|---|---|---|
| `20260904171545` | `reconcile_apep_certification_authority_schema` | Not found |  | No matching source file found |
| `20260904171727` | `align_student_profile_rls` | Not found |  | No matching source file found |
| `20260904171754` | `align_certification_function_privileges` | Not found |  | No matching source file found |
| `20260904203014` | `establish_forum_schema_and_rls` | Not found |  | No matching source file found |
| `20261011181112` | `create_apep_qa_digital_products_catalogue` | Not found |  | No matching source file found |
| `20261108211824` | `apep_command_center_foundation_v1` | Not found |  | No matching source file found |
| `20261108211845` | `apep_command_center_foundation_fk_indexes` | Not found |  | No matching source file found |
| `20261116133028` | `apep_qa_authenticated_read_only_access` | Not found |  | No matching source file found |
| `20261116133233` | `apep_qa_owner_only_select_policies` | Not found |  | No matching source file found |
| `20261130195917` | `apep_phase1_business_owner_foundation` | Not found |  | No matching source file found |
| `20261130200147` | `apep_phase1_business_owner_permission_correction` | Not found |  | No matching source file found |
| `20261201010058` | `apep_qa_profile_and_activation_controls` | `20261201010000_apep_qa_profile_and_activation_controls.sql` | `653c8db1c8af728d21f08b3ced90e0623af68c35` | Same name; version differs |
| `20261201145653` | `certificate_verification_rate_limit_qa` | Not found |  | No matching source file found |
| `20261201150109` | `restrict_direct_public_certificate_rpc_qa` | Not found |  | No matching source file found |
| `20261202071747` | `business_change_audit_trail` | Not found |  | No matching source file found |
| `20261202083905` | `apep_business_product_catalogue_owner_scoped` | Not found |  | No matching source file found |
| `20261202093923` | `apep_stage_b_c_purchasing_inventory_foundation` | `20261202100000_apep_stage_b_c_purchasing_inventory_foundation.sql` | `2356e131af2a4cd194af84ce081eab1507ed78af` | Same name; version differs |
| `20261202094502` | `apep_purchase_order_draft_rpc` | `20261202113000_apep_purchase_order_draft_rpc.sql` | `099104c924ec6d05908773814f7528a9b84ab65a` | Same name; version differs |
| `20261202094654` | `apep_goods_receipt_draft_rpc` | `20261202120000_apep_goods_receipt_draft_rpc.sql` | `11eb3ad08f768d17a12268d862e365fe5719630a` | Same name; version differs |
| `20261202100635` | `apep_stock_transfer_draft_foundation` | `20261202140000_apep_stock_transfer_draft_foundation.sql` | `c677753fb9c03065ea2bc2a15ffb7c0030c4ac80` | Same name; version differs |
| `20261202100702` | `apep_stock_transfer_draft_rpc_authenticated_only` | `20261202141000_apep_stock_transfer_draft_rpc_authenticated_only.sql` | `e420e5ba3f837f2f45d06e4fd7dcc395a64da241` | Same name; version differs |
| `20261202102456` | `apep_pos_draft_sales_qa_only` | `20261202150000_apep_pos_draft_sales_qa_only.sql` | `264d2d9565fcaffdb88d6cac7488fe289cfb54e2` | Same name; version differs |
| `20261202102711` | `apep_pos_revoke_anon_select_qa` | `20261202153000_apep_pos_revoke_anon_select_qa.sql` | `27d3fda3983bc7e3bfd0a54ca10b24143d0212f6` | Same name; version differs |
| `20261202102833` | `apep_stage_b_c_privilege_hardening_qa` | `20261202160000_apep_stage_b_c_privilege_hardening_qa.sql` | `96126e5b46c88e0546a05f3fc1ad1ac7b0db5a63` | Same name; version differs |
| `20261202113727` | `apep_supplier_receipt_camera_confirm_posting` | `20261202170000_apep_supplier_receipt_camera_confirm_posting.sql` | `8a5dec7d3fba5d5393ea48e4917593cd703dd0a8` | Same name; version differs |
| `20261202113755` | `apep_receipt_capture_optional_image_hash` | `20261202171000_apep_receipt_capture_optional_image_hash.sql` | `64a6c5ba25646b380ea6e567140647cf0ea8bb7e` | Same name; version differs |
| `20261202114123` | `apep_receipt_capture_rpc_lock_privilege_fix` | `20261202172000_apep_receipt_capture_rpc_lock_privilege_fix.sql` | `b2ca28065f8f0c809c3ec5e4e22b66df6cfbb13c` | Same name; version differs |
| `20261202114332` | `apep_receipt_duplicate_reference_and_branch_guard` | `20261202173000_apep_receipt_duplicate_reference_and_branch_guard.sql` | `3f4847d3871f99895d2d794dce570f38e41816c2` | Same name; version differs |
| `20261202114500` | `apep_receipt_posting_private_definer_wrapper` | `20261202174000_apep_receipt_posting_private_definer_wrapper.sql` | `da0868b5609c8dda8c74e4d100efc8de11e96893` | Same name; version differs |
| `20261203124709` | `pos_sale_completion_stock_posting` | Not found |  | No matching source file found |
| `20261203124740` | `pos_sale_grouped_stock_validation` | Not found |  | No matching source file found |
| `20261203125431` | `apep_manual_pos_payment_records` | Not found |  | No matching source file found |
| `20261203125531` | `secure_pos_payment_rpc_wrapper` | Not found |  | No matching source file found |
| `20261203140000` | `fix_pos_sale_generated_stock_quantity` | `20261203140000_fix_pos_sale_generated_stock_quantity.sql` | `394a273326c8b24241f408dec23e10b84a0401d3` | Exact version + name filename match |
| `20261203145937` | `apep_stock_transfer_dispatch_receipt` | `20261203150000_apep_stock_transfer_dispatch_receipt.sql` | `4154de9c368e2d4eebd8b76a58b2e9beca949f38` | Same name; version differs |
| `20261203150644` | `apep_stock_adjustments_corrections_reversals` | `20261203160000_apep_stock_adjustments_corrections_reversals.sql` | `7f000aca5d8eebf7f1bf4f2b61bb54775911c803` | Same name; version differs |
| `20261203150813` | `fix_stock_adjustment_unit_validation` | Not found |  | No matching source file found |
| `20261203150926` | `strengthen_stock_adjustment_reversal_integrity` | `20261203161000_strengthen_stock_adjustment_reversal_integrity.sql` | `ab27a491489a6427de923e3a688464ead698b60d` | Same name; version differs |
| `20261203151849` | `apep_financial_journals_and_source_reconciliation` | `20261203170000_apep_financial_journals_and_source_reconciliation.sql` | `26b06f192b7bee14d93a484f5bb271db64d48f6c` | Same name; version differs |
| `20261203151853` | `apep_financial_immutability_guard` | `20261203171000_apep_financial_immutability_guard.sql` | `18117601756f0af21195c46a7e28a2d2b117fadd` | Same name; version differs |
| `20261203152056` | `apep_financial_reconciliation_source_ids` | `20261203172000_apep_financial_reconciliation_source_ids.sql` | `82fd4b8d65fabdebe7b6bbb2362dfd471b860455` | Same name; version differs |
| `20261203152157` | `apep_financial_source_sequence_guard` | `20261203173000_apep_financial_source_sequence_guard.sql` | `f83cd0adc7940ae170666324aa791e825f22ee63` | Same name; version differs |
| `20261203234602` | `qa_pos_payment_idempotency_payload_guard` | `20261203234602_qa_pos_payment_idempotency_payload_guard.sql` | `563a6e7df71a47154aa961490aece6f23ce232c3` | Exact version + name filename match |
| `20261203235954` | `qa_pos_sale_completion_rpc_definer_fix` | `20261204000100_qa_pos_sale_completion_rpc_definer_fix.sql` | `caa4e1f0c3173c6e2bf8b257b1a28d9f34e9246f` | Same name; version differs |
| `20261204005027` | `apep_standard_storefront_and_growth_marketing_foundation` | `20261204010000_apep_standard_storefront_and_growth_marketing_foundation.sql` | `1bc5187899aecc26b8752874ceb6a576313952b6` | Same name; version differs |
| `20261204005406` | `apep_qa_storefront_publication_guard` | `20261204020000_apep_qa_storefront_publication_guard.sql` | `ac4c2aec6f3d5111416f49cbb86896453363092a` | Same name; version differs |
| `20261204005930` | `apep_qa_private_storefront_requests` | `20261204030000_apep_qa_private_storefront_requests.sql` | `ec4d2862634d62da27c2298de1442a0218544393` | Same name; version differs |
| `20261204120103` | `apep_qa_store_product_image_upload` | `20261204030100_apep_qa_store_product_image_upload.sql` | `d291d6e60310fcccc697de372d89be8d489b1494` | Same name; version differs |
| `20261204122958` | `apep_qa_optional_domain_and_website_preparation` | `20261204040000_apep_qa_optional_domain_and_website_preparation.sql` | `aa12a1d2a0129956d3cd02fd0039e578067f90c0` | Same name; version differs |
| `20261205075929` | `apep_qa_store_order_to_pos_draft` | `20261205090000_apep_qa_store_order_to_pos_draft.sql` | `9c8a8581ea972935c34723ad397178900ada79ee` | Same name; version differs |
| `20261205081301` | `apep_qa_public_store_customer_order_rpc` | `20261205100000_apep_qa_public_store_customer_order_rpc.sql` | `9a3574ddf00be03f394219d04a663a1bd712b1d6` | Same name; version differs |
| `20261205081826` | `apep_qa_marketing_store_offers` | `20261205110000_apep_qa_marketing_store_offers.sql` | `981d0c19ab409e77fc42b8fb5d630ae1f88c05a4` | Same name; version differs |
| `20261205082007` | `apep_qa_offer_discount_rounding` | `20261205111000_apep_qa_offer_discount_rounding.sql` | `612b2136b76d9ac68cadc1a0c0e0e05da1842208` | Same name; version differs |
| `20261205082349` | `apep_qa_pos_sale_payment_journal_posting` | `20261205120000_apep_qa_pos_sale_payment_journal_posting.sql` | `a273f7cc17eb0c8be48ed45a918a3297ccd32066` | Same name; version differs |
| `20261205082421` | `apep_qa_pos_accounting_sync_rpc` | `20261205121000_apep_qa_pos_accounting_sync_rpc.sql` | `63953ee19e3aef193bd40bfe5120e93e9ed62365` | Same name; version differs |
| `20261205100806` | `apep_qa_transaction_activity_audit` | `20261205101500_apep_qa_transaction_activity_audit.sql` | `75776e26b4a436fc1af470c9de2df470934438f9` | Same name; version differs |
| `20261205122900` | `apep_qa_staff_membership_default_deny` | `20261205130000_apep_qa_staff_membership_default_deny.sql` | `5e9557486c539c6a94da1f6b02da7a837e113b52` | Same name; version differs |
| `20261205150248` | `staff_dashboard_permissions` | `20261205160000_staff_dashboard_permissions.sql` | `2d369ff922beebceb6445977bbee9ea1a3bce60b` | Same name; version differs |
| `20261209125935` | `staff_operations_and_pos_permissions_qa` | `20261209130000_staff_operations_and_pos_permissions_qa.sql` | `41268eae828d99b194749b2d578fdcb7c8cce508` | Same name; version differs |
| `20261209130151` | `staff_stock_adjustment_permission_qa` | `20261209140000_staff_stock_adjustment_permission_qa.sql` | `d04bc427ab167b34cd1a355e4d6f77ef36ae1933` | Same name; version differs |
| `20261209130412` | `staff_pos_journal_permissions_qa` | `20261209150000_staff_pos_journal_permissions_qa.sql` | `a54aa131584817afa1032761212eec8c31532db1` | Same name; version differs |
| `20261209140821` | `apep_moving_weighted_average_costing_foundation_qa` | `20261209140821_apep_moving_weighted_average_costing_foundation_qa.sql` | `816408179a74aa8c11dd31b9cf5bf318fa268601` | Exact version + name filename match |
| `20261209140850` | `apep_inventory_cost_event_engine_qa` | `20261209140850_apep_inventory_cost_event_engine_qa.sql` | `17deb4110927275186ca0f3859ff3ffa7cdf50d2` | Exact version + name filename match |
| `20261209140912` | `apep_receipt_posting_moving_average_cost_qa` | `20261209140912_apep_receipt_posting_moving_average_cost_qa.sql` | `f4794fb8d5b923699d5548bc48788e06fcd8cc5c` | Exact version + name filename match |
| `20261209140944` | `apep_pos_sale_completion_moving_average_cost_qa` | `20261209140944_apep_pos_sale_completion_moving_average_cost_qa.sql` | `dfeec29287539fa7ab70303ef604346c2ad4689f` | Exact version + name filename match |
| `20261209141006` | `apep_pos_sale_cogs_journal_posting_qa` | `20261209141006_apep_pos_sale_cogs_journal_posting_qa.sql` | `edad5b3b2faf2d968667a08383df2b9013db8af4` | Exact version + name filename match |
| `20261209141300` | `apep_owner_confirmed_opening_inventory_valuation_qa` | `20261209141300_apep_owner_confirmed_opening_inventory_valuation_qa.sql` | `251520cd3b4dd06c9ad3f33262259703f81d3ef1` | Exact version + name filename match |
| `20261209141928` | `integrate_stock_transfer_weighted_average_costing` | `20261209141928_integrate_stock_transfer_weighted_average_costing.sql` | `75d6025c22d3beebadffa0ce3a78ce8b301b8fcb` | Exact version + name filename match |
| `20261209143723` | `integrate_stock_adjustment_weighted_average_costing` | `20261209143723_integrate_stock_adjustment_weighted_average_costing.sql` | `4b80461e33f5d6f1e8973cb7a689da942e5986b2` | Exact version + name filename match |
| `20261209150138` | `apep_customer_supplier_returns_foundation_qa` | `20261209150138_apep_customer_supplier_returns_qa.sql` | `0d4a276126defabf273334ee9fd528d247f6df97` | Same version; name differs |
| `20261209150237` | `apep_customer_supplier_return_workflows_qa` | `20261209150237_apep_customer_supplier_return_workflows_qa.sql` | `27ab8d7e134ef937e65dee0917829139af03514d` | Exact version + name filename match |
| `20261209150332` | `apep_return_posting_unit_integrity_fix_qa` | `20261209150332_apep_return_posting_unit_integrity_fix_qa.sql` | `4784d91fa93646abb62d7165c0e3f677f96ee7de` | Exact version + name filename match |
| `20261209150402` | `apep_return_source_quantity_guards_qa` | `20261209150402_apep_return_source_quantity_guards_qa.sql` | `fa34e0625d32ccf3e75d556d4c7f0a55bb5625f4` | Exact version + name filename match |
| `20261209150635` | `apep_customer_return_discount_and_tax_guard_qa` | `20261209150518_apep_customer_return_discount_tax_guard_qa.sql` | `5a16c859686483fa5d1d8616df9318e802af4180` | Near-name candidate only; not exact |
| `20261209150826` | `apep_supplier_return_base_unit_and_reversal_guards_qa` | `20261209150826_apep_supplier_return_base_unit_and_reversal_guards_qa.sql` | `5ac6cde2b13d4541ad1e2e1f5aec81c442815614` | Exact version + name filename match |
| `20261209151045` | `apep_customer_supplier_return_reversal_qa` | `20261209151045_apep_customer_supplier_return_reversal_qa.sql` | `39aa524a71d61c3c67ec6560844b12e72a613278` | Exact version + name filename match |
| `20261209151320` | `apep_return_journal_source_types_qa` | `20261209151320_apep_return_journal_source_types_qa.sql` | `04b657fb388025dd376abbc00c5b48435c639e43` | Exact version + name filename match |
| `20261209152134` | `apep_owner_return_history_rpc_qa` | `20261209152134_apep_owner_return_history_rpc_qa.sql` | `64f035c104591ab96da68c3aa11b67414e4f25f2` | Exact version + name filename match |
| `20261209152255` | `apep_supplier_return_history_currency_qa` | `20261209152255_apep_supplier_return_history_currency_qa.sql` | `ad3b7e7916ba354105ad7064b8605fa1a359e6d0` | Exact version + name filename match |
| `20261209152636` | `apep_supplier_return_history_posted_value_qa` | `20261209152636_apep_supplier_return_history_posted_value_qa.sql` | `fdf8d3c8c47205707d6c62fe9307ded62feeb928` | Exact version + name filename match |
| `20261210083720` | `apep_agent_nearby_lead_protection_qa` | `20261210083720_apep_agent_nearby_lead_protection_qa.sql` | `6f94cdef01c5fdea7f7e030a59715818acea2746` | Exact version + name filename match |
| `20261210085149` | `apep_agent_owner_onboarding_qa` | `20261210094500_apep_agent_owner_onboarding_qa.sql` | `19d96e01df6755694ee0ae326fe72612e77f68dc` | Same name; version differs |
| `20261210085344` | `apep_onboarding_explicit_deny_policies_qa` | `20261210085500_apep_onboarding_explicit_deny_policies_qa.sql` | `c1778d7a5a0edd8c103165406fe42eb804228dbe` | Same name; version differs |
| `20261210091513` | `apep_agent_reviewer_appointments_qa` | `20261210111000_apep_agent_reviewer_appointments_qa.sql` | `13339f492c838bb086a6504dbd8290b0db8f34ad` | Same name; version differs |
| `20261210091516` | `apep_agent_referral_attribution_qa` | `20261210123000_apep_agent_referral_attribution_qa.sql` | `d395b7c72803b9d95f7fda61bacba5cf9b5aab82` | Same name; version differs |
| `20261210091518` | `apep_owner_subscription_backend_gate_qa` | `20261210133000_apep_owner_subscription_backend_gate_qa.sql` | `a2a711220b459c2b89003793474c78afb4d54c16` | Same name; version differs |
| `20261210093446` | `apep_business_subscription_rpc_enforcement_qa` | `20261210143000_apep_business_subscription_rpc_enforcement_qa.sql` | `d48c1a4ad85890330a0a61548e7ebb8811a727d1` | Same name; version differs |
| `20261210093609` | `apep_owner_storefront_preview_subscription_gate_qa` | `20261210150000_apep_owner_storefront_preview_subscription_gate_qa.sql` | `5e4be9bc6efec06584c2e502a0bc1100bcca950f` | Same name; version differs |
| `20261210094139` | `apep_subscription_guard_helper_privileges_qa` | `20261210154000_apep_subscription_guard_helper_privileges_qa.sql` | `6b3c78fa810c4095d49f285a90daf6a5cce83c2d` | Same name; version differs |
| `20261210094405` | `apep_subscription_guard_helper_privileges_qa` | `20261210154000_apep_subscription_guard_helper_privileges_qa.sql` | `6b3c78fa810c4095d49f285a90daf6a5cce83c2d` | Same name; version differs |
| `20261210094409` | `apep_subscription_guard_rls_execute_qa` | `20261210155000_apep_subscription_guard_rls_execute_qa.sql` | `919fd4f74e9742c4c3921e67593fd7fcb6f42b3e` | Same name; version differs |
| `20261210094415` | `apep_business_subscription_rls_coverage_qa` | `20261210163000_apep_business_subscription_rls_coverage_qa.sql` | `406612067d41bf33ef08d330fc0160fbdb3dd4db` | Same name; version differs |
| `20261210094423` | `apep_subscription_checks_after_tenant_authorization_qa` | Not found |  | No matching source file found |
| `20261210094555` | `apep_subscription_guard_owner_staff_scope_qa` | Not found |  | No matching source file found |
| `20261210100231` | `apep_subscription_one_day_grace_and_admin_approval_qa` | `20261210100231_apep_subscription_one_day_grace_and_admin_approval_qa.sql` | `aae9e2c05ad82c10e21fb123426cfb3b38db13c4` | Exact version + name filename match |
| `20261210100357` | `apep_owner_subscription_admin_audit_view_qa` | `20261210100357_apep_owner_subscription_admin_audit_view_qa.sql` | `6ee37f1259b70b269352022f47d97cc9175d317b` | Exact version + name filename match |
| `20261210100543` | `apep_owner_payment_review_rejection_status_qa` | `20261210100543_apep_owner_payment_review_rejection_status_qa.sql` | `b72a80e78b071d55cd7c36b735946f9d47ae3844` | Exact version + name filename match |
| `20261210100824` | `apep_owner_pending_renewal_access_status_qa` | `20261210100824_apep_owner_pending_renewal_access_status_qa.sql` | `5a283b416c283882d89e5f864fe9a692675f0922` | Exact version + name filename match |
| `20261210100831` | `apep_owner_subscription_audit_idempotency_qa` | `20261210100831_apep_owner_subscription_audit_idempotency_qa.sql` | `3d1caa91ecfcd67860a7b54021ea43aba2a0d559` | Exact version + name filename match |
| `20261210101520` | `apep_subscription_admin_pending_queue_only_qa` | `20261210101520_apep_subscription_admin_pending_queue_only_qa.sql` | `5b5ee73fe5edc301088a265931dec6d119b6deec` | Exact version + name filename match |
| `20261210140215` | `apep_business_subscription_rpc_enforcement_qa` | `20261210143000_apep_business_subscription_rpc_enforcement_qa.sql` | `d48c1a4ad85890330a0a61548e7ebb8811a727d1` | Same name; version differs |
| `20261210140226` | `apep_subscription_guard_helper_privileges_qa` | `20261210154000_apep_subscription_guard_helper_privileges_qa.sql` | `6b3c78fa810c4095d49f285a90daf6a5cce83c2d` | Same name; version differs |
| `20261210140236` | `apep_subscription_guard_rls_execute_qa` | `20261210155000_apep_subscription_guard_rls_execute_qa.sql` | `919fd4f74e9742c4c3921e67593fd7fcb6f42b3e` | Same name; version differs |
| `20261210140238` | `apep_support_ticket_workspace_qa` | `20261210164000_apep_support_ticket_workspace_qa.sql` | `585c81e53b79db04e02ce4d0ef2df955ff7e27c0` | Same name; version differs |
| `20261210140241` | `apep_support_admin_inbox_qa` | `20261210165000_apep_support_admin_inbox_qa.sql` | `e19a810399d32e135464ef594bc94fbddb84bbc3` | Same name; version differs |
| `20261210140245` | `apep_staff_subscription_access_gate_qa` | `20261210170000_apep_staff_subscription_access_gate_qa.sql` | `2e584dde82e823c783231d423c7f9303fe7e1d91` | Same name; version differs |
| `20261210140946` | `apep_owner_access_pending_review_status_qa` | `20261210140946_apep_owner_access_pending_review_status_qa.sql` | `db3be20da5ab9f8f8750494f0284d9066d6960b5` | Exact version + name filename match |
| `20261210141147` | `apep_owner_subscription_order_review_states_qa` | `20261210141147_apep_owner_subscription_order_review_states_qa.sql` | `cba6f66cea963a9731ba855d600c55fe4f221567` | Exact version + name filename match |
| `20261211215752` | `apep_subscription_admin_allowlist_qa` | `20261211220000_apep_subscription_admin_allowlist_qa.sql` | `b3760d95c2c5e373e03330761a3e719bb71d5c4b` | Same name; version differs |
| `20261211220838` | `apep_support_access_when_subscription_locked_qa` | `20261211223000_apep_support_access_when_subscription_locked.sql` | `a67a73018ca255408ca37b1b2e1f8db6cbc0b4b2` | Near-name candidate only; not exact |
| `20261211220905` | `apep_support_ticket_activity_timestamp_qa` | `20261211224000_apep_support_ticket_activity_timestamp.sql` | `0ea2ee2a867b35c12f17c29427c56c87c1bbac8b` | Near-name candidate only; not exact |
| `20261211220944` | `apep_owner_support_business_lookup_qa` | `20261211225000_apep_owner_support_business_lookup.sql` | `99f422b3c0f3773b06ca6f74ea2a147c4b56db1c` | Near-name candidate only; not exact |
| `20261211221318` | `apep_remove_duplicate_support_activity_trigger_qa` | `20261211230000_apep_remove_duplicate_support_activity_trigger.sql` | `83a89b4708712ec6c5734ee3d34cf0287c6850b1` | Near-name candidate only; not exact |
| `20261211221859` | `apep_restrict_legacy_qa_owner_access` | `20261211231000_apep_restrict_legacy_qa_owner_access.sql` | `c64db38d9cfbdffa34b2cde60eba6ea5e51d3ad7` | Same name; version differs |
| `20261211223533` | `apep_agent_referral_approval_count_qa` | `20261211234000_apep_agent_referral_approval_count_qa.sql` | `072a7846c6cf43f7108aa952e44c6c0257cf62bc` | Same name; version differs |
| `20261211224017` | `apep_registration_vs_renewal_routing_qa` | `20261211235000_apep_registration_vs_renewal_routing_qa.sql` | `45ff0c2665547aad6925c156e9c71050608f797f` | Same name; version differs |
| `20261211233053` | `apep_staff_identity_and_aal2_helpers_qa` | `20261212130000_apep_staff_identity_and_aal2_helpers_qa.sql` | `9f8b6b61840b058a9dd8eee271f2007405f369e7` | Same name; version differs |
| `20261211233154` | `apep_staff_membership_aal2_rls_qa` | `20261212133000_apep_staff_membership_aal2_rls_qa.sql` | `070bff933a30590cc40c4cb2a5078ac9e003427b` | Same name; version differs |
| `20261211233505` | `apep_staff_auth_rate_limit_qa` | `20261212140000_apep_staff_auth_rate_limit_qa.sql` | `c40e02322b7031748804a89dced4d359a5861226` | Same name; version differs |
| `20261211233955` | `apep_owner_verified_staff_onboarding_qa` | `20261212150000_apep_owner_verified_staff_onboarding_qa.sql` | `7523e5b7e81d636c834c81ba99a39ff922d312c2` | Same name; version differs |
| `20261211234054` | `apep_staff_password_rotation_flag_qa` | `20261212153000_apep_staff_password_rotation_flag_qa.sql` | `8b116fee23b50c4dd8631febaa9102bd8dc0fef5` | Same name; version differs |
| `20261211234204` | `apep_existing_employee_multi_business_membership_qa` | `20261212160000_apep_existing_employee_multi_business_membership_qa.sql` | `68ec0bad11a80296b018396801c525e8443816c5` | Same name; version differs |
| `20261211234601` | `apep_staff_phone_regex_and_onboarding_fix_qa` | `20261212170000_apep_staff_phone_regex_and_onboarding_fix_qa.sql` | `dad75358b11d953e47c1e19724a4c64d2f668eef` | Same name; version differs |
| `20261212010350` | `apep_qa_staff_task_management` | `20261212010000_apep_qa_staff_task_management_proposal.sql` |  | Proposal only on separate branch; not applied source |

## 4. Additional source files and unresolved provenance

The candidate branch contains these SQL files not mapped to a QA ledger entry by exact version or exact migration name:

- `20261209152000_apep_owner_return_history_rpc_qa.sql`
- `20261209152500_apep_supplier_return_history_currency_qa.sql`
- `20261210082424_apep_agent_nearby_lead_protection_qa.sql`
- `20261210180000_apep_close_legacy_subscription_access_fail_open_qa.sql`
- `20261212100000_apep_global_employee_identity_phone_foundation_qa.sql`
- `20261212103000_apep_global_employee_identity_indexes_qa.sql`
- `20261212110000_apep_staff_auth_private_identity_rpc_qa.sql`

Interpretation:
- `20261209150518_apep_customer_return_discount_tax_guard_qa.sql` is a nearby candidate for the applied return discount/tax guard entry, but its version and name differ. It is not accepted as the original applied SQL.
- Four support files have near-matching names but omit the `_qa` suffix and have different timestamps. They remain candidate content only.
- `20261210180000_apep_close_legacy_subscription_access_fail_open_qa.sql` is source-only relative to the current applied ledger; do not assume it was applied.
- The three global employee identity / private identity RPC files are source-only relative to the current ledger. The separate staff authentication specification describes a design proposal, not approved configuration or deployed identity infrastructure.
- The staff task migration is available only as `20261212010000_apep_qa_staff_task_management_proposal.sql` on branch `qa/staff-task-management-20261212`. It is explicitly a proposal and is not the applied source for ledger entry `20261212010350_apep_qa_staff_task_management`.

The candidate branch has no duplicate SQL filename version prefixes. The applied QA ledger does repeat three migration names: `apep_business_subscription_rpc_enforcement_qa` (2 entries), `apep_subscription_guard_helper_privileges_qa` (3 entries), and `apep_subscription_guard_rls_execute_qa` (2 entries). These require version-specific SQL provenance and ordering review; a shared same-name candidate file must not be mapped to multiple applied entries as if it proved each original payload.

## 5. Release implications

1. Do not copy the QA migration directory or replay the QA ledger into production.
2. Do not alter either project's migration history to force the counts to match.
3. Do not use current-state schema snapshots or reconstructed definitions as historical originals.
4. Build a new, production-specific baseline from reviewed object definitions, RLS, grants, functions, triggers, constraints, dependencies and application contracts. Clearly mark it as a new production baseline, not a historical QA replay.
5. Reuse existing production Academy, digital-product, provider and forum objects only after verifying their actual definitions and intended ownership.
6. Keep QA-only guards, synthetic identities, mock AI assumptions, test payment configuration, QA publication guards and QA-specific environment references out of production.
7. Preserve the existing production Paystack and PayPal payment functions and settings. Do not replace them with QA counterparts.
8. Test the proposed production baseline on a disposable isolated database before any production change. A successful browser QA run is not evidence of database clean replay.

## 6. Related release blockers

- The comprehensive candidate branch is PR #21 and remains a draft. Its description reports GitHub Actions jobs failing before any job step starts (`runner_id: 0`), so SQL replay checks and Cloudflare QA deployment were not verified.
- Staff authentication remains a design/implementation blocker. The Keycloak + Supabase Auth PoC specification is design-only; no realm, provider, secret, user migration or staff-auth deployment has been created.
- The task-management SQL on its separate branch is proposal-only.
- The QA staff auth broker remains fail-closed; the QA owner checkout remains test-mode-specific; and the QA AI Command Centre remains mock/single-QA-user scoped.

## 7. Safety record and next action

This crosswalk was produced from read-only Supabase migration ledgers, read-only table inventory and GitHub source directory metadata. No SQL was executed against either project. No migration, Edge Function, Auth setting, secret, payment service, domain, DNS record, website route, customer record or production deployment was changed.

**Next engineering action:** create a production-only object manifest for the minimum owner workspace release. For each required business, branch, profile, product, staff, subscription, audit, task, support and permission object, document whether production has an equivalent, the exact existing definition, the proposed new definition, dependencies, RLS/grants and test evidence. Only then draft a minimal new production baseline. Keep it as reviewable source code until the owner separately approves application.
