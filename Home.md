# chatVSP Wiki

chatVSP is a self-hosted AI chat application derived from Onyx, with support for chat, agents, document search, admin controls, code interpreter, and voice capabilities.

## Start Here

- [Deployment](Deployment)
- [Architecture](Architecture)
- [Health Checks](Health-Checks)
- [Branding and Custom Images](Branding-and-Custom-Images)
- [Troubleshooting 502 and Voice WebSockets](Troubleshooting-502-and-Voice-WebSockets)
- [Voice Capabilities](Voice-Capabilities)

## Current Production Endpoints (2026-03-24)

- App: `https://chatvsp.vsp-app-aws-us-west-2.com`
- SSH: `ssh-chatvsp.vsp-app-aws-us-west-2.com:22`

## Core Components

- `web_server`: Next.js frontend
- `api_server`: FastAPI backend
- `nginx`: reverse proxy in front of web and API
- `relational_db`: PostgreSQL
- `cache`: Redis
- `index`: Vespa document index
- `opensearch`: OpenSearch search backend
- `inference_model_server` and `indexing_model_server`: model-serving processes
- `background`: async/background workers
