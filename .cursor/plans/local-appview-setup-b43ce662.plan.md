<!-- b43ce662-7ed9-40d3-8535-7e84431e9547 3afe3f99-a64b-45bf-8d7f-be02a9e7eede -->
# Local AppView Setup

## Overview

Configure and run a local AppView service so the Bluesky UI can properly interface with the local PDS, resolving handle.invalid errors and enabling full local development.

## Steps

### 1. PostgreSQL Setup

Start PostgreSQL using Docker:

- Run: `docker run --name postgres-appview -e POSTGRES_PASSWORD=postgres -e POSTGRES_DB=bsky -p 5432:5432 -d postgres:14`
- This creates a PostgreSQL database required by AppView

### 2. Create AppView Configuration

Create `.env` file in `atproto/packages/bsky/` with:

- Database connection: `postgresql://postgres:postgres@localhost:5432/bsky`
- Server settings: hostname and port 2584
- Local PDS URL: `http://localhost:2583`
- Required external services (DID PLC, labeler)
- Development mode flags

Key configuration from `src/config.ts`:

- Uses `BSKY_BSYNC_URL` (required, must point to dataplane)
- Uses `BSKY_DATAPLANE_URLS` (required)
- Uses `MOD_SERVICE_DID` (required)
- Reads `BSKY_PORT`, `BSKY_PUBLIC_URL`, `BSKY_DID_PLC_URL`

### 3. Build AppView Package

Navigate to `atproto/` and run:

- `corepack pnpm --filter @atproto/bsky build`

### 4. Configure Bluesky App to Use Local AppView

Update `bluesky-app/src/state/ageAssurance/useInitAgeAssurance.ts`:

- Uncomment the import of `DEV_ENV_APPVIEW` (line 10)
- Uncomment the dev environment block (lines 26-34)
- Get the AppView DID from `http://localhost:2584/.well-known/did.json` endpoint
- Add the APPVIEW_DID value to the uncommented code

The AppView exposes its DID via the `/.well-known/did.json` endpoint (needs `BSKY_SERVER_DID` to be a `did:web:` format)

### 5. Start AppView

Run: `corepack pnpm --filter @atproto/bsky start`

### 6. Verify Setup

Test with curl commands:

- Health check: `http://localhost:2584/xrpc/_health`
- Profile query: `http://localhost:2584/xrpc/app.bsky.actor.getProfile?actor=stephen.test`

## Key Files

- `atproto/packages/bsky/.env` (new)
- `atproto/packages/bsky/src/config.ts` (reference for env vars)
- `bluesky-app/src/lib/constants.ts` (app configuration)