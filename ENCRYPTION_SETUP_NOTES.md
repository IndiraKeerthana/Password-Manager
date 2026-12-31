# Encryption integration notes

These notes describe the current Flutter client implementation in `lib/services/encryption_service.dart` and `lib/services/password_service.dart`. This is an academic prototype, not an independently audited password vault.

## Current client format and key handling

- New or updated password values are stored with the `enc:v2:` prefix using AES-256-GCM.
- The encryption service uses a per-user data encryption key (DEK). The key-encryption key is derived from the supplied login password and a salt using PBKDF2-HMAC-SHA256 (210,000 iterations in the current implementation).
- The client stores the wrapped DEK, salt and verifier in `vault_settings` and uses device secure storage for local key restoration.
- A verifier checks the candidate key before unlocking. When existing password records have no vault settings, the client refuses to silently generate a replacement key.
- Earlier `enc:v1:` and supported legacy JSON ciphertext formats are recognized. Legacy plaintext records may still be returned as plaintext; editing a record encrypts its password using the current format.
- Only the password-value field is the focus of this encryption logic. Other fields and metadata should not be assumed encrypted.

## Database setup and migration

For a fresh, disposable test Supabase project, review `supabase_setup.sql`. It defines the base password/vault-settings tables and row-level security policies.

The separate `supabase_envelope_migration.sql` introduces migration locks, staging and `enc:v3:` migration validation. It is not a drop-in instruction for a client that currently writes `enc:v2:` values. Review client compatibility and migration/rollback behavior as a separate task before applying it, particularly to existing data.

## Safe test sequence

1. Use a disposable test database, an authorized test account and dummy credentials.
2. Sign up or log in, unlock the vault and add a dummy record. Inspect only that record and confirm its password starts with `enc:v2:`.
3. Fetch, edit and delete the dummy record, and test lock/unlock and key-change behavior.
4. Run `flutter test` and `flutter analyze` in a configured Flutter environment.
5. Back up any existing data and preserve the recovery information before changing keys, storage or schema.

These notes were cross-checked against the current source; the Flutter SDK and a dedicated Supabase test environment were not available for an execution-level verification. Do not use this prototype for real credentials without further security review.
