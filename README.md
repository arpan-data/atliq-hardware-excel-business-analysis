# AtliQ Hardware — Commercial & Financial Intelligence

**Revenue growth is not the same as profitable growth.**

An Excel business intelligence case study examining sales performance, gross profitability, market targets and customer concentration across FY2019–FY2021.

[Explore the reports](#report-library) · [Decision brief](#decision-brief) · [Technical methodology](#technical-methodology) · [Portfolio](https://arpan-data.github.io/)

![AtliQ Excel project cover](screenshots/excel_project_cover.png.png)

## Executive briefing

| FY2021 net sales | YoY growth | Gross margin | Target shortfall |
| :---: | :---: | :---: | :---: |
| **$598.9M** | **+204.5%** | **36.4%** | **$54.9M** |

**The decision:** Where should management investigate commercial performance to balance revenue expansion with margin efficiency?

The analysis covers 23 international markets and seven reports. Revenue expanded rapidly, yet gross margin percentage fell from 41.4% in FY2019 to 36.4% in FY2021. The business also missed its FY2021 sales target. These findings motivate a closer examination of costs, pricing, market execution and customer dependency—not a conclusion about their causes.

*Scope: educational portfolio case study using historical AtliQ Hardware data. Figures are reported or derived from rounded values in the existing project documentation; they are not audited company results.*

## 01 / Financial intelligence

| Metric | FY2019 | FY2020 | FY2021 |
| --- | ---: | ---: | ---: |
| Net sales | $87.5M | $196.7M | $598.9M |
| COGS | $51.2M | $123.4M | $380.7M |
| Gross margin | $36.2M | $73.3M | $218.2M |
| Gross margin % | 41.4% | 37.3% | 36.4% |

```mermaid
xychart-beta
    title "Net sales by fiscal year (USD millions)"
    x-axis [FY2019, FY2020, FY2021]
    y-axis "USD millions" 0 --> 650
    bar [87.5, 196.7, 598.9]
```

**Interpretation:** Sales reached approximately 6.8 times their FY2019 level, while gross margin compressed by 5 percentage points. Absolute gross profit increased, so the issue is margin efficiency rather than a decline in gross profit.

<details>
<summary>View original fiscal-year P&L report preview</summary>

![Fiscal year P&L](screenshots/Screenshot%20p%26l%20by%20fiscal%20year.png)

</details>

## 02 / Market and customer intelligence

| Market | FY2021 sales | Gross margin % |
| --- | ---: | ---: |
| India | $161.26M | 32.0% |
| USA | $87.78M | 37.0% |
| South Korea | $48.97M | 35.9% |
| Canada | $35.06M | 38.2% |
| United Kingdom | $34.15M | 45.1% |
| Japan | $7.92M | 46.5% |
| New Zealand | $11.40M | 48.2% |

India contributed approximately 26.9% of total sales but operated below the overall gross margin percentage. India and the USA together accounted for $19.8M of the $54.9M target shortfall (approximately 36.1%).

| Customer | FY2021 net sales |
| --- | ---: |
| Amazon | $82.1M |
| AtliQ Exclusive | $61.1M |
| AtliQ e Store | $53.0M |

These three accounts contributed approximately 32.8% of total sales. This is a concentration indicator, not evidence of imminent customer loss.

<details>
<summary>View original market and customer report previews</summary>

![Market target performance](screenshots/Screenshot%20market%20performance%20vs%20target.png)

![Market P&L](screenshots/Screenshot%20p%26l%20by%20market.png)

![Customer sales](screenshots/Screenshot%20customers%20net%20sale%20performace.png)

</details>

## Decision brief

| Evidence | Investigation / proposed action | KPI to monitor |
| --- | --- | --- |
| Gross margin fell 5 percentage points since FY2019 | Examine product mix, pricing, discounts and unit costs | Gross margin %, COGS / sales |
| FY2021 target achievement approximately 91.6% | Review regional execution and target assumptions, starting with India and USA | Actual vs target, variance % |
| India: 26.9% of sales at 32.0% gross margin | Assess product and customer profitability before changing pricing | Market gross margin %, sales |
| Higher margins in smaller markets | Test expansion feasibility against demand and incremental costs | Incremental gross profit |
| Three accounts contribute 32.8% of sales | Monitor account retention and diversification | Top-three revenue share |

Recommendations are hypotheses for management evaluation, not implemented actions or measured business impact.

## Technical methodology

```mermaid
flowchart LR
    A[Source datasets] --> B[Power Query]
    B --> C[Power Pivot data model]
    C --> D[DAX measures]
    D --> E[Pivot reports]
    E --> F[Decision brief]
```

| Layer | Implementation |
| --- | --- |
| Preparation | Import, clean and standardize business datasets using Power Query |
| Modeling | Connect fact and dimension tables in Power Pivot |
| Measures | Calculate revenue, costs, gross margin, growth and target variance using DAX |
| Reporting | Pivot Tables, Pivot Charts and conditional formatting |
| Analysis | Compare fiscal periods, markets and customers; interpret commercial trade-offs |

### Metric dictionary

| KPI | Definition |
| --- | --- |
| Net sales | Sales revenue after applicable deductions |
| Gross margin | Net sales − COGS |
| Gross margin % | Gross margin / net sales × 100 |
| YoY growth % | (Current sales − prior-year sales) / prior-year sales × 100 |
| Target variance | Actual sales − target sales |
| Target achievement % | Actual sales / target sales × 100 |
| Customer concentration % | Selected customer sales / total sales × 100 |

### Validation and reproducibility

Arithmetic checks using the published rounded figures:

- FY2021 gross margin: 598.9 − 380.7 = 218.2 million.
- FY2021 gross margin percentage: 218.2 / 598.9 ≈ 36.4%.
- Implied sales target: 598.9 + 54.9 = 653.8 million; achievement ≈ 91.6%.
- Top-three customer share: (82.1 + 61.1 + 53.0) / 598.9 ≈ 32.8%.
- FY2021 YoY growth is approximately 204.5% using rounded annual totals.

These are summary-level consistency checks, not source-row reconciliation. The monthly report has a known inconsistent currency label; validate its units before using monthly figures. Gross margin is not net profit. Raw datasets and the editable Excel workbook are not currently included in this repository, so full refresh and independent reproduction are not possible from the published files alone.

## Report library

Seven original PDF reports are available for review.

| Report | Business question |
| --- | --- |
| [Customer sales performance](reports/customer%20sales%20performance.pdf) | Which accounts drive revenue? |
| [Market performance vs target](reports/Market%20performance%20vs%20target%20report.pdf) | Where did sales miss plan? |
| [P&L by fiscal year](reports/P%26L%20Statement%20by%20fiscal%20year.pdf) | How did growth and margin evolve? |
| [P&L by month](reports/P%26L%20statement%20by%20month.pdf) | How does performance vary over time? |
| [P&L by market](reports/P%26L%20statement%20by%20market.pdf) | Which markets deliver stronger margins? |
| [Revenue concentration](reports/Revenue%20Concentration%20analysis.pdf) | How dependent is revenue on major accounts? |
| [Customer growth](reports/Customer%20Growth%20analysis%202020-21.pdf) | Which accounts show growth opportunities? |

<details>
<summary>View monthly P&L preview (currency label requires validation)</summary>

![Monthly P&L](screenshots/Screenshot%20p%26l%20by%20month.png)

</details>

## About this work

**Arpan Das** — Data Analytics & Business Intelligence

Tools demonstrated: Excel, Power Query, Power Pivot, DAX, data modeling, financial analysis and KPI reporting.

Educational project based on the AtliQ Hardware / Codebasics learning case. The repository documents analytical work and recommendations, not client employment or realized commercial outcomes.

[Portfolio](https://arpan-data.github.io/) · [LinkedIn](https://www.linkedin.com/in/arpan-das-785799379/) · [GitHub](https://github.com/arpan-data)
