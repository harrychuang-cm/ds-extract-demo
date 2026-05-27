# Anti-AI Style Rules

Use these project-specific constraints before recommending or implementing UI.

## Do Not Add Unless Evidenced

- Background gradients
- Glow blobs, bokeh orbs, abstract waves
- Glassmorphism
- Generic SaaS hero sections
- Decorative illustration panels
- Outlined card stacks
- Row-as-card treatment
- Extra whitespace beyond observed density
- Extra radius, shadow, blur, or saturation

## Project-Specific Constraints

- Do not turn Wise app screens into landing pages. The references are product
  app screens, not marketing website pages.
- Do not add gradient backgrounds, glow blobs, bokeh, glass panels, abstract
  waves, or decorative orbital graphics. None appear in the supplied app UI.
- Do not make the UI a one-note lime theme. Lime is for primary actions and
  selected action circles; deep green handles active state; maroon/yellow are
  scoped to promo tiles.
- Do not wrap standard rows, spending categories, or settings rows in cards.
  Rows are flat and rely on alignment, icon circles, and spacing.
- Do not add heavy shadows to app chrome. Product card media is the only
  clearly shadowed region.
- Do not replace product-specific imagery with generic SaaS illustrations.
  Use concrete Wise-style product/media assets when imagery is needed.
- Do not use display-scale type inside compact controls, bottom navigation, or
  list rows. Keep display type for onboarding and large promo titles.
- Do not make bottom navigation floating, translucent, or blob-shaped. It is a
  fixed white bar with a thin divider and iOS safe-area reserve.
- Do not invent desktop sidebars, analytics dashboards, or dense table layouts
  from these mobile-only references.
- Do not use outlined primary buttons. Primary actions are filled lime pills;
  inverse platform actions are filled black pills.
- Do not let user-facing text overlap media. Promo tiles can layer media and
  type, but the text remains clearly readable in the screenshots.
- Do not include the Mobbin footer watermark in implementation or design-system
  components.
