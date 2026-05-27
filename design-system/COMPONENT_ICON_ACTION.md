# Component Spec: Icon Action

## Purpose

Circular icon-only action for navigation, visibility, dismissal, progression,
and card-management commands.

## Evidence

| Evidence ID | Source | Region | Notes |
|---|---|---|---|
| E05 | S1, S2, S3, S4 | Profile, visibility, back, category, card action circles | Circular containers repeat across controls and identity markers. |
| E10 | S1, S2 | Promo close and arrow actions | Overlay actions keep the circular form while changing fill/icon color. |

## Anatomy

- Circular container
- Centered icon
- Optional state layer
- Accessible label

## Variants

- `primary`: lime circle with dark green icon for high-emphasis card actions.
- `muted`: light neutral circle with dark green or near-black icon.
- `transparent`: no visible fill, used for standalone settings icons.
- `emphasis-overlay`: tinted dark circle over an expressive promo surface.

## States

| State | Rule |
|---|---|
| Default | Use the variant fill and icon tokens. |
| Hover | Web-only; add subtle neutral overlay. |
| Pressed | Slightly darken primary or apply pressed state layer. |
| Focus-visible | 2px dark green focus ring outside the circle. |
| Disabled | Reduce opacity and suppress pointer interactions. |
| Selected / active | Use dark green icon on white or active fill depending on context. |

## Token Contract

| Component token | Maps to system token | Purpose | State |
|---|---|---|---|
| `--md-comp-icon-action-primary-container-color` | `--md-sys-color-primary` | Lime action circle | Default |
| `--md-comp-icon-action-muted-container-color` | `--md-sys-color-surface-muted` | Subtle control fill | Default |
| `--md-comp-icon-action-transparent-container-color` | `--md-sys-color-surface` | Transparent/white action area | Default |
| `--md-comp-icon-action-emphasis-container-color` | `--md-sys-color-surface-emphasis` | Overlay circle on maroon promo | Default |
| `--md-comp-icon-action-icon-color` | `--md-sys-color-primary-strong` | Default dark green icon | Default |
| `--md-comp-icon-action-muted-icon-color` | `--md-sys-color-on-surface-muted` | Icon on neutral fill | Default |
| `--md-comp-icon-action-inverse-icon-color` | `--md-sys-color-on-surface-emphasis` | Icon on dark overlay | Default |
| `--md-comp-icon-action-size` | `--md-sys-size-control-lg` | Circle size | All |
| `--md-comp-icon-action-icon-size` | `--md-sys-size-icon-md` | Icon size | All |
| `--md-comp-icon-action-radius` | `--md-sys-shape-corner-full` | Circle shape | All |
| `--md-comp-icon-action-focus-ring-color` | `--md-sys-color-state-focus` | Focus ring | Focus-visible |

## Layout Rules

- Minimum touch target is at least `--md-sys-size-touch-target`.
- The icon is optically centered and should not resize the circle.
- Keep icon stroke simple and rounded; avoid filled pictograms unless the platform mark requires it.

## Content Rules

- Icon-only buttons require a non-visible accessible label.
- Use familiar symbols for back, close, arrow, settings, card details, freeze, and PIN actions.

## Accessibility Rules

- Use native `button` semantics for actions.
- Do not rely on color alone when a destructive or stateful action is introduced; no destructive icon action is evidenced in this source set.
- Focus-visible ring must remain visible on lime, white, muted, and maroon backgrounds.

## Do / Don't

- Do use circles for compact icon actions.
- Do keep icon style line-based and utilitarian.
- Don't place text inside circular icon actions.
- Don't use glow, blur, or glass effects around controls.

## Implementation Notes

Some screenshot icons are likely native/vector icon set equivalents. Use a
consistent line icon library when implementing, and avoid mixing stroke weights.
