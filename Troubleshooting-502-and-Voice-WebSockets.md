# Troubleshooting 502 and Voice WebSockets

## 1. `502 Bad Gateway`

### Typical Causes

- `api_server` failed startup while search backends were still warming up
- `web_server` was recreated but nginx still pointed at an old upstream
- nginx started before upstream names resolved on the Docker network

### What to Check

- `docker ps` status for:
  - `api_server`
  - `web_server`
  - `nginx`
  - `index`
  - `opensearch`
- API logs for document-index startup failures
- nginx logs for upstream resolution or connect failures

### Known Real Failure Mode

Observed sequence:

- API failed with document-index timeout
- public nginx returned `502`
- later nginx also failed on stale `web_server` upstream resolution after a recreate

### Fix Pattern

- ensure Vespa/OpenSearch readiness is real, not just container-started
- recreate `web_server` if a new frontend build was deployed
- recreate `nginx` after upstream or nginx-config changes

## 2. Voice WebSocket Connect Failures

### Symptoms

- browser console shows:
  - `WebSocket connection to 'wss://.../api/voice/transcribe/stream?...' failed`
  - `Microphone access failed: Error: Connection failed`

### Root Causes Seen In This App

#### A. Missing proxy WebSocket upgrade headers

Required nginx directives on the `/api/*` path:

```nginx
proxy_http_version 1.1;
proxy_set_header Upgrade $http_upgrade;
proxy_set_header Connection "upgrade";
```

Without these, the voice path can arrive at the backend as a plain HTTP request instead of a WebSocket handshake.

#### B. `WEB_DOMAIN` mismatch

Voice WebSockets use same-origin validation. If `WEB_DOMAIN` is unset, the backend falls back to:

- `http://localhost:3000`

In a real deployment, that causes backend rejection when the browser origin is something like:

- `https://chatvsp.alshival.cloud`

### Backend Log Signature

Example:

- `WS auth: origin mismatch. Expected http://localhost:3000, got https://chatvsp.alshival.cloud`

### Fix Pattern

- set `WEB_DOMAIN` to the exact public origin
- recreate `api_server`
- confirm nginx forwards `X-Forwarded-Host`, `X-Forwarded-Proto`, `Upgrade`, and `Connection`

## 3. Verification After Fix

Expected behavior:

- `POST /api/voice/ws-token` returns `200`
- WebSocket no longer gets rejected with origin mismatch
- public site returns normal app routing, not `502`

## Related Pages

- [Health Checks](Health-Checks)
- [Deployment](Deployment)
- [Voice Capabilities](Voice-Capabilities)
