# Dataset files

These CSV files are source tables used by the Excel portfolio workbook. They were exported from its synthetic FY2025 dataset so reviewers can inspect records independently.

**Important:** This is simulated portfolio data, not confidential company data or real supplier information. Formula-driven KPI/derived columns remain calculated in Excel and are intentionally not duplicated as blank CSV fields.

| File | Records | Contents |
|---|---:|---|
| `suppliers.csv` | 25 | Supplier reference master |
| `materials.csv` | 50 | Material reference master |
| `purchase_requisitions.csv` | 200 | Purchase requisition records |
| `purchase_orders.csv` | 1000 | Purchase order line records; calculated fields remain in Excel |
| `rfqs.csv` | 100 | Request-for-quotation records |
| `supplier_quotations.csv` | 200 | Supplier quotation responses and selection information |
| `quality_inspections.csv` | 100 | Incoming quality inspection records |
| `npi_milestones.csv` | 50 | New Product Introduction milestone records |
| `inventory_records.csv` | 100 | Inventory and delivery records |
| `procurement_actions.csv` | 100 | Procurement issue and action tracker records |

See `../docs/data_dictionary.md` for field descriptions and `../docs/methodology.md` for calculation logic.