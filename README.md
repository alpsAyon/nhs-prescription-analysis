# NHS Prescription Cost Analysis

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557c?style=flat&logo=python&logoColor=white)
![Kaggle](https://img.shields.io/badge/Kaggle-20BEFF?style=flat&logo=kaggle&logoColor=white)
![NHS](https://img.shields.io/badge/NHS-005EB8?style=flat&logo=nhs&logoColor=white)

Analysis of **313 million NHS prescription items** dispensed across England between April and June 2025,
using open data published by the NHS Business Services Authority (NHSBSA).

📓 **[View full notebook on Kaggle](https://www.kaggle.com/code/yousufaayon/nhs-prescription-cost-analysis)**

---

## Overview

| Metric | Value |
|---|---|
| Prescription items analysed | 313.46 million |
| Total net ingredient cost | £2.72 billion |
| Total actual NHS cost | £2.58 billion |
| Average cost per item | £8.22 |
| ICBs covered | 43 |
| GP practices covered | 9,574 |
| Unique drugs analysed | 1,730 |

---

## Key Findings

**1. Endocrine drugs are the biggest cost driver**
The Endocrine System (BNF Chapter 6) was the costliest therapeutic area at £560 million across the quarter.
Dapagliflozin alone cost the NHS £98 million, with Tirzepatide (Mounjaro) and glucose sensors close behind.
The rapid expansion of GLP-1 and SGLT-2 drugs is reshaping NHS prescribing spend.

**2. Cost per item is rising even as volumes stay flat**
Total items prescribed were broadly flat across the quarter, but average cost per item rose from £8.55 in
April to £8.80 in June — a 2.9% increase in three months. The NHS is prescribing more expensive drugs,
not simply more drugs.

**3. 45% regional variation in cost per item across ICBs**
Cost per item ranged from £7.20 (NHS North East and North Cumbria) to £10.45 (NHS Birmingham and Solihull).
Southern and Midlands ICBs consistently appeared at the higher end, pointing to potential formulary and
demographic differences worth investigating.

**4. Specialist appliance services skew practice-level cost rankings**
All 15 highest cost-per-item "practices" were specialist stoma, continence, or appliance prescribing
services — not standard GP practices. These prescribe at 8 to 11 times the median GP practice cost,
and must be separated out for any meaningful prescribing efficiency benchmarking.

**5. High cost-per-item outliers are dominated by nutritional products**
The most expensive items per prescription (£480–£1,009) are specialist enteral nutrition and tube feeds
for patients with metabolic disorders, not branded medicines. Somatropin and Apomorphine were the only
conventional high-cost medicines appearing in the top 20 outliers.

---

## Visualisations

- Top 15 BNF chapters by total prescribing cost
- Top 20 most costly drugs by net ingredient cost
- Monthly prescribing trend — items, NIC, and cost per item
- Regional variation in cost per item across all 43 ICBs
- GP practice cost variation (top and bottom 15)
- High cost-per-item outlier drugs (min. 1,000 items)
- Summary dashboard — four-panel overview

---

## Data Source

**NHS Business Services Authority — English Prescribing Dataset (EPD)**
- Coverage: April, May, June 2025
- Source: [opendata.nhsbsa.net](https://opendata.nhsbsa.net/dataset/english-prescribing-data-epd)
- ~18 million rows per monthly file, 26 columns per row

---

## Project Structure

```
nhs-prescription-analysis/
│
├── nhs-prescription-cost-analysis.ipynb   # Full analysis notebook
└── README.md
```

---

## Author

**Yousuf** | MSc Health Data Science, Swansea University
[Kaggle](https://www.kaggle.com/yousufaayon) · [GitHub](https://github.com/alpsAyon)
