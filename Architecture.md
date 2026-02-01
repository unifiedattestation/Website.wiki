# Architecture

Unified Attestation is a single-backend architecture with a privileged Android system service and a thin SDK. Apps only interact with the SDK; all network and attestation work happens in the system service and backend.

## High-level components
- **Unified Backend** (Device + Home backend)
  - Issues signed integrity tokens.
  - Verifies tokens offline (federation trust store).
  - Hosts the admin/OEM/app-dev portal.
- **Android System Service** (privileged)
  - Generates KeyMint attestation chain.
  - Calls backend /device/process.
  - Enforces caller identity and rate limiting.
- **Android SDK**
  - Thin wrapper over AIDL.
  - No networking, no key access.
- **Example App + Example App Server**
  - Demonstrates provider selection, requestHash flow, and server verification.
- **Server SDKs** (JS + Python)
  - Helper for info + decodeToken.

## Core principles
- **No DeviceID and no RequestID** anywhere in the protocol.
- **Standard requestHash** binding, no nonce protocol.
- **ProviderSet includes only backendIds** (no signatures, no capability flags).
- **Offline verification** for federation tokens.

## Data flow summary
1. App computes canonical request string, then requestHash.
2. SDK asks system service for provider set (backendIds only).
3. App server chooses backendId and returns it to app.
4. System service requests attestation token from backend.
5. App server verifies token offline via decodeToken endpoint.
