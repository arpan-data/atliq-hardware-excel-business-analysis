<div align="center">

<sub>ANALYTICS PORTFOLIO / COMMERCIAL &amp; FINANCIAL INTELLIGENCE</sub>

# AtliQ Hardware | Excel Business Analysis

**Revenue growth is not the same as profitable growth.**

Microsoft Excel · Power Query · Power Pivot · DAX · Financial Reporting

[**Explore seven reports**](#04--report-library) · [**Decision brief**](#02--decision-brief) · [**Portfolio**](https://arpan-data.github.io/)

![Executive portfolio summary graphic in the forest green and ivory design palette](screenshots/clean/00-executive-summary.svg)

<sub>FY2019–FY2021 / 23 MARKETS / 7 ANALYTICAL REPORTS</sub>

</div>

---

## 01 / Executive brief

**Business question:** Where should management focus to sustain sales growth, protect gross margin and improve market target achievement?

This Excel case study brings financial performance, market execution and customer intelligence into a structured set of seven analytical reports.

| FY2021 net sales | YoY sales growth | Gross margin | Target achievement | Top 10 customer share |
| :---: | :---: | :---: | :---: | :---: |
| **$598.9M** | **+204.5%** | **36.4%** | **91.6%** | **51.9%** |

*Historical case-study snapshot. Target achievement is derived from the published actual and shortfall; figures are rounded. The cover is a portfolio summary graphic, not an Excel screenshot.*

### Financial performance

| Metric | FY2019 | FY2020 | FY2021 |
| :--- | ---: | ---: | ---: |
| Net sales | $87.5M | $196.7M | $598.9M |
| Cost of goods sold | $51.2M | $123.4M | $380.7M |
| Gross margin | $36.2M | $73.3M | $218.2M |
| Gross margin % | 41.4% | 37.3% | 36.4% |

Sales reached approximately **6.8×** their FY2019 level, while gross margin declined by **5.0 percentage points**. Gross profit increased in absolute terms; the concern is margin efficiency, not a fall in gross profit.

## 02 / Decision brief

| Business signal | Evidence | Proposed investigation |
| :--- | :--- | :--- |
| **Margin compression** | Gross margin declined from 41.4% to 36.4% over FY2019–FY2021. | Examine pricing, discounts, product mix and unit costs. |
| **Market target gap** | All 23 reported markets missed FY2021 target; aggregate shortfall was $54.9M. USA and India account for approximately 36% of the gap. | Review execution and target assumptions in the largest shortfall markets first. |
| **Market economics** | India generated $161.26M at 32.0% gross margin; New Zealand recorded 48.2% gross margin on $11.40M sales. | Evaluate product and customer mix before reallocating resources. |
| **Customer concentration** | Amazon contributed $82.09M (13.7%); top three accounts represented 32.8%, and top ten 51.9%. | Monitor retention and diversify revenue across accounts. |
| **Growth opportunities** | Among ten selected strategic customers, Neptune grew 371%, Electricalsocity 259% and AtliQ Exclusive 246%. | Investigate growth drivers, absolute contribution and account economics before expanding investment. |

These are analytical findings and proposed actions, not claims of implemented commercial impact.

## 03 / Report previews

The original white, orange and gold Excel formatting is retained. The following previews are cropped from the original screenshots to remove the ribbon, worksheet chrome and PivotTable Fields panel. Some previews show excerpts; the complete reports are linked below.

<details open>
<summary><b>01 · Annual financial performance</b></summary>

![Annual P&L original report crop](screenshots/clean/01-annual-pl.svg)

</details>

<details>
<summary><b>02 · Monthly and quarterly financial performance</b></summary>

![Monthly P&L original report crop](screenshots/clean/02-monthly-pl.svg)

</details>

<details>
<summary><b>03 · Market performance vs target</b></summary>

![Market target variance original report crop](screenshots/clean/03-market-target.svg)

</details>

<details>
<summary><b>04 · Customer sales performance</b></summary>

![Customer sales original report crop](screenshots/clean/04-customer-sales.svg)

</details>

<details>
<summary><b>05 · Market profitability</b></summary>

![Market P&L original report crop](screenshots/clean/05-market-pl.svg)

</details>

### Original workbook evidence

![Original Excel annual P&L PivotTable and Fields pane](screenshots/Screenshot%20p%26l%20by%20fiscal%20year.png)

Original unmodified screenshot. The summary cover is a separate visualization. See the [FY2021 source reconciliation audit](https://github.com/arpan-data/arpan-data.github.io/blob/main/docs/fy2021-reconciliation.md) for the verified fiscal calendar and remaining source-model gap.

## 04 / Report library

| Analytical report | Decision question |
| :--- | :--- |
| [Customer sales performance](reports/customer%20sales%20performance.pdf) | Which accounts drive revenue? |
| [Market performance vs target](reports/Market%20performance%20vs%20target%20report.pdf) | Where did sales miss plan? |
| [P&L by fiscal year](reports/P%26L%20Statement%20by%20fiscal%20year.pdf) | How did growth and margin evolve? |
| [P&L by month and quarter](reports/P%26L%20statement%20by%20month.pdf) | How does performance vary by fiscal period? |
| [P&L by market](reports/P%26L%20statement%20by%20market.pdf) | Which markets deliver stronger margins? |
| [Revenue concentration](reports/Revenue%20Concentration%20analysis.pdf) | How dependent is revenue on major accounts? |
| [Strategic customer growth](reports/Customer%20Growth%20analysis%202020-21.pdf) | Which of the selected accounts are growing fastest? |

## 05 / Technical implementation

```text
Source datasets
    ↓
Power Query — data preparation and transformation
    ↓
Power Pivot — fact and dimension relationships
    ↓
DAX — financial and commercial measures
    ↓
PivotTables, charts and conditional formatting
    ↓
Seven analytical reports and decision recommendations
```

| Layer | Techniques demonstrated |
| :--- | :--- |
| Data preparation | Importing, cleaning and standardizing business data with Power Query |
| Data modeling | Fact and dimension tables, fiscal periods, customer, product and market context |
| Calculations | DAX measures, net sales, COGS, gross margin and comparative metrics |
| Reporting | PivotTables, report filters, conditional formatting, data bars and charts |
| Business analysis | Financial trends, market targets, customer concentration and growth ranking |

### Metric definitions and original report conventions

| Metric | Interpretation |
| :--- | :--- |
| Gross margin | Net sales minus COGS; not net profit |
| Gross margin % | Gross margin divided by net sales |
| YoY growth % | (Current sales − prior sales) / prior sales |
| Sales ratio | Current sales / prior sales; the original Customer Sales Performance column “21 vs 20” uses this convention. Amazon's 218.9% ratio corresponds to 118.9% growth. |
| Target shortfall | Actual sales minus target sales; negative indicates a miss |
| Target variance % | (Actual − target) / target in this README; the original market report uses actual as denominator, giving −9.2% instead of approximately −8.4%. |
| Target achievement % | Actual sales / target sales |
| Customer concentration | Selected customer sales / total sales |

**Validation and scope:** The annual and market P&L reports label amounts in USD. The monthly and market-target PDF exports contain INR labels despite matching annual totals; the original labels are retained and their units require source confirmation. USD summary figures follow the annual and market P&L convention. The report PDFs and screenshots are preserved as originally produced; no underlying formulas, data models or workbook formatting have been changed.

Summary arithmetic: $598.9M − $380.7M = $218.2M gross margin; $598.9M + $54.9M = approximately $653.8M implied target; $598.9M / $653.8M ≈ 91.6% achievement. These checks use rounded published figures, not a full source-row or DAX audit. Raw datasets and editable Power Pivot workbooks are not included in the public repository, so full independent refresh is not supported.

## 06 / About the project

**Arpan Das** · Data Analytics & Business Intelligence

A Codebasics-guided AtliQ Hardware learning case study, with additional customer concentration and strategic growth analysis. It demonstrates Excel modeling, reporting and business interpretation, not a commercial client engagement.

[Portfolio ↗](https://arpan-data.github.io/) · [LinkedIn ↗](https://www.linkedin.com/in/arpan-das-785799379/) · [GitHub ↗](https://github.com/arpan-data)

---

<div align="center"><sub>ARPAN DAS / EXCEL ANALYTICS PORTFOLIO</sub></div>
