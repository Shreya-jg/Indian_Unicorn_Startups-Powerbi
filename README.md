# 🦄 Indian Unicorn Startups Ecosystem: Power BI Analytics Dashboard

An end-to-end Business Intelligence and Market Analysis case study exploring **102 Indian Unicorn Startups** (valued at **\$346.60B** across **15 sectors** and **152 institutional investors**). 
Built in **Power BI** using Power Query (`M`) for automated ETL, a normalized star-schema data model to handle many-to-many investor relationships, and dynamic DAX measures for executive storytelling.

---

## 🎬 Interactive Dashboard Demo

![Interactive Power BI Demo](GIF-demo.gif)

---

## 🎯 Project Scope & Analytical Objectives

This end-to-end Business Intelligence case study analyzes India's unicorn startup ecosystem (`2011–2022`) to answer four core market-intelligence questions:

1. **Market Overview (Ecosystem Sizing):** Which startup sectors capture the highest cumulative capital versus the highest startup density, and how do Top-6 city shares distribute across the ecosystem?
2. **Valuation Growth Analysis (Trajectory & Skew):** When did Indian unicorn creation peak, how significantly do companies scale post-entry, and how do mega-unicorns skew average ecosystem benchmarks?
3. **Geography & Sector Analysis (Regional Hubs):** Is unicorn creation concentrated in Tier-1 tech hubs, and which sectors command the highest average valuation per company?
4. **Investor Analysis (Capital Networks):** Which institutional investors lead deal volume and portfolio valuation, and where is their capital concentrated by sector and city?

---

## 📊 Key Analytical Findings

* **Sector Capital vs. Density:** **E-Commerce** leads total ecosystem valuation at **\$76.17B** (16 companies), while **Fintech** leads startup volume with **17 unicorns** (\$71.00B total valuation).
* **Category Winners Drive Average Size:** **Foodtech (\$5.83B)** and **Proptech (\$5.30B)** command the highest average valuation per unicorn, driven by concentrated category leaders (Swiggy, Zomato, OYO)
                                           rather than high company counts.
* **Geographic Concentration:** **Bangalore** anchors India's startup ecosystem with **40.20% (41 unicorns)** and **\$185.20B** in cumulative valuation-more than half of the country's total unicorn value,
                              followed by **Mumbai (16.67%)** and **Gurgaon (13.73%)**.
* **Post-2020 Boom & Right-Skewed Valuations:** Unicorn additions accelerated sharply in 2020-2021, peaking in **2021 (44 additions)**. Extreme outliers like **Flipkart (\$37.60B)** and **BYJU'S (\$22.00B)**
                                                pull the ecosystem average valuation (**\$3.40B**) well above the median (**\$1.85B**), where **80% (82 of 102)** of unicorns sit in the `$1B–$5B` bands.
* **Institutional Investor Dominance:** **Tiger Global** leads deal volume (**38 unicorns; \$166.87B backed valuation**), followed by **Sequoia Capital (31 unicorns; \$119.24B)**,
                                     with venture capital heavily concentrated in **Bangalore (179 investor deals)** and **Fintech**.

---

## Dashboard Preview

### 1. Executive Home Page
![Executive Home Page](01_Home_Page.png)

### 2. Market Overview
![Market Overview](02_Market_Overview.png)

### 3. Valuation Growth Analysis
![Valuation Growth Analysis](03_Valuation_Growth.png)

### 4. Geography & Sector Analysis
![Geography and Sector Analysis](04_Geography_Sector.png)

### 5. Investor Analysis
![Investor Analysis](05_Investor_Analysis.png)

---

## Data Engineering & Modeling Architecture

### 1. Automated ETL Pipeline (Power Query / `M`)
All data cleaning and feature engineering were implemented directly inside Power Query for one-click reproducibility:
* **Schema & Entity Cleanup:** Stripped footnote markers (`^`, `*`) from company names (`Text.Remove`) and annotation symbols (`^^`) from valuation headers.
* **Sector Taxonomy Standardization:** Collapsed **75 granular sub-sectors** into **15 clean `Broad_Sector` groups** using rule-based `Text.Contains` logic.
* **Geographic Normalization:** Extracted `Primary_City` from dual-headquarter strings (e.g., `Bangalore/Singapore` → `Bangalore`) via `Text.BeforeDelimiter`.
* **Many-to-Many Investor Normalization:** Unpivoted comma-separated `Select Investors` into a dedicated `Investors` bridge table, trimmed whitespace, and standardized fragmented firm names
                                        (e.g., merging `Sequoia Capital India` + `Sequoia Capital`, `Accel India` + `Accel`) to identify **152 distinct investors**.
* **Feature Engineering:** Computed `Valuation_Growth ($B)`, `Growth_Multiplier` (`Current / Entry Valuation`), `Entry Year`, `Entry Month`, and `Investors Count`.

### 2. Star-Schema & Anti-Double-Counting DAX
Because startups have multiple co-investors, summing valuations directly across the `Investors` table inflates portfolio totals. To prevent double-counting, valuations are aggregated at the distinct 
company grain using `SUMX(VALUES(...))`:

```dax
Investor Backed Valuation ($B) = 
SUMX(
    VALUES(Investors[Company]),
    CALCULATE(MAX(Investors[Valuation ($B)]))
)
```

Other key DAX patterns implemented:
* **True Ecosystem City Share %:** Uses `ALLSELECTED` / `ALL` denominators so visual-level "Top N" filters do not distort true ecosystem percentages (`40.20%` vs. slice-recalculated percentages).
* **Dynamic Executive Insight Banners:** Custom DAX text measures paired with bookmark toggles (`Total`, `Average`, `Median`) so narrative takeaways dynamically reflect active filters and metric views.

---

## ⚠️ Dataset Notes & Caveats

* **Temporal Scope:** Represents a historical snapshot of India's unicorn ecosystem from **September 2011 through September 2022**.
* **Public & Acquired Entities:** Companies marked with `^` or `*` in the source CSV include publicly listed firms (e.g., Zomato, PayTM, Nykaa) and acquired entities
                                  (e.g., Blinkit at `$0.568B` post-Zomato acquisition, explaining the single `<$1B` valuation band entry).

---

## 🚀 How to Use

1. Clone this repository or download `Indian_Unicorn_Startups_Dashboard.pbix`.
2. Open the `.pbix` file in **Power BI Desktop** (free).
3. Use the left-hand navigation rail to explore all 5 interactive pages, toggle valuation metrics (`Total` / `Average` / `Median`) on **Market Overview**,
   and cross-filter by clicking any sector, city, or investor bar.
