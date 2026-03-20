# Architecture

## High-Level Request Flow

1. Browser hits public nginx
2. Public nginx forwards to the app nginx / Docker nginx layer
3. Docker nginx routes:
   - `/` to `web_server`
   - `/api/*` to `api_server`
4. `api_server` reads from PostgreSQL and Redis, and uses Vespa/OpenSearch/model servers as needed
5. background workers handle async indexing and related jobs

## Main Runtime Components

### `web_server`

- Next.js frontend
- renders app UI and settings
- handles browser-side voice and chat interactions

### `api_server`

- FastAPI backend
- auth, chat, admin APIs, voice APIs, and system endpoints
- exposes `/health` for API health

### `nginx`

- reverse proxy for web and API
- must support HTTP and WebSocket proxying
- an nginx misconfiguration can break voice while normal API requests still work

### `relational_db`

- PostgreSQL for core app state
- users, sessions, settings, metadata, and operational state

### `cache`

- Redis
- caching and short-lived token storage, including WebSocket auth tokens

### `index`

- Vespa document index
- startup readiness matters because API boot may verify document index availability

### `opensearch`

- OpenSearch search backend
- also part of API startup readiness and search capability

### `inference_model_server` / `indexing_model_server`

- model-serving infrastructure
- inference and indexing support paths

### `background`

- async workers and scheduled jobs
- indexing, ingestion, and other background processing

## Voice Flow

1. Browser calls `POST /api/voice/ws-token`
2. Backend returns a short-lived WebSocket token
3. Browser opens `wss://<host>/api/voice/transcribe/stream?token=...`
4. nginx must preserve WebSocket upgrade headers
5. backend validates token and same-origin policy
6. transcription and playback providers handle STT/TTS

## Failure-Prone Edges

- `WEB_DOMAIN` not matching public origin
- proxy not forwarding `X-Forwarded-*` correctly
- proxy not forwarding WebSocket upgrade headers
- API starting before Vespa/OpenSearch are truly ready
- nginx keeping stale upstream state across recreates

## Related Pages

- [Deployment](Deployment)
- [Health Checks](Health-Checks)
- [Voice Capabilities](Voice-Capabilities)
- [Troubleshooting 502 and Voice WebSockets](Troubleshooting-502-and-Voice-WebSockets)
