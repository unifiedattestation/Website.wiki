# Attestation Validation

## Chain checks (strict)
1. **Name chaining**: issuer DN matches subject DN.
2. **Signature**: each cert signed by issuer public key.
3. **Validity**: intermediates + root must be valid; leaf not checked.
4. **Attestation extension**: only leaf may have it.

## Key Attestation extension
- OID: `1.3.6.1.4.1.11129.2.1.17`
- Challenge must equal requestHash.
- Parse attestationApplicationId (KM tag 709): package + signer digests.
- Enforce `projectId == packageName`.

## Integrity signals
- verifiedBootKey + verifiedBootHash
- verifiedBootState
- deviceLocked
- OS version and patch levels
- Attestation and Keymaster security levels

## Build policy matching
- Match verified boot key and optional hash.
- Match OS version and OS patch level.
- Optional prefilter by deviceMeta buildFingerprint (non-authoritative).
