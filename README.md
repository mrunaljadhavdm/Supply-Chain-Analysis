# Supply Chain Analysis

**Tools:** Microsoft Power BI · Power Query · DAX  
**Domain:** Supply Chain and Operations Analytics  
**Project Type:** Descriptive and Diagnostic Data Analytics  
**Project:** DataMites Certified Data Analyst — CDACL-003: Supply Chain Analysis

> This project analyzes a supplied educational dataset. The findings describe the available records, not verified outcomes from a real company. Recommendations are proposed actions, not achieved results.

## Dashboard Preview

### Page 1 — Supply Chain Overview

![Supply Chain Overview](Screenshots/Supply_Chain_Overview.png)

### Page 2 — Operations and Supplier Performance

![Operations and Supplier Performance](Screenshots/Operations_Supplier_Performance.png)

## 1. Business Problem

A business needs to understand which products perform well, where inventory needs review, and which manufacturing, shipping and supplier-quality outcomes warrant investigation. The project provides a two-page interactive dashboard and a diagnostic report to support those decisions.

Business questions:

- Which product categories contribute the most recorded revenue and units sold?
- Which SKUs have low stock despite high recorded sales?
- How do manufacturing costs and shipping performance vary?
- Which categories and suppliers have higher inspection failure rates?
- Are recorded revenue values consistent with price multiplied by units sold?

## 2. Dataset

| Dataset characteristic | Detail |
|---|---:|
| Product SKUs | 100 |
| Original main-table columns | 24 |
| Main-table columns after transformation | 27 |
| Product categories | 3 |
| Suppliers in main table | 5 |
| Independent supplier records | 3 |
| DAX measures | 14 |

The main table contains one record per SKU across Skincare, Haircare and Cosmetics. Fields include product category, SKU, price, units sold, recorded revenue, stock level, production volume, manufacturing cost, shipping carrier, shipping time, transportation mode, inspection result and defect rate.

The independent supplier dataset contains supplier name, cost per unit (INR), lead time (days) and defect rate (%). Suppliers A–C cannot be reliably mapped to Suppliers 1–5 in the main table, so the datasets remain separate.

## 3. Tools and Methodology

### Power Query

- Promoted headers, corrected data types, renamed columns and standardized selected values.
- Checked blank rows, duplicate records, unique SKUs and invalid values.
- Added Calculated Revenue, Revenue Variance and Revenue Validation Status columns.
- Retained recorded revenue rather than silently replacing source values.

### Power BI and DAX

- Organized the model into Supply Chain, Supplier Performance and Dashboard Measures tables, with no unsupported relationships.
- Created 14 DAX measures, including totals, distinct SKU counts, averages and filter-sensitive quality measures.
- Built two interactive report pages with category, SKU and supplier slicers.
- Tested filter behavior and corrected the revenue mismatch and inspection failure measures.

## 4. Data Preparation and Validation

The source data was checked for unique SKUs, blank rows, duplicates and invalid values. The main table has 100 unique SKUs, zero reported blank or duplicate rows, and one valid zero-stock record. Three revenue-validation columns were added.

Key metric definitions:

```text
Calculated Revenue = Price × Units Sold
Revenue Variance = Recorded Revenue − Calculated Revenue
Low Stock SKUs = Distinct SKUs with stock of 5 units or fewer
Inspection Failure Rate = Failed / (Failed + Passed)
Average Defect Rate = Mean of record-level source percentages
```

Pending inspections are excluded from the inspection failure rate. Low stock is an analyst-defined screening threshold. The defect-rate calculation assumes the source stores percentage points.

## 5. Key Results and Findings

| KPI / finding | Result |
|---|---:|
| Recorded revenue | 577,604.82 |
| Total units sold | 46,099 |
| Total SKUs | 100 |
| Total stock level | 4,777 |
| Low-stock SKUs | 12 |
| Production volume | 56,784 |
| Average manufacturing cost | 47.27 |
| Average shipping time | 5.75 |
| Average defect rate | 2.28% |
| Inspection failure rate | 61.02% (36 of 59 completed) |
| Pending inspections | 41 |
| Revenue mismatches | 100 of 100 |

### Product category comparison

| Category | Recorded revenue | Units sold | Stock | Low-stock SKUs |
|---|---:|---:|---:|---:|
| Skincare | 241,628.16 | 20,731 | 1,608 | 4 |
| Haircare | 174,455.39 | 13,611 | 1,644 | 6 |
| Cosmetics | 161,521.27 | 11,757 | 1,525 | 2 |
| Total | 577,604.82 | 46,099 | 4,777 | 12 |

### What the results show

1. **Inventory allocation:** Skincare contributes 44.97% of units sold but holds 33.66% of stock. Review allocation after confirming the sales period and demand.
2. **SKU-level inventory risk:** Twelve low-stock SKUs account for 5,061 units sold but hold only 41 stock units. SKU78 recorded 946 units sold with five in stock; SKU68 has zero stock.
3. **Cost versus quality:** Supplier 4 has the highest average manufacturing cost (62.71), approximately 32.7% above the overall mean, and all 12 completed inspections failed. Six inspections remain pending.
4. **Category quality:** Haircare has the highest completed-inspection failure rate (68.42%, 13 of 19) and the longest average manufacturing lead time among categories (17.06).
5. **Logistics:** Carrier B has the shortest observed average shipping time (5.30 versus Carrier A at 6.14). Sea has the lowest observed average transportation cost (417.82 versus air at 561.71). These are descriptive comparisons, not guaranteed savings.
6. **Data integrity:** All 100 recorded revenue values differ from price multiplied by units sold. The calculated total is 2,285,549.97, compared with recorded revenue of 577,604.82. The difference of −1,707,945.15 is unexplained and is not a proven financial loss.

### Independent supplier comparison

| Supplier | Cost per unit (INR) | Lead time (days) | Defect rate |
|---|---:|---:|---:|
| A | 50 | 5 | 2% |
| B | 45 | 7 | 1% |
| C | 55 | 4 | 3% |

Supplier B has the lowest cost and defect rate; Supplier C has the shortest lead time. Consider the trade-offs without merging this table with the five main-table suppliers.

## 6. Power BI Dashboard

### Page 1 — Supply Chain Overview

![Supply Chain Overview](Screenshots/01_Supply_Chain_Overview.png)

- Recorded revenue, units sold, total SKUs, stock and low-stock KPIs.
- Revenue, sales volume and stock by product category.
- Top five SKUs by units sold and low-stock SKU matrix.
- Product category and SKU slicers.

### Page 2 — Supply Chain Operations & Supplier Performance

![Operations and Supplier Performance](Screenshots/02_Operations_Supplier_Performance.png)

- Production volume, manufacturing cost, shipping time, defect rate and inspection failure rate.
- Manufacturing cost by category, shipping time by carrier and transportation cost by mode.
- Inspection results by category and supplier performance matrix.
- Product category and supplier slicers.

## 7. Business Recommendations

| Owner | Proposed action / target | Monitoring metric |
|---|---|---|
| Inventory team | Review all 12 flagged SKUs; aim for fewer than five flagged after demand review | Low-stock SKUs |
| Quality team | Investigate all 12 Supplier 4 failures and document corrective actions | Failure rate; reviewed failures |
| Quality team | Review all 41 pending inspections within 30 days | Pending inspection count |
| Data owner | Investigate all 100 revenue mismatches and agree on a revenue definition | Revenue mismatch count |
| Logistics team | Test a 10% shipping-time reduction on comparable routes | Average shipping time |
| Production team | Investigate Haircare failures; pilot a rate below 50% after baseline confirmation | Category failure rate |

These are proposed targets for review, not measured improvements or client-approved commitments.

## 8. Dashboard Creation Process

1. Open [the Power BI project](PowerBI/Supply_Chain_Analysis.pbix) in Power BI Desktop.
2. Review Power Query transformations, the three tables and the 14 DAX measures.
3. If the original CSV files are available and authorized for sharing, place them in `Data/` and update the source paths in Power Query before refreshing. The original CSVs are not included in this package.
4. Reset both report pages to All, compare the KPI baselines above and test the category, SKU and supplier filters.
5. Read the [diagnostic report](Documentation/Supply_Chain_Analysis_Report.docx) and [presentation](Presentation/Supply_Chain_Analysis.pptx) for detailed calculations and recommendations.
6. Watch the [project demonstration video](Video/Supply_Chain_Analysis.mp4).

## 9. Conclusion

The two-page dashboard compares sales, inventory, manufacturing, logistics and supplier quality. Skincare leads sales volume, 12 SKUs have low stock, and Supplier 4 has the highest observed completed-inspection failure rate. These findings support targeted investigation and planning rather than automatic business decisions.

## 10. Limitations and Notes

- A prior independent audit reported 184 of 184 numerical checks passed against the original CSVs; all 14 DAX expressions matched the model. The later live model check confirmed the 10 primary KPI values remained unchanged.
- The revenue reconciliation is unresolved; recorded revenue is not reconciled financial revenue.
- The main-table cost and time units and sales period are not confirmed.
- The two supplier identifier systems cannot be joined reliably.
- The low-stock threshold is a screening rule, not a validated reorder point.
- Pending inspections and small supplier groups limit interpretation.
- The analysis is descriptive and diagnostic, not forecasting, causal inference or predictive modeling.

## 11. Repository Structure

```text
Supply-Chain-Analysis/
├── Screenshots/
│   ├── 01_Supply_Chain_Overview.png
│   └── 02_Operations_Supplier_Performance.png
├── Data/
│   └── README.md
├── PowerBI/
│   └── Supply_Chain_Analysis.pbix
├── Documentation/
│   └── Supply_Chain_Analysis_Report.docx
├── Presentation/
│   └── Supply_Chain_Analysis.pptx
├── Video/
│   └── Supply_Chain_Analysis.mp4
├── .gitignore
└── README.md
```

## Project Summary

**Project:** DataMites CDA — CDACL-003: Supply Chain Analysis  
**Report:** Supply Chain Analysis — Diagnostic Report and Product Comparison Dashboard  
**Visualization:** Microsoft Power BI  
**Author:** Mrunal Jadhav
