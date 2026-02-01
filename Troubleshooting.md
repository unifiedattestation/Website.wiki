# Troubleshooting

## Backend returns APP_ID_MISMATCH
- `projectId` must exactly match attested packageName.
- Ensure app signing digest matches registered value.

## INVALID_ATTESTATION
- Check root trust anchor selection and /status revocations.
- Verify attestationChallenge == requestHash.

## OEM Trust Anchor errors
- If generate/revoke fails, confirm backend root cert/key paths exist.
- Regenerate OEM trust anchor after subject changes.

## Prisma migration errors
- Use `--create-only` for column renames.
- Ensure DATABASE_URL is set correctly.
