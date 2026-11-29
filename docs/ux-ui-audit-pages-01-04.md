# UX/UI, Consistency & Accessibility Audit — Analytical Pages 01–04

**Scope:** `01_MarketOverview`, `02_PerformanceLab`, `03_ValueIntelligence`, `04_VehicleExplorer` (`00_Home` intentionally excluded per project constraints).  
**Design System Preserved:** Light Enterprise (`#F8FAFC` canvas, `#FFFFFF` Bento cards, `#0F172A` Slate-900 ink, `#E2E8F0` borders, `#CBD5E1` soft elevation, and the 8-color `Automotive Intelligence Modern Enterprise` palette).

---

## 1. Cross-Page Systemic Findings (Affecting All 4 Analytical Pages)

| ID | Category | Severity | Affected Visuals | Root Cause & Observed Impact | Resolution Strategy |
|---|---|---|---|---|---|
| **SYS-01** | **UI / Layout Collision** | Critical | All 16 `cardVisual` KPIs | `objects.label[0].properties.position` used invalid PascalCase `'BelowValue'` instead of Fluent2 camelCase `'belowValue'`, falling back to `'aboveValue'`. Combined with stacked vertical padding (`visualContainerObjects.padding` `14D/10D` + `objects.padding` `16L/14L` inside `116px` height) and active `borderCustom`, the `11pt` label physically overlapped the `28pt` callout value in Power BI Desktop. | Fix enum to `'belowValue'`, set `visualContainerObjects.padding` to `2D/2D/4D/4D`, use `paddingIndividual: true` (`10L/10L/16L/16L`), `layout` `0L` cell padding, `verticalSpacing: 6L`, and `borderCustom.show: false` — yielding `88px` of clean vertical content height with zero text collision. |
| **SYS-02** | **UX / Information Hierarchy** | High | All 16 `cardVisual` KPIs | Every KPI stored benchmark context (IQR, hedonic threshold, target share) in `visualContainerObjects.subTitle` while setting `title.show: false`, causing Power BI Desktop to hide all 16 benchmark subtitles completely. | Embed concise unit/benchmark context directly into each KPI's visible `label.text` (single-line `<= 38` chars) and disable hidden `subTitle` overhead. |
| **SYS-03** | **UX / Navigation Friction** | Critical | All 4 `pageNavigator` bars | Inside `(1390, 20, 494, 48)` with 5 visible pages, `fontSize: 10.5D`, `cellPadding: 6L`, and inherited Fluent2 `leftMargin: 12` / `rightMargin: 12` left `<70px` per button, truncating every tab to `01_Mark...`, `02_Perf...`, `03_Valu...`, `04_Vehi...`. | Set `visualContainerObjects.padding` to `0D`, reduce `layout.cellPadding` to `3L`, override `text` horizontal margins to `3D` (`default`, `hover`, `selected`), refine `fontSize` to `7.5D` (`Segoe UI Semibold`/`Bold`), and add crisp `#0F172A` hover feedback and `#2563EB` active accent outline. |
| **SYS-04** | **Accessibility (WCAG 2.1)** | High | All 60 visuals (`0/60` `altText`) | `visualContainerObjects.general[0].properties.altText` was absent on 100% of visuals across Pages 01–04, leaving screen readers without semantic descriptions. | Author descriptive, metric-aware `altText` across all 60 visual containers (15 per page). |
| **SYS-05** | **Accessibility / Keyboard Flow** | High | All 4 pages (`tabOrder`) | Duplicate `tabOrder` values (`1000`, `3000`, `4000` shared across header, slicers, and KPIs) and `pageNavigator` placed last (`13000`) broke deterministic keyboard `Tab` navigation. | Assign strictly unique, monotonically increasing `tabOrder` per page following visual reading order: Header (`1000`) -> Page Navigator (`2000`) -> Slicers 1–4 (`3100–3400`) -> KPIs 1–4 (`4100–4400`) -> Left Matrix (`5000`) -> Center Gauge (`6000`) -> Center Bar (`6500`) -> Center Scatter (`7000`) -> Right Leaderboard (`8000`). |
| **SYS-06** | **UX / Filter Usability & Feedback** | Medium | All 16 `slicer` dropdowns + 4 Headers | Slicer strip right edge ended at `x=943` (`5px` short of Bento Column 2's `948px` edge), lacked container padding (`pad=None`), lacked search (`selfFilterEnabled: true`) on high-cardinality slicers (`Brand / Make` 91 OEMs, `Vehicle Model` 1,214 models), and lacked cross-filter / reset cues in the header. | Align Slicer 4 width to `240px` (`right=948px`), add `4D/10D` slicer padding, style `8.5D` `#334155` headers and `9D` `#0F172A` dropdown items, enable `selfFilterEnabled: true` on high-cardinality slicers, preserve `visualHeader: true` for one-click "Clear selections", and add module badge + filter/cross-highlight guidance in each page header. |
| **SYS-07** | **UI / Chart Label Clipping** | Medium | All 4 `clusteredBarChart` visuals | Outside-end bar data labels (e.g., `55.2` on `04_VehicleExplorer`) clipped at the right plot boundary because `labelOverflow` and right-side breathing room were not explicitly configured. | Configure `labelPosition: 'OutsideEnd'`, `labelOverflow: false` with generous plot breathing room and crisp `8.5D` `#0F172A` labels so values never clip at container edges. |
| **SYS-08** | **UI / Palette Consistency** | Medium | Gauges, Bars, KPI Accents, Scatter Series | Off-theme hex tokens (`#0D9488`, `#D97706`) appeared across Pages 01–04 instead of the registered theme's 8 enterprise data colors (`#2563EB`, `#10B981`, `#F59E0B`, `#F43F5E`, `#8B5CF6`, `#06B6D4`, `#475569`, `#0F172A`). | Harmonize all visual accents, gauges, bars, and series onto the official registered theme tokens while giving each analytical module a cohesive semantic accent. |

---

## 2. Page-Specific Audit Findings

### Page 01 — `01_MarketOverview` (`3f7688a2cc2e12e049b0`)
1. **Legacy Container Divergence:** KPI cards lacked `visualContainerObjects.padding` (`pad=None`), unlike Pages 02–04.
2. **Table Typography Mismatch (`23f0ba32400217a4ec46`):** Used `9.5D` `'Segoe UI Bold'` column headers and `9.5D` cell values (vs. `8.5D` `'Segoe UI Semibold'` on Pages 02–04), increasing column truncation risk inside the `444px` right flanker.
3. **Matrix Row Readability (`3112cd91aa0cb63e3349`):** Lacked subtle alternating row background contrast and clear empty-cell / filter-interaction subtitle cues.
4. **Scatter Subtitle Clarity (`a393c997415e16d9a466`):** Hardcoded `"across 1,196 models"` without communicating the `<= $200K` core-market outlier cap (`Filter_Scatter_Price_Under_200k`) or bubble hover tooltips (`Value Score`, `0-100 km/h`).

### Page 02 — `02_PerformanceLab` (`deb9f8692d454328e800`)
1. **KPI Overlap & Missing Units:** `perf_kpi_speed` (`Mean Top Speed`), `perf_kpi_accel` (`Mean 0-100 km/h Sprint`), and `perf_kpi_torque` (`Mean Peak Torque`) suffered label/value overlap and hid unit/benchmark directionality (`Lower = Faster` on 0–100 sprint).
2. **Off-Palette Teal/Amber Tokens:** Used `#0D9488` and `#D97706` instead of theme `#06B6D4` / `#2563EB` / `#F59E0B`.
3. **Leaderboard & Scatter Feedback:** `perf_table_leaders` (7 columns in `444px`) needed tighter `3D` row/cell rhythm and clearer header labels so all 7 telemetry metrics (`Brand`, `Model`, `Fuel`, `HP`, `Vmax`, `0-100`, `Index`) remain legible without horizontal scrolling.

### Page 03 — `03_ValueIntelligence` (`c033c6b7a0e103746573`)
1. **Extreme Hypercar Scale Compression in `val_scatter_hedonic`:** Plotting unfiltered `Average Price` vs. `Hedonic Fair Price` included `$5M–$18M` hypercars, compressing >95% of mainstream/luxury vehicles (`$15K–$250K`) into the bottom-left corner of the scatter plot. Adding a `Price_Avg_USD <= 250000` visual-level outlier cap (mirroring Page 01's scatter pattern while keeping KPIs, Matrix, and Leaderboard unfiltered) restores clear quadrant separation.
2. **Arbitrage Callout Clarity:** Subtitle and axis titles on `val_scatter_hedonic` and `val_table_leaders` did not explicitly explain how to read hedonic arbitrage (`Below Fair-Price Diagonal = Underpriced Gem`).

### Page 04 — `04_VehicleExplorer` (`d044c6b7a0e103746574`)
1. **High-Cardinality Vehicle Picker Friction (`exp_slicer_vehicle`):** Selecting a single model from `1,214` vehicles in a `205px` dropdown without search (`selfFilterEnabled: true`) created major user friction.
2. **KPI Overlap Confirmed in Production Screenshot:** `exp_kpi_ev_density`, `exp_kpi_electrified`, and `exp_kpi_quality` visibly collided in Power BI Desktop (`media_1795381889916_a9bfea3c.jpg`), and `exp_kpi_specific_output` / `exp_kpi_ev_density` needed clear `ICE Only` vs. `BEV Only` scope cues so users understand why selecting an EV shows `(Blank)` for `HP/L` (and vice versa for `HP/kWh`).
3. **Bar Label Clipping (`exp_bar_powertrain`):** Right-most data labels (`Electric`, `Hybrid` `55.2`) clipped against the right card edge in Power BI Desktop.
