<!-- 56281bfc-912d-4a08-a355-5afd946e2c1d e0b4c96a-f99b-4b12-a9e0-ff9e00bccec0 -->
# Private Profile Lexicons Implementation

## Overview

Create AT Protocol lexicons for private profile functionality, integrating with Bluesky's existing actor and graph schemas. These will be added directly to the official lexicon structure for potential PR upstream.

## Architecture Decisions

### Privacy Settings

Add a new preference type `privateProfilePref` to the existing `app.bsky.actor.defs#preferences` union. This follows Bluesky's pattern of using the preferences system for privacy controls (like `adultContentPref`, `mutedWordsPref`).

### Follow Requests

Create a new record type `app.bsky.graph.followRequest` similar to existing graph records (`follow`, `block`). Include status tracking and timestamps for the request lifecycle.

### Response Procedure

Implement `app.bsky.graph.respondToFollowRequest` as an XRPC procedure that returns both the updated request and (if approved) the created follow record.

## Implementation Steps

### 1. Extend Privacy Preferences

**File**: `atproto/lexicons/app/bsky/actor/defs.json`

Add `privateProfilePref` to the preferences union (line 288):

- Add reference to `#privateProfilePref`
- Define the new `privateProfilePref` object type with:
  - `isPrivate` (boolean): Whether the profile is private
  - `allowFollowRequests` (boolean): Whether to accept follow requests
  - `autoApproveFollowers` (optional): Auto-approve existing followers

This integrates with existing `getPreferences` and `putPreferences` procedures automatically.

### 2. Create Follow Request Record

**File**: `atproto/lexicons/app/bsky/graph/followRequest.json` (new file)

Define a new record type following the pattern of `app.bsky.graph.follow`:

```json
{
  "lexicon": 1,
  "id": "app.bsky.graph.followRequest",
  "defs": {
    "main": {
      "type": "record",
      "description": "Record representing a follow request to a private profile",
      "key": "tid",
      "record": {
        "type": "object",
        "required": ["subject", "status", "createdAt"],
        "properties": {
          "subject": { "type": "string", "format": "did" },
          "status": {
            "type": "string",
            "enum": ["pending", "approved", "denied"],
            "description": "Current status of the follow request"
          },
          "createdAt": { "type": "string", "format": "datetime" },
          "respondedAt": { "type": "string", "format": "datetime" }
        }
      }
    }
  }
}
```

### 3. Create Response Procedure

**File**: `atproto/lexicons/app/bsky/graph/respondToFollowRequest.json` (new file)

Define XRPC procedure to approve/deny requests:

```json
{
  "lexicon": 1,
  "id": "app.bsky.graph.respondToFollowRequest",
  "defs": {
    "main": {
      "type": "procedure",
      "description": "Approve or deny a follow request to a private profile",
      "input": {
        "encoding": "application/json",
        "schema": {
          "type": "object",
          "required": ["requestUri", "response"],
          "properties": {
            "requestUri": { "type": "string", "format": "at-uri" },
            "response": {
              "type": "string",
              "enum": ["approve", "deny"]
            }
          }
        }
      },
      "output": {
        "encoding": "application/json",
        "schema": {
          "type": "object",
          "required": ["request"],
          "properties": {
            "request": {
              "type": "ref",
              "ref": "com.atproto.repo.strongRef"
            },
            "followRecord": {
              "type": "ref",
              "ref": "com.atproto.repo.strongRef"
            }
          }
        }
      },
      "errors": [
        { "name": "RequestNotFound" },
        { "name": "InvalidResponse" }
      ]
    }
  }
}
```

### 4. Update Graph Definitions

**File**: `atproto/lexicons/app/bsky/graph/defs.json`

Add follow request view definitions:

- `followRequestView`: For displaying follow requests in UI
- `followRequestViewBasic`: Minimal request info
- Include requester profile, status, and timestamps

### 5. Generate TypeScript Types

Run lexicon codegen to generate TypeScript types:

```bash
cd atproto/packages/pds
npm run codegen
```

This generates types in `src/lexicon/types/app/bsky/actor/` and `src/lexicon/types/app/bsky/graph/`

### 6. Validate Lexicons

Verify lexicons are valid AT Protocol schemas:

- Check against `com.atproto.lexicon.schema.json`
- Ensure all refs are valid
- Verify enum values and required fields

## Success Criteria

- ✅ Privacy preference added to actor defs
- ✅ Follow request record lexicon created
- ✅ Response procedure lexicon created
- ✅ Graph defs updated with view types
- ✅ TypeScript types generated without errors
- ✅ All lexicons validate against AT Protocol spec
- ✅ Ready for upstream PR

## Next Steps

After lexicons are defined and validated:

1. Implement PDS endpoints for the procedures
2. Add database schema for follow requests
3. Implement notification system for requests
4. Create UI components for request management

### To-dos

- [ ] Add privateProfilePref to app.bsky.actor.defs preferences union
- [ ] Create app.bsky.graph.followRequest.json lexicon
- [ ] Create app.bsky.graph.respondToFollowRequest.json lexicon
- [ ] Add follow request view types to app.bsky.graph.defs.json
- [ ] Run npm run codegen to generate TypeScript types
- [ ] Validate all lexicons against AT Protocol spec