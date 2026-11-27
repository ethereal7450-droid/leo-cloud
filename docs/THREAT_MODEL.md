# LEO CLOUD — Initial Threat Model

## Assets to protect
- User file contents and filenames.
- Encryption keys and recovery material.
- Account credentials and session tokens.
- File ownership, folder structure, and transfer metadata.
- Service availability and storage quota integrity.

## Threats and required controls

| Threat | Required control |
|---|---|
| Backend or database exposure | Encrypt file contents on-device; minimise metadata; strict server-side access rules |
| Leaked API key or service credential | Never embed privileged secrets in the APK; rotate exposed credentials |
| Lost or stolen phone | Android Keystore protection, session revocation, optional app lock; document device limitations |
| Malicious or modified client | Enforce authorization, quotas, and object ownership on the server |
| Corrupted or partial transfer | Authenticated encryption, integrity verification, durable transfer state |
| Account takeover | Supported authentication, rate limits, secure recovery, session revocation |
| Lost encryption key | Tested recovery/export design; clear warning that unrecoverable keys mean unrecoverable files |
| Abuse and storage exhaustion | Per-account quotas, upload limits, rate limits, monitoring, reporting and response process |
| Dependency compromise | Pin and update dependencies, review advisories, generate an SBOM before release |
| Policy or legal violation | Review Google Play policies, provider terms, privacy obligations, and applicable Indian law before launch |

## Cryptography rules
- Do not invent algorithms or protocols.
- Use a maintained, documented cryptographic library and supported authenticated-encryption construction.
- Use unique nonces/non-repeating key material as required by the selected construction.
- Design key rotation, recovery, and multi-device access before storing real user data.
- Do not claim "unhackable", "military-grade", or absolute security.

## Privacy rules
- Collect the minimum account and operational data.
- Never log file contents, keys, recovery secrets, or authentication tokens.
- Publish accurate privacy and retention disclosures.
- Provide account deletion and explain what happens to backups and retained records.
- Do not add analytics or advertising SDKs without a privacy review.

## Release gates — all required
- Threat model reviewed and updated.
- Encryption and recovery independently reviewed and tested.
- Backend authorization and row/object policies tested against cross-account access.
- Upload/download interruption and corruption tests pass.
- Account deletion, export, and session revocation tested.
- Quotas, abuse handling, incident response, and backup restore tested.
- Current Google Play policy and all third-party service terms reviewed.
- Privacy policy and Data Safety declarations match actual app behaviour.

## Status
This is an initial checklist, not a security certification. Do not use real sensitive files until the controls are implemented and reviewed.
