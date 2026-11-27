# LEO CLOUD — Product Scope

## Product goal
A privacy-first Android file manager/cloud drive. Users can browse local files, upload and download files, manage folders, and access their cloud files across their own devices.

## Initial release scope
- Native Android app using Kotlin, Jetpack Compose, and Material 3.
- Light and dark themes; accessible typography and touch targets.
- Email-based account sign-in through a supported auth provider.
- File and folder listing, upload, download, rename, move, and delete.
- Persistent transfer queue with progress, retry, and cancellation.
- Client-side encryption before file bytes leave the device.
- Clear storage quota and transfer status.
- Account export and deletion flow.
- Storage provider interface so the backend can be replaced.

## Explicitly out of scope for the first release
- Telegram as a storage backend.
- Public file sharing or anonymous uploads.
- "Unlimited" storage claims.
- End-to-end sharing between unrelated accounts.
- Desktop/web clients.
- Custom cryptographic algorithms.

## Product principles
1. Privacy and safety before feature count.
2. No secrets or plaintext file contents in logs.
3. Explain recovery limitations before users rely on the service.
4. Fail visibly and safely; never report a transfer as complete before verification.
5. Do not collect data that is not needed.
6. Design for quotas, abuse prevention, and sustainable operating costs.

## Release status
Planning and prototype only. No production-ready security, storage, or account system exists yet.
