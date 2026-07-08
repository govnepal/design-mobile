# AGENTS.md — design-mobile

Native mobile kit for the Nepal Digital Design System. Currently reserved/pre-work — see README.

## Rules
- Tokens are GENERATED from design-guidelines@tag (Style Dictionary); never hand-edit output.
- Every component implements its design-guidelines spec id; mobile behavior follows the spec's Platform notes section.
- Accessibility via native APIs (TalkBack/VoiceOver), 48dp minimum targets, dynamic type maps to the large-text mode, OS reduced-motion maps to the reduced-motion mode.
- Fonts: bundled Noto from design-assets/fonts; Unicode Devanagari only; weights 400/500/600.
- Offline-first: draft persistence and resume-by-reference are core, not add-ons.

## Ecosystem rules (all govnepal design repos)
- design-guidelines is the single source of truth; consume by git TAG, never main.
- Bilingual everywhere: every user-facing string ships ne + en.
- WCAG 2.2 AA; never status by color alone; semantic tokens only — no hardcoded values.
- ids are permanent once published.
