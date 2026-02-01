# Unified Attestation Wiki

Welcome to the Unified Attestation project wiki. This wiki documents the full architecture, implementation details, workflows, and operational guidance for the system.

## Contents
- [Architecture](Architecture.md)
- [Protocol](Protocol.md)
- [Backend](Backend.md)
- [Frontend Portal](Frontend-Portal.md)
- [OEM Trust Anchors & Keybox](OEM-Trust-Anchors-and-Keybox.md)
- [Attestation Validation](Attestation-Validation.md)
- [Federation](Federation.md)
- [Android System Service](Android-System-Service.md)
- [Android SDK](Android-SDK.md)
- [Example App](Example-App.md)
- [Example App Server](Example-App-Server.md)
- [Server SDKs](Server-SDKs.md)
- [Database](Database.md)
- [Setup & Running](Setup-and-Running.md)
- [Security Notes](Security-Notes.md)
- [Troubleshooting](Troubleshooting.md)

## Quick Facts
- **Single Backend** acts as both Home Backend (X) and Device Backend (Y).
- **No DeviceID, no RequestID** in the protocol.
- **Provider discovery A2**: SDK returns backendIds only.
- **requestHash** = SHA-256(UTF8(canonicalRequestString)).
- **Token** is signed by backend (Option A); apps never see device PoP.
- **scopedDeviceId** = SHA-256(backendId || projectId || spkiDER) for logs only.
- **Federation** verifies tokens offline using stored public keys.
