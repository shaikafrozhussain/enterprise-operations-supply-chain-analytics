# Data Dictionary

This guide describes the major fields and subject areas represented in the workbook. Refer to the worksheet headers for the exact field names and calculated columns.

## Master_Data
- **Supplier fields:** Supplier ID, supplier name, category, country, region, status, contract status, lead time and payment terms.
- **Material fields:** Material ID, description, category, unit of measure, standard cost, criticality, reorder level and safety stock.

## Procurement_Data
- **Requisition fields:** PR ID/date, requester, department, material, requested quantity, required date, priority, approval status/date and approver.
- **Purchase order fields:** PO identifiers, supplier/material references, order quantities and values, order dates, promised/actual delivery dates and delivery outcomes (see full worksheet headers).

## Sourcing_Analysis
- RFQ identifiers and dates, material references, supplier quotation details, quoted price, quoted lead time, submission date, technical/commercial compliance, selected supplier and selection rationale.

## Supplier_Performance
- Inspection ID, PO ID, supplier ID, inspection date, quantity inspected/rejected, defect category, inspection result and corrective-action requirement. The worksheet also contains supplier scorecard calculations.

## NPI_Governance
- NPI project, material and supplier references; milestone name; planned and actual dates; status; owner; risk level; delay days and comments.

## Inventory_Logistics
- Material reference, opening stock, receipts, issues, closing stock, reorder level, safety stock, lead time, stock status, supplier and delivery-date fields.

## Action_Tracker
- Action ID, issue date, supplier/PO references, issue category and description, priority, owner, target/actual closure dates, status, escalation flag and snapshot ageing.

## Supporting worksheets
- **Dashboard_Data:** calculated summaries used by dashboard charts.
- **Insights_KPI_Guide:** metric definitions and interpretation.
- **Business_Impact:** editable scenario assumptions; scenario outputs are estimates only.
- **Data_Quality_Controls:** data integrity and calculation readiness checks.
- **Project_Insights:** observations, risks, recommendations and evidence boundaries.

**Important:** The dataset is synthetic. IDs and supplier names are fictional portfolio data.
