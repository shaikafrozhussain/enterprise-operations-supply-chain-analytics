# Enterprise Operations & Supply Chain Analytics

**An end-to-end Microsoft Excel portfolio project covering procurement intelligence, supplier performance, sourcing analysis, inventory risk, NPI governance and operational action tracking.**

![Executive dashboard](images/executive-dashboard.png)

## Project overview

This portfolio project demonstrates how an analyst can organise procurement and manufacturing operations data, define operational KPIs, build supplier and inventory analyses, and communicate findings through an executive dashboard. The workbook contains 14 interconnected worksheets and a simulated FY2025 manufacturing dataset.

> **Data and evidence notice:** This is an independent portfolio project built with synthetic/sample data. It does not represent a real employer or supplier. Performance figures are calculated from the included simulated dataset. Scenario-based savings are illustrative assumptions, not realised savings or validated business outcomes.

## Business questions explored

- How is procurement spend distributed across suppliers, categories and time?
- How reliable are suppliers in meeting promised delivery dates?
- What does incoming inspection data indicate about rejection levels and defect patterns?
- How can supplier performance be compared using a structured scorecard?
- Which inventory records may require replenishment attention?
- What is the status of procurement actions and NPI milestones?
- How can sourcing quotations be compared beyond quoted price alone?

## Workbook contents

| Worksheet | Purpose |
|---|---|
| `Start_Here` | Project guide and workbook navigation |
| `Master_Data` | Supplier and material reference data |
| `Procurement_Data` | Purchase requisition and purchase order analysis |
| `Sourcing_Analysis` | RFQ and supplier quotation comparison |
| `Supplier_Performance` | Quality inspection data and QCLDM scorecard |
| `NPI_Governance` | New Product Introduction milestone tracking |
| `Inventory_Logistics` | Stock position, replenishment and delivery fields |
| `Action_Tracker` | Issue ownership, status and escalation tracking |
| `Executive_Dashboard` | Summary KPIs and six charts |
| `Insights_KPI_Guide` | KPI definitions and interpretation guidance |
| `Dashboard_Data` | Supporting calculations for dashboard visuals |
| `Business_Impact` | Editable scenario assumptions and opportunity estimates |
| `Data_Quality_Controls` | Workbook validation checks |
| `Project_Insights` | Findings, business questions, recommendations and evidence boundaries |

## Key analytical areas

1. **Procurement spend:** spend by supplier, category, department and month.
2. **Supplier delivery:** comparison of promised and actual delivery dates.
3. **Incoming quality:** inspected and rejected quantities, rejection rate and defect categories.
4. **Supplier scorecard:** a designed Quality, Cost, Logistics, Delivery and Management (QCLDM) framework.
5. **Sourcing:** RFQ and quotation comparisons using price, lead time and compliance fields.
6. **Inventory:** stock balance against reorder and safety-stock reference levels.
7. **Governance:** NPI milestone status and procurement action ownership.

## Selected dataset observations

The current synthetic dataset has been analysed to produce the following portfolio observations. Recalculate the workbook in desktop Excel before relying on formula-driven dashboard values.

| Measure | Observed result |
|---|---:|
| Procurement spend | Approximately $25.78 million |
| Purchase order lines | 1,000 |
| Suppliers | 25 |
| RFQs | 100 |
| Supplier quotations | 200 |
| Quality inspection records | 100 |
| Weighted rejection rate | Approximately 5.88% |
| On-time delivery rate | 41.5% |
| NPI milestone records | 50 |

These are descriptive results from synthetic records, not industry benchmarks. Definitions and calculation logic should be checked in `Insights_KPI_Guide` and `Project_Insights`.

## Tools and techniques

- Microsoft Excel
- Structured tables and worksheet design
- Formula-based KPI calculations
- Data validation and quality checks
- Pivot-style analysis / aggregation
- Charts and executive dashboard design
- Supplier scorecard analysis
- Scenario analysis

## How to use the project

1. Download `workbook/Enterprise_Operations_and_Supply_Chain_Analytics.xlsx`.
2. Open it in Microsoft Excel desktop.
3. Press **Ctrl + Alt + F9** to force a full recalculation.
4. Review `Executive_Dashboard`, `Data_Quality_Controls` and `Project_Insights`.
5. Use `Insights_KPI_Guide` to understand metric definitions and `Business_Impact` to inspect the editable assumptions.

## Repository structure

```text
enterprise-operations-supply-chain-analytics/
├── README.md
├── .gitignore
├── workbook/
│   └── Enterprise_Operations_and_Supply_Chain_Analytics.xlsx
├── images/
│   └── executive-dashboard.png
└── docs/
    ├── data_dictionary.md
    ├── methodology.md
    ├── findings_and_recommendations.md
    └── limitations.md
```

## Author

**Afroz Hussain Shaik**  
B.Tech — Computer Science and Engineering  
Portfolio project: Procurement & Supply Chain Analytics

---
*This repository is intended for learning and portfolio demonstration. No confidential company information is included.*


## Dataset files

The `datasets/` folder contains the CSV source tables used in the workbook: suppliers, materials, purchase requisitions, purchase orders, RFQs, quotations, quality inspections, NPI milestones, inventory records and procurement actions. All records are synthetic and created for portfolio demonstration. See [`datasets/README.md`](datasets/README.md) for file-by-file record counts.
