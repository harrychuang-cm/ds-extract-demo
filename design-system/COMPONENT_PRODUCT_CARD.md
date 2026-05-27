# Component Spec: Product Card Media

## Purpose

Visual representation of a Wise card in a horizontal card-management carousel.

## Evidence

| Evidence ID | Source | Region | Notes |
|---|---|---|---|
| E06 | S4 | Digital card media | Realistic card image has rounded corners and a soft shadow. |
| E11 | S4 | Card carousel | Partial adjacent card is visible, implying horizontal scroll. |

## Anatomy

- Media container
- Card artwork image
- Card label
- Masked card detail text
- Optional carousel page position

## Variants

- `digital`: visible Wise/Visa card image with label and masked identifier.
- `adjacent-preview`: partially visible card preview at rail edge.

## States

| State | Rule |
|---|---|
| Default | Show card media with rounded corners, soft shadow, label below. |
| Hover | Web-only; no lift unless carousel affordance requires it. |
| Pressed | If card is selectable, use a subtle state layer outside media. |
| Focus-visible | Ring around the card item, not over the card artwork. |
| Loading | Reserve media aspect ratio and show neutral skeleton only if needed. |

## Token Contract

| Component token | Maps to system token | Purpose | State |
|---|---|---|---|
| `--md-comp-product-card-media-radius` | `--md-sys-shape-corner-md` | Card artwork radius | Default |
| `--md-comp-product-card-media-shadow` | `--md-sys-elevation-floating` | Soft product media shadow | Default |
| `--md-comp-product-card-label-color` | `--md-sys-color-on-background` | Card label | Default |
| `--md-comp-product-card-label-size` | `--md-sys-typescale-title-medium-size` | Label size | Default |
| `--md-comp-product-card-label-weight` | `--md-sys-typescale-title-medium-weight` | Label weight | Default |

## Layout Rules

- Preserve card aspect ratio.
- Use horizontal rail layout with partial previous/next card reveal.
- Keep label and masked details centered beneath the media.
- Do not add a wrapping card surface around the card image.

## Content Rules

- Mask sensitive card details.
- Keep card label concise, e.g. "Digital card".

## Accessibility Rules

- Provide an accessible label that includes card type and masked ending if available.
- Do not expose full card numbers.
- If carousel controls are added, make position and navigation accessible.

## Do / Don't

- Do use realistic product card artwork.
- Do preserve subtle media shadow.
- Don't replace the card with an abstract placeholder.
- Don't wrap the card in an extra outlined panel.

## Implementation Notes

The card media is one of the few places where shadow is evidenced. Avoid
generalizing this shadow to all surfaces.
