# Protocol

## Canonical request hash
- `requestHash = SHA-256(UTF8(canonicalRequestString))`
- No nonce and no requestId.

## Provider discovery (A2)
- App calls SDK: `getProviderSet(projectId)`
- SDK returns backendIds only (no URLs, no signatures).
- App sends backendIds to app server; server selects preferred backendId.

## Device → Backend (/device/process)
**Request**
```
POST /api/v1/device/process
{
  projectId,
  requestHash,
  attestationChain[] (DER base64),
  deviceMeta? { manufacturer, brand, model, device, buildFingerprint }
}
```

**Validation**
- Verify chain integrity (strict).
- Verify chain terminates at trusted root.
- Verify challenge == requestHash.
- Parse Key Attestation extension (KM tag 709 for app ID).
- Enforce `projectId == packageName` from attestation.
- Apply OEM/build policy checks (verified boot key/hash, patch levels).
- Compute scopedDeviceId for internal reporting only.

**Response**
```
{
  token,
  expiresAt,
  verdict { isTrusted, reasonCodes }
}
```

## App server → Backend (/app/decodeToken)
**Request**
```
POST /api/v1/app/decodeToken
{
  projectId,
  token,
  expectedRequestHash?
}
```

**Validation**
- Verify token signature (local or federation trust store).
- Verify exp/iat.
- Verify projectId registration and signer digest.
- Verify expectedRequestHash if provided.

## Token claims (minimum)
- iss, iat, exp
- projectId
- requestHash
- app: { packageName, signerDigests[] }
- deviceIntegrity fields
- verdict { isTrusted, reasonCodes }
