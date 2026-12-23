# Betweeneli — Architecture and delivery guardrails

## Current state

- Existing product workspace: Lovable project **Betweeneli**. Project owner: **Elisa Liset Hernández Mulet**.
- Lovable Cloud is not being used; the user has connected an existing Supabase project.
- Supabase project: `qegimhihvohyfkazverc`, region `us-west-2`, status verified active.
- At the last inspection, the Supabase project had no application tables, migrations, or Edge Functions.
- GitHub repository: `axielisa05/Elisa-Liset-Hern-ndez-Mulet`; this repository was empty before this documentation.
- The existing Lovable source has not yet been synchronized to this repository.

Do not interpret this setup documentation as evidence that the app, authentication, or product modules have been implemented.

## Product definition

Betweeneli is a bilingual Spanish/English community app for adult women, including trans women. It is not a dating app. Its product direction includes friendship, culture, travel, events, learning, wellbeing, professional opportunities, communities, and entrepreneurship.

Non-negotiable principles:
- Inclusion, dignity, consent, privacy, and accessibility.
- Safety, fair moderation, transparent AI, and clear user controls.
- No beauty or popularity rankings.
- No hidden privilege escalation or client-controlled administrative roles.
- No payments or public release without explicit owner approval.

## Intended technical direction

- Mobile client: Expo, React Native, TypeScript, subject to inspection of the actual Lovable source before committing to a migration.
- Backend: the user's existing Supabase project.
- GitHub: version control and review history.
- Lovable remains the existing product workspace; do not create a second app to work around missing source synchronization.

## Delivery sequence

1. **Recover and inspect the existing source.** In the existing Lovable project **Betweeneli**, connect GitHub using Lovable Git Sync. Lovable creates a separate source repository; it does not attach the project directly to this documentation repository. Keep the generated source repository private. This is the Git source for the existing app, not a second app. Preserve this documentation repository and inspect the generated source before deciding how to organize source control. Inspect package manifests, framework, routes, assets, environment variable names, and current Supabase client setup. Never copy secret values into Git.
2. **Foundations.** Establish navigation, onboarding, authentication, profiles, language preferences, privacy settings, versioned consent, roles, and secure owner bootstrap.
3. **Connections.** Add discovery, requests, connections, favorites, blocking, messaging, and notifications with safety controls.
4. **Community.** Add groups, trips, events, registrations, and waitlists.
5. **Advanced communication.** Add media, audio, and calls only when privacy and abuse protections are ready.
6. **AI and services.** Add assistant features, recommendations, translation, calendar/map integrations, wellbeing, and support with transparent controls.
7. **Learning and opportunity.** Add courses, employment, mentoring, and entrepreneurship.
8. **Extended ecosystem.** Add posts, albums, ambassadors, invitations, rewards, and integrations when justified.

Deliver incrementally. Do not create every future module's tables in advance.

## Supabase security requirements

- Enable Row Level Security (RLS) on every exposed table.
- Apply least-privilege grants and explicit policies with both `USING` and `WITH CHECK` where appropriate.
- Never use client-editable `raw_user_meta_data` as an authorization source.
- Assign the owner role only through a trusted backend process bound to a verified Supabase Auth UID. The intended owner contact is `betweenelise@gmail.com`; email alone must not grant owner privileges.
- Never expose `service_role`, secret keys, or privileged tokens in the mobile client, browser bundle, or repository.
- Keep private media in private Storage buckets and enforce object-level access.
- Apply blocks and reports consistently across discovery, groups, and messaging.
- Keep a minimal, protected audit trail for administrative actions.
- Version consent records and retain evidence of the policy version accepted.

## Initial data-model direction

After source inspection, design only the minimum schema required for the first working release: user profiles linked one-to-one with `auth.users`, user preferences/privacy, versioned consent records, backend-managed roles/permissions, and minimal administrative audit records.

Do not run schema changes until the existing app's data access and authentication requirements have been reviewed. Use reviewed migrations, test policies with multiple user roles, and preserve rollback paths.

## Quality and release gates

- Test authentication, RLS, storage access, blocking, and reporting before inviting real users.
- Keep test and production data separated; use a separate Supabase test project before iterative work with real user data.
- Do not claim a feature is complete until it is implemented and tested.
- Do not publish, charge users, or change production data without explicit approval from the project owner.
