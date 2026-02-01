# Database

## Core tables
- **User**: accounts, roles, password hashes.
- **App**: registered apps (projectId + signer digest).
- **DeviceFamily**: OEM devices, codename/model.
- **BuildPolicy**: buildFingerprint + boot key/hash + OS version/patch.
- **DeviceEntry**: device anchors (leaf + intermediate serials).
- **DeviceReport**: scopedDeviceId, verdict, last state.
- **OemTrustAnchor**: history of OEM intermediates (RSA/ECDSA).

## Notes
- `DeviceReport.scopedDeviceId` = SHA-256(backendId || projectId || spkiDER).
- Device anchors enforce only one active anchor at a time.
