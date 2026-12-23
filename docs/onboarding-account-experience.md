# Betweeneli — onboarding and account experience specification

**Project:** Betweeneli  
**Owner:** Elisa Liset Hernández Mulet  
**Status:** implementation specification; not evidence of implemented screens or flows.  
**Source:** Betweeneli master product specification, aligned with the Phase 1 execution plan.

## 1. Purpose and boundaries

Define the first-use journey and account foundation for the existing Betweeneli mobile app. The experience must be native Expo/React Native, bilingual (Spanish and English), inclusive of adult women including trans women, and community-oriented rather than dating-oriented.

This document is a build and verification specification. It does not authorize a parallel app, speculative database changes, paid providers, production changes, or publication.

## 2. Experience principles

- Explain the purpose of each requested data item at the point of collection.
- Ask only for information needed for the current step.
- Make optional profile and preference fields skippable; save progress and allow safe continuation.
- Keep profile and discovery visibility private/off until the member makes an informed choice.
- Do not request precise location during initial onboarding. If a later feature needs location, request OS permission at that moment and explain the purpose.
- Keep legal acceptance, privacy acknowledgement, and optional purposes (such as marketing or optional data processing) separate; never bundle optional consent into required acceptance.
- Never infer gender identity, interests, personality, or eligibility from names, photos, or other signals.
- Provide accessible labels, keyboard behavior, readable contrast, scalable text, and reduced-motion support.
- Use honest states: loading, saved, validation error, network error, offline, and retry. No decorative controls or fake success.
- Do not expose account existence through password-recovery or sign-in error messages.

## 3. Proposed journey and screens

### A. Welcome and language

**Welcome**
- Present Betweeneli's purpose: friendship, community, culture, learning, travel, events, wellbeing, and opportunities.
- State clearly that Betweeneli is not a dating app.
- Show concise values: inclusion, respect, consent, privacy, and safety.
- Primary actions: create account and sign in.
- Language selector available immediately; persist the member's choice.

**Acceptance:** first launch is understandable without an account; Spanish and English cover all visible strings; no forced permission prompt.

### B. Authentication

**Create account**
- Email and password as the initial configured method unless the recovered source already supports another provider.
- Validate input locally and server-side; normalize email safely.
- Link to sign-in and terms/privacy documents.
- Do not claim Google, Apple, or phone sign-in is active unless provider configuration and end-to-end tests confirm it.

**Verify email**
- Explain that verification is required before protected account use.
- Offer resend with cooldown and clear delivery/error feedback.
- Do not reveal whether unrelated addresses have accounts.

**Sign in**
- Email/password, password visibility control, accessible validation, and recovery link.
- Handle invalid credentials with a non-enumerating message.
- Restore sessions securely and route incomplete onboarding to the correct resumable step.

**Password recovery**
- Generic confirmation regardless of whether an account exists.
- Expiring, single-use recovery flow; do not log tokens.

**Acceptance:** registration, verification, sign-in, sign-out, recovery, and session restoration work against the real configured Supabase project in a separate test environment before pilot.

### C. Adult eligibility and required agreements

**Age confirmation**
- Require confirmation that the member is at least 18.
- Do not create an account for someone who indicates they are under 18.
- Keep any stronger age-verification provider decision pending until legally and operationally validated; do not imply one is contracted.

**Terms and privacy**
- Present current versions and effective dates.
- Record required acceptance with version, timestamp, and authenticated account reference.
- Separate optional consent purposes and allow later withdrawal where applicable.
- Do not pre-check optional consent.
- If required terms are updated, explain the change and request acceptance only where appropriate.

**Acceptance:** a member can inspect each document; optional consents are independently changeable; consent history is auditable without exposing it to other members.

### D. Progressive profile

**Profile basics**
- Display name or nickname.
- Avatar/photo optional at first.
- Short biography optional.
- Explain which fields are public, members-only, or private before saving.

**About me**
- Country/city optional and coarse-grained only by default.
- Languages and proficiency.
- Interests, hobbies, activities, and goals within Betweeneli.
- Personality/lifestyle fields optional and never used to infer sensitive traits.

**Connection preferences**
- What the member hopes to do: friendship, cultural exchange, learning, group activities, travel, professional growth, and other supported community purposes.
- Availability and preferred interaction modes only when needed.
- Do not use swipe/dating framing or attractiveness/popularity scoring.

**Acceptance:** each field has an explicit visibility control where relevant; skipping optional fields does not block account access; edits persist and are reflected after reload.

### E. Privacy and discovery controls

**Privacy setup**
- Discovery disabled by default until the member opts in.
- Provide a clear invisible/pause-discovery option.
- Explain visibility separately for profile fields, search, groups, and activities.
- Exact location is never public by default.
- Do not expose private group membership or safety/report status.
- Provide block and report entry points in relevant member-facing surfaces when those modules are introduced.

**Notifications**
- Explain categories and allow granular preferences.
- Sensitive message content hidden in lock-screen previews by default.
- OS notification permission requested only after explaining the benefit and only when the member enables notifications.

**Acceptance:** privacy defaults are conservative; toggles persist; denied OS permissions do not trap the member or block unrelated app features.

### F. Completion and resumable tutorial

**Review**
- Summarize chosen profile and visibility settings.
- Allow edits before completion.
- Do not force optional photo, biography, location, or discovery opt-in.

**Welcome to the community**
- Confirm only what was actually saved.
- Provide a short, skippable tutorial for navigation, privacy, blocking/reporting, and finding community activities.
- Allow the tutorial to be reopened later.

**Acceptance:** interrupted onboarding resumes at the correct step; completed steps are not needlessly repeated; no success state appears before persistence is confirmed.

## 4. Navigation and state model

Suggested top-level destinations after onboarding:
- Home / community overview
- Discover (only when enabled by the member)
- Communities and activities
- Messages (only when messaging is implemented)
- Profile and settings

Keep navigation concise and avoid exposing every future module at once. Later modules (trips, events, academy, opportunities, wellbeing, AI assistance, monetization) should appear only when implemented and ready; do not show nonfunctional placeholders as available features.

Required account states:
- signed out
- awaiting email verification
- authenticated / onboarding incomplete
- authenticated / onboarding complete
- session expired or revoked
- account paused
- account deletion requested / in progress (only once a complete secure backend flow exists)

## 5. Data and security requirements

- Link member-owned profile/settings records to the immutable Supabase Auth user ID.
- Treat the mobile client as untrusted; enforce authorization with RLS and trusted server-side operations.
- Never use user-editable metadata as a source of owner, admin, or moderator roles.
- Never put service-role keys or provider secrets in app code, build artifacts, logs, or Git.
- Keep private profile fields and sensitive consent records inaccessible to other members.
- Use explicit allowlists for fields exposed in discovery/search.
- Validate all writes on the server; enforce ownership on inserts, reads, updates, and deletes.
- Record consent versions and security-relevant events with minimized metadata.
- Do not create schema until the Lovable source is recovered and the actual client access patterns are inspected.

## 6. Accessibility, localization, and resilience

- All controls have accessible names, roles, focus order, and screen-reader feedback.
- Support system text scaling, sufficient contrast, and reduced motion.
- Avoid color-only status communication.
- Translate validation, empty, loading, error, and success states—not only screen headings.
- Format dates, numbers, and names according to selected locale.
- Handle slow networks, offline transitions, retry, duplicate taps, app backgrounding, and session expiry without losing saved progress.
- Never display raw backend errors, stack traces, or secrets to members.

## 7. Test checklist

- [ ] First launch and language selection in Spanish and English.
- [ ] Registration, duplicate submission, email verification, resend cooldown.
- [ ] Sign-in, sign-out, password recovery, session restore and expiry.
- [ ] Under-18 response blocks account creation.
- [ ] Required acceptance and optional consents remain separate.
- [ ] Onboarding can be skipped where optional and resumed after app restart.
- [ ] Profile fields persist and visibility settings are enforced by RLS.
- [ ] Discovery remains off until explicit opt-in.
- [ ] Exact location is not requested or exposed by default.
- [ ] Notification permission is contextual and denial is handled gracefully.
- [ ] Accessibility checks cover labels, focus, text scaling, contrast, and reduced motion.
- [ ] Offline/error states do not claim unsaved data was saved.
- [ ] Cross-account tests prove one member cannot read or edit another member's private data.
- [ ] No owner/admin role can be assigned through client input or user-editable metadata.

## 8. Dependencies and non-goals

Blocked until the existing Lovable Git Sync repository is available: inspecting actual framework/source, matching existing screens, implementing components, confirming Supabase client configuration, writing migrations, and running project-native tests.

Not authorized by this specification: production schema changes, paid age-verification or notification vendors, analytics/AI provider activation, app publication, payment activation, or distribution builds.

**Completion rule:** mark a checklist item passed only with reproducible evidence against a specific source commit and test Supabase state. This document alone is not implementation evidence.
