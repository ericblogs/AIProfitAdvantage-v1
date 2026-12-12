# APEP Business Command Centre: Edge Function and secret dependency inventory

**Prepared:** 12 December 2026  
**QA project:** `bivuicydbggfpsdtcziy`  
**Production project:** `ccxxokxkxhakwwzqwqgn`  
**Method:** read-only Supabase Edge Function inventory and source inspection.  
**Status:** review artifact only. No function was deployed, edited, disabled or reconfigured.

## 1. Active function inventory

| Environment | Active Edge Functions |
|---|---:|
| Certification QA | 9 |
| Existing production | 23 |

The QA and production functions are separate deployments. Similar names do not establish source or configuration equivalence.

## 2. Existing production functions reviewed

| Function | Version / JWT | Observed responsibility | Production reuse decision |
|---|---|---|---|
| `apep-ai-generate` | v17 / JWT required | Authenticates the caller, verifies conversation ownership by `user_id`, calls the configured AI provider, writes messages, usage and audit events. | Reuse as the starting AI execution service, not unchanged. Current data authorization is user/conversation-scoped; no `business_id`, membership, branch or staff-permission check was found. Add a reviewed tenant authorization layer before shared business workspaces use it. |
| `apep-growth-control-centre-api` | v19 / JWT required | Checks `is_current_user_admin()`, reads the existing `growth` schema and APEP Growth business, and may establish an admin membership. | Admin-only Growth service. Not the owner-facing Command Centre API. Do not widen its authority or reuse it as a general business-owner endpoint. |
| `activate-growth-owner` | v22 / JWT required | Requires existing private admin membership and creates/returns the APEP Growth owner membership in the `growth` schema. | Existing Growth activation only. Not the new annual business subscription approval workflow. Preserve. |
| `apep-growth-acquisition-event` | v14 / JWT not required | Public acquisition event collector using a fixed APEP Growth business ID and service-role insert. | Single-business marketing telemetry. Not a multi-tenant business event API. |
| `apep-record-referral-visit` | v13 / JWT not required | Validates an existing customer referral code and visitor token; writes/upserts customer referral attribution with service-role access. | Potential reuse for digital-product referral visits only. Not an agent identity, qualification or business-subscription referral service. |
| `apep-customer-followup-dispatch-v2` | v22 / JWT not required | Uses a private dispatch token and Brevo configuration to send existing customer lifecycle/follow-up emails. | Existing customer communication service. Do not reuse as the owner subscription reminder/renewal dispatcher without a separate event, recipient-consent, authorization and template review. |

### Production AI provider configuration names

The production `apep-ai-generate` source reads these server-side environment variable names:

- `SUPABASE_URL`
- `SUPABASE_ANON_KEY`
- `SUPABASE_SERVICE_ROLE_KEY`
- `APEP_AI_PROVIDER_URL`
- `APEP_AI_PROVIDER_KEY`
- `APEP_AI_MODEL`
- `APEP_AI_API_STYLE`

No secret values were retrieved or recorded. The function currently writes AI message, usage and audit records and calls the configured provider. It does not currently enforce Command Centre business membership, branch access, staff permission or AAL2 authorization. It also does not pass a business identifier into the existing conversation/message schema. Production AI tables and this function therefore need a tenant-scope design before the shared AI Team module can be released.

### Existing email dispatch configuration names

The production `apep-customer-followup-dispatch-v2` source reads `BREVO_API_KEY`, `BREVO_SENDER_EMAIL` and `BREVO_SENDER_NAME`, and checks a private dispatch token stored in `apep_dispatch_auth`. Values are not included here. This is an existing customer-follow-up route, not proof that the business-owner subscription reminder workflow is ready.

## 3. QA Command Centre functions reviewed

| Function | Version / JWT | Source finding | Production disposition |
|---|---|---|---|
| `apep-business-staff-auth` | v4 / platform JWT off; custom bearer validation in source | Both staff login and account creation deliberately return HTTP 409. Older bridge code is not the approved email-less/phone-less identity solution. | Keep fail-closed. Do not remove the guard or deploy unchanged. |
| `apep-staff-workspace` | v10 / JWT required | Uses service-role access for privileged operations; source includes business/branch membership checks and AAL2 helpers. | Review every action for authorization, tenant scope, origin/CORS, audit, idempotency and least privilege. No direct production port. |
| `apep-owner-subscription-checkout` | v4 / JWT required | Uses service-role access, Paystack secret, Turnstile secret and QA-specific payment/reference assumptions. | Test-mode-only source. Build a production-specific registration/renewal and administrator verification path; preserve production product payment functions. |
| `apep-ai-business-command-centre` | v6 / JWT required | Hardcoded QA identity and mock/template workflow responses. Reads names for AI provider key environment variables but does not make real model calls. | Not a production AI service. Replace with tenant-authorized integration to the existing production AI execution layer after review. |
| `apep-u1-identity` | v1 / JWT required | Verifies an ordinary confirmed-email Auth session; does not grant platform roles or implement staff username/password sign-in. | Not the approved staff identity service. |
| `apep-ai-business-command-centre-ui` | v3 / JWT off | Serves a QA-only UI page with QA configuration. | Do not use in production. |
| `apep-certificate-verify` | v4 / JWT off | QA certificate verification route. | Preserve separation from production certificate verification. |

The other two QA functions are QA copies of the product payment initializers. Their versions and source hashes differ from production:
- QA `initialize-paystack-product-payment` v4 vs production v25.
- QA `initialize-paypal-product-payment` v4 vs production v38.

Do not replace or overwrite the existing production payment functions.

## 4. Secret and configuration handling

The source review identified environment variable *names* only. It did not retrieve, print, copy or change secret values.

- Never place Supabase service-role keys, Paystack/PayPal secrets, AI provider keys, Brevo keys, Turnstile secrets or dispatch tokens in Git, Notion, browser bundles, logs, screenshots or chat.
- Do not copy QA secrets into production.
- Build a production secret inventory by function and purpose, recording only the variable name, owner, environment, required/optional state, rotation process and validation evidence.
- Do not create a new paid AI provider account, email service, Keycloak host or other infrastructure as part of this inventory.
- Production payment configuration remains protected. Existing production product payment and webhook functions must continue to serve the current live website.

## 5. Required production function architecture

1. **Owner identity and business authorization:** validate the authenticated user, business ownership, business status, subscription state and tenant ID on every protected request.
2. **Staff identity:** use the separately reviewed username/password design without requiring personal email or phone; maintain global employee identity, business membership, branch scope, password rotation, rate limiting and TOTP AAL2. Do not configure the PoC until approved.
3. **Agent/affiliate:** validate qualification and reviewer approval, then resolve the agent/affiliate dashboard permissions separately from business-owner subscriptions.
4. **Subscription:** separate registration from renewal; accept payment references through a production-specific provider integration; record payment pending review; require APEP admin verification and approval before granting access; keep an immutable audit trail. Preserve the 7-day reminder, one-day grace and lock rules.
5. **Staff workspace:** use least-privilege action-specific service functions or checked RPCs. No broad generic service-role proxy.
6. **AI Team:** reuse production AI provider integration and storage where safe, but add business-level conversation ownership and staff permission/AAL2 checks. Add usage budgets, audit and approval gates before enabling AI actions.
7. **Support and reminders:** preserve support access for locked owners. Design subscription reminders as a distinct event/template flow; do not send customer marketing messages to business owners by reusing the follow-up dispatcher blindly.

## 6. Release blockers and next action

- QA staff sign-in is intentionally blocked; the approved identity design is not implemented.
- QA owner checkout is test-mode-specific.
- QA AI Command Centre is mock/single-user scoped.
- The production AI function source contains a real provider-call path but is currently user-scoped, not business-tenant-scoped. Whether its provider configuration is populated was not checked, so current operational readiness is not certified.
- Existing Growth APIs are admin-only and bound to the existing `growth` schema/business.
- Public acquisition and referral collectors are specific to the current APEP website/customer referral model.
- The existing follow-up dispatcher is for customer lifecycle emails, not owner subscription billing.
- The excessive anon grants recorded in the object manifest require least-privilege review before release.
- No function deployment, secret operation, provider setting change, production migration, payment activation, DNS or website change was performed.

**Next engineering deliverable:** a function-by-function production authorization matrix mapping each owner, staff, agent/affiliate, admin and public action to its endpoint/RPC, required role, business/branch scope, subscription gate, AAL2 requirement, service-role use, audit event and negative tests. Use that matrix to draft the minimum production function package; keep it as source only pending review and approval.
