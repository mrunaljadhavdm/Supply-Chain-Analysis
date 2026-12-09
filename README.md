# Supply Chain Analysis

**Tools:** Microsoft Power BI · Power Query · DAX  
**Domain:** Supply Chain and Operations Analytics  
**Project Type:** Descriptive and Diagnostic Data Analytics  
**Project:** DataMites Certified Data Analyst — CDACL-003: Supply Chain Analysis  
**Author:** Mrunal Jadhav

---

## Dashboard Preview

### Page 1 — Supply Chain Overview

![Supply Chain Overview](Screenshots/Supply_Chain_Overview.png)

### Page 2 — Operations and Supplier Performance

![Operations and Supplier Performance](Screenshots/Operations_Supplier_Performance.png)

---

## Project Demonstration Video

Watch my project walkthrough covering both interactive Power BI dashboards, important business findings, inventory management, supplier performance and business recommendations.

[![Watch Project Video](https://img.shields.io/badge/Watch-Project%20Video-red?style=for-the-badge&logo=google-drive&logoColor=white)](https://drive.google.com/file/d/1RhHLTSeHmpakpmSh5ROr04r1R7RpDuZ0/view?usp=sharing)

---

## Project Highlights

- Analyzed 100 product SKUs across three product categories.
- Developed two interactive Power BI dashboard pages.
- Created 14 DAX measures and 10 primary KPIs.
- Identified 12 low-stock SKUs requiring inventory review.
- Analyzed manufacturing costs, logistics and supplier quality.
- Identified a 61.02% completed-inspection failure rate.
- Performed revenue reconciliation and data-quality validation.
- Provided measurable business recommendations.

> This project uses a supplied educational dataset. The findings describe the available records, and the recommendations represent proposed business actions rather than achieved results.

## 1. Business Problem

Businesses need to understand product sales, inventory availability, manufacturing costs, logistics and supplier performance to identify operational problems and support better decision-making.

This project provides a comprehensive supply chain analysis through two interactive Power BI dashboard pages.

The project answers the following business questions:

- Which product categories generate the highest recorded revenue and sales volume?
- Which products have low stock levels?
- Which high-selling products require replenishment review?
- How do manufacturing costs vary across product categories?
- Which shipping carriers have shorter average delivery times?
- Which transportation modes have lower observed costs?
- Which suppliers have higher inspection failure rates?
- Are recorded revenue values consistent with calculated revenue?

## 2. Dataset

The project uses two datasets: Supply Chain and Supplier Performance.

| Dataset Characteristic | Details |
|---|---:|
| Total Product SKUs | 100 |
| Original Columns | 24 |
| Columns After Transformation | 27 |
| Product Categories | 3 |
| Suppliers in Main Dataset | 5 |
| Independent Supplier Records | 3 |
| Dashboard Pages | 2 |
| DAX Measures | 14 |
| Primary KPIs | 10 |

### Supply Chain Dataset

The main dataset contains product-level records across three product categories:

- Skincare
- Haircare
- Cosmetics

The main fields include SKU, product category, price, units sold, recorded revenue, stock level, production volume, manufacturing cost, manufacturing lead time, shipping carrier, shipping time, transportation mode, transportation cost, inspection results and defect rate.

### Supplier Performance Dataset

The independent supplier dataset contains:

- Supplier Name
- Cost per Unit (INR)
- Lead Time (Days)
- Defect Rate (%)

The independent Suppliers A–C do not have a verified mapping to Suppliers 1–5 in the main dataset. Therefore, the two datasets were kept independent.

## 3. Tools and Methodology

### Microsoft Power BI

- Developed two interactive dashboard pages.
- Created KPI cards, bar charts and matrix visuals.
- Added product category, SKU and supplier slicers.
- Applied conditional formatting to supplier inspection failure rates.
- Tested dashboard filtering and visual interactions.

### Power Query

- Promoted column headers.
- Corrected data types.
- Renamed columns.
- Standardized selected values.
- Checked missing values and duplicate records.
- Created revenue-validation columns.
- Prepared the dataset for analysis.

### DAX

Created 14 measures using functions such as:

- SUM()
- AVERAGE()
- DISTINCTCOUNT()
- COUNTROWS()
- CALCULATE()
- DIVIDE()
- KEEPFILTERS()

These measures were used to calculate sales, inventory, manufacturing and quality-related KPIs.

## 4. Data Preparation and Validation

The following steps were performed to prepare and validate the data:

1. Imported the datasets into Power BI.
2. Reviewed column names and data types.
3. Checked blank rows and duplicate records.
4. Validated unique product SKUs.
5. Reviewed invalid and negative values.
6. Created three revenue-validation columns.
7. Developed and tested DAX measures.

### Data Quality Results

| Validation Check | Result |
|---|---:|
| Total Records | 100 |
| Unique SKUs | 100 |
| Blank Rows | 0 |
| Duplicate Rows | 0 |
| Duplicate SKUs | 0 |
| Zero Stock SKUs | 1 |
| Revenue Mismatches | 100 |

### Revenue Reconciliation

Three additional columns were created:

- Calculated Revenue
- Revenue Variance
- Revenue Validation Status

```text
Calculated Revenue = Price × Units Sold

Revenue Variance = Recorded Revenue − Calculated Revenue
```

| Revenue Metric | Value |
|---|---:|
| Recorded Revenue | 577,604.82 |
| Calculated Revenue | 2,285,549.97 |
| Revenue Variance | -1,707,945.15 |
| Mismatched Records | 100 out of 100 |

All recorded revenue values differ from their calculated values. The original recorded revenue was retained to preserve source-data integrity.

The discrepancy requires further investigation and does not represent a confirmed financial loss.

### Data Model

The Power BI model contains three tables:

- Supply Chain
- Supplier Performance
- Dashboard Measures

No relationship was created between the source tables because their supplier identifiers do not match.

## 5. Key Results and Findings

### Main KPIs

| KPI | Dashboard Value |
|---|---:|
| Recorded Revenue | **577,604.82** |
| Total Units Sold | **46,099** |
| Total SKUs | **100** |
| Total Stock Level | **4,777** |
| Low Stock SKUs | **12** |
| Total Production Volume | **56,784** |
| Average Manufacturing Cost | **47.27** |
| Average Shipping Time | **5.75** |
| Average Defect Rate | **2.28%** |
| Inspection Failure Rate | **61.02%** |

### Product Category Performance

| Category | Recorded Revenue | Units Sold | Stock Level | Low Stock SKUs |
|---|---:|---:|---:|---:|
| Skincare | 241,628.16 | 20,731 | 1,608 | 4 |
| Haircare | 174,455.39 | 13,611 | 1,644 | 6 |
| Cosmetics | 161,521.27 | 11,757 | 1,525 | 2 |
| **Total** | **577,604.82** | **46,099** | **4,777** | **12** |

### Supplier Performance

| Supplier | Average Manufacturing Cost | Average Manufacturing Lead Time | Defect Rate | Inspection Failure Rate |
|---|---:|---:|---:|---:|
| Supplier 1 | 45.25 | 12.59 | 1.80% | 31.58% |
| Supplier 2 | 41.62 | 15.59 | 2.36% | 61.54% |
| Supplier 3 | 43.63 | 14.93 | 2.47% | 60.00% |
| Supplier 4 | 62.71 | 15.33 | 2.34% | 100.00% |
| Supplier 5 | 44.77 | 16.33 | 2.67% | 70.00% |

### Inspection Results

| Inspection Status | Records |
|---|---:|
| Passed | 23 |
| Failed | 36 |
| Pending | 41 |
| Total | 100 |

```text
Inspection Failure Rate = Failed / (Failed + Passed)

Inspection Failure Rate = 36 / 59 = 61.02%
```

Pending inspections are excluded from the failure-rate calculation.

### Key Business Insights

1. **Product Performance:** Skincare contributes 44.97% of total units sold but holds only 33.66% of available stock, indicating a need to review inventory allocation.

2. **Inventory Risk:** Twelve SKUs have stock levels of five units or fewer. Together, these products account for 5,061 units sold but hold only 41 units in stock.

3. **High-Selling Products:** SKU78 recorded sales of 946 units but has only five units available. SKU47 recorded sales of 910 units with only four units in stock.

4. **Supplier Quality:** Supplier 4 has the highest average manufacturing cost of 62.71, and all 12 of its completed inspections failed.

5. **Cost versus Quality:** Supplier 4's average manufacturing cost is approximately 32.7% above the overall average, despite its poor observed inspection results.

6. **Category Quality:** Haircare has the highest completed-inspection failure rate of 68.42% and the longest average manufacturing lead time among the three categories.

7. **Logistics Performance:** Carrier B has the shortest observed average shipping time. Sea transportation has the lowest observed average transportation cost.

8. **Data Accuracy:** Revenue discrepancies were identified in all 100 records, highlighting the importance of validating data before making financial decisions.

### Independent Supplier Comparison

| Supplier | Cost per Unit (INR) | Lead Time (Days) | Defect Rate |
|---|---:|---:|---:|
| Supplier A | 50 | 5 | 2% |
| Supplier B | 45 | 7 | 1% |
| Supplier C | 55 | 4 | 3% |

Supplier B offers the lowest cost and defect rate, while Supplier C has the shortest lead time. Supplier selection should consider the balance between cost, delivery speed and quality.

## 6. Power BI Dashboard

### Page 1 — Supply Chain Overview

This dashboard focuses on sales, product performance and inventory management.

#### KPI Cards

- Recorded Revenue
- Total Units Sold
- Total SKUs
- Total Stock Level
- Low Stock SKUs

#### Visualizations

- Recorded Revenue by Product Category
- Units Sold by Product Category
- Stock Level by Product Category
- Top 5 SKUs by Units Sold
- Low Stock SKU Analysis Matrix

#### Interactive Filters

- Product Category
- SKU

### Page 2 — Supply Chain Operations & Supplier Performance

This dashboard focuses on manufacturing, logistics, inspection results and supplier performance.

#### KPI Cards

- Total Production Volume
- Average Manufacturing Cost
- Average Shipping Time
- Average Defect Rate
- Inspection Failure Rate

#### Visualizations

- Average Manufacturing Cost by Product Category
- Average Shipping Time by Carrier
- Average Transportation Cost by Mode
- Inspection Results by Product Category
- Supplier Performance Matrix

#### Interactive Filters

- Product Category
- Supplier Name

Both dashboard pages are shown in the Dashboard Preview section above.

## 7. Business Recommendations

| Business Area | Recommended Action | Monitoring KPI |
|---|---|---|
| Inventory Management | Review all 12 low-stock SKUs and aim to reduce the flagged count below five after demand review | Low Stock SKUs |
| Supplier Quality | Investigate all 12 failed inspections associated with Supplier 4 | Inspection Failure Rate |
| Quality Control | Review all 41 pending inspections within 30 days | Pending Inspection Count |
| Data Accuracy | Investigate all 100 revenue discrepancies and confirm the correct revenue definition | Revenue Mismatch Count |
| Logistics | Test a 10% shipping-time reduction on comparable routes | Average Shipping Time |
| Manufacturing | Investigate Haircare inspection failures and evaluate a target failure rate below 50% | Category Failure Rate |

These recommendations are proposed business actions. Actual improvements would require implementation, monitoring and further validation.

## 8. Dashboard Creation Process

1. Import the Supply Chain and Supplier Performance datasets into Power BI.
2. Open Power Query and review the dataset.
3. Correct column names and data types.
4. Perform data-quality validation.
5. Create revenue-validation columns.
6. Organize the three tables in Model View.
7. Create 14 DAX measures.
8. Develop the Supply Chain Overview dashboard.
9. Develop the Operations and Supplier Performance dashboard.
10. Add interactive filters and conditional formatting.
11. Test KPI calculations and dashboard interactions.
12. Prepare the diagnostic report and PowerPoint presentation.
13. Record the project demonstration video.

### Project Resources

- [Power BI Project](PowerBI/Supply_Chain_Analysis.pbix)
- [Project Report](Documentation/Supply_Chain_Analysis_Report.docx)
- [PowerPoint Presentation](Presentation/Supply_Chain_Analysis.pptx)
- [Project Demonstration Video](https://drive.google.com/file/d/1RhHLTSeHmpakpmSh5ROr04r1R7RpDuZ0/view?usp=sharing)

## 9. Conclusion

This project demonstrates how Power BI, Power Query and DAX can be used to transform supply chain data into meaningful business insights.

The analysis identifies important opportunities for inventory review, supplier quality investigation, manufacturing performance evaluation and data-quality improvement.

The interactive dashboards help users explore product and supplier performance and support informed business decisions.

Through this project, I developed practical skills in:

- Data Cleaning and Transformation
- Data Modeling
- DAX Calculations
- Data Visualization
- Business Analysis
- Analytical Storytelling
- Business Recommendations

## 10. Limitations and Notes

- The project uses a supplied educational dataset.
- The sales reporting period is not specified.
- Revenue discrepancies remain unresolved.
- Main-table currency and time units require confirmation.
- The two supplier datasets cannot be joined reliably.
- Low stock is defined as five units or fewer for analytical screening.
- Pending inspections are excluded from the inspection failure rate.
- The average defect rate is a simple record-level mean, assuming source values represent percentage points.
- Observed differences do not establish causal relationships.
- The project focuses on descriptive and diagnostic analysis, not forecasting or predictive modeling.

## 11. Repository Structure

```text
Supply-Chain-Analysis/
│
├── README.md
│
├── PowerBI/
│   └── Supply_Chain_Analysis.pbix
│
├── Documentation/
│   └── Supply_Chain_Analysis_Report.docx
│
├── Presentation/
│   └── Supply_Chain_Analysis.pptx
│
└── Screenshots/
    ├── Supply_Chain_Overview.png
    └── Operations_Supplier_Performance.png
```

The project demonstration video is hosted externally on Google Drive.

---

## Project Summary

| Detail | Information |
|---|---|
| Project ID | CDACL-003 |
| Project Name | Supply Chain Analysis |
| Program | Certified Data Analyst — DataMites |
| Domain | Supply Chain and Operations Analytics |
| Tools | Power BI, Power Query, DAX |
| Author | Mrunal Jadhav |

## Connect With Me

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/mrunaljadhavdm/)

[![GitHub](https://img.shields.io/badge/GitHub-Portfolio-black?style=for-the-badge&logo=github)](https://github.com/mrunaljadhavdm)
