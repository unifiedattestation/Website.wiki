# Environment Variables

## Backend (apps/backend)
- `UA_CONFIG_PATH` — path to `config.yaml` (container or local). If not set, backend searches default locations.
- `DATABASE_URL` — PostgreSQL connection string.
- `PORT` — backend HTTP port (default 3001).
- `UA_JWT_SECRET` — override `jwtSecret` from config for portal JWTs.
- `UA_JWT_ACCESS_TTL` — override access token TTL (minutes).
- `UA_JWT_REFRESH_TTL` — override refresh token TTL (days).

## Portal (apps/portal)
- `NEXT_PUBLIC_BACKEND_URL` — backend base URL for the portal UI.

## Example App Server
- `UA_BACKEND_URL` — backend base URL.
- `UA_API_SECRET` — API secret for decodeToken.
- `UA_BACKEND_BLACKLIST` — comma-separated backendIds to avoid.
