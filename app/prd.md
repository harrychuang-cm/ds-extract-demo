# Screen Component Inventory (from collage)

> **Important context:** This inventory was extracted from a user-made collage — a rough sketch to communicate *which components are needed*, not a precise layout specification. Clip positions, gaps, and spacing in the collage are approximate and should **not** be used to infer exact padding, margins, or pixel measurements. Use your design system tokens for all spacing and layout decisions.

## Component inventory

| # | Component | Composition | Screen region | Variants | States | Type | Semantic colors |
|---|-----------|-------------|---------------|----------|--------|------|-----------------|
| 1 | `TopAppBar` | A horizontal bar containing a hamburger menu icon on the left, a segmented control in the center, and two action icons on the right. | header | single | default | Standard (MD3) | — |
| 2 | `BottomNavigationBar` | A horizontal bar at the bottom of the screen containing a row of icon-only navigation items. One item can be highlighted with a small indicator dot. | navigation | single | default, active | Standard (MD3) | `info` |
| 3 | `SegmentedControl` | A horizontal group of selectable text labels, where one label is highlighted as active. | body | two-segments, three-segments | default, active | Standard (MD3) | — |
| 4 | `ActionGridItem` | A vertical stack of an icon and a text label. | body | single | default | Custom | — |
| 5 | `SectionHeader` | A horizontal row containing a main text title, an optional info icon, and an optional right arrow icon. | body | with-info-icon, with-right-arrow-icon, without-icons | default | Custom | — |
| 6 | `DonutChart` | A circular chart with a central text label, divided into colored segments, each connected by a line to an external percentage and size label. | body | single | default, loading | Custom | `success` |
| 7 | `ChartLegendItem` | A horizontal row containing a small colored square, a text label, and a numeric value. | body | single | default | Custom | — |
| 8 | `BarChart` | A chart displaying multiple vertical bars grouped by category, with a Y-axis showing numeric values and an X-axis showing category labels. | body | grouped-bars | default, loading | Custom | — |

## Semantic state colors detected

Map these to the token chain — **never hardcode hex**:

| Component | State | Element | Observed hue | Token chain |
|-----------|-------|---------|--------------|-------------|
| `BottomNavigationBar` | `info` | indicator dot | yellow | `--comp-bottomnavigationbar-info-color` → `--sys-color-info` |
| `DonutChart` | `success` | percentage text | green | `--comp-donutchart-success-color` → `--sys-color-success` |


---

## Step 1 — Component Reuse Gate (no implementation yet)

Treat every component name in the inventory as a **hypothesis**, not a required filename. The collage may label a generic component narrowly (for example `DateTab`, `CoinRow`, `ActionCard`) even when the project already has `Tab`, `SegmentedControl`, `ListRow`, `AssetRow`, or `Card`.

### 1a. Query Storybook MCP first
If Storybook MCP is connected, use it before source edits:
- `list-all-documentation` to list documented components and docs entries.
- `get-documentation` for candidates that match by function, anatomy, variants, or states.
- `get-documentation-for-story` when the top-level docs do not show enough usage.
- `get-storybook-story-instructions` before creating or updating stories.

Search by **behavior and anatomy**, not just exact name:
- selection control: Tab, Tabs, SegmentedControl, FilterTabs, ChipGroup
- row/list item: ListRow, AssetRow, TransactionRow, SettingRow
- card/surface block: Card, MetricCard, BalanceCard, SummaryCard
- navigation: BottomNav, TopBar, NavItem
- form control: Input, Select, Dropdown, Toggle, Checkbox

### 1b. Search existing source/stories

```bash
find src/components -name '*.tsx' | grep -v '\.stories\.' | sort
find src/components -name '*.stories.tsx' | sort
```

For each component above, report:
- ✅ **Reuse** — existing component path/story + why it matches the requested purpose/anatomy
- 🛠️ **Extend** — existing component path/story + what variant/state/prop/story is missing
- ❌ **New** — no existing candidate is close enough; explain why

---

## Step 2 — Similarity scoring before creating anything

Before marking any component ❌ New, score likely candidates:

| Requested block | Candidate | Evidence source | Intent match 0-3 | Anatomy match 0-3 | Props/variants match 0-2 | States match 0-1 | Token/story coverage 0-1 | Total /10 | Decision |
|-----------------|-----------|-----------------|------------------|-------------------|--------------------------|------------------|--------------------------|-----------|----------|

Decision rules:
- **8-10**: reuse existing component. Do not create a new component.
- **6-7**: extend or wrap existing component. Add missing props/stories there.
- **0-5**: create a new component only after documenting why candidates fail.

Examples:
- `DateTab` with selectable date labels should usually reuse `Tab`, `Tabs`, `SegmentedControl`, or `ChipGroup`.
- `PortfolioCoinRow` should usually reuse or extend `AssetRow`, `ListRow`, or `TransactionRow`.
- `QuickActionCard` may be a `Card` variant with icon/title/action slots, not a brand-new surface primitive.

---

## Step 3 — Ask before implementing each genuinely missing component

For every ❌ New component, ask **one at a time** before writing any code:

> **Standard component** (MD3 base):
> "`[ComponentName]` matches a standard MD3 component. Do you want me to implement it from the CLAUDE.md spec, or reuse an existing version?"

> **Custom / domain-specific component**:
> "`[ComponentName]` is a custom component: [composition description]. It needs **[variants]** variants and **[states]** states. Shall I build it?"

**Wait for a response before implementing each one.**

---

## Step 4 — Implementation rules (apply to every component)

- All visual values via the token system — **never** hardcode hex, px, or rgba() in component TSX/CSS:
  - Colors: `var(--comp-*)` → `var(--sys-*)` → `var(--ref-*)` (ref → sys → comp)
  - Shape/radius: `var(--comp-<name>-shape)` → `var(--sys-shape-*)`
  - Spacing: `var(--comp-<name>-padding)` / gap → `var(--sys-spacing-*)`
  - Elevation/shadow: `var(--comp-<name>-shadow)` → `var(--sys-elevation-*)`
  - **Semantic state colors** (see table above): use comp-level tokens that resolve to `var(--sys-color-error)`, `var(--sys-color-success)`, `var(--sys-color-warning)`, `var(--sys-color-info)` — never hardcode the observed hue
- Numeric values: `font-variant-numeric: tabular-nums` on all prices, quantities, %
- Create `src/components/[Name].tsx` + `src/components/[Name].stories.tsx`
- Stories: `tags: ['autodocs']`, cover **Default**, **AllVariants**, **AllStates** (+ **ExampleWithData** if data-driven)
- Verify in `npx storybook dev` before marking done — **no component is done until its story passes**

---

## Step 5 — Assemble the screen (only after all components are approved and built)

Create `src/screens/[ScreenName]Screen.tsx` that:
- **Only imports** from `src/components/` — zero inline design-system markup
- Composes the components from the inventory above in logical screen order: `TopAppBar` → `SegmentedControl` → `ActionGridItem` → `SectionHeader` → `DonutChart` → `ChartLegendItem` → `BarChart` → `BottomNavigationBar`
- Uses `var(--sys-spacing-*)` tokens for section gaps and screen-level padding — **do not copy spacing from the collage**; the collage clip positions are approximate
- Layout and spacing must follow the design system spec (CLAUDE.md), not the collage pixel arrangement
- No hardcoded hex colors or raw px values

After assembly, run `/compare` (if using Claude Code) or paste a screenshot alongside the reference for a visual review.
