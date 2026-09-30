# Environment Variables

## Backend (apps/backend)
- `UA_CONFIG_PATH` — path to `config.yaml` (container or local). If not set, backend searches default locations.
- `DATABASE_URL` — PostgreSQL connection string.
- `PORT` — backend HTTP port (default 3001).
- `UA_JWT_SECRET` — override `jwtSecret` from config for portal JWTs.
- `UA_JWT_ACCESS_TTL` — override access token TTL (minutes).
- `UA_JWT_REFRESH_TTL` — override refresh token TTL (days).
- `UA_POC_ALLOW_MISSING_ROOT_OF_TRUST` — **PoC/test backends only.** When `true`, `/device/process` accepts attestations whose KeyMint record has no RootOfTrust (e.g. Huawei EMUI) instead of rejecting them with `Missing root of trust`. All other checks still apply; the token's verdict is always `isTrusted: false` with reason codes `ROOT_OF_TRUST_MISSING` and `BUILD_POLICY_UNVERIFIED`. Overrides `poc.allowMissingRootOfTrust` in `config.yaml`. Default `false`; never enable on a production backend.

## Portal (apps/portal)
- `NEXT_PUBLIC_BACKEND_URL` — backend base URL for the portal UI.

## Example App Server
- `UA_BACKEND_URL` — backend base URL.
- `UA_API_SECRET` — API secret for decodeToken.
- `UA_BACKEND_BLACKLIST` — comma-separated backendIds to avoid.
