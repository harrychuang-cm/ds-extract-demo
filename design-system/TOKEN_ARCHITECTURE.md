# Token Architecture

This package establishes the first token system for the Wise screenshot
references. No source token files were present in the input, so the extraction
uses the default three-layer inheritance model required by the extractor:
`ref -> sys -> comp`.

## Prefixes

| Layer | Prefix | Responsibility |
|---|---|---|
| Reference | `--md-ref-*` | Raw values only: palette steps, size/space scale, radius, typography primitives, opacity, shadow, duration, easing |
| System | `--md-sys-*` | Shared Wise semantics: product colors, foreground pairs, spacing roles, shape roles, type roles, sizes, state roles, elevation, motion |
| Component | `--md-comp-*` | Component and composed-region slots referencing system tokens only |

## Inheritance

```txt
component token -> system token -> reference value
```

## Layer Rules

| Layer | Allowed | Forbidden |
|---|---|---|
| Reference | raw color steps, sizes, weights, radius, opacity | semantic roles, component names |
| System | shared roles, foreground/background pairs, spacing roles | component anatomy |
| Component | component slots and states | raw values, direct reference values |

## Extracted Token Families

| Family | Reference layer | System layer | Component layer | Evidence |
|---|---|---|---|---|
| Color | Neutral, lime, green, maroon, yellow, blue, gray, peach, pink steps | Background/surface, primary, active, inverse, highlight, muted, outline, data colors, state colors | Action buttons, icon actions, bottom navigation, top app bar, promo tile, data row, product card | E01-E15 |
| Typography | System sans, size scale, weights, line heights | Display, headline, title, body, label, number roles | Button labels, nav labels, top-bar title, promo title/body, data labels/amounts, product-card label | E04, E07, E09 |
| Spacing | 0-64px scale | Screen gutter, block gaps, inline gaps, insets, control padding, safe-area spacing | Button padding, nav safe-area, app-bar padding, promo padding, data-row gaps | E02, E07, E09, E11 |
| Shape | 0, 8, 14, 20, 28, 999px | None, small, medium, large, extra-large, full | Pills, circles, promo tiles, product card media, data markers | E02, E05, E06 |
| Size | 16-320px scale | Icons, touch targets, controls, identity marks, fixed regions, visual regions | Action button height, icon action size, bottom-nav height, avatar size, promo min-height, data icon size | E05, E07, E10 |
| State/motion/depth | Opacity, shadow, short durations, easing | Hover/pressed/focus/disabled, floating elevation, short/medium motion | Focus rings, pressed buttons, product-card media shadow | E05, E12, E14 |

## Foreground Pairing

Every background-like system color has an explicit foreground pair. Required
pairs include:

- `--md-sys-color-background` / `--md-sys-color-on-background`
- `--md-sys-color-surface` / `--md-sys-color-on-surface`
- `--md-sys-color-surface-muted` / `--md-sys-color-on-surface-muted`
- `--md-sys-color-surface-emphasis` / `--md-sys-color-on-surface-emphasis`
- `--md-sys-color-primary` / `--md-sys-color-on-primary`
- `--md-sys-color-active` / `--md-sys-color-on-active`
- `--md-sys-color-inverse` / `--md-sys-color-on-inverse`
- `--md-sys-color-highlight` / `--md-sys-color-on-highlight`

Component tokens must consume these pairs rather than assuming white or black
foregrounds.

## Naming Decisions

- Lime `#9fe870` is `primary`, because it is used for CTAs and action fills.
- Deep green `#153d0a` is `active` and `primary-strong`, because it marks
  selected navigation, selected months, progress/chart strokes, and active
  icons.
- Yellow and maroon are not global page colors. They are system `highlight`
  and `surface-emphasis` roles consumed primarily by promo components.
- Pastel spending colors are exposed as `data-*` system colors so category rows
  and future charts can share them without making them global action semantics.
- Component names are intentionally confined to `--md-comp-*`.

## Required Audit

- No component token references a reference token directly.
- No system token name includes component anatomy.
- No reference token name includes semantic roles.
- Every background-like system color has a matching foreground pair.

Run:

```sh
node /Users/a04-0214-0320/.codex/skills/design-system-extractor/scripts/audit_tokens.mjs .
```

Current result: passed on 2026-05-26 with 90 reference tokens, 117 system
tokens, and 90 component tokens.
