# Rudraksha ERP Cloud Migration — Phase 1 Audit

Date: 2026-12-20
Target Supabase project: rudraksha-erp-india (ap-south-1)
Development branch: erp-cloud-development

## Safety boundary
- Existing Flutter app and its local SQLite database remain unchanged.
- No customer, payment, labour, vendor, or staff data has been uploaded.
- No Supabase tables or RLS policies have been created in this phase.
- No production deployment is enabled.

## Source reviewed
Uploaded Flutter project archive: rolling_metal_engineering(1).zip

Key files:
- lib/database/database_helper.dart
- lib/main.dart
- lib/services/auth_service.dart
- lib/services/google_sheets_service.dart
- lib/services/google_drive_backup_service.dart
- pubspec.yaml

## Findings
1. The app initializes DatabaseHelper before runApp and uses a local SQLite database.
2. The app's current lock/PIN and biometric code is device-local. It is not staff identity or server-side authorization.
3. Google Sheets integration is a separate sync feature; it does not establish a shared transactional database for multiple devices.
4. Google Drive backup/restore is not live multi-device synchronization.
5. Dependencies include sqflite, sqflite_sqlcipher, Google Sign-In, Google APIs, and local authentication. Supabase Flutter is not currently a dependency.
6. The GitHub repository inspected for this project currently contains website assets (index.html, README.md, images) rather than the Flutter source tree. The uploaded ZIP is therefore the authoritative Flutter source for this audit and has not been pushed to GitHub.

## SQLite domain tables identified
- quotations
- quotation_items
- bills_of_supply
- payments
- repair_quotations
- repair_quotation_parts
- customers
- suppliers
- income
- expense
- cash_book
- labour
- attendance
- labour_advance
- labour_payment
- follow_ups
- settings
- backup_log
- vendors
- vendor_transactions
- staff
- staff_attendance
- staff_advance
- staff_payments

The source contains repeated CREATE TABLE statements for some legacy tables/upgrade paths. The final PostgreSQL design must be based on the effective latest schema and every upgrade path, not a naive one-to-one conversion.

## Migration risks to resolve before data migration
- Preserve all existing integer IDs and foreign-key relationships, or provide a deterministic mapping strategy.
- Reconcile legacy duplicate table definitions and schema upgrades.
- Define company/workspace ownership and staff roles before enabling access.
- Enforce RLS on every exposed table; authenticated-only access is not sufficient without row-level authorization.
- Treat staff role as trusted server-controlled data, never user-editable user metadata.
- Design audit fields and created/updated timestamps.
- Validate financial totals and ledger consistency against a copy of existing data.
- Keep secrets out of Flutter and GitHub. Only publishable client key may be shipped in the app; secret/service-role keys must remain server-side.

## Next phase
1. Complete column, index, foreign-key, and upgrade-path inventory from database_helper.dart.
2. Draft PostgreSQL schema and role model.
3. Review the draft before applying any DDL to Supabase.
4. Build a reversible/verified data migration plan from SQLite.
5. Only then integrate Supabase into a separate Flutter development branch.

