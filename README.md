# Is Hong Kong's sea getting healthier?

I analysed 39,423 government water samples (2012–2025) to see what happened to sewage bacteria, nutrients and seabed oxygen in Hong Kong's waters.

**Short answer:** the water got cleaner, but cleaner isn't automatically healthier. After the 2015 sewage upgrade, *E. coli* in the central harbour was 89% lower, while nitrogen fell only 23%. Low oxygen near the seabed is still a summer problem in the eastern bays.

**Tools:** Excel (PivotTables, `AVERAGEIFS`, array formulas, `CORREL`), then reproduced in Python (pandas, Matplotlib)  
**Files:** [Python notebook](hk-water-quality.ipynb) · [Excel workbook](hk-water-quality-analysis.xlsx) · [Data notes](data-notes.md)

## What I found

### 1. Bacteria dropped sharply where the sewage upgrade acted

![Yearly E. coli in the central harbour and the rest of Victoria Harbour](ecoli-by-year.png)

| Change, 2012–14 vs 2016–25 (surface water) | Central harbour | Rest of Victoria Harbour |
|---|---|---|
| *E. coli* (geometric mean) | **−89%** | −30% |

In the central harbour, total inorganic nitrogen fell 23% and ammonia fell 20%, far less than bacteria.

**What I'd recommend:** add nitrogen and phosphorus removal to future sewage upgrades.

### 2. More nitrogen did not mean more algae

![Nitrogen against algae in the 10 water control zones](nitrogen-vs-algae.png)

Across the 10 water zones I found no clear link (r = −0.03). Tolo Harbour has almost the same nitrogen as Mirs Bay but 2.7 times the algae. Deep Bay has 22 times more nitrogen than Tolo, but less algae.

**What I'd recommend:** stricter nutrient limits for enclosed bays like Tolo than for open water.

### 3. Low seabed oxygen is a summer problem in the eastern bays

![Share of bottom samples with low oxygen, by month](low-oxygen-by-month.png)
![Share of summer bottom samples with low oxygen, by zone](low-oxygen-by-zone.png)

Bottom samples below 2 mg/L are almost all from July (6.6%), August (7.6%) and September (2.8%). In summer, Tolo Harbour is the worst zone at 13.5%, while nutrient-heavy Deep Bay had none. Zones with a bigger temperature gap between surface and seabed also had a bigger oxygen gap (r = 0.70).

**What I'd recommend:** focus monitoring on the eastern bays in July and August, with early warnings for fish farmers.

## How I cleaned the data

- **Combined** 14 yearly CSV files into one table of 39,423 rows.
- **"Below detection limit" values** such as `<1` were stored as text. In the 6 columns I analysed (21,034 cells) I replaced them with half the limit and flagged every changed cell.
- **"N/A" cells** (4,526) became blank, not 0, because 0 is a real reading.
- **Extreme readings** stayed in. I used medians or geometric means where they could distort an average.
- **Checked** for duplicates, inconsistent labels, invalid dates and negative values, and found none.

The full reasoning is in the [data notes](data-notes.md).

## What this can't tell you

- There are only three years of data before the upgrade. The timing fits, but it doesn't prove the upgrade caused the drop.
- Ten zones is a small sample for a correlation.
- Water flow isn't in the dataset, so flushing is a likely explanation for the algae pattern, not a proven one.
- Sampling is monthly, so short low-oxygen events can be missed. 2020 also has fewer samples than other years.

## Data source

Environmental Protection Department, HKSAR Government. *Historical Marine Water Quality Data (English Version)*, via [DATA.GOV.HK](https://data.gov.hk/). The data belongs to its providers and is reused under the [DATA.GOV.HK terms](https://data.gov.hk/en/terms-and-conditions).

## About me

I'm Lissa William Assenga, a Data Analytics and Artificial Intelligence student at HKUST. This started as a project for DASC 2210.
