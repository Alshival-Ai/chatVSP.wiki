# Health Checks

## Main Endpoints

### API

- Endpoint: `/api/health`
- Backend route: `/health`
- Expected result: success response from `api_server`

### Model Server

- Endpoint: `/api/health` on model-server port
- Used by model server container health checks

### Vespa

- Endpoint: `http://localhost:19071/state/v1/health`
- Purpose: confirms Vespa container readiness before API startup depends on it

### OpenSearch

- Endpoint: `https://localhost:9200/_cluster/health?wait_for_status=yellow&timeout=1s`
- Requires admin auth inside the container
- Purpose: blocks startup until search backend is at least yellow

## Why Health Checks Matter

For this stack, simple container start order is not sufficient.

These services can be `running` while still not ready:

- `index`
- `opensearch`
- `api_server`

If nginx comes up while API or web upstreams are not actually reachable, users see `502 Bad Gateway`.

## Docker Compose Guidance

Use readiness-aware dependencies wherever startup ordering matters.

Examples:

- API should wait for PostgreSQL, Vespa, OpenSearch, and model servers
- nginx should not be treated as the source of truth for app readiness
- recreating `web_server` may require recreating `nginx` if it is pinned to stale upstream state

## Quick Verification Checklist

Check these in order:

1. `docker ps` shows `api_server` healthy
2. `docker ps` shows `opensearch` healthy
3. `curl https://<public-host>` returns normal app behavior, not `502`
4. `POST /api/voice/ws-token` succeeds for an authenticated user
5. browser console shows no failed `wss://.../api/voice/...` handshake

## Known Startup Incident Pattern

Symptoms:

- public site returns `502`
- API logs show document index startup failure
- OpenSearch or Vespa logs show they were still starting

Typical fix:

- add or correct service health checks
- use readiness-aware dependencies
- recreate app services after config changes

## Related Pages

- [Deployment](Deployment)
- [Troubleshooting 502 and Voice WebSockets](Troubleshooting-502-and-Voice-WebSockets)
