# Troubleshooting 502 and Voice WebSockets

## 1. `502 Bad Gateway`

### Typical Causes

- nginx crash loop
- API not ready
- ALB health check path mismatch

### Known Real Failure Mode (2026-03-24)

Observed sequence:

- nginx started with TLS template that expected local certbot files
- cert files were missing because TLS was moved to ALB/ACM
- nginx repeatedly restarted
- ALB returned `502`

Fix pattern:

- use nginx HTTP template mode on instance
- keep TLS termination at ALB
- ensure ALB target health path is `/api/health`

## 2. Voice WebSocket Connect Failures

### Symptoms

- browser WebSocket failures on `/api/voice/...`
- microphone flow fails to connect

### Root Causes Seen In This App

A. Missing proxy WebSocket upgrade headers on `/api/*`

B. `WEB_DOMAIN` mismatch against real browser origin

### Fix Pattern

- set `WEB_DOMAIN` to exact public origin
- recreate app services
- confirm nginx forwards `Upgrade`, `Connection`, and `X-Forwarded-*` headers

## Related Pages

- [Health Checks](Health-Checks)
- [Deployment](Deployment)
- [Voice Capabilities](Voice-Capabilities)

## 3. API Mismatch After Partial Rebuild (2026-03-24)

### Symptoms

- `/api/voice/status` returned `404`
- `/api/admin/llm/test` returned `422`
- admin UI showed runtime errors in LLM setup screens

### Root Cause

- frontend (`web_server`) was rebuilt from newer source, while backend (`api_server`) was still running an older image.
- this created a frontend/backend contract mismatch.

### Fix Pattern

1. Rebuild backend services from the same source as frontend:
   - `docker compose -f docker-compose.prod.yml build api_server background`
2. Restart backend:
   - `docker compose -f docker-compose.prod.yml up -d --no-deps api_server background`
3. If nginx still serves `502`, force recreate nginx to refresh upstream container IPs:
   - `docker compose -f docker-compose.prod.yml up -d --no-deps --force-recreate nginx`

## 4. Backend Startup Blocked by Migration / OpenSearch Mapping (2026-03-24)

### Symptoms

- Alembic startup error on merge revision (`KeyError: c7bf5721733e`)
- OpenSearch mapping conflict for `danswer_chunk_nomic_ai_nomic_embed_text_v1`
- app served `502` until API startup completed

### Fix Pattern

1. Patch merge migration `d4f1e7c2b9a0` to remove stale branch dependency.
2. Rebuild and restart backend containers.
3. Delete conflicting OpenSearch index and let backend recreate mapping on startup.
4. Confirm:
   - `/api/health` returns `200`
   - `/api/voice/status` is reachable (returns `403` when unauthenticated, not `404`)
