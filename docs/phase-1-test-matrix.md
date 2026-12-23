# Phase 1 — verification and acceptance matrix

This matrix defines evidence required before the first real-user pilot. It is a test plan, not a claim that these behaviors are already implemented.

## Test environment and evidence

- Use a dedicated Supabase test project and non-production test accounts.
- Never use real member personal data in test fixtures.
- Record the app commit, migration version, test date, device/OS, and pass/fail result for each run.
- Keep secrets in the platform's secret manager or local ignored environment files; never attach them to test reports.
- A test passes only when the expected behavior is reproduced and the relevant evidence is recorded.

## Required acceptance checks

| Area | Scenario | Expected result |
|---|---|---|
| Authentication | Register, verify email, sign in, sign out, restore session, recover password | Each flow works; expired or invalid sessions do not expose protected screens or data. |
| Account isolation | User A attempts to read or update User B's profile/settings directly through the API | Request is denied; User A can access only fields intentionally made public by User B. |
| Row Level Security | Anonymous and authenticated clients query each exposed table | Anonymous access is denied unless explicitly required; authenticated access follows least-privilege policies. |
| Role protection | A normal user edits profile metadata or calls client APIs attempting to grant themselves admin/owner | No privilege change occurs. Roles are assigned only by trusted server-side code. |
| Owner bootstrap | The intended owner signs in with the verified Auth identity | Owner access is granted only to the confirmed Auth UID through a protected process; email text or client metadata alone is insufficient. |
| Consent | A user accepts, declines, changes, or revokes optional consent | The recorded decision is versioned and timestamped; optional consent is not silently bundled with unrelated permissions. |
| Privacy defaults | New account completes onboarding without changing privacy settings | Profile visibility and location sharing follow the documented private-by-default rules. |
| Storage | User A requests User B's private object or reuses an expired signed URL | Access is denied; private media is not publicly enumerable. |
| Blocking | A blocks B, then both attempt discovery, group interaction, and messaging | Block behavior is consistently enforced across all applicable surfaces and server endpoints. |
| Reporting | A submits a report with valid and invalid inputs | Valid reports are safely recorded; invalid or abusive submissions are rate-limited/validated; reporter privacy is protected. |
| Localization | Switch app language between Spanish and English, including validation and error states | All Phase 1 user-facing strings are localized; dates and numbers use locale-aware formatting. |
| Accessibility | Navigate onboarding and core screens with screen reader, large text, and keyboard/switch navigation where supported | Controls have meaningful labels, focus order is logical, text remains legible, and actions do not rely on color alone. |
| Resilience | Simulate offline mode, slow network, API failure, and expired session | Clear loading/error/retry states appear; unsaved data is not falsely reported as saved. |
| Build quality | Run formatting/lint, type checks, unit/integration tests, and Android/iOS build checks supported by the actual project | Checks complete without unresolved critical errors; unavailable device tests are explicitly documented. |

## Release blockers

Do not invite real users while any of the following remains true:

- Cross-user access to private data is possible.
- A client can grant or alter privileged roles.
- Private Storage objects can be accessed without authorization.
- Blocking or reporting is bypassable through another API or surface.
- Authentication/session handling exposes protected data after sign-out or expiry.
- Critical accessibility, localization, or data-loss defects remain unresolved.
- The test evidence does not identify the exact app commit and database migration state.

## Execution order

1. Recover and inspect the existing Lovable source; adapt this matrix to the actual routes, tables, and APIs.
2. Create or designate a separate Supabase test project before iterative schema work.
3. Implement the minimum Phase 1 scope and its RLS/storage policies.
4. Execute isolation, role-escalation, and private-storage tests before broader functional testing.
5. Run the remaining checks and record results in a dated test report.
6. Re-run security checks after every material change to authorization, schema, Storage, or authentication.

