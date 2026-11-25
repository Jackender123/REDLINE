# REDLINE Motorworks

REDLINE is a PHP/MySQL website and workshop management application for a performance car tuning and service shop. Customers can browse services, book appointments, manage their garage, follow repairs, view invoices, and contact support. Staff manage intake, technician assignments, inventory, repair costs, and payments.

The interface and monetary formatting use English and USD. Application dates use `Asia/Ho_Chi_Minh` (UTC+07:00).

## Requirements

- PHP 8.0 or later with PDO MySQL and mbstring; cURL for card checkout.
- MySQL or a compatible MariaDB installation.
- Apache with `mod_rewrite` and `.htaccess` overrides enabled. Laragon is suitable for local development.
- Node.js and npm only when rebuilding the Command Center utility stylesheet.

## Local setup

1. Configure Apache's document root to this repository's `www/` directory. Keep `tools/`, database backups, and private configuration outside the web root.
2. Start Apache and MySQL. Import [www/database/schema.sql](www/database/schema.sql) once for a new installation. The file creates and selects `redlinev1`, includes the current schema, and seeds the five roles. It does not create an Admin login.
3. Configure the database connection using the server environment variables below. Defaults match a local Laragon installation.
4. From the repository root, create the first administrator:

   ```sh
   php tools/create_first_admin.php
   ```

   Enter an email, full name, and password of 12-72 bytes. Password entry is visible in the terminal; alternatively supply `REDLINE_INITIAL_ADMIN_PASSWORD` through the process environment. The helper refuses to create another Admin if one already exists.
5. Open `/auth/login.php` under the configured application URL and sign in. Use **Staff & Team** to provision Receptionist, Technician, and Cashier accounts. Customers can register through `/auth/register.php`.

| Environment variable | Default | Purpose |
| --- | --- | --- |
| `REDLINE_DB_HOST` | `127.0.0.1` | MySQL host |
| `REDLINE_DB_PORT` | `3306` | MySQL port |
| `REDLINE_DB_NAME` | `redlinev1` | Application database |
| `REDLINE_DB_USER` | `root` | Database user |
| `REDLINE_DB_PASS` | Empty | Database password |
| `REDLINE_BASE_URL` | Auto-detected | Application URL prefix for subdirectory or proxy deployments |

Connection settings live in [www/config/database.php](www/config/database.php). Shared URL and timezone settings live in [www/config/config.php](www/config/config.php). The database connection also uses UTC+07:00 for MySQL session dates.

## Repository layout

```text
REDLINE/
|-- www/                         Apache document root
|   |-- index.php                Public homepage
|   |-- pages/                   Services, performance, fabrication
|   |-- auth/                    Shared login, registration, password recovery
|   |-- admin/                   Command Center and workshop management
|   |-- employees/               Technician workspace
|   |-- customer/                Customer portal and card checkout endpoints
|   |-- api/                     Endpoints grouped by resource
|   |-- config/                  Database and application settings
|   |-- includes/                Authentication and shared business logic
|   |-- assets/                  CSS, JavaScript, images, videos
|   |-- media/view.php           Authorized private photo delivery
|   |-- uploads/                 Runtime customer and workshop photos
|   |-- database/                Fresh schema and dated migrations
|   `-- tests/                   Static, behavior, and database checks
|-- tools/                       CLI helpers and Tailwind build tooling
|   `-- local/                   Ignored machine helpers and database backups
|-- deployment/                  Card sandbox deployment instructions
`-- README.md
```

Apache rules in `www/.htaccess` protect server-only directories and private uploads, and redirect legacy URLs. Saved `public/uploads/` paths remain readable through path normalization. New uploads, `tools/node_modules/`, and `tools/local/` are ignored by Git. Back up uploads alongside the database; preserve SQL backups in `tools/local/backups/`.

## Roles and entry points

All accounts use the `users` table and the same login form. `is_customer` identifies customer profiles, including staff who also have a customer profile. Walk-ins can have a profile without a login password.

| Role ID | Role | Destination relative to `www/` |
| --- | --- | --- |
| 1 | Admin | `admin/index.php` |
| 2 | Receptionist | `admin/appointments/list.php` |
| 3 | Technician | `employees/index.php` |
| 4 | Customers | `customer/index.php` |
| 5 | Cashier | `admin/invoices/list.php` |

The Admin landing page is **Overview / Command Center**. The former Operations Center has been removed. Customer support is managed at `admin/customers/list.php#customer-support`; Admin can reply and update tickets, and customers see replies in their portal.

## Booking and repair workflow

Public service pages are available to browse; submitting an appointment requires sign-in. Service choices are shared through `www/includes/service_catalog.php`. Customer bookings use profile and garage information and appear in the staff appointment workspace.

Online bookings create a linked repair order in the same transaction as the service request. Reopening a request reuses its existing order. This conversion does not approve the order, assign a technician, or confirm a requested visit time. Staff use **View / manage** in `admin/appointments/list.php` to inspect the order. Receptionists can prepare intake; Admin releases orders to technicians.

Technician assignment requires an approved shift for the current application date and attendance that is not absent. Workload warnings require a documented override; missing or unverifiable shifts block assignment. Unassigned orders stay out of the technician workspace.

Technicians record progress, inspections, photos, labor, and parts requests. Fulfilled parts requests use inventory selling prices and record stock movements. Handovers retain each technician's work session and accumulated charges. Admin reviews completed costs before invoicing; zero-cost approval requires an audit reason. Completed or invoiced orders require the appropriate reopen workflow for corrections.

Customer garage records and workshop vehicles share ownership links and service history. Active repairs block garage deletion. The customer portal reads workshop progress and refreshes the visible repair card every 15 seconds. Completed repairs remain ready for pickup until marked Delivered. Requested appointment times still require workshop confirmation; scheduling capacity is not a confirmed-slot system.

## Database upgrades

**Use `schema.sql` only for a new, empty installation. Never import it over a populated database.** Fresh installations already include the current schema and do not need the historical migrations below.

For an existing installation, stop application requests and back up the database and uploads. Apply only migrations needed by that installation, respecting the dependencies below. Select the intended database before importing SQL files.

| Migration in `www/database/migrations/` | Purpose and dependency |
| --- | --- |
| `20261110_unify_users.php` | Merge legacy `customers` and `portal_users` into `users` when those legacy tables exist |
| `20261112_customer_role.php` | Assign Customers role 4 and Cashier role 5 after identity unification |
| `20261115_workshop_updates.sql` | Workshop fields, inspections, parts, costs, shifts, and related upgrades |
| `20261116_consolidate_tables.php` | Merge catalog metadata into `parts` and remove retired empty tables |
| `20261118_operations_upgrade.sql` | Support tickets, replies, and booking preferences; still required even though the Operations Center page was removed |
| `20261118_direct_booking_orders.sql` | Direct booking order support; run after the operations upgrade |
| `20261119_technician_work_sessions.sql` | Preserve technician handovers and work-session cost attribution |
| `20261121_visa_checkout.sql` | Card payment attempt tracking |
| `20261121_vnd_to_usd.sql` | One-time conversion for databases that still contain VND amounts |

The dated PHP migrations default to a read-only preview. Review the preview before using `--apply`; `--database=NAME` selects a target database. For example:

```sh
php www/database/migrations/20261110_unify_users.php
php www/database/migrations/20261110_unify_users.php --apply
php www/database/migrations/20261112_customer_role.php
php www/database/migrations/20261112_customer_role.php --apply
php www/database/migrations/20261116_consolidate_tables.php
php www/database/migrations/20261116_consolidate_tables.php --apply
```

PHP migration helpers save full SQL backups under `tools/local/backups/` when applying changes. Identity migration also records ID mappings and expires existing sessions. Ambiguous identities and conflicting catalog mappings must be resolved before migration. MySQL DDL is not transactional; recovery requires the backup and matching application code.

After the direct-booking SQL upgrade, preview and backfill eligible historical requests that do not yet have a repair order:

```sh
php tools/migrate_booking_orders.php --dry-run
php tools/migrate_booking_orders.php --apply
```

This helper does not create a backup. Back up first and review any skipped requests; existing repair orders are reused and ambiguous customer matches are skipped.

The VND-to-USD script changes historical financial amounts in place. Read its instructions and choose an agreed conversion rate before running it. Its example rate is not a market quote. Never run it on a database that already stores USD.

## Payments and private uploads

Card checkout uses Stripe-hosted Checkout in test mode for outstanding USD repair invoices. Follow [Visa sandbox setup](deployment/VISA_SANDBOX.md) for private configuration, webhook setup, and test payments. Verified test payments update the selected invoice and ledger in the connected database, so use test invoices and a test database. Server verification is required before recording a card payment. Cash and bank payments require staff verification; VietQR graphics are informational.

Keep `redline-stripe.private.php` outside the document root and out of version control. Checkout reads private configuration from the directory immediately above the actual document root; server environment variables override those values.

Apache denies direct access to `www/uploads/`. Shared `app_url(...)` links route photos through `www/media/view.php`, which checks ownership and staff access. Configure equivalent protections on other web servers. PHP's built-in server ignores `.htaccess` and cannot validate these access rules.

Password recovery uses manual identity verification; automatic email reset links are not configured. Support tickets and replies stay in the signed-in portal.

## Rebuilding Command Center styles

The generated utility stylesheet is committed, so serving the PHP application does not require Node.js. After changing utility classes or the Tailwind theme:

```sh
npm --prefix tools ci --ignore-scripts
npm --prefix tools run build:css
```

Source files are `tools/command-center.css` and `tools/tailwind.config.cjs`. Commit the rebuilt `www/assets/css/command-center.utilities.css` with class changes. Custom theme and appointment styles live in `www/assets/css/index_management.css`.

## Verification

Run checks from the repository root. Examples of checks that do not require MySQL:

```sh
php www/tests/admin_without_operations_test.php
php www/tests/direct_booking_static_test.php
php www/tests/technician_handover_static_test.php
php www/tests/usd_english_static_test.php
php www/tests/visa_configuration_test.php
```

Integration checks cover fresh schema imports, upgrades, identity migration, garage sync, booking, inventory, and technician progress. Representative commands:

```sh
php www/tests/database_schema_test.php
php www/tests/customer_vehicle_sync_test.php
php www/tests/dashboard_booking_test.php
php www/tests/inventory_test.php
php www/tests/technician_progress_sync_test.php
```

Read each test's connection and fixture setup before running it. Database tests create disposable databases; several use local `127.0.0.1:3306` credentials `root` with an empty password rather than the application's environment settings. They require PDO MySQL and, where used, mbstring, plus permission to create and drop test databases. Some checks start temporary HTTP fixtures. `dashboard_booking_test.php --serve` keeps its fixture available for browser checks until Enter is pressed. Use Apache browser checks to verify redirects and private upload access in addition to PHP tests.
