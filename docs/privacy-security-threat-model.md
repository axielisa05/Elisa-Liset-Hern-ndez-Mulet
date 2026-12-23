# Betweeneli — privacy and security threat model

**Status:** design baseline; not evidence of implemented controls.  
**Applies to:** the existing Betweeneli mobile app and its Supabase backend.  
**Owner:** Elisa Liset Hernández Mulet.

## 1. Security objectives

Betweeneli must protect members' identity, private communications, personal content, location, consent choices, account access, and community participation. The product is a community for adult women, including trans women; it is not a dating app. Safety controls must not become tools for indiscriminate surveillance.

## 2. Data classification and default handling

| Classification | Examples | Default handling |
|---|---|---|
| Public-by-choice | Public profile fields, public group/event descriptions | Visible only after the member explicitly chooses public visibility; provide preview and withdrawal controls. |
| Member-private | Email, account settings, private profile fields, saved items | Accessible only to the account owner and narrowly authorized backend operations. |
| Sensitive personal | Precise location, private group membership, safety reports, identity/verification material, private media | Private by default; collect only when necessary; restrict staff access; log privileged access; define retention and deletion. |
| Confidential operational | Auth identifiers, role assignments, moderation evidence, security logs, secrets | Server-side only; strict access; never place secrets in app bundles, logs, analytics, or public repositories. |

Do not infer sensitive traits for recommendation, ranking, advertising, or eligibility. Do not expose exact location or private group membership by default.

## 3. Threat actors and abuse cases

- **Unauthenticated attacker:** probes APIs, enumerates profiles, abuses registration, or attempts denial of service.
- **Malicious member:** accesses another member's records, impersonates others, scrapes content, evades blocks, sends harassment, or manipulates group/event flows.
- **Compromised member account:** reads private content or changes settings within the compromised account's authority.
- **Privilege-escalation attacker:** tampers with client metadata, JWT-adjacent user-editable fields, API payloads, or object identifiers to gain moderator/owner rights.
- **Malicious or over-privileged staff account:** accesses reports, conversations, identity material, or location without a legitimate purpose.
- **Leaked credential or repository secret:** uses exposed API keys, service-role credentials, signing secrets, or provider tokens.
- **Third-party compromise:** leaks data through analytics, AI, translation, notifications, storage, or other integrations.
- **Insider or accidental disclosure:** exports, logs, screenshots, or support workflows expose information beyond its intended audience.

## 4. Required trust boundaries

1. **Mobile client is untrusted.** Every authorization decision must be enforced by Supabase RLS or a trusted server-side function.
2. **Authentication is not authorization.** Each data operation must verify both identity and permission to the specific record/action.
3. **User-editable metadata is not a role source.** Never grant owner/admin/moderator rights from client fields or `raw_user_meta_data`.
4. **Privileged operations stay server-side.** No service-role key, provider secret, signing key, or administrative credential in the mobile bundle.
5. **Private Storage is private.** Use scoped policies and short-lived signed URLs; do not rely on obscure object paths.
6. **External providers are separate trust zones.** Share the minimum data necessary, document purpose/retention, and provide controls where possible.
7. **AI output is untrusted.** Validate tool arguments and permissions server-side; require explicit user authorization for consequential actions.

## 5. Mandatory controls before pilot

- RLS enabled on every table in exposed schemas, with explicit per-operation policies.
- Ownership predicates and both `USING` and `WITH CHECK` on updates where appropriate.
- Explicit grants; no broad anonymous access by convenience.
- Owner role bound to a verified Auth UID through a protected server-side bootstrap; no self-promotion and no secondary admin able to replace or demote the owner.
- Private Storage buckets for member-private media; policies tested against cross-account access.
- Blocking enforced across discovery, messages, groups, events, trips, and server endpoints, not only hidden in UI.
- Report intake validated, rate-limited, access-controlled, and auditable; reporter identity protected from reported members.
- Rate limits and abuse monitoring for sign-up, messaging, invitations, reports, search, and uploads.
- Safe notification previews that do not reveal sensitive message content by default.
- Session revocation and account recovery flows tested; sensitive actions re-authenticated where appropriate.
- Audit events for privileged access and administrative actions, without copying private message bodies into logs.
- Data minimization, retention, export, correction, and deletion procedures defined before collecting real member data.
- Dependency and secret scanning; lockfiles committed; no credentials in Git history.
- Separate test and production Supabase projects; no production data in fixtures.

## 6. Privacy and moderation safeguards

- Exact location sharing is off by default; ask for OS permission only at the point of need and explain why.
- Do not reveal a member's real-time location, home address, private group membership, or report status without explicit authorization.
- Moderation actions should be proportionate, documented, reviewable, and appealable where appropriate.
- AI may assist triage but must not be the sole decision-maker for high-impact account sanctions.
- Owner access does not imply unrestricted browsing of private conversations or media; access must be purpose-limited and traceable.
- Provide member-facing controls to block, mute, report, adjust privacy, and seek human support.

## 7. Incident response minimum

For a suspected incident: preserve relevant security metadata; contain compromised credentials/sessions; restrict affected endpoints or integrations; assess the data and members affected; notify the responsible owner; follow applicable legal notification requirements; communicate clearly with affected members; record remediation and lessons learned. Do not delete evidence or silently reset audit history.

## 8. Verification evidence

Use the Phase 1 acceptance matrix and record results against an exact app commit and migration state. At minimum, test anonymous access, cross-user reads/writes, role escalation, private Storage, block evasion, report confidentiality, expired sessions, and backup/restore. Re-run relevant checks after every change to auth, RLS, roles, Storage, or moderation.

## 9. Decisions intentionally left pending

Do not invent legal jurisdiction, retention periods, identity-verification vendor, analytics vendor, AI provider, moderation staffing model, or incident-notification deadlines. Keep these as explicit configuration/product/legal decisions until validated. The absence of a decision must never be replaced by an unsafe default.
