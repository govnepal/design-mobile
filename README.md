# design-mobile

Native mobile implementation of the Nepal Digital Design System (Civic Calm) for citizen
mobile apps.

> **Status: reserved / pre-work.** Per the phased architecture (design-web/docs/repo-structure.md,
> "Current phase"), the native mobile kit starts when a real citizen-app project exists. This
> repo holds the mobile implementation contract now so nothing upstream assumes web-only
> delivery.

## The contract

- **Same tokens.** `packages/tokens-mobile` generates native theme constants from
  `design-guidelines@tag` DTCG JSON via Style Dictionary — same token names, same display
  modes (light/dark/high-contrast/color-blind-safe/large-text/reduced-motion), no hand-written
  values. Dynamic type maps to the large-text mode; OS reduced-motion maps to the
  reduced-motion mode.
- **Same spec ids.** Every component implements its spec in `design-guidelines/components/`
  (one spec per component; the mobile behavior is that spec's **Platform notes** section).
  Mobile-primary components: bottom-navigation, camera-capture, offline-banner, otp-input.
- **Same fonts.** Noto Sans + Noto Sans Devanagari bundled from `design-assets/fonts`
  (§5.3: Unicode only, weights 400/500/600, Devanagari rendering verified against the normative
  test cases).
- **Same rules.** Accessibility (WCAG 2.2 AA via native APIs — TalkBack/VoiceOver), 48dp
  targets, offline-first states, and the compliance checker gates releases.

## Packages (planned)

- `packages/tokens-mobile` — Style Dictionary config → Kotlin, Swift, and Dart theme constants
- `packages/ui-flutter` — Flutter component library (primary candidate: one codebase, both
  stores, strong low-end Android performance — final choice is an open decision)
- `packages/ui-react-native` — alternative/parallel track if the app team is JS-based

## Open decisions before work starts

| Decision | Note |
|---|---|
| Framework | Flutter vs React Native vs native Kotlin/Swift — decided by the first real app team |
| OS support floor | Android minSdk (low-end devices dominate in Nepal) and iOS minimum |
| Offline storage | Draft persistence + resume-by-reference across devices (§7.1) |
| SMS autofill | OTP retrieval APIs both platforms (otp-input spec) |
