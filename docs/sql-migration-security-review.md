# SQL migration security review (static, pre-deployment)

Date: 2026-12-23  
Scope: Lovable project `Betweeneli`, commit `1237b9e448ddf595932ad2164b56bbd3e77f0d80`, migrations `0001_types.sql` through `0004_messaging.sql`.

## Status

**Do not apply these migrations to the live Supabase project yet.** This is a source review only. No SQL was executed and no database objects or data were changed. Effective PostgreSQL privileges must be checked in the target Supabase project before deployment.

## Findings requiring remediation or verification

### High — privileged SECURITY DEFINER RPCs have no explicit EXECUTE restrictions in the migration set

The migrations define public-schema SECURITY DEFINER functions, including:

- `public.bootstrap_owner()` — `0002_core_identity.sql`, around lines 291–315. It establishes the platform owner from `private.owner_config` and a confirmed Auth email. The function body does not authenticate the caller.
- `public.purge_expired_messages()` — `0004_messaging.sql`, around lines 141–149. It deletes every expired message and does not authenticate or authorize the caller.

The reviewed migration files contain no `REVOKE EXECUTE` or `GRANT EXECUTE` statements. PostgreSQL grants EXECUTE on newly created functions to PUBLIC by default unless default privileges have been changed. Therefore, the effective privileges in the target database must be inspected; if PUBLIC/anon can execute these functions, the owner bootstrap and message purge controls are unsafe.

**Required before deployment:**
1. Explicitly revoke EXECUTE from PUBLIC, anon, and authenticated on `bootstrap_owner()`; grant it only to the trusted server-side role required by the bootstrap Edge Function.
2. Explicitly revoke EXECUTE from PUBLIC, anon, and authenticated on `purge_expired_messages()`; grant it only to the trusted scheduled/server-side role.
3. For every other public RPC, explicitly grant only the intended role (normally authenticated) and revoke unintended PUBLIC/anon access.
4. Verify effective privileges with `has_function_privilege` for anon, authenticated, and service_role in the actual Supabase project. Do not infer safety from the function body alone.

### Medium — generated TypeScript database types are empty

`src/integrations/supabase/types.ts` declares no public tables, functions, or enums, even though the migration files define them. Regenerate types only after the reviewed migrations are safely applied to the correct Supabase project; do not hand-edit generated types to pretend the schema exists.

### Medium — migration execution and policy behavior remain unverified

The SQL includes RLS policies and SECURITY DEFINER helper functions, but static inspection does not prove that policies work as intended. Before release, test anonymous and authenticated access, owner bootstrap, profile privacy, blocking, reports, appeals, conversation membership, message writes, and expired-message cleanup against a non-production test project.

## Positive controls observed in source

- RLS is enabled on the tables declared in the four migration files.
- The owner row is designed to be immutable after bootstrap.
- Role grant/revoke functions check administrative authority and protect the owner role.
- Direct conversations require an accepted connection and no block.
- Message reads and writes are scoped to conversation membership.

These controls still require execution tests and a review of effective grants.

## Deployment gate

This review is a blocker, not approval to deploy. Confirm the Supabase project reference, inspect current function privileges and default privileges, correct the migrations, test on a separate non-production database, then review the resulting diff before any production migration.
