# Power BI ETL & DAX Release Pack (Analytics)

Automated Power Query M pipelines, standardized Star Schema DAX scripts, and an MVM Upstream-branded Power BI Desktop JSON theme for monthly revenue analytics (`All_Years`) and PDF-based hydrocarbon account reporting (`Hydrocarbon`).

---

## Star Schema Architecture

Both fact tables share the conformed `Calendar` date dimension (`1:*`, single-direction filtering). Direct fact-to-fact relationships are intentionally avoided to prevent ambiguous many-to-many aggregations.

```mermaid
erDiagram
    Calendar ||--o{ All_Years : "Date -> PeriodDate (1:*)"
    Calendar ||--o{ Hydrocarbon : "Date -> PeriodDate (1:*)"
    DimRevenueItem ||--o{ All_Years : "RevenueItem -> RevenueItem (1:*)"

    Calendar {
        date Date PK
        int Year
        int MonthNum
        text Month
        text Quarter
        text YearMonth
    }

    DimRevenueItem {
        text RevenueItem PK
        text Category
        int SortOrder
    }

    All_Years {
        text SourceFile
        date PeriodDate FK
        text RevenueItem FK
        decimal Revenue
        decimal VolumeMCM
    }

    Hydrocarbon {
        text Asset
        date PeriodDate FK
        decimal Opening_Entitlement
        decimal Period_Entitlement
        decimal Vessel_Loadings
        decimal Closing_Entitlement
        decimal Fuel_Redelivery
        decimal Traceable_Gain
        decimal Traceable_Loss
        int VersionNum
        text SourceFile
    }
```

---

## Repository / Release Inventory

| File | Purpose |
|---|---|
| `mvm_theme.json` | Power BI Desktop JSON theme with MVM Upstream palette (`#7A4E2D` Chestnut Brown, `#F2B705` Energy Yellow, `#64748B` Slate Grey, `#246A99` Steel Blue; `#2E7D32`/`#C0392B` strictly for `+/-` variance), card, matrix, slicer, and combo chart defaults. |
| `Calendar.dax` | Conformed date dimension spanning both `'All_Years'` and `'Hydrocarbon'`, with `MonthNum` chronological sort column. |
| `DimRevenueItem.dax` | Simplified 3-category dimension (`Gas Sales`, `GDA`, `Financial Income`) with typo-tolerant matching (`Interest` / `Intrest` / `Financial`) and `SortOrder` sort key. |
| `All_Years_Measures.dax` | Unified measures matching the live Power BI model (`Total Revenue`, `Gas Sales Revenue`, `Revenue GDA`, `Financial Income`, `Gas Sales Avg Price (Rev / MCM)`, `Revenue Rank`, YTD/MoM/YoY, and MoM Volume vs. Price Impact). |
| `Hydrocarbon_Measures.dax` | Hydrocarbon accounting measures in `bbl` matching the live `'Hydrocarbon'` table (`Total Entitlement (bbl)`, `Total Loadings (bbl)`, `Net Balance(bbl)`, `Lifting Coverage %`, `YTD` measures, `Cumulative Net Balance (bbl)`, and `SD1`/`SD2` splits & shares). |
| `PowerBI_Build_Checklist.md` | Step-by-step setup and QA checklist for both mock-data thesis screenshots and company-laptop deployment. |
| `Power Query M/BigFolder` *(upstream)* | Recursive multi-year Excel ETL with dynamic header detection, Hungarian/English month parsing, and cell error cleanup. |
| `Power Query M/PDF` *(upstream)* | Automated PDF ETL for `SD1`/`SD2` `HA Hydrocarbon Allocation Report` files with numeric version deduplication (`Major * 1000 + Minor`). |

---

## Quick Setup in Power BI Desktop

1. **Import Theme:** **View → Themes → Browse for themes** → select `mvm_theme.json`.
2. **Load Data Queries:** Point `FolderPath` in your Power Query M scripts to your monthly Excel folder (`All_Years`) and PDF folder (`Hydrocarbon`).
3. **Add Calculated Tables:** Create `Calendar` from `Calendar.dax` and `DimRevenueItem` from `DimRevenueItem.dax`.
4. **Mark Date Table & Sort Columns:**
   - Mark `Calendar` as a Date Table on `Calendar[Date]`.
   - `Calendar[Month]` → Sort by `MonthNum`.
   - `DimRevenueItem[Category]` → Sort by `SortOrder` (**never** sort `RevenueItem` by `SortOrder`).
5. **Verify Relationships:** Confirm all three `1:*` single-direction relationships match the diagram above.
6. **Add Measures:** Paste the measures from `All_Years_Measures.dax` and `Hydrocarbon_Measures.dax`.
7. **Configure Visuals & Interactions:** Follow `PowerBI_Build_Checklist.md` for independent Y-axis Small Multiples and `Month` slicer **Edit Interactions**.

---

## MVM Upstream Color Palette Reference

| Role | Name | HEX |
|---|---|---|
| Primary / Gas Sales / Total Revenue | Chestnut Brown | `#7A4E2D` |
| GDA / Price Impact / Neutral | Energy Yellow | `#F2B705` |
| Financial Income / Neutral Accent | Slate Grey | `#64748B` |
| Gas Volume / Volume Impact | Steel Blue | `#246A99` |
| Positive Variance Only (`+MoM %` / `+YoY %`) | Energy Green | `#2E7D32` |
| Negative Variance Only (`-MoM %` / `-YoY %`) | Alert Red | `#C0392B` |
