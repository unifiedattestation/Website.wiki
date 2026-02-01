# Example App Server

## Responsibilities
- Select backendId based on provider set.
- Compute requestHash locally.
- Verify token via `/api/v1/app/decodeToken`.

## Selection strategy
- Prefer local backendId if available.
- Otherwise choose first acceptable backendId.

## Notes
- Stores apiSecret per project.
