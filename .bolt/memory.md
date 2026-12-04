# Project memory

## Product intent & audience

- Travel/tour booking platform on Vite + React with Supabase backend (auth, database, RLS).
- Three user types: **tourist** (traveler), **provider** (service operator), **admin**.
- Current milestone: authenticated user and booking workflow testing. Previous milestone completed migration `0007_fix_bookings_rls_recursion`.

## Brand personality & voice

- Not yet inferred.

## Visual design & UX direction

- `/auth` page handles login + traveler signup (first/last name, email, phone, country, password) with validation and a "Check your email" confirmation step.
- `/provider/register` is a 3-step wizard: Account → Business → Verification.
- Protected routes (`/dashboard`, `/provider`, `/admin`, `/checkout`) guard via session check and redirect to `/auth`.
- Google sign-in wired through the Lovable auth broker, alongside email/password.
- No aesthetic/typography/color details inferred yet.

## Decisions, constraints & rationale

- Architecture (from migrations, not to be changed without approval):
  - `on_auth_user_created` trigger → `handle_new_user` creates `profiles` row + `user_roles` row; non-tourist/provider roles forced to tourist (no self-assigned admin).
  - Provider signup adds `provider_profiles` row with status `PENDING`; `guard_verification` trigger blocks non-admins from changing status — admin approval required to publish.
  - Migration 0004 bootstrap trigger: grants `admin` role when confirmed email matches a fixed bootstrap address (`on conflict do nothing`, no duplicates). Admin access only activates after email confirmation.
- Database currently has all 8 migrations applied and is **completely empty** (0 users/profiles/roles/bookings/services) — auth has code-level but no runtime evidence.
- App reads Supabase URL/anon key from hosted platform environment injection; no local `.env` (expected for this setup). MCP connection targets the same Supabase project as migrations.
- User-imposed constraints for this phase: no migrations, no schema changes, no code changes, no env changes, no account resets/record modifications, no secret exposure; report and wait for approval before proceeding.

## Open questions & assumptions

- Email confirmation flow requires clicking a link before first login — if test emails don't arrive, check Supabase auth settings (platform config, not code).
- Assumption: bootstrap admin account has not yet been created (no users exist).
- Pending approval before: creating test traveler/provider/admin accounts, admin-approving the provider, provider publishing a service with dated availability, then testing the booking workflow end-to-end.
- Not yet verified at runtime: signup, login, role creation, email delivery.