# LEO CLOUD — Initial Architecture

## Android client
- Kotlin + Jetpack Compose + Material 3 for UI.
- ViewModel and repository boundaries; UI does not call network services directly.
- Room for local metadata and transfer queue state.
- WorkManager for deferrable, persistent background transfers.
- Android Keystore to protect locally stored key-encryption material.
- Google Tink Streaming AEAD for large-file encryption; use documented library APIs only.

## Backend boundary
The app talks to interfaces, not directly to a specific storage vendor:
- AuthRepository: account/session operations.
- FileCatalogRepository: encrypted metadata and folder structure.
- BlobStorage: upload/download opaque encrypted objects.
- KeyManager: key creation, wrapping, recovery, and rotation policy.

Initial provider candidate: Supabase Auth + PostgreSQL + Storage. This is a prototype choice, not a promise of free or unlimited storage. Before production, confirm current quotas, pricing, region/data-residency needs, backup policy, and service terms.

## Data flow
1. User selects a file through Android's Storage Access Framework.
2. App encrypts the file locally using a vetted streaming encryption library.
3. App uploads only ciphertext to BlobStorage.
4. App stores the minimum encrypted metadata needed to list and retrieve the object.
5. Download verifies the encrypted object and decrypts locally.

## Transfer reliability
- Persist transfer state in Room.
- Use WorkManager for retryable background work.
- Make operations idempotent where possible.
- Verify ciphertext integrity before marking a download complete.
- Treat network loss, process death, reboot, low storage, and auth expiry as normal conditions.
- Do not assume every provider supports resumable uploads; capability must be explicit in the provider interface.

## Security boundaries
- Backend operators should not receive file-decryption keys.
- Never log access tokens, encryption keys, recovery secrets, or file contents.
- Keep provider credentials server-side; never ship service-role keys in the APK.
- Enforce per-user authorization and quotas on the server, not only in the client.
- Separate account authentication from file encryption keys.

## Not yet implemented
This document describes intended architecture only. All components require implementation, testing, and review.
