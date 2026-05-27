# Component Spec: Action Button

## Purpose

High-emphasis text action used for account entry, account/card ordering, earn
promotions, and platform wallet/sign-in actions.

## Evidence

| Evidence ID | Source | Region | Notes |
|---|---|---|---|
| E02 | S0, S1, S4 | Login/register, earn/order pills, circular action family | Lime fill and full pill geometry repeat across primary actions. |
| E14 | S0, S4 | Apple sign-in and Apple Wallet | Platform actions use a black inverse bar with white label and platform icon. |

## Anatomy

- Container
- Label
- Optional leading icon for platform actions
- State layer

## Variants

- `primary`: lime container with dark green label.
- `inverse`: near-black container with white label and optional platform icon.
- `compact-pill`: same color contract as primary, shorter content width for top-bar actions.

## States

| State | Rule |
|---|---|
| Default | Use variant container and label tokens. |
| Hover | Web-only; apply subtle hover layer without changing shape. |
| Pressed | Use pressed container token for primary; inverse may reduce opacity via state layer. |
| Focus-visible | Draw a 2px dark green ring offset from the pill. |
| Disabled | Use disabled container and label tokens; preserve pill geometry. |
| Loading | Replace label content with centered progress indicator only when async action is active; keep width stable. |

## Token Contract

| Component token | Maps to system token | Purpose | State |
|---|---|---|---|
| `--md-comp-action-button-primary-container-color` | `--md-sys-color-primary` | Lime primary fill | Default |
| `--md-comp-action-button-primary-label-color` | `--md-sys-color-on-primary` | Label on lime | Default |
| `--md-comp-action-button-inverse-container-color` | `--md-sys-color-inverse` | Black platform fill | Default |
| `--md-comp-action-button-inverse-label-color` | `--md-sys-color-on-inverse` | Label on inverse fill | Default |
| `--md-comp-action-button-container-height` | `--md-sys-size-control-lg` | Minimum button height | All |
| `--md-comp-action-button-container-radius` | `--md-sys-shape-corner-full` | Full pill shape | All |
| `--md-comp-action-button-padding-inline` | `--md-sys-spacing-control-inline-lg` | Horizontal inset | All |
| `--md-comp-action-button-gap` | `--md-sys-spacing-inline-gap-md` | Icon-label gap | Default |
| `--md-comp-action-button-label-size` | `--md-sys-typescale-label-large-size` | Label size | All |
| `--md-comp-action-button-label-weight` | `--md-sys-typescale-label-large-weight` | Label weight | All |
| `--md-comp-action-button-focus-ring-color` | `--md-sys-color-state-focus` | Keyboard focus ring | Focus-visible |
| `--md-comp-action-button-pressed-container-color` | `--md-sys-color-state-pressed` | Pressed lime state | Pressed |
| `--md-comp-action-button-disabled-container-color` | `--md-sys-color-disabled` | Disabled fill | Disabled |
| `--md-comp-action-button-disabled-label-color` | `--md-sys-color-on-disabled` | Disabled label | Disabled |

## Layout Rules

- Minimum height is `--md-comp-action-button-container-height`.
- Radius is always full pill.
- Text buttons can stretch to fill available width or size to content in top app bars.
- Preserve label centering when a leading icon is present.
- Use at least the platform-provided icon size when representing Apple/Wallet actions.

## Content Rules

- Labels are short commands: "Log in", "Register", "Order a card".
- Do not put explanatory copy inside the button.
- Platform actions should include the platform mark and exact platform action label.

## Accessibility Rules

- Use native `button` or link semantics depending on behavior.
- Provide a clear accessible name; icon is decorative when label is present.
- Disabled buttons must not be focusable unless the platform requires explanatory focus behavior.
- Maintain contrast between container and label tokens.

## Do / Don't

- Do use lime for Wise-owned primary actions.
- Do use inverse black only for platform/wallet sign-in actions.
- Don't create outlined primary buttons; none are evidenced.
- Don't use a rectangular radius or add shadows.

## Implementation Notes

The onboarding screen shows side-by-side primary action pills. Keep the same
height and radius for both buttons and let width be determined by the layout
container.
