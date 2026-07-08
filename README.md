# UPI Ecosystem Risk & Concentration Analysis
**Research Internship Project · IIM Kozhikode · Supervised by Prof. Abhinav Anand**

---

## Overview

India's Unified Payments Interface (UPI) processed over **22,491 million transactions worth ₹29.5 lakh crore in March 2026 alone** — yet two companies (PhonePe and Google Pay) control more than 80% of that volume. This project quantifies the structural concentration risk embedded in the UPI ecosystem, diagnoses why it persists, and evaluates what regulators should do about it.

The analysis spans **51 months of NPCI (National Payments Corporation of India) transaction data** from January 2022 to March 2026, covering **87 registered UPI applications** across **3,842 app-month observations**. It combines descriptive statistics, cross-sectional snapshots, time-series decomposition, and formal antitrust scoring (Herfindahl-Hirschman Index) into a single end-to-end study.

---

## Key Findings

| Finding | Number |
|---------|--------|
| Average HHI (Jan-22 to Mar-26) | **3,612** — clears US DOJ "highly concentrated" threshold (2,500) by 1,112 points |
| HHI range across 51 months | 3,383 to 3,905 — *never approached competitive territory* |
| PhonePe's HHI contribution | **61.4%** of the total score — alone it exceeds the "moderately concentrated" threshold |
| PhonePe + GPay combined | **96.2%** of the entire HHI score |
| PhonePe avg market share | **47.08%** — NPCI's 30% cap breached by ~17pp for the full 51 months |
| GPay avg market share | **35.44%** — NPCI cap breached by ~5pp for the full 51 months |
| Top 5 apps control (Mar-26) | **93.17%** of market; bottom 82 apps share just 8.09% |
| Paytm Payments Bank collapse | Lost **15.09 percentage points** after RBI action (Feb-24) — largest single-player shift in the dataset |
| Volume growth | **+378%** (4,708 Mn → 22,491 Mn) — without reducing concentration |
| March seasonal risk premium | **+12–19% above trend every year** — Q1 is highest-risk quarter for systemic outage impact |

---

## Charts

| | |
|---|---|
| ![Market Growth](outputs/01_market_growth.png) | ![Top 5 Volume](outputs/02_top5_volume.png) |
| ![Market Share](outputs/03_market_share.png) | ![HHI Trend](outputs/hhi_trend.png) |
| ![Seasonal Decomposition](outputs/ts3_decomposition.png) | ![HHI Contribution](outputs/hhi_contribution_by_app.png) |

---

## Project Structure

```
upi-concentration-analysis/
│
├── notebook/
│   └── iimk_mainfile.ipynb          # Full analysis notebook (85 cells)
│
├── data/
│   └── raw/                         # NPCI monthly Excel files (Jan-22 to Mar-26)
│       └── Ecosystem-Statistics-UPI-Upi-apps-YYYY-Mon.xlsx
│
├── outputs/
│   └── UPI_Final_Report.html        # Full 5-part HTML report with embedded charts
│
└── README.md
```

---

## Data Source

**Source:** [NPCI Monthly UPI App-wise Statistics](https://www.npci.org.in/what-we-do/upi/upi-ecosystem-statistics)

**Tab:** UPI Apps (app-wise monthly transaction volume and value)

**Files:** 51 monthly `.xlsx` files, each containing:

| Column | Description |
|--------|-------------|
| Application Name | UPI app name |
| Customer Initiated Transactions — Volume (Mn) | Transactions initiated by customers |
| Customer Initiated Transactions — Value (Cr) | Value in ₹ Crore |
| B2C Transactions — Volume, Value | Business-to-consumer |
| B2B Transactions — Volume, Value | Business-to-business |
| On-us Transactions — Volume, Value | Within same bank |
| **Total — Volume (Mn)** | **Primary analysis column** |
| **Total — Value (Cr)** | **Primary analysis column** |

> **Note:** Two files (Jan-25 and Feb-25) have 10 columns instead of 12 — NPCI changed reporting format mid-series. The merge pipeline handles this automatically with a column-count conditional.

---

## Methodology

### 1. Data Pipeline

All 51 monthly files are merged into a single cleaned dataframe using `glob` to iterate across the folder. Each file:

1. Is read with `header=None` (NPCI uses merged-cell headers pandas cannot parse directly)
2. Has its header row reconstructed from `iloc[1]` with forward-fill for merged cells
3. Has its actual data rows extracted by dropping rows 0 and 1
4. Is assigned a `Month` tag extracted from the filename pattern `...YYYY-Mon.xlsx`

A column-count conditional (`if shape[1] == 12 / elif shape[1] == 10`) handles the format change in Jan-25/Feb-25, padding missing `Onus_Vol` and `Onus_Val` columns with zeros.

### 2. Cleaning Steps

- **App name standardisation:** NPCI uses inconsistent spellings across months (`Phone Pe #`, `PhonePe #`, `Google Pay #` etc.). All variants mapped to canonical names via a dictionary, with trailing `#` stripped and internal whitespace collapsed using `re.sub`.
- **Paytm entity separation:** `Paytm Payments Bank App` (pre-Feb-24 entity) and `Paytm` (post-restructuring entity) are kept separate throughout analysis to preserve the Feb-24 structural break as a real observable event.
- **Column deduplication:** After app-name standardisation, `groupby(['App', 'Month', 'Actual_Date']).sum()` merges any remaining duplicates.
- **Datetime parsing:** `Actual_Date` column created using `pd.to_datetime(df['Month'], format='%b-%y')` — a single canonical conversion applied once, not re-applied per cell (a bug that caused `UFuncTypeError` when months were parsed repeatedly as if still strings).

### 3. Analysis Modules

| Module | Cells | Key Output |
|--------|-------|------------|
| **Descriptive Statistics** | 31–61 | Summary stats, app-wise performance, market share, MoM growth, long tail, quarterly volumes, volume-value correlation |
| **Cross-Sectional Analysis** | 64–67 | Annual snapshots (Jan-22/23/24, Mar-26), winners/losers, CR2/CR4 ratios |
| **Time Series Analysis** | 68–77 | PhonePe share trend (+0.026%/month), structural break (Feb-24), 3-month rolling average, seasonal decomposition |
| **HHI Scoring** | 79–83 | Monthly HHI, concentration labels, app-wise HHI contribution, stacked area chart |

### 4. HHI Formula

The Herfindahl-Hirschman Index is computed as:

```
HHI = Σ (market_share_i)²
```

where market shares are expressed as percentages (e.g., 47.08, not 0.4708), so the maximum possible HHI is 10,000 (monopoly). US DOJ thresholds: below 1,500 = competitive, 1,500–2,500 = moderately concentrated, above 2,500 = highly concentrated.

```python
def calc_hhi(group):
    return (group['Market_Share_Pct'] ** 2).sum()

hhi_monthly = df_applic.groupby('Actual_Date').apply(calc_hhi).reset_index()
hhi_monthly.columns = ['Actual_Date', 'HHI']
```

HHI decomposition by app (additive property of squared shares):

```python
df_applic['HHI_Contribution'] = df_applic['Market_Share_Pct'] ** 2
app_hhi_contribution = df_applic.groupby('App')['HHI_Contribution'].mean().sort_values(ascending=False)
```

### 5. Seasonal Decomposition

Additive decomposition using `statsmodels` with a 12-month seasonal period:

```python
from statsmodels.tsa.seasonal import seasonal_decompose

market_ts = df_applic.groupby('Actual_Date')['Txn_Count_Mn'].sum().sort_index()
result = seasonal_decompose(market_ts, model='additive', period=12)
```

**Result:** The decomposition isolates a linear structural growth trend of ~300 Mn transactions/month, a repeating seasonal component (March: +400–500 Mn above trend; February: −750 Mn below trend), and a residual that spikes at the Feb-24 Paytm RBI action — confirming it was an atypical shock outside normal market dynamics.

---

## Root Cause Analysis — Four Strategic Questions

The final section of the project goes beyond measurement to causal diagnosis:

**Q1 — Why are PhonePe and GPay winning so much?**
UPI is a two-sided market (users + merchants). Both incumbents reached critical mass through structural distribution advantages — GPay via Android default placement, PhonePe via Flipkart's existing user base — before network effects locked in the equilibrium. PhonePe's share standard deviation of just **1.00 percentage point across 51 months** is the statistical signature of a stable, entrenched equilibrium rather than an app still actively winning.

**Q2 — What moats defend them?**
Three layered moats: (1) distribution — BHIM's failure despite government backing proves the moat is platform placement, not pricing or trust; (2) switching costs — saved bank accounts, UPI autopay mandates, and transaction history rise every additional month a user stays; (3) capital depth — Walmart and Google can sustain zero-merchant-fee operations indefinitely.

**Q3 — Why can't entrants grow?**
Navi grew from 0% to 3.51% share across the 51-month window — the strongest entrant trajectory in the dataset — and then plateaued. CR4 fell only modestly (95.76% to 91.58%) despite four years of new entrants. Early growth captures new UPI adopters with no prior habit; further growth requires displacing users locked into PhonePe/GPay's switching-cost ecosystem, which scales with the incumbent's base, not the entrant's features.

**Q4 — Should the regulator break them up?**
The evidence supports **enforcement over breakup**. NPCI's existing 30% market-share cap already addresses the identified problem — the failure is implementation, not policy design. Recommended interventions: (1) enforce the 30% cap with real penalties; (2) mandate UPI ID and transaction-history portability between apps; (3) require interoperable QR codes and merchant-side neutrality.

---

## Installation

```bash
git clone https://github.com/YOUR_USERNAME/upi-concentration-analysis.git
cd upi-concentration-analysis
pip install -r requirements.txt
```

### requirements.txt

```
pandas>=1.5.0
numpy>=1.23.0
matplotlib>=3.6.0
seaborn>=0.12.0
statsmodels>=0.14.0
openpyxl>=3.0.0
glob2
```

---

## Running the Notebook

1. Download raw data from [NPCI UPI Ecosystem Statistics](https://www.npci.org.in/what-we-do/upi/upi-ecosystem-statistics) → UPI Apps tab → monthly xlsx files
2. Place all files in a single folder
3. Update `folder_path` in **Cell 22** to point to your folder:
   ```python
   folder_path = r"YOUR_PATH\*.xlsx"
   ```
4. Run all cells top to bottom (**Kernel → Restart & Run All**)

> The notebook is designed to run sequentially. Cells 0–27 handle merging and cleaning; cells 28–61 run descriptive analysis; cells 64–77 run cross-sectional and time-series analysis; cells 79–83 compute the HHI scores. Running cells out of order will cause `KeyError` or `NameError` since each module depends on the cleaned `df_applic` dataframe produced in the cleaning section.

---

## Outputs

| File | Description |
|------|-------------|
| `UPI_Final_Report.html` | Full 5-part HTML research report — open in any browser, print to PDF |

**Report structure:**

- **Standalone cover page** — title, scope, supervisor, date range
- **Table of Contents** — sections A.01 through E.04
- **Executive Summary** — 8 headline findings with key numbers
- **Part A — Descriptive Statistics** — 8 sections, 7 charts
- **Part B — Cross-Sectional Analysis** — 3 sections, 2 charts
- **Part C — Time Series Analysis** — 4 sections, 5 charts
- **Part D — HHI Concentration Scoring** — 2 sections, 2 charts
- **Part E — Strategic Diagnosis** — 4 sections (Q1–Q4), policy recommendation
- **Consolidated Findings Table** — 19 findings mapped by analysis type and report section

---

## Notable Technical Challenges

**Multi-format header merging:** NPCI Excel files use merged cells for column headers across two rows, which pandas reads as `Unnamed: 1`, `Unnamed: 2` etc. Solution: read with `header=None`, reconstruct from `iloc[1]` with forward-fill for NaN cells, then assign by position with a column-count conditional for files with differing schema.

**Column count inconsistency:** Jan-25 and Feb-25 have 10 columns (missing `On-us Transactions` volume and value) while all other months have 12. A conditional block assigns column names by detected column count and pads missing columns with zeros before concatenation.

**Indentation bug (root cause of month duplication):** The first successful merge had `temp_df['Month'] = month_str` and `dfs.append(temp_df)` placed outside the `for` loop, causing only the last file (Mar-26) to be tagged and appended. Moving both lines inside the loop resolved it.

**Datetime re-parsing error (`UFuncTypeError`):** When `Actual_Date` was already a datetime column, subsequent cells tried to re-parse it using `.str.split('-')` — a string method that fails on datetime dtype. Fixed by (1) computing `Actual_Date` once using `pd.to_datetime(df['Month'], format='%b-%y')` and (2) removing all downstream re-conversion attempts.

---

## Data Notes

- **Paytm entity split:** NPCI reported Paytm under "Paytm Payments Bank App" until Feb-24, then under "Paytm" after the RBI action. These are kept as separate entities in the analysis to preserve the Feb-24 structural break as a real observable event (it is visible as a spike in the seasonal decomposition residual).
- **App name variants:** The same app appears under different spellings across months (e.g. "Phone Pe #", "PhonePe #"). All cleaned to canonical names via a standardisation dictionary before any market share or HHI calculation.
- **Volume units:** NPCI reports volume in **Millions (Mn)** and value in **₹ Crore (Cr)**. All figures in this project use these units unless stated otherwise.

---

## Supervised By

**Prof. Abhinav Anand**  
Indian Institute of Management Kozhikode (IIMK)

---

## References

- NPCI UPI Ecosystem Statistics: https://www.npci.org.in/what-we-do/upi/upi-ecosystem-statistics
- RBI Financial Stability Report (2023–24): https://www.rbi.org.in
- US DOJ Herfindahl-Hirschman Index Guidelines: https://www.justice.gov/atr/herfindahl-hirschman-index
- RBI Payment and Settlement Systems Annual Report 2023–24
