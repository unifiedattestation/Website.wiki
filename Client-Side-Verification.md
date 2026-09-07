# Client-Side Verification

## Overview
- `ua-attestation-verifier` (npm) — lets an App Server verify things itself, offline, using only the backend's already-public endpoints. No new backend endpoints were added to support this; everything it uses was already public.
- Source: `Backend/packages/attestation-verifier`. Published standalone (see [Server SDKs](Server-SDKs) for the thin `decodeToken`-wrapper SDKs this is *not* — this package does real verification locally instead of calling the backend).

## `verifyDeviceAttestation()`
- Skips `POST /api/v1/device/process`. Verifies a raw attestation chain (leaf-first base64 DER, same shape Android-SDK returns) against a device family's public registry entry.
- Uses: `GET /api/v1/devices/:slug`, `GET /api/v1/info/root` (or the anchor's `authority.rootCertificatesUrl`), `GET /api/v1/info/status`.
- Same chain checks as [Attestation Validation](Attestation-Validation), same build-policy matching, same error-code vocabulary as `/device/process`.

## `verifyIntegrityTokenOffline()`
- Skips `POST /api/v1/app/decodeToken`. Verifies a UA-**issued token**'s signature and claims (`exp`, `projectId`, `requestHash`, `signerDigestSha256`) locally instead of asking a backend to.
- Resolves the token's `iss` to a public key using `GET /api/v1/info` (self) or `GET /api/v1/federation/backends` (federated) — see [Federation](Federation), same trust resolution, just done client-side.
- Returns the same `{verdict, requestHash, claims}` shape `/app/decodeToken` returns — drop-in offline substitute.

## Trust model
- Neither function removes trust in UA — you're still trusting whichever backend's key you fetched, same as calling the live endpoint. What changes is *when*: once per cache TTL (fetch a key/registry entry) instead of once per check.
- A device's one-time call to `/device/process` still needs some UA backend reachable to mint a token in the first place. This only removes the **App Server's** dependency on backend uptime at verification time.
- Built-in in-memory cache, default TTL 5 minutes, serves stale data on a fetch failure rather than hard-failing (mirrors the backend's own `attestationAuthorities.ts` stale-cache fallback).

## Known gap
- The public registry's `builds[]` never carries an `enabled` field (it only ever lists already-enabled builds) — a real bug this surfaced: `matchBuildPolicy` skips any entry without `enabled: true`, so callers reusing it directly against registry data must fill that field in themselves.
