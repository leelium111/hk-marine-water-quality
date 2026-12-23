# Dataset Descriptions

## Source and citation

I used the Environmental Protection Department’s (EPD) marine water quality records. They are real measurements from EPD’s monthly monitoring at 94 stations in Hong Kong’s 10 Water Control Zones, taken at the surface, middle and bottom of the water.

Environmental Protection Department, HKSAR Government. (2025). [*Historical Marine Water Quality Data (English Version)*](https://data.gov.hk/en-data/dataset/hk-epd-marineteam-marine-water-quality-historical-data-en). DATA.GOV.HK.

## Size

I downloaded 14 yearly CSV files (2012–2025) and stacked them into one sheet of **39,423 rows × 29 columns**. Each row is one water sample (station, date, depth), and 24 columns are measurements such as E. coli, nitrogen, phosphate, chlorophyll-a, dissolved oxygen and temperature. After cleaning, the table has **39,423 rows × 42 columns** (I added flag and helper columns such as Year and Season to facilitate analysis).

## Data-quality issues and how I handled them

1.  Inconsistent data (numbers saved as text): Values below the lab’s detection limit were written with a “\<”, e.g. E. coli “\<1” at station EM1 on 2 Feb 2012 and phosphate “\<0.002” at EM3 on 13 Apr 2012 (75,697 cells). Excel treats them as text and cannot average them. In the 6 columns I analysed (21,034 cells), I used =IF(LEFT(J2,1)="\<",VALUE(MID(J2,2,20))/2,J2) to replace each with half the limit (“\<1” became 0.5) and added a Y/N column marking every changed value. The real value lies between 0 and the limit, so using the limit would make the water look dirtier and using 0 would make it look cleaner. Two readings at VM14 on 29 Jul 2013 were “\>7” and “\>6”; I changed them to 7 and 6, the lowest they could be.

2.  Incomplete data: 4,526 cells said “N/A”, mostly Total Nitrogen, Total Phosphorus and Total Kjeldahl Nitrogen in most samples from May to Nov 2021 (e.g. DM1, 17 May 2021). I used Find & Replace to make them blank, not 0, because 0 is a real reading and would pull averages down. I kept these rows because their other measurements are valid. I also noted gaps I could not fix: 2020 has only 2,152 samples, against about 2,900 in a normal year (COVID-19), and stations DM1–DM3 only have surface samples.

3.  Outliers: Some readings look extreme, e.g. chlorophyll-a 200 µg/L at DM2 (Deep Bay) on 9 Jan 2013, turbidity 1,059.7 NTU at NM2 on 13 May 2016 and oxygen saturation 201% at SM3 on 6 Aug 2018. I kept them because they match real events (algal blooms and storm runoff), and I used medians or geometric means where they could distort an average.

4.  Unused data**.** The column “Sample No” was 1 in every row, so I deleted it. I also shortened the depth labels from “Surface Water” to “Surface” to keep chart labels clear.

## Checks with no issues found

- Duplicates: Data → Remove Duplicates on Station + Date + Depth found none.

- Label consistency: Filter showed exact data with no spelling variants.

- Dates and impossible values: =ISNUMBER() confirmed every date is a real Excel date, and =COUNTIF(…,"\<0") found no negative readings.

- Outdated or insecure data: the records run to December 2025 and contain no personal information.

Finally, I checked the cleaned table with PivotTables against an independent calculation, and the counts and averages matched.
