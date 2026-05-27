# Design Elements

## Color System

| Role | Recommended value | Usage | Evidence / rationale |
|---|---|---|---|
| App background | `#ffffff` | Primary screen canvas and bottom navigation surface | E01 shows every app screen on white. |
| Primary text | `#0e0f0c` | Headings, labels, amounts, icons on light surfaces | E01 and E04 show near-black as the dominant foreground. |
| Secondary text | `#5f625d` to `#777a75` | Helper text, percentages, inactive labels | E03, E09 show softer gray for supporting copy. |
| Subtle surface | `#eef1ec` | Calculator panel, circular muted controls, inactive surface fills | E05, E12, E13 show very light gray-green surfaces. |
| Outline/divider | `#dcdfd9` | Avatar outlines, row dividers, bottom-nav top rule, inactive month rings | E05 and E12 show hairline separators and neutral outlines. |
| Primary lime | `#9fe870` | CTA pills, action circles, promo arrow buttons, Wise badge | E02 repeats lime on all major actions. |
| Active dark green | `#153d0a` | Active nav, selected month, progress line, settings/back icons | E03 separates active state from lime CTA surfaces. |
| Inverse action | `#050505` | Apple sign-in and wallet buttons | E14 shows platform actions as black bars with white labels. |
| Promo maroon | `#3b0306` | Interest promo tile background | E10 shows a deep maroon promotional surface. |
| Highlight yellow | `#fff176` | "Do more with Wise" tiles | E10 shows pale saturated yellow promo surfaces. |
| Data category colors | Blue `#8fa2da`, pale blue `#9dbbf2`, neutral `#d8dbd6`, peach `#f5be7f`, pink `#ff818d` | Spending category icon circles and micro bars | E09 shows category-specific pastel surfaces with black icons. |

## Typography

| Role | Font / weight / size guidance | Usage | Evidence / rationale |
|---|---|---|---|
| Typeface | System sans stack, e.g. `Inter, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif` | All product UI | The screenshots resemble iOS/system sans typography; no serif or display typeface is visible. |
| Onboarding display | 44-48px, 900, tight line-height, uppercase | Splash headline only | E04 shows very large compressed all-caps copy on S0. |
| Screen title | 34-40px, 800 | Main tab headings such as "Cards" | E04 shows large, bold page titles. |
| Top app title | 24-28px, 800 | Centered detail titles such as "Spending" | E08 and S3 show a compact but heavy centered title. |
| Section title | 26-32px, 800 | "Transfer calculator", "Recent contacts", "Do more with Wise" | E04 shows strong section labels in the content stream. |
| Row label | 20-24px, 750 | Category/list row names | E09 shows row labels as prominent scan anchors. |
| Body/helper | 16-18px, 400-500 | Supporting text, captions, percentages, muted row details | E01, E09, E13 show lower-weight secondary copy. |
| Numeric amount | 24-28px, 800, tabular numerals when available | Currency amounts and metric values | E09 uses strong right-aligned amounts. |
| Nav label | 13-15px, 700 active and 500 inactive | Bottom navigation labels | E07 shows label weight/color change by active state. |

## Shape And Corners

| Role | Value | Usage | Evidence / rationale |
|---|---|---|---|
| Full pill | `999px` | CTA pills, earn/order pills, Apple/wallet bars | E02 and E14 show fully rounded horizontal controls. |
| Circle | `50%` / full radius on equal width-height | Icon actions, avatar containers, category markers, month dots | E05 repeats circles throughout controls and identity elements. |
| Large tile radius | `28px` | Promo tiles and large content/media panels | E06 and E10 show soft rounded promo rectangles. |
| Product card radius | `14px` | Card image/media rectangle | E06 and S4 show a smaller card-media radius than promo tiles. |
| Small radius | `8px` | Minor media, code/docs only, not common in app screenshots | Low-confidence fallback for implementation needs; large/circular forms dominate. |

## Spacing And Density

| Role | Value | Usage | Evidence / rationale |
|---|---|---|---|
| Mobile screen gutter | `16px` logical / about 48px in 3x screenshots | Main content left and right margins | E01, E07, E09 align content close to this inset. |
| Section gap | `32px` | Between content blocks and headings | E04, E06, E09 show substantial but not sparse vertical rhythm. |
| Row vertical gap | `28px` to `32px` | Spending list and settings rows | E09 shows large touch-friendly list rows without cards. |
| Inline control gap | `12px` to `16px` | Button groups, nav item internals, row icon-to-label | E02, E07, E09 show compact but clear inline spacing. |
| Tile padding | `24px` | Promo tile internal content | E10 shows large inset text over expressive color fields. |
| Bottom safe-area reserve | `28px` plus nav content height | Fixed bottom navigation | E07 shows iOS home indicator space under nav labels. |

## Elevation And Depth

| Role | Value | Usage | Evidence / rationale |
|---|---|---|---|
| Flat default | `none` | App canvas, lists, nav, most controls | E01, E07, E09 show very little elevation. |
| Hairline separation | `1px` outline/divider | Bottom nav top rule, manage-card divider, avatar rings | E12 shows border rather than shadow for separation. |
| Product media shadow | Soft, low-opacity shadow | Digital card carousel/media only | S4 shows shadow beneath card media; routine UI avoids it. |
| Overlay action layer | Slightly tinted circular fill | Close button over promo tile, chart highlight | E10 and E13 show local overlays, not global glass effects. |

## Iconography And Imagery

Icons are simple line icons with rounded joins and consistent stroke weight. Use
dark green for active/navigation icons, neutral gray for inactive icons, and
near-black on category pastels. Icon-only actions need accessible names and a
visible focus state.

Imagery is concrete and product-specific: globe/coins on onboarding, textured
3D financial objects in promo tiles, and a realistic Wise/Visa card image in
the cards tab. Do not replace these with generic abstract illustrations,
gradient blobs, or stock-like atmosphere.

The Mobbin footer watermark appears in every screenshot but is source metadata,
not part of the Wise design system.
