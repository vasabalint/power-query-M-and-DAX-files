# Power BI Build & Company-Laptop Deployment Checklist

Use this ~15-minute checklist either on your **personal PC with `mock_2026_months/`** (for confidentiality-safe thesis/TDK screenshots) or on the **company laptop** when applying the final MVM theme and `All_Years` monthly dashboard.

---

## A. Theme & Branding Setup
- [ ] Open Power BI Desktop → **View → Themes → Browse for themes**.
- [ ] Select `powerbi_release/mvm_theme.json`.
- [ ] Confirm no import warnings appear and verify the **MVM Upstream** palette:
  - **Chestnut Brown** `#7A4E2D` (Total Revenue, Gas Sales, Matrix headers)
  - **Energy Yellow** `#F2B705` (GDA Revenue, Price Impact; crisp `#C49000` outline where needed)
  - **Slate Grey** `#64748B` (Financial Income, neutral accents)
  - **Steel Blue** `#246A99` (Gas Volume MCM, Volume Impact)
  - **Energy Green** `#2E7D32` (strictly positive `MoM %` / `YoY %` variance only)
  - **Alert Red** `#C0392B` (strictly negative `MoM %` / `YoY %` variance only)

---

## B. Data & Model Setup
- [ ] **Power Query `FolderPath`:**
  - *Personal PC / Thesis screenshots:* point `All_Years` query to `mock_2026_months` (and `Hydrocarbon_Allocation` to `mock_hydrocarbon_pdfs`).
  - *Company laptop:* point `FolderPath` to the live production folders and click **Refresh**.
- [ ] **Calculated tables:** Create/update `Calendar` from `DAX/Calendar.dax` and `DimRevenueItem` from `DAX/DimRevenueItem.dax`.
- [ ] **Date Table:** Select `Calendar` → **Table tools → Mark as date table → `Date`**.
- [ ] **Sort by column (exact checklist):**
  - [ ] `Calendar[Month]` → Sort by `Calendar[MonthNum]`
  - [ ] `Calendar[YearMonth]` → Sort by `Calendar[YearMonthSort]`
  - [ ] `DimRevenueItem[Category]` → Sort by `DimRevenueItem[CategorySortOrder]`
  - [ ] *(Double-check)* `DimRevenueItem[RevenueItem]` has **NO** Sort by column set!
- [ ] **Model View relationships (all active, `1:*`, single-direction):**
  - [ ] `'Calendar'[Date]` (`1`) → (`*`) `'All_Years'[PeriodDate]`
  - [ ] `'Calendar'[Date]` (`1`) → (`*`) `'Hydrocarbon_Allocation'[PeriodDate]`
  - [ ] `'DimRevenueItem'[RevenueItem]` (`1`) → (`*`) `'All_Years'[RevenueItem]`
- [ ] **Measures:** Add/verify all measures from `DAX/All_Years_Measures.dax` and `DAX/Hydrocarbon_Measures.dax`.
- [ ] **Hide helper columns/measures** (optional cleanup in Report View): right-click `PM Revenue`, `PM Volume (MCM)`, `PM Unit Price`, `PY Revenue`, `CategorySortOrder`, `YearMonthSort` → **Hide in report view**.

---

## C. Building the `All_Years` Monthly Dashboard (5 KPIs + 4 Visuals)

### Top Header & Slicers
- [ ] Page title: **Monthly Revenue & Gas Performance**
- [ ] Add **`Year` slicer** (`Calendar[Year]`, Tile/Button style, single-select recommended)
- [ ] Add **`Month` slicer** (`Calendar[Month]`, Dropdown style, sorted chronologically)

### Row 1 — 5 KPI Cards (`Card (new)` visual)
| # | Callout value | Reference label | Accent bar |
|---|---|---|---|
| 1 | `[Total Revenue]` | `[Revenue MoM %]` (or `[Revenue YoY %]` when All Months selected) | `#7A4E2D` (Brown) |
| 2 | `[Gas Sales Revenue]` | `[Gas Sales Share %]` | `#7A4E2D` (Brown) |
| 3 | `[Total Volume (MCM)]` | `[Gas Avg Price (Rev / MCM)]` | `#246A99` (Steel Blue) |
| 4 | `[GDA Revenue]` | `[GDA Share %]` | `#F2B705` (Energy Yellow) |
| 5 | `[Financial Income]` | `[Financial Income Share %]` | `#64748B` (Slate Grey) |

### Row 2 — Core Gas Performance & MoM Decomposition
- [ ] **Visual 1 — Gas Sales: Monthly Revenue & Volume** (`Line and clustered column chart`)
  - **X-axis:** `Calendar[Month]` *(switch to `YearMonth` if viewing multiple years together)*
  - **Column y-axis:** `[Gas Sales Revenue]` (`#7A4E2D`)
  - **Line y-axis:** `[Total Volume (MCM)]` (`#246A99`)
  - **Sort axis:** `Month` → Ascending
- [ ] **Visual 2 — Gas Sales MoM Drivers: Volume vs. Price** (`Line and clustered column chart`)
  - **X-axis:** `Calendar[Month]`
  - **Column y-axis:** `[Volume Impact (MoM)]` (`#246A99`) and `[Price Impact (MoM)]` (`#F2B705`)
  - **Line y-axis:** `[Revenue MoM Diff]` (dark slate `#1F2937`, dashed)
  - **Filters on this visual:** `DimRevenueItem[Category]` = `Gas Sales`
  - **Sort axis:** `Month` → Ascending

### Row 3 — Non-Gas Independent Scales & Monthly Matrix
- [ ] **Visual 3 — Non-Gas Monthly Trends** *(choose **either** approach)*
  - *Option A (Small Multiples — recommended):* `Clustered column chart` with `X-axis = Calendar[Month]`, `Y-axis = [Total Revenue]`, `Small multiples = DimRevenueItem[Category]`, visual filter excluding `Gas Sales`, and **Format visual → Y-axis → Shared y-axis: Off** (so `GDA` and `Financial Income` each get their own scale!).
  - *Option B (Two stacked mini charts):*
    - Top mini `Clustered column chart`: `X-axis = Calendar[Month]`, `Y-axis = [GDA Revenue]` (`#F2B705`).
    - Bottom mini `Clustered column chart`: `X-axis = Calendar[Month]`, `Y-axis = [Financial Income]` (`#64748B`).
- [ ] **Visual 4 — Monthly Breakdown Table** (`Matrix`)
  - **Rows:** `Calendar[Month]` *(optional drill-down level: `DimRevenueItem[RevenueItem]`)*
  - **Values:** `[Total Revenue]`, `[Revenue MoM %]`, `[Gas Sales Revenue]`, `[Total Volume (MCM)]`, `[Gas Avg Price (Rev / MCM)]`, `[GDA Revenue]`, `[Financial Income]`
  - **Conditional formatting on `[Revenue MoM %]`:** Font color → Rules: `>= 0` → `#2E7D32`, `< 0` → `#C0392B`.
  - **Conditional formatting on `[Total Revenue]`:** subtle Data Bars (`#246A99`, light tint).

---

## D. `Edit Interactions` Setup (Critical for Monthly Dashboards)
- [ ] Select the **`Month` slicer** on the canvas.
- [ ] Go to **Format → Edit interactions**.
- [ ] Set the interaction icons as follows:
  - **All 5 KPI cards:** **Filter** *(shows the selected month's exact value & MoM %)*
  - **Visual 1, Visual 2, Visual 3 (monthly charts):** **Highlight** or **None** *(prevents charts from collapsing to a single bar when 1 month is selected!)*
  - **Visual 4 (Matrix):** **Filter** or **Highlight** (your preference).
- [ ] Click **Edit interactions** again to exit editing mode.

---

## E. Final 5-Point QA Check
- [ ] **1. Chronological months:** Every chart reads `Jan → Feb → Mar ...` (never alphabetical `Apr → Aug ...`).
- [ ] **2. Zero `(Blank)` cards or errors:** Test clicking `2024`, `2025`, `2026`, and a single month; verify no visual shows *"Error fetching data"*.
- [ ] **3. `MoM %` & Decomposition sanity check:** For any non-first month in `Gas Sales`, confirm `Volume Impact (MoM) + Price Impact (MoM) = Gas Sales Revenue MoM Diff`.
- [ ] **4. Unit price sanity check:** Confirm `[Gas Avg Price (Rev / MCM)]` matches `Gas Sales Revenue / Total Volume (MCM)` and is NOT inflated by `GDA` or `Financial Income`.
- [ ] **5. Confidentiality check:** Before taking screenshots for the thesis/TDK, double-check you are using the **synthetic `mock_2026_months/` dataset** (no real company figures or confidential labels visible).
