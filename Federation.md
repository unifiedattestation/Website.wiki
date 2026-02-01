# Federation

## Overview
The backend can verify tokens from other backends **offline** using a stored trust store.

## Storage
- trusted backendId
- public keys or JWKS
- status (active/disabled)

## Decode flow
- If iss == local backendId: use local signing keys.
- Else: verify using stored federation keys.
- No online callback to the issuer backend.
