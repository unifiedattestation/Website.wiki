# Environment Variables

## Backend (apps/backend)
- `UA_CONFIG_PATH` — path to `config.yaml` (container or local). If not set, backend searches default locations.
- `DATABASE_URL` — PostgreSQL connection string.
- `PORT` — backend HTTP port (default 3001).
- `UA_BACKEND_ID` — override backendId (normally from config).
- `UA_EXTERNAL_URL` — override externalUrl (reverse proxy/public URL).
- `UA_API_SECRET_HEADER` — override API secret header name.
- `UA_ACTIVE_KID` — override active signing key ID.
- `UA_JWT_SECRET` — override `jwtSecret` from config for portal JWTs.
- `UA_JWT_ACCESS_TTL` — override access token TTL (minutes).
- `UA_JWT_REFRESH_TTL` — override refresh token TTL (days).

## Portal (apps/portal)
- `NEXT_PUBLIC_BACKEND_URL` — backend base URL for the portal UI.

## Example App Server
- `UA_BACKEND_URL` — backend base URL.
- `UA_BACKEND_ID` — preferred backendId for selection.
- `UA_API_SECRET` — API secret for decodeToken.
- `UA_BACKEND_BLACKLIST` — comma-separated backendIds to avoid.
