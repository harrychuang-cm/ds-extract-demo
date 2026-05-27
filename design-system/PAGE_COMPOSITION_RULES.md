# Page Composition Rules

Document how pages should be assembled from foundations and components.

## Viewport And App Shell

- Evidence is mobile-only. Treat the primary target as an iOS-sized mobile app
  viewport around 393px logical width.
- Screens use a white app canvas, native status-bar space, content region, and
  fixed bottom navigation when inside the authenticated app.
- Keep content above the bottom navigation clear of the fixed region and safe
  area.
- The Mobbin footer watermark in the reference images is not part of the
  product app shell.

## Layout Rhythm

- Use `--md-sys-spacing-screen-gutter` for primary horizontal content insets.
- Use section gaps rather than card wrappers to separate major content blocks.
- Large headings sit close to their content but with enough breathing room to
  scan vertically.
- Operational screens stay dense: do not inflate gaps to create a marketing
  feel.

## Section Rules

- Use unframed sections for normal app content such as spending lists,
  contacts, settings, and card management rows.
- Use expressive rounded surfaces only for promo or media-heavy sections.
- Place page titles as content headings on tab roots, e.g. "Cards"; use centered
  top titles for detail pages, e.g. "Spending".

## Lists And Rows

- Data/list rows remain flat on the page canvas.
- Use large leading circular icons for category rows and identity rows.
- Right-align money amounts and percentages.
- Use hairline dividers only when the reference shows a separation line or when
  a settings/detail row needs separation.

## Cards And Surfaces

- Promo tiles use large rounded rectangles, saturated fills, and real product
  imagery.
- Product card media may use subtle shadow; routine surfaces and rows should
  not.
- Calculator/chart preview surfaces can use muted gray-green fills.
- Avoid nested cards and row-as-card treatment.

## Navigation Regions

- Bottom navigation is fixed, four-up, white, and separated by a thin top
  divider.
- Active destination uses dark green icon and bold label; inactive destinations
  use gray.
- Top app bars are composed from slots: avatar/back, centered title, pill
  action, icon action. Do not force a single layout across all screens.

## Responsive Behavior

- With only mobile evidence, do not invent a desktop dashboard or sidebar.
- For wider web containers, center a mobile shell or scale by preserving mobile
  spacing ratios and component dimensions.
- Horizontal rails should keep partial next-item reveal on mobile. On wider
  containers, they may show more items, but item anatomy and spacing remain
  unchanged.

## Composition Patterns

| Pattern | Evidence | Layout rule | Components | Tokens |
|---|---|---|---|---|
| Onboarding/auth splash | S0, E02, E04, E14 | Use a large white canvas, product artwork, huge display headline, paired primary buttons, and inverse platform action. | Action Button | Display type, primary, inverse, screen gutter, full radius |
| Home feed top | S1, E08, E10, E13 | Compose top controls, section heading, large promo tile, then calculator preview. | Top App Bar, Promo Tile, Icon Action, Bottom Navigation | Primary, active, surface-emphasis, surface-muted |
| Home feed lower | S2, E11, E15 | Flat update row, contact identity, then horizontal promo rail with partial next tile. | Icon Action, Promo Tile, Bottom Navigation | Outline, highlight, identity sizes, rail spacing |
| Spending detail | S3, E08, E09 | Detail top bar, month selector, summary metrics, flat data rows. | Top App Bar, Icon Action, Data List Row | Active, data colors, number type, list gaps |
| Cards tab | S4, E02, E06, E07, E11, E14 | Large content title, order-card pill, product card carousel, circular action trio, inverse wallet button, flat manage row. | Action Button, Icon Action, Product Card Media, Bottom Navigation | Primary, inverse, product media shadow, bottom-nav tokens |
