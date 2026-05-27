# Component Spec: Data List Row

## Purpose

Flat financial data row for spending categories and similar amount-based lists.

## Evidence

| Evidence ID | Source | Region | Notes |
|---|---|---|---|
| E09 | S3 | Spending category rows | Large pastel icon circle, bold label, small marker, right-aligned amount and percent. |
| E03 | S3 | Spending active/state colors | Dark green is used for active context, while category rows use pastel data colors. |

## Anatomy

- Container
- Leading category icon circle
- Category icon
- Main label
- Small colored marker/progress bar
- Right-aligned amount
- Right-aligned percent/supporting text

## Variants

- `amount-percent`: amount and percent stacked on the trailing side.
- `amount-only`: amount without percent, when no secondary metric exists.
- `interactive`: optional row click target for drill-down.

## States

| State | Rule |
|---|---|
| Default | Flat row on background with no card border. |
| Hover | Web-only; optional subtle surface-muted row highlight. |
| Pressed | Apply subtle state layer if row is interactive. |
| Focus-visible | Ring or outline around full row hit area. |
| Selected / active | Not observed for category rows; reserve dark green for parent active context. |
| Empty | Not observed; use planned empty-state guidance before implementing. |

## Token Contract

| Component token | Maps to system token | Purpose | State |
|---|---|---|---|
| `--md-comp-data-row-container-color` | `--md-sys-color-background` | Row background | Default |
| `--md-comp-data-row-label-color` | `--md-sys-color-on-background` | Category label | Default |
| `--md-comp-data-row-supporting-color` | `--md-sys-color-muted` | Percent/helper text | Default |
| `--md-comp-data-row-amount-color` | `--md-sys-color-on-background` | Amount value | Default |
| `--md-comp-data-row-icon-color` | `--md-sys-color-on-background` | Icon stroke | Default |
| `--md-comp-data-row-icon-container-size` | `--md-sys-size-identity-lg` | Category circle size | Default |
| `--md-comp-data-row-icon-size` | `--md-sys-size-icon-lg` | Category icon size | Default |
| `--md-comp-data-row-icon-container-radius` | `--md-sys-shape-corner-full` | Category circle shape | Default |
| `--md-comp-data-row-gap` | `--md-sys-spacing-inline-gap-lg` | Icon/text gap | Default |
| `--md-comp-data-row-block-gap` | `--md-sys-spacing-block-gap-md` | Gap between rows | Default |
| `--md-comp-data-row-label-size` | `--md-sys-typescale-title-medium-size` | Label size | Default |
| `--md-comp-data-row-label-weight` | `--md-sys-typescale-title-medium-weight` | Label weight | Default |
| `--md-comp-data-row-amount-size` | `--md-sys-typescale-number-medium-size` | Amount size | Default |
| `--md-comp-data-row-amount-weight` | `--md-sys-typescale-number-medium-weight` | Amount weight | Default |
| `--md-comp-data-row-marker-height` | `--md-sys-spacing-xs` | Mini progress height | Default |
| `--md-comp-data-row-marker-radius` | `--md-sys-shape-corner-full` | Mini progress radius | Default |
| `--md-comp-data-row-category-blue-color` | `--md-sys-color-data-blue` | Shopping/personal care color | Default |
| `--md-comp-data-row-category-blue-soft-color` | `--md-sys-color-data-blue-soft` | Eating-out color | Default |
| `--md-comp-data-row-category-neutral-color` | `--md-sys-color-data-neutral` | General color | Default |
| `--md-comp-data-row-category-peach-color` | `--md-sys-color-data-peach` | Bills color | Default |
| `--md-comp-data-row-category-pink-color` | `--md-sys-color-data-pink` | Groceries color | Default |

## Layout Rules

- Row stays flat on the app background.
- Leading icon circle aligns with the label block, not with the trailing amount top alone.
- Amounts and percentages are right-aligned.
- Use tabular numerals where available for stable amount alignment.
- Marker width can vary by percentage; height and radius remain tokenized.

## Content Rules

- Amount format follows the screenshot pattern: `38.42 SGD`, `26 SGD`.
- Percent is secondary and should not compete with the amount.
- Category labels are short nouns.

## Accessibility Rules

- Screen readers should receive combined data, e.g. "Shopping, 38.42 SGD, 26 percent".
- If row is interactive, use a single row action with clear focus treatment.
- Do not rely on pastel color alone; keep label and icon visible.

## Do / Don't

- Do keep data rows unboxed and aligned.
- Do pair category colors with icon and marker.
- Don't turn every category into a card.
- Don't use lime for category colors unless a category actually requires it.

## Implementation Notes

This component can generalize to other financial lists, but right-aligned
numeric hierarchy should remain consistent.
