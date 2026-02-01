# OEM Trust Anchors & Keybox

## OEM Trust Anchor
- OEM trust anchor is an **intermediate certificate** (RSA + ECDSA) chained to backend root.
- Only one active OEM trust anchor is allowed at a time.
- Generating a new one automatically revokes linked device anchors.

### Generation
- Triggered from OEM Profile.
- Backend generates RSA/ECDSA intermediates signed by backend root.
- Returns downloadable XML containing both certs + private keys.

## Device Anchors
- A device anchor registers **leaf + intermediate serials** for RSA and ECDSA.
- Required fields:
  - RSA leaf serial
  - RSA intermediate serial
  - ECDSA leaf serial
  - ECDSA intermediate serial

## Keybox generation
- Keybox chain is **leaf → OEM intermediate → backend root**.
- Includes both RSA and ECDSA keys.

## Status endpoint
- `/api/v1/info/status` returns revoked serials including OEM intermediates and device anchors.
