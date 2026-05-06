# SAP Upload Guide

## KOB1 — Internal Orders Cost Report

### Exporting from SAP

1. Run transaction `KOB1`
2. Enter your selection criteria (order range, date range, cost element)
3. Click **Execute** (F8)
4. Go to **List → Export → Local File**
5. Select **Spreadsheet** format → Save as `.xlsx` or `.csv`

**Alternative — Copy/Paste:**
- Select all rows in KOB1 output
- `Ctrl+Y` to select all
- `Ctrl+C` to copy
- Paste directly into the "Paste SAP data" textarea in the app

### Column Mapping

The app auto-detects and maps these SAP column names:

| SAP Label | Auto-mapped To | Required? |
|-----------|---------------|-----------|
| Order / Aufnr / WBS Element | `wbs_order` | ✓ For PR matching |
| Cost Element / Kstar | `gl_code` | |
| Name / Name1 | `vendor` | |
| Actual Costs / Betrag | `amount` | ✓ |
| Currency / Waers | `currency` | |
| Posting Date / Budat | `date` | |
| Document No / Belnr | `doc_num` | For dedup |
| Period / Poper | `month_num` | 1–12 |
| Text / Sgtxt | `notes` | |

### Deduplication

Records are deduplicated by **Document Number**. Re-uploading the same export will not create duplicate invoices.

---

## FAGLL03 — GL Line Item Display

### Exporting from SAP

1. Run transaction `FAGLL03`
2. Enter Company Code, GL Accounts, Posting Date range
3. Click **Execute**
4. Go to **List → Export → Spreadsheet**

### Clearing Document = Paid

If a line item has a **Clearing Document** (Augbl), it is automatically marked as `paid` in the system. This is the key field for reconciling actual payments.

### Column Mapping

| SAP Label | Auto-mapped To | Notes |
|-----------|---------------|-------|
| Document No | `doc_num` | Invoice number |
| Vendor / Lifnr | `vendor` | |
| Amount in LC | `amount` | Local currency amount |
| GL Account / Hkont | `gl_code` | |
| Cost Center / Kostl | `cost_centre` | Used for PR matching |
| Assignment / Zuonr | `wbs_order` | WBS or order reference |
| Posting Date / Budat | `date` | |
| Document Date / Bldat | `invoice_date` | |
| Due Date / Nfaell | `due_date` | |
| Clearing Document / Augbl | `clearing_doc` | Presence = paid |
| Text / Sgtxt | `notes` | |

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| "No data rows found" | Ensure the file has a header row + at least one data row |
| Amounts showing as 0 | Check for currency symbols or commas in amount column — the app strips these automatically |
| PR not matching | Verify the WBS/Order number in the PR matches exactly (case-insensitive) |
| Duplicate entries | Re-upload is safe — deduplication is by Document Number |
| Tab vs comma | Both are auto-detected from the first row |
