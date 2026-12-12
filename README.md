# Serendib Insurance Brokers CRM — Supabase + React

Initial implementation scaffold for a staff-only insurance enquiry CRM. It includes the PostgreSQL schema, RLS policies, administrator-created user Edge Function, React/Tailwind interface, internal/external enquiry capture, organisation master-data screens and commission register foundation.

## Important hosting clarification
Supabase hosts the backend (PostgreSQL, Auth, Storage, Edge Functions), not this React/Vite static frontend. For now run the frontend locally. Select a separate frontend host later; no database redesign is required.

## 1. Requirements
- Node.js 20+
- A Supabase project
- Supabase CLI (for Edge Function deployment)

## 2. Configure Supabase
1. Create a Supabase project.
2. Before production data is loaded, review and apply `supabase/migrations/0001_initial_schema.sql` followed by `supabase/migrations/0002_security_hardening.sql`, in that order. Do not apply only the initial schema.
3. In Authentication settings, disable public sign-ups. Staff accounts are created by the administrator Edge Function.
4. Create the first administrator using Supabase Dashboard → Authentication → Users → Add user. Confirm the email.
5. Find that user's UUID and run this one-time bootstrap SQL in the Supabase SQL Editor:

```sql
select public.bootstrap_first_super_admin('PASTE_FIRST_ADMIN_AUTH_USER_UUID'::uuid);
```

The function only works for a trusted database administrator or the server-side `service_role`, verifies the Auth user exists, and refuses to run after any super administrator exists. Do not grant it to browser or ordinary authenticated roles. Do not leave public sign-up enabled. Protect the first administrator account with MFA and a unique password.

## 3. Deploy administrator user-creation function
From the project directory:

```bash
supabase login
supabase link --project-ref YOUR_PROJECT_REF
supabase functions deploy admin-create-user
```

The hosted Supabase Edge Function receives its Supabase environment variables automatically. It checks the caller's authenticated profile and administrator role before using the service-role key server-side. Never expose the service-role key to the browser.

## 4. Run the React application

```bash
npm install
cp .env.example .env.local
```

Set values in `.env.local`:

```env
VITE_SUPABASE_URL=https://YOUR_PROJECT_REF.supabase.co
VITE_SUPABASE_ANON_KEY=YOUR_SUPABASE_PUBLISHABLE_OR_ANON_KEY
```

Then:

```bash
npm run dev
```

Open the local URL printed by Vite. Only the publishable/anon key belongs in the browser. It is safe to expose only because RLS policies protect the data.

## 5. Current implemented screens
- Login with Supabase Auth
- Dashboard counts
- Enquiry registration: Internal or External
- Internal cascading Company → Branch → Officer selection
- External source selection (Telephone, WhatsApp, Website, Facebook, Walk-in, referral, etc.)
- Administrator master-data creation for companies, branches, officers, categories, products, insurers and staff
- Commission calculation register starter

## 6. Database model
The migrations create organisation, customer, vehicle, enquiry, activity, product, insurer, quotation, policy, follow-up, commission, introducer, settings and audit tables. Internal enquiry branch/officer membership and immutable referral attribution are enforced in the database.

After bootstrapping, an administrator must grant each non-admin staff profile company/branch scope before the user can see internal referrals or scoped company/branch/officer records. For example, grant one branch (use `NULL` for `branch_id` to grant the whole company):

```sql
insert into public.user_company_scopes(user_id, company_id, branch_id)
values ('STAFF_PROFILE_UUID'::uuid, 'COMPANY_UUID'::uuid, 'BRANCH_UUID'::uuid);
```

Only active administrators should manage scopes. Staff can also access records explicitly assigned to them or created by them. Storage object names must begin with the related record UUID, followed by `/` and the filename (for example `CUSTOMER_UUID/nic-front.pdf`); reads/uploads are checked against the related record's access scope.

## 7. Security and production-readiness work still required
This remains a development foundation, not a certified or production-approved IRCSL compliance system. Before real customer data is entered:
- Review the scope-assignment process and RLS policies with the company's security/compliance lead; the current UI does not yet include scope management.
- Restrict Edge Function CORS to the final frontend origin and add rate limiting, password invitation/reset workflow and an MFA policy.
- Test the migrations and authorization behavior in a non-production Supabase project, including disabled accounts, cross-company/branch access, storage object paths, and maker-checker edge cases.
- Review existing records before validating the new `NOT VALID` composite foreign keys. Existing mismatched referral rows are retained; new invalid references are rejected.
- Existing commission, payable, adjustment, or introducer records have no reliable creator field in the original schema. Backfill `created_by` from trusted records before allowing those historical items to be approved; unknown authors must not be guessed.
- Validate commission basis/rates and introducer eligibility against current IRCSL directions, insurer agreements and legal advice. No rate is pre-approved in this project.
- Add insurer-specific quotation comparison, complete policy/renewal workflow, document checklist, reporting exports, data retention and backup/restore testing.
- Add monitoring, error reporting and automated authorization tests.
- Obtain appropriate privacy, retention, breach response and cross-border data hosting review before uploading NICs or vehicle documents. Audit records include before/after row data and need a reviewed retention and backup policy.

## 8. Commission controls
Commission rules have effective dates, insurer/product linkage and a `compliance_approved` flag. The register records a policy-level calculation and status. Finance users can record pending calculations and payables; a different administrator/compliance user must approve them. Receipts require an approved commission, settlements require an approved payable, and both are append-only and bounded by their authorized amounts. Payables additionally require an active, compliance-approved introducer. Do not enable introducer payments until eligibility, agreements, approval limits, tax treatment and regulatory compliance are verified. Internal referral attribution (company/branch/officer) is not itself a right to commission.

## 9. Suggested next development increments
1. Secure upload/download screens using the record-UUID storage path convention.
2. Full CRUD and deactivation screens for master data, user roles and permissions.
3. Customer and vehicle profiles with duplicate detection.
4. Quotation comparison and insurer-specific workflow.
5. Policy issuance, endorsements and renewal reminders.
6. Maker-checker commission approvals, receipts, payables and reconciliation.
7. Scope-management UI and compliance reporting.
