# config.yaml

All backend settings live in `Backend/config.yaml`. Example fields:

- `backendId` — UUIDv7 backend identifier (auto-generated if missing).
- `jwtSecret` — portal JWT signing secret.
- `ua_root_rsa_cert_path` — RSA root cert path.
- `ua_root_rsa_private_key_path` — RSA root key path.
- `ua_root_ecdsa_cert_path` — ECDSA root cert path.
- `ua_root_ecdsa_private_key_path` — ECDSA root key path.

## signingKeys
```
signingKeys:
  activeKid: k1
  keys:
    - kid: k1
      alg: EdDSA
      publicKey: <base64>
      privateKey: <base64>
```
- `activeKid` — key used to sign tokens.
- `keys` — list of available signing keys.

## security
```
security:
  jwt:
    accessTtlMinutes: 15
    refreshTtlDays: 30
```
- `jwt.*` — portal JWT TTL settings.
