# Component Spec: Bottom Navigation

## Purpose

Fixed mobile app navigation for primary destinations: Home, Cards/Card,
Recipients, and Payments.

## Evidence

| Evidence ID | Source | Region | Notes |
|---|---|---|---|
| E07 | S1, S2, S4 | Bottom navigation | Four item nav with icon above label, active dark green, inactive gray, and top divider. |
| E03 | S1, S2, S4 | Active state | Active nav item uses deep green rather than lime. |

## Anatomy

- Fixed container
- Top divider
- Navigation item
- Icon
- Label
- Safe-area/home-indicator reserve
- Focus state

## Variants

- `default`: white surface, four evenly distributed items.
- `active-item`: dark green icon and bold label.
- `inactive-item`: gray icon and regular/medium label.

## States

| State | Rule |
|---|---|
| Default | Container fixed to bottom with divider and safe-area reserve. |
| Hover | Web-only; subtle neutral state layer inside item hit area. |
| Pressed | Apply pressed state layer without moving layout. |
| Focus-visible | Ring or outline around the item hit area. |
| Selected / active | Dark green icon and label; label weight increases. |
| Disabled | Not observed; avoid disabled primary destinations unless product logic requires it. |

## Token Contract

| Component token | Maps to system token | Purpose | State |
|---|---|---|---|
| `--md-comp-bottom-navigation-container-color` | `--md-sys-color-surface` | Bar surface | Default |
| `--md-comp-bottom-navigation-top-divider-color` | `--md-sys-color-outline` | Hairline top separator | Default |
| `--md-comp-bottom-navigation-height` | `--md-sys-size-fixed-region-lg` | Fixed region height | Default |
| `--md-comp-bottom-navigation-safe-area` | `--md-sys-spacing-safe-area` | Home-indicator reserve | Default |
| `--md-comp-bottom-navigation-item-gap` | `--md-sys-spacing-xxs` | Icon-label vertical gap | Default |
| `--md-comp-bottom-navigation-icon-size` | `--md-sys-size-icon-lg` | Icon size | All |
| `--md-comp-bottom-navigation-active-icon-color` | `--md-sys-color-active` | Active icon | Selected |
| `--md-comp-bottom-navigation-active-label-color` | `--md-sys-color-active` | Active label | Selected |
| `--md-comp-bottom-navigation-inactive-icon-color` | `--md-sys-color-subtle` | Inactive icon | Default |
| `--md-comp-bottom-navigation-inactive-label-color` | `--md-sys-color-subtle` | Inactive label | Default |
| `--md-comp-bottom-navigation-label-size` | `--md-sys-typescale-label-small-size` | Label size | All |
| `--md-comp-bottom-navigation-label-weight-active` | `--md-sys-typescale-label-medium-weight` | Active label weight | Selected |
| `--md-comp-bottom-navigation-label-weight-inactive` | `--md-sys-typescale-body-large-weight` | Inactive label weight | Default |
| `--md-comp-bottom-navigation-focus-ring-color` | `--md-sys-color-state-focus` | Keyboard focus ring | Focus-visible |

## Layout Rules

- Keep four equal-width items.
- Icon sits above label, centered.
- The bar is fixed to the bottom on mobile and includes safe-area padding.
- Content above the bar must reserve enough bottom padding so rows are not obscured.
- Use a 1px divider; do not add shadow unless a native platform surface requires it.

## Content Rules

- Labels are one word when possible.
- The Cards tab appears as "Cards" in S1/S2 and "Card" in S4; prefer the product route label used by the target app, but keep the same token contract.

## Accessibility Rules

- Use navigation semantics with one current item.
- Set `aria-current="page"` or platform equivalent for the active item.
- Icon-only information is insufficient; keep visible labels.

## Do / Don't

- Do keep active state dark green.
- Do preserve the thin divider and safe-area reserve.
- Don't use lime for selected nav labels.
- Don't add badges, floating action buttons, or extra destinations without evidence.

## Implementation Notes

The Mobbin footer is outside the product UI. It should not be included below the
bottom navigation in implementation.
