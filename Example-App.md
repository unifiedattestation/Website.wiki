# Example App

## Flow
- Build canonical request string.
- Compute requestHash.
- Query provider set.
- Send backendIds to server.
- Request token from selected backend.
- Send token to app server for verification.

## Notes
- Uses the Android SDK only.
- Demonstrates deterministic requestHash.
