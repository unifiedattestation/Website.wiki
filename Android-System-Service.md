# Android System Service

## Responsibilities
- Reads default backend URLs from `/product/etc/unifiedattestation.xml`.
- Resolves backendId via `GET /api/v1/info`.
- Manages enable/disable and health checks.
- Generates KeyMint attestation chains.
- Posts to backend `/api/v1/device/process`.

## Binder APIs
- `getProviderSet(projectId)` → backendIds
- `requestIntegrityToken(backendId, projectId, requestHash)`

## Identity enforcement
- Caller UID ↔ packageName check.
- Rate limiting per UID.

## Notes
- The system service handles networking. Apps never send chains directly.
