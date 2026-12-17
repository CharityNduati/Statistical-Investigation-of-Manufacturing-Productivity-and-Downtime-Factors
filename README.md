# Manufacturing Line Productivity, Downtime and Operational Efficiency

**AnalystLab Africa, Experience Lab Internship Programme: Week 8 (Track 2, Data Science)**
Author: *Your Name*

## Project overview
A statistical investigation of a soda bottling line: **38 production batches, 4 operators, 6 products and 12 downtime factors** (29 August to 3 September 2024). We measure production efficiency, trace every delay to a recorded cause and test whether operators, products or bottle sizes perform differently. The analysis follows the **CRISP-DM** process and uses methods suited to a very small sample.

## Repository structure
```
.
├── README.md
├── requirements.txt
├── Week8_Manufacturing_Productivity_Statistical_Analysis.ipynb   # full CRISP-DM analysis
├── data/
│   ├── raw/                              # original files, never modified
│   │   ├── Manufacturing_Line_Productivity.xlsx
│   │   └── data_dictionary_mlp.csv
│   └── processed/                        # cleaned datasets and all result tables
│       ├── batches_clean.csv             # one row per batch (38 rows)
│       ├── downtime_events_long.csv      # one row per batch and factor (61 rows)
│       ├── products_clean.csv, downtime_factors_clean.csv
│       ├── descriptive_statistics.csv, efficiency_by_product.csv, efficiency_by_operator.csv
│       ├── downtime_by_factor.csv, operator_summary.csv, product_summary.csv
│       ├── test_results.csv              # all 17 hypothesis tests with Holm correction
│       ├── sensitivity_scenarios.csv, baseline_indicators.csv, analysis_summary.txt
├── charts/                               # interactive Plotly charts (.html) and preview images (.png)
└── reports/
    ├── Statistical_Report.docx / .pdf    # written statistical report
    └── Findings_Presentation.pptx        # 13-slide presentation with speaker notes
```

## How to run
1. Install the libraries: `pip install -r requirements.txt`
2. Open the notebook in Jupyter, VS Code or Google Colab and choose **Run All**. It finds the workbook in `data/raw/` automatically.
3. Running the notebook regenerates every table in `data/processed/` and every chart in `charts/`.

## CRISP-DM structure of the notebook
| Phase | What the notebook does |
|---|---|
| 1. Business Understanding | Business problem, six management questions, success criteria, hypotheses H1 to H6, constraints |
| 2. Data Understanding | Loads four tables, checks links and quality, investigates the two-row header, the midnight batch and the blank downtime cells |
| 3. Data Preparation | Calculates durations (handling midnight), joins tables, reshapes downtime from wide to long, creates analytical variables, runs ten validation checks |
| 4. Modeling | Descriptive statistics, efficiency, downtime factors, operator and product tests, exploratory checks |
| 5. Evaluation | Holm correction, power analysis, sensitivity analysis, what the evidence supports |
| 6. Deployment | Recommendations, baseline indicators, what-if arithmetic, hand-over |

Every chart and test is followed by an **"In plain English"** box that explains it for non-technical readers.

## Key findings
- **Efficiency is 64.0%** (2,470 standard minutes against 3,858 actual minutes; 95% bootstrap range 59.8% to 68.6%). Only 3 of 38 batches ran in their minimum time.
- **Every excess minute has a recorded cause.** Recorded downtime and excess time both total 1,388 minutes and match for all 38 batches.
- **Three factors cause 58.4% of downtime:** machine adjustment (23.9%), machine failure (18.3%) and inventory shortage (16.2%).
- **Operator-related factors cause 55.9% of downtime minutes.** This describes the type of factor, not who caused it.
- **No significant differences** between operators (p = 0.604), products (p = 0.953) or bottle sizes (p = 0.829 on relative delay). None of the 17 tests is significant after correction.
- **2 L looks worse in raw minutes** (55.4 vs 33.7 minutes over) but not relative to its own minimum time (0.57 vs 0.56).
- **Lead worth testing:** the first batch after a product change ran 0.76 over minimum against 0.52 for later batches (6 batches, p = 0.133).
- **Power is low:** a medium operator difference would be detected about 20% of the time. About 178 batches would be needed.

## Data preparation highlights
- The Line downtime sheet has **two header rows**; we read the second as the header and reshape from wide to long.
- Batch 422148 **crosses midnight** (22:55 to 01:05, 130 minutes). Its Date column holds the end date, which we confirm against the previous batch's end time.
- A **blank downtime cell means no downtime recorded**. We test this: the three batches with no entries ran in exactly their minimum time.
- Operators did not run the same products, so we compare **relative delay** (excess time divided by the product's minimum) and shuffle labels within products in permutation tests.

## Limitations
38 batches over about six days; low statistical power; operators and products are entangled; "operator-related" classifies the factor, not the person; recorded downtime equals excess time in this extract; several tests are exploratory. See Phase 5 of the notebook and the written report.

## Tools
Python, Pandas, NumPy, SciPy, Statsmodels, Plotly, Matplotlib

#AnalystLabAfrica
