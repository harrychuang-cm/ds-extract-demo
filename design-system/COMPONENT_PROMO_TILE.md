# Component Spec: Promo Tile

## Purpose

Expressive promotional block for product education, cross-sell tasks, and
feature announcements.

## Evidence

| Evidence ID | Source | Region | Notes |
|---|---|---|---|
| E06 | S1, S2 | Interest tile and do-more rail | Large rounded rectangles with color fields and product imagery. |
| E10 | S1, S2 | Promo title, close, arrow, imagery | Promo tiles carry saturated color and bitmap/product artwork. |
| E11 | S2 | Horizontal rail | Multiple tiles can scroll horizontally with partial reveal. |

## Anatomy

- Container
- Title
- Optional supporting text
- Product/feature image
- Optional close action
- Optional trailing/progress action

## Variants

- `emphasis`: maroon field, white text, textured imagery, overlay close and arrow actions.
- `highlight`: yellow field, near-black text, centered product illustration, optional close action.
- `rail`: fixed-width horizontal tile with partial next-item reveal.

## States

| State | Rule |
|---|---|
| Default | Use variant color, radius, inset, and image placement. |
| Hover | Web-only; child actions may show hover state, tile itself remains steady. |
| Pressed | Only if whole tile is clickable; use a subtle pressed layer. |
| Focus-visible | Apply focus ring to the clickable tile or internal action, not both at the same time. |
| Dismissed | Remove tile from layout and close gap according to product behavior. |
| Loading | Not observed; reserve image area if remote media loads. |

## Token Contract

| Component token | Maps to system token | Purpose | State |
|---|---|---|---|
| `--md-comp-promo-tile-primary-container-color` | `--md-sys-color-surface-emphasis` | Maroon promo field | Default |
| `--md-comp-promo-tile-primary-label-color` | `--md-sys-color-on-surface-emphasis` | Text on maroon | Default |
| `--md-comp-promo-tile-highlight-container-color` | `--md-sys-color-highlight` | Yellow promo field | Default |
| `--md-comp-promo-tile-highlight-label-color` | `--md-sys-color-on-highlight` | Text on yellow | Default |
| `--md-comp-promo-tile-radius` | `--md-sys-shape-corner-xl` | Large tile corner | All |
| `--md-comp-promo-tile-padding` | `--md-sys-spacing-inset-lg` | Internal inset | All |
| `--md-comp-promo-tile-gap` | `--md-sys-spacing-block-gap-sm` | Title/body/media gap | All |
| `--md-comp-promo-tile-min-height` | `--md-sys-size-visual-region-md` | Vertical region size | Default |
| `--md-comp-promo-tile-title-size` | `--md-sys-typescale-headline-large-size` | Promo headline size | Default |
| `--md-comp-promo-tile-title-weight` | `--md-sys-typescale-display-large-weight` | Promo headline weight | Default |
| `--md-comp-promo-tile-body-size` | `--md-sys-typescale-body-large-size` | Supporting copy size | Default |
| `--md-comp-promo-tile-body-weight` | `--md-sys-typescale-body-large-weight` | Supporting copy weight | Default |
| `--md-comp-promo-tile-overlay-action-color` | `--md-sys-color-primary` | Arrow/positive overlay action | Default |
| `--md-comp-promo-tile-overlay-icon-color` | `--md-sys-color-primary-strong` | Icon on overlay action | Default |

## Layout Rules

- Tiles use large rounded corners and no outline.
- Do not put promo tiles inside another card.
- Use real product/feature imagery with transparent or integrated background.
- Horizontal rails should show part of the next tile to communicate scroll.
- Close and arrow actions are circular and should not obscure important text.

## Content Rules

- Promo headlines are direct and bold.
- Supporting copy may state risk or constraints, as in "Capital at risk. Growth not guaranteed."
- Do not use generic marketing filler copy in product screens.

## Accessibility Rules

- If the tile is clickable, expose a single accessible name for the tile and keep nested controls reachable.
- Dismiss buttons need labels such as "Dismiss schedule transfer".
- Images should be decorative unless they communicate required product information.

## Do / Don't

- Do allow strong maroon/yellow fills inside promo components.
- Do use product-specific bitmap or 3D-style assets.
- Don't use gradients, glass, abstract waves, or decorative blobs.
- Don't reuse promo colors as global background themes.

## Implementation Notes

The promotional style is intentionally more expressive than standard app rows.
Keep that expression scoped so operational screens stay calm and readable.
