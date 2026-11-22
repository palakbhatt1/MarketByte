# Google Play Store App Market Analysis

An interactive Power BI dashboard and market analysis of the Google Play Store app ecosystem, designed to support product strategy decisions around category selection, pricing (free vs. paid), update cadence, and user sentiment.

---

## Dashboard Preview

### 1. Overview Page (All Apps)
The overview page presents headline KPI cards across the top, interactive slicers and key takeaways on the left, category comparisons for total installs and negative review share in the middle, and breakdowns by rating vs. installs, app size band, and update recency along the bottom.

![Overview Page - All Apps](images/overview_all_apps.png)

### 2. Overview Page (With Slicers Applied)
All KPI cards and visuals respond dynamically to slicers. Example below filtered to **Free**, **Everyone 10+**, **50+ MB**, and **Game**:

![Overview Page - Filtered](images/overview_filtered.png)

### 3. Python Analysis Page
An embedded Python visual (`pandas`, `matplotlib`, `numpy`) plotting app rating against installs (on a log scale) with a linear regression trend line and correlation coefficient (`0.08` across 8,196 rated apps), filtered by the report slicers.

![Python Analysis Page](images/python_analysis.png)

### 4. App Detail Page
A drill-down table ranking individual apps by installs (with Indian digit grouping, e.g., `1,00,00,00,000` = 1 billion), shown unfiltered and filtered to **Free** apps in **Books and Reference**:

![App Detail Page - All Apps](images/app_detail_all.png)

![App Detail Page - Filtered to Books and Reference](images/app_detail_filtered.png)

---

## Repository Contents

| File | Description |
| --- | --- |
| `PalakBhatt_PlayStore_Dashboard.pbix` | Power BI Desktop workbook containing the data model, Power Query transformations, DAX measures, Python visual, and 3 report pages |
| `PlayStore_Dataset.xlsx` | Source workbook with `Apps`, `Reviews`, and `DATA DICTIONARY` sheets |
| `PalakBhatt_PlayStore_Project_Report.docx` | Full analysis write-up and data dictionary |
| `images/` | Extracted dashboard screenshots used in this README |

---

## Dataset & Data Preparation

- **Source:** Google Play Store Apps dataset (Kaggle, collected August 2018) with two raw tables:
  - `Apps`: 10,841 rows, 13 columns
  - `Reviews`: 64,295 rows, 5 columns
- **Power Query Cleaning & Modeling (`Apps_Clean` & `Reviews`):**
  - Removed 1 malformed row shifted by one column (`Category = 1.9`).
  - Deduplicated 1,181 repeated app names by keeping the row with the highest review count, leaving **9,659 unique apps**.
  - Converted text fields (`Installs`, `Size`, `Price`, and `Last Updated`) into numeric (`Installs Num`, `Size MB`, `Price Num`) and date (`Last Updated Date`) types, and rebuilt 1 blank `Type` value from `Price`.
  - Left 1,474 blank `Rating` values as blank (not zero) so rating averages are not skewed.
  - Added a unique `App ID` index column in `Apps_Clean` and merged it into `Reviews` (because 21 app names differ only by letter case, which Power BI treats as identical in text relationships).
  - Removed 26,868 empty review rows; of the 37,427 remaining reviews, **35,929** match an app in `Apps_Clean`.
  - Created a `Size Band` conditional column (`Under 10`, `10-25`, `25-50`, `50+ MB`, `Varies`) with a `Size Band Order` sort column.
- **DAX Measures & Tables:**
  - `Date` table (`CALENDAR`, 2010–2018) supporting time intelligence (`TOTALYTD`, `SAMEPERIODLASTYEAR`, and a 3-month rolling average using `DATESINPERIOD`).
  - `Rating Target` what-if parameter (`GENERATESERIES` from `3.0` to `5.0` in `0.1` steps).
  - Core measures using `CALCULATE`: `Total Apps`, `Avg Rating`, `Median Installs`, `Installs per App`, `Paid Apps %`, `Negative Reviews %`, and `Stale Apps %`.

---

## Key Findings

1. **Installs are concentrated in a few categories:** Games, Communication, Tools, Family, and Productivity account for **59% of all installs** (44.6B of 75.3B). On a per-app basis, **Communication** (35M/app) and **Social** (23M/app) outperform **Games** (14M/app, split across 946 apps).
2. **Games receive the highest share of negative reviews:** **37%** of Game reviews are negative (vs. **22%** overall), followed by Social (**28%**), whereas Health and Fitness is much lower (**11%**).
3. **One in four apps is stale:** **2,416 apps (25%)** were not updated in the 12 months prior to August 8, 2018. Stale apps average a **4.06** rating and **10,000** median installs, compared to **4.21** and **100,000** for recently updated apps.
4. **Paid apps rate slightly higher but have much smaller reach:** Paid apps make up **7.8%** of the catalog (754 of 9,659), averaging **4.26** stars vs. **4.17** for free apps, but with median installs of **1,000** vs. **100,000** for free apps.
5. **High rating alone does not drive wide reach:** Apps rated above 4.5 (1,699 apps) have a median of **50,000** installs and **1,150** reviews, whereas apps rated 4.0–4.5 (4,588 apps) have a median of **1,000,000** installs and ~**10,400** reviews. Across 8,196 rated apps, the rating–installs correlation is **0.08**.
6. **Larger apps tend to reach more users:** Median installs increase with size band: **10,000** (`Under 10 MB`), **50,000** (`10-25 MB`), **100,000** (`25-50 MB`), **1,000,000** (`50+ MB`), and **5,000,000** (`Varies with device`).

---

## Limitations

- The dataset reflects a snapshot from **August 2018**, so findings describe that period rather than current market conditions.
- **1,463** unique apps have no rating and are excluded from rating averages.
- `Installs` values are reported as lower-bound thresholds (e.g., `10,000+`), so install totals are approximate.
- No revenue or in-app purchase data is included, so free vs. paid comparisons measure reach and ratings rather than monetization.

---

## How to Open

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (Windows).
2. Open `PalakBhatt_PlayStore_Dashboard.pbix`.
3. To render the **Python Analysis** page, ensure a local Python environment with `pandas`, `matplotlib`, and `numpy` is configured in Power BI Desktop (**File → Options and settings → Options → Python scripting**).
