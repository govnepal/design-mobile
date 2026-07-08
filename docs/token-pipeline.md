# Token pipeline (mobile)

design-guidelines@tag (DTCG JSON: tokens/ + tokens/modes/)
  → Style Dictionary (config here)
    → Kotlin object (Compose) / Swift enum (SwiftUI) / Dart class (Flutter)
    → one artifact per display mode; modes switch at runtime, mirroring CSS variables on web

Rules:
- Never hand-edit generated output; bump the pinned guidelines tag.
- Mode files are complete overrides — a mode ships only if its contrast CI passed upstream.
- Token names are identical across web and mobile: `color.action.primary.default` everywhere.
