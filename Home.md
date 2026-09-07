# Unified Attestation Wiki

Welcome to the Unified Attestation project wiki. This wiki documents the full architecture, implementation details, workflows, and operational guidance for the system.

## Contents
- [Architecture](Architecture)
- [Protocol](Protocol)
- [Backend](Backend)
- [Public Device Registry](Public-Device-Registry)
- [Frontend Portal](Frontend-Portal)
- [OEM Trust Anchors & Keybox](OEM-Trust-Anchors-and-Keybox)
- [Attestation Validation](Attestation-Validation)
- [Federation](Federation)
- [Android System Service](Android-System-Service)
- [Android SDK](Android-SDK)
- [Example App](Example-App)
- [Example App Server](Example-App-Server)
- [Server SDKs](Server-SDKs)
- [Client-Side Verification](Client-Side-Verification)
- [API Reference](API-Reference)
- [Database](Database)
- [Setup & Running](Setup-and-Running)
- [Installation Guide](Installation-Guide)
- [Environment Variables](Environment-Variables)
- [config.yaml](Config-Yaml)
- [Root Cert Generation](Root-Cert-Generation)
- [Security Notes](Security-Notes)
- [Troubleshooting](Troubleshooting)

## Quick Facts
- **Single Backend** acts as both Home Backend (X) and Device Backend (Y).
- **No DeviceID, no RequestID** in the protocol.
- **Provider discovery A2**: SDK returns backendIds only.
- **requestHash** = SHA-256(UTF8(canonicalRequestString)).
- **Token** is signed by backend; apps never see device PoP.
- **scopedDeviceId** = SHA-256(backendId || projectId || spkiDER) for logs only.
- **Federation** verifies tokens offline using stored public keys.
