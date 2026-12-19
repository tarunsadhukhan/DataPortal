# How the daily cash / outsider payment tables are updated

Covers two tables in the `EMPMILL12` schema:

| Table | Holds | Short name here |
|---|---|---|
| `tbl_daily_cash_outsider_payment_production` | Per worker, date, shift and designation: production, target, and the rate earned | **production table** |
| `tbl_daily_cash_outsider_payment` | Per worker, date, shift and designation: hours, rate, TA and amount payable | **payment table** |

Both are filled only when a user clicks **Process** on the page below. No database trigger, stored
procedure or event refers to either table (checked 16-Dec-2026).

`Reports_hrms.php` **does not write** to either table. It only displays the payment table (report 682).

## Summary

Page: `application/views/other_data_entry/holiday_att_incn_process.php`, "Data For" dropdown.

```mermaid
flowchart TD
    A["Attendance, doff and winding data"] --> S1
    S1["Step 1: option 25, Process"] --> P[("production table")]
    P -. "row must exist" .-> S2["Step 2 (optional): option 25, Update rate"]
    S2 --> R[("outsider_rate_approve")]
    A --> S3["Step 3: option 14, Process"]
    O[("tbl_occupation_rate")] --> S3
    P -- prod_rate --> S3
    R -- rate_approve --> S3
    S3 --> T[("payment table")]
    T --> V["Report 682 in Reports_hrms.php"]
```

**Run the steps in this order.** Step 3 copies rates from steps 1 and 2 at the moment it runs. If
step 1 or 2 is repeated later, step 3 must be run again for that date.

| Step | User action | Controller | Model | Writes |
|---|---|---|---|---|
| 1 | Option 25 "Daily Outsider Production(EJM)" → **Process** | `Ejmprocessdata::oattprdprocess` | `Ejmallprocessdata::oattprdprocess` | production table |
| 2 | Same popup → EB No, Shift, Rate → **Update** | `Njmwagesprocess::updtrates` | none (SQL is in the controller) | `outsider_rate_approve` only |
| 3 | Option 14 "EJM Cash/Outsider Daily Payment prepartion" → **Process** | `Data_entry::holidayprocessdata` | `Loan_adv_model::updateholidayaData`, `$holget==14` | payment table |

## Step 1: production table

Code: `application/models/Ejmallprocessdata.php`, lines 7-676. Input: one date, plus the company from
the session.

**1a. Clear the date.** Old rows are kept but switched off:

```sql
update EMPMILL12.tbl_daily_cash_outsider_payment_production
set is_active=0 where prod_date = '<date>' and is_active=1
```

**1b. Insert new rows**, one query per worker group. Except for the T2151 query, only workers whose
EB No starts with `T` are included. Contractor 10 is JHAJI.

| Group | Designation IDs | Contractor | Production from | Target met | Target missed |
|---|---|---|---|---|---|
| Piecer | 51, 196 | 10 | `tbl_doffdata_all_calc` (frames from `daily_ebmc_attendance`) | 520 | 390 |
| Sliver feeder | 52, 197 | 10 | same | 520 | 390 |
| Bobbin coolie | 53, 198 | 10 | same | 520 | 390 |
| Spinner | from attendance; no ID filter | 10 | `tbl_doffdata_all_calc` by `eb_id` | 600 | 490 |
| Winder | 199, 200, 201, 202, 330 | 10 | `tbl_winding_daily_spell_update_data` | 520 | 390 |
| Winder | same | any other | same | 520 | 400 |
| Spreader, carding, drawing | 11, 12, 28-30, 32, 33, 35, 37-42, 44-47, 604, 605 | 10 | none (0 against a target of 0) | 520 always | n/a |
| EB No T2151 | any | 10 | none (0 against a target of 0) | 520 always | n/a |

Three more queries are in the file but **disabled** (`query()` is commented out): spinners of other
contractors, designations 55/56, and designation 57.

**Targets per 8 hours**, hard-coded at the top of the function and scaled to the hours worked:

| Yarn count | Spinning group | Winding |
|---|---|---|
| up to 12.99 (spinner query: below 12.99) | 261 | 277 |
| 13 to 15.99 | 363 | 330 |
| 16 and above | 394 | 362 |

**Columns written**

| Column | Value |
|---|---|
| `eb_id`, `dept_id`, `desig_id` | Worker, and the department and designation worked |
| `prod_date`, `prod_shift` | Date; first letter of the spell (A, B or C) |
| `production`, `targt_production` | Actual and target |
| `rate_type` | 1 = target met, 0 = missed |
| `prod_rate` | Rate per 8 hours from the table above. **The only value step 3 uses** |
| `prod_amount` | `prod_rate / 8 x hours`. Shown in the Excel download, not used for payment |
| `is_active` | 1 |

A C-shift spell of 7.5 hours is counted as 8.

## Step 2: manual rate approval (optional)

Code: `updtrates()` in `application/controllers/Njmwagesprocess.php`.

1. Finds the worker by EB No.
2. Requires a production-table row with a rate above 0 for that worker, date and shift. Otherwise it
   returns "No Production Data for ..." and saves nothing.
3. Switches off any earlier approval for that worker, date and shift in `outsider_rate_approve`.
4. Inserts the new approved rate there.

Neither payment table changes at this point. The new rate takes effect when step 3 is run.

## Step 3: payment table

Code: `application/models/Loan_adv_model.php`, lines 318-452. It uses the page's **From Date only**;
To Date and Pay Scheme are ignored, so each date needs its own run.

**3a. Clear the date** for the session company (`is_active=0`).

**3b. Insert one row** per worker, department, designation and shift, from
`view_proc_att_leave_holiday`. A worker is included when all of these hold:

- EB No starts with `T`
- attendance type is `R`, `O` or `C`
- `tbl_worker_sublocation_table.daily_others_pay_duration = 'T'`
- an active official-details record exists

The starting rate is the `tbl_occupation_rate` rate if the worker's contractor matches `contac_id`;
otherwise `worker_master.cash_rate`. Amount is `round(rate x hours / 8, 0)`.

**3c. Overwrite the rate and amount.** These run in order, so the last match wins:

| Order | Source | Matched on | Amount |
|---|---|---|---|
| 1 | `tbl_occupation_rate` where `prod_calc` is 0 or null | date, designation | rounded |
| 2 | production table `prod_rate` (active rows) | worker, date, shift, designation | rounded |
| 3 | `outsider_rate_approve.rate_approve` (active rows) | worker, date, shift | **not rounded** |

So the priority is: **approved rate > production rate > occupation rate > cash rate.**

**3d. Set TA.** For contractor 10 only, `oth_rate = round(hours / 8 x 30, 0)`. It is stored separately
and is not added to `amount`.

### Example1

A contractor 10 winder (designation 199) works 8 hours in shift B and misses the target.

| Point in the process | Rate | Amount |
|---|---|---|
| 3b insert (occupation rate) | 390 | 390 |
| Production rate, target missed | 390 | 390 |
| Approved rate of 450 entered in step 2 | 450 | 450 |
| TA (`oth_rate`) | | 30, held separately |

## Where the payment table is read

Report submenu **682** in `application/controllers/Reports_hrms.php`, through
`Daily_cash_outsider_payment_module`. It selects active rows for one `pay_date` and company.

- `ajax_list_report_682()` (line 289): on-screen list
- the `submenuId==682` print branch (line 1152): print view
- `outsiderdailypayexcel()` (line 2413): Excel pay sheet, also used by submenu 694

## Known issues and risks

Found by reading the code; none has been changed.

1. **Success is always reported.** `oattprdprocess` and `holidayprocessdata` return `success: true`
   whatever happened. Check the report or the table after processing.
2. **No transaction.** Rows are switched off before the new ones are inserted. If an insert fails, the
   date is left with missing rows until it is processed again.
3. **Company handling is inconsistent.** Step 3 clears by session company but always inserts
   `company_id = 2` (The Empire Jute Co Ltd). Step 1 clears the date for every company; the production
   table has no company column. Run both only while logged in to company 2.
4. **The 3c updates do not check `is_active` or company**, so they also change the rates on old,
   switched-off rows for that date. Those rows are not a reliable history.
5. **Occupation rates with `prod_calc` 0 or null apply to every contractor** and replace the worker's
   own cash rate. This update also ignores `tbl_occupation_rate.is_active`.
6. **An approved rate applies to all of the worker's designations in that shift**, because step 2 does
   not save `desig_id`.
7. **`prod_amount` is overstated for spinners on more than one frame**, since hours are added once per
   frame (stored rows show 1125 at a rate of 600). Payment is unaffected, as it uses `prod_rate`.
8. **The Update button handler is bound twice** (view lines 4775 and 4935), so one click sends two
   requests.
9. **Rates, targets and designation lists are hard-coded.** Changing one means editing
   `Ejmallprocessdata.php`.

## Data status on 16-Dec-2026

| Table | Latest active date |
|---|---|
| `EMPMILL12` production table | 31-Dec-2025 |
| `EMPMILL12` payment table | 15-Jul-2026 (only a few rows per month since Jan 2026) |
| `sls.tbl_daily_cash_outsider_payment_production` | 15-Dec-2026 |
| `sls.daily_cash_outsider_payment` | 16-Dec-2026 |

Current data is in the `sls` tables, which are written by the VoWERP3 backend (`vowerp3be`,
`src/hrms/ejmWagesData.py` and `src/hrms/cashHands.py`), not by DataPortal. For recent dates, check
there first.

## Checking one date

```sql
select p.eb_id, p.shift, p.desig_id, p.working_hours, p.rate, p.amount, p.oth_rate,
       r.prod_rate, a.rate_approve
from EMPMILL12.tbl_daily_cash_outsider_payment p
left join EMPMILL12.tbl_daily_cash_outsider_payment_production r
       on r.eb_id = p.eb_id and r.prod_date = p.pay_date and r.prod_shift = p.shift
      and r.desig_id = p.desig_id and r.is_active = 1
left join EMPMILL12.outsider_rate_approve a
       on a.eb_id = p.eb_id and a.app_date = p.pay_date and a.app_shift = p.shift
      and a.is_active = 1
where p.pay_date = '2025-11-15' and p.company_id = 2 and p.is_active = 1;
```

`rate` should equal `rate_approve` if present, otherwise `prod_rate` if present. If it does not,
step 1 or 2 was run after step 3: run step 3 again.
