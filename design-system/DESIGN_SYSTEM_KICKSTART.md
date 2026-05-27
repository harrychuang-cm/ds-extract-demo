# Design System Extraction Kickstart

Extract a reusable Wise mobile app design-system specification from the
provided screenshots.

Do not implement product screens yet. Do not scaffold app routes yet. Do not invent a landing page.

## References

- `ref/wise/screen-0.png`: onboarding/auth splash
- `ref/wise/screen-1.png`: home top content
- `ref/wise/screen-2.png`: home lower content
- `ref/wise/screen-3.png`: spending detail
- `ref/wise/screen-4.png`: cards tab

No Figma URL, production component library, token files, or source app routes
were present in this input. The Mobbin footer watermark in each screenshot is
source metadata, not product UI.

## Required Order

1. Fill `DESIGN_EVIDENCE_MAP.md`. Done.
2. Fill `DESIGN_PRINCIPLES.md`. Done.
3. Fill `DESIGN_ELEMENTS.md`. Done.
4. Fill `TOKEN_ARCHITECTURE.md` and `tokens/`. Done.
5. Fill `COMPONENT_INVENTORY.md`. Done.
6. Extract at least one primary component token spec. Done.
7. Fill `PAGE_COMPOSITION_RULES.md`, `INTERACTION_STATES.md`, and `ANTI_AI_STYLE_RULES.md`. Done.
8. Generate `docs/design-system/index.html`. Done at checkpoint.
9. Run token audit. Done at checkpoint.
10. Update `SESSION_STATE.md`. Done at checkpoint.
11. Stop and ask the user what to do next.

## Boundary

This package defines design-system rules and tokens. Product implementation begins only after the user approves the checkpoint.
