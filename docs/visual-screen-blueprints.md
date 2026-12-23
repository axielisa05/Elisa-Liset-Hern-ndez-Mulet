# Betweeneli — mobile screen blueprints

**Project:** Betweeneli  
**Owner:** Elisa Liset Hernández Mulet  
**Status:** screen-level UX and visual specification; not implemented UI.  
**Platform:** native Android and iOS; Spanish and English.

This document translates the visual design system and onboarding specification into practical screen compositions. It is intended to guide implementation after the existing Lovable source is synchronized and inspected. It does not authorize a second app, production changes, paid services, or publication.

## 1. Global app frame

- Respect platform safe areas, status/navigation bars, keyboard insets, and system text scaling.
- Use one consistent page gutter and spacing scale; allow content to scroll rather than compressing text.
- Keep a clear screen title and a predictable back action on secondary screens.
- Use a restrained plum accent for primary actions; cream/neutral surfaces carry most content.
- Use the original approved logo asset when recovered. Until then, show a text-based Betweeneli wordmark rather than recreating the logo.
- Avoid a permanent floating action button unless a screen has one genuinely dominant creation task.
- Use bottom navigation only for destinations that are implemented and available to the signed-in member.

## 2. Screen blueprints

### 2.1 Welcome

**Purpose:** explain the community before asking for personal information.

Composition:
1. Brand area: existing approved mark/wordmark, centered with generous breathing room.
2. Main message: “Un espacio para conectar, compartir y crecer juntas.” / “A place to connect, share and grow together.”
3. Supporting line: friendship, culture, learning, travel, events, wellbeing, and opportunities; explicitly state “No es una app de citas” / “Not a dating app”.
4. Values row: inclusion, respect, consent, privacy, safety. Use simple labeled icons only if they improve comprehension.
5. Primary full-width action: Create account / Crear cuenta.
6. Secondary text action: Sign in / Iniciar sesión.
7. Language selector visible near the top or bottom, not buried in settings.

States: default; language changed; offline with clear retry; loading only while a real operation is pending.

### 2.2 Sign in

**Purpose:** allow returning members to authenticate without distraction.

Composition:
1. Back navigation and concise title.
2. Email field.
3. Password field with show/hide control.
4. Primary sign-in button with disabled/loading states.
5. Password recovery link.
6. Link to create an account.
7. Inline validation adjacent to the relevant field; never expose raw backend errors.

States: untouched, focused, invalid input, submitting, invalid credentials, network failure, success/session restore. Error wording must not reveal whether an email is registered.

### 2.3 Create account

**Purpose:** collect the minimum needed to establish an account.

Composition:
1. Short explanation of why the requested information is needed.
2. Email and password fields; confirm password only if justified by the chosen auth flow.
3. Password requirements presented before or during entry in accessible text.
4. Required links to Terms and Privacy Notice with version/date.
5. Separate required acceptance from optional consents. Optional marketing or other optional purposes are off by default and never bundled.
6. Primary create-account action.
7. Existing-account sign-in link.

States: field validation, password visibility, submitting, verification email sent, rate limited, network unavailable. Do not claim account creation until the backend confirms it.

### 2.4 Age and agreements

**Purpose:** establish adult eligibility and informed agreement.

Composition:
1. Plain-language 18+ confirmation, without asking for date of birth unless a validated requirement makes it necessary.
2. If under 18 is selected, stop registration and explain eligibility respectfully.
3. Separate cards/rows for Terms and Privacy Notice, each with readable full document access.
4. Required acceptance clearly distinguished from optional, purpose-specific choices.
5. Show document version and effective date.

States: not answered, eligible, ineligible, document loading/error, acceptance saved. Persist acceptance only after authenticated/trusted flow confirms it.

### 2.5 Progressive profile

**Purpose:** help members express themselves without forcing oversharing.

Composition:
1. Step indicator with step name, not a countdown.
2. Optional display name/nickname and short bio.
3. Optional avatar picker with clear skip action.
4. Interest and activity selections grouped by understandable categories.
5. Optional broad location (country/city) with explanation; never request precise location here.
6. Field-level visibility explanation and preview before publishing any profile information.
7. Primary Continue and quiet “Do this later” action.

States: empty, partially completed, saved, upload in progress, upload failure, offline. Skipping optional content must remain possible and must not be framed as failure.

### 2.6 Privacy choices

**Purpose:** make visibility understandable and member-controlled.

Composition:
1. Brief statement: the member controls what others can see.
2. Separate controls for profile visibility, discovery/search visibility, and any future activity visibility.
3. Discovery off by default until explicit opt-in.
4. Clear pause/invisible option.
5. Explain that exact location is not public by default.
6. Save action and concise confirmation after persistence.

States: default private, opted in, paused, saving, saved, error. Never imply that hiding a profile blocks all backend access unless the server policy actually enforces it.

### 2.7 Home

**Purpose:** orient members and connect them to useful community destinations without engagement pressure.

Composition:
1. Greeting using the chosen display name only if the member supplied one.
2. One concise “what would you like to explore?” area.
3. A small set of implemented destinations: communities, events, learning, travel, wellbeing, opportunities—only when each is genuinely available.
4. Relevant activity or recommendations only when real data and consented personalization exist.
5. Empty state explains how to get started; no fake member activity, fabricated counts, or popularity rankings.
6. Bottom navigation with only active destinations.

States: first visit, populated, no content yet, loading, offline, retry, session expired. Avoid infinite scroll, streaks, manipulative notifications, and follower/like leaderboards.

### 2.8 Profile and settings

**Purpose:** give members control over their information, account, and safety.

Profile composition:
1. Avatar or initials fallback; never require a photo.
2. Display name, optional bio, chosen interests, and visibility indicator.
3. Edit profile action.
4. No popularity metrics or attractiveness-oriented presentation.

Settings composition, grouped into sections:
- Account and sign-in
- Privacy and discovery
- Notifications
- Language and accessibility
- Safety and support
- Data controls (export, correction, deletion) when complete secure flows exist

Safety actions should be clear, sober, and confirm consequential changes. Do not expose report details or private moderation information to other members.

## 3. Reusable component specifications

### Buttons
- Primary: plum fill, high-contrast label, consistent height and radius.
- Secondary: neutral/outlined treatment.
- Quiet: text action for skip, back, or low-priority navigation.
- Destructive: reserved for irreversible or safety-critical actions, with explicit confirmation.
- Loading: preserve label context and prevent duplicate submission.

### Inputs
- Persistent label; placeholder is supplementary, never the only label.
- Visible focus state and error text associated with the field.
- Password reveal control has an accessible name and state.
- Validation does not rely on color alone.

### Choice controls
- Large touch targets and clear selected/unselected states.
- Use chips only for short, scannable multi-select values.
- For sensitive or consequential choices, prefer explanatory rows over ambiguous icons.

### Feedback
- Inline messages for field-specific errors.
- Banners for page-level network or service status.
- Confirmation dialogs for destructive actions only.
- No toast-only confirmation for critical privacy or account changes.

### Empty states
- Explain why the screen is empty.
- Offer one useful next step.
- Never invent members, events, conversations, or metrics to fill space.

## 4. Navigation model

Proposed initial signed-in navigation, subject to the recovered app structure:
- Home
- Explore / Discover (only when member opt-in and feature readiness are confirmed)
- Communities / Activities
- Messages (only when messaging is implemented and secured)
- Profile / Settings

Do not display disabled future modules as if they are available. A destination should appear only when its route, backend behavior, privacy rules, and empty/error states are implemented.

## 5. Responsive and accessibility behavior

- Test at compact Android widths and larger devices; no horizontal clipping in Spanish.
- Support system font scaling without truncating primary actions or hiding safety controls.
- Screen-reader order follows visual reading order; icon-only controls require accessible labels.
- Focus returns predictably after modal dismissal and validation errors.
- Touch targets should meet or exceed platform guidance.
- Motion is optional, brief, and disabled/reduced when requested by the operating system.
- Both light and dark themes require independent contrast checks.

## 6. Design QA checklist

- [ ] Each screen has one clear primary action.
- [ ] No feature is shown as active before it is implemented.
- [ ] Spanish and English fit at large text sizes.
- [ ] All controls have labels, focus, pressed, disabled, loading, and error states as applicable.
- [ ] No fake content, fake counters, dating conventions, or popularity rankings.
- [ ] Privacy defaults are conservative and enforced server-side.
- [ ] No precise location request during onboarding.
- [ ] Optional profile steps can be skipped.
- [ ] Consent purposes remain separate and optional choices are off by default.
- [ ] No success state appears before confirmed persistence.
- [ ] Light and dark theme contrast is checked.
- [ ] Screens are compared with the actual existing logo and Lovable assets before visual implementation.

## 7. Implementation sequence after source recovery

1. Inventory current screens, routes, assets, and theme implementation.
2. Map existing screens to these blueprints; preserve valid work and note gaps.
3. Implement and test theme tokens and typography.
4. Build shared buttons, inputs, choice controls, feedback, and empty states.
5. Implement welcome and authentication, then age/consent and progressive profile.
6. Implement privacy controls and home only after corresponding backend authorization exists.
7. Capture real device screenshots in Spanish/English and light/dark themes.
8. Update implementation status with exact commit and test evidence.

**Completion rule:** this blueprint is not evidence of implemented UI. Mark a screen complete only after its real code, accessibility behavior, localization, persistence, and relevant security tests have been verified.
