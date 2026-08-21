# Backend

## Overview
The backend is a single service acting as both Home Backend (X) and Device Backend (Y). It also serves the frontend portal.

## Endpoints
- `GET /api/v1/info` — backendId + public keys
- `POST /api/v1/device/process` — device attestation processing
- `POST /api/v1/app/decodeToken` — token verification (app server)
- `GET /api/v1/info/root` — root cert bundle
- `GET /api/v1/info/status` — revoked serial list
- `GET /api/v1/devices` — public, searchable/paginated device list (see [Public Device Registry](Public-Device-Registry))
- `GET /api/v1/devices/:slug` — public device detail (certificate + builds)

## Key behaviors
- **projectId enforcement**: must match attested packageName.
- **No app registry check** on /device/process.
- **App registry check** on /app/decodeToken.
- **scopedDeviceId** used only for logs and reports.

## Token signing
- Signing keys from `config.yaml`.
- Short-lived tokens (default 60s).
- Uses `jose` for signing/verification.

## OEM processing
- OEM device families and build policies.
- Trust anchors and intermediate chain validation.
- Keybox and OEM trust anchor generation.

## Configuration
- `config.yaml` stores backendId and signing keys.
- UA root cert/key paths for RSA and ECDSA.
