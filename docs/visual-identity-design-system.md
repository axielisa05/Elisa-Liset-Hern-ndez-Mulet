# Betweeneli — visual identity and mobile design system

**Project:** Betweeneli  
**Owner:** Elisa Liset Hernández Mulet  
**Status:** visual design specification; not yet implemented in the app.  
**Platform target:** native Expo / React Native for Android and iOS.  
**Languages:** Spanish and English.

## 1. Design direction

Betweeneli should feel elegant, contemporary, warm, confident, international, welcoming, and calm. The visual identity is built around the existing concept:

- Plum as the principal brand color.
- Cream as the warm neutral foundation.
- The lowercase **be** identity as the recognizable brand mark.
- A subtle heart detail and restrained rainbow accent as signs of care and inclusion.
- Clear typography, generous spacing, refined surfaces, and purposeful motion.

The result must not resemble a dating app, a beauty-ranking social network, a children's product, or a generic corporate dashboard. Avoid excessive pink, hearts as decoration everywhere, stereotyped stock imagery, visual clutter, and popularity-driven patterns.

## 2. Brand expression

### Logo and mark
- Preserve the lowercase **be** concept and its recognizable silhouette.
- Use the heart detail sparingly; it should support the identity rather than dominate it.
- Treat the rainbow as a restrained accent or fine line, not a large decorative gradient on every screen.
- Prepare light, dark, monochrome, compact app-icon, and wordmark lockups from the approved source artwork.
- Do not redraw or replace the existing logo without inspecting the original asset from the Lovable project.
- Maintain safe space and minimum legibility at small mobile sizes.

### Brand voice in interface
- Warm, respectful, adult, clear, and encouraging.
- Use direct, plain language; avoid infantilizing terms and exaggerated promises.
- Prefer invitations over pressure: members control what they share and when they participate.
- Error messages should be calm, actionable, and never blame the member.

## 3. Color system

The following are **provisional design tokens**, not verified values sampled from the existing logo. They should be checked against the actual brand artwork and contrast-tested before implementation.

| Token | Provisional value | Purpose |
|---|---:|---|
| Plum 900 | #3B2038 | Deep brand / dark surfaces |
| Plum 800 | #512B4B | Primary brand surface |
| Plum 700 | #673B60 | Interactive brand emphasis |
| Plum 100 | #F0E7EF | Soft plum tint |
| Cream 50 | #FFFDF8 | Main light canvas |
| Cream 100 | #F7F1E7 | Warm card / secondary canvas |
| Ink | #28232A | Main text on light |
| Muted ink | #6F6670 | Secondary text on light |
| White | #FFFFFF | Text on dark surfaces where contrast passes |
| Border | #E5DDE2 | Subtle separators |
| Success | #28634B | Success feedback |
| Warning | #8A5A16 | Warning feedback |
| Danger | #A33D48 | Destructive/error feedback |
| Info | #315C83 | Informational feedback |

Rules:
- Use semantic tokens (background, surface, text, muted text, border, primary, on-primary, success, warning, danger) rather than hard-coding colors in components.
- Validate WCAG contrast for text, icons, focus indicators, and controls in both themes.
- Do not communicate status by color alone.
- Rainbow colors are decorative accents only; never use them as the sole status or accessibility signal.
- Recheck all values against the original logo when its source is available.

## 4. Typography

- Use a highly legible, contemporary sans-serif family with reliable Spanish and English glyph coverage.
- Use a small, consistent type scale: display, screen title, section title, body, supporting text, caption, and control label.
- Keep body copy comfortable on small phones; avoid long all-caps labels and very light font weights.
- Respect operating-system text scaling and Dynamic Type where available.
- Do not use typography to imply member status, attractiveness, or social rank.

## 5. Layout, spacing, and shape

- Design mobile-first with safe-area awareness and responsive behavior across compact and large phones and tablets.
- Use a consistent spacing scale (for example 4, 8, 12, 16, 24, 32) and align components to a predictable grid.
- Prefer calm, uncluttered screens with one clear primary action.
- Use rounded corners consistently but avoid making every element pill-shaped.
- Cards should be used when they clarify grouping, not as decoration around every item.
- Touch targets should be comfortably sized and meet platform accessibility guidance.
- Keep persistent navigation concise; do not expose every future module at once.

## 6. Component language

Define reusable variants before implementing screens:

- Buttons: primary, secondary, quiet/tertiary, destructive, disabled, loading.
- Inputs: default, focused, filled, validation error, disabled, secure/password, multiline.
- Selection: checkbox, radio, segmented choice, chips with selected and unselected states.
- Surfaces: page, card, modal/sheet, grouped list, empty state.
- Navigation: active/inactive tabs, back, contextual actions.
- Feedback: inline validation, toast/banner, confirmation dialog, progress indicator.
- Member content: avatar, profile summary, interest chip, privacy indicator, connection state.
- Safety: block/report actions and clear confirmation; never style these as playful decoration.

Each component needs documented states, accessible names, focus/pressed feedback, loading behavior, and Spanish/English strings. Avoid decorative controls that look interactive.

## 7. Screen composition

### Welcome
- Warm cream or plum-led hero composition with the **be** mark.
- Concise statement of purpose and community values.
- Clear create-account and sign-in actions.
- Language selection visible without hiding it in settings.

### Authentication and onboarding
- Minimal distractions and a clear progress indicator for multi-step onboarding.
- Short explanatory copy and visible skip options for optional profile fields.
- One main action per step, with back navigation and saved-progress feedback.
- Consent and privacy choices presented plainly, not hidden in dense visual treatments.

### Home
- A calm overview with a small number of relevant destinations and useful community activity.
- Avoid infinite-feed pressure, engagement bait, and popularity counters.
- Empty states should explain what the member can do next without fabricating activity.

### Discovery and profiles
- Member-led discovery, with clear privacy state and meaningful shared interests.
- No swipe-first dating patterns, attractiveness scoring, public follower rankings, or popularity leaderboards.
- Never show precise location by default.
- Profile photos must not be the sole source of identity or visual hierarchy.

### Communities, trips, and events
- Distinct but related visual patterns for groups, events, and travel.
- Show participation requirements and privacy context before joining.
- Do not expose private membership or location details to non-members.

### Settings and safety
- Organize account, privacy, notifications, accessibility, language, and safety controls in understandable groups.
- Make block, report, data export, account pause, and deletion pathways discoverable when implemented.
- Use explicit confirmations for consequential actions.

## 8. Light and dark themes

- Light theme: cream canvas, plum brand emphasis, dark readable text.
- Dark theme: deep plum/neutral surfaces with carefully tested light text; do not simply invert every color.
- Semantic colors must be tuned independently for each theme.
- Theme selection should support system preference and an in-app override.
- Images, logos, dividers, focus states, and disabled controls must remain legible in both themes.

## 9. Motion and interaction

- Motion should be subtle, short, purposeful, and respectful of reduced-motion settings.
- Use transitions to clarify navigation, state changes, and progress—not to create pressure or reward loops.
- Avoid autoplaying decorative motion, confetti for routine actions, and attention-grabbing notification badges.
- Every pressable element must provide immediate visual feedback and a clear disabled/loading state.

## 10. Photography and illustration

- Show varied adult women and a broad range of appearances, ages, cultures, abilities, and styles without tokenism.
- Include women of different backgrounds, including trans women, in a natural and respectful way.
- Avoid implying that a single appearance represents the whole community.
- Prefer authentic community, learning, culture, travel, and shared-activity contexts over posed dating imagery.
- Do not use generated or stock portraits as real member profiles or imply that fictional people are actual users.
- Ensure image use has appropriate rights and consent.

## 11. Accessibility and localization

- Meet WCAG AA contrast targets where applicable and verify native platform accessibility behavior.
- Support screen readers, logical focus order, large text, reduced motion, and non-color status cues.
- Provide visible focus/pressed states and sufficiently large touch targets.
- Localize every visible string, including validation, errors, empty states, dates, and accessibility labels.
- Allow longer Spanish labels without clipping; test layouts in both languages.
- Avoid embedding text in images.

## 12. Design review checklist

- [ ] Existing logo artwork inspected before modifying the mark.
- [ ] Palette sampled/validated against the actual brand source.
- [ ] Contrast checked in light and dark themes.
- [ ] Spanish and English layouts reviewed on compact and large screens.
- [ ] Typography remains legible with system text scaling.
- [ ] All controls have consistent states and accessibility labels.
- [ ] Welcome, auth, onboarding, home, profile, discovery, community, and settings use one coherent system.
- [ ] No dating-app visual conventions or popularity/beauty rankings.
- [ ] No false member content or fake activity.
- [ ] Motion respects reduced-motion settings.
- [ ] Photos and illustrations are inclusive, non-stereotyped, and properly licensed.
- [ ] Design tokens are implemented centrally rather than scattered hard-coded values.

## 13. Implementation gate

The existing Lovable project source must be recovered before modifying real UI files. Once available:
1. Inspect existing logo/assets, current screens, framework, theme setup, and navigation.
2. Preserve useful existing work and map it to this system.
3. Implement tokens and shared components before broad screen restyling.
4. Validate with screenshots and device/simulator checks in both languages and themes.
5. Record what is actually implemented and tested; this document is a specification, not implementation evidence.

No new app, paid design asset, external service, production change, or publishing action is authorized by this document.
