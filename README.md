# Cars Intelligence 2025

An executive **Automotive Market, Performance & Valuation Intelligence** suite built on the [Cars Datasets (2025)](https://www.kaggle.com/datasets/abdulmalik1518/cars-datasets-2025) catalog.

**Stack:** Power BI (PBIP + TMDL) · DAX · Power Query (M) · HTML/CSS · MCP · GitHub Actions CI

<p align="center">
  <img src="docs/assets/html-portal-preview.png" alt="Cars Intelligence 2025 — Interactive Light Editorial Web Portal" width="640" />
</p>

## Objective

Transform raw automotive catalog records into an interactive **Automotive Market & Performance Intelligence** platform—designed not as a static brochure, but as a decision-support tool to evaluate MSRP positioning, powertrain performance, electrification mix, and hedonic fair-price arbitrage across every model in the market.

## Project Status

🟢 **Checkpoints 1–10 Complete — Production-Ready Portfolio Release** (Unified Light Enterprise `#F8FAFC` design system across `00_Home`, 4 Full HD `1920×1080` analytical pages, companion web portal `html/index.html`, MCP/TMDL validator + GitHub Actions CI, and full WCAG accessibility audit)

| Checkpoint | Deliverable | Status |
|---|---|---|
| 1 | Repository architecture, PBIP structure & initial staging | ✅ |
| 2 | Power Query cleaning & normalization (Price, HP, 0–100, Seats, Fuel, CC/Battery) | ✅ |
| 3 | Star-schema dimensional model (`DimCompany`, `DimFuel`, `DimEngine`, `DimPriceSegment` → `FactVehicle`) | ✅ |
| 4 | Data quality auditing (`qa_Cars_Audit`, natural-key collision & duplicate resolution) | ✅ |
| 5 | Composite percentile scoring (`Performance Index`, `Value Index`, `Market Position`) & hedonic pricing | ✅ |
| 6 | Unified Light Enterprise design system across 5 Power BI pages (`00_Home` + `01_MarketOverview` through `04_VehicleExplorer` in `1920×1080` Bento Grid) | ✅ |
| 7 | Automated PBIR schema & UX/UI verification (`scripts/verify_report.py`, 55 checks) + 5-tier E2E test suite (`tests/`, 327 tests) | ✅ |
| 8 | Companion Web Portal ([`html/index.html`](html/index.html)) in **Light Editorial (`#F8FAFC` / `#FFFFFF`)** with Light/Dark toggle, verified catalog snapshot, filterable showroom & PBIP inspector | ✅ |
| 9 | Reproducible MCP model validator (`scripts/validate_model_mcp.py`) & GitHub Actions CI ([`.github/workflows/pbip-validate.yml`](.github/workflows/pbip-validate.yml)) | ✅ |
| 10 | Performance audit, UX/UI & accessibility polish (`altText`, `tabOrder`, anti-overlap KPIs, searchable slicers), screenshots & portfolio documentation | ✅ |

## Data Architecture

**Single-source ingestion pipeline.** Every semantic table (`FactVehicle`, `DimCompany`, `DimFuel`, `DimEngine`, and `qa_*` audit tables) references a single staging query, `stg_Cars_Raw`, parameterized via `pDataFolder` with zero redundant CSV scans:

```
stg_Cars_Raw (single CSV read + normalization via pDataFolder parameter)
      │
      ├── FactVehicle   (fact grain: 1 row per unique audited vehicle)
      ├── DimCompany    (32 deduplicated OEM manufacturers)
      ├── DimFuel       (standardized propulsion groups)
      ├── DimEngine     (normalized engine & battery configurations)
      └── qa_*          (data quality & duplicate audit tables)
```

**Semantic Model:** Star schema with active `1:*` single-direction relationships (`valueFilterBehavior: independent`) stored in plain-text **PBIP + TMDL** format for clean Git diffs and automated CI validation.

### Local Setup & Reproduction

1. Clone the repository and place the source dataset at `data/raw/Cars Datasets 2025.csv`.
2. Open `powerbi/CarsIntelligence.pbip` in Power BI Desktop.
3. Under **Transform data → Manage parameters**, point `pDataFolder` to your local `data/raw` folder.
4. Click **Refresh** to load all tables.

## DAX Semantic Layer

All **71 measures** are centralized in a dedicated **`_Measures`** table organized by `displayFolder`:

- **`_CORE`** — Catalog counts (`Vehicle Count`, `Company Count`).
- **`_PRICE` / `_PERFORMANCE`** — Descriptive statistics (Mean, Median, Min, Max) for MSRP, horsepower, top speed, 0–100 km/h sprint, and torque.
- **`_PROFILE`** — Interquartile P25/P75 dispersion benchmarks.
- **`_DATA_QUALITY`** — Completeness rate, quality issue flags, and natural-key collision checks.
- **`_SCORES` & Hedonic Engine** — Dynamic `ALLSELECTED` percentile indices (`Score HP`, `Score Speed`, `Score Acceleration`, `Score Torque`, `Performance Index`, `Score Price (inverted)`, `Value Index`) plus log-linear `Hedonic Fair Price`, `Hedonic Price Gap %`, and `Underpriced Gems Count`.

**Calculated `(Static)` Columns on `FactVehicle`:** Parallel row-context score columns evaluated over `ALL(FactVehicle)` power native Top N leaderboard subqueries and categorical slicing while dynamic measures respond to interactive filter context (documented in [`docs/dax-gotchas.md`](docs/dax-gotchas.md)).

## Data Quality Findings

Auditing `Vehicle_NaturalKey` uncovered 9 apparent collisions caused by two distinct patterns:

1. **Insufficient composite key:** `Company|Car_Name|Engine_Raw` failed to separate distinct trim/powertrain variants; expanding the natural key across all 11 raw attributes preserved legitimate trims.
2. **True ingestion duplicates:** 4 rows were byte-identical across all attributes except row index and were removed cleanly.

**Result:** **1,218 raw rows → 1,214 unique audited vehicles** with **0 natural-key collisions**.

## Report Pages & Companion Web Portal

- **Companion Web Portal:** [`html/index.html`](html/index.html) — Light Editorial (`#F8FAFC` / `#FFFFFF`) interactive showcase with Light/Dark theme switch, verified `DimPriceSegment` / `DimFuel` distributions, filterable 2025 vehicle showroom, and interactive PBIP page inspector.
- **`00_Home`** (`a001c6b7a0e103746570`) — Clean English executive launchpad (`12` native visuals on a `36px` rhythmic grid) featuring 4 global KPIs, 4 elevated `actionButton` module cards (`PageNavigation`), non-truncated pill navigation, and architecture guide footer.
- **`01_MarketOverview`** (`3f7688a2cc2e12e049b0`) — Catalog composition, median MSRP (`$42,795`), electrification share, segment horsepower bars, core-market positioning scatter (`<= $200K`), and Top 10 Best-Value leaders.
- **`02_PerformanceLab`** (`deb9f8692d454328e800`) — Powertrain dynamics, `HP`, `Top Speed`, `0–100 km/h`, and `Torque` KPIs, sprint segment benchmarks, bubble dynamics matrix, and Top 10 track leaderboard.
- **`03_ValueIntelligence`** (`c033c6b7a0e103746573`) — `Value Index`, `HP per $10K USD`, `Cost per HP`, hedonic fair-price arbitrage matrix (`<= $250K` core zoom), and **459** underpriced market gems (`<= -15%` vs. fair value).
- **`04_VehicleExplorer`** (`d044c6b7a0e103746574`) — Searchable `1,214`-model & `91`-brand explorer, `Specific Output (HP/L)` & `EV Power Density (HP/kWh)`, multi-score quadrant, and master vehicle specification dossier.

## Technical Documentation

- [`docs/design-system-premium.md`](docs/design-system-premium.md) — Color tokens, typography scale, Full HD `1920×1080` Bento Grid geometry, and `_QA_DAX_Profiling` conventions.
- [`docs/ux-ui-audit-pages-01-04.md`](docs/ux-ui-audit-pages-01-04.md) — UX/UI, cross-page consistency, KPI anti-collision, navigation anti-truncation, and WCAG accessibility (`altText` + `tabOrder`) audit and implementation log.
- [`docs/dax-gotchas.md`](docs/dax-gotchas.md) — Production DAX lessons learned (`BLANK()` propagation, Top N subquery constraints, `RANKX` ties, and measure-vs-column patterns).
- [`docs/mcp-validation-workflow.md`](docs/mcp-validation-workflow.md) — Reproducible validation with `powerbi-modeling-mcp` and headless CI checks.
- [`docs/performance-and-portfolio.md`](docs/performance-and-portfolio.md) — VertiPaq & PBIR visual budget audit (`<= 20` visuals/page) and executive portfolio brief.
- [`.github/workflows/pbip-validate.yml`](.github/workflows/pbip-validate.yml) — Automated GitHub Actions workflow running PBIR, MCP/TMDL, and E2E suites on every `push` and `pull_request`.

## Automated Verification & Test Suites

```bash
python scripts/verify_report.py      # 55 checks: PBIR schema, UTF-8 no-BOM, DAX bindings & zero collisions
python scripts/validate_model_mcp.py # 11 checks: TMDL star schema, single-source M staging, 71 DAX measures & visual budget
python tests/run_e2e_tests.py        # 5-tier E2E test suite (314 tests)
python -m pytest tests/ -q           # Full pytest suite including adversarial mutation harness (327 tests)
```

## Portfolio Preview

| Analytical Modules & BI Architecture | Featured 2025 Production Showroom |
|---|---|
| <img src="docs/assets/html-modules-preview.png" alt="4 Analytical BI Modules and Architecture" width="420" /> | <img src="docs/assets/html-gallery-preview.png" alt="Featured 2025 Production Models" width="420" /> |
