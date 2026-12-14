# Partner Lab fixtures (synthetic)

Synthetic CSV fixtures for the **SupplyRoutine Partner Lab** dev store (`supplyroutine-partner-lab.myshopify.com`), which is used to check partner feed compatibility in preview only.

Every SKU and quantity here is made up. These files contain no partner data, supplier data, private feed links or access tokens, and they don't touch the Cedarline demo files in this repository.

## Rules
- Preview only. Never Apply, never turn on automatic updates.
- Matching lab products are draft products titled `PL TEST - ...`. Stock at Shop location is 4 unless noted below.

## Lab products
| SKU | Lab setup |
|---|---|
| PL-POS | 4 at Shop location |
| PL-ZERO | 4 at Shop location |
| PL-BLANK | 4 at Shop location |
| PL-DUP | 4 at Shop location |
| PL-UNTRACKED | inventory not tracked |
| PL-NOLOC | no Shop location record; 2 at Lab Warehouse |
| PL-NOT-IN-STORE, PL-ROW-xx | not in the lab store (unmatched) |

## Fixtures and expected preview (Shop location, limits 20/50/50)
| File | Case | Expected |
|---|---|---|
| `baseline-unique.csv` | normal workflow, unique SKUs | PL-POS 4 → 12; PL-ZERO 4 → 0 (genuine zero); PL-NOT-IN-STORE skipped (unmatched); safety checks pass |
| `edge-cases.csv` | untracked, missing location record, blank quantity, unmatched | PL-POS 4 → 12; PL-BLANK skipped (invalid, empty); PL-UNTRACKED and PL-NOLOC behaviour recorded; PL-NOT-IN-STORE and PL-ROW-01–05 skipped (unmatched) |
| `duplicates.csv` | duplicate SKU | both PL-DUP rows held back (2 of 12 rows, under 20%); PL-POS 4 → 12 |
| `rowcount.csv` | feed row-count change | version 1 = 20 rows; version 2 = 8 rows (−60%), above the 50% drop limit, so the second preview should stop |
