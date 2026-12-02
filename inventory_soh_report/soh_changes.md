# SOH report: what was changed in the code

## Everything created and fixed

| # | Functionality | What it does | Created / Fixed | Main files |
|---|---|---|---|---|
| 1 | Weekly count cycle | One open week at a time. Opening = stock when the week started. | Created | `models/soh_week.py` |
| 2 | Upload Physical Inventory wizard | Download the sheet, upload it, Check File, then Confirm. | Created | `wizard/soh_physical_inventory_wizard.py` |
| 3 | Stock correction on Confirm | Sets Odoo stock to the count with a standard inventory adjustment. Decrease takes the oldest lot first, increase goes to the newest lot. | Created | `wizard/soh_physical_inventory_wizard.py` |
| 4 | File checks on upload | Rejects wrong files, changed IDs, duplicate rows, text or negative values, non-storable products and old-week files. Nothing is saved on error. | Created | `wizard/soh_physical_inventory_wizard.py` |
| 5 | Close Week | Freezes the report into history and starts the next week. The button shows only after an applied upload. | Created | `models/soh_week.py`, `static/src/js/soh_report_list_controller.js` |
| 6 | SOH Weekly History | Closed weeks only, opened with the History button. | Created | `views/soh_week_views.xml` |
| 7 | SOH History by Product | Opened with the By Product button. Shows only rows with a variance, with filters and Group By. | Created | `views/soh_history_by_product_views.xml` |
| 8 | SOH Upload Log | Keeps every upload, including rejected files. | Created | `models/soh_upload.py`, `views/soh_upload_log_views.xml` |
| 9 | Produced in Ideal SOH | Counts MO output. Ideal = Opening + Purchased + Produced - Consumption - Return - Wastage. The column is hidden in the list. | Created | `models/inventory_soh_report.py` |
| 10 | Actual SOH, Variance, Value | Actual = uploaded count (0 until counted). Variance and Value only for counted products. | Created | `models/inventory_soh_report.py` |
| 11 | FG and RM only | No Retail, Service or archived products in the report. | Created | `models/inventory_soh_report.py`, `models/soh_week.py` |
| 12 | Consumption$ column | Consumption x Cost. | Created | `models/inventory_soh_report.py`, views |
| 13 | Download pre-filled with Ideal SOH | Physical Inventory column starts with the Ideal SOH. It is blank for products that don't track stock. | Created | `wizard/soh_physical_inventory_wizard.py` |
| 14 | Type of Product column in download | Raw Material or Finished Good, replacing the UoM column. | Created | `wizard/soh_physical_inventory_wizard.py` |
| 15 | Outgoing Inventory filter | Shows only products that had consumption. | Created | `views/inventory_soh_report_views.xml` |
| 16 | Value calculation | Now uses the product's own Cost, not COG Before Sale. | Fixed | `models/inventory_soh_report.py` |
| 17 | 3 decimal display | Quantities no longer round to whole numbers on screen. | Fixed | `views/inventory_soh_report_views.xml` |
| 18 | Gram products shown in kg | Products whose UoM is g are shown in kg. | Fixed | `models/inventory_soh_report.py` |
| 19 | kg products used in grams (1000x error) | Every move is converted to the product's own unit first, so Opening, On Hand, Ideal SOH, Excel and upload are correct. | Fixed | `models/inventory_soh_report.py` |
| 20 | Value and Consumption$ cost unit | Quantity and cost are now in the same unit, so no 1000x error. | Fixed | `models/inventory_soh_report.py` |
| 21 | Single-company access error | Download and Check File work with one company selected. | Fixed | `wizard/soh_physical_inventory_wizard.py` |
| 22 | Archived products in history | History lines match the report row for row. | Fixed | `models/soh_week.py` |
| 23 | Upgrade error on production | `home_kouzina_sales` added to the module's `depends`. | Fixed | `__manifest__.py` |
| 24 | COG Before Sale | Now equals the product's own Cost. | Fixed | `home_kouzina_sales/models/product.py` |

## 1. `models/inventory_soh_report.py` (the report's SQL view)

**Problem:** products kept in kg but used in a BOM in grams (e.g. Red chilli, Chana Dal) showed Opening, On Hand and Ideal SOH 1000 times too small, and uploading a count multiplied their stock by 1000.

**What changed in the code:**

- **Purchased, Return, Produced:** `SUM(sm.quantity)` is now `SUM(sm.quantity / mu.factor * pu.factor)`.
- **Consumption** (customer deliveries, customer returns, MO components): `sm.quantity` is now `sm.quantity / mu.factor * pu.factor` in all three parts.
- **Wastage:** `SUM(ss.scrap_qty)` is now `SUM(ss.scrap_qty / su.factor * pu.factor)`.
- **New joins** in those queries to get the units: `mu` = the move's UoM, `su` = the scrap's UoM, `pu` = the product's own UoM (via `product_product` and `product_template`).
  Net effect: every quantity is converted to the product's own unit before it is added up (300 g on a kg product counts as 0.3).
- **Removed** the `gram_products` block and its `LEFT JOIN gram_products gp`. It marked any product with a single gram move as a "gram product".
- **`kg_factor` and `uom_display`:** the `WHEN gp.product_id IS NOT NULL` branches are removed. Now only products whose UoM is `g` are divided by 1000 and shown as kg. Everyone else keeps factor 1.
- **`cost_qty_factor`:** the CASE (g gives 1, gram product gives 0.001, else 1) is replaced by a plain `1`, because quantities are already in the product's unit.
- The comment at the top of the file was updated to match.

**After this change:** report, Excel and Odoo stock agree (2 kg minus 600 g = 1.4 everywhere). Piece products and real gram products (like Jeera) look the same as before.

**Needs:** a server restart and `-u inventory_soh_report`, because the report is a database view.

## 2. `wizard/soh_physical_inventory_wizard.py` (Download Inventory Excel)

Two lines changed:

- In `COLUMNS`: `('UoM', 10)` is now `('Type of Product', 18)`.
- In the row loop: `sheet.write_string(r, 3, row.uom_display or '')` is now `sheet.write_string(r, 3, row.product_category_type or '')`.

**After this change:** the file is ID (hidden), SKU, Product, **Type of Product**, Physical Inventory. The new column shows Raw Material or Finished Good. The UoM column is gone. Physical Inventory stays in the same place, and upload is not affected (it finds columns by header name).

## 3. Earlier changes (already in the git folder)

- `__manifest__.py`: `home_kouzina_sales` added to `depends` (fixes the upgrade error on production).
- `home_kouzina_sales/models/product.py`: `_compute_cog_before_sale` now depends on `standard_price` only and sets `cog_before_sale = standard_price`. It used to add the labelling and packaging product costs.

## Not changed

- `mo_raw_material_consumption` still has the old "any gram move means gram product" rule, so it can differ from this report.
- The wizard help text and the docstring in `soh_physical_inventory_wizard.py` still say "UoM".
- Closed weeks keep their old numbers. Only the open week and later weeks use the fix.
