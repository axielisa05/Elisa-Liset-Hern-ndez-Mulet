# Betweeneli — Phase 1 execution plan

This plan follows the master specification. It preserves the full product vision while implementing one dependable phase at a time.

## Phase 1 — foundations (current priority)

### Gate 0 — recover the existing app source
1. In the existing Lovable project `Betweeneli` (owner: Elisa Liset Hernández Mulet), use Lovable Git Sync. Lovable creates a new repository; it cannot connect the project directly to this already-existing repository.
2. Select the intended GitHub account and keep the Lovable-generated repository private. This is not a second app; it is the Git source for the existing Lovable app.
3. Preserve this current documentation repository. Do not copy, overwrite, rename, or delete anything until the generated source repository is inspected.
4. Inventory the source tree, framework, package manager, lockfile, app entry point, navigation, theme, Supabase client, and environment variables.
5. Run the project's existing checks before making changes and record the baseline.
6. After inspection, choose a safe source-of-truth arrangement that preserves Lovable's supported sync behavior.

**Exit criteria:** real application source is present in GitHub, its origin is understood, and the baseline can be reproduced.

### Gate 1 — mobile foundation
1. Confirm the deliverable is Expo + React Native + TypeScript, not a web app, PWA, or WebView.
2. Establish app configuration, shared design tokens, reusable accessible components, safe-area/keyboard handling, and navigation.
3. Implement the Betweeneli identity (plum and cream, subtle rainbow accent, restrained heart motif) without sacrificing readability or accessibility.
4. Provide Spanish and English foundations, with locale-aware formatting and room for more languages.
5. Define loading, empty, offline, error, and success states.

**Exit criteria:** the native app launches on supported Android/iOS development targets and navigation works without placeholder claims.

### Gate 2 — identity and user-controlled data
1. Implement Supabase Auth using the already connected project and the project's actual public client configuration.
2. Implement registration, sign-in, sign-out, email verification, password recovery, and session restoration.
3. Add the minimal profile, settings, preferences, privacy, and versioned consent flows needed for onboarding.
4. Make optional profile fields genuinely optional; keep visibility private by default and never expose precise location by default.
5. Add account export/deletion pathways as planned interfaces only until their complete secure backend flows are implemented.

**Exit criteria:** real authenticated sessions and persistent profiles work; user-owned data cannot be read or changed by another user.

### Gate 3 — roles and owner protection
1. Model roles as server-controlled authorization data, never user-editable metadata.
2. Bootstrap the owner only through a protected server-side process after confirming the verified Auth identity and stable user ID for `betweenelise@gmail.com`.
3. Ensure no client API, profile edit, or secondary admin can grant, remove, or replace the owner role.
4. Add narrowly scoped administrative audit records and test role escalation attempts.

**Exit criteria:** owner privilege is bound to a verified Auth UID and cannot be self-assigned or transferred from the client.

### Gate 4 — security and quality
1. Enable RLS on every exposed application table and write explicit least-privilege policies.
2. Validate both `USING` and `WITH CHECK` for updates; do not rely on authenticated role membership alone.
3. Keep private files in private Storage buckets with participant/owner policies and short-lived signed URLs where needed.
4. Add abuse controls and secure server-side validation before introducing social discovery or messaging.
5. Test cross-user access denial, blocked-user paths, consent changes, auth expiry, and error handling.
6. Run type checks, lint, tests, native build checks, and Supabase advisors; document any unavailable device/simulator tests.

**Exit criteria:** security tests demonstrate isolation; no unresolved critical security findings; actual tested behavior is documented.

## Initial data model — create only when source inspection confirms it

A minimal first migration is expected to include only the foundational domains actually required by the app:
- `profiles`: one-to-one with `auth.users`, public display fields separated from private account data.
- `user_settings`: language, accessibility, notification and app preferences.
- `privacy_settings`: discoverability and field-level visibility controls.
- `consents`: versioned purpose, policy version, decision, timestamp, and revocation metadata.
- `user_roles`: server-managed role assignments keyed by Auth UID; no client write access.
- `audit_logs`: restricted administrative/security events with carefully minimized metadata.

Do not add connections, messages, groups, trips, events, courses, payments, or other later-phase tables until their phase is being implemented.

## Later phases (preserve in architecture)

- Phase 2: discovery, connection requests, matches, favorites, blocks, messaging, notifications.
- Phase 3: communities, groups, trips, events, registrations, waitlists.
- Phase 4: private media, audio, calls, translation, ephemeral messages.
- Phase 5: AI assistant, recommendations, calendar, map, wellbeing, support.
- Phase 6: academy, instructors, courses, certificates, employment, mentoring, entrepreneurship.
- Phase 7: social feed, albums, ambassadors, invitations/rewards, monetization, official trips, integrations.

## Explicitly deferred decisions

Keep assistant naming, logo finalization, Premium pricing/benefits, payment provider, commissions, age/identity verification provider, media retention periods, translation/call providers, travel licensing, budget, legal text, domain/trademark, and operational SLAs configurable and pending. Do not spend money or activate payments.

## Verification reference

Use [the Phase 1 verification and acceptance matrix](phase-1-test-matrix.md) to record functional, privacy, security, accessibility, localization, and build evidence before any real-user pilot. The matrix is a plan; do not mark checks as passed until they have been executed against the recovered application source and a separate Supabase test project.

## Privacy and security design reference

Use [the privacy and security threat model](privacy-security-threat-model.md) alongside the acceptance matrix. It identifies trust boundaries, sensitive data classes, abuse cases, minimum controls, and decisions that must remain pending rather than being guessed. This is a design baseline, not proof of implementation.
