# API Reference

Complete endpoint inventory for the UA backend (`Backend/apps/backend/src/routes/`). For narrative/protocol context see [Protocol](Protocol) and [Attestation Validation](Attestation-Validation); this page is the exhaustive request/response reference.

## Conventions

**Error shape** (all routes): `{ "code": "STRING_CODE", "message": "human-readable", "details": {...} | undefined }`. Thrown as `HttpError(status, code, message, details?)`, caught globally. Any unhandled exception → `500 { "code": "INTERNAL_ERROR", "message": "Unexpected error" }`.

**Auth types used below:**
| Type | How | Who |
|---|---|---|
| None | — | anyone |
| Portal JWT | `Authorization: Bearer <accessToken>` from `/auth/login` | roles: `admin`, `oem`, `app_dev` |
| App API secret | `x-ua-api-secret: <secret>` header | apps registered via `POST /apps` |
| OEM API secret | `Authorization: Bearer ua_oem_...` | OEM orgs, via `POST /oem/profile/token` |

**Full `ErrorCode` union** (`src/lib/errors.ts`): `UNAUTHORIZED, FORBIDDEN, PROJECT_NOT_FOUND, PROJECT_MISMATCH, APP_NOT_FOUND, INVALID_CHAIN, UNTRUSTED_ROOT, REVOKED_CERT, NO_TRUST_ANCHORS, CHALLENGE_MISMATCH, PACKAGE_MISMATCH, SIGNER_MISMATCH, INVALID_ATTESTATION, APP_ID_MISMATCH, POLICY_FAIL, TOKEN_EXPIRED, REQUEST_HASH_MISMATCH, INVALID_TOKEN, INVALID_REQUEST, NOT_FOUND, UNKNOWN_ROOT, RKP_NOT_SUPPORTED, DUPLICATE_SERIAL, INTERNAL_ERROR`. Note: `/device/process` also uses `DEVICE_PREFILTER_MISSING`, `DEVICE_PREFILTER_MISMATCH`, and `ANCHOR_MISSING` at runtime, which aren't in this type union — a real gap in the code, not a doc error.

---

# Public endpoints (no auth)

See also [Public Device Registry](Public-Device-Registry) and [Client-Side Verification](Client-Side-Verification) for how these compose into an offline-verification flow.

## `GET /api/v1/info`
Backend identity + signing key discovery.

**Response 200**
```json
{
  "backendId": "34ad682c-34ad-79bd-a3a2-619812545306",
  "publicKeys": [
    { "kid": "k1788454122669", "alg": "EdDSA", "publicKey": "MCowBQYDK2VwAyEAZWUVU2SX2xygGsy3Z+Cz9OC6Rz8r05LLe2Ouu0oX59o=" }
  ]
}
```
`publicKeys` is `[]` if no signing key is configured. `publicKey` is base64 SPKI DER (no PEM headers).

## `GET /api/v1/info/root`
Local backend root certificate bundle. **Response is a bare array**, not an object.

**Response 200**
```json
[
  "-----BEGIN CERTIFICATE-----\nMIIC...RSA root...\n-----END CERTIFICATE-----",
  "-----BEGIN CERTIFICATE-----\nMIIB...ECDSA root...\n-----END CERTIFICATE-----"
]
```
`[]` if no active `BackendRootAnchor` exists.

## `GET /api/v1/info/status`
Revocation feed (CRL-style) for locally-tracked serials.

**Response 200**
```json
{
  "entries": {
    "1a2b3c4d5e6f": { "status": "REVOKED", "reason": "UNSPECIFIED" },
    "9f8e7d6c5b4a3210": { "status": "REVOKED", "reason": "UNSPECIFIED" }
  }
}
```
Keys are lowercase hex serials, leading zeros stripped. `{"entries":{}}` if nothing revoked.

## `GET /api/v1/info/trusted-backends`
Federation backend IDs this backend actively trusts.

**Response 200**
```json
{ "backendIds": ["34ad682c-34ad-79bd-a3a2-619812545306", "ua-backend-af92d001"] }
```

## `GET /api/v1/devices`
Public device-family directory, paginated/searchable.

**Request**
```
GET /api/v1/devices?search=pixel&page=1&pageSize=20
```
- `search` — optional, matches name/codename/model/slug/OEM org name-manufacturer-brand.
- `page` — default `1`. `pageSize` — default `20`, max `100`.

**Response 200**
```json
{
  "items": [
    { "slug": "google-caiman", "manufacturer": "Google", "brand": "google", "model": "Pixel 9 Pro",
      "codename": "caiman", "name": "Google Pixel 9 Pro", "enabled": true,
      "createdAt": "2026-01-15T10:22:31.000Z", "oemOrgName": "Google LLC" }
  ],
  "page": 1, "pageSize": 20, "total": 1, "totalPages": 1
}
```
Only `enabled: true` families are listed.

**Errors:** `429 FORBIDDEN` "Rate limit exceeded" · `400 INVALID_REQUEST` "Invalid query parameters".
**Rate limit:** 120 req/60s per IP.

## `GET /api/v1/devices/:slug`
Device-family detail.

**Response 200**
```json
{
  "slug": "google-caiman", "manufacturer": "Google", "brand": "google", "model": "Pixel 9 Pro",
  "codename": "caiman", "name": "Google Pixel 9 Pro", "enabled": true,
  "createdAt": "2026-01-15T10:22:31.000Z", "oemOrgName": "Google LLC",
  "certificate": {
    "rsaLeafSerialHex": "4F3A9C1B", "rsaIntermediateSerialHex": "1A2B3C4D",
    "ecdsaLeafSerialHex": "9E8D7C6B", "ecdsaIntermediateSerialHex": "0011AAFF",
    "authority": { "name": "Google Hardware Attestation Root", "rootCertificatesUrl": "https://backend.example.com/api/v1/info/root" }
  },
  "builds": [
    { "buildFingerprint": "google/caiman/caiman:15/AP4A.250105.002/12345678:user/release-keys",
      "verifiedBootKeyHex": "a1b2c3d4e5f60718293a4b5c6d7e8f90", "verifiedBootHashHex": "0badf00d1234deadbeef5678",
      "osVersionRaw": 150000, "minOsPatchLevelRaw": 20260101, "createdAt": "2026-02-01T00:00:00.000Z" }
  ]
}
```
`certificate` is `null` if no active anchor yet. `builds` is `[]` if none enabled.

**Errors:** `429 FORBIDDEN`, `404 NOT_FOUND` "Device not found".

## `POST /api/v1/device/process`
The core attestation-verification endpoint — what the Android SDK/Service calls.

**Request**
```json
{
  "projectId": "com.example.myapp",
  "requestHash": "3b1f9e5c7d2a4b6f8e0c1d2a3b4c5d6e7f8091a2b3c4d5e6f708192a3b4c5d6e",
  "attestationChain": ["<base64 DER leaf>", "<base64 DER intermediate>", "<base64 DER root>"],
  "deviceMeta": {
    "manufacturer": "Google", "brand": "google", "model": "Pixel 9 Pro",
    "device": "caiman", "buildFingerprint": "google/caiman/caiman:15/AP4A.250105.002/12345678:user/release-keys"
  }
}
```

**Response 200**
```json
{
  "token": "eyJ0eXAiOiJ1YS5pbnRlZ3JpdHkrand0IiwiYWxnIjoiRWREU0EiLCJraWQiOiJrMTc4ODQ1NDEyMjY2OSJ9.eyJpc3MiOiIzNGFkNjgyYy0uLi5wYXlsb2FkLXRydW5jYXRlZA.signature",
  "expiresAt": "2026-09-07T12:01:00.000Z",
  "verdict": { "isTrusted": true, "reasonCodes": [] }
}
```
`expiresAt` = mint time + 60s (fixed TTL). Possible `reasonCodes` values: `DEVICE_UNLOCKED`, `BOOT_STATE_UNVERIFIED`, `ATTESTATION_NOT_HARDWARE`, `KEYMASTER_NOT_HARDWARE`, `OS_PATCHLEVEL_MISSING`, `BUILD_POLICY_MISMATCH`, `BUILD_PREFILTER_MISMATCH`. The signed token's decoded payload contains `iss, iat, exp, projectId, requestHash, app:{packageName,signerDigests}, deviceIntegrity, verdict`.

**Errors** (all `400` unless noted):
| code | Trigger |
|---|---|
| `INVALID_CHAIN` | empty chain, missing issuer cert, or chain verification failed |
| `DEVICE_PREFILTER_MISSING` | `deviceMeta` omitted |
| `DEVICE_PREFILTER_MISMATCH` | no enabled `DeviceFamily` matches `deviceMeta` |
| `INVALID_ATTESTATION` | unreadable serial, authority status check failed, unparsable extension, key origin not `GENERATED`, security-level mismatch, missing root of trust, missing app identity |
| `ANCHOR_MISSING` | no active trust anchor for the matched family |
| `POLICY_FAIL` | matched device family is disabled |
| `UNTRUSTED_ROOT` | authority has no roots, or chain root doesn't match any |
| `REVOKED_CERT` | anchor or a chain serial is revoked |
| `CHALLENGE_MISMATCH` | attestation challenge ≠ `requestHash` |
| `APP_ID_MISMATCH` | packageName ≠ `projectId`, or signer digest doesn't match registered app |

No rate limit on this route. Side effect: upserts a `DeviceReport` row (not part of the response).

## `GET /api/v1/federation/backends`
Lists trusted federation backends — **confirmed no auth check**, unlike its `POST`/`PATCH`/`DELETE` siblings below.

**Response 200**
```json
[
  {
    "id": "cme1a2b3c4d5e6f7g8h9i0j1", "backendId": "ua-backend-af92d001", "name": "Partner Backend EU",
    "url": "https://partner-backend.example.com",
    "publicKeys": [{ "kid": "2025-11-01", "alg": "ES256", "publicKey": "-----BEGIN PUBLIC KEY-----\nMFkw...\n-----END PUBLIC KEY-----" }],
    "status": "active", "createdAt": "2026-01-20T08:00:00.000Z"
  }
]
```

---

# App-server endpoints (`x-ua-api-secret` header)

## `POST /api/v1/app/decodeToken`
Verify a UA-issued token server-to-server. See [Client-Side Verification](Client-Side-Verification) for the offline alternative to this call.

**Request** — header `x-ua-api-secret: ua_secret_4f8a1c9d2e7b0356af12...`
```json
{
  "projectId": "com.example.myapp",
  "token": "eyJhbGciOiJFUzI1NiIsImtpZCI6ImxvY2FsLTIwMjYiLCJ0eXAiOiJKV1QifQ...<truncated>",
  "expectedRequestHash": "d4735e3a265e16eee03f59718b9b5d03019c07d8b6c51f90da3a666eec13ab35"
}
```

**Response 200**
```json
{
  "verdict": { "isTrusted": true, "reasonCodes": [] },
  "requestHash": "d4735e3a265e16eee03f59718b9b5d03019c07d8b6c51f90da3a666eec13ab35",
  "claims": {
    "iss": "34ad682c-34ad-79bd-a3a2-619812545306",
    "projectId": "com.example.myapp",
    "requestHash": "d4735e3a265e16eee03f59718b9b5d03019c07d8b6c51f90da3a666eec13ab35",
    "app": { "packageName": "com.example.myapp", "signerDigests": ["a1b2c3...64hexchars"] },
    "deviceIntegrity": { "verifiedBootState": "VERIFIED", "osPatchLevel": 202608 }
  }
}
```
`verdict`/`app`/`deviceIntegrity` are passed through from whatever was embedded in the token at mint time.

**Errors:**
| status | code | Trigger |
|---|---|---|
| 401 | `UNAUTHORIZED` | missing/invalid `x-ua-api-secret` |
| 403 | `PROJECT_MISMATCH` | body `projectId` ≠ the API secret's registered app |
| 404 | `APP_NOT_FOUND` | no `App` row for `projectId` |
| 400 | `INVALID_TOKEN` | signature/decode failure (also covers expired — jose's `jwtVerify` throws before the manual `TOKEN_EXPIRED` check in `tokenValidation.ts` can run) |
| 400 | `PROJECT_MISMATCH` | token payload `projectId` mismatch |
| 400 | `TOKEN_EXPIRED` | present in code as a manual check, effectively unreachable today (see above) |
| 400 | `REQUEST_HASH_MISMATCH` | `expectedRequestHash` given and doesn't match |
| 400 | `PACKAGE_MISMATCH` | token's `app.packageName` ≠ registered app's `projectId` |
| 400 | `SIGNER_MISMATCH` | registered app's signer digest not in token's `signerDigests` |

---

# Session endpoints (no auth — portal login)

## `POST /api/v1/auth/login`
**Request:** `{ "email": "dev@example.com", "password": "hunter2pass" }`
**Response 200:** `{ "accessToken": "eyJhbGciOiJIUzI1NiIs...", "refreshToken": "eyJhbGciOiJIUzI1NiIs..." }`
**Errors:** `429 FORBIDDEN` "Rate limit exceeded" (20/60s per IP) · `401 UNAUTHORIZED` "Invalid credentials" (bad password or disabled user).

## `POST /api/v1/auth/refresh`
**Request:** `{ "refreshToken": "eyJhbGciOiJIUzI1NiIs..." }`
**Response 200:** fresh `{ accessToken, refreshToken }` pair.
**Errors:** `401 UNAUTHORIZED` "Invalid refresh token".

## `POST /api/v1/auth/logout`
No body. **Response 200:** `{ "ok": true }`.

---

# App management (Portal JWT, role `app_dev`|`admin`)

## `GET /api/v1/apps`
**Response 200:** array of `{ id, projectId, name, signerDigestSha256, createdAt }`. `admin` sees all; `app_dev` sees only their own.

## `POST /api/v1/apps`
**Request:** `{ "name": "My Example App", "projectId": "com.example.myapp", "signerDigestSha256": "a1b2c3d4e5f60718293a4b5c6d7e8f9012345678901234567890abcdef12345" }` (`projectId` or `packageName` required)
**Response 200:** `{ "apiSecret": "ua_secret_4f8a1c9d2e7b0356af12...", "prefix": "ua_secret_4", "id": "3f9c2a10-8b4e-4e2a-9f1c-77a2b5e0d001" }` — `apiSecret` is shown only once.
**Errors:** `403 FORBIDDEN`, `400 INVALID_REQUEST` "projectId required".

## `POST /api/v1/apps/:appId/rotate-secret`
No body. **Response 200:** same shape as create, with a fresh `apiSecret`.
**Errors:** `403 FORBIDDEN`, `404 APP_NOT_FOUND`.

## `PATCH /api/v1/apps/:appId`
**Request:** `{ "name": "My Renamed App", "signerDigestSha256": "b2c3d4e5f6...sha256hex" }` (any subset)
**Response 200:** `{ "ok": true }`
**Errors:** `403 FORBIDDEN`, `404 APP_NOT_FOUND`, `400 INVALID_REQUEST` "No updates provided", `409 PROJECT_EXISTS` "projectId already registered".

## `DELETE /api/v1/apps/:appId`
**Response 200:** `{ "ok": true }`. **Errors:** `403 FORBIDDEN`, `404 APP_NOT_FOUND`.

## `GET /api/v1/apps/:appId/reports`
**Response 200:** raw array of `DeviceReport` rows for the app, ordered by `lastSeen desc`.
**Errors:** `403 FORBIDDEN`, `404 APP_NOT_FOUND`.

---

# Profile (Portal JWT, any role)

## `GET /api/v1/profile`
**Response 200 (non-OEM):** `{ "id": "...", "email": "user@example.com", "role": "app_dev", "displayName": "Erfan" }`
**Response 200 (`role: "oem"`)** — adds:
```json
{
  "manufacturer": "ExampleCorp", "brand": "ExampleBrand",
  "oemTrustAnchorReady": true, "activeDeviceAnchors": 42, "linkedActiveAnchors": 3,
  "oemTrustAnchor": {
    "rsa": { "subject": "CN=ExampleCorp RSA Root", "serialHex": "01A2B3C4" },
    "ecdsa": { "subject": "CN=ExampleCorp ECDSA Root", "serialHex": "05D6E7F8" }
  },
  "trustAnchorHistory": [{ "id": "...", "rsaSerialHex": "01A2B3C4", "ecdsaSerialHex": "05D6E7F8",
    "rsaSubject": "CN=ExampleCorp RSA Root", "ecdsaSubject": "CN=ExampleCorp ECDSA Root",
    "createdAt": "2026-01-15T00:00:00.000Z", "revokedAt": null }]
}
```
**Errors:** `404 NOT_FOUND` "User not found".

## `PATCH /api/v1/profile`
**Request:** `{ "displayName": "New Name" }` (+ optional `manufacturer`/`brand`)
**Response 200:** `{ "id": "...", "email": "...", "role": "oem", "displayName": "New Name", "manufacturer": "ExampleCorp", "brand": "ExampleBrand" }`
**Errors:** `400 INVALID_REQUEST` "Missing displayName", "Missing manufacturer or brand" (oem role only).

## `POST /api/v1/profile/password`
**Request:** `{ "currentPassword": "hunter2pass", "newPassword": "newSecret123" }`
**Response 200:** `{ "ok": true }`
**Errors:** `400 INVALID_REQUEST` (missing fields, too short, wrong current password), `404 NOT_FOUND`.

---

# OEM endpoints

`requireOemRole`: role must be `oem` or `admin` (`403 FORBIDDEN "OEM role required"` otherwise). `requireOemOrg` auto-creates an `OemOrg` for a caller who doesn't have one yet.

## Device / build / trust-anchor submission

| Method+Path | Auth |
|---|---|
| `POST /api/v1/oem/device/submit` | **OEM API secret** (`Authorization: Bearer ua_oem_...`) — the only public-ish, machine-to-machine OEM route |
| `POST /api/v1/oem/import-device` | Portal JWT, `oem`\|`admin` — identical body/logic, called from the portal UI |

Both call the shared `processDeviceImport`.

**Request**
```json
{
  "device": { "codename": "caiman", "model": "Pixel 9 Pro", "manufacturer": "Google", "brand": "google",
    "buildFingerprint": "google/caiman/caiman:15/AP4A.250105.002/12345678:user/release-keys" },
  "buildPolicy": { "verifiedBootKey": "0000...0000", "verifiedBootHash": "4caa8209...", "verifiedBootState": "VERIFIED",
    "osVersionRaw": "150000", "osPatchLevelRaw": "202608" },
  "trustAnchor": {
    "ec": { "leafCertificatePem": "-----BEGIN CERTIFICATE-----...", "intermediateCertificatesPem": ["...", "..."], "rootCertificatePem": "-----BEGIN CERTIFICATE-----..." },
    "rsa": { "leafCertificatePem": "...", "intermediateCertificatesPem": ["...", "..."], "rootCertificatePem": "..." }
  }
}
```
`trustAnchor` is optional — if omitted, only `device`+`buildPolicy` are registered (see [Attestation Validation](Attestation-Validation) and `handoff.md`'s Key Invariants for why this must never touch an existing anchor). `rsa` is optional even when `ec` is given. Each of `ec`/`rsa` needs exactly 2 intermediates — more than 2 → `RKP_NOT_SUPPORTED` (Remote Key Provisioning chains aren't onboardable yet).

**Response 200**
```json
{
  "deviceFamily": { "id": "cfam_01", "codename": "caiman", "model": "Pixel 9 Pro", "created": true },
  "buildPolicy": { "id": "cbp_01", "buildFingerprint": "google/caiman/caiman:15/AP4A.250105.002/12345678:user/release-keys", "created": true },
  "anchor": { "id": "cde_01", "rsaSerialHex": "5A1F...", "ecdsaSerialHex": "9BEE..." },
  "matchedAuthorityName": "Google Hardware Attestation",
  "warnings": []
}
```
`anchor` is `null` if `trustAnchor` was omitted.

**Errors:** `400 INVALID_REQUEST` (missing fields, wrong intermediate count, cert parse failure), `400 RKP_NOT_SUPPORTED`, `400 UNKNOWN_ROOT` "Root certificate is not registered on this backend... Add this root under Attestation Authorities before importing devices.", and for `/device/submit` specifically `401 UNAUTHORIZED` "Missing or invalid Authorization header" / "Invalid OEM API token".

## OEM API credential management

| Method+Path | Purpose |
|---|---|
| `POST /api/v1/oem/profile/token` | Generate/rotate the OEM API secret |
| `DELETE /api/v1/oem/profile/token` | Revoke it |
| `GET /api/v1/oem/profile/api-access` | Credential metadata + usage metrics |

**`POST /profile/token`** request: `{ "name": "live-test", "environment": "production", "scopes": ["devices:read"] }` (all optional). Response: `{ "token": "ua_oem_8f2c1a...64hexchars", "prefix": "ua_oem_8f2c", "clientId": "oem_a1b2c3d4" }` — shown once.

**`GET /profile/api-access`** response:
```json
{
  "credential": { "id": "org_123", "name": "Prod key", "clientId": "oem_a1b2c3d4", "prefix": "ua_oem_8f2c",
    "environment": "production", "scopes": ["devices:read"], "createdAt": "2026-06-01T00:00:00.000Z",
    "lastUsed": "2026-09-06T12:00:00.000Z", "status": "active" },
  "metrics": { "requestsThisMonth": 4213, "successful": 4100, "errors": 113, "successRate": 97.32,
    "rateLimitUsed": 42.13, "averageLatencyMs": 126 },
  "usage": [{ "date": "2026-09-06", "successful": 140, "errors": 3 }]
}
```

## Device families & build policies CRUD

| Method+Path | Purpose |
|---|---|
| `GET /api/v1/oem/device-families` | List families w/ counts |
| `POST /api/v1/oem/device-families` | Create — `{codename, model, enabled?}` → `{id,name,codename,model,enabled,createdAt}` |
| `PUT /api/v1/oem/device-families/:familyId` | Update `{enabled?,codename?,model?}` |
| `DELETE /api/v1/oem/device-families/:familyId` | Delete (only if zero anchors) |
| `GET /.../:familyId/builds` | List build policies for a family |
| `POST /.../:familyId/builds` | Create — `{buildFingerprint, verifiedBootKeyHex, verifiedBootHashHex?, osVersionRaw?, minOsPatchLevelRaw?, enabled?}` |
| `PUT /.../:familyId/builds/:buildId` | Update (same fields, all optional) |
| `DELETE /.../:familyId/builds/:buildId` | Delete |

Errors across this group: `400 INVALID_REQUEST` (missing codename/fingerprint/key, bad codename format — must be `/^[a-z0-9-]+$/`, org missing manufacturer/brand), `404 NOT_FOUND` "Device not found", `400 INVALID_REQUEST` "Device has anchors; disable instead" (delete-family guard).

## Trust anchors / device entries CRUD

| Method+Path | Purpose |
|---|---|
| `GET /api/v1/oem/attestation-servers` | List enabled attestation authorities usable by this org |
| `GET /api/v1/oem/anchors?deviceFamilyId=` | List device anchors |
| `POST /api/v1/oem/anchors` | Manually register an anchor by serials |
| `POST /api/v1/oem/anchors/:id/revoke` | Revoke |
| `DELETE /api/v1/oem/anchors/:id` | Hard-delete |
| `POST /api/v1/oem/profile/generate-trust-anchor` | Generate OEM RSA+ECDSA intermediate CA (revokes existing first) — returns **XML**, not JSON |
| `POST /api/v1/oem/profile/revoke-trust-anchor` | Revoke the OEM's intermediates |

**`POST /anchors`** request: `{ "deviceFamilyId": "cfam_9k", "authorityId": "auth_1", "rsaSerialHex": "5A1F...", "ecdsaSerialHex": "9BEE...", "rsaIntermediateSerialHex": "11AA..", "ecdsaIntermediateSerialHex": "22BB.." }` (all required). Response: the created `DeviceEntry` row. Errors: `400 INVALID_REQUEST` (missing fields, unknown/disabled authority, authority missing roots, active anchor already exists), `404 NOT_FOUND`, `409 DUPLICATE_SERIAL`.

**`POST /anchors/:id/revoke`** → `{ "ok": true, "revokedAt": "2026-09-07T10:10:00.000Z" }`.

**`POST /profile/generate-trust-anchor`** — no body; on success returns `Content-Type: application/xml` (an `<OemTrustAnchor>` document with RSA/ECDSA `<PrivateKey>`/`<Certificate>` PEM blocks). Errors: `400 INVALID_REQUEST` with the underlying failure message (e.g. "Local authority not configured").

**`POST /profile/revoke-trust-anchor`** → `{ "ok": true, "rsaReady": false, "ecdsaReady": false }`.

## Keybox generation

## `POST /api/v1/oem/anchors/generate-keybox`
**Request:** `{ "deviceFamilyId": "cfam_9k" }`
**Response:** `Content-Type: application/xml` — a signed device keybox XML (creates a fresh `DeviceEntry` with random serials as a side effect).
**Errors:** `400 INVALID_REQUEST` (missing field, existing active anchor, OEM/backend roots not initialized), `404 NOT_FOUND`.

## Reports / analytics / usage

| Method+Path | Purpose |
|---|---|
| `GET /api/v1/oem/overview` | Dashboard summary |
| `GET /api/v1/oem/reports?days=30` | `DeviceReport`s for the org in a time window |
| `GET /api/v1/oem/reports/failing-devices?deviceFamilyId=` | Reports where `lastVerdict.isTrusted === false` (**not** org-scoped beyond the optional family filter) |

**`GET /overview`** response:
```json
{
  "organization": { "id": "org_1", "name": "Acme Mobile" },
  "stats": { "deviceFamilies": 3, "activeBuilds": 5, "trustAnchors": 2, "totalDevices": 128,
    "trustedDevices": 120, "failingDevices": 6, "unknownDevices": 2 },
  "families": [{ "id": "cfam_9k", "name": "caiman", "model": "Pixel 9 Pro", "enabled": true, "activeBuilds": 2, "status": "healthy" }],
  "recentReports": [{ "id": "rep_1", "scopedDeviceId": "scp_ab12", "deviceFamilyId": "cfam_9k",
    "deviceFamilyName": "caiman", "buildFingerprint": "google/caiman/...", "reasonCodes": ["POLICY_FAIL"],
    "lastSeen": "2026-09-06T09:00:00.000Z" }],
  "federationBackends": [{ "id": "fed_1", "name": "partner-backend", "status": "active", "createdAt": "2026-01-01T00:00:00.000Z" }]
}
```

## User / team management under OEM org

| Method+Path | Purpose |
|---|---|
| `GET /api/v1/oem/profile` | Org profile (strips `apiTokenHash`) |
| `PUT /api/v1/oem/profile` | Update `{name?,manufacturer?,brand?}` |
| `GET /api/v1/oem/organization` | Members, pending invites, recent activity |
| `POST /api/v1/oem/organization/invites` | Create a pending invite (audit-log-backed, no email sent) |
| `DELETE /api/v1/oem/organization/invites/:email` | Cancel an invite |
| `DELETE /api/v1/oem/organization/members/:memberId` | Remove a member |

**`POST /organization/invites`** request: `{ "email": "dev@acme.example", "role": "developer", "message": "join us" }` — `role` must be one of `administrator|security_analyst|developer|viewer`. Response:
```json
{ "id": "log_501", "email": "dev@acme.example", "role": "developer", "createdAt": "2026-09-07T10:00:00.000Z", "expiresAt": "2026-09-14T10:00:00.000Z" }
```
Errors: `400 INVALID_REQUEST` (bad email/role), `409 ALREADY_EXISTS` "This user is already a member".

**`GET /organization`** response shape: `{ organization: {id,name,manufacturer,brand,createdAt}, members: [{id,email,displayName,role,disabledAt,createdAt,organizationRole,status}], pendingInvites: [{id,email,role,message,createdAt,expiresAt}], activity: [{id,action,details,createdAt,actorName}] }`.

---

# Admin endpoints (Portal JWT, role `admin` only)

## Settings / key rotation

**`GET /api/v1/admin/settings`**
```json
{
  "backendId": "34ad682c-34ad-79bd-a3a2-619812545306",
  "publicKey": "-----BEGIN PUBLIC KEY-----...",
  "signingKey": { "kid": "2026-09-01-a1b2", "algorithm": "ES256", "createdAt": "2026-09-01T00:00:00.000Z", "updatedAt": "2026-09-01T00:00:00.000Z" },
  "sessionSecurity": { "accessTokenLifetimeMinutes": 15, "refreshTokenLifetimeDays": 30, "failedLoginProtection": true },
  "apiSecretHeader": "x-ua-api-secret"
}
```

**`POST /api/v1/admin/settings/rotate-key`** — no body. Response: `{ "kid": "2026-09-07-c3d4" }`.

## Audit logs

**`GET /api/v1/admin/audit-logs`** — latest 100, each row plus `actor: {email, displayName}`.

## User management

| Method+Path | Purpose |
|---|---|
| `GET /api/v1/admin/users` | List all users |
| `POST /api/v1/admin/users` | Create — `{email, password, role: "app_dev"\|"oem"}` |
| `POST /api/v1/admin/users/:id/disable` \| `/enable` | Toggle `disabledAt` |
| `POST /api/v1/admin/users/:id/password` | Reset — `{password}` (min 5 chars) |
| `DELETE /api/v1/admin/users/:id` | Delete (cascades their OEM org if they own one) |

**`POST /users`** response: `{ "id": "usr_9", "email": "newoem@acme.example", "role": "oem", "displayName": null, "createdAt": "2026-09-07T10:00:00.000Z" }`. Error: `400 INVALID_REQUEST` "Missing user fields".

Note: `disable`/`enable`/`DELETE` have no existence check on `:id` — an unknown id causes an uncaught Prisma error (`500 INTERNAL_ERROR`), not a `404`.

## Attestation-authorities CRUD

| Method+Path | Purpose |
|---|---|
| `GET /api/v1/admin/attestation-authorities` | List, with roots + status cache + key availability |
| `POST /api/v1/admin/attestation-authorities` | Register — `{name, baseUrl}`, auto-fetches root/status bundle |
| `DELETE /api/v1/admin/attestation-authorities/:id` | Delete (non-local only) |
| `POST /.../:id/refresh` | Re-fetch root/status bundle |

**`POST /attestation-authorities`** response: `{ "id": "auth_2", "name": "Samsung Knox Attestation", "baseUrl": "https://.../api/v1/info", "enabled": true, "isLocal": false, "createdAt": "..." }`. Errors: `400 INVALID_REQUEST` "Missing name or baseUrl", `502 UNREACHABLE` (fetch failure, with fallback probe to `${baseUrl}/api/v1/info`), `404 NOT_FOUND`, `400 INVALID_REQUEST` "Cannot remove the local authority".

## Backend-root-anchors CRUD

| Method+Path | Purpose |
|---|---|
| `GET /api/v1/admin/backend-roots` | List, with subjects + linked-OEM count |
| `POST /api/v1/admin/backend-roots/generate` | Generate a new self-signed RSA+ECDSA root (only if none active) — returns **XML** |
| `POST /.../:id/revoke` | Revoke (cascades to OEM trust anchors + local device entries) |
| `DELETE /.../:id` | Revoke + hard-delete |

**`GET /backend-roots`** response item:
```json
{
  "id": "root_1", "name": "UA Backend Root", "rsaSerialHex": "3F2A...", "ecdsaSerialHex": "77BB...",
  "rsaSubject": "CN=UA Backend RSA Root", "ecdsaSubject": "CN=UA Backend ECDSA Root",
  "createdAt": "2026-01-01T00:00:00.000Z", "revokedAt": null, "linkedOemCount": 4
}
```
Error: `400 INVALID_REQUEST` "Revoke the active backend root before generating".

---

# Federation admin endpoints (Portal JWT, role `admin`)

`GET /api/v1/federation/backends` is public — documented above. These are not:

| Method+Path | Purpose |
|---|---|
| `POST /api/v1/federation/backends` | Register a peer backend, by URL auto-discovery or manual `backendId`+`publicKeys` |
| `PATCH /.../:id` | Update `{status?, name?}` |
| `POST /.../:id/refresh` | Re-fetch `publicKeys` from the peer's `/api/v1/info` |
| `DELETE /.../:id` | Remove |

**`POST /backends`** request: `{ "url": "https://partner.example.com" }` **or** `{ "backendId": "ua-partner-01", "publicKeys": [{"kid":"2026-01-a","alg":"ES256","publicKey":"-----BEGIN PUBLIC KEY-----..."}] }`. Response: the created row (same shape as the public `GET /backends` list item). Errors: `400 INVALID_REQUEST` "Provide url or backendId+publicKeys" / "Missing backendId", `502 UNREACHABLE`.

**`POST /:id/refresh`** errors: `404 NOT_FOUND`, `400 INVALID_REQUEST` "No URL stored for this backend — cannot refresh", `502 UNREACHABLE`.
