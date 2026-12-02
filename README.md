# Fieldnote IFMS

A PHP 8+ / MySQL Integrated Farming Management System. The existing farmer/authentication phase is extended with land parcel management, crop cultivation, allocation validation, activity/finance histories, livestock management, and poultry production.

## Requirements

- XAMPP with PHP 8+, MySQL, PDO MySQL, and Apache
- Node.js and npm (used only to install/copy local frontend assets)

The checked environment has PHP 8.3.36 with `PDO` and `pdo_mysql` enabled, and XAMPP Apache/MySQL binaries at `C:\xampp`. npm is present. No MCP server configuration was found in the checked VS Code User settings; no Figma, filesystem, image-analysis, or Playwright MCP tools were exposed in this session. The built-in workspace and browser tools are the available alternatives.

## Setup

1. Start MySQL in XAMPP.
2. On a fresh installation, import `database/schema.sql` in phpMyAdmin or run it with the MySQL CLI to create the separate `ifms_new` database and its original tables. The existing `ifms` database is left untouched.
3. Apply the additive land/crop migration to an existing `ifms_new` database:

   ```powershell
   Get-Content database\land_crop_migration.sql -Raw | C:\xampp\mysql\bin\mysql.exe --protocol=TCP --host=127.0.0.1 --user=root
   ```

   It creates five new tables without dropping or rebuilding existing data. The migration is safe to re-run.
4. Apply the additive land allocation migration:

   ```powershell
   Get-Content database\land_allocation_migration.sql -Raw | C:\xampp\mysql\bin\mysql.exe --protocol=TCP --host=127.0.0.1 --user=root
   ```

   It adds parcel metadata and draft support, permits the approved land details to be entered after allocation, and increases parcel area precision. Existing parcel and allocation records are preserved; the migration is safe to re-run.
5. If your local MySQL credentials differ from XAMPP defaults, copy `config.local.example.php` to `config.local.php` and edit the connection settings. The local config is ignored by git. `IFMS_DB_HOST`, `IFMS_DB_PORT`, `IFMS_DB_NAME`, `IFMS_DB_USER`, and `IFMS_DB_PASSWORD` environment variables are also supported.
6. Apply the additive livestock and poultry migration to `ifms_new`:

   ```powershell
   Get-Content database\livestock_poultry_migration.sql -Raw | C:\xampp\mysql\bin\mysql.exe --protocol=TCP --host=127.0.0.1 --user=root
   ```

   This creates livestock/poultry registers and production history tables without changing existing records. It is safe to re-run.
7. Apply the additive fish, waste, land-expense, and finance migration:

   ```powershell
   Get-Content database\fish_waste_finance_migration.sql -Raw | C:\xampp\mysql\bin\mysql.exe --protocol=TCP --host=127.0.0.1 --user=root
   ```

   This creates fish pond/stock/feed/harvest, waste conversion, and land expense tables, and adds actual production revenue/expense fields. It is safe to re-run and targets only `ifms_new`.
8. Apply the additive System Management migration:

   ```powershell
   Get-Content database\system_management_migration.sql -Raw | C:\xampp\mysql\bin\mysql.exe --protocol=TCP --host=127.0.0.1 --user=root
   ```

   It adds account status and last-login fields plus role, permission, settings, activity-log, and backup metadata tables. It preserves existing user and farm records and is safe to re-run.
9. Install and copy frontend dependencies:

   ```powershell
   npm install
   npm run assets
   ```

   Bootstrap, Bootstrap Icons, Chart.js, and SweetAlert2 are served locally from `public/vendor/`.
10. Create the first administrator from a terminal:

   ```powershell
   C:\xampp\php\php.exe scripts\create-admin.php
   ```

   The password must be at least 12 characters. If users already exist but there is no administrator, the script can promote an active staff account only after verifying its current password and an explicit `PROMOTE` confirmation. It never automatically changes an existing account's role. Staff accounts can then be created from the sign-in page. Public registration only creates the limited `staff` role.
11. Configure Apache's document root to `D:\intergate forming 1\public`, or use PHP's development server for local preview:

   ```powershell
   C:\xampp\php\php.exe -S 127.0.0.1:8000 -t public
   ```

   Open `http://127.0.0.1:8000`.

## Phase-one behavior

- Dashboard indicators and the six-month chart are computed from MySQL farmer and transaction records. An empty database intentionally shows zero values; no dashboard demo data is hardcoded.
- Farmer management supports database-backed search, status and district filters, allow-listed sorting, pagination, view, edit, and confirmed deletion.
- The four farmer form cards contain exactly 18 fields: personal details (6), address and location (5), farm profile (5), and registration (2). Aadhaar and additional-information sections are excluded.
- Farmer data uses prepared statements, server-side validation, CSRF tokens, escaped output, password hashing, authenticated sessions, and role checks.

## Land and crop management

- Land Management has parcel and per-farmer allocation tabs, database-backed search and filters, pagination, parcel detail/edit/delete, a land summary chart, and owned/allocated/remaining totals.
- The parcel allocation workflow separately captures farmer, parcel name, survey number, area, and area unit. `farmers.land_area_hectares` is the authoritative farmer ownership limit; the combined area of a farmer's parcels cannot exceed it. Parcel area is stored in hectares, and acres are converted using `1 acre = 0.40468564224 hectares`.
- Add Land Details contains only four sections: Irrigation & Resources, Land Location, Land Ownership, and Additional Notes. Farmer, parcel name, and parcel area are not inputs on this form; Land Information and Soil Information sections are not included.
- Crop Management reports database-derived counts and area, upcoming harvest, crop cultivation, progress estimates, search/filters, pagination, timeline, area summary, and area distribution. Crop name choices come from existing cultivation records; users may enter a new crop.
- Crop plans require a parcel owned by the selected farmer. Active planned/growing area is reserved in `land_allocations`; parcel-row locks and transactions enforce capacity during create/edit. Harvested/cancelled plans release their allocation while retaining history. Crop activities and crop-specific income/expenses are persisted in their own related tables.
- Crop status progress is based on the database sowing/expected-harvest dates (planned/cancelled = 0%, harvested = 100%, growing is date-derived up to 99%); it is an estimate, not a measured agronomic observation.
- Expected production is displayed in kilograms. Historical and future crop records are stored, but only Planned and Growing records reserve area.

## Livestock and poultry management

- Livestock records are linked to authorized farmers and include species/breed, group count, acquisition and health details, costs, and per-animal milk estimates. Purchase totals and applicable cattle/buffalo milk estimates are calculated in the browser and validated/calculated again on the server.
- Daily cattle/buffalo milk output is entered separately as an actual dated production record; saving or editing a livestock estimate does not create or overwrite production history. A second entry for the same group/date updates that day's record.
- Livestock dashboards, health summaries, six-day milk production charts, search/filters, pagination, and CSV inventory/health reports are based on authorized database records.
- Poultry units track starting bird/female counts, feed, health, investment, and expected revenue. Monthly feed cost is calculated from daily feed quantity × feed cost per kilogram × 30 on both client and server.
- Poultry production entries record actual dated egg/meat/other production, mortality, sales, and received revenue. Transactions and row locks prevent concurrent bird removals from exceeding starting stock; forecast revenue remains separate from recorded income.
- Livestock and poultry records are scoped to farmers created by the signed-in staff user; administrators can access all farmers. Animal and production history tables are added by the migration above.
- Livestock milk entries can store actual sale price/revenue and actual operating costs; poultry production can store actual operating expenses alongside received revenue. Forecast values remain excluded from cash reports.

## Fish, waste, finance, and analytics

- Fish Farming tracks farmer-owned ponds and stock batches, actual daily feed entries, and harvest count/weight/sales/costs. Remaining fish are derived from stocked quantity minus harvest history; a batch with feed or harvest history is protected from deletion.
- Same-day fish feed records are upserted by stock/date. Harvest writes lock the stock record and reject quantities greater than remaining fish. Planned feed cost and target yield are forecasts, not actual expenses or income.
- Fish dashboards include pond, species, status, farmer and search filters, remaining-stock distribution, monthly feed-use and harvest trends, and a stock summary dialog.
- Waste & Resources records generated material, conversion process, product output, incurred costs, estimated resource value, and actual revenue received. Estimated resource value is displayed as an estimate and never counted as cash income. Records support edit, confirmed delete, detail view, and a summary dialog.
- Land operating expenses are linked to an authorized active parcel. Income & Expense is a read-only, source-linked aggregation of crop, land, livestock, poultry, fish, waste, and legacy transaction records. It does not mirror source records into `financial_transactions`, avoiding duplicate cash events.
- Financial Reports supports date, farmer, and activity filters; income/expense, monthly, crop, and profit/loss views; direct PDF downloads; and Excel-compatible SpreadsheetML `.xls` downloads. Manual printing is a separate user-initiated view.
- Reports & Analytics has live Total Land, Total Crops, Total Livestock, Total Poultry, and Total Fish Stock cards, with Farm Performance, Production Analysis, Expense Analysis, and Trend Analysis views. Livestock, poultry, fish, and waste production outputs use saved production records. Crop-wise values are labeled expected forecasts because the current crop schema does not record measured harvest quantities.
- New farming data is scoped to farmers created by the signed-in staff user; administrators can access all farmers. Additive fish/waste/finance schema changes are defined in `database/fish_waste_finance_migration.sql`.
- Bootstrap, Bootstrap Icons, Chart.js, and SweetAlert2 are reused from the project's local vendor assets; no new frontend dependencies are required.
- All five new modules use actual database records. Empty datasets display empty states rather than fabricated values.
- The legacy Dashboard, Farmer Management, land/crop, livestock, poultry, and authentication routes remain available.

## System Management

- The five System Management pages provide a user directory and account CRUD, built-in Administrator/Staff roles with staff permission controls, timezone and user-page-size settings, private data backups with merge-only restore, and searchable activity logs.
- Account status is checked on every authenticated request. Deactivating or removing an account cannot delete its farmer or farming records; at least one active administrator must remain.
- System Management routes require the additive `database/system_management_migration.sql` migration and are explicitly limited to the `ifms_new` database. Backup files are stored under `storage/backups`, outside the public web root, and are checked against their recorded SHA-256 digest before download or restore.
- Restore adds missing rows only. It preserves current rows, rejects incompatible schemas or conflicting unique records, and runs in a database transaction.
- Existing accounts are not automatically promoted. When the database contains staff users but no administrator, use `scripts/create-admin.php` from the terminal and authenticate the intended active staff account before confirming promotion.

## Schema relationships

- `farmers.created_by` references `users.id` and is set to `NULL` if the user is removed.
- `financial_transactions.farmer_id` optionally references `farmers.id` and is set to `NULL` when a farmer is removed.
- `financial_transactions.created_by` optionally references `users.id` and is set to `NULL` when a user is removed.
- `land_parcels.farmer_id` references `farmers.id`; land records cannot be deleted while referenced allocation history remains.
- `land_allocations` references both its parcel and its parcel owner through a composite foreign key. Its active area is the capacity reservation source for planned/growing crops.
- `crop_cultivations.allocation_id` is unique, linking each cultivation to one land allocation. `crop_activities` and `crop_financial_entries` reference that cultivation and cascade only when the cultivation is deliberately deleted.
- `system_role_permissions` connects built-in roles to the system permission catalogue. `system_settings`, `system_activity_logs`, and `system_backups` retain their actor references with `ON DELETE SET NULL`, preserving the system records if an account is removed.

## Design research and measurement notes

The four land/crop reference images and their extracted design data were not exposed in the current attachments or workspace. The implementation uses the existing shared sidebar/header and the supplied agriculture palette, serif headings, sans-serif body, card/table/form patterns, and responsive breakpoints. Land/crop-specific card dimensions, margins, table widths, typography and chart sizing are design estimates; no reference-pixel measurements or screenshot comparison are claimed.

## MCP and validation notes

The checked VS Code User settings and workspace `.vscode` paths contained no MCP server configuration. The tool discovery exposed GitHub MCP tools (unrelated to this local project) and the integrated browser/Playwright tool, but no configured Figma, image-analysis, filesystem, or database MCP server was available. Browser verification used the integrated browser tools; database inspection and migrations used the local XAMPP MySQL CLI.

## Validation

Run PHP syntax checks on changed PHP files with `C:\xampp\php\php.exe -l <file>`. A real database-backed smoke test requires XAMPP MySQL to be running and the schema imported.
