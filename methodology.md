# Methodology

## 1. Project approach

The workbook follows an analytics workflow: organise reference data, review transactional records, calculate operational measures, validate data, summarise findings and communicate recommendations.

## 2. Analysis sequence

1. **Reference data:** use supplier and material identifiers to support consistent analysis.
2. **Procurement:** examine requisition and purchase order activity, value and delivery dates.
3. **Sourcing:** compare quotations using commercial and technical compliance, quoted price and lead time.
4. **Quality:** calculate rejected quantity relative to inspected quantity and review defect categories.
5. **Supplier performance:** use the workbook's designed QCLDM scorecard as a comparative portfolio framework.
6. **Inventory:** compare calculated stock position with reorder and safety-stock reference values.
7. **Governance:** monitor NPI milestones and action status/ownership.
8. **Communication:** present selected KPIs and charts on the executive dashboard.

## 3. KPI definitions

- **Procurement spend:** sum of purchase-order line values in the included dataset.
- **On-time delivery rate:** deliveries recorded as on time divided by deliveries with a delivery outcome.
- **Weighted rejection rate:** total rejected quantity divided by total inspected quantity.
- **NPI milestone completion:** completed milestones divided by total milestone records.
- **Action status:** count of actions by recorded status; overdue ageing uses the workbook's fixed reporting snapshot.
- **QCLDM:** a designed composite scorecard in this portfolio workbook, not an externally certified supplier rating.

Use the formulas in the workbook and the KPI guide as the final reference for exact implementation.

## 4. Reporting snapshot

Some ageing and status calculations use a fixed **31 December 2025** reporting snapshot so that results are reproducible rather than changing every day.

## 5. Validation

The `Data_Quality_Controls` worksheet includes checks for record counts, key completeness, numeric validity, date logic, quantity reconciliation and supporting record counts. Recalculate formulas in desktop Excel before publishing screenshots or quoting dashboard outputs.
