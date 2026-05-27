# Component Spec: Top App Bar

## Purpose

Mobile top region that adapts per screen while reusing the same action,
identity, and title slots.

## Evidence

| Evidence ID | Source | Region | Notes |
|---|---|---|---|
| E08 | S1, S2, S3, S4 | Top app regions | Home, detail, and cards screens use different slot combinations. |
| E05 | S1, S3 | Avatar/back/visibility/settings controls | Circular and icon actions are the repeated top-bar building blocks. |

## Anatomy

- Container
- Optional leading identity/avatar or back icon action
- Optional centered title
- Optional trailing pill action
- Optional trailing icon action

## Variants

- `home`: leading avatar, trailing primary pill, trailing visibility icon.
- `detail`: leading circular back action, centered title, trailing icon action.
- `tab-title`: large page title in content with optional trailing primary pill.

## States

| State | Rule |
|---|---|
| Default | Slots align to screen gutter with white background. |
| Pressed | Individual child controls use action-button or icon-action pressed states. |
| Focus-visible | Individual child controls own focus treatment. |
| Scrolled | Not evidenced; do not introduce elevated/collapsed bars without more source. |

## Token Contract

| Component token | Maps to system token | Purpose | State |
|---|---|---|---|
| `--md-comp-top-app-bar-container-color` | `--md-sys-color-background` | Bar background | Default |
| `--md-comp-top-app-bar-title-color` | `--md-sys-color-on-background` | Center title color | Default |
| `--md-comp-top-app-bar-title-size` | `--md-sys-typescale-title-large-size` | Center title size | Default |
| `--md-comp-top-app-bar-title-weight` | `--md-sys-typescale-title-large-weight` | Center title weight | Default |
| `--md-comp-top-app-bar-height` | `--md-sys-size-fixed-region-md` | Top region height | Default |
| `--md-comp-top-app-bar-padding-inline` | `--md-sys-spacing-screen-gutter` | Horizontal inset | Default |
| `--md-comp-top-app-bar-action-gap` | `--md-sys-spacing-inline-gap-md` | Gap between trailing controls | Default |
| `--md-comp-top-app-bar-avatar-size` | `--md-sys-size-identity-md` | Profile/avatar circle | Default |
| `--md-comp-top-app-bar-avatar-border-color` | `--md-sys-color-outline-strong` | Avatar outline | Default |
| `--md-comp-top-app-bar-avatar-text-color` | `--md-sys-color-muted` | Initials color | Default |

## Layout Rules

- Top content uses the screen gutter.
- Centered titles must remain visually centered even when leading and trailing controls differ in width.
- Do not force all top bars into one rigid layout; compose the slots visible for the screen type.
- Preserve status-bar/safe-area spacing when implemented natively or as a web app shell.

## Content Rules

- Initials avatar text is uppercase and short.
- Top-bar pill actions use concise command text such as "Earn SGD 100" or "Order a card".
- Detail titles are short nouns, e.g. "Spending".

## Accessibility Rules

- Back action must have an accessible label.
- Avatar/profile access must expose a descriptive accessible name.
- Visibility toggle must expose current state to assistive technology.

## Do / Don't

- Do compose with Action Button and Icon Action components.
- Do keep the bar white and flat.
- Don't add top shadows, blur, or colored header bands.
- Don't invent a desktop sidebar variant from these mobile references.

## Implementation Notes

When a screen has a large content title such as "Cards", treat it as page
content below the top controls rather than as the centered top app bar title.
