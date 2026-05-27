# Interaction States

Document global state behavior and token usage.

| State | Visual behavior | Required tokens | Accessibility notes |
|---|---|---|---|
| Default | White or tokenized component surface, near-black text, lime only for primary actions, dark green for active marks. | `--md-sys-color-background`, `--md-sys-color-on-background`, `--md-sys-color-primary`, `--md-sys-color-active` | Ensure every component consumes a foreground/background pair. |
| Hover | Web-only inferred state. Use a subtle neutral layer; do not change component geometry or add shadows. | `--md-sys-color-state-hover`, `--md-sys-state-hover-opacity` | Hover cannot be the only indicator of interactivity. |
| Pressed | Primary lime actions can deepen to the pressed lime token. Flat rows may use a subtle state layer. | `--md-sys-color-state-pressed`, `--md-sys-state-pressed-opacity` | Keep layout stable; no size shift. |
| Focus-visible | Use a dark green 2px ring around the interactive hit area. Ring must be visible on white, lime, muted, inverse, and maroon surfaces. | `--md-sys-color-state-focus`, `--md-sys-state-focus-ring-width` | Keyboard focus is required for all controls, including icon-only actions and bottom navigation items. |
| Disabled | Use disabled surface/foreground tokens and reduced opacity. Preserve the original size and shape. | `--md-sys-color-disabled`, `--md-sys-color-on-disabled`, `--md-sys-state-disabled-opacity` | Disabled controls should expose disabled state semantically and avoid misleading focus behavior. |
| Selected / active | Use deep green for active navigation, selected months, settings/progress icons, and chart strokes. Do not use lime for selected nav. | `--md-sys-color-active`, `--md-sys-color-on-active` | Mark the active destination with semantic current-state attributes. |
| Loading | Not directly evidenced. If needed, reserve component dimensions and place progress inside the existing shape. | Component height/size tokens plus `--md-sys-motion-duration-medium` | Avoid skeletons that introduce new card surfaces unless the loaded component already has a surface. |
| Error | Not visible in the supplied screenshots. Add error tokens only when error-state evidence or product requirements are available. | None extracted in this pass | Treat current error-state guidance as blocked, not normative. |

## Motion

No animation frames are visible in the static screenshots. Use restrained motion
only for standard interaction feedback:

- Short duration: `--md-sys-motion-duration-short`
- Medium duration: `--md-sys-motion-duration-medium`
- Easing: `--md-sys-motion-easing-standard`

Respect `prefers-reduced-motion`. Do not add ambient floating, staggered hero
animation, or decorative motion unless future references show it.
