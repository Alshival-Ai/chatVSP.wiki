# Architecture

## High-Level Request Flow

1. Browser resolves Route 53 hostname.
2. Request goes to ALB.
3. ALB terminates TLS with ACM and forwards HTTP to EC2.
4. Instance nginx routes:
   - `/` to `web_server`
   - `/api/*` to `api_server`
5. `api_server` reads from PostgreSQL/Redis and uses Vespa/OpenSearch/model servers.
6. `background` workers process async tasks.

## Main Runtime Components

### `web_server`

- Next.js frontend
- renders app UI and settings

### `api_server`

- FastAPI backend
- auth, chat, admin APIs, voice APIs, and system endpoints
- exposes `/health`

### `nginx`

- reverse proxy for web and API on instance

### `relational_db`

- PostgreSQL for core app state

### `cache`

- Redis for caching and token storage

### `index`

- Vespa document index

### `opensearch`

- OpenSearch search backend

### `inference_model_server` / `indexing_model_server`

- model-serving infrastructure

### `background`

- async workers and scheduled jobs

## SSH Path

- `ssh-chatvsp.vsp-app-aws-us-west-2.com` resolves to NLB
- NLB forwards TCP/22 to the EC2 target
