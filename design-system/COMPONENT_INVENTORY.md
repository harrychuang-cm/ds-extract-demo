# Component Inventory

Inventory repeated components and UI patterns from the references.

| Component | Seen in | Status | Priority | Required tokens | Missing states | Notes |
|---|---|---|---|---|---|---|
| Action button | S0, S1, S4 | extracted | P0 | `--md-comp-action-button-*` | Hover/focus/disabled/loading inferred; only default pressed-like visual available in screenshots | Covers lime primary pills and black inverse platform actions. |
| Icon action | S1, S2, S3, S4 | extracted | P0 | `--md-comp-icon-action-*` | Hover/focus/disabled inferred | Circular controls for back, visibility, close, arrow, settings-adjacent actions, and card actions. |
| Bottom navigation | S1, S2, S4 | extracted | P0 | `--md-comp-bottom-navigation-*` | Hover/focus inferred; active and inactive observed | Core mobile shell component with four items and safe-area reserve. |
| Top app bar | S1, S2, S3, S4 | extracted | P0 | `--md-comp-top-app-bar-*`, icon-action, action-button tokens | Scroll/collapse behavior not visible | Flexible composition rather than a single rigid bar. |
| Promo tile | S1, S2 | extracted | P1 | `--md-comp-promo-tile-*`, icon-action tokens | Loading/pressed/focus for overlay actions inferred | Covers maroon interest tile and yellow "Do more" rail tiles. |
| Data list row | S3 | extracted | P1 | `--md-comp-data-row-*` | Hover/focus/selected inferred for interactive variants | Spending category rows with icon circle, marker, label, amount, percent. |
| Product card media | S4 | extracted | P1 | `--md-comp-product-card-*` | Carousel state and loading not visible | Digital card visual and label treatment; tokens cover media radius/shadow and label. |
| Avatar / contact identity | S1, S2 | planned | P2 | Top app bar avatar tokens; likely future `contact-avatar` tokens | Presence, initials overflow, image avatar, badge placement variants | Observed as profile initials circle and contact initials with Wise badge. |
| Exchange update row | S2 | planned | P2 | Icon action, outline, row text tokens | Notification state, enabled/disabled state | A flat navigational row with circular icon, label, chevron. |
| Transfer calculator preview | S1 | planned | P2 | Surface-muted, data stroke, chart marker tokens | Full calculator form states not visible | Only lower preview is visible; needs more reference for complete component. |
| Month selector | S3 | planned | P2 | Circle, active, outline, muted text tokens | Horizontal scroll and disabled months not visible | Month chips use circular markers over labels. |
| Contact rail | S2 | planned | P3 | Avatar/contact identity tokens | Empty state, multiple contacts, overflow not visible | Single contact visible, insufficient for full rail spec. |
| Onboarding hero artwork | S0 | out-of-scope | P3 | Display type, primary action, inverse action tokens | Multiple onboarding steps not visible | Product artwork is reference imagery; not tokenized as a reusable UI component in this pass. |

Status values: `extracted`, `planned`, `blocked`, `out-of-scope`.
