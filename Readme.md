# Password Manager

A cross-platform academic password manager built with Flutter, Dart and Supabase. The project explores account authentication, credential management, encrypted password values and vault lifecycle controls.

**Status:** Academic prototype, not independently security-audited. Use test accounts and dummy credentials only.

## Application features

- Register and log in with Supabase authentication.
- Unlock the vault and add, view, edit or delete saved account entries.
- Client-side password encryption and secure-storage integration.
- Vault locking and master-key management logic.
- Light and dark themes.
- Automated model, widget and vault lifecycle tests.

## Technology stack

| Area | Technology |
| --- | --- |
| App | Flutter, Dart, Material widgets |
| Backend | Supabase authentication and database |
| Cryptography | `cryptography`, AES-GCM, PBKDF2 |
| Device storage | `flutter_secure_storage`, `shared_preferences` |
| Testing | `flutter_test` |

## Architecture

```mermaid
flowchart LR
  A[Flutter screens] --> B[Password service]
  B --> C[Encryption service]
  C --> D[Local key storage]
  B --> E[Supabase Auth and database]
```

The encryption service contains AES-GCM encryption, password-based key derivation and wrapped-key logic. New or updated password values are encrypted before storage according to the project implementation. This is not a security certification: legacy data, database policies, key recovery, client storage, and the handling of non-password fields must be reviewed before any real-world use.

## Repository structure

```text
lib/
├── main.dart
├── models/
├── screens/
├── services/
├── utils/
└── widgets/
test/
├── change_master_key_test.dart
├── password_entry_test.dart
├── vault_lifecycle_test.dart
└── widget_test.dart
Project Documents/
supabase_setup.sql
supabase_envelope_migration.sql
supabase_envelope_migration_rollback.sql
```

## Run locally

Prerequisites: Flutter SDK with the Dart version required by `pubspec.yaml`, a device/emulator, and a dedicated test Supabase project.

```bash
git clone https://github.com/IndiraKeerthana/Password-Manager.git
cd Password-Manager
flutter pub get
flutter run
```

Configure the Supabase project URL and public publishable key for your own test project in `lib/main.dart`. For a new, disposable test database, review and run `supabase_setup.sql` to create the `passwords` and `vault_settings` tables and row-level security policies. The additional envelope migration script is a separate, migration-oriented schema change; it must not be applied blindly or treated as a prerequisite for the current `enc:v2:` client flow. Never put a service-role key in the client, and never apply migrations to a live vault without a backup and recovery plan.

```bash
flutter analyze
flutter test
```

The repository contains automated tests; these have not been rerun as part of this documentation update.

## Screenshots

**App flow — login, vault and add-account form**

<img width="750" alt="Password Manager app flow" src="https://github.com/user-attachments/assets/46b917e3-e531-4b87-86a4-6b3bdf68bcfa" />

**Mobile, tablet and laptop views**

<img width="1080" alt="Password Manager screens at different sizes" src="https://github.com/user-attachments/assets/3d64ff90-142e-4be9-a437-127c250fc8c2" />

## Security and project documentation

- [Encryption integration notes](ENCRYPTION_SETUP_NOTES.md)
- [Original Flutter lab documentation: syllabus experiments, code and outputs](docs/FLUTTER-LAB.md)
- [Database setup](supabase_setup.sql) and [envelope migration](supabase_envelope_migration.sql)

Developed by Pulla Indira Keerthana for CS506PC — UI Design (Flutter Lab).
