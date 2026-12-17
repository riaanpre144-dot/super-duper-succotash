# MineSafe Pro — Flutter starter v1.0.4 (Android CI preparation)

MineSafe Pro is a South African mining health and safety management app starter using Flutter, Supabase and SQLite. Branding: Industrial Navy `#14283A` and Safety Gold `#F2BD48`.

## Included in this build
- Email/password authentication foundation using Supabase Auth
- Company registration through the protected `create_company` RPC
- Company membership listing and company/site setup screen
- Site registration for surface, underground and other operations
- Initial screens for inspections, risk assessments, incident reporting and corrective actions
- SQLite offline draft queue with retry/error tracking
- Offline equipment register with asset-number uniqueness
- Safety records linked to an active company and mine site before saving

## Run locally

Install the Flutter SDK and Android tooling compatible with the pinned CI Flutter version, then from this directory run. This starter does not yet include a generated `pubspec.lock`; generate it with `flutter pub get` and commit it before treating dependency resolution as reproducible:

```bash
flutter pub get
flutter analyze
flutter run --dart-define=SUPABASE_URL=https://YOUR_PROJECT.supabase.co --dart-define=SUPABASE_ANON_KEY=YOUR_ANON_OR_PUBLISHABLE_KEY
```

Use the Supabase **anon/publishable** key only. Do not put a service-role key in the app, source code, screenshots, or chat. Apply the SQL migration in `supabase/` to a new Supabase project first.

## Current limitations

This is development source code, not a compiled or tested APK/IPA. Company invitations, employee/role administration, evidence/photo uploads, PDF reporting, subscriptions, and store release are not complete. A source-level sync service currently attempts to upload inspection, risk-assessment, incident and corrective-action drafts; it has not been validated end-to-end against a live Supabase project, and failed records remain queued locally for retry. Equipment records and equipment-event history remain local-device only. Do not use this starter as proof of MHSA/statutory compliance or as a production safety record system until independent legal, security, database and operational validation is complete.

## Offline queue hardening (development update)
- Local queue schema v2 tracks attempts, last attempt, sync completion and explicit error state.
- Failed records are retained and eligible for retry; interrupted `syncing` records return to `pending` during local database upgrade.
- Sync uses stable local UUIDs as server `client_record_id` values and upserts to avoid duplicate records after interrupted network requests.
- Apply `supabase/migrations_002_offline_idempotency.sql` after the v0.1 schema before syncing corrective actions.
- Safety data-entry forms now load the signed-in user’s active company memberships and active sites, and store the selected `company_id`, `site_id`, and site operation with each local record.
- Site selection is constrained to the selected company. A company/site must be configured before a record can be saved.
- Drafts are still local-first. Live sync depends on the Supabase schema, RLS policies, migration state and a successful authenticated connection; it has not been validated end-to-end. A local draft is not a submitted or approved statutory/operational record.


## Company/site-bound safety records (v0.5)
- The inspection, risk, incident and corrective-action form now requires a company and active mine/worksite.
- Company choices come from active `company_memberships` for the signed-in user. Sites are fetched only for the selected company, preventing accidental cross-company site selection in the form.
- Operation type is inherited from the selected site (`surface`, `underground` or `other`).
- Flutter analysis/build and live Supabase integration tests remain outstanding because this build environment does not have the Flutter/Dart SDK or a configured Supabase project.


## Equipment register development update (v0.6)

- Equipment assets are now registered against an active company and mine site selected from the signed-in user's active company memberships.
- SQLite schema v4 adds company/site identifiers to equipment and a local equipment event history table.
- Equipment history supports pre-use inspections, defects, maintenance, breakdowns and service notes.
- Existing equipment rows are preserved by the v3-to-v4 migration; company/site identifiers remain null for legacy rows until they are edited/re-registered.
- Important limitation: equipment records and their event histories are currently local-device data only. They are not uploaded by the current Supabase sync service. Do not treat them as centrally backed up or submitted compliance records.
- Flutter/Dart tooling is not available in the build environment, so source compilation and Android device testing remain outstanding. ZIP integrity is checked separately.


## Equipment defect safety controls (development update v0.7)

- Equipment event severity supports minor, major and critical defects.
- Recording a major or critical defect updates the local equipment register to `out_of_service` in the same SQLite transaction as the event.
- Equipment history displays the out-of-service warning.
- SQLite schema v5 adds the event severity field; the upgrade path from v4 adds it with a safe `not_applicable` default.
- The app status is a recordkeeping control only. It does not isolate machinery, lock out energy sources, notify dispatch, or replace site procedures. Physical isolation and authorised return-to-service verification remain mandatory.
- No automatic return to active status is provided in this update.

Build verification remains outstanding until Flutter/Dart tooling and an Android build environment are available.


## Corrective-action sync repair (development update v0.8)

- Fixed the corrective-action upload payload to include the required `site_id` field.
- The corrective-action upsert continues to use the stable local UUID as `client_record_id`.
- The Supabase migration `migrations_002_offline_idempotency.sql` remains mandatory after the base schema because it adds `client_record_id` and the company-scoped unique index used by the upsert conflict target.
- This is a source-level repair only. Flutter analysis, compilation, live Supabase sync, and Android device tests have not been run because the Flutter/Dart SDK and configured Supabase project are unavailable in this environment.


## Offline queue crash-recovery repair (v0.9)
- On every local database startup, records left in `syncing` are returned to `pending` before the sync service starts.
- This closes a retry gap where an app process killed during upload could leave a queue row permanently excluded from `pendingRecords()` when the database version did not change.
- The recovery update changes only queue state; it does not delete or rewrite the saved payload.
- Verification in this package is source-level only. Flutter analysis, tests, APK compilation, live Supabase sync and device installation remain outstanding.


## Android build automation (v1.0)

This update adds a GitHub Actions workflow that generates the standard Android platform scaffold when it is absent, resolves Flutter dependencies, runs static analysis and a branded sign-in smoke test, builds a debug APK, and publishes the APK as a downloadable workflow artifact. The workflow runs on pushes to `main` that affect application/build files or can be started manually with `workflow_dispatch`.

### Build on a developer machine

Run `scripts/build_android_debug.sh` from this project directory on a machine with the Flutter stable SDK, Android SDK and Java 17 installed. The resulting debug APK is written to `build/app/outputs/flutter-apk/app-debug.apk`.

### Build through GitHub Actions

1. Create a private GitHub repository and upload/push this project to its `main` branch.
2. Open the repository's **Actions** tab and enable workflows if GitHub prompts you.
3. Run **MineSafe Pro Android APK** manually, or push a relevant source change to `main`.
4. When the workflow succeeds, download `minesafe-pro-android-debug-apk` from the workflow run's **Artifacts** section.

The first Android scaffold uses application ID `com.minesafepro.minesafe_pro`. Confirm the final registered legal entity/brand ownership and intended Play Store publisher before any public release; changing the application ID later can affect app upgrades.

### Build and release limitations

The workflow currently resolves dependencies without a committed lockfile, so dependency versions are not yet fully reproducible between runs. Generate and commit `pubspec.lock` before relying on repeatable builds. The workflow creates an installable **debug** APK for controlled device testing; it is not a signed production release. A production release still requires a protected Android signing key, secure GitHub secrets, configured Supabase project URL and publishable/anon key, release build validation, and device testing. Never add service-role keys or signing credentials to source control. The CI workflow has been authored but has not been executed in this environment; no APK is claimed to exist until a successful GitHub Actions run produces it.


## CI workflow trigger hardening (v1.0.1)
- Changes under `test/**`, `android/**`, and `.metadata` now trigger the Android CI workflow, so test-only changes and checked-in Android configuration cannot silently bypass the build checks.
- The Android job has a 30-minute timeout to prevent a stuck runner from consuming CI indefinitely.
- This is a workflow configuration repair only. It does not represent a successful Flutter analysis, test run, APK build, Supabase integration test, or device installation.


## Database tenant-integrity repair (v1.0.2)
- Added `supabase/migrations_003_tenant_site_integrity.sql`.
- Adds composite foreign keys so inspections, risk assessments, incidents and corrective actions can only reference a site belonging to the same company. Inspection checklist items must also belong to the same company as their parent inspection.
- Migration performs a preflight and aborts if existing data violates these relationships; it does not silently reassign or delete records.
- Apply after the base schema and migration 002, preferably on a staging project and after a verified backup. Run the included verification query afterwards.
- This is a source-level database repair. It has not been executed against a live Supabase database, and it does not replace independent RLS, storage-path, invitation, audit, backup/restore or cross-company penetration testing.
- Flutter analysis, automated tests, APK compilation and device installation remain unverified.


## Package metadata alignment (v1.0.4)
- Aligned the Flutter package version in `pubspec.yaml` with the delivered source-package version (`1.0.4+10`).
- Confirmed the Android CI workflow creates the Android platform scaffold when it is absent, then resolves dependencies, analyzes, tests and builds a debug APK.
- The repository still needs a generated and committed `pubspec.lock`; dependency resolution and all Flutter/Android checks remain unrun until a Flutter-enabled CI runner is available.
