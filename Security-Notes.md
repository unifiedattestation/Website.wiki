# Security Notes

- Apps never see cert chains or private keys.
- Backend verifies attestation offline using stored trust anchors.
- Tokens are short-lived; app server verifies exp + requestHash.
- No device IDs or request IDs are used.
- Device metadata (manufacturer/model/fingerprint) is treated as a prefilter only.
